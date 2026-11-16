# ĐỒ ÁN QUẢN TRỊ MẠNG / QUẢN TRỊ HỆ THỐNG (UTH)
# ĐỀ TÀI 19: TỰ ĐỘNG HÓA QUẢN TRỊ WINDOWS VÀ LINUX BẰNG ANSIBLE

> **Cơ sở đào tạo**: Trường Đại học Giao thông vận tải TP.HCM (UTH)  
> **Khoa**: Công nghệ thông tin  
> **Mức độ đề tài**: Nâng cao  
> **Mô hình triển khai**: 01 Ansible Control Node (Ubuntu), 02 Linux Managed Nodes (Ubuntu), 01-02 Windows Managed Nodes (Windows Server 2022).

---

## 📌 1. TỔNG QUAN KIẾN TRÚC HỆ THỐNG

Dự án áp dụng mô hình **Cơ sở hạ tầng dưới dạng mã (Infrastructure as Code - IaC)** nhằm quản lý cấu hình tập trung, đồng bộ và có khả năng chạy lặp lại (Idempotent) trên môi trường hệ điều hành hỗn hợp (Heterogeneous OS).

```mermaid
flowchart TD
    subgraph ControlNode["Ansible Control Node (192.168.10.132)"]
        ACN["Ansible Core 2.14+\nPython 3.10 + pywinrm\nDocker Engine + Git"]
    end

    subgraph LinuxCluster["Linux Managed Nodes (SSH Key)"]
        L1["Linux-Node-01\n192.168.10.134\n(Nginx Web / Port 8080)"]
        L2["Linux-Node-02\n192.168.10.135\n(Nginx Web / Port 8080)"]
    end

    subgraph WindowsCluster["Windows Managed Nodes (WinRM HTTPS)"]
        W1["Windows-Node-01\n192.168.10.130\n(C:\\CompanyData / Policies)"]
    end

    ACN -->|"SSH (Cổng 22 / Key Pair)"| L1
    ACN -->|"SSH (Cổng 22 / Key Pair)"| L2
    ACN -->|"WinRM (Cổng 5986 / NTLM)"| W1
```

---

## 📂 2. CẤU TRÚC THƯ MỤC DỰ ÁN (ANSIBLE DIRECTORY LAYOUT)

```text
ansible-project/
├── inventories/
│   ├── inventory.ini             # File cấu hình host thực tế (chứa biến Vault)
│   └── inventory.example         # File inventory mẫu đã ẩn thông tin nhạy cảm
├── group_vars/
│   └── windows/
│       └── vault.yml             # Mật khẩu Windows được mã hóa bằng Ansible Vault
├── roles/
│   ├── baseline/                 # Role 1: Cấu hình chung cho cả 2 OS
│   │   └── tasks/
│   │       ├── main.yml          # Điều phối nhận diện OS
│   │       ├── linux.yml         # Timezone Việt Nam, banner /etc/motd
│   │       └── windows.yml       # Timezone, chính sách Legal Notice Registry
│   ├── linux_web/                # Role 2: Cài đặt dịch vụ Web trên Linux
│   │   ├── tasks/main.yml        # Cài Nginx, kích hoạt systemd
│   │   ├── templates/
│   │   │   └── index.html.j2     # Template Jinja2 sinh trang web động
│   │   └── handlers/
│   │       └── main.yml          # Handler tự động restart service khi có đổi mới
│   └── windows_config/           # Role 3: Quản trị cấu hình Windows
│       └── tasks/main.yml        # Tạo thư mục C:\CompanyData, kiểm tra service
├── evidence/                     # Trọn bộ 14 ảnh minh chứng kết quả nghiệm thu
├── site.yml                      # Playbook chính triển khai toàn bộ hệ thống
├── rollback.yml                  # Playbook hoàn tác cấu hình (Rollback to Clean State)
├── test_failure.yml              # Playbook mô phỏng lỗi tác vụ (Task Failure)
├── TEST_MATRIX_BEFORE_AFTER.md   # Bảng Ma trận Kiểm thử nghiệm thu Trước - Sau
└── README.md                     # Tài liệu hướng dẫn đồ án
```

