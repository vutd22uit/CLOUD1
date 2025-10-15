\documentclass[a4paper, 12pt]{article}

% --- CÁC GÓI CẦN THIẾT ---

% Gói hỗ trợ tiếng Việt
\usepackage[utf8]{inputenc}
\usepackage[T5]{fontenc}
\usepackage[vietnamese]{babel}

% Gói định dạng trang
\usepackage[a4paper, top=2.5cm, bottom=2.5cm, left=2.5cm, right=2.5cm]{geometry}

% Gói cho các công thức toán (nếu cần)
\usepackage{amsmath}

% Gói cho màu sắc và siêu liên kết
\usepackage{xcolor}
\usepackage{hyperref}
\hypersetup{
    colorlinks=true,
    linkcolor=blue,
    filecolor=magenta,      
    urlcolor=cyan,
    pdftitle={Lab 2 - Network in OpenStack},
    pdfpagemode=FullScreen,
}

% Gói để định dạng tiêu đề section
\usepackage{titlesec}
\titleformat{\section}
  {\normalfont\Large\bfseries\color{blue!70!black}}
  {\thesection}{1em}{}
\titleformat{\subsection}
  {\normalfont\large\bfseries\color{blue!60!black}}
  {\thesubsection}{1em}{}
\titleformat{\subsubsection}
  {\normalfont\normalsize\bfseries}
  {\thesubsubsection}{1em}{}

% --- THÔNG TIN TÀI LIỆU ---
\title{\bfseries\Huge Báo cáo Lab 2: Mạng trong OpenStack}
\author{Hướng dẫn chi tiết}
\date{\today}

% --- BẮT ĐẦU NỘI DUNG ---
\begin{document}

\maketitle
\thispagestyle{empty}

\newpage
\tableofcontents
\thispagestyle{empty}
\newpage
\setcounter{page}{1}

% ======================================================================
\section{Bản chất và Mục tiêu của Bài Lab}
% ======================================================================

\subsection{Bản chất của Mạng trong Cloud}
Mạng trong môi trường điện toán đám mây như OpenStack được xây dựng dựa trên nguyên lý ảo hóa. Thay vì kết nối trực tiếp các máy ảo (VM) vào mạng vật lý, OpenStack tạo ra một lớp mạng ảo hóa (Overlay Network) chạy "bên trên" hạ tầng mạng vật lý (Underlay Network).

\begin{itemize}
    \item \textbf{Underlay Network (Mạng Nền tảng):} Là hạ tầng vật lý bao gồm switch, router, dây cáp kết nối các máy chủ (Controller, Compute, Storage). Trong bài lab này, nó được đại diện bởi \textbf{Provider Network (`public1`)}. Mạng này có nhiệm vụ vận chuyển các gói tin đã được "đóng gói".
    
    \item \textbf{Overlay Network (Mạng Ảo hóa):} Là các mạng logic được tạo ra cho từng người dùng (tenant). Chúng sử dụng công nghệ đóng gói (tunneling) như \textbf{VXLAN} để bọc các gói tin của máy ảo vào một gói tin khác trước khi gửi qua mạng Underlay. Việc này giúp:
    \begin{itemize}
        \item \textbf{Cách ly (Isolation):} Traffic của tenant A được đóng gói với một định danh (VXLAN ID) riêng, hoàn toàn tách biệt với traffic của tenant B, mặc dù cả hai cùng chạy trên một hạ tầng vật lý.
        \item \textbf{Linh hoạt (Flexibility):} Người dùng có thể tự do tạo các dải địa chỉ IP riêng (ví dụ: 10.0.0.0/24) mà không sợ bị trùng lặp với các người dùng khác.
    \end{itemize}
    
    \item \textbf{Đa người dùng (Multi-tenancy):} Là khả năng của một hệ thống đám mây phục vụ nhiều khách hàng (tenant) trên cùng một hạ tầng vật lý mà vẫn đảm bảo sự riêng tư, bảo mật và cách ly tuyệt đối giữa họ. Đây là nguyên lý thiết kế cốt lõi của OpenStack.
\end{itemize}

\subsection{Mục tiêu của Bài Lab}
Bài lab này giúp bạn hiểu rõ hai góc nhìn khác nhau khi làm việc với mạng OpenStack:
\begin{enumerate}
    \item \textbf{Góc nhìn Quản trị viên (Admin):} Xây dựng và cấu hình mạng nền tảng (Provider Network), thiết lập cổng kết nối ra Internet và định tuyến NAT để các máy ảo có thể truy cập thế giới bên ngoài.
    \item \textbf{Góc nhìn Người dùng (Tenant):} Tạo và quản lý mạng riêng (Tenant Network), cấu hình router ảo để liên lạc giữa các mạng con (subnet) và kiểm chứng sự cách ly mạnh mẽ giữa các tenant khác nhau.
