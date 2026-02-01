# Security-Report-SMK-Negeri-1-Cikarang-Barat

# 🛡️ Security Audit Report: SMKN 1 Cikarang Barat
**Status: Vulnerability Identified (Medium Risk)
**Target: `https://smkn1cikarangbarat.sch.id`
**Auditor: Nasril Lukman
**Tanggal: 1 Februari 2026

---

## 📝 Ringkasan Eksekutif
Berdasarkan hasil pengujian keamanan mandiri yang dilakukan, ditemukan beberapa celah keamanan pada infrastruktur web sekolah. Celah ini berkaitan dengan keterbukaan informasi sistem dan kerentanan terhadap manipulasi antarmuka (UI Redressing).

=================================

## 🚨 Temuan 1: Information Disclosure (Sensitive Files)
**Vulnerability:** Publicly Accessible `composer.lock` & `composer.json`
**Tingkat Risiko:** Low-Medium

## Deskripsi:
Server membiarkan file konfigurasi dependensi PHP (Composer) dapat diakses oleh publik. File ini menyimpan informasi detail mengenai library yang digunakan, versi PHP, dan teknologi backend lainnya.

### Bukti (Evidence):
Akses dapat dilakukan melalui URL: `https://smkn1cikarangbarat.sch.id/composer.lock`

### Risiko:
Penyerang dapat mengetahui versi library yang digunakan dan mencari **Common Vulnerabilities and Exposures (CVE)** yang spesifik untuk versi tersebut guna melakukan serangan lebih lanjut.


## 🚨 Temuan 2: Clickjacking (UI Redressing)
**Vulnerability:** Missing `X-Frame-Options` Security Header
**Tingkat Risiko:** Medium

### Deskripsi:
Website sekolah tidak memiliki proteksi header untuk mencegah halaman dimuat di dalam sebuah `<iframe>` dari domain lain. Hal ini memungkinkan teknik **Clickjacking**.

### Proof of Concept (PoC):
Saya telah membuat simulasi serangan menggunakan server lokal yang di-tunneling melalui **Ngrok**. 
- **URL Simulasi:** `https://[id-ngrok-kamu].ngrok-free.app/test_clickjacking.html`
- **Hasil:** Website sekolah berhasil dimuat secara transparan di atas website palsu yang saya buat.

### Risiko:
Hacker bisa membuat website "hadiah palsu atau informasi tentang sekolah SMKN 1 Cikbar palsu" dan menaruh website sekolah secara transparan di atasnya. Jika user sudah login ke web sekolah, mereka bisa tertipu untuk melakukan aksi (klik tombol) yang tidak mereka sadari.

================================

## 🛠️ Saran Perbaikan (Remediation)
Untuk meningkatkan keamanan, disarankan kepada pihak pengelola IT sekolah untuk melakukan langkah-langkah berikut:

1. **Konfigurasi Server (Apache):**
   Tambahkan baris berikut pada file `.htaccess` atau file konfigurasi virtual host Apache untuk mencegah Clickjacking:
   == apache ==
   Header always append X-Frame-Options "SAMEORIGIN"
   Header set Content-Security-Policy "frame-ancestors 'self';"
