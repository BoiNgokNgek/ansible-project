
# ANSIBLE PROJECT
## Đề tài 19: Tự động hóa quản trị Windows và Linux bằng Ansible

### 1. Giới thiệu
Dự án sử dụng Ansible để tự động hóa việc cấu hình và quản trị các máy chủ Linux và Windows.

Hệ thống gồm:
- 01 Ansible Control Node (Ubuntu).
- 02 Linux Managed Nodes.
- 01 Windows Managed Node.

### 2. Công nghệ sử dụng
- Ansible: Tự động hóa quản trị hệ thống.
- Ubuntu: Control Node.
- SSH: Kết nối đến Linux Managed Nodes.
- WinRM: Kết nối đến Windows Managed Node.
- Docker: Triển khai ứng dụng web dạng container.
- Nginx: Web server.
- Jinja2: Tạo nội dung trang web theo từng máy chủ.
- Ansible Vault: Mã hóa thông tin mật khẩu.

### 3. Cấu trúc dự án
```text
ansible-project/
├── inventories/
│   └── inventory.ini
├── group_vars/
│   └── windows/
│       └── vault.yml
├── roles/
│   ├── baseline/
│   │   └── tasks/
│   │       └── main.yml
│   ├── linux_web/
│   │   ├── tasks/
│   │   │   └── main.yml
│   │   ├── handlers/
│   │   │   └── main.yml
│   │   └── templates/
│   │       └── index.html.j2
│   └── windows_config/
│       └── tasks/
│           └── main.yml
└── site.yml
```

### 4. Chức năng các Roles

**baseline**
- Cấu hình múi giờ Việt Nam cho Linux.
- Thiết lập thông báo bảo mật trên Linux.
- Cấu hình thông báo bảo mật thông qua Windows Registry.

**linux_web**
- Cài đặt Docker trên các máy Linux.
- Khởi động và kích hoạt dịch vụ Docker.
- Triển khai Nginx Container.
- Sử dụng Jinja2 Template để tạo trang web.

**windows_config**
- Tạo thư mục C:\CompanyData.
- Tạo tệp thông tin trong thư mục.
- Quản lý dịch vụ Windows.

### 5. Chuẩn bị môi trường trên Control Node

Cập nhật Ubuntu:

```bash
sudo apt update
```

Cài đặt Ansible và các thành phần cần thiết:

```bash
sudo apt install -y ansible python3-pip
pip3 install pywinrm
```

Cài đặt các Ansible Collections cần thiết:

```bash
ansible-galaxy collection install community.docker ansible.windows
```

### 6. Kiểm tra kết nối

Kiểm tra kết nối đến các máy Linux:

```bash
ansible linux -i inventories/inventory.ini -m ping
```

Kiểm tra kết nối đến máy Windows:

```bash
ansible windows -i inventories/inventory.ini -m ansible.windows.win_ping
```

### 7. Thực thi Playbook

Di chuyển vào thư mục dự án:

```bash
cd ~/ansible-project
```

Chạy Playbook:

```bash
ansible-playbook -i inventories/inventory.ini site.yml --ask-vault-pass
```

Nhập mật khẩu Ansible Vault khi hệ thống yêu cầu.

### 8. Kiểm thử Idempotence

Sau khi chạy Playbook lần đầu, thực hiện chạy lại:

```bash
ansible-playbook -i inventories/inventory.ini site.yml --ask-vault-pass
```

Mục tiêu kiểm thử:
- Lần chạy đầu tiên: Ansible thực hiện các thay đổi cấu hình cần thiết.
- Lần chạy thứ hai: Các cấu hình đã đúng trạng thái mong muốn, hạn chế thay đổi không cần thiết.
- Kết quả mong đợi: changed = 0 ở lần chạy thứ hai nếu toàn bộ Tasks đã được thiết kế idempotent.

### 9. Kiểm thử khả năng xử lý lỗi

Thực hiện tắt Linux-Node-02 để mô phỏng tình huống máy chủ không thể kết nối.

Quan sát kết quả thực thi của Ansible và ghi nhận trạng thái máy chủ không truy cập được.

### 10. Bảo mật

- Không lưu mật khẩu thật dưới dạng văn bản thường trong GitHub.
- Sử dụng Ansible Vault để mã hóa file chứa thông tin xác thực.
- Không chia sẻ mật khẩu Vault công khai.
- Chỉ sử dụng file Vault đã mã hóa khi đưa mã nguồn lên GitHub.

### 11. Kết luận

Dự án ứng dụng Ansible để tự động hóa việc quản trị các máy chủ Linux và Windows. Việc sử dụng Roles, Playbook, Jinja2 và Ansible Vault giúp tổ chức mã nguồn rõ ràng, hỗ trợ triển khai cấu hình đồng nhất và tăng cường bảo mật thông tin xác thực.
