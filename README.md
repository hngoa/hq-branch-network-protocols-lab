# Thiết kế & Triển khai Mạng Doanh nghiệp HQ – Branch Đa Giao thức (EIGRP, OSPF, PPP, GRE, L2 Switching)

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-Simulation-1BA0D7?logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-EIGRP%20%E2%86%94%20Multi--Area%20OSPF-blue)
![WAN](https://img.shields.io/badge/WAN-PPP%20(PAP%20%26%20CHAP)%20%7C%20GRE%20Tunnel-purple)
![Switching](https://img.shields.io/badge/Layer%202-VTP%20%7C%20Rapid%20PVST%2B%20%7C%20LACP-success)
![Security](https://img.shields.io/badge/Security-SSH%20%7C%20NAT%2FPAT%20%7C%20ACL-critical)

Đồ án cá nhân cuối kỳ môn **Giao thức và Mạng máy tính** tại **Trường Đại học Tôn Đức Thắng (TDTU)** — thiết kế và cấu hình hoàn chỉnh hệ thống mạng doanh nghiệp kết nối **Trụ sở chính (HQ)**, **Chi nhánh (Branch)** và **Internet** bằng Cisco IOS trên **Cisco Packet Tracer**.

> **File mô phỏng Cisco Packet Tracer:** [`52300199.pkt`](52300199.pkt)

---

## Điểm nổi bật kỹ thuật

- **Quy hoạch IPv4 bằng VLSM:** Chia dải địa chỉ tối ưu theo đúng số lượng host cho 6 VLAN tại HQ (`10.0.0.0/8`), 5 mạng Loopback tại Branch (`172.16.0.0/16`), các liên kết WAN `/30` và mạng xương sống Branch `/29`.
- **WAN Encapsulation & Tunneling:**
  - Cấu hình đường truyền Serial **PPP xác thực PAP** (`R7 ↔ R6`) và **PPP xác thực CHAP** (`R7 ↔ R8`).
  - Thiết lập đường hầm **GRE Tunnel (`Tunnel1: 10.255.255.0/30`)** trực tiếp giữa `R6` và `R8` bắc qua `R7`.
- **Định tuyến đa giao thức & Route Redistribution 2 chiều:**
  - Triển khai **EIGRP AS 100** tại HQ và **Multi-Area OSPF** (Area 0, 1, 2, 3) tại Branch.
  - Cấu hình **ASBR `R5`** thực hiện **Redistribution 2 chiều (OSPF ↔ EIGRP)**, quảng bá **Default Route** sang cả hai miền (`default-information originate` & `redistribute static`) và khóa các cổng thừa bằng **`passive-interface default`**.
- **Chuyển mạch Layer 2 nâng cao (HQ Switch Fabric `S1`–`S4`):**
  - Đồng bộ VLAN tự động bằng **VTP** (`S1` Server / `S2–S4` Client, domain `TDTU`, bật `vtp pruning`).
  - Gộp băng thông & dự phòng vòng 4 switch bằng **LACP EtherChannel (`channel-group 1..4 mode active`)**.
  - Tăng tốc hội tụ với **Rapid PVST+** kết hợp **cân bằng tải Root Bridge** (`S1` làm Root cho VLAN 10/20/30; `S2` làm Root cho VLAN 40/50/60 với `priority 4096`).
  - Định tuyến liên VLAN bằng **Router-on-a-Stick** trên `R4` (`Fa0/0.10`–`Fa0/0.60`, `VLAN 60` làm Native/Management VLAN).
- **Dịch vụ mạng & Bảo mật nhiều lớp:**
  - **DHCP Server tập trung (`R4`)** cấp IP cho VLAN 10–40 và kết hợp **DHCP Relay (`ip helper-address 10.0.60.1`)** trên `R6`, `R8` để cấp IP cho `LAN6` và `LAN8`.
  - **NAT Overload (PAT)** trên `ACCESS` cho toàn mạng ra Internet và **Static NAT (Port Forwarding)** public Web Server (`10.0.50.2`) ra cổng **HTTP (`80`)** & **HTTPS (`443`)**.
  - **Extended ACL 101** cô lập hoàn toàn `VLAN 40 GUEST` khỏi toàn bộ tài nguyên nội bộ HQ/Branch nhưng vẫn cho phép đi Internet.
  - **SSH quản trị từ xa** (RSA 1024-bit, `VLAN 60`) kết hợp **Standard ACL 1 (`access-class 1 in`)** trên `line vty` chỉ cho phép `VLAN 50 SERVERS` SSH vào các Switch.

---

## Sơ đồ Topology 3 Phân khu

### 1. Khu vực Trụ sở chính (HQ – `10.0.0.0/8`, EIGRP AS 100)
![Sơ đồ khu vực HQ](images/topology/topology_hq.png)

### 2. Khu vực Chi nhánh (Branch – `172.16.0.0/16`, Multi-Area OSPF)
![Sơ đồ khu vực Branch](images/topology/topology_branch.png)

### 3. Khu vực biên HQ – Branch & Kết nối Internet (`R5` & `ACCESS`)
![Sơ đồ khu vực biên R5 và ACCESS](images/topology/topology_border.png)

---

## Quy hoạch địa chỉ IP (VLSM) & Vai trò thiết bị

### Bảng phân chia VLAN tại HQ (`10.0.0.0/8`)

| VLAN | Tên VLAN | Số Host yêu cầu | Subnet | Subnet Mask | Dải IP khả dụng | Gateway (`R4`) |
| :---: | :--- | :---: | :--- | :--- | :--- | :--- |
| **10** | `UNIT1` | 200 | `10.0.10.0/24` | `255.255.255.0` | `10.0.10.2 – 10.0.10.254` | `10.0.10.1` |
| **20** | `UNIT2` | 300 | `10.0.20.0/23` | `255.255.254.0` | `10.0.20.2 – 10.0.21.254` | `10.0.20.1` |
| **30** | `UNIT3` | 100 | `10.0.30.0/25` | `255.255.255.128` | `10.0.30.2 – 10.0.30.126` | `10.0.30.1` |
| **40** | `GUEST` | 50 | `10.0.40.0/26` | `255.255.255.192` | `10.0.40.2 – 10.0.40.62` | `10.0.40.1` |
| **50** | `SERVERS` | 10 | `10.0.50.0/28` | `255.255.255.240` | `10.0.50.2 – 10.0.50.14` | `10.0.50.1` |
| **60** | `Management (Native)` | 20 | `10.0.60.0/27` | `255.255.255.224` | `10.0.60.2 – 10.0.60.30` | `10.0.60.1` |

### Bảng phân chia mạng tại Branch (`172.16.0.0/16`) & Các liên kết WAN / Tunnel

| Khu vực / Thiết bị | Interface / Liên kết | OSPF Area / Ghi chú | Subnet | IP cụ thể |
| :--- | :--- | :--- | :--- | :--- |
| **Branch Backbone** | `R1, R2, R3, R5 (Fa0/0)` qua `S5 (VLAN 99)` | OSPF Area 0 | `172.16.100.0/29` | `.1` (R1), `.2` (R2), `.3` (R3), `.4` (R5) |
| **R1** | `Lo0` (500 host) / `Lo1` (300 host) | OSPF Area 1 | `172.16.0.0/23`, `172.16.2.0/23` | `172.16.0.1`, `172.16.2.1` |
| **R2** | `Lo0` (100 host) | OSPF Area 2 | `172.16.4.0/25` | `172.16.4.1` |
| **R3** | `Lo0` (200 host) / `Lo1` (100 host) | OSPF Area 3 | `172.16.5.0/24`, `172.16.6.0/25` | `172.16.5.1`, `172.16.6.1` |
| **PPP (PAP)** | `R6 (Se0/3/0) ↔ R7 (Se0/3/0)` | WAN PPP PAP | `200.0.100.0/30` | `.1` (R6), `.2` (R7) |
| **PPP (CHAP)** | `R8 (Se0/3/0) ↔ R7 (Se0/3/1)` | WAN PPP CHAP | `200.0.100.4/30` | `.5` (R8), `.6` (R7) |
| **GRE Tunnel** | `R6 (Tunnel1) ↔ R8 (Tunnel1)` | Đường hầm qua R7 | `10.255.255.0/30` | `.1` (R6), `.2` (R8) |
| **LAN từ xa** | `R6 (Fa0/0)` / `R8 (Fa0/0)` | Nhận IP qua DHCP Relay | `192.168.6.0/24`, `192.168.8.0/24` | `192.168.6.1`, `192.168.8.1` |
| **Biên & Internet** | `R5 ↔ ACCESS` / `ACCESS ↔ INTERNET` | WAN biên & Public | `200.0.100.8/30`, `100.100.100.0/30` | `.9/.10`, `.2` (ACCESS) / `.1` (INTERNET) |
| **Thiết bị HQ** | `S1–S4 (VLAN 60)`, `Web Server`, `PC3`, `PC4` | Quản trị & Server | `/27` (VLAN 60), `/28` (VLAN 50) | `S1–S4: .60.2–.5`, `Web: .50.2`, `PC4: .50.5`, `PC3: .60.11` |

---

## Chi tiết cấu hình hệ thống (Cisco IOS)

### 1. Kết nối WAN PPP (PAP & CHAP) và Đường hầm GRE Tunnel

<details>
<summary><strong>Xem cấu hình PPP PAP (R7 ↔ R6), PPP CHAP (R7 ↔ R8) và GRE Tunnel (R6 ↔ R8)</strong></summary>

```cisco
! === PPP PAP giữa R7 và R6 ===
! R7
username R6 password 52300199
interface Serial0/3/0
 encapsulation ppp
 ppp authentication pap
 ppp sent-username R7 password 52300199

! R6
username R7 password 52300199
interface Serial0/3/0
 encapsulation ppp
 ppp authentication pap
 ppp sent-username R6 password 52300199

! === PPP CHAP giữa R7 và R8 ===
! R7
username R8 password 52300199
interface Serial0/3/1
 encapsulation ppp
 ppp authentication chap

! R8
username R7 password 52300199
interface Serial0/3/0
 encapsulation ppp
 ppp authentication chap

! === GRE Tunnel giữa R6 và R8 ===
! R6
interface Tunnel1
 ip address 10.255.255.1 255.255.255.252
 tunnel source Serial0/3/0
 tunnel destination 200.0.100.5
 no shutdown

! R8
interface Tunnel1
 ip address 10.255.255.2 255.255.255.252
 tunnel source Serial0/3/0
 tunnel destination 200.0.100.1
 no shutdown
```

</details>

### 2. Định tuyến động EIGRP (HQ), Multi-Area OSPF (Branch) & Redistribution 2 chiều trên `R5`

```cisco
! R5 (ASBR biên giữa HQ và Branch)
ip route 0.0.0.0 0.0.0.0 200.0.100.10

router ospf 1
 router-id 5.5.5.5
 passive-interface default
 no passive-interface FastEthernet0/0
 network 172.16.100.0 0.0.0.7 area 0
 default-information originate
 redistribute eigrp 100 subnets

router eigrp 100
 passive-interface default
 no passive-interface FastEthernet0/1
 network 10.0.0.0 0.255.255.255
 redistribute static
 redistribute ospf 1 metric 10000 100 255 1 1500
```

<details>
<summary><strong>Xem cấu hình EIGRP (R4, R6, R7, R8) và Multi-Area OSPF (R1, R2, R3)</strong></summary>

```cisco
! === HQ: EIGRP AS 100 ===
! R4
router eigrp 100
 network 10.0.0.0 0.255.255.255

! R7
router eigrp 100
 network 10.0.0.0 0.255.255.255
 network 200.0.100.0 0.0.0.3
 network 200.0.100.4 0.0.0.3

! R6
router eigrp 100
 network 200.0.100.0 0.0.0.3
 network 192.168.6.0 0.0.0.255

! R8
router eigrp 100
 network 200.0.100.4 0.0.0.3
 network 192.168.8.0 0.0.0.255

! === Branch: Multi-Area OSPF (qua Switch S5 - VLAN 99) ===
! R1
router ospf 1
 router-id 1.1.1.1
 network 172.16.0.0 0.0.1.255 area 1
 network 172.16.2.0 0.0.1.255 area 1
 network 172.16.100.0 0.0.0.7 area 0

! R2
router ospf 1
 router-id 2.2.2.2
 network 172.16.4.0 0.0.0.127 area 2
 network 172.16.100.0 0.0.0.7 area 0

! R3
router ospf 1
 router-id 3.3.3.3
 network 172.16.5.0 0.0.0.255 area 3
 network 172.16.6.0 0.0.0.127 area 3
 network 172.16.100.0 0.0.0.7 area 0
```

</details>

### 3. Chuyển mạch Layer 2: LACP EtherChannel, Rapid PVST+, Root Bridge, VTP, SSH & Router-on-a-Stick

<details>
<summary><strong>Xem cấu hình S1–S4 (EtherChannel, Rapid PVST+, VTP, SSH) và Router-on-a-Stick trên R4</strong></summary>

```cisco
! === LACP EtherChannel (S1: Grp 1,2 | S2: Grp 1,3 | S3: Grp 2,4 | S4: Grp 3,4) ===
interface range fa0/23-24
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk

! === Rapid PVST+ & Root Bridge Load Balancing ===
! Trên cả S1–S4:
spanning-tree mode rapid-pvst
! Trên S1 (Root cho VLAN 10, 20, 30):
spanning-tree vlan 10,20,30 priority 4096
! Trên S2 (Root cho VLAN 40, 50, 60):
spanning-tree vlan 40,50,60 priority 4096

! === VTP Domain TDTU ===
! S1 (Server)                          | ! S2, S3, S4 (Client)
vtp mode server                        | vtp mode client
vtp domain TDTU                        | vtp domain TDTU
vtp password tdtu123                   | vtp password tdtu123
vtp pruning                            |

! === Quản trị từ xa SSH trên S1–S4 (VLAN 60: 10.0.60.2–.5/27) ===
ip domain-name tdtu.local
username admin privilege 5 secret tdtu123
crypto key generate rsa   ! 1024 bit
interface vlan 60
 ip address 10.0.60.<2..5> 255.255.255.224
 no shutdown
ip default-gateway 10.0.60.1
line vty 0 15
 login local
 transport input ssh

! === Router-on-a-Stick trên R4 ===
interface Fa0/0
 no shutdown
interface Fa0/0.10
 encapsulation dot1Q 10
 ip address 10.0.10.1 255.255.255.0
interface Fa0/0.20
 encapsulation dot1Q 20
 ip address 10.0.20.1 255.255.254.0
interface Fa0/0.30
 encapsulation dot1Q 30
 ip address 10.0.30.1 255.255.255.128
interface Fa0/0.40
 encapsulation dot1Q 40
 ip address 10.0.40.1 255.255.255.192
interface Fa0/0.50
 encapsulation dot1Q 50
 ip address 10.0.50.1 255.255.255.240
interface Fa0/0.60
 encapsulation dot1Q 60 native
 ip address 10.0.60.1 255.255.255.224
```

</details>

### 4. NAT Overload / Port Forwarding (`ACCESS`), DHCP & Relay (`R4`, `R6`, `R8`), và ACL Bảo mật

<details>
<summary><strong>Xem cấu hình NAT/PAT, DHCP Server/Relay và ACL (GUEST & VTY SSH)</strong></summary>

```cisco
! === NAT Overload & Port Forwarding HTTP/HTTPS trên ACCESS ===
access-list 1 permit 10.0.0.0 0.255.255.255
access-list 1 permit 172.16.0.0 0.0.255.255
access-list 1 permit 192.168.6.0 0.0.0.255
access-list 1 permit 192.168.8.0 0.0.0.255
ip nat inside source list 1 interface FastEthernet0/0 overload
ip nat inside source static tcp 10.0.50.2 80 100.100.100.2 80
ip nat inside source static tcp 10.0.50.2 443 100.100.100.2 443
interface Fa0/0 -> ip nat outside
interface Se0/3/0 -> ip nat inside

! === DHCP Server tập trung trên R4 (6 Pools: VLAN 10–40, LAN_R6, LAN_R8) ===
ip dhcp excluded-address 10.0.10.1
ip dhcp excluded-address 10.0.20.1
ip dhcp excluded-address 10.0.30.1
ip dhcp excluded-address 10.0.40.1
ip dhcp excluded-address 192.168.6.1
ip dhcp excluded-address 192.168.8.1
! (Cấu hình 6 pool VLAN10, VLAN20, VLAN30, VLAN40, LAN_R6, LAN_R8)

! === DHCP Relay trên R6 & R8 ===
interface FastEthernet0/0
 ip helper-address 10.0.60.1

! === Extended ACL 101 trên R4: Cô lập VLAN 40 GUEST khỏi HQ/Branch, chỉ cho ra Internet ===
access-list 101 deny ip 10.0.40.0 0.0.0.63 10.0.10.0 0.0.0.255
access-list 101 deny ip 10.0.40.0 0.0.0.63 10.0.20.0 0.0.1.255
access-list 101 deny ip 10.0.40.0 0.0.0.63 10.0.30.0 0.0.0.127
access-list 101 deny ip 10.0.40.0 0.0.0.63 10.0.50.0 0.0.0.15
access-list 101 deny ip 10.0.40.0 0.0.0.63 172.16.0.0 0.0.255.255
access-list 101 deny ip 10.0.40.0 0.0.0.63 192.168.6.0 0.0.0.255
access-list 101 deny ip 10.0.40.0 0.0.0.63 192.168.8.0 0.0.0.255
access-list 101 permit ip 10.0.40.0 0.0.0.63 any
interface Fa0/0.40
 ip access-group 101 in

! === Standard ACL 1 trên các Switch S1–S4: Chỉ cho VLAN 50 SERVERS SSH quản trị ===
access-list 1 permit 10.0.50.0 0.0.0.15
access-list 1 deny any
line vty 0 4
 access-class 1 in
```

</details>

---

## Kết quả kiểm thử & Minh chứng thực nghiệm

Toàn bộ 36 ảnh kiểm thử được lưu tại [`images/`](images/). Dưới đây là tóm tắt kết quả và các ảnh tiêu biểu:

| Hạng mục kiểm thử | Lệnh / Kịch bản | Kết quả đạt được |
| :--- | :--- | :--- |
| **PPP (PAP/CHAP) & GRE** | Ping `10.255.255.1` / `.2` qua `Tunnel1` | Xác thực PPP thành công; ping 2 chiều trên GRE Tunnel đạt `100% (5/5)` |
| **EIGRP & OSPF Redistribution** | `show ip eigrp neighbors`, `show ip ospf neighbor`, `show ip route` | `R4` học tuyến OSPF dạng `D EX [170/...]` & `D*EX 0.0.0.0/0`; `R1` học tuyến HQ dạng `O E2 [110/20]` & `O*E2 0.0.0.0/0` |
| **LACP EtherChannel** | `show etherchannel` trên `S1`–`S4` | Các nhóm `Group 1–4` chạy đúng giao thức `LACP`, đủ 2 cổng/Port-Channel |
| **NAT Overload & Port Forwarding** | Ping Internet từ `PC0`/`PC1`; mở `http://` & `https://100.100.100.2` từ `INTERNET` | Ping ra Internet thông suốt; máy ngoài Internet truy cập Web Server VLAN 50 qua cả HTTP (`80`) và HTTPS (`443`) |
| **DHCP & DHCP Relay** | Xin IP động trên VLAN 10, VLAN 20 và `PC1` (LAN R8) | `PC1` nhận đúng `192.168.8.2/24`, Gateway `192.168.8.1` qua DHCP Relay từ `R4` |
| **Extended ACL 101 (GUEST)** | Từ `VLAN 40 GUEST` ping `100.100.100.1` và `10.0.20.3` | Ping Internet thành công `0% loss`; ping nội bộ HQ bị chặn `Destination host unreachable` (`100% loss`) |
| **VTY ACL 1 (SSH Policy)** | SSH vào `S1 (10.0.60.2)` từ `PC4` (VLAN 50) vs `PC2` (VLAN khác) | `PC4` đăng nhập `S1>` thành công; `PC2` bị ngắt phiên ngay lập tức (`Session Terminated`) |

### Một số ảnh minh chứng tiêu biểu

#### 1. Đường hầm GRE Tunnel & Bảng định tuyến Redistribution 2 chiều (`R4` học `D EX` & `R1` học `O E2`)
![Ping GRE Tunnel trên R6](images/gre/gre_ping_r6_to_r8.png)
![Bảng định tuyến EIGRP nhận tuyến OSPF trên R4](images/routing/route_r4.png)
![Bảng định tuyến OSPF nhận tuyến EIGRP trên R1](images/routing/route_r1.png)

#### 2. LACP EtherChannel (`S1`) & Cấp phát IP qua DHCP Relay (`PC1` – LAN R8)
![Trạng thái LACP EtherChannel trên S1](images/switching/etherchannel_s1.png)
![PC1 nhận IP qua DHCP Relay từ R4](images/dhcp/dhcp_relay_lan8.png)

#### 3. NAT Port Forwarding (HTTP/HTTPS) & Bảo mật ACL (Cô lập GUEST + Giới hạn SSH cho VLAN 50)
![Truy cập HTTPS từ Internet vào Web Server VLAN 50](images/nat/nat_web_https.png)
![GUEST ra Internet thành công nhưng bị chặn ping vào HQ](images/acl/acl_guest_isolation.png)
![PC4 thuộc VLAN 50 SSH vào S1 thành công](images/acl/acl_ssh_1.png)
![PC2 thuộc VLAN khác bị chặn SSH bởi VTY ACL](images/acl/acl_ssh_2.png)

---

## Cấu trúc kho lưu trữ

```text
.
├── README.md                  # Tài liệu tổng hợp kiến trúc, VLSM, cấu hình Cisco IOS & kiểm thử
├── 52300199.pkt               # File mô phỏng hoàn chỉnh trên Cisco Packet Tracer
└── images/                    # 36 ảnh sơ đồ & minh chứng trích xuất trực tiếp từ quá trình kiểm thử
    ├── topology/              # Sơ đồ HQ, Branch và khu vực biên R5 – ACCESS
    ├── gre/                   # Kiểm thử ping trên GRE Tunnel (R6 ↔ R8)
    ├── routing/               # Neighbor & bảng định tuyến EIGRP, OSPF, Redistribution 2 chiều
    ├── switching/             # Trạng thái LACP EtherChannel và SSH quản trị Switch
    ├── nat/                   # Ping Internet (PAT) và truy cập Web HTTP/HTTPS (Port Forwarding)
    ├── dhcp/                  # Cấp phát IP cho VLAN 10, VLAN 20 và LAN R8 qua DHCP Relay
    └── acl/                   # Kiểm thử cô lập VLAN GUEST và giới hạn SSH cho VLAN SERVERS
```

---

## Tác giả
- **Nguyễn Minh Hưng (`52300199`)** — Thực hiện cá nhân (Thiết kế topology, VLSM, cấu hình toàn bộ Router/Switch/Server và kiểm thử)
  - Chuyên ngành: Mạng máy tính và Truyền thông dữ liệu – Đại học Tôn Đức Thắng (TDTU)
  - Giảng viên hướng dẫn: **ThS. Lê Viết Thanh**
  - GitHub: [@hngoa](https://github.com/hngoa)
