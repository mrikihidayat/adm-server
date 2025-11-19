📂 TUTORIAL LENGKAP: INSTALLASI VSFTPD (FTP SERVER) DI LUBUNTUDokumen ini berisi panduan lengkap dan berurutan untuk menginstal, mengkonfigurasi, dan menguji FTP Server (vsftpd) pada sistem operasi Lubuntu, siap untuk dimasukkan ke laporan tugas Anda.Dibuat oleh:Nama: Muhammad Jidan Fatur RahmanNIM: 044537192⚙️ PERINTAH INSTALASI DAN KONFIGURASI (SIAP SALIN/TEMPEL)Ikuti langkah-langkah di bawah ini secara berurutan di Terminal Lubuntu Anda. Setiap blok kode dapat disalin sepenuhnya dan dieksekusi.1. Persiapan Awal# 1.1 Masuk Sebagai Root
sudo -i

# 1.2 Update Sistem
apt update
apt upgrade -y
2. Instalasi FTP Server# 2.1 Instal FTP Server (vsftpd)
apt install vsftpd -y
3. Manajemen Service# 3.1 Jalankan dan Aktifkan Service FTP
systemctl start vsftpd
systemctl enable vsftpd
systemctl status vsftpd
4. Konfigurasi Firewall UFW# 4.1 Aktifkan firewall
ufw enable

# 4.2 Izinkan port 21 untuk FTP
ufw allow 21/tcp

# 4.3 Cek status firewall
ufw status
5. Pengaturan Konfigurasi Utama vsftpdPerintah ini membuka file konfigurasi untuk diedit.nano /etc/vsftpd.conf
Dalam editor nano, pastikan baris-baris berikut diubah atau diaktifkan:anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES
chroot_list_enable=YES
chroot_list_file=/etc/vsftpd/chroot_list
Simpan File: Tekan CTRL + O $\rightarrow$ Enter, lalu CTRL + X.6. Pengaturan User dan Direktori# 6.1 Buat Direktori vsftpd dan File chroot_list
mkdir -p /etc/vsftpd
echo "ftpuser" > /etc/vsftpd/chroot_list

# 6.2 Buat User FTP Khusus (ftpuser)
# User ini menggunakan shell nologin untuk mematikan akses SSH
useradd -m -s /usr/sbin/nologin ftpuser
passwd ftpuser
# Masukkan password saat diminta

# 6.3 Buat Folder FTP
mkdir -p /var/ftp

# 6.4 Atur Home Directory user ke /var/ftp
usermod -d /var/ftp ftpuser

# 6.5 Atur Kepemilikan dan Izin
chown -R ftpuser:ftpuser /var/ftp
chmod -R 755 /var/ftp
7. Penerapan Konfigurasi# 7.1 Restart vsftpd untuk menerapkan perubahan
systemctl restart vsftpd
8. Pengujian FilePerintah ini membuat dan mengisi file untuk diakses dari klien Windows.# 8.1 Buat file testing
touch /var/ftp/muhammadjidan.txt

# 8.2 Isi file (nano akan terbuka)
nano /var/ftp/muhammadjidan.txt
Dalam editor nano, isi konten berikut:Nama : Muhammad Jidan Fatur Rahman
NIM  : 044537192
Simpan File: Tekan CTRL + O $\rightarrow$ Enter, lalu CTRL + X.9. Uji Koneksi Klien (Manual)Langkah ini dilakukan di komputer klien (seperti Windows 7/10/11).Buka File Explorer atau browser.Ketik alamat FTP di address bar (ganti dengan IP server Lubuntu Anda):ftp://[IP_SERVER_LUBUNTU]
Contoh: ftp://192.168.1.10Masukkan username (ftpuser) dan password yang telah Anda buat.Status: File muhammadjidan.txt harus muncul dan dapat diakses.✅ Selesai!