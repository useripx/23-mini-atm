<div align="center">

# 🏧 Ario ATM — Mini ATM Simulator

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)

![Tkinter](https://img.shields.io/badge/GUI-Tkinter-blue?style=for-the-badge&logo=python&logoColor=white)

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)

![Repo Size](https://img.shields.io/github/repo-size/useripx/23-Mini-ATM?style=for-the-badge&color=blue)

![Version](https://img.shields.io/badge/Version-1.2-blue?style=for-the-badge)

![License](https://img.shields.io/badge/License-Free-green?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Selesai-brightgreen?style=for-the-badge)

![PyInstaller](https://img.shields.io/badge/Build-PyInstaller-orange?style=for-the-badge&logo=pyinstaller&logoColor=white)

![Semester](https://img.shields.io/badge/Semester-1-blueviolet?style=for-the-badge)

**Simulasi mesin ATM sederhana dengan dua mode tampilan: CLI (Terminal) dan GUI (Tkinter), lengkap dengan fitur Login PIN, Deposit, Tarik Tunai, dan Cek Saldo.**

*Dibuat oleh Yogi Ario Pratama — NPM: 2313020004 — Proyek Semester 1*

---

</div>

# Deskripsi

**Mini ATM (Ario ATM)** adalah proyek simulasi mesin ATM yang dikembangkan menggunakan Python. Proyek ini hadir dalam dua versi antarmuka:
1. **Versi CLI** (`ATM.py`) — Berjalan di terminal/command prompt dengan efek *typewriter* (teks muncul huruf per huruf) untuk pengalaman yang menarik.
2. **Versi GUI** (`atmgui.py`) — Menggunakan Tkinter untuk tampilan antarmuka grafis dengan tombol dan kotak input yang interaktif.

Kedua versi mendemonstrasikan logika dasar perbankan: autentikasi PIN 6 digit, pengecekan saldo, penyetoran uang (deposit), dan penarikan tunai lengkap dengan validasi input (*error handling*).

## Fitur Utama

- 🔐 **Login dengan PIN 6 Digit** — Otentikasi pengguna sebelum mengakses menu ATM. Pada versi CLI menggunakan `getpass` sehingga PIN disembunyikan saat diketik.
- 💰 **Cek Saldo** — Melihat jumlah saldo yang tersedia saat ini.
- 💵 **Deposit** — Menambahkan sejumlah uang ke dalam saldo (dengan validasi: tidak boleh negatif).
- 💳 **Tarik Tunai** — Menarik sejumlah uang dari saldo (dengan validasi: tidak boleh melebihi saldo dan tidak boleh negatif).
- ⌨️ **Efek Typewriter (CLI)** — Teks muncul karakter per karakter di terminal untuk memberikan pengalaman interaktif.
- 🖥️ **GUI Mode** — Antarmuka grafis dengan tombol Login, Deposit, Tarik Tunai, Lihat Saldo, dan Keluar menggunakan Tkinter.
- 📦 **Tersedia Installer** — File `.exe` dan `.msi` yang sudah dikompilasi dan siap digunakan.

## Struktur Project

```
23 mini atm/
├── ATM.py              # Versi CLI utama (dengan typewriter effect)
├── ATMs.py             # Versi CLI alternatif
├── ATMuuuu.py          # Versi obfuscated (encoded)
├── atmgui.py           # Versi GUI (Tkinter)
├── atman.py            # Versi CLI lainnya
├── play.py             # Script runner/pengujian
├── tes insert.py       # Script tes insert
├── ATM.spec            # Konfigurasi build PyInstaller (CLI)
├── atmani.spec         # Konfigurasi build PyInstaller (CLI alt)
├── atmgui.spec         # Konfigurasi build PyInstaller (GUI)
├── img.ico             # Icon aplikasi
├── ATM Final 1.2.msi   # Installer MSI (versi final 1.2)
├── setup CLI.msi        # Installer MSI (versi CLI)
├── setup.msi            # Installer MSI (x64)
├── setupx86.msi         # Installer MSI (x86)
├── build/              # Folder temporary build
└── dist/               # Folder hasil kompilasi
    ├── ATM.exe         # Executable CLI
    ├── atmani.exe      # Executable CLI alternatif
    └── atmgui.exe      # Executable GUI
```

## Cara Menjalankan

### Versi CLI (Terminal)
```bash
python ATM.py
```

### Versi GUI (Tkinter)
```bash
python atmgui.py
```

### Versi Executable
Buka folder `dist/` dan klik ganda salah satu file `.exe`, atau instal melalui file `.msi`.

## Prasyarat

- **Python 3.x** terinstal di sistem.
- Semua modul yang digunakan (`tkinter`, `getpass`, `time`, `sys`) adalah **Standard Library** bawaan Python, sehingga tidak perlu menginstal dependensi tambahan.

### Menjalankan Program

1. **Versi CLI** — Saat dijalankan, program akan meminta Anda memasukkan PIN 6 digit. Setelah login berhasil, menu ATM akan tampil dan Anda bisa memilih operasi (1-4).
2. **Versi GUI** — Saat dijalankan, jendela Tkinter akan muncul. Masukkan PIN 6 digit lalu klik "Login" atau tekan Enter. Setelah berhasil, tombol operasi ATM akan muncul.

### Output

**Contoh Output CLI:**
```text
#################################
     Selamat datang di Ario ATM
#################################
1. Lihat Saldo
2. Deposit
3. Tarik Tunai
4. Keluar
#################################
Masukkan Pilihan anda (1-4): 2

#################################
Masukkan Jumlah yang akan ditabung: 500000
#################################

#################################
Sisa saldo anda adalah Rp. 500000.00
#################################
```

### Teknologi

| Komponen | Detail |
|----------|--------|
| Bahasa | Python 3.x |
| GUI Framework | `tkinter` (Built-in) |
| Keamanan Input | `getpass` (Hidden PIN input di CLI) |
| Efek Visual | Typewriter effect (`sys.stdout`, `time.sleep`) |
| Build Tool | PyInstaller |
| Installer | MSI (x64 & x86) |
| Platform | Windows |

---

# Sumber Belajar

- [Dokumentasi Resmi Python — Tkinter](https://docs.python.org/3/library/tkinter.html)
- [Dokumentasi Resmi Python — getpass](https://docs.python.org/3/library/getpass.html)
- [GeeksforGeeks — ATM Simulation in Python](https://www.geeksforgeeks.org/atm-simulation-in-python/)

## 👤 Author & Kontak

**Yogi Ario Pratama**

Jika Anda memiliki pertanyaan seputar kode ini atau ingin berdiskusi, silakan hubungi saya melalui WhatsApp:
📱 **[Chat via WhatsApp (wa.me/6281358113087)](https://wa.me/6281358113087)**

---

### 💖 Donasi
Dukungan Anda sangat berarti agar saya dapat terus semangat belajar dan mengembangkan proyek-proyek open-source lainnya. Jika berkenan memberikan donasi/apresiasi, Anda dapat menyalurkannya melalui:

💳 **Bank Seabank**
- No Rekening: **901497113744**
- Atas Nama: **Yogi Ario Pratama**

<div align="center">
  <br>
  <em>Terima kasih atas kunjungannya. Proyek Mata Kuliah — Semester 1 — Teknik Informatika UNP</em>
</div>
