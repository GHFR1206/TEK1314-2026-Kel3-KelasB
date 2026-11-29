# Logbook Proyek PBL SOC Engagement, Kelompok 3 B

Mata kuliah: TEK1314 Keamanan Siber
Judul proyek: Simulated SOC Engagement, Mengamankan Infrastruktur Backend Sistem IoT
Sistem yang dilindungi: Web monitoring kompetisi robot RoboRace (Laravel, MySQL/MariaDB, Nginx 1.28.3 di Ubuntu Server)
Subnet lab: 192.168.3.0/24
Repositori: [github.com/GHFR1206/TEK1314-2026-Kel3-KelasB](https://github.com/GHFR1206/TEK1314-2026-Kel3-KelasB)

Peran tim: Lead, Blue Team, dan Red Team. Nama anggota tercantum di README repositori.

---

## Ringkasan Proyek

Proyek ini mensimulasikan insiden keamanan siber pada replika backend sistem IoT. Lab terdiri dari tiga node: Target Node (Ubuntu Server 192.168.3.5), Attacker Node (Kali Linux 192.168.3.100), dan Monitoring Node (Security Onion 192.168.3.200). Pekerjaan berjalan dalam tiga fase sesuai kontrak kuliah: baseline dan hardening awal, serangan dan Purple Team Loop, lalu penutupan dengan incident report final.

---

## Fase 1: Baseline dan Hardening Awal (Minggu 1–7)

| Minggu | Kegiatan | Hasil |
|---|---|---|
| 1–3 | Instalasi CyberOps Workstation dan Security Onion. Perancangan topologi Attacker–Target–Monitoring. | Lab siap digunakan, node terhubung dalam subnet 192.168.3.0/24. |
| 4 | Pembuatan repositori GitHub dan dokumen desain. | [`docs/design/topology.png`](docs/design/topology.png) dan [`docs/design/ip_plan.md`](docs/design/ip_plan.md) tersimpan. |
| 5–7 | Hardening awal pada Target Node. | SSH key-only, PermitRootLogin dinonaktifkan, Fail2ban aktif, UFW deny incoming (22, 80, 443), MySQL hanya listen di localhost, user database khusus `laravel_app`, `.env` dengan chmod 600, redirect HTTP ke HTTPS (301). |
| 7 | UTS Praktikum. | Selesai. |

---

## Fase 2: Serangan dan Purple Team Loop (Minggu 8–11)

### Minggu 9: Checkpoint Presentasi

| Kegiatan | Hasil |
|---|---|
| Deklarasi tech stack dan replikasi. | [`docs/presentation-minggu9/tech_stack_declaration.md`](docs/presentation-minggu9/tech_stack_declaration.md). Ubuntu Server 26.04 LTS, MySQL 8.4, Nginx 1.28.3, HTTP/HTTPS, SSH key, UFW, Fail2ban. |
| Checklist hardening kategori A, B, dan C. | [`docs/blueteam/hardening_checklist.md`](docs/blueteam/hardening_checklist.md) dengan bukti sebelum dan sesudah. |
| Presentasi checkpoint. | Slide dikumpulkan sebelum sesi dimulai dalam format PDF. |

### Minggu 10: Attack Plan dan Baseline Serangan

Attack plan disusun dengan tiga kategori serangan. Kategori Availability (DoS) tidak digunakan.

| Skenario | Kategori | Tools | Target |
|---|---|---|---|
| S1 Web/API | Header injection, endpoint probing Liferay, SSRF | curl | `https://192.168.3.5` |
| S2 Reconnaissance | Pemindaian ZAP, fingerprinting WhatWeb, scan Nikto | OWASP ZAP, WhatWeb, Nikto | `https://192.168.3.5` |
| S3 Exploitation | Brute-force SSH, inspeksi form login | Hydra, curl | `192.168.3.5:2222`, `https://192.168.3.5/login` |

Pengujian baseline dijalankan pada 29 November 2026. Hasil dan bukti tersimpan di [`docs/redteam/evidence/`](docs/redteam/evidence/).

Catatan hasil baseline:
- S1: ketiga sub-uji gagal, target tidak rentan.
- S2: ZAP mencatat FAIL 0, PASS 50, WARN 12. WhatWeb memperlihatkan nginx 1.28.3 dan Ubuntu. Nikto mencatat 10 item dengan sertifikat CN 192.168.50.130.
- S3: brute-force SSH gagal karena password authentication dinonaktifkan. Percobaan Hydra pada form login menghasilkan false positive akibat respons HTTP 419 (CSRF Token Mismatch).

### Minggu 11: Mitigasi dan Verifikasi (Purple Team Loop)

| Kegiatan | Hasil |
|---|---|
| Penerapan `server_tokens off` di Nginx. | Versi nginx dan OS tidak lagi terlihat pada header. |
| Penerapan header keamanan: CSP, Cache-Control, HSTS, X-Frame-Options, nosniff, Referrer-Policy. | Header tercatat di konfigurasi Nginx. |
| Konfigurasi `config/session.php` (http_only, same_site lax) dan verifikasi `.env`. | Konfigurasi tersimpan dan terverifikasi. |
| Pembaruan sertifikat SSL ke `/etc/ssl/certs/nginx-roborace.crt`, lalu `nginx -t` dan reload. | Sertifikat CN 192.168.3.5. Konfigurasi valid dan berhasil dimuat ulang. |
| Pemindaian ulang ZAP, WhatWeb, dan Nikto. | ZAP: FAIL 0, PASS 56, WARN 12. WhatWeb: versi tersembunyi. Nikto: 7 item. |
| Rekaman lalu lintas dengan Wireshark pada Monitoring Node. | Lalu lintas TLS antara 192.168.3.5 dan 192.168.3.100 tertangkap. |

Status siklus Purple Team Loop:
- S2 (Item 1 ZAP, Item 2 WhatWeb, Item 3 Nikto) melalui lima tahap.
- S1 dan S3 (brute-force SSH) gagal sejak Tahap 1, sehingga tidak ada tahap lanjutan.

Detail tahap per item tercatat di [`docs/purple-team-log.md`](docs/purple-team-log.md).

---

## Fase 3: Penutupan (Minggu 12–15)

### Minggu 12–13: Incident Report dan Remediasi

| Kegiatan | Hasil |
|---|---|
| Penyusunan incident report mengacu NIST SP 800-61r2. | Delapan bagian: ringkasan eksekutif, tech stack dan arsitektur, preparation, detection and analysis, containment and recovery, verifikasi, post-incident, dan lampiran. |
| Klasifikasi insiden per skenario. | Seluruh skenario berstatus upaya (attempted). Dampak fungsional None. Dampak informasi Low pada reconnaissance. |
| Remediasi kontrol hardening. | Kontrol mitigasi M1–M4 tercatat di incident report. |

### Minggu 14–15: Final Presentation dan Artefak

| Kegiatan | Hasil |
|---|---|
| Pembuatan slide presentasi final. | [slides.pdf](docs/presentation-final/slides.pdf) (sumber: `SOC_Engagement_Final_Kel3B.pptx`), sebelas slide sesuai struktur Bagian VII panduan. |
| Video demo Purple Team Loop. | [video_demo.mp4](docs/final/video_demo.mp4) (sumber: `hasil_gabungan.mp4`), durasi 5 menit 35 detik, 13 langkah. |
| Incident report final. | [incident_report.pdf](docs/final/incident_report.pdf) (versi Word: `incident_report_final.docx`), dengan gambar bukti dari repositori. |
| Lengkapi artefak repositori. | `attack_plan.md`, `purple-team-log.md`, `hardening_checklist.md`, evidence Red Team dan Blue Team, serta README. |

---

## Daftar Artefak di Repositori

| Berkas | Lokasi |
|---|---|
| Topologi dan skema IP | [`docs/design/topology.png`](docs/design/topology.png), [`docs/design/ip_plan.md`](docs/design/ip_plan.md) |
| Deklarasi tech stack | [`docs/presentation-minggu9/tech_stack_declaration.md`](docs/presentation-minggu9/tech_stack_declaration.md) |
| Checklist hardening | [`docs/blueteam/hardening_checklist.md`](docs/blueteam/hardening_checklist.md) |
| Bukti hardening | [`docs/blueteam/evidence/`](docs/blueteam/evidence/) |
| Attack plan | [`docs/redteam/attack_plan.md`](docs/redteam/attack_plan.md) |
| Bukti serangan dan verifikasi | [`docs/redteam/evidence/`](docs/redteam/evidence/) |
| Purple Team Loop log | [`docs/purple-team-log.md`](docs/purple-team-log.md) |
| Incident report final | [`docs/final/incident_report.pdf`](docs/final/incident_report.pdf) |
| Video demo | [`docs/final/video_demo.mp4`](docs/final/video_demo.mp4) (atau tautan di README) |
| Slide presentasi | [`docs/presentation-final/slides.pdf`](docs/presentation-final/slides.pdf) |
| Logbook | [logbook.md](logbook.md) |

---
