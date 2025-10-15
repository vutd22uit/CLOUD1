# Network in Cloud

## 1. Network Fundamental 

### 1.1. Network Service in Cloud

Cloud networking is structured into service layers, each providing different levels of abstraction and functionality.
    
| **Layer** | **Purpose / Description** | **Generic Cloud Services** |
|------------|----------------------------|-----------------------------|
| **Core / Connectivity** | Foundation of cloud networking — provides logical isolation, IP addressing, routing, and internet access. | Virtual Network (VNet / VPC), Subnet, Router, Internet Gateway, NAT, Peering, VPN, Direct Connect / ExpressRoute |
| **Security & Policy** | Enforce network access control, responsible for protecting network resources through access control mechanisms, encryption, and and private connections between services. | Firewall, Security Group, ACL, VPN Gateway, Private Link, Network Policy |
| **Distribution / Delivery** | Deliver, balance, and optimize traffic across services or users globally. | Load Balancer (L4/L7), DNS, CDN, Global Accelerator, Reverse Proxy |
| **Advanced / Application** | Application-level networking and observability — microservice management and service-to-service communication. | API Gateway, Service Mesh (Istio, Consul), Network Proxy, WAF, Telemetry, eBPF-based network monitoring |

### 1.2. Multi-tenancy & Isolation

Cloud infrastructure is multi-tenant — multiple users share the same physical resources.
Isolation mechanisms ensure one tenant cannot affect or access another.
```
+---------------------------------------------------------------------+
|                  Cloud Infrastructure                               |
|---------------------------------------------------------------------|
|                                                                     |
|  +--------------------------+        +-------------------------+    |
|  |     Tenant A             |        |     Tenant B            |    |
|  |--------------------------|        |-------------------------|    |
|  |  VXLAN 1001              |        |  VXLAN 1002             |    |
|  |                          |        |                         |    |
|  |  Subnet A1 (10.0.1.0/24) |        |  Subnet B1 (10.0.3.0/24)|    |
|  |   +-----------+          |        |   +-----------+         |    |
|  |   |  VM-A1    |          |        |   |  VM-B1    |         |    |
|  |   +-----------+          |        |   +-----------+         |    |
|  |                          |        |                         |    |
|  |  Subnet A2 (10.0.2.0/24) |        |  Subnet B2 (10.0.4.0/24)|    |
|  |   +-----------+          |        |   +-----------+         |    |
|  |   |  VM-A2    |          |        |   |  VM-B2    |         |    |
|  |   +-----------+          |        |   +-----------+         |    |
|  +--------------------------+        +-------------------------+    |      
|                                                                     |
+---------------------------------------------------------------------+
                     Shared Physical Network (Underlay)
```

### 1.3. Underlay & Overlay
```
    VM (10.0.0.5)
        |
    vNIC (Neutron Port)
        |
    vSwitch (OVS / LinuxBridge)
        |
   [ VXLAN/GRE Tunnel ]
        |
   Neutron Router
     (SNAT/DNAT)
        |
   br-ex (Provider Net)
        |
     Internet
```

## 2. Base Network Setup (Admin Perspective)
In OpenStack, the **Provider Network **is part of the Underlay Network — the physical infrastructure that interconnects all nodes (controller, compute, and storage).

**A Provider (External) Network** is mapped directly to the external physical network, allowing instances to access the Internet or other real networks outside the cloud environment.

Typically, this network is connected to the *br-ex* bridge and mapped via *physnet1* in the *neutron.conf* configuration file.

In this section, you will configure a **Provider Network (public1)** — an external network that bridges OpenStack’s virtual environment with the real-world physical network.

This network enables instances to:

- Connect to the Internet or external physical networks

- Obtain Floating IPs for inbound/outbound connectivity

- Communicate with OpenStack infrastructure services and external users


