<!--
BEFORE YOU UPLOAD THIS FILE
1. Replace every ____ with the real result from your own screenshots.
2. Lines marked [CONFIRM]: keep them only if you really switched the feature on, otherwise delete the line.
3. Do not add the login address, usernames, passwords, IP addresses or the cPanel username.
4. Delete this comment block.
-->

# Task 4: Website Security Report

**Site:** https://maddox.mmuhub.com
**Author:** Muhumuza Nicholas (2025/U/MMU/BCS/00937)
**Course:** BIT 2103 Internet Technologies and Advanced Website Development
**Report date:** ____

## 1. Summary

The Maddox Secondary School website holds applicant information, so it was hardened before going live. This report lists each control, how it was configured, and how it was tested. Dated screenshots are in the evidence portfolio.

## 2. HTTPS and SSL

| Control | Configuration |
|---|---|
| SSL certificate | Issued through cPanel AutoSSL for the subdomain and checked under SSL/TLS Status |
| Force HTTPS | Redirect rule at the top of `.htaccess`, for this site only |
| Admin over HTTPS | `FORCE_SSL_ADMIN` enabled in `wp-config.php` |
| Mixed content | Database links converted from the local address to HTTPS; the browser console was checked on the home, gallery, contact, admissions and news pages with no mixed-content errors |

## 3. Platform hardening

| Control | Configuration |
|---|---|
| No default admin user | There is no account named `admin`; the public display name hides the login name |
| Strong passwords | Generated passwords stored in a password manager |
| Hidden login page | Default login address moved with WPS Hide Login; the new address is not published |
| Login attempt limits | All In One Security lockout: 5 attempts, 15-minute window, 30-minute lockout, generic error message |
| Two-factor authentication | [CONFIRM] Enabled for the administrator role |
| File editing disabled | `DISALLOW_FILE_EDIT` set in `wp-config.php` |
| File permissions | Folders 0755, files 0644, `wp-config.php` 0640; the permissions scan scored ____ out of 20 |
| Updates applied | Plugins updated one at a time after a backup; Updates page shows everything up to date |
| Unused software removed | Akismet, Hello Dolly and unused default themes deleted |
| Directory browsing | Disabled with `Options -Indexes` |
| Sensitive files | `wp-config.php`, `.htaccess` and error logs denied; `readme.html` and `license.txt` removed |
| User enumeration | Requests like `/?author=1` are blocked |
| Security headers | X-Content-Type-Options, X-Frame-Options, X-XSS-Protection, Referrer-Policy |
| Database credentials | Dedicated database user with a generated password; unique salts and keys |

## 4. Firewall and malware scanning

| Control | Configuration |
|---|---|
| Firewall | All In One Security basic firewall rules, pingback protection, debug log blocked, TRACE and TRACK disabled |
| File change detection | Automated daily scans; first scan run on ____ with result: ____ |
| Configuration backups | Copies of `.htaccess` and `wp-config.php` kept offline |

## 5. Backups and restore

| Item | Configuration |
|---|---|
| Plugin | UpdraftPlus |
| Database schedule | Daily, 7 copies kept |
| Files schedule | Weekly, 2 copies kept |
| Remote storage | [CONFIRM] Copies sent to ____ (Google Drive or Dropbox) |
| Server backup | cPanel database backup and a zip of the site folder, kept on a separate computer |

**Restore demonstration**

1. A post titled "Restore Test" was published.
2. A database backup was taken.
3. The post was deleted and the trash emptied.
4. The database was restored from the backup.
5. The post reappeared, showing the restore works. The test post was then deleted.

## 6. Verification tests

| Test | Expected | Result |
|---|---|---|
| `/wp-config.php` | 403 Forbidden | ____ |
| `/wp-login.php` | 404 Not Found | ____ |
| `/wp-content/uploads/` | 403 or blank, never a file list | ____ |
| `/readme.html` | 404 Not Found | ____ |
| `/?author=1` | 403 Forbidden | ____ |
| Six wrong passwords | Locked out after the 5th attempt | ____ |
| HTTP address | Redirects to HTTPS | ____ |
| securityheaders.com | Headers present; grade ____ | ____ |

## 7. Evidence

Screenshots are in the separate evidence portfolio:

- SSL certificate and padlock; clean browser console
- File permissions table with every row correct
- Login lockout and unlock
- File change scan result
- Backup schedule, successful backup and restore
- 403 and 404 tests and the security headers scan

## 8. Limits and next steps

- Keep WordPress, plugins and themes updated, one at a time, after a fresh backup.
- Review the lockout and scan logs monthly.
- Delete the temporary examiner account after marking and change the administrator password.
