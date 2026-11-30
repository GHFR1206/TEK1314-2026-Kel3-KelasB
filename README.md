# SOC Engagement: Mengamankan Backend Replika Sistem IoT

Repositori proyek PBL **TEK1314 Keamanan Siber**, D4 Teknologi Rekayasa Komputer, Sekolah Vokasi IPB University, **Kelompok 3 B**.

Proyek ini mensimulasikan insiden keamanan siber pada replika backend sistem IoT: aplikasi web monitoring kompetisi robot **RoboRace** berbasis Laravel dan MySQL/MariaDB, dijalankan di Ubuntu Server dengan Nginx sebagai reverse proxy. Seluruh pengujian dilakukan di lab virtual terisolasi, pada replika, dengan data dummy. Tidak ada sistem produksi atau data pengguna yang disentuh.

---

## Tim

| Peran | Nama | NIM |
|---|---|---|
| Lead | Asti Indriyanti | J0404241060 |
| Blue Team | Ghifari Hamdanigiar | J0404241050 |
| Red Team | Muhammad Fauzan Azhim | J0404241087 |

Lead mengoordinasikan dokumen dan presentasi. Blue Team mengerjakan hardening, monitoring, dan mitigasi. Red Team mengerjakan perencanaan dan eksekusi serangan.

---

## Latar Belakang dan Tujuan

Sistem IoT kompetisi robot mengirimkan data hasil pertandingan ke backend. Backend ini menjadi target yang menarik karena memuat data operasional, tampilan publik, dan akses administrasi. Proyek ini bertujuan untuk:

1. Membangun replika backend dengan teknologi yang sama dengan sistem asli.
2. Menjalankan serangan terkontrol dari tiga kategori: reconnaissance, eksploitasi akses, dan pengujian kerentanan web/API.
3. Menjalankan siklus Purple Team Loop: serang, deteksi, analisis, mitigasi, dan verifikasi ulang.
4. Menyusun incident report mengacu NIST SP 800-61r2.

---

## Topologi Lab

Seluruh node berada dalam satu subnet **192.168.3.0/24**.

| Node | IP | Sistem operasi | Fungsi |
|---|---|---|---|
| Target Node | 192.168.3.5 | Ubuntu Server 26.04 LTS | Nginx 1.28.3, Laravel, MySQL/MariaDB |
| Attacker Node | 192.168.3.100 | Kali Linux | Pelaksanaan serangan (curl, ZAP, WhatWeb, Nikto, Hydra) |
| Monitoring Node | 192.168.3.200 | Security Onion | Pemantauan lalu lintas dan alert |

Topologi dan skema IP: [docs/design/topology.png](docs/design/topology.png), [docs/design/ip_plan.md](docs/design/ip_plan.md).

---

## Deklarasi Tech Stack

Pemetaan dari sistem IoT asli ke Target Node replika. Rincian lengkap ada di [docs/presentation-minggu9/tech_stack_declaration.md](docs/presentation-minggu9/tech_stack_declaration.md).

| Komponen | Proyek IoT asli | Replika (Target Node) |
|---|---|---|
| Sistem operasi | Ubuntu Server sebagai server aplikasi | Ubuntu Server 26.04 LTS |
| Database | MySQL untuk data kompetisi, tim, dan skor | MySQL 8.4 dengan database Laravel |
| Protokol | HTTP REST antara perangkat dan backend | HTTP/HTTPS melalui Nginx |
| Dashboard | Dashboard web untuk memantau kompetisi | Aplikasi Laravel di browser |
| Web server | Nginx untuk melayani aplikasi web | Nginx 1.28.3, redirect HTTP ke HTTPS, TLS 1.2 dan 1.3 |
| Autentikasi | Autentikasi pengguna dan pembatasan hak akses | SSH key, UFW, Fail2ban, hak akses DB terbatas |

---

## Tahapan Proyek

Proyek dikerjakan dalam tiga fase sesuai kontrak kuliah.

| Fase | Minggu | Fokus | Hasil utama |
|---|---|---|---|
| 1. Baseline | 1–7 | Membangun lab dan hardening awal | Topologi, IP plan, hardening awal, UTS (minggu 7) |
| 2. Serang dan bertahan | 9–11 | Checkpoint, attack plan, Purple Team Loop | Tech stack, checklist hardening, attack plan, log Purple Team Loop, video demo |
| 3. Penutupan | 12–15 | Incident report dan presentasi final | Incident report NIST, slide final, artefak repositori |

Rincian per minggu ada di [logbook.md](logbook.md).

---

## Hardening

Kontrol dikelompokkan sesuai standar minimum: tiga kategori dengan minimal dua kontrol per kategori. Status dan bukti sebelum serta sesudah tercatat di [docs/blueteam/hardening_checklist.md](docs/blueteam/hardening_checklist.md).

