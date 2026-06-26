🚀 Network Automation: MikroTik Auto-Backup with Python

📌 Deskripsi Proyek

Proyek ini adalah implementasi Network Programmability (NetDevOps) untuk melakukan pencadangan (backup) konfigurasi perangkat jaringan secara otomatis. Skrip Python dalam repositori ini menggunakan library netmiko untuk membuat koneksi SSH yang aman ke Router MikroTik, mengeksekusi perintah ekskstraksi data, dan menyimpannya ke dalam sistem lokal (Host) dengan format penamaan dinamis berdasarkan penanda waktu (timestamp).

🏗️ Arsitektur Topologi (Lab Virtual)

Infrastruktur dibangun menggunakan lingkungan virtual (VirtualBox) untuk menyimulasikan jaringan Enterprise:

Gateway/Router: MikroTik Cloud Hosted Router (CHR)

Server Target: Debian 12 (CLI headless)

Network Admin (Host): Laptop lokal menjalankan environment Python.

Protokol Komunikasi: SSH (Port 22)

⚙️ Fitur Utama

Automated SSH Login: Otentikasi aman tanpa intervensi manual.

Command Execution: Mengirim perintah export untuk menarik seluruh konfigurasi running-config.

Dynamic File Generation: Membuat file .rsc otomatis dengan nama file yang menyertakan tanggal dan waktu eksekusi (contoh: backup_mikrotik_2026-06-25_10-30-00.rsc).

Error Handling: Menangkap exception jika router offline atau kredensial salah, mencegah skrip mengalami crash.

🚀 Cara Penggunaan

Kloning repositori ini: git clone https://github.com/username-anda/mikrotik-autobackup.git

Instal library yang dibutuhkan: pip install netmiko

Buka file auto_backup.py dan sesuaikan parameter berikut:

mikrotik = {
    "host": "IP_ROUTER_ANDA",
    "username": "USERNAME_ANDA",
    "password": "PASSWORD_ANDA",
}


Jalankan skrip: python auto_backup.py

💡 Keterampilan yang Didemonstrasikan

Melalui proyek ini, saya mendemonstrasikan keahlian dalam:

Networking (L2/L3): Pemahaman mendalam tentang IP Routing, VLAN, DHCP, dan NAT.

Linux Administration: Mampu melakukan setup server Linux headless dan manajemen sistem via CLI.

Network Programmability: Menerapkan kode Python (Netmiko) untuk menggantikan konfigurasi jaringan manual konvensional.

Dibuat oleh [Nama Anda] - Terbuka untuk peluang karir di bidang Network Engineering & NetDevOps.