# nfs

# NFS Server & Client Setup (RHEL / Rocky / CentOS)

## 📌 Overview

This project demonstrates how to configure:

- NFS Server
- Export shared directory
- Configure firewall
- Mount NFS share on client
- Verify bidirectional file access

NFS (Network File System) allows remote systems to share directories over a network.

---

# 🖥 Environment

| Role   | IP Address       | Description |
|--------|------------------|------------|
| Server | 65.0.184.98      | NFS Server |
| Client | 13.232.145.173   | NFS Client |

Shared Directory:
```
/mnt/nfs_shares/docs
```

---

# 🚀 NFS SERVER CONFIGURATION

## 1️⃣ Install NFS Utilities

```bash
dnf install nfs-utils -y
```

---

## 2️⃣ Start and Enable NFS Service

```bash
systemctl start nfs-server.service
systemctl enable nfs-server.service
systemctl status nfs-server.service
```

Verify services:

```bash
rpcinfo -p | grep nfs
```

---

## 3️⃣ Create Shared Directory

```bash
mkdir -p /mnt/nfs_shares/docs
chown -R nobody: /mnt/nfs_shares/docs
chmod -R 777 /mnt/nfs_shares/docs
```

---

## 4️⃣ Configure Exports

Edit:

```bash
vim /etc/exports
```

Add:

```
/mnt/nfs_shares/docs   13.232.145.173(rw,sync,no_all_squash,root_squash)
```

### 🔍 Meaning of Parameters

| Option | Meaning |
|--------|---------|
| rw | Read & write access |
| sync | Changes written immediately |
| no_all_squash | Do not map all users to nobody |
| root_squash | Client root user mapped to nobody (security feature) |

---

## 5️⃣ Apply Export Configuration

```bash
exportfs -arv
exportfs -s
```

---

## 6️⃣ Configure Firewall

```bash
firewall-cmd --permanent --add-service=nfs
firewall-cmd --permanent --add-service=rpc-bind
firewall-cmd --permanent --add-service=mountd
firewall-cmd --reload
```

---

# 💻 CLIENT CONFIGURATION

## 1️⃣ Install Required Packages

```bash
dnf install nfs-utils nfs4-acl-tools -y
```

---

## 2️⃣ Verify Available Exports

```bash
showmount -e 65.0.184.98
```

---

## 3️⃣ Mount NFS Share

```bash
mkdir -p /mnt/client_share
mount -t nfs 65.0.184.98:/mnt/nfs_shares/docs /mnt/client_share
```

Verify mount:

```bash
mount | grep -i nfs
```

Expected Output:

```
65.0.184.98:/mnt/nfs_shares/docs  /mnt/client_share  nfs  defaults  0  0
```

---

# 🧪 Testing Server & Client Setup

## From Server:

```bash
touch /mnt/nfs_shares/docs/server_nfs_file.txt
```

Check on Client:

```bash
ls -l /mnt/client_share/
```

---

## From Client:

```bash
touch /mnt/client_share/client_nfs_file.txt
```

Check on Server:

```bash
ls -l /mnt/nfs_shares/docs
```

If files are visible on both systems, NFS is working correctly ✅

---

# 🔁 Optional – Permanent Mount (Client)

Edit `/etc/fstab`:

```
65.0.184.98:/mnt/nfs_shares/docs   /mnt/client_share   nfs   defaults   0 0
```

Then test:

```bash
mount -a
```

---

# 🧠 Key Learning Points

- NFS enables centralized file sharing
- /etc/exports controls access permissions
- root_squash improves security
- Firewall configuration is mandatory
- exportfs applies changes without reboot

---

# 📚 Commands Used

- dnf
- systemctl
- exportfs
- rpcinfo
- showmount
- firewall-cmd
- mount
- chmod
- chown

---

# ✅ Result

Successfully configured NFS Server and mounted share on client.  
Verified bidirectional file creation between server and client.

---

## 👨‍💻 Author

sagar sir
Linux System Administration Practice
