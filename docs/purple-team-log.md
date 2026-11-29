# Purple Team Loop Log, Kelompok 3 B

Mata kuliah: TEK1314 Keamanan Siber (D4 Teknologi Rekayasa Komputer, Sekolah Vokasi IPB University)
Target sistem: Backend replika RoboRace, Ubuntu Server (192.168.3.5), Nginx 1.28.3, Laravel, MySQL/MariaDB
Sumber serangan (Attacker / Kali Linux): 192.168.3.100
Node monitoring (Security Onion): 192.168.3.200

Log ini mencatat siklus lima tahap untuk Item 1 sampai 3 (Reconnaissance: ZAP, WhatWeb, dan Nikto).

---

## Ringkasan Status

| Item | Kategori | Serang | Deteksi | Analisis | Respons | Verifikasi | Status |
|---|---|---|---|---|---|---|---|
| 1 OWASP ZAP | Reconnaissance | Memetakan rute dan header | Sebagian (Wireshark) | Selesai | Selesai | Selesai | Sebagian tertutup |
| 2 WhatWeb | Reconnaissance | Memetakan versi server | Tidak terdokumentasi | Selesai | Selesai | Selesai | Tertutup |
| 3 Nikto | Reconnaissance | 10 item, sertifikat tidak cocok | Tidak terdokumentasi | Selesai | Selesai | Selesai | Sebagian tertutup |

---

## Item 1: OWASP ZAP Baseline Scan

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | `zap-baseline.py -t https://192.168.3.5 -r s2_zap_before.html -J s2_zap_before.json`. Hasil: FAIL 0, PASS 50, WARN 12. | Lalu lintas TLS antara 192.168.3.5 dan 192.168.3.100 tertangkap di Wireshark pada Monitoring Node. | ![Ringkasan sebelum](redteam/evidence/s2a_zap_before_summary.jpeg) ![PASS sebelum](redteam/evidence/s2a_zap_before_pass.jpeg) ![WARN sebelum](redteam/evidence/s2a_zap_before_warnings.jpeg) ![Wireshark](blueteam/evidence/wireshark_trafik_192.168.3.5_vs_3.100.jpeg) |
| 2. Deteksi | Tidak berlaku. | Sebagian. Rekaman Wireshark tersimpan, tetapi alert Security Onion untuk pemindaian ZAP tidak terdokumentasi. | Rekaman Wireshark di atas. |
| 3. Analisis | ZAP memetakan rute dan header keamanan. | WARN disebabkan oleh cookie tanpa Secure dan HttpOnly, tidak adanya CSP, SRI, dan Permissions-Policy, serta kebocoran versi di header. Sebagian WARN bersifat desain, misalnya `XSRF-TOKEN` tanpa HttpOnly yang sesuai dengan Laravel. | Tidak berupa gambar. |
| 4. Respons (Mitigasi) | Tidak berlaku. | `server_tokens off;` dan header CSP, Cache-Control, HSTS, X-Frame-Options, nosniff, Referrer-Policy diterapkan di Nginx. `config/session.php` diatur dengan secure, http_only, dan same_site=lax. | ![Nginx](blueteam/evidence/after_nginx_server_tokens_headers.jpeg) ![Session](blueteam/evidence/after_session_cookie_config.jpeg) ![.env](blueteam/evidence/after_env_verification.jpeg) |
| 5. Verifikasi | ZAP dijalankan ulang dengan nama `s2_zap_after`. Hasil: FAIL 0, PASS 56, WARN 12. Sisa WARN: cookie belum Secure, CSP masih memuat `unsafe-inline` dan `unsafe-eval`, Permissions-Policy belum ada. | Status deteksi tidak berubah dari Tahap 2. Sisa risiko dicatat sebagai risiko residual. | ![Ringkasan sesudah](redteam/evidence/s2a_zap_after_summary.jpeg) ![PASS sesudah](redteam/evidence/s2a_zap_after_pass.jpeg) ![WARN sesudah](redteam/evidence/s2a_zap_after_warnings.jpeg) |

Catatan: `s2a_zap_after_pass.jpeg` masih memuat perintah dengan nama `s2_zap_before`. Ambil ulang dengan nama yang benar.

## Item 2: WhatWeb Fingerprinting

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | `whatweb -v https://192.168.3.5`. Hasil: `nginx[1.28.3] (Ubuntu)` terlihat di header. | Versi server dan sistem operasi terbuka di header respons. | ![Ringkasan](redteam/evidence/s2b_whatweb_before_summary.jpeg) ![Detail](redteam/evidence/s2b_whatweb_before_detail.jpeg) ![Header](redteam/evidence/s2b_headers_before.jpeg) |
| 2. Deteksi | Tidak berlaku. | Tidak terdokumentasi. Tidak ada alert Security Onion yang disimpan untuk pemindaian ini. | Tidak ada bukti deteksi yang tersimpan. |
| 3. Analisis | Versi nginx dan OS dipakai untuk menentukan target yang spesifik. | Kontrol yang kurang adalah `server_tokens off`. Informasi ini memudahkan pencarian kerentanan untuk versi tertentu. | Tidak berupa gambar. |
| 4. Respons (Mitigasi) | Tidak berlaku. | `server_tokens off;` diterapkan di blok server HTTPS. | ![Nginx](blueteam/evidence/after_nginx_server_tokens_headers.jpeg) |
| 5. Verifikasi | WhatWeb dijalankan ulang. Hasil: nginx tanpa versi dan tanpa OS. | Header CSP terdeteksi. Cache-Control pada keluaran ini masih `no-cache, private` dan perlu diambil ulang. | ![Ringkasan sesudah](redteam/evidence/s2b_whatweb_after_summary.jpeg) ![Header sesudah](redteam/evidence/s2b_headers_after.jpeg) ![CSP](redteam/evidence/s2b_headers_after_csp.jpeg) |

## Item 3: Nikto Misconfiguration dan SSL Scan

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | `nikto -h https://192.168.3.5 -ssl -o nikto_https_result.txt`. Hasil: 10 item, sertifikat CN 192.168.50.130 tidak cocok dengan IP target, nginx 1.28.3 dinyatakan usang. | Sertifikat tidak sesuai dengan IP target. | ![Nikto sebelum](redteam/evidence/s2c_nikto_before.jpeg) |
| 2. Deteksi | Tidak berlaku. | Tidak terdokumentasi. Tidak ada alert Security Onion yang disimpan untuk Nikto. | Tidak ada bukti deteksi yang tersimpan. |
| 3. Analisis | Nikto memetakan misconfiguration dan kesalahan SSL. | Sertifikat dibuat untuk IP lama. Kebocoran versi terjadi karena `server_tokens` belum dimatikan saat itu. | Tidak berupa gambar. |
| 4. Respons (Mitigasi) | Tidak berlaku. | `ssl_certificate` diarahkan ke `/etc/ssl/certs/nginx-roborace.crt` dan `/etc/ssl/private/nginx-roborace.key`. `nginx -t` berhasil dan reload dilakukan. | ![Reload Nginx](blueteam/evidence/after_nginx_test_reload.jpeg) |
| 5. Verifikasi | Nikto dijalankan ulang. Hasil: 7 item, CN 192.168.3.5. Sertifikat masih self-signed. | Sisa temuan: cookie tanpa Secure, Permissions-Policy belum ada, CORS wildcard di `/api/soap/?wsdl=1`. | ![Nikto sesudah](redteam/evidence/s2c_nikto_after.jpeg) |

---
