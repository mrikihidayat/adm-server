### *Tugas 3 Administrasi Server – MSIM4308*

**Nama : Muhammad Jidan Fatur Rahman**
**NIM : 044537192**

---

## 📌 **Deskripsi**

Repository ini berisi dokumentasi proses instalasi dan konfigurasi **FTP Server (vsftpd)** pada sistem operasi **Lubuntu**, serta langkah uji coba koneksi FTP dari Windows.

---

## 🖥️ **1. Masuk Sebagai Root**

```bash
sudo -i
```

---

## 🔧 **2. Update Sistem**

```bash
apt update
apt upgrade -y
```

---

## 📦 **3. Instal FTP Server (vsftpd)**

```bash
apt install vsftpd -y
```

---

## ▶️ **4. Jalankan & Aktifkan Layanan FTP**

```bash
systemctl start vsftpd
systemctl enable vsftpd
systemctl status vsftpd
```

---

## 🔐 **5. Konfigurasi Firewall (UFW)**

Lubuntu menggunakan **ufw**, bukan `firewall-cmd`.

### Aktifkan firewall:

```bash
ufw enable
```

### Izinkan port FTP (21):

```bash
ufw allow 21/tcp
```

### Cek status firewall:

```bash
ufw status
```

---

## ⚙️ **6. Konfigurasi vsftpd**

Edit file konfigurasi:

```bash
nano /etc/vsftpd.conf
```

Aktifkan atau ubah baris berikut:

```
anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES
chroot_list_enable=YES
chroot_list_file=/etc/vsftpd/chroot_list
```

Simpan (CTRL+O, Enter, CTRL+X)

---

## 📁 **7. Buat File chroot_list**

```bash
echo "ftpuser" > /etc/vsftpd/chroot_list
```

---

## 👤 **8. Membuat User FTP**

```bash
useradd -m -s /usr/sbin/nologin ftpuser
passwd ftpuser
```

---

## 📂 **9. Atur Direktori FTP**

```bash
mkdir -p /var/ftp
usermod -d /var/ftp ftpuser
chown -R ftpuser:ftpuser /var/ftp
chmod -R 755 /var/ftp
```

---

## 🔄 **10. Restart Layanan FTP**

```bash
systemctl restart vsftpd
```

---

## 📝 **11. Uji Coba File FTP**

### Membuat file test:

```bash
touch /var/ftp/jidan.txt
```

### Mengisi file:

```bash
nano /var/ftp/jidan.txt
```

Isi contoh:

```
Nama		: Muhammad Jidan Fatur Rahman 
Nim			: 044537192
```

---

## 🪟 **12. Uji Akses dari Windows 7**

1. Buka **File Explorer**
2. Ketik pada address bar:

```
ftp://IP_SERVER_LUBUNTU
```

Contoh:

```
ftp://192.168.1.10
```

3. Tekan Enter
4. File `deniati.txt` akan tampil dan bisa di-download.

---
