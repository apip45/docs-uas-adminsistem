
# Persiapan

## Instalasi

Instal paket Nginx dan ACL:

```bash
sudo apt install nginx acl -y
sudo systemctl enable --now nginx cron
```

## Membuat File HTML

Buat halaman utama Web:

```bash
echo "<h1>Halo dari Kelompok 1</h1><p>Status: Aktif</p>" | sudo tee /var/www/html/index.html
```

---

# 1. Konfigurasi Netplan

## Cek File Konfigurasi Netplan

```bash
ls -l /etc/netplan/
```

## Backup File Konfigurasi Netplan

```bash
sudo cp /etc/netplan/*.yaml /etc/netplan/01-netcfg.yaml.bak
```

## Konfigurasi IP Statis

Buka file konfigurasi Netplan:

```bash
sudo nano /etc/netplan/01-netcfg.yaml
```

Masukkan konfigurasi berikut:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 192.168.1.150/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```

## Menerapkan Konfigurasi Netplan

```bash
sudo netplan try
sudo netplan apply
```

## Memeriksa Koneksi Jaringan

```bash
ping google.com
```

---

# 2. User Permission

## Membuat Grup Baru

```bash
sudo groupadd developer
```

## Membuat User Baru untuk Grup Developer

```bash
sudo useradd -m -s /bin/bash -G developer admin_web
sudo passwd admin_web
```

## Menambahkan User Utama ke Grup Developer

```bash
sudo usermod -aG developer apip
```

## Mengatur Hak Akses Direktori Web

```bash
sudo chown -R admin_web:developer /var/www/html
sudo chmod 770 /var/www/html
sudo chmod 660 /var/www/html/*
```

## Mengatur Nginx agar Dapat Mengakses Direktori Web

```bash
sudo setfacl -R -m u:www-data:r-X /var/www/html
sudo setfacl -d -m u:www-data:r-x /var/www/html
```

---

# 3. Konfigurasi UFW (Firewall)

## Mengatur Default Deny Incoming dan Allow Outgoing

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

## Mengizinkan Akses Port 80 TCP (HTTP)

```bash
sudo ufw allow 80/tcp
```

## Mengizinkan Akses Port SSH

```bash
sudo ufw allow 22/tcp
```

## Menolak Akses dari IP Tertentu

```bash
sudo ufw deny from 10.10.10.99
```

## Mengaktifkan UFW

```bash
sudo ufw enable
```

## Mengaktifkan Log dan Verifikasi Firewall

```bash
sudo ufw logging on
sudo ufw status verbose
sudo ufw status numbered
```

---

# 4. Backup dan Restore

## Mengaktifkan Grup Developer

```bash
newgrp developer
```

## Memeriksa UID

```bash
id
```

## Membuat Folder Backup

```bash
mkdir -p ~/backup_portal/{arsip_tar,sync_rsync}
```

Struktur folder backup:

```text
backup_portal/
├── arsip_tar/
└── sync_rsync/
```

## Membuat Script Backup Berkala

Buat file script backup:

```bash
cat << 'EOF' > ~/backup_portal.sh
#!/bin/bash
TIMESTAMP=$(date +"%Y-%m-%d_%H-%M-%S")
SRC_PARENT="/var/www"
SRC_NAME="html"
DEST_TAR="$HOME/backup_portal/arsip_tar"
DEST_SYNC="$HOME/backup_portal/sync_rsync"
LOG_FILE="$HOME/backup_portal/backup.log"

# 1. Membuat arsip terkompresi (.tar.gz)
tar -czf "$DEST_TAR/portal_bak_$TIMESTAMP.tar.gz" -C "$SRC_PARENT" "$SRC_NAME"

# 2. Sinkronisasi inkremental dengan rsync
rsync -avh "$SRC_PARENT/$SRC_NAME/" "$DEST_SYNC/" >> "$LOG_FILE" 2>&1

echo "[$TIMESTAMP] Backup Portal Web berhasil: portal_bak_$TIMESTAMP.tar.gz" >> "$LOG_FILE"
EOF
```

## Memberikan Hak Akses Eksekusi Program

```bash
chmod +x ~/backup_portal.sh
```

## Menjalankan Program Backup

```bash
./backup_portal.sh
```

## Membuat Penjadwalan dengan Cron

Buka konfigurasi Cron:

```bash
crontab -e
```

Tambahkan konfigurasi berikut:

```cron
*/5 * * * * /home/<username>/backup_portal.sh
```



# TES

## Memeriksa Arsip Tanpa Ekstraksi

```bash
tar -ztvf ~/backup_portal/arsip_tar/<nama file>.tar.gz
```

## Menguji Penghapusan File

Hapus file `index.html`:

```bash
sudo rm -f /var/www/html/index.html
```

## Memeriksa Apakah index.html Sudah Terhapus

```bash
ls -l /var/www/html/
```

## Menguji Restore dengan Folder /tmp/uji_restore

Buat direktori pengujian:

```bash
mkdir -p /tmp/uji_restore
```

Ekstrak file `index.html` dari arsip backup:

```bash
tar -xzvf ~/backup_portal/arsip_tar/<nama file>.tar.gz -C /tmp/uji_restore html/index.html
```

Periksa isi file hasil restore:

```bash
cat /tmp/uji_restore/html/index.html
```

## Restore File HTML

Ekstrak arsip backup ke direktori `/var/www`:

```bash
sudo tar -xzvf ~/backup_portal/arsip_tar/portal_bak_<TIMESTAMP>.tar.gz -C /var/www
```

Atur kembali kepemilikan direktori:

```bash
sudo chown -R admin_web:developer /var/www/html
```

---

# 5. Monitoring Sistem

## Memeriksa Penyimpanan

```bash
df -h
```

## Memeriksa Penggunaan RAM

```bash
free -m
free -h
```

## Memeriksa Task Manager

```bash
top / htop
```

## Memeriksa Status Nginx

```bash
sudo systemctl status nginx
```

## Memeriksa Status Cron

```bash
sudo systemctl status cron
```

## Memeriksa Status SSH

```bash
sudo systemctl status ssh
```

## Memeriksa Port yang Aktif

```bash
ss -tulpn
```

## Memeriksa Log Sistem

**Log UFW:**

```bash
sudo tail -n 20 /var/log/ufw.log
```

**Log akses Nginx:**

```bash
sudo tail -n 15 /var/log/nginx/access.log
```

**Log layanan Nginx:**

```bash
sudo journalctl -u nginx -n 15 --no-pager
```
