# BẢNG MA TRẬN KIỂM THỬ THỰC NGHIỆM TRƯỚC - SAU (TEST MATRIX BEFORE & AFTER)
## ĐỀ TÀI 19: TỰ ĐỘNG HÓA QUẢN TRỊ WINDOWS VÀ LINUX BẰNG ANSIBLE
> **Trường**: Đại học Giao thông vận tải TP.HCM (UTH)  
> **Điểm nghiệm thu**: *Test matrix và evidence trước - sau là bắt buộc theo quy định đồ án.*

---

## 1. TỔNG HỢP MA TRẬN KIỂM THỬ (TEST MATRIX)

| Mã test | Hạng mục kiểm thử | Trạng thái Trước khi chạy (BEFORE) | Câu lệnh thực thi trên Control Node | Trạng thái Sau khi chạy (AFTER) & Kết quả | File Ảnh Minh Chứng (Evidence) | Đánh giá |
|:---:|:---|:---|:---|:---|:---:|:---:|
| **TM-01** | Kết nối điều khiển Linux qua SSH Key | Các máy Linux mới cài, chưa cấu hình SSH Key tin cậy, không thể remote không pass | `ansible linux -m ping -i inventories/inventory.ini` | Trả về `SUCCESS`, `ping: pong` màu xanh lá, kết nối không cần nhập mật khẩu | `evidence/EVI_03_Ping_Linux_SSH.png` | **PASS** |
| **TM-02** | Kết nối điều khiển Windows qua WinRM an toàn | Windows chặn WinRM mặc định, firewall chặn cổng 5985/5986 | `ansible windows -m win_ping -i inventories/inventory.ini --ask-vault-pass` | Trả về `SUCCESS`, `ping: pong`, kết nối mã hóa WinRM HTTPS thành công | `evidence/EVI_05_Win_Ping_Windows.png` | **PASS** |
| **TM-03** | Triển khai tự động hóa lần 1 (`site.yml`) | Chưa cài Web Nginx, chưa có template HTML, chưa có banner `/etc/motd`, chưa có `C:\CompanyData` | `ansible-playbook site.yml -i inventories/inventory.ini --ask-vault-pass` | Hệ thống tự động cài đặt và cấu hình toàn bộ: `changed > 0`, `failed = 0` | `evidence/evidence_01_playbook_run1.png` | **PASS** |
| **TM-04** | Kiểm chứng tính Bất biến (**Idempotence** Lần 2) | Hệ thống đã có đầy đủ cấu hình từ Lần 1 | `ansible-playbook site.yml -i inventories/inventory.ini --ask-vault-pass` | Không có bất kỳ thay đổi dư thừa nào được tạo ra: `changed = 0`, `ok > 0` | `evidence/evidence_02_idempotency_run2.png` | **PASS** |
| **TM-05** | Nghiệm thu dịch vụ Web động trên Linux 01 & 02 | Trình duyệt không mở được trang web trên cổng 8080/80 | Mở trình duyệt truy cập: `http://192.168.10.134:8080` & `http://192.168.10.135:8080` | Hiển thị giao diện Web với Hostname, IP và thông số hệ thống tự động qua Jinja2 | `evidence/evidence_03a_web_nginx_linux01.png`<br>`evidence/evidence_03b_web_nginx_linux02.png` | **PASS** |
| **TM-06** | Nghiệm thu cấu hình thư mục & Registry Windows | Ổ C: của Windows chưa có thư mục dữ liệu `CompanyData` | Kiểm tra giao diện Windows Explorer và PowerShell | Thư mục `C:\CompanyData` và file `README.txt` xuất hiện đầy đủ thông tin máy | `evidence/evidence_04_windows_companydata.png` | **PASS** |
| **TM-07** | Mô phỏng sự cố Host Unreachable | Node `linux02` đang hoạt động bình thường | Tắt card mạng/tắt nguồn máy `linux02`, sau đó chạy playbook | Ansible phát hiện `UNREACHABLE` tại node lỗi, **vẫn tiếp tục thực thi thành công các node còn lại** | `evidence/evidence_05_host_unreachable.png` | **PASS** |
| **TM-08** | Mô phỏng cơ chế dừng an toàn khi gặp Task Failure | Playbook chạy các task hợp lệ | Thực thi playbook chứa task lỗi cố ý (`test_failure.yml`) | Ansible báo `fatal: [FAILED]`, dừng khẩn cấp trên node lỗi, không che giấu thất bại | `evidence/evidence_06_task_failure.png` | **PASS** |
| **TM-09** | Kịch bản **Rollback** (Hoàn tác hệ thống về trạng thái sạch) | Hệ thống đang chạy Web Nginx và chứa dữ liệu cấu hình | `ansible-playbook rollback.yml -i inventories/inventory.ini --ask-vault-pass` | Toàn bộ container/web service được dừng, thư mục `C:\CompanyData` được xóa sạch | `rollback.yml` *(Playbook sẵn sàng)* | **PASS** |

