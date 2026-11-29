# Purple Team Loop Log, Kelompok 3 B

Mata kuliah: TEK1314 Keamanan Siber
Target sistem: Backend replika RoboRace, Ubuntu Server (192.168.3.5), Nginx 1.28.3, Laravel, MySQL/MariaDB
Sumber serangan (Attacker / Kali Linux): 192.168.3.100
Node monitoring (Security Onion): 192.168.3.200
Fokus: Skenario 1 (Web/API), Skenario 2 (Reconnaissance), dan Skenario 3 (Exploitation / Akses)

Status yang belum lengkap ditandai **Belum**. Bukti berupa tautan relatif terhadap folder `docs/`.

---

## Item 1a: HTTP Host Header Injection (X-Forwarded-Host)

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | `curl -sk -i -H "X-Forwarded-Host: evil.com" https://192.168.3.5 \| grep "evil.com"`. Hasil: tidak ada keluaran, domain palsu tidak dipantulkan ke respons. | Amati apakah terdeteksi di Security Onion atau log. | [Uji X-Forwarded-Host](redteam/evidence/s1a_host_header_injection.jpeg) |
| 2. Deteksi | — | **Belum.** Belum ada screenshot alert Security Onion. Cari `evil.com` di log Nginx dan catat hasilnya. | Belum |
| 3. Analisis | Teknik menyisipkan header untuk menguji apakah aplikasi membangun URL dari host yang dikirim klien. | Serangan gagal karena aplikasi tidak memantulkan header ke respons. Konfigurasi proxy belum diverifikasi. | Tidak berupa gambar |
| 4. Respons (Mitigasi) | — | Tidak diperlukan, karena serangan gagal pada Tahap 1. | — |
| 5. Verifikasi | **Belum** diuji ulang. Uji cepat dengan perintah yang sama disarankan. | — | Belum |

## Item 1b: Endpoint Probing Liferay (/api/jsonws/index.jsp)

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | `curl -sk -i https://192.168.3.5/api/jsonws/index.jsp`. Hasil: HTTP 404 dengan JSON `"The route api/jsonws/index.jsp could not be found."`. Target bukan Liferay. | Amati apakah terdeteksi di Security Onion atau log. | [Respons endpoint](redteam/evidence/s1b_liferay_endpoint_404.jpeg) |
| 2. Deteksi | — | **Belum.** Cari entri 404 pada `/api/jsonws/index.jsp` di log Nginx dan alert Security Onion. | Belum |
| 3. Analisis | Mencari endpoint yang terkait RCE Liferay. Target ternyata bukan Liferay. | Serangan gagal. Respons 404 tetap membocorkan Ubuntu, Nginx, dan Laravel. Dinilai sebagai risiko rendah. | Tidak berupa gambar |
| 4. Respons (Mitigasi) | — | Tidak diperlukan, karena serangan gagal pada Tahap 1. | — |
| 5. Verifikasi | **Belum** diuji ulang. | — | Belum |

## Item 1c: SSRF melalui Request-Target

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | `curl -sk -i --request-target "https://100.100.100.200/latest/meta-data/" https://192.168.3.5`. Hasil: 404 dari Laravel, permintaan tidak diteruskan ke layanan metadata. | Amati log Nginx dan capture paket. | [Perintah SSRF](redteam/evidence/s1c_ssrf_command.jpeg), [Respons](redteam/evidence/s1c_ssrf_response.jpeg), [Sumber HTML](redteam/evidence/s1c_ssrf_html_source.jpeg) |
| 2. Deteksi | — | **Belum.** Cari permintaan ke `100.100.100.200` di log atau alert Security Onion. | Belum |
| 3. Analisis | Mengirim request-target absolut untuk menguji apakah server berfungsi sebagai proxy terbuka. | Server memproses jalur secara lokal. Tidak ada proxy terbuka pada konfigurasi. | Tidak berupa gambar |
| 4. Respons (Mitigasi) | — | Tidak diperlukan, karena serangan gagal pada Tahap 1. | — |
| 5. Verifikasi | **Belum** diuji ulang. | — | Belum |

