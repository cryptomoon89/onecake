# OneCake 🍰

**AI Agent Traffic Analytics untuk Medsos**

OneCake adalah dashboard analytics statis (satu file `index.html`) yang terinspirasi **AgentCake by Tartini AI** — session replay yang mengklasifikasikan kunjungan website sebagai *Human / Agent only / Human+agent / Script bot*, menamai agent (Claude in Chrome, ChatGPT, Muse, Grok Bot — Verified / Likely / Unnamed).

Bedanya dengan AgentCake: **OneCake diperluas dari olshop saja ke platform media sosial** — YouTube, Facebook, Instagram, Threads, TikTok, **Telegram**, dan **WhatsApp** (+ Olshop).

## Fitur

- **9 tab platform**: Semua, YouTube, Facebook, Instagram, Threads, TikTok, Telegram, WhatsApp, Olshop — filter benar-benar mengubah KPI, grafik, dan daftar sesi (data demo per platform).
- **KPI animasi count-up**: Sesi, Pengunjung, Tayangan, Waktu Aktif, % Agent, Konversi Agent — lengkap dengan delta vs periode lalu.
- **Grafik Chart.js (CDN)**: Tren Human vs Agent 14 hari, Donut Top Agent, Bar Sesi per Platform, Funnel Lihat → Klik Bio → Follow/Subscribe → Checkout/Beli. Grafik mewarnai ulang secara live saat warna grafik diubah, dan ikut berubah saat filter platform/tanggal berubah.
- **Filter tanggal**: 24 Jam / 7 Hari / 30 Hari.
- **Session Replay — 22 sesi demo** (termasuk 3 Telegram + 3 WhatsApp): klik sesi → panel detail berisi timeline hand-off (Agent → Manusia ambil alih) dan "Kenapa klasifikasi ini" dalam 4 lapis bukti: Nama, Verifikasi, Lingkungan, Perilaku.
- **Sesuaikan Tampilan**:
  - 6 preset tema: Cake, Minimal, Neon Dark, Glass Pro, Sunset, Ocean — sekali klik, seluruh dashboard berubah via CSS variables.
  - Color picker: Warna Aksen, Warna Latar, Warna Kartu.
  - Color picker grafik: Human, Agent, Script Bot, Human+Agent + 4 palet grafik preset.
  - Semua pilihan tersimpan di `localStorage`, ada tombol Reset.
- **Bagian ekstra**: Top Agents, "Di Mana Agent Mentok" per platform (mis. Telegram: join channel/grup minta verifikasi, tombol inline bot; WhatsApp: klik wa.me pindah aplikasi, katalog, pesan pertama), Sources (UTM), Devices & Geography.
- **Responsif mobile**, glassmorphism, gradien, glow, dan animasi halus.

## Cara melihat (GitHub Pages)

1. Buat repo GitHub baru, upload `index.html` (dan `README.md` ini) ke branch `main`.
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `/ (root)` → Save.
3. Buka `https://<username>.github.io/<repo>/`.

Atau buka langsung secara lokal: double-click `index.html` di browser (Chart.js butuh internet karena lewat CDN).

## Teknologi

- Satu file `index.html` — semua CSS & JS inline, tanpa build step, tanpa aset lokal eksternal.
- Chart.js 4 via CDN (`cdn.jsdelivr.net`).
- Tanpa backend — semua data adalah **data contoh/demo**.

## Data demo

Semua angka, sesi, dan grafik adalah contoh untuk keperluan demo. Bukan traffic asli. Tidak ada data yang dikirim ke server mana pun.

## Kredit

Terinspirasi oleh [AgentCake](https://github.com/tartini-ai/agent-traffic-analytics) oleh Tartini AI (MIT). OneCake adalah demo independen, bukan produk resmi Tartini AI.