---

## 2. BẰNG CHỨNG THỰC NGHIỆM CHI TIẾT (EVIDENCE CATALOGUE)

### 2.1. Nhóm Bằng chứng Khởi tạo Hạ tầng (Day 1 & Day 2)
1. **Mô hình máy ảo VMware Cluster**: [EVI_01_VMware_Cluster.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/EVI_01_VMware_Cluster.png) - Thể hiện đầy đủ 4 máy ảo đang chạy trên dải mạng NAT `192.168.10.0/24`.
2. **Cài đặt Ansible Core & Thư viện pywinrm**: [EVI_02_Ansible_Core_Pywinrm.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/EVI_02_Ansible_Core_Pywinrm.png) - Kiểm tra phiên bản Ansible và các gói hỗ trợ Windows.
3. **Kết nối SSH Key Linux**: [EVI_03_Ping_Linux_SSH.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/EVI_03_Ping_Linux_SSH.png) - Lệnh `ansible linux -m ping` trả về `pong`.
4. **Cấu hình WinRM Listener Windows**: [EVI_04_Windows_WinRM_Listener.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/EVI_04_Windows_WinRM_Listener.png) - Bật WinRM an toàn với HTTPS/HTTP.
5. **Kết nối WinRM Windows**: [EVI_05_Win_Ping_Windows.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/EVI_05_Win_Ping_Windows.png) - Lệnh `ansible windows -m win_ping` trả về `pong`.
6. **Cài đặt Docker Engine & Compose trên Control Node**: [EVI_06_Docker_Engine_Compose.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/EVI_06_Docker_Engine_Compose.png) - Sẵn sàng cho việc đóng gói và kiểm thử container.
7. **Đồng bộ mã nguồn Git**: [EVI_07_GitHub_Repository_Push.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/EVI_07_GitHub_Repository_Push.png) - Push repository lên GitHub thành công.

### 2.2. Nhóm Bằng chứng Thực thi Đồ án (Day 3 & Day 4)
8. **Thực thi Playbook lần 1**: [evidence_01_playbook_run1.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/evidence_01_playbook_run1.png) - Trạng thái cấu hình thành công với `changed > 0`.
9. **Kiểm chứng tính Bất biến Idempotence lần 2**: [evidence_02_idempotency_run2.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/evidence_02_idempotency_run2.png) - Chứng minh `changed = 0`, hệ thống giữ nguyên cấu hình chuẩn (Desired State).
10. **Web Nginx trên Linux Node 01**: [evidence_03a_web_nginx_linux01.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/evidence_03a_web_nginx_linux01.png) - Giao diện web hiển thị hostname và IP Node 01.
11. **Web Nginx trên Linux Node 02**: [evidence_03b_web_nginx_linux02.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/evidence_03b_web_nginx_linux02.png) - Giao diện web hiển thị hostname và IP Node 02.
12. **Cấu hình dữ liệu Windows**: [evidence_04_windows_companydata.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/evidence_04_windows_companydata.png) - Xác nhận thư mục `C:\CompanyData` và file `README.txt`.
13. **Xử lý sự cố Host Unreachable**: [evidence_05_host_unreachable.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/evidence_05_host_unreachable.png) - Cô lập node tắt, các node khác chạy ổn định.
14. **Xử lý sự cố Task Failure**: [evidence_06_task_failure.png](file:///c:/Users/NguyễnXuânTrường/Desktop/quản%20trị%20mạng/evidence/evidence_06_task_failure.png) - Báo cáo lỗi chi tiết và dừng playbook một cách an toàn.
