# FsubDEV

Web panel dashboard untuk mengelola bot FSub Telegram.

## Fitur

- **Bot Manager** — Tambah, start/stop, hapus bot, validasi channel, webhook health check
- **Setup** — Channel Database, Channel Wajib Join, Template pesan, Proteksi konten, Admin roles, Caption Media
- **Content Plan** — Sistem Bot Chain berlapis: distribusi konten otomatis melewati beberapa bot secara berantai
- **Global Server** — Pengaturan default performa, cache, broadcast, dan caption untuk semua bot
- **Backup** — Export/import setting bot, clone antar bot, download backup MongoDB
- **Setting** — Default owner dan info panel
- **Assistant** — Barter Checker userbot Telegram untuk monitoring otomatis

## Tech Stack

- Single-file HTML (vanilla JS, no framework)
- CSS custom (dark theme, responsive mobile-first)
- Backend API: `https://apifsub.site`

## Deployment

Upload `index.html` ke hosting static (Netlify, Vercel, GitHub Pages, dll) atau server sendiri.