\end{enumerate}

% ======================================================================
\section{Phần 1: Cấu hình Mạng Nền tảng (Admin)}
% ======================================================================
Ở vai trò quản trị viên, chúng ta sẽ tạo ra một mạng `public1` để làm cầu nối giữa môi trường ảo hóa OpenStack và Internet.

\subsection{Bước 1: Tạo Provider Network}
\subsubsection{Kích hoạt môi trường Admin}
Mở terminal và thực thi các lệnh sau để có quyền admin.
\begin{verbatim}
# Kích hoạt môi trường ảo của Kolla
source ~/kolla-venv/bin/activate

# Truy cập thư mục chứa file cấu hình
cd /etc/kolla/ansible/inventory/

# Nạp các biến môi trường cho tài khoản admin
source /etc/kolla/admin-openrc.sh
\end{verbatim}

\subsubsection{Tạo mạng external \texttt{public1}}
Lệnh này tạo ra một mạng phẳng, được ánh xạ trực tiếp tới hạ tầng vật lý.
\begin{verbatim}
openstack network create public1 \
  --external \
  --provider-network-type flat \
  --provider-physical-network physnet1 \
  --share
\end{verbatim}
\textbf{Giải thích các tham số:}
\begin{itemize}
    \item \texttt{--external}: Đánh dấu đây là mạng cho phép truy cập từ bên ngoài.
    \item \texttt{--provider-network-type flat}: Loại mạng không sử dụng VLAN tagging.
    \item \texttt{--provider-physical-network physnet1}: Ánh xạ mạng ảo này tới một định danh mạng vật lý (`physnet1`), vốn được cấu hình trong Neutron để trỏ tới bridge \texttt{br-ex}.
    \item \texttt{--share}: Cho phép mọi tenant đều có thể sử dụng mạng này.
\end{itemize}

\subsubsection{Tạo Subnet cho mạng \texttt{public1}}
Subnet này định nghĩa dải IP và gateway cho mạng external. Các Floating IP sẽ được cấp phát từ dải này.
\begin{verbatim}
openstack subnet create public1-subnet \
  --network public1 \
  --subnet-range 172.24.4.0/24 \
  --gateway 172.24.4.1 \
  --no-dhcp \
  --allocation-pool start=172.24.4.150,end=172.24.4.199
\end{verbatim}

\subsection{Bước 2: Cấu hình NAT trên máy Host}
Để các VM có thể ra Internet, chúng ta cần cấu hình máy host vật lý để nó thực hiện NAT, "dịch" địa chỉ IP private của các VM thành địa chỉ IP public của host.

\subsubsection{Chỉnh sửa script \texttt{setup-brs.sh}}
Mở file script cấu hình bridge:
\begin{verbatim}
sudo nano /usr/local/bin/setup-brs.sh
\end{verbatim}
Thêm toàn bộ nội dung sau vào file. Script này sẽ gán IP cho bridge \texttt{br-ex} và thiết lập các luật \texttt{iptables} cần thiết cho việc NAT.
\begin{verbatim}
# Assign IP to br-ex if not already set
if ! ip addr show dev br-ex | grep -q "172.24.4.1"; then
    ip addr add 172.24.4.1/24 dev br-ex
    ip link set dev br-ex up
    echo "[local-setup] Assigned IP to br-ex"
fi

# Clean up existing NAT and FORWARD rules
iptables -t nat -D POSTROUTING -s 172.24.4.0/24 -o wlp4s0 -j MASQUERADE ...
iptables -D FORWARD -i br-ex -o wlp4s0 -j ACCEPT 2>/dev/null || true
iptables -D FORWARD -i wlp4s0 -o br-ex -m state ... -j ACCEPT ...

# Reapply NAT and forwarding rules
iptables -t nat -A POSTROUTING -s 172.24.4.0/24 -o wlp4s0 -j MASQUERADE
iptables -A FORWARD -i br-ex -o wlp4s0 -j ACCEPT
iptables -A FORWARD -i wlp4s0 -o br-ex -m state ... -j ACCEPT
echo "[local-setup] NAT + FORWARDING rules set for br-ex <> wlp4s0"

# Ensure route to floating IP subnet via br-ex
if ! ip route show 172.24.4.0/24 | grep -q "br-ex"; then
    ip route add 172.24.4.0/24 dev br-ex
    echo "[local-setup] Added route for 172.24.4.0/24 via br-ex"