We will create external network and subnet
```bash

# Activate OpenStack environment
source ~/kolla-venv/bin/activate
cd /etc/kolla/ansible/inventory/
source /etc/kolla/admin-openrc.sh

# Create external flat network (mapped to br-ex via physnet1 in neutron.conf)
openstack network create public1 \
  --external \
  --provider-network-type flat \
  --provider-physical-network physnet1 \
  --share

#  Set gateway correctly within the subnet range (must match subnet):
openstack subnet create public1-subnet \
  --network public1 \
  --subnet-range 172.24.4.0/24 \
  --gateway 172.24.4.1 \
  --no-dhcp \
  --allocation-pool start=172.24.4.150,end=172.24.4.199
```

**Host-Side NAT Configuration (br-ex ↔ wlp4s0)**

Allow VMs (via floating IP) in OpenStack to send/receive real Internet traffic, by:

* Using br-ex (OpenStack external bridge) as gateway for Neutron Router.
* Using wlp4s0 (the host's real Wi-Fi card) to go to the Internet.
* Setting up NAT (Network Address Translation) between these two interfaces on the physical host.


-**Add NAT/route for `br-ex`  to current `/usr/local/bin/setup-brs.sh` **:

```bash
sudo nano /usr/local/bin/setup-brs.sh
## Add more these lines to file

# Assign IP to br-ex if not already set
if ! ip addr show dev br-ex | grep -q "172.24.4.1"; then
    ip addr add 172.24.4.1/24 dev br-ex
    ip link set dev br-ex up
    echo "[local-setup] Assigned IP to br-ex"
fi

# Clean up existing NAT and FORWARD rules (ignore errors)
iptables -t nat -D POSTROUTING -s 172.24.4.0/24 -o wlp4s0 -j MASQUERADE 2>/dev/null || true
iptables -D FORWARD -i br-ex -o wlp4s0 -j ACCEPT 2>/dev/null || true
iptables -D FORWARD -i wlp4s0 -o br-ex -m state --state RELATED,ESTABLISHED -j ACCEPT 2>/dev/null || true

# Reapply NAT and forwarding rules for traffic from VMs to the internet
iptables -t nat -A POSTROUTING -s 172.24.4.0/24 -o wlp4s0 -j MASQUERADE
iptables -A FORWARD -i br-ex -o wlp4s0 -j ACCEPT
iptables -A FORWARD -i wlp4s0 -o br-ex -m state --state RELATED,ESTABLISHED -j ACCEPT
echo "[local-setup] NAT + FORWARDING rules set for br-ex ↔ wlp4s0"

# Ensure route to floating IP subnet via br-ex
if ! ip route show 172.24.4.0/24 | grep -q "br-ex"; then
    ip route add 172.24.4.0/24 dev br-ex
    echo "[local-setup] Added route for 172.24.4.0/24 via br-ex"
fi

echo "[local-setup] Completed br-ex setup"

```

-Revise your `setup-brs.service`
```bash
sudo nano /etc/systemd/system/setup-brs.service
#Delete old one and add these line to the file, then save and exits
```ini
# /etc/systemd/system/setup-brs.service
[Unit]
Description=Custom br-exnat NAT Bridge Setup
Wants=network-online.target openvswitch.service
After=network-online.target openvswitch.service
# make sure we run before Neutron plugs in br-ex
Before=neutron-openvswitch-agent.service

[Service]
Type=oneshot
# give netplan / cloud-init a few seconds to finish
ExecStartPre=/bin/sleep 20
ExecStart=/usr/local/bin/setup-brs.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```
-**Reboot your PC **:
```bash
sudo systemctl daemon-reexec    # Only needed if you updated systemd itself
sudo systemctl daemon-reload     # Always do this after editing unit files
sudo systemctl enable setup-brs.service  
sudo systemctl start setup-brs.service
sudo reboot
# Verify affter reboot
ip a show br-ex
# The result must have IP like  `172.24.4.1`
```

Verify Connectivity
**Host checks**

```bash
   sudo iptables -t nat -L -n -v
   sudo  iptables -L FORWARD -n -v
   ping 172.24.4.1
```


## 3. Tenant Network and Routing (User Perspective)

In OpenStack, the **Tenant Network** belongs to the Overlay Network layer — a virtual network built on top of the physical underlay infrastructure.
It uses tunneling technologies such as VXLAN or GRE to create logically isolated networks for each tenant, even when they share the same physical resources.

Each tenant can freely create their own internal (private) networks without interfering with others.
These tenant networks are isolated at Layer 2 (data link layer) through VXLAN segmentation, ensuring that packets from one tenant cannot reach another unless explicitly allowed.

To provide external connectivity, each tenant connects their internal network to the Provider (External) Network via a virtual router.
This router performs Layer 3 routing between the tenant’s private subnets and the external network, enabling outbound Internet access and inbound communication through Floating IPs.

In this section, you will:

- Create multiple internal subnets in a single tenant

- Observe isolation between these subnets (before connecting a router)

- Configure routing to enable communication between them

- Verify how OpenStack maintains isolation and controlled connectivity inside the same tenant

### Create an Internal Tenant Network

Each tenant can create an internal network that is only visible within their own project.
This network provides private connectivity among instances in the same tenant.

```bash
# Create an internal tenant network
openstack network create my-net
# Create subnets for this network
# Subnet 1

openstack subnet create my-net-subnet1 \
  --network my-net \
  --subnet-range 10.0.0.0/24 \
  --gateway 10.0.0.1 \
  --dns-nameserver 8.8.8.8

# Subnet 2
openstack subnet create my-net-subnet2 \
  --network my-net \
  --subnet-range 10.0.1.0/24 \
  --gateway 10.0.1.1 \
  --dns-nameserver 8.8.8.8
```
A private virtual network (my-net) and 2 subnets are created.

```bash
# Create router
openstack router create router1

# Set external gateway to public1
openstack router set router1 --external-gateway public1

# Add private subnet to the router
openstack router add subnet router1 my-net-subnet1
openstack router add subnet router1 my-net-subnet2


#Verify
openstack router show router1
#--> Results should show both ` 172.24.4.154` and `10.0.0.1`

# Verify
openstack router show router1 -c interfaces_info -c status

#--> Results should show '10.0.0.1`
```
#### Create and Manage Network Ports
Each instance (VM) connects to a network through a virtual port in Neutron.
A port represents a virtual NIC (vNIC) attached to a network, carrying attributes such as:

IP and MAC address

Security groups

Network binding (which compute node, bridge, etc.)

When you launch an instance, OpenStack can automatically create a port for it —
but creating ports manually gives you better control (e.g., pre-assigning IPs, isolating traffic, or connecting multiple ports to one instance).
```bash
# Create port1 in subnet my-net-subnet1
openstack port create \
  --network my-net \
  --fixed-ip subnet=my-net-subnet1 \
  port1

# Verify ports
openstack port list
```
When launching a VM, specify the port to bind it to:
```bash
# Example for vmA
openstack server create vmA \
  --flavor m1.small \
  --image cirros \
  --nic port-id=$(openstack port show port1 -f value -c id) \
  --key-name mykeypair
```

**Task: Verify Isolation between Subnets (before routing):** Refer to the documentation to download the VM Images CirrOs, create flavor, key pair, create port and launch the following VMs:
subnet1: vmA, vmB
subnet2: vmC.
Go to Dashboard -> vmA -> console, log in to vmA with the provided username and password.
From vmA, ping vmB and vmC.
Observe and explain the results.

### Enable Inter-Subnet Communication

L3 routing router allows connection between 2 subnets, 2 different networks.

```bash
# Create a router for the tenant
openstack router create routerA

# Attach the internal subnet to the router (internal interface)
openstack router add subnet routerA my-net-subnet1
openstack router add subnet routerA my-net-subnet2
```
**Task: Verify Communication After Routing:** Ping between the two virtual machines again and explain the results.


### Connect the Router to the External Network
Now the machines can be communicate internally but still cannot access the internet.
So, we need to attach the tenant router to the provider network created in the previous section (e.g., public1).
This establishes the connection between the overlay network (tenant) and the underlay network (provider)

```bash
# Connect the tenant router to the external provider network
openstack router set routerA --external-gateway public1
```
Outbound traffic from instances is routed through br-ex via SNAT.

**Task:** Read the documentation, allocate & associate Floating IP for VMs. Then SSH into each VM to confirm that the machines have internet access.


## 4. Multi-Tenant Isolation

In OpenStack, multi-tenancy is a core design principle that ensures multiple projects (tenants) can share the same physical infrastructure securely and independently.
This isolation is achieved through a combination of network segmentation (VXLAN IDs), namespaces, and security policies managed by Neutron.

At the networking level, OpenStack enforces isolation between tenants at both Layer 2 and Layer 3:

Layer 2 (VXLAN Segmentation): Each tenant network uses a unique VXLAN ID, ensuring that broadcast and data traffic from one tenant cannot reach another.

Layer 3 (Routing Isolation): Routers, by default, are scoped to a single project. A tenant router cannot route traffic into another tenant’s network unless explicitly shared or connected via an admin-level network.

Security Groups & Quotas: Add another layer of isolation by filtering traffic at the instance level.

This model allows OpenStack to host multiple virtual private clouds (VPCs) within the same cluster — each belonging to a different tenant and operating as if on a separate physical infrastructure.

In this section, you will:

- Create two separate tenants (projects)

- Deploy private networks, routers, and VMs for each tenant

- Verify that tenants are isolated and cannot reach each other

- Optionally, explore how an admin can enable controlled inter-tenant communication

### Creating Separate Tenants (Logical Segregation)

Each tenant is an isolated “namespace” in OpenStack:
* Separate authentication scope
* Separate visibility of networks, routers, and instances
This models two independent customers sharing one cloud.

```bash
# Tenant A
openstack project create tenantA
openstack user create --project tenantA --password A123 userA
openstack role add --project tenantA --user userA member

# Tenant B
openstack project create tenantB
openstack user create --project tenantB --password B123 userB
openstack role add --project tenantB --user userB member
```
**Verification:**

```bash
openstack project list
```

You should see both `tenantA` and `tenantB`.
Each user will later see **only their own networks and instances**.

### Configure Networks for Each Tenant

Switch context between tenants (or use --os-project-name flag) to create networks under different projects.

Create file openrc

```bash
# This is the sample for tenant A, please do the same for tenant B.
sudo nano /etc/kolla/tenantA-openrc.sh
## Add more these lines to file

#!/bin/bash
# === OpenStack RC file for tenantA ===

export OS_AUTH_URL=http://192.168.5.254:5000/v3
export OS_IDENTITY_API_VERSION=3

export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default

export OS_PROJECT_NAME=tenantA
export OS_USERNAME=userA
export OS_PASSWORD='A123'

echo "OpenStack environment loaded for tenantA"
```

```bash
# This is the configuration for tenant A, please do the same for tenant B
source /etc/kolla/tenantA-openrc.sh
openstack --os-project-name tenantA network create netA
openstack --os-project-name tenantA subnet create subnetA \
  --network netA --subnet-range 10.10.0.0/24 --gateway 10.10.0.1

```
Each network is encapsulated with a different VXLAN ID, ensuring L2 separation.

Create Routers and Connect to External Network

```bash
# This is the configuration for tenant A, do the same for tenant B
openstack --os-project-name tenantA router create routerA
openstack --os-project-name tenantA router add subnet routerA subnetA
openstack --os-project-name tenantA router set routerA --external-gateway public1
```
### Verify Cross-Tenant Isolation

**Task:**
- Launch one VM in Tenant A (on subnetA) and another VM in Tenant B (on subnetB).
- Assign Floating IPs to each instance for SSH access.
- From Tenant A’s VM, attempt to ping Tenant B’s internal IP.
- Describe and explain observed results

### Controlled Inter-Tenant Communication

For advanced exploration, the admin can create a RBAC rule to allow selective communication between tenants.
```bash 
openstack network rbac create \
  --target-project <tenantB-project-id> \
  --action access_as_shared \
  <networkA-id>
```
**(Optional) Task:** Create RBAC rule to share network between 2 tenants.
