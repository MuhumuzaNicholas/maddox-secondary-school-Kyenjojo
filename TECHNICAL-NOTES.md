# Technical Notes: Maddox Secondary School Website

**Live site:** https://maddox.mmuhub.com
**Author:** Muhumuza Nicholas (2025/U/MMU/BCS/00937)

## 1. Architecture

| Layer | Detail |
|---|---|
| CMS | WordPress |
| Theme | `maddox-theme`, a custom theme with its own templates, CSS and JavaScript |
| Custom module | `maddox-admissions`, a plugin that stores and manages admission applications |
| Builder | Elementor for editable page sections |
| Database | MySQL, with the `wp_` tables plus `mss_applications`, `mss_programs` and `mss_gallery` |
| Hosting | cPanel on Apache with PHP |

## 2. Custom code

- **Theme templates:** home, about, academic programs, achievements, gallery, news, admissions and contact pages.
- **Admissions plugin:** create, read, update and delete of applications through PDO prepared statements, with an INNER JOIN between `mss_applications` and `mss_programs`.
- **School Settings screen:** one place to change the school's official email and details, shown in the header, contact page and footer.
- **Status checker:** a shortcode where an applicant enters a reference such as `MSS-2026-XXXXX`.
- **Front end:** responsive layout, gallery filter tabs and lightbox, announcement bar.

## 3. Deployment from local to live

1. Build and test locally on WAMP.
2. Upload the site files into the subdomain document root on cPanel.
3. Create the database and user in cPanel and import the exported database.
4. Edit `wp-config.php` with the live database details and new salts.
5. Fix `.htaccess` rewrite rules for the new root.
6. Convert the local links stored in the database with a serialized-safe search and replace, then regenerate Elementor data.
7. Issue the SSL certificate and force HTTPS.
8. Remove temporary settings and save the permalinks.

## 4. Backup and restore

- **Scheduled:** UpdraftPlus saves the database daily and the files weekly.
- **Manual:** cPanel database backup and a zip of the site folder.
- **Restore:** UpdraftPlus, Existing backups, Restore, tick Database, Restore. A restore was demonstrated with a test post.
- **Rollback:** drop all tables in the site's database, then import the pre-change export.

## 5. Maintenance routine

| Task | How often |
|---|---|
| Take a backup, then update plugins one at a time | Monthly |
| Review security scan and lockout logs | Monthly |
| Check the SSL certificate and domain expiry dates | Quarterly |
| Run a speed test and review the sitemap in Search Console | Quarterly |
| Change administrator passwords | When staff change |

## 6. Troubleshooting

| Problem | Fix |
|---|---|
| Error establishing a database connection | Check the database name, user, password and host in `wp-config.php` |
| Inner pages show 404 | Save Settings, Permalinks, or restore the WordPress block in `.htaccess` |
| Redirect loop or wrong address | Check Settings, General, and the HTTPS rule in `.htaccess` |
| White screen after a plugin change | Rename that plugin's folder to disable it |
| Locked out of the dashboard | Unlock the address in the security plugin or reset the password in the database |
| Images load over HTTP | Run the search and replace again, then regenerate Elementor data |