---

## ⚙️ 3. YÊU CẦU MÔI TRƯỜNG & CHUẨN BỊ

### 3.1. Trên Ansible Control Node
```bash
sudo apt update
sudo apt install -y python3-pip git docker.io docker-compose
pip3 install ansible pywinrm
```

### 3.2. Cấu hình bảo mật bí mật (Ansible Vault)
Mật khẩu quản trị hệ thống được bảo vệ tuyệt đối bằng cơ chế **AES256** của Ansible Vault:
```bash
# Xem nội dung file vault đã mã hóa:
ansible-vault view group_vars/windows/vault.yml

# Chỉnh sửa file vault:
ansible-vault edit group_vars/windows/vault.yml
```

---

## 🚀 4. QUY TRÌNH THỰC THI & NGHIỆM THU ĐỒ ÁN

### Bước 1: Kiểm tra kết nối đa nền tảng (Ad-hoc Commands)
```bash
# Kiểm tra kết nối SSH tới toàn bộ cụm Linux:
ansible linux -m ping -i inventories/inventory.ini

# Kiểm tra kết nối WinRM tới máy chủ Windows:
ansible windows -m win_ping -i inventories/inventory.ini --ask-vault-pass
```

### Bước 2: Kiểm tra cú pháp (Syntax Check) & Check Mode
```bash
# Kiểm tra lỗi cú pháp YAML:
ansible-playbook site.yml -i inventories/inventory.ini --syntax-check --ask-vault-pass

# Chạy thử nghiệm giả lập (Dry Run / Check Mode):
ansible-playbook site.yml -i inventories/inventory.ini --check --ask-vault-pass
```

### Bước 3: Triển khai Lần 1 (Deployment Run 1)
```bash
ansible-playbook site.yml -i inventories/inventory.ini --ask-vault-pass
```
*Kết quả kỳ vọng*: `changed > 0`, dịch vụ Web Nginx khởi chạy, thư mục `C:\CompanyData` được tạo.

### Bước 4: Kiểm chứng tính Bất biến Lần 2 (Idempotence Run 2)
Chạy lại chính xác câu lệnh trên:
```bash
ansible-playbook site.yml -i inventories/inventory.ini --ask-vault-pass
```
*Kết quả kỳ vọng*: `changed = 0`, toàn bộ tác vụ trả về màu xanh lá (`ok > 0`), chứng minh cấu hình giữ nguyên trạng thái mong muốn (Desired State) mà không sinh lỗi.

### Bước 5: Kịch bản Hoàn tác (Rollback to Clean State)
Khi cần khôi phục hệ thống về trạng thái sạch:
```bash
ansible-playbook rollback.yml -i inventories/inventory.ini --ask-vault-pass
```
*Tác vụ hoàn tất*: Dừng Nginx, gỡ container, dọn dẹp file web, xóa thư mục `C:\CompanyData`.

---

## 🛡️ 5. MÔ PHỎNG VÀ XỬ LÝ SỰ CỐ

1. **Host Unreachable**: Tắt máy ảo `linux02` và chạy playbook. Ansible cô lập máy bị mất kết nối và tiếp tục cấu hình thành công các node còn lại.
2. **Task Failure**: Chạy `ansible-playbook test_failure.yml`. Ansible dừng khẩn cấp tại task lỗi, in rõ mã lỗi và lý do, đảm bảo không che giấu lỗi hệ thống.

---

## 👥 6. THÀNH VIÊN THỰC HIỆN DỰ ÁN
* **Thành viên 1**: Quản trị Hạ tầng VMware, Cấu hình Mạng & Thiết lập WinRM/SSH.
* **Thành viên 2**: Lập trình Ansible Roles, Jinja2 Template, Docker Container & Ansible Vault.
* **Thành viên 3**: Báo cáo Kỹ thuật, Lập Ma trận Kiểm thử (Test Matrix) & Đóng gói Tài liệu.