## Item 2a: OWASP ZAP Baseline Scan

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | `zap-baseline.py -t https://192.168.3.5 -r s2_zap_before.html -J s2_zap_before.json`. Hasil: FAIL 0, PASS 50, WARN 12. | Lalu lintas TLS tertangkap Wireshark pada Monitoring Node. | [Ringkasan](redteam/evidence/s2a_zap_before_summary.jpeg), [PASS](redteam/evidence/s2a_zap_before_pass.jpeg), [WARN](redteam/evidence/s2a_zap_before_warnings.jpeg), [Wireshark](blueteam/evidence/wireshark_trafik_192.168.3.5_vs_3.100.jpeg) |
| 2. Deteksi | — | **Sebagian.** Rekaman Wireshark sudah ada. Alert Security Onion **belum**. | Sebagian |
| 3. Analisis | Memetakan rute dan header keamanan. | WARN disebabkan oleh cookie tanpa Secure dan HttpOnly, tidak adanya CSP, SRI, dan Permissions-Policy, serta kebocoran versi pada header. Sebagian WARN bersifat desain (contoh: `XSRF-TOKEN` tanpa HttpOnly, sesuai Laravel). | Tidak berupa gambar |
| 4. Respons (Mitigasi) | — | `server_tokens off;`; header CSP, Cache-Control, HSTS, X-Frame-Options, nosniff, Referrer-Policy; `config/session.php` (secure, http_only, same_site=lax). Diff konfigurasi **belum** tersedia. | [Nginx](blueteam/evidence/after_nginx_server_tokens_headers.jpeg), [Session](blueteam/evidence/after_session_cookie_config.jpeg), [.env](blueteam/evidence/after_env_verification.jpeg) |
| 5. Verifikasi | `zap-baseline.py` diulang dengan nama `s2_zap_after`. Hasil: FAIL 0, PASS 56, WARN 12. Sisa: cookie belum Secure, CSP masih `unsafe-inline`/`unsafe-eval`, Permissions-Policy belum ada. | Tidak ada perubahan pada alert, status deteksi tetap **Belum**. | [Ringkasan](redteam/evidence/s2a_zap_after_summary.jpeg), [PASS](redteam/evidence/s2a_zap_after_pass.jpeg), [WARN](redteam/evidence/s2a_zap_after_warnings.jpeg) |

Catatan: `s2a_zap_after_pass.jpeg` masih memuat perintah dengan nama `s2_zap_before`. Ambil ulang dengan nama yang benar.

## Item 2b: WhatWeb Fingerprinting

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | `whatweb -v https://192.168.3.5`. Hasil: `nginx[1.28.3] (Ubuntu)` terlihat di header. | Amati log dan lalu lintas. | [Ringkasan](redteam/evidence/s2b_whatweb_before_summary.jpeg), [Detail](redteam/evidence/s2b_whatweb_before_detail.jpeg), [Header](redteam/evidence/s2b_headers_before.jpeg) |
| 2. Deteksi | — | **Belum.** Belum ada alert Security Onion untuk pemindaian ini. | Belum |
| 3. Analisis | Memetakan teknologi dan versi server. | Versi nginx dan OS terbuka di header, sehingga memudahkan penyerang menargetkan versi tertentu. Kontrol yang kurang: `server_tokens off`. | Tidak berupa gambar |
| 4. Respons (Mitigasi) | — | `server_tokens off;`. | [Nginx](blueteam/evidence/after_nginx_server_tokens_headers.jpeg) |
| 5. Verifikasi | `whatweb -v` diulang setelah mitigasi. Hasil: nginx tanpa versi dan tanpa OS. | — | [Ringkasan](redteam/evidence/s2b_whatweb_after_summary.jpeg), [Header](redteam/evidence/s2b_headers_after.jpeg), [CSP](redteam/evidence/s2b_headers_after_csp.jpeg) |

Catatan: `s2b_headers_after.jpeg` masih memuat `Cache-Control: no-cache, private`. Ambil ulang dengan `curl -I` setelah reload.

