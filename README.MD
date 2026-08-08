# 🕵️ Session Stealer - Dokumentasi Proyek

**Versi:** 1.0.0  
**Tanggal:** 08 Agustus 2026  
**Bahasa:** Python 3.11+  
**Lisensi:** Educational Purpose Only

---

## 📌 Deskripsi Proyek

`session_stealer.py` adalah sebuah script Python yang dirancang untuk tujuan **pembelajaran cybersecurity**. Script ini berfungsi untuk mengambil data session dari berbagai browser yang terinstal di sistem Windows, kemudian mengemasnya ke dalam file ZIP dan mengirimkannya ke Discord (atau menyimpannya secara lokal untuk keperluan testing).

Proyek ini dibuat sebagai bagian dari tugas kuliah Cybersecurity dengan tujuan memahami:
- Cara kerja session hijacking
- Teknik ekstraksi data dari browser (cookie, localStorage, password)
- Tantangan keamanan modern seperti App-Bound Encryption
- Stealth dan evasion techniques

> ⚠️ **Peringatan:** Script ini **hanya untuk tujuan edukasi** di lingkungan laboratorium yang terkendali. Penggunaan di luar izin adalah ilegal dan tidak etis.

---

## ✅ Fitur yang Berhasil Diimplementasikan

| No | Fitur | Status | Keterangan |
|----|-------|--------|------------|
| 1 | **Firefox Cookies** | ✅ Berhasil | Mengambil semua cookie Firefox (2028 cookie, 647 domain) dalam format siap import ke Cookie-Editor |
| 2 | **Firefox Domain Summary** | ✅ Berhasil | Membuat ringkasan domain per jumlah cookie untuk memudahkan pencarian target |
| 3 | **Firefox LocalStorage** | ✅ Berhasil | Mengambil semua localStorage Firefox (dari `storage.sqlite` atau LevelDB) |
| 4 | **Firefox Saved Passwords (RAW)** | ✅ Berhasil | Mengambil file `logins.json` dan `key4.db` sebagai cadangan (masih terenkripsi) |
| 5 | **Chrome/Edge RAW Files** | ✅ Berhasil | Mengambil file `Local State`, `Login Data`, dan `Cookies` secara mentah |
| 6 | **Chrome/Edge Credit Cards** | ✅ Berhasil | Mengambil data kartu kredit (RAW jika gagal dekripsi) |
| 7 | **Chrome/Edge Autofill** | ✅ Berhasil | Mengambil data autofill (plaintext) |
| 8 | **Chrome/Edge LocalStorage** | ⚠️ Parsial | Menggunakan `plyvel` (jika tersedia) untuk membaca LevelDB |
| 9 | **System Information** | ✅ Berhasil | Mengambil nama komputer, username, OS, IP address |
| 10 | **Compression to ZIP** | ✅ Berhasil | Semua data dikemas dalam satu file ZIP |
| 11 | **Flag `--test`** | ✅ Berhasil | Mode testing: data disimpan di folder lokal (tidak dikirim ke Discord) |
| 12 | **Send to Discord** | ✅ Berhasil | ZIP dikirim ke Discord webhook (mode normal) |
| 13 | **Verbose Logging** | ✅ Berhasil | Menampilkan proses eksekusi secara detail untuk debugging |
| 14 | **Stealth Mode** | ✅ Berhasil | Tidak ada console window (saat build) |

---

## ❌ Fitur yang Belum Berhasil Diimplementasikan

| No | Fitur | Status | Alasan / Tantangan |
|----|-------|--------|---------------------|
| 1 | **Chrome/Edge Cookie Dekripsi** | ❌ Gagal | **App-Bound Encryption** (Chrome v127+) membuat cookie tidak bisa didekripsi tanpa binary Chrome |
| 2 | **Chrome/Edge Password Dekripsi** | ❌ Gagal | Sama seperti di atas, terhalang App-Bound Encryption |
| 3 | **Chrome/Edge LocalStorage (tanpa plyvel)** | ❌ Gagal | `plyvel` sulit diinstall di Windows dan tidak kompatibel dengan Nuitka build |
| 4 | **Memory Injection** | ❌ Gagal | Pendekatan `ReadProcessMemory` gagal karena error `ctypes.ArgumentError` |
| 5 | **`browser_cookie3` untuk Chrome/Edge** | ❌ Gagal | Library `browser_cookie3` (bahkan versi 0.19.1) tidak support App-Bound Encryption |
| 6 | **Edge Password (sebelumnya berhasil)** | ⚠️ Hilang | Mungkin karena password dihapus atau profile berbeda |

---

## 🧠 Analisis Kegagalan Chrome/Edge

### App-Bound Encryption (Chrome 127+)

Sejak Chrome versi 127, Google memperkenalkan **App-Bound Encryption** untuk melindungi cookie dan password. Ini adalah lapisan enkripsi tambahan yang mengikat kunci ke binary `chrome.exe`.

**Dampak:**
- Cookie dan password tidak bisa didekripsi oleh proses lain (termasuk Python script).
- Bahkan `CryptUnprotectData` (DPAPI) tidak cukup karena kunci diikat ke `chrome.exe`.
- Data hanya bisa didekripsi oleh `chrome.exe` itu sendiri.

**Upaya yang Sudah Dilakukan:**
1. **AES-GCM + DPAPI fallback** → Gagal (format v20 tidak terdukung)
2. **Memory injection (`ReadProcessMemory`)** → Error dan tidak stabil
3. **`browser_cookie3` versi 0.19.1** → Tetap gagal (`Unable to get key`)
4. **Chrome DevTools Protocol (CDP)** → Butuh Chrome dengan flag `--remote-debugging-port`, tidak stealthy

**Status Saat Ini:**
- File RAW (`Local State`, `Login Data`, `Cookies`) berhasil diambil.
- Data RAW dapat didekripsi secara manual di komputer lain dengan Chrome versi lama (<127) atau tools pihak ketiga.

---

## 🚀 Rencana Pengembangan (Next Steps)

| Prioritas | Fitur | Deskripsi |
|-----------|-------|------------|
| 🔴 **P1** | **Embed HackBrowserData** | Bawa `hack-browser-data.exe` sebagai resource di EXE. Jalankan di background, ambil hasilnya. Support App-Bound. |
| 🔴 **P1** | **Chrome DevTools Protocol (Stealth)** | Coba attach ke Chrome yang sedang berjalan tanpa membunuhnya. Butuh teknik injection ke proses. |
| 🟡 **P2** | **Chrome Extension Payload** | Buat ekstensi Chrome yang mengambil cookie & localStorage, lalu kirim ke server. |
| 🟡 **P2** | **Firefox Password Dekripsi** | Implementasikan dekripsi `logins.json` menggunakan `firefox-decrypt` library atau manual. |
| 🟢 **P3** | **Anti-VM / Anti-Sandbox** | Tambahkan deteksi VM (VMware, VirtualBox) untuk menghindari analisis. |
| 🟢 **P3** | **Self-Delete** | Setelah data terkirim, hapus file EXE dari disk. |

---

## 🛠️ Cara Penggunaan

### Persyaratan
- Python 3.11+
- Library: `requests`, `browser_cookie3`, `win32crypt`, `cryptography`, `plyvel` (opsional)

### Instalasi Library
```bash
pip install requests browser_cookie3 pywin32 cryptography plyvel