### A. Access & Authentication

| No. | Kontrol | Status |
|---|---|---|
| A1 | SSH password authentication dinonaktifkan, key authentication wajib | Selesai |
| A2 | PermitRootLogin dinonaktifkan | Selesai |
| A3 | Fail2ban aktif untuk melindungi SSH | Selesai |
| A4 | Pemantauan percobaan login SSH oleh Fail2ban | Selesai |
| A5 | Verifikasi autentikasi SSH dengan public key | Selesai |

### B. Service & Attack Surface

| No. | Kontrol | Status |
|---|---|---|
| B1 | UFW deny incoming, hanya port 22, 80, dan 443 diizinkan | Selesai |
| B2 | Akses jaringan ke MySQL 3306 dan 33060 dibatasi | Selesai |
| B3 | MySQL/MariaDB hanya listen di localhost | Selesai |
| B4 | Perbandingan port terbuka sebelum dan sesudah hardening | Selesai |
| B5 | `server_tokens off`, versi Nginx disembunyikan | Selesai |
| B6 | Sertifikat SSL sesuai IP target 192.168.3.5 | Selesai |
| B7 | Header keamanan Nginx: HSTS, X-Frame-Options, nosniff, Referrer-Policy, CSP, Cache-Control | Selesai |

### C. Data & Application

| No. | Kontrol | Status |
|---|---|---|
| C1 | Redirect HTTP ke HTTPS dengan status 301 | Selesai |
| C2 | User database khusus aplikasi `laravel_app` | Selesai |
| C3 | Hak akses user aplikasi dibatasi (least privilege) | Selesai |
| C4 | Permission `.env` dibatasi chmod 600 | Selesai |
| C5 | Atribut cookie sesi `http_only` dan `same_site=lax` | Selesai |

Catatan B7: CSP sudah terpasang dan tervalidasi, tetapi direktif `script-src` dan `style-src` masih memuat `'unsafe-inline'`, dan `script-src` juga memuat `'unsafe-eval'`. Ini akan diperketat pada iterasi berikutnya.

---

## Attack Plan

Attack plan lengkap ada di [docs/redteam/attack_plan.md](docs/redteam/attack_plan.md). Tiga kategori serangan dipakai, dan DoS tidak digunakan.

| Skenario | Kategori | Item | Tools | Target |
|---|---|---|---|---|
| **S1 Web/API** | Web/API/Protokol | 1a Host Header Injection (X-Forwarded-Host) | curl | `https://192.168.3.5` |
| | | 1b Endpoint probing Liferay (`/api/jsonws/index.jsp`) | curl | `https://192.168.3.5` |
| | | 1c SSRF melalui request-target | curl | `https://192.168.3.5` |
| **S2 Reconnaissance** | Reconnaissance | 2a Automated passive scanning | OWASP ZAP (zap-baseline.py) | `https://192.168.3.5` |
| | | 2b Fingerprinting teknologi | WhatWeb | `https://192.168.3.5` |
| | | 2c Misconfiguration dan SSL scanning | Nikto v2.6.1 | `https://192.168.3.5` |
| **S3 Exploitation** | Exploitation / Akses | 3a Inspeksi form login dan token CSRF | curl, grep | `https://192.168.3.5/login` |
| | | 3b Brute-force SSH (`testuser`, port 2222) | THC-Hydra v9.7 | `192.168.3.5:2222` |
| | | 3c Brute-force form login (`testuser@lab.local`) | THC-Hydra v9.7 (https-post-form) | `https://192.168.3.5/login` |

---

## Purple Team Loop

Setiap skenario yang berhasil di Tahap 1 harus melewati lima tahap: serang, deteksi, analisis, mitigasi, dan verifikasi ulang. Log lengkap dengan bukti ada di [docs/purple-team-log.md](docs/purple-team-log.md).

### Ringkasan Status

| Item | Kategori | Serang | Deteksi | Analisis | Respons | Verifikasi | Status |
|---|---|---|---|---|---|---|---|
| 1 OWASP ZAP | Reconnaissance | Memetakan rute dan header | Sebagian (Wireshark) | Selesai | Selesai | Selesai | Sebagian tertutup |
| 2 WhatWeb | Reconnaissance | Memetakan versi server | Tidak terdokumentasi | Selesai | Selesai | Selesai | Tertutup |
| 3 Nikto | Reconnaissance | 10 item, sertifikat tidak cocok | Tidak terdokumentasi | Selesai | Selesai | Selesai | Sebagian tertutup |

Skenario 1 (Web/API) dan Skenario 3 (brute-force SSH) gagal sejak Tahap 1, sehingga tidak ada tahap lanjutan. Detail tiap tahap dan bukti ada di [docs/purple-team-log.md](docs/purple-team-log.md).

---