fi
\end{verbatim}
\textbf{Lưu ý quan trọng:} Thay \texttt{wlp4s0} bằng tên card mạng thực tế của máy host đang kết nối Internet (dùng lệnh \texttt{ip a} để xem, có thể là \texttt{eth0}, \texttt{eno1}, v.v.).

\subsubsection{Cập nhật file service để tự động chạy script}
Mở file service:
\begin{verbatim}
sudo nano /etc/systemd/system/setup-brs.service
\end{verbatim}
Xóa nội dung cũ và dán nội dung mới này vào để đảm bảo script được chạy đúng thời điểm khi khởi động:
\begin{verbatim}
# /etc/systemd/system/setup-brs.service
[Unit]
Description=Custom br-ex nat NAT Bridge Setup
Wants=network-online.target openvswitch.service
After=network-online.target openvswitch.service
Before=neutron-openvswitch-agent.service

[Service]
Type=oneshot
ExecStartPre=/bin/sleep 20
ExecStart=/usr/local/bin/setup-brs.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
\end{verbatim}

\subsubsection{Áp dụng thay đổi và khởi động lại}
\begin{verbatim}
sudo systemctl daemon-reload
sudo systemctl enable setup-brs.service
sudo systemctl start setup-brs.service
sudo reboot
\end{verbatim}

\subsubsection{Kiểm tra sau khi khởi động lại}
Sau khi máy host khởi động xong, hãy xác minh cấu hình:
\begin{verbatim}
# Phải thấy IP 172.24.4.1/24
ip a show br-ex

# Phải thấy luật MASQUERADE
sudo iptables -t nat -L -n -v

# Phải thấy các luật FORWARD
sudo iptables -L FORWARD -n -v

# Ping phải thành công
ping 172.24.4.1
\end{verbatim}

% ======================================================================
\section{Phần 2: Mạng Tenant và Routing (User)}
% ======================================================================
Bây giờ, chúng ta đóng vai người dùng để tạo mạng riêng và VM.

\subsection{Bước 1: Tạo Mạng và Subnet riêng}
Tạo một mạng nội bộ \texttt{my-net} và hai subnet bên trong nó.
\begin{verbatim}
# Tạo mạng
openstack network create my-net

# Tạo Subnet 1
openstack subnet create my-net-subnet1 \
  --network my-net \
  --subnet-range 10.0.0.0/24 \
  --gateway 10.0.0.1 \
  --dns-nameserver 8.8.8.8

# Tạo Subnet 2
openstack subnet create my-net-subnet2 \
  --network my-net \
  --subnet-range 10.0.1.0/24 \
  --gateway 10.0.1.1 \
  --dns-nameserver 8.8.8.8
\end{verbatim}

\subsection{Nhiệm vụ 1: Kiểm tra sự cách ly giữa các Subnet}
\subsubsection{Chuẩn bị tài nguyên (Image, Flavor, Keypair)}
\begin{verbatim}
# Tải và tạo image CirrOS
wget http://download.cirros-cloud.net/0.5.2/cirros-0.5.2-x86_64-disk.img
openstack image create "cirros" \
  --file cirros-0.5.2-x86_64-disk.img \
  --disk-format qcow2 --container-format bare --public

# Tạo flavor
openstack flavor create --id 0 --vcpus 1 --ram 64 --disk 1 m1.tiny

# Tạo keypair
ssh-keygen -t rsa -f ~/.ssh/mykeypair
openstack keypair create --public-key ~/.ssh/mykeypair.pub mykeypair
\end{verbatim}

\subsubsection{Tạo Port và khởi chạy VM}
\begin{verbatim}
# Tạo port trên subnet1 cho vmA, vmB
openstack port create --network my-net --fixed-ip subnet=my-net-subnet1 portA
openstack port create --network my-net --fixed-ip subnet=my-net-subnet1 portB

# Tạo port trên subnet2 cho vmC
openstack port create --network my-net --fixed-ip subnet=my-net-subnet2 portC

# Khởi chạy các VM
openstack server create vmA --flavor m1.tiny --image cirros \
  --nic port-id=$(openstack port show portA -f value -c id) --key-name mykeypair
openstack server create vmB --flavor m1.tiny --image cirros \
  --nic port-id=$(openstack port show portB -f value -c id) --key-name mykeypair
openstack server create vmC --flavor m1.tiny --image cirros \
  --nic port-id=$(openstack port show portC -f value -c id) --key-name mykeypair
\end{verbatim}

