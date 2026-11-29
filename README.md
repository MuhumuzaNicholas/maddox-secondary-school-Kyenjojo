# Maddox Secondary School Website

A WordPress website for Maddox Secondary School (Kyenjojo District, Uganda), built with a custom theme and a custom admissions plugin.

- **Live site:** https://maddox.mmuhub.com
- **Course:** BIT 2103 Internet Technologies and Advanced Website Development
- **Author:** Muhumuza Nicholas (2025/U/MMU/BCS/00937)
- **Client:** Maddox Secondary School

## What the site does

- Public pages: Home, About Us, Academic Programs, Achievements, Gallery, News, Admissions and Contact.
- Online admissions: applicants submit an application, receive a reference (format `MSS-2026-XXXXX`) and can check its status with a shortcode.
- Contact form: enquiries are stored in the dashboard under School Data, then Messages.
- Gallery with filter tabs and a lightbox.
- Admin screens under **School Data** for settings, messages and applications.

## Stack

| Layer | Technology |
|---|---|
| CMS | WordPress |
| Theme | `maddox-theme` (custom) |
| Plugin | `maddox-admissions` (custom, PHP with PDO) |
| Page builder | Elementor |
| SEO | Yoast SEO, XML sitemap, robots.txt |
| Security | All In One Security, WPS Hide Login, hardened `.htaccess`, HTTPS |
| Backups | UpdraftPlus (scheduled) |
| Hosting | cPanel, Apache |

## Repository layout

```
maddox-theme/        Custom WordPress theme
maddox-admissions/   Custom admissions plugin
database/            Schema only (no data)
docs/                Technical documentation and reports
.htaccess            Security hardening and rewrite rules
robots.txt           Crawler rules and sitemap location
```

## Security notes

- `wp-config.php` is **not** in this repository. It holds credentials and is listed in `.gitignore`.
- The database export contains the table structure only. No applicant data, names, phone numbers or password hashes are stored here.
- The login page is moved from `/wp-login.php` to a hidden address, with login lockout enabled.
- Security headers, directory listing protection and author-enumeration blocking are set in `.htaccess`.

## Deploying to a new server

1. Upload the WordPress core files and copy `maddox-theme` into `wp-content/themes` and `maddox-admissions` into `wp-content/plugins`.
2. Create a database and import your own data using the structure in `database/maddox_schema.sql`.
3. Create `wp-config.php` with your own database details and fresh salts from https://api.wordpress.org/secret-key/1.1/salt/.
4. Copy `.htaccess` and `robots.txt` to the site root.
5. Set the site address under Settings, then General, and save the permalinks.

## Licence

Coursework project for Mountains of the Moon University. Not for redistribution without the author's permission.