## Hasil Utama

- **S1 dan brute-force SSH** gagal sejak Tahap 1, sehingga tidak ada celah yang perlu dimitigasi.
- **S2 (reconnaissance)** melewati lima tahap untuk tiga item:
  - ZAP: PASS naik dari 50 menjadi 56, FAIL tetap 0.
  - WhatWeb: versi nginx dan OS tidak lagi terlihat.
  - Nikto: dari 10 menjadi 7 item, dan CN sertifikat sesuai IP target.
- **Klasifikasi insiden (NIST SP 800-61r2):** seluruh skenario berstatus upaya (attempted). Dampak fungsional None. Dampak informasi Low pada reconnaissance.

Ringkasan lengkap ada di [incident report final](docs/final/incident_report.pdf).

---

## Video Demo

Video demo satu siklus Purple Team Loop ada di [docs/final/video_demo.mp4](docs/final/video_demo.mp4).

---

## Dokumen Utama

| Dokumen | Lokasi |
|---|---|
| Incident report final (PDF) | [docs/final/incident_report.pdf](docs/final/incident_report.pdf) |
| Presentasi final (PDF) | [docs/presentation-final/slides.pdf](docs/presentation-final/slides.pdf) |
| Video demo | [docs/final/video_demo.mp4](docs/final/video_demo.mp4) |
| Logbook | [logbook.md](logbook.md) |
| Attack plan | [docs/redteam/attack_plan.md](docs/redteam/attack_plan.md) |
| Purple Team Loop log | [docs/purple-team-log.md](docs/purple-team-log.md) |
| Checklist hardening | [docs/blueteam/hardening_checklist.md](docs/blueteam/hardening_checklist.md) |
| Deklarasi tech stack | [docs/presentation-minggu9/tech_stack_declaration.md](docs/presentation-minggu9/tech_stack_declaration.md) |
| Topologi dan IP plan | [docs/design/](docs/design/) |

---

## Indeks Bukti

Setiap bukti berupa screenshot atau keluaran perintah. Kolom tautan mengarah langsung ke berkas di repositori.

### Bukti Red Team (`docs/redteam/evidence/`)

| Berkas | Keterangan | Tautan |
|---|---|---|
| `s1a_host_header_injection.jpeg` | Uji X-Forwarded-Host: evil.com, tidak ada pantulan | [s1a_host_header_injection.jpeg](docs/redteam/evidence/s1a_host_header_injection.jpeg) |
| `s1b_liferay_endpoint_404.jpeg` | Probing /api/jsonws/index.jsp, respons 404 (bukan Liferay) | [s1b_liferay_endpoint_404.jpeg](docs/redteam/evidence/s1b_liferay_endpoint_404.jpeg) |
| `s1c_ssrf_command.jpeg` | Perintah SSRF dengan --request-target | [s1c_ssrf_command.jpeg](docs/redteam/evidence/s1c_ssrf_command.jpeg) |
| `s1c_ssrf_html_source.jpeg` | Sumber HTML halaman 404 hasil uji SSRF | [s1c_ssrf_html_source.jpeg](docs/redteam/evidence/s1c_ssrf_html_source.jpeg) |
| `s1c_ssrf_response.jpeg` | Respons SSRF: 404 dari Laravel | [s1c_ssrf_response.jpeg](docs/redteam/evidence/s1c_ssrf_response.jpeg) |
| `s2a_zap_after_pass.jpeg` | ZAP sesudah: daftar PASS (46 URL). Perlu diambil ulang, nama file perintah masih s2_zap_before | [s2a_zap_after_pass.jpeg](docs/redteam/evidence/s2a_zap_after_pass.jpeg) |
| `s2a_zap_after_summary.jpeg` | ZAP sesudah: FAIL 0, PASS 56, WARN 12 | [s2a_zap_after_summary.jpeg](docs/redteam/evidence/s2a_zap_after_summary.jpeg) |
| `s2a_zap_after_warnings.jpeg` | ZAP sesudah: daftar WARN | [s2a_zap_after_warnings.jpeg](docs/redteam/evidence/s2a_zap_after_warnings.jpeg) |
| `s2a_zap_before_pass.jpeg` | ZAP sebelum: daftar PASS dan perintah zap-baseline | [s2a_zap_before_pass.jpeg](docs/redteam/evidence/s2a_zap_before_pass.jpeg) |
| `s2a_zap_before_summary.jpeg` | ZAP sebelum: FAIL 0, PASS 50, WARN 12 | [s2a_zap_before_summary.jpeg](docs/redteam/evidence/s2a_zap_before_summary.jpeg) |
| `s2a_zap_before_warnings.jpeg` | ZAP sebelum: daftar WARN | [s2a_zap_before_warnings.jpeg](docs/redteam/evidence/s2a_zap_before_warnings.jpeg) |
| `s2b_headers_after.jpeg` | Header sesudah: Server nginx tanpa versi. Cache-Control perlu diambil ulang | [s2b_headers_after.jpeg](docs/redteam/evidence/s2b_headers_after.jpeg) |
| `s2b_headers_after_csp.jpeg` | Header sesudah: CSP dan Cache-Control no-store | [s2b_headers_after_csp.jpeg](docs/redteam/evidence/s2b_headers_after_csp.jpeg) |
| `s2b_headers_before.jpeg` | Header sebelum: Server nginx/1.28.3 (Ubuntu) | [s2b_headers_before.jpeg](docs/redteam/evidence/s2b_headers_before.jpeg) |
| `s2b_whatweb_after_summary.jpeg` | WhatWeb sesudah: nginx tanpa versi dan OS | [s2b_whatweb_after_summary.jpeg](docs/redteam/evidence/s2b_whatweb_after_summary.jpeg) |
| `s2b_whatweb_before_detail.jpeg` | WhatWeb sebelum: detail plugin, versi 1.28.3 | [s2b_whatweb_before_detail.jpeg](docs/redteam/evidence/s2b_whatweb_before_detail.jpeg) |
| `s2b_whatweb_before_summary.jpeg` | WhatWeb sebelum: nginx 1.28.3 (Ubuntu) | [s2b_whatweb_before_summary.jpeg](docs/redteam/evidence/s2b_whatweb_before_summary.jpeg) |
| `s2c_nikto_after.jpeg` | Nikto sesudah: 7 item, CN 192.168.3.5 | [s2c_nikto_after.jpeg](docs/redteam/evidence/s2c_nikto_after.jpeg) |
| `s2c_nikto_before.jpeg` | Nikto sebelum: 10 item, CN 192.168.50.130 | [s2c_nikto_before.jpeg](docs/redteam/evidence/s2c_nikto_before.jpeg) |
| `s3a_login_form_inspection.jpeg` | Pemetaan form login dan token CSRF | [s3a_login_form_inspection.jpeg](docs/redteam/evidence/s3a_login_form_inspection.jpeg) |
| `s3b_ssh_hydra_no_password_auth.jpeg` | Hydra SSH: password auth nonaktif (method reply 4) | [s3b_ssh_hydra_no_password_auth.jpeg](docs/redteam/evidence/s3b_ssh_hydra_no_password_auth.jpeg) |
| `s3c_hydra_form_false_positive.jpeg` | Hydra form login: false positive (respons 419) | [s3c_hydra_form_false_positive.jpeg](docs/redteam/evidence/s3c_hydra_form_false_positive.jpeg) |

