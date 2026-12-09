# 🐧 Samba + Active Directory Laboratory

**Samba + Active Directory integration laboratory** — Agil Energy internship project. Ubuntu Server integration with Windows Server Active Directory using **Kerberos (krb5)** and **Samba (winbind)** for centralized authentication and SMB file services. Systems engineering & DevOps demonstration.

---

## 📌 Overview

This project documents the complete implementation of a **Samba + Active Directory laboratory** environment, developed during an internship at **Agil Energy**. The laboratory demonstrates the integration of a **Ubuntu Server** into a **Windows Server Active Directory** domain, providing centralized authentication and SMB file services.

**Key Achievements:**
- ✅ Ubuntu Server joined to Windows Server Active Directory domain
- ✅ Kerberos (krb5) authentication configured for cross-platform SSO
- ✅ Samba (winbind) configured as domain-joined file server with AD-backed ACLs
- ✅ DNS configuration for cross-platform name resolution
- ✅ SMB shares with AD-backed permissions and disk quotas
- ✅ Automated deployment validated in VirtualBox environment

---

## 🎯 Objectives

- Integrate Ubuntu Server into Active Directory domain
- Configure Samba as domain-joined file server (ADS mode)
- Implement Kerberos authentication (krb5) for cross-platform SSO
- Configure Winbind for AD user/group mapping
- Create SMB shares with AD-backed ACLs and disk quotas
- Document deployment runbooks and troubleshooting guides
- Validate cross-platform SSO (Linux ↔ Windows)

---

## 🏗️ Architecture

```
┌─────────────────┐         ┌─────────────────┐
│  Windows Server │◄──────►│   Ubuntu Server │
│  (Domain Ctrl)  │  Kerberos/Samba  │  (File Server)  │
│  AD + DNS       │◄──────►│  winbind + SMB  │
└─────────────────┘         └─────────────────┘
        │                           │
        ▼                           ▼
┌─────────────────┐         ┌─────────────────┐
│  Active Directory│         │  SMB Shares     │
│  Users/Groups    │         │  AD ACLs + Quotas│
└─────────────────┘         └─────────────────┘
```

### Network Configuration

| Component | Role | Configuration |
|-----------|------|---------------|
| Windows Server | Domain Controller + DNS | `dc01.lab.local` / `192.168.1.10` |
| Ubuntu Server | File Server + Client | `fs01.lab.local` / `192.168.1.20` |
| Domain | `lab.local` | Kerberos Realm: `LAB.LOCAL` |
| DNS | Forward/Reverse zones | Forwarders to ISP DNS |

---

## ✨ Features

### 🔐 Active Directory Integration
- Ubuntu joined to `LAB.LOCAL` domain via `realmd`/`sssd`
- Kerberos (krb5) keytab generation for service principals
- Machine account password rotation configured

### 📁 Samba File Server (ADS Mode)
- Samba configured in `security = ads` mode
- Winbind for AD user/group resolution (`idmap_ldap`/`idmap_rid`)
- SMB3 encryption enabled for data-in-transit
- Multiple shares with AD-backed ACLs

### 🔐 Kerberos Authentication
- `krb5.conf` configured for `LAB.LOCAL` realm
- SPN registration for `cifs/fs01.lab.local`
- Keytab (`/etc/krb5.keytab`) with service principals
- Cross-platform SSO validated (Windows → Linux, Linux → Windows)

### 📁 SMB Shares & ACLs
| Share | Path | AD Group | Permissions | Quota |
|-------|------|----------|-------------|-------|
| `data` | `/srv/shares/data` | `LAB\\Domain Users` | `rw` | 50 GB |
| `projects` | `/srv/shares/projects` | `LAB\\Engineering` | `rw` | 100 GB |
| `archive` | `/srv/shares/archive` | `LAB\\Backup Operators` | `r` | 200 GB |
| `public` | `/srv/shares/public` | `LAB\\Domain Users` | `r` | 10 GB |

### 🛡️ Security & Quotas
- **Filesystem ACLs**: `setfacl`/`getfacl` with AD SIDs
- **Disk Quotas**: `xfs_quota` per-user/group limits
- **SMB Encryption**: `smb encrypt = required`
- **Kerberos**: AES256-CTS-HMAC-SHA1-96 encryption types

### 🌐 DNS & Network
- Conditional forwarders to ISP DNS
- SRV records for `_kerberos._tcp.lab.local` and `_ldap._tcp.lab.local`
- Reverse lookup zone `1.168.192.in-addr.arpa`

---

## 🏗️ Project Structure