\subsubsection{Thực hiện Ping và Giải thích kết quả}
\begin{enumerate}
    \item Truy cập vào Console của \texttt{vmA} từ Dashboard OpenStack.
    \item Đăng nhập với user: \texttt{cirros}, pass: \texttt{cubswin:)}.
    \item Lấy địa chỉ IP của \texttt{vmB} (vd: \texttt{10.0.0.x}) và \texttt{vmC} (vd: \texttt{10.0.1.y}).
    \item Thực hiện ping từ \texttt{vmA} tới \texttt{vmB} và \texttt{vmC}.
\end{enumerate}
\textbf{Kết quả quan sát được:}
\begin{itemize}
    \item Ping từ \texttt{vmA} tới \texttt{vmB}: \textbf{THÀNH CÔNG}.
    \item Ping từ \texttt{vmA} tới \texttt{vmC}: \textbf{THẤT BẠI}.
\end{itemize}
\textbf{Giải thích:}
\begin{itemize}
    \item \texttt{vmA} và \texttt{vmB} cùng nằm trên một subnet (\texttt{10.0.0.0/24}), chúng giao tiếp với nhau ở Layer 2 nên ping thành công.
    \item \texttt{vmA} và \texttt{vmC} nằm trên hai subnet khác nhau. Để giao tiếp được, chúng cần một thiết bị Layer 3 (router) để định tuyến. Vì chưa có router, gói tin không biết đường đi và ping thất bại.
\end{itemize}

\subsection{Nhiệm vụ 2: Kích hoạt giao tiếp giữa các Subnet bằng Router}
\subsubsection{Tạo Router và gắn các Subnet vào}
\begin{verbatim}
# Tạo một router cho tenant
openstack router create routerA

# Gắn cả hai subnet vào router
openstack router add subnet routerA my-net-subnet1
openstack router add subnet routerA my-net-subnet2
\end{verbatim}

\subsubsection{Kiểm tra lại giao tiếp và giải thích}
\begin{enumerate}
    \item Quay lại Console của \texttt{vmA}.
    \item Thực hiện lại lệnh ping tới IP của \texttt{vmC}.
\end{enumerate}
\textbf{Kết quả quan sát được:} Ping từ \texttt{vmA} tới \texttt{vmC} bây giờ \textbf{THÀNH CÔNG}.\\
\textbf{Giải thích:} \texttt{routerA} giờ đây đã kết nối cả hai subnet. Khi \texttt{vmA} muốn gửi gói tin đến \texttt{vmC}, nó sẽ gửi đến gateway của mình (cổng của \texttt{routerA}). Router sẽ nhìn vào bảng định tuyến, thấy đường đến subnet \texttt{10.0.1.0/24} và chuyển tiếp gói tin đến \texttt{vmC}.

\subsection{Nhiệm vụ 3: Kết nối ra Internet và sử dụng Floating IP}
\subsubsection{Kết nối Router ra mạng external}
\begin{verbatim}
# Đặt gateway mặc định cho routerA là mạng public1
openstack router set routerA --external-gateway public1
\end{verbatim}
\subsubsection{Cấp và gắn Floating IP}
\begin{verbatim}
# Tạo một Floating IP từ mạng public1
openstack floating ip create public1

# Gắn Floating IP vừa tạo (vd: 172.24.4.155) cho vmA
openstack server add floating ip vmA 172.24.4.155
\end{verbatim}

\subsubsection{Kiểm tra kết nối Internet}
Từ máy tính cá nhân của bạn, SSH vào \texttt{vmA} qua Floating IP:
\begin{verbatim}
ssh -i ~/.ssh/mykeypair cirros@172.24.4.155
\end{verbatim}
Sau khi SSH thành công, thực hiện ping từ bên trong \texttt{vmA}:
\begin{verbatim}
ping 8.8.8.8
\end{verbatim}
\textbf{Kết quả:} Ping \textbf{THÀNH CÔNG}. Máy ảo đã có kết nối Internet.

% ======================================================================
\section{Phần 3: Cách ly Đa người dùng (Multi-Tenant)}
% ======================================================================
Phần này chứng minh tính năng cách ly cốt lõi của OpenStack.

\subsection{Bước 1: Tạo các Tenant riêng biệt}
Thực hiện với quyền admin:
\begin{verbatim}
# Tạo Tenant A
openstack project create tenantA
openstack user create --project tenantA --password A123 userA
openstack role add --project tenantA --user userA member

# Tạo Tenant B
openstack project create tenantB
openstack user create --project tenantB --password B123 userB
openstack role add --project tenantB --user userB member
\end{verbatim}

