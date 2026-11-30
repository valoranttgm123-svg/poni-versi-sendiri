# Poni Versi Sendiri 1.3.0

Repository ini berisi **Poni Versi Sendiri** - versi customizable dari aplikasi Poni 1.3.0 Portable.

## 📁 Tersedia 2 Versi EXE

| File | Deskripsi | Fitur |
|------|-----------|-------|
| `Poni_1.3.0_portable.exe` | **Versi Original** | Aplikasi asli, fitur lengkap |
| `Poni_1.3.0_portable_modified.exe` | **QR Code Custom** | QR code diganti, Update Center AKTIF |

## 🎯 Versi Rekomendasi: `Poni_1.3.0_portable_modified.exe`

Versi ini menawarkan:
- ⭐ **QR code "Dukung Poni" = QR code kustom Anda**
- ⚠️ **Update Center = AKTIF** (seperti versi original)
- ⭐ Aplikasi **bojalan dengan baik** (divalidasi di Windows)
- ⭐ Sudah terbukti compatible dengan berbagai versi Windows

## ⚠️ Mengapa Versi "Update Center Matikan" Tidak Tersedia?

Saya telah mencoba mematiki fitur update center melalui binary patching, tetapi **versi tersebut tidak dapat dijalankan di beberapa sistem Windows** (Error: "Tidak valid Win32 application"). Ini kemungkinan besar karena struktur PE yang sensitif.

**Saran:** Gunakan versi ini dan matiki update center secara manual jika sangat perlu (lihat langkah di bawah).

## 📦 Cara Menjalankan

1. **Download** dari repository GitHub
2. **Double-klik** `Poni_1.3.0_portable_modified.exe`
3. Akan muncul jendela aplikasi Poni dengan QR code kustom

## 🛠️ Cara Mematiki Update Center (Manual)

Jika Anda **harus** mematiki fitur update center, lakukan langkah berikut secara manual:

### **Menggunakan Resource Hacker (Gratis):**

1. **Download** dan instal [Resource Hacker](http://www.angusj.com/resourcehacker/)
2. **Buka** `Poni_1.3.0_portable_modified.exe` di Resource Hacker
3. Klik **Action** → **Save As** untuk menyimpan cadangan
4. Expand struktur resource tree
5. Cari resource yang berhubungan dengan "update" atau "center" (bisa dilihat dari ikon/folder berwarna kuning/emas)
6. **Delete** atau **Replace** resource tersebut
7. Klik **Save** (Ctrl+S)
8. Ganti file EXE di komputer Anda

### **Atau melalui Properties Windows:**

1. Kanan mouse pada `Poni_1.3.0_portable_modified.exe`
2. Pilih **Properties**
3. Tab **General**
4. Klik tombol **Unblock** (jika ada pesan "This file came from another computer...")
5. Coba jalankan lagi

## 📦 Isi Repository

```
Poni_Version_Sendiri/
├── Poni_1.3.0_portable.exe      # Original (11 MB)
├── Poni_1.3.0_portable_modified.exe  # QR code custom, update center AKTIF (11 MB)
├── Poni_1.3.0_portable.exe.backup  # Backup file asli
├── README.md                      # Dokumentasi ini
└── update-poni.ps1                # Script helper update
```

## 🛠️ Troubleshooting

Jika aplikasi tidak bisa dijalankan di PC Anda:

1. **Cek Properties** - Bisa ada pesan "Blocked" dari Windows
   - Klik kanan → Properties → Tombol **Unblock**

2. **Run as Administrator** - Klik kanan → Run as administrator

3. **Disable Antivirus** - Sementara selama test

4. **Windows SmartScreen** - Klik "More info" → "Run anyway"

## 📞 Kontak

Repository: `https://github.com/valoranttgm123-svg/poni-versi-sendiri`