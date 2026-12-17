# Diwa Joy Website — cPanel Deployment & Maintenance Guide

**Domain:** `https://diwajoy.cloud/`  
**Stack:** Pure HTML5, CSS3, Vanilla JavaScript (no Node.js, PHP, WordPress, database, or build step required).

## 1. Upload to cPanel (`public_html/`)
1. Log in to **cPanel** -> **File Manager** -> `public_html/` (or the document root for `diwajoy.cloud`).
2. Upload `diwajoy-production.zip` and click **Extract** so `index.html`, `robots.txt`, `sitemap.xml`, `blog/`, and `assets/` sit directly in the root.

## 2. Official APK Link
- Update the primary CTA in `download.html` when your live APK CDN URL is ready.

## 3. Submit Sitemaps to Google Search Console
- Submit `sitemap.xml`, `sitemap-blog.xml`, and `sitemap-images.xml` in Google Search Console for `https://diwajoy.cloud/`.