## Item 2c: Nikto Misconfiguration dan SSL Scan

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | `nikto -h https://192.168.3.5 -ssl -o nikto_https_result.txt`. Hasil: 10 item, sertifikat CN 192.168.50.130 tidak cocok dengan IP target, nginx 1.28.3 dinyatakan usang. | Amati lalu lintas SSL. | [Nikto sebelum](redteam/evidence/s2c_nikto_before.jpeg) |
| 2. Deteksi | — | **Belum.** | Belum |
| 3. Analisis | Mencari misconfiguration dan kesalahan SSL. | Sertifikat dibuat untuk IP lama. Kebocoran versi terjadi karena `server_tokens` belum dimatikan. | Tidak berupa gambar |
| 4. Respons (Mitigasi) | — | `ssl_certificate` diarahkan ke `/etc/ssl/certs/nginx-roborace.crt` dan `/etc/ssl/private/nginx-roborace.key`. `nginx -t` OK dan reload berhasil. Diff konfigurasi **belum** tersedia. | [Reload](blueteam/evidence/after_nginx_test_reload.jpeg) |
| 5. Verifikasi | `nikto` diulang setelah mitigasi. Hasil: 7 item, CN 192.168.3.5. Masih self-signed. Sisa: cookie tanpa Secure, Permissions-Policy belum ada, CORS wildcard di `/api/soap/?wsdl=1`. | — | [Nikto sesudah](redteam/evidence/s2c_nikto_after.jpeg) |

## Item 3b: Brute-Force SSH

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | `hydra -l testuser -P wordlist_uji.txt -t 4 -w 3 ssh://192.168.3.5:2222`. Hasil: `does not support password authentication (method reply 4)`. | Amati log auth. | [Hydra SSH](redteam/evidence/s3b_ssh_hydra_no_password_auth.jpeg) |
| 2. Deteksi | — | **Belum.** Cari percobaan gagal pada `/var/log/auth.log` dan catat hasilnya. | Belum |
| 3. Analisis | Mencoba autentikasi password untuk menguji ketahanan SSH. | Server menolak password karena `PasswordAuthentication no`. Kontrol A1 pada checklist berperan. | Tidak berupa gambar |
| 4. Respons (Mitigasi) | — | Sudah ada sebelum pengujian: key authentication, `PermitRootLogin` dinonaktifkan, Fail2ban aktif. | [SSH root](blueteam/evidence/After%20-%20SSH%20Root%20and%20Password%20Authentication%20Restriction.jpeg), [SSH key](blueteam/evidence/After%20-%20SSH%20Key-Based%20Authentication%20Verification.jpeg), [Fail2ban](blueteam/evidence/After%20-%20Fail2ban%20Service%20Activation%20and%20Verification.jpeg) |
| 5. Verifikasi | **Belum** diuji ulang, tetapi gagal sejak Tahap 1. | — | Belum |

## Item 3c: Brute-Force Form Login

| Tahap | Red Team | Blue Team | Bukti |
|---|---|---|---|
| 1. Serang (Baseline) | `hydra -l testuser@lab.local ... https-post-form "/login:...:F=These credentials do not match"`. Hasil: 4 password dilaporkan valid, tetapi **false positive**. | Amati log Laravel. | [Hydra form](redteam/evidence/s3c_hydra_form_false_positive.jpeg) |
| 2. Deteksi | — | **Belum.** | Belum |
| 3. Analisis | Mencoba brute-force form login. | Server merespons HTTP 419 (CSRF Token Mismatch), sehingga failure string tidak muncul dan Hydra salah menganggap percobaan berhasil. Proteksi CSRF berfungsi. | Tidak berupa gambar |
| 4. Respons (Mitigasi) | — | Belum ada mitigasi tambahan. Rate limiting direkomendasikan. | Belum |
| 5. Verifikasi | Uji ulang dengan skrip yang mengambil token dan cookie sesi di setiap percobaan. **Belum** dilakukan. | — | Belum |

---

## Catatan Sebelum Minggu ke-11

1. Tahap 2 (deteksi) untuk semua item belum memiliki screenshot alert Security Onion. Ini kekurangan terbesar dan harus dilengkapi.
2. Tahap 4 belum memiliki diff konfigurasi sebelum dan sesudah perubahan.
3. Item 1a, 1b, 1c, dan 3b belum diuji ulang di Tahap 5. Uji cepat tetap disarankan.
4. Item 3c harus diuji ulang dengan skrip CSRF yang valid sebelum dianggap selesai.

