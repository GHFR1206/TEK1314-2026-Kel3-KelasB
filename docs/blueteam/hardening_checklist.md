# Hardening Checklist

Replika Target Node: Ubuntu Server 26.04 LTS (`192.168.3.5`), Nginx 1.28.3, Laravel, MySQL 8.4.

Status yang dipakai: **Selesai** untuk kontrol yang sudah diterapkan dan diverifikasi dengan bukti. Setiap kontrol memiliki bukti sebelum (jika ada) dan sesudah hardening. Tautan bukti relatif terhadap folder `docs/blueteam/`.

## Ringkasan

| Kategori | Jumlah kontrol | Selesai |
|---|---|---|
| A. Access & Authentication | 5 | 5 |
| B. Service & Attack Surface | 7 | 7 |
| C. Data & Application | 5 | 5 |

## A. Access & Authentication

| No. | Kontrol Hardening | Status | Bukti Sebelum | Bukti Sesudah |
|---|---|---|---|---|
| A1 | Nonaktifkan SSH password authentication, wajibkan key authentication | Selesai | [Before - SSH Key Authentication.jpeg](evidence/Before%20-%20SSH%20Key%20Authentication.jpeg) | [After - SSH Configuration and Service Verification.jpeg](evidence/After%20-%20SSH%20Configuration%20and%20Service%20Verification.jpeg) |
| A2 | Nonaktifkan PermitRootLogin pada SSH | Selesai | [Before - SSH Remote Access Verification.jpeg](evidence/Before%20-%20SSH%20Remote%20Access%20Verification.jpeg) | [After - SSH Root and Password Authentication Restriction.jpeg](evidence/After%20-%20SSH%20Root%20and%20Password%20Authentication%20Restriction.jpeg) |
| A3 | Aktifkan Fail2ban untuk melindungi SSH | Selesai | - | [After - Fail2ban Service Activation and Verification.jpeg](evidence/After%20-%20Fail2ban%20Service%20Activation%20and%20Verification.jpeg) |
| A4 | Verifikasi pemantauan percobaan login SSH oleh Fail2ban | Selesai | - | [After - SSH Brute-Force Monitoring and Ban Status.jpeg](evidence/After%20-%20SSH%20Brute-Force%20Monitoring%20and%20Ban%20Status.jpeg) |
| A5 | Verifikasi autentikasi SSH dengan public key | Selesai | [Before - SSH Authorized Keys Verification.jpeg](evidence/Before%20-%20SSH%20Authorized%20Keys%20Verification.jpeg) | [After - SSH Key-Based Authentication Verification.jpeg](evidence/After%20-%20SSH%20Key-Based%20Authentication%20Verification.jpeg) |

## B. Service & Attack Surface

| No. | Kontrol Hardening | Status | Bukti Sebelum | Bukti Sesudah |
|---|---|---|---|---|
| B1 | UFW default deny incoming, hanya port 22, 80, dan 443 diizinkan | Selesai | [Before - Firewall UFW.jpeg](evidence/Before%20-%20Firewall%20UFW.jpeg) | [After - UFW Firewall Enabled with Restricted Incoming Access.jpeg](evidence/After%20-%20UFW%20Firewall%20Enabled%20with%20Restricted%20Incoming%20Access.jpeg) |
| B2 | Batasi akses jaringan ke MySQL 3306 dan 33060 | Selesai | [Before - MariaDB Listening Ports.jpeg](evidence/Before%20-%20MariaDB%20Listening%20Ports.jpeg) | [After - MySQL Ports Filtered from Network Access.jpeg](evidence/After%20-%20MySQL%20Ports%20Filtered%20from%20Network%20Access.jpeg) |
| B3 | MySQL/MariaDB hanya listen di localhost | Selesai | [Before - MariaDB Listening Ports.jpeg](evidence/Before%20-%20MariaDB%20Listening%20Ports.jpeg) | [After - MySQL Bound to Localhost Only.jpeg](evidence/After%20-%20MySQL%20Bound%20to%20Localhost%20Only.jpeg) |
| B4 | Bandingkan port dan layanan terbuka sebelum dan sesudah hardening | Selesai | [Before - Open Ports and Service Enumeration.jpeg](evidence/Before%20-%20Open%20Ports%20and%20Service%20Enumeration.jpeg) | [After - Port Exposure Comparison Before After Hardening.jpeg](evidence/After%20-%20Port%20Exposure%20Comparison%20Before%20After%20Hardening.jpeg) |
| B5 | server_tokens off, versi Nginx disembunyikan | Selesai | [s2b_whatweb_before_summary.jpeg](../redteam/evidence/s2b_whatweb_before_summary.jpeg) | [s2b_whatweb_after_summary.jpeg](../redteam/evidence/s2b_whatweb_after_summary.jpeg) |
| B6 | Sertifikat SSL disesuaikan dengan IP target 192.168.3.5 | Selesai | [s2c_nikto_before.jpeg](../redteam/evidence/s2c_nikto_before.jpeg) | [s2c_nikto_after.jpeg](../redteam/evidence/s2c_nikto_after.jpeg) |
| B7 | Header keamanan Nginx: HSTS, X-Frame-Options, nosniff, Referrer-Policy, CSP, Cache-Control | Selesai | [s2b_headers_before.jpeg](../redteam/evidence/s2b_headers_before.jpeg) | [s2a_zap_after_summary.jpeg](../redteam/evidence/s2a_zap_after_summary.jpeg) |