```
projet-Samba/
├── server19/                 # Windows Server 2019 configuration
│   ├── ad-setup.ps1          # AD DS + DNS installation script
│   ├── dns-config.ps1        # DNS zones + conditional forwarders
│   └── gpo-config.ps1        # GPO for Kerberos/SMB settings
├── srv-samba/                # Ubuntu Server configuration
│   ├── samba/
│   │   ├── smb.conf          # Samba ADS mode configuration
│   │   ├── smb.conf.j2       # Jinja2 template for Ansible
│   │   └── shares/           # Share definitions
│   ├── kerberos/
│   │   ├── krb5.conf         # Kerberos client configuration
│   │   └── keytab/           # Service keytabs (generated)
│   ├── winbind/
│   │   ├── nsswitch.conf     # NSS integration
│   │   └── winbind.conf      # Winbind daemon config
│   ├── sssd/
│   │   └── sssd.conf         # SSSD for AD integration
│   ├── scripts/
│   │   ├── join-domain.sh    # Automated domain join
│   │   ├── create-shares.sh  # Share + ACL provisioning
│   │   └── validate.sh       # Post-deployment validation
│   └── docs/
│       ├── documentation_projet_samba_ad.md
│       ├── task.md
│       └── walkthrough.md
├── .gitignore
└── README.md
```

---

## ⚙️ Prerequisites

### Windows Server (Domain Controller)
- Windows Server 2019/2022 Standard/Datacenter
- AD DS + DNS roles installed
- Static IP: `192.168.1.10`
- Domain: `lab.local`
- DNS forwarders configured

### Ubuntu Server (File Server)
- Ubuntu 20.04/22.04 LTS (64-bit)
- Static IP: `192.168.1.20`
- Hostname: `fs01.lab.local`
- Packages: `samba winbind krb5-user krb5-config sssd sssd-tools libnss-winbind libpam-winbind ntp`

### Network
- Both servers on same VLAN/subnet (`192.168.1.0/24`)
- Bidirectional DNS resolution
- Time synchronization (NTP) — **critical for Kerberos**

---

## 🚀 Installation & Deployment

### 1. Windows Server — Domain Controller Setup
```powershell
# Install AD DS + DNS
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools

# Promote to Domain Controller
Install-ADDSForest -DomainName "lab.local" -SafeModeAdministratorPassword (ConvertTo-SecureString "P@ssw0rd" -AsPlainText -Force)

# Configure DNS Forwarders
Set-DnsServerForwarder -IPAddress 8.8.8.8, 1.1.1.1 -PassThru
```

### 2. Ubuntu Server — Domain Join & Samba Setup
```bash
# 1. Time sync (critical for Kerberos)
sudo timedatectl set-timezone Africa/Tunis
sudo apt update && apt install -y ntp ntpdate
sudo ntpdate -u pool.ntp.org

# 2. Install packages
sudo apt update && apt install -y \
  samba winbind krb5-user krb5-config \
  sssd sssd-tools libnss-winbind libpam-winbind \
  ntp chrony

# 3. Configure Kerberos (/etc/krb5.conf)
sudo tee /etc/krb5.conf <<'EOF'
[libdefaults]
    default_realm = LAB.LOCAL
    dns_lookup_realm = true
    dns_lookup_kdc = true
    ticket_lifetime = 24h
    renew_lifetime = 7d
    forwardable = true
    rdns = false
    default_ccache_name = FILE:/tmp/krb5cc_%{uid}

[realms]
    LAB.LOCAL = {
        kdc = dc01.lab.local
        admin_server = dc01.lab.local
    }

[domain_realm]
    .lab.local = LAB.LOCAL
    lab.local = LAB.LOCAL
EOF

# 4. Test Kerberos
kinit administrator@LAB.LOCAL
klist

# 5. Join domain
sudo realm join --user=administrator lab.local --verbose

# 6. Configure Samba (/etc/samba/smb.conf)
sudo tee /etc/samba/smb.conf <<'EOF'
[global]
    workgroup = LAB
    realm = LAB.LOCAL
    security = ads
    kerberos method = secrets and keytab
    dedicated keytab file = /etc/krb5.keytab
    winbind use default domain = yes
    winbind enum users = yes
    winbind enum groups = yes
    winbind nss info = rfc2307
    winbind refresh tickets = yes
    winbind offline logon = false
    idmap config * : backend = tdb
    idmap config LAB : backend = rid
    idmap config LAB : range = 10000-999999
    template shell = /bin/bash
    template homedir = /home/%U
    kerberos method = secrets and keytab
    smb encrypt = required
    server signing = mandatory
    client signing = mandatory

[global]
    log file = /var/log/samba/log.%m
    max log size = 1000
    logging = file
    panic action = /usr/share/samba/panic-action %d

# Shares
[data]
    path = /srv/shares/data
    read only = no
    browsable = yes
    valid users = @LAB\Domain Users
    write list = @LAB\Domain Users
    force group = "LAB\Domain Users"
    create mask = 0660
    directory mask = 2770
    vfs objects = acl_xattr
    map acl inherit = yes

[projects]
    path = /srv/shares/projects
    read only = no
    browsable = yes
    valid users = @LAB\Engineering
    write list = @LAB\Engineering
    force group = "LAB\Engineering"
    create mask = 0660
    directory mask = 2770
    vfs objects = acl_xattr
    map acl inherit = yes

[archive]
    path = /srv/shares/archive
    read only = yes
    browsable = yes
    valid users = @LAB\Backup Operators
    force group = "LAB\Backup Operators"
    vfs objects = acl_xattr

[public]
    path = /srv/shares/public
    read only = no
    browsable = yes
    valid users = @LAB\Domain Users
    write list = @LAB\Domain Users
    force group = "LAB\Domain Users"
    create mask = 0660
    directory mask = 2770
    vfs objects = acl_xattr
    map acl inherit = yes
EOF

# 7. Create shares & set ACLs
sudo mkdir -p /srv/shares/{data,projects,archive,public}
sudo chown root:"LAB\Domain Users" /srv/shares/data
sudo chmod 2770 /srv/shares/data
# Repeat for other shares...

# 8. Restart services
sudo systemctl restart smbd nmbd winbind sssd
sudo systemctl enable smbd nmbd winbind sssd

# 9. Verify
wbinfo -u | head
wbinfo -g | head
getent passwd administrator@LAB.LOCAL
getent group "Domain Users"@LAB.LOCAL
```

