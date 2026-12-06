# Hybrid Infrastructure Automation with Ansible (Windows AD & Linux Services)

> **Infrastructure as Code (IaC)** project automating provisioning, configuration management, idempotency verification, and rollback across heterogeneous **Linux (Ubuntu)** and **Windows Server 2022 (Active Directory)** environments using **Ansible**.

---

## 1. Architecture Overview

The project follows a centralized control-node architecture managing both Linux and Windows nodes over secure protocols (**SSH Key-based Auth** for Linux, **WinRM HTTPS/NTLM** for Windows), with sensitive credentials encrypted via **Ansible Vault (AES256)**.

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
        W1["Windows-Node-01\n192.168.10.130\n(AD DS / Policies / C:\\CompanyData)"]
    end

    ACN -->|"SSH (Port 22 / Key Pair)"| L1
    ACN -->|"SSH (Port 22 / Key Pair)"| L2
    ACN -->|"WinRM (Port 5986 / NTLM)"| W1
```

---

## 2. Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── lint.yml              # CI: ansible-lint & syntax-check
├── inventories/
│   └── inventory.example         # Sanitized inventory template
├── group_vars/
│   └── windows/
│       └── vault.yml             # Encrypted Windows/AD credentials (Ansible Vault)
├── roles/
│   ├── baseline/                 # Cross-platform OS baseline (Timezone, MOTD, Legal Notice)
│   ├── linux_web/                # Nginx provisioning + Jinja2 dynamic template + handlers
│   ├── windows_config/           # Windows filesystem & service checks
│   └── windows_ad/               # Active Directory (AD DS) promotion & OU provisioning
├── evidence/                     # Verification screenshots & test outputs
├── site.yml                      # Main deployment playbook
├── rollback.yml                  # Idempotent rollback to clean state
├── test_failure.yml              # Fail-fast error handling simulation
├── TEST_MATRIX_BEFORE_AFTER.md   # Before/After verification matrix
└── README.md
```

---

## 3. Prerequisites & Setup

### Control Node Dependencies
```bash
sudo apt update && sudo apt install -y python3-pip git docker.io docker-compose
pip3 install ansible-core pywinrm
ansible-galaxy collection install ansible.windows community.docker microsoft.ad
```

### Inventory & Secrets
Copy the example inventory and configure your host IPs:
```bash
cp inventories/inventory.example inventories/inventory.ini
```
*(Note: `inventories/inventory.ini` is excluded via `.gitignore` to prevent leaking environment-specific IPs or credentials.)*

Manage encrypted Windows/AD secrets:
```bash
ansible-vault view group_vars/windows/vault.yml
ansible-vault edit group_vars/windows/vault.yml
```

---

## 4. Usage & Verification

### 1. Connectivity Check
```bash
ansible linux -m ping -i inventories/inventory.ini
ansible windows -m win_ping -i inventories/inventory.ini --ask-vault-pass
```

### 2. Syntax Check & Dry Run
```bash
ansible-playbook site.yml -i inventories/inventory.ini --syntax-check --ask-vault-pass
ansible-playbook site.yml -i inventories/inventory.ini --check --ask-vault-pass
```

### 3. Deployment & Idempotency Verification
```bash
# Run 1: Initial provisioning (changed > 0)
ansible-playbook site.yml -i inventories/inventory.ini --ask-vault-pass

# Run 2: Idempotency check (expected: changed = 0, failed = 0)
ansible-playbook site.yml -i inventories/inventory.ini --ask-vault-pass
```

### 4. Rollback to Clean State
```bash
ansible-playbook rollback.yml -i inventories/inventory.ini --ask-vault-pass
```

---

## 5. Failure & Resilience Testing

- **Host Unreachable:** Powering off `linux02` demonstrates Ansible's host isolation — `linux02` is marked `UNREACHABLE` while `linux01` and `win01` complete without interruption.
- **Task Failure (Fail-Fast):** Running `ansible-playbook test_failure.yml -i inventories/inventory.ini` verifies that Ansible halts immediately on package errors with clear diagnostics.
- **Test Matrix:** Full before/after verification results are documented in [TEST_MATRIX_BEFORE_AFTER.md](TEST_MATRIX_BEFORE_AFTER.md).