Catatan B7: CSP sudah terpasang dan tervalidasi pada pemindaian ZAP. Direktif `script-src` dan `style-src` masih memuat `'unsafe-inline'` (dan `'unsafe-eval'` pada script-src), sehingga perlu diperketat pada iterasi berikutnya.

## C. Data & Application

| No. | Kontrol Hardening | Status | Bukti Sebelum | Bukti Sesudah |
|---|---|---|---|---|
| C1 | Redirect HTTP ke HTTPS dengan status 301 | Selesai | - | [After - HTTP to HTTPS Redirect.jpeg](evidence/After%20-%20HTTP%20to%20HTTPS%20Redirect.jpeg) |
| C2 | User database khusus aplikasi (laravel_app) | Selesai | [Before - Dedicated Application Database User Creation.jpeg](evidence/Before%20-%20Dedicated%20Application%20Database%20User%20Creation.jpeg) | [After - Database Least-Privilege Verification.jpeg](evidence/After%20-%20Database%20Least-Privilege%20Verification.jpeg) |
| C3 | Hak akses user aplikasi dibatasi terhadap database sistem (least privilege) | Selesai | [Before - MariaDB User and Privilege Audit.jpeg](evidence/Before%20-%20MariaDB%20User%20and%20Privilege%20Audit.jpeg) | [After - Database Least-Privilege Verification.jpeg](evidence/After%20-%20Database%20Least-Privilege%20Verification.jpeg) |
| C4 | Permission file .env dibatasi chmod 600 | Selesai | [Before - Laravel Environment File Exposing Database Credentials.jpeg](evidence/Before%20-%20Laravel%20Environment%20File%20Exposing%20Database%20Credentials.jpeg) | [After - Laravel .env File Permission Restricted to 600.jpeg](evidence/After%20-%20Laravel%20.env%20File%20Permission%20Restricted%20to%20600.jpeg) |
| C5 | Atribut cookie sesi http_only dan same_site=lax (config/session.php) | Selesai | [s2b_headers_before.jpeg](../redteam/evidence/s2b_headers_before.jpeg) | [after_session_cookie_config.jpeg](evidence/after_session_cookie_config.jpeg) |

## Bukti Pendukung Lain

- Verifikasi hasil pemindaian ulang: [s2a_zap_after_summary.jpeg](../redteam/evidence/s2a_zap_after_summary.jpeg), [s2b_whatweb_after_summary.jpeg](../redteam/evidence/s2b_whatweb_after_summary.jpeg), [s2c_nikto_after.jpeg](../redteam/evidence/s2c_nikto_after.jpeg).
- Rekaman lalu lintas: [wireshark_trafik_192.168.3.5_vs_3.100.jpeg](evidence/wireshark_trafik_192.168.3.5_vs_3.100.jpeg).