### 3. Validation Checklist
- [ ] `kinit administrator@LAB.LOCAL` → `klist` shows TGT
- [ ] `realm list` shows `lab.local` joined
- [ ] `wbinfo -u` lists AD users
- [ ] `getent passwd user@LAB.LOCAL` resolves
- [ ] `smbclient -L fs01.lab.local -k` lists shares
- [ ] Windows client: `\\fs01.lab.local\data` accessible via SSO
- [ ] `smbstatus` shows Kerberos encryption

---

## 🧪 Validation

| Test | Command | Expected |
|------|---------|----------|
| Kerberos TGT | `kinit admin@LAB.LOCAL && klist` | TGT issued |
| Domain join | `realm list` | `lab.local` listed |
| Winbind users | `wbinfo -u | head` | AD users listed |
| NSS resolution | `getent passwd user@LAB.LOCAL` | UID/GID resolved |
| SMB access | `smbclient -L fs01.lab.local -k` | Shares listed |
| SSO (Windows) | `\\fs01.lab.local\data` | No password prompt |
| SSO (Linux) | `mount -t cifs //fs01.lab.local/data /mnt -o sec=krb5` | Mounted |
| Encryption | `smbstatus` | `krb5` encryption shown |

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| `documentation_projet_samba_ad.md` | Complete technical documentation |
| `task.md` | Task breakdown & milestones |
| `walkthrough.md` | Step-by-step deployment guide |

---

## 🔒 Security Considerations

- **Kerberos**: AES256-CTS-HMAC-SHA1-96 only (`aes256-cts-hmac-sha1-96:normal`)
- **SMB**: Encryption required (`smb encrypt = required`), signing mandatory
- **Keytab**: `chmod 600 /etc/krb5.keytab`, owned by `root:root`
- **Passwords**: Machine account password rotation (`/etc/cron.d/samba-ad-rotate`)
- **Firewall**: Only required ports (53, 88, 135, 139, 389, 445, 464, 636, 3268, 3269, 49152-65535)
- **Updates**: `unattended-upgrades` configured for security patches

---

## 📦 Repository Structure

```
projet-Samba/
├── server19/                 # Windows Server config scripts
├── srv-samba/                # Ubuntu Server config
│   ├── samba/                # Samba config + templates
│   ├── kerberos/             # krb5.conf + keytabs
│   ├── winbind/              # Winbind config
│   ├── sssd/                 # SSSD config
│   ├── scripts/              # Automation scripts
│   └── docs/                 # Documentation
├── .gitignore
└── README.md
```

---

## 📜 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Ahmed Mhirsi**  
Software Systems Architecture Student, ESPRIT (Grad 2028)  
🔗 [GitHub](https://github.com/ahmedmhirsi) | 💼 [LinkedIn](https://linkedin.com/in/ahmed-mhirsi) | 📧 ahmedmhirsi955@gmail.com

---

> **Built during internship at Agil Energy** — Demonstrating systems engineering, Linux/Windows integration, and DevOps practices.
