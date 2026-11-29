# Attack Plan Fase 2, Kelompok 3 B

## Ringkasan

Rencana serangan ini dijalankan terhadap web monitoring kompetisi robot (RoboRace) berbasis Laravel dan MySQL/MariaDB yang berjalan di Ubuntu Server, yaitu Target Node replika `192.168.3.5`. Seluruh pengujian dilakukan di lingkungan virtual terisolasi, pada replika, dengan akun dan data dummy.

Node yang terlibat:

| Node | IP | Sistem Operasi | Peran |
|---|---|---|---|
| Target Node | `192.168.3.5` | Ubuntu Server | Nginx 1.28.3, Laravel, MySQL/MariaDB |
| Attacker Node | `192.168.3.100` | Kali Linux | Pelaksana serangan |
| Monitoring Node | `192.168.3.200` | Security Onion | Pemantauan lalu lintas dan alert |

Rencana mencakup tiga kategori serangan: Reconnaissance, Exploitation/Akses, dan Web/API/Protokol. Availability (DoS) tidak digunakan.

## Daftar Skenario

| No. | Kategori | Skenario | Tools | Target |
|---|---|---|---|---|
| 1a | Web/API/Protokol | HTTP Host Header Injection | curl | `https://192.168.3.5` |
| 1b | Reconnaissance | Endpoint probing Liferay (`/api/jsonws/index.jsp`) | curl | `https://192.168.3.5` |
| 1c | Web/API/Protokol | SSRF melalui request-target | curl | `https://192.168.3.5` |
| 2a | Reconnaissance | Automated passive scanning | OWASP ZAP (zap-baseline.py) | `https://192.168.3.5` |
| 2b | Reconnaissance | Fingerprinting teknologi web | WhatWeb | `https://192.168.3.5` |
| 2c | Reconnaissance | Misconfiguration dan SSL scanning | Nikto v2.6.1 | `https://192.168.3.5` |
| 3a | Reconnaissance | Inspeksi form login dan token CSRF | curl, grep | `https://192.168.3.5/login` |
| 3b | Exploitation / Akses | Brute-force SSH, akun `testuser` | THC-Hydra v9.7 | `192.168.3.5:2222` |
| 3c | Exploitation / Akses | Brute-force form login, akun `testuser@lab.local` | THC-Hydra v9.7 (https-post-form) | `https://192.168.3.5/login` |

## Detail Skenario

### Skenario 1: Web/API/Protokol

**1a. HTTP Host Header Injection**
- Tujuan: menguji apakah aplikasi memercayai dan memantulkan header tanpa validasi.
- Perintah: `curl -sk -i -H "X-Forwarded-Host: evil.com" https://192.168.3.5 | grep "evil.com"`

**1b. Endpoint probing Liferay**
- Tujuan: memeriksa keberadaan endpoint `/api/jsonws/index.jsp` yang terkait RCE pada Liferay Portal, serta informasi teknologi yang terbuka pada respons.
- Perintah: `curl -sk -i https://192.168.3.5/api/jsonws/index.jsp`

**1c. SSRF melalui request-target**
- Tujuan: menguji apakah server meneruskan permintaan ke layanan metadata cloud (`100.100.100.200`).
- Perintah: `curl -sk -i --request-target "https://100.100.100.200/latest/meta-data/" https://192.168.3.5`

### Skenario 2: Reconnaissance

**2a. Automated passive scanning (OWASP ZAP)**
- Tujuan: memetakan rute aplikasi dan mengidentifikasi misconfiguration, cookie, dan header keamanan.
- Perintah: `docker run -t zaproxy/zap-stable zap-baseline.py -t https://192.168.3.5 -r s2_zap_before.html -J s2_zap_before.json`
- Pemindaian ulang setelah hardening menggunakan nama `s2_zap_after`.

**2b. Fingerprinting teknologi (WhatWeb)**
- Tujuan: mengidentifikasi web server, sistem operasi, framework, dan header keamanan dasar.
- Perintah: `whatweb -v https://192.168.3.5`

**2c. Misconfiguration dan SSL scanning (Nikto)**
- Tujuan: mencari file berbahaya, perangkat lunak usang, dan kesalahan konfigurasi SSL.
- Perintah: `nikto -h https://192.168.3.5 -ssl -o nikto_https_result.txt`

### Skenario 3: Exploitation / Akses

**3a. Inspeksi form login dan token CSRF**
- Tujuan: memetakan struktur form, nama parameter, metode HTTP, dan mekanisme CSRF sebelum serangan brute-force.
- Perintah: `curl -sk https://192.168.3.5/login | grep -iE "<input|<form|csrf"`

**3b. Brute-force SSH**
- Tujuan: menguji ketahanan autentikasi SSH pada port non-standar 2222 terhadap akun `testuser`.
- Perintah: `hydra -l testuser -P wordlist_uji.txt -t 4 -w 3 ssh://192.168.3.5:2222` (hasil disimpan ke `s3_hydra_ssh_before.txt`)

**3c. Brute-force form login**
- Tujuan: menguji ketahanan form login web terhadap percobaan kata sandi berulang.
- Rencana: setiap percobaan harus mengambil token `_token` dan cookie sesi yang valid, karena Laravel menolak permintaan tanpa pasangan token dan sesi yang sinkron (HTTP 419). Pendekatan dasar dengan Hydra akan dipakai sebagai pembanding.
- Perintah dasar: `hydra -l testuser@lab.local -P wordlist_uji.txt -t 4 -w 3 192.168.3.5 https-post-form "/login:login=^USER^&password=^PASS^&_token=^TOKEN^:F=These credentials do not match"`

## Monitoring

| No. | Aktivitas Monitoring | Komponen | Tujuan |
|---|---|---|---|
| 1 | Pemantauan pemindaian dan header | Security Onion | Mengamati apakah Skenario 1 dan 2 terdeteksi |
| 2 | Analisis lalu lintas aplikasi web | Security Onion | Mengidentifikasi HTTP/HTTPS mencurigakan dari ZAP, Nikto, dan SSRF |
| 3 | Analisis autentikasi | Security Onion dan log Ubuntu (`/var/log/auth.log`, log Laravel) | Mengamati percobaan login berulang pada SSH dan form web |

## Ketentuan Pengujian

1. Seluruh pengujian dilakukan pada lingkungan virtual terisolasi dan telah mendapat izin.
2. Target pengujian dibatasi pada Ubuntu Server replika (`192.168.3.5`).
3. Gunakan akun dan data pengujian (`testuser`, `testuser@lab.local`), bukan kredensial pengguna sebenarnya.
4. Dokumentasikan waktu pengujian, hasil, dan bukti pendukung pada `purple-team-log.md`, bukan di dokumen ini.
5. Setiap skenario dijalankan sebelum dan sesudah hardening untuk mengevaluasi efektivitas pengamanan.