\subsection{Bước 2: Cấu hình Mạng riêng cho từng Tenant}
\subsubsection{Tạo file môi trường cho Tenant A (\texttt{tenantA-openrc.sh})}
\begin{verbatim}
#!/bin/bash
export OS_AUTH_URL=http://<IP_CONTROLLER>:5000/v3
export OS_IDENTITY_API_VERSION=3
export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_NAME=tenantA
export OS_USERNAME=userA
export OS_PASSWORD='A123'
\end{verbatim}
Tạo file tương tự cho Tenant B (\texttt{tenantB-openrc.sh}) với thông tin của userB.

\subsubsection{Cấu hình mạng cho Tenant A}
\begin{verbatim}
# Nạp môi trường tenant A
source /etc/kolla/tenantA-openrc.sh

# Tạo mạng và subnet
openstack network create netA
openstack subnet create subnetA --network netA --subnet-range 10.10.0.0/24

# Tạo router và kết nối
openstack router create routerA-tenant
openstack router add subnet routerA-tenant subnetA
openstack router set routerA-tenant --external-gateway public1
\end{verbatim}
\subsubsection{Cấu hình mạng cho Tenant B}
\begin{verbatim}
# Nạp môi trường tenant B
source /etc/kolla/tenantB-openrc.sh

# Tạo mạng và subnet (dải IP khác)
openstack network create netB
openstack subnet create subnetB --network netB --subnet-range 10.20.0.0/24

# Tạo router và kết nối
openstack router create routerB-tenant
openstack router add subnet routerB-tenant subnetB
openstack router set routerB-tenant --external-gateway public1
\end{verbatim}

\subsection{Nhiệm vụ 4: Kiểm tra sự cách ly giữa các Tenant}
\subsubsection{Khởi chạy VM và cấp Floating IP cho mỗi Tenant}
\begin{itemize}
    \item Chuyển sang môi trường tenant A, khởi chạy \texttt{vm-tenant-A} trên mạng \texttt{netA} và gán cho nó một Floating IP.
    \item Chuyển sang môi trường tenant B, khởi chạy \texttt{vm-tenant-B} trên mạng \texttt{netB}.
\end{itemize}

\subsubsection{Thực hiện Ping và Giải thích}
\begin{enumerate}
    \item SSH vào \texttt{vm-tenant-A} qua Floating IP của nó.
    \item Lấy địa chỉ IP \textbf{nội bộ} của \texttt{vm-tenant-B} (ví dụ: \texttt{10.20.0.z}).
    \item Từ \texttt{vm-tenant-A}, thực hiện ping tới IP nội bộ của \texttt{vm-tenant-B}.
\end{enumerate}
\textbf{Kết quả quan sát được:} Ping \textbf{THẤT BẠI}.\\
\textbf{Giải thích:} Đây là minh chứng rõ ràng cho sự cách ly đa người dùng.
\begin{itemize}
    \item \textbf{Cách ly Layer 2:} Mạng \texttt{netA} và \texttt{netB} sử dụng hai VXLAN ID khác nhau. Traffic của chúng được đóng gói và vận chuyển độc lập trên mạng vật lý, không bao giờ "nhìn" thấy nhau.
    \item \textbf{Cách ly Layer 3:} \texttt{routerA-tenant} là một thực thể ảo riêng, chỉ biết định tuyến cho các mạng của tenant A. Tương tự, \texttt{routerB-tenant} chỉ phục vụ tenant B. Không có bất kỳ đường đi nào được định cấu hình giữa hai router ảo này. Do đó, không có cách nào để gói tin từ mạng của tenant A đến được mạng của tenant B.
\end{itemize}

% ======================================================================
\section{Kết luận}
% ======================================================================
Qua bài lab, chúng ta đã thực hành và hiểu rõ các khái niệm cốt lõi của mạng trong OpenStack:
\begin{itemize}
    \item Sự phân biệt giữa mạng \textbf{Provider} (underlay) do admin quản lý và mạng \textbf{Tenant} (overlay) do người dùng tự tạo.
    \item Vai trò của \textbf{Router ảo} trong việc kết nối các subnet nội bộ và cung cấp đường ra Internet thông qua \textbf{Floating IP} và \textbf{NAT}.
    \item Cơ chế \textbf{cách ly đa người dùng} mạnh mẽ ở cả Layer 2 (VXLAN) và Layer 3 (router ảo độc lập), đảm bảo tính bảo mật và riêng tư cho từng tenant trên cùng một hạ tầng đám mây.
\end{itemize}
Những kiến thức này là nền tảng vững chắc để xây dựng và vận hành các ứng dụng phức tạp trên môi trường OpenStack.

\end{document}