### Bukti Blue Team (`docs/blueteam/evidence/`)

| Berkas | Keterangan | Tautan |
|---|---|---|
| `06_wireshark_trafik_192.168.3.5_vs_3.100.jpeg` | Rekaman Wireshark: sesi TLS 192.168.3.5 dan 192.168.3.100 | [06_wireshark_trafik_192.168.3.5_vs_3.100.jpeg](docs/blueteam/evidence/06_wireshark_trafik_192.168.3.5_vs_3.100.jpeg) |
| `after_env_verification.jpeg` | Verifikasi konfigurasi .env (APP_URL dan SESSION_SECURE_COOKIE) | [after_env_verification.jpeg](docs/blueteam/evidence/after_env_verification.jpeg) |
| `after_nginx_server_tokens_headers.jpeg` | Blok HTTPS Nginx: server_tokens off dan header keamanan | [after_nginx_server_tokens_headers.jpeg](docs/blueteam/evidence/after_nginx_server_tokens_headers.jpeg) |
| `after_nginx_test_reload.jpeg` | nginx -t berhasil dan reload Nginx | [after_nginx_test_reload.jpeg](docs/blueteam/evidence/after_nginx_test_reload.jpeg) |
| `after_session_cookie_config.jpeg` | config/session.php: http_only dan same_site | [after_session_cookie_config.jpeg](docs/blueteam/evidence/after_session_cookie_config.jpeg) |

---

## Struktur Repositori

```
.
├── README.md                    ringkasan dan indeks proyek
├── logbook.md                   catatan progres dari awal hingga akhir
└── docs/
    ├── design/                  topologi dan IP plan
    ├── presentation-minggu9/    deklarasi tech stack dan slide checkpoint
    ├── blueteam/
    │   ├── hardening_checklist.md
    │   └── evidence/            bukti hardening dan monitoring
    ├── redteam/
    │   ├── attack_plan.md
    │   └── evidence/            bukti serangan dan verifikasi
    ├── purple-team-log.md       log lima tahap per item
    ├── final/
    │   ├── incident_report.pdf
    │   └── video_demo.mp4
    └── presentation-final/
        └── slides.pdf
```

---
