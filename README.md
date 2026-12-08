# muhless.go — Go Backend Portfolio

Portofolio minimalis hitam-putih dengan Nuxt 3 + Tailwind CSS, bergaya dokumentasi REST API
(terminal prompt di hero, daftar proyek disajikan sebagai "endpoint"). Versi ini diarahkan
untuk profil **Go backend engineer**.

## Menjalankan secara lokal

```bash
pnpm install   # atau: bun install / npm install
pnpm dev       # atau: bun run dev / npm run dev
```

Buka http://localhost:3000

## Build untuk produksi

```bash
pnpm build
pnpm preview
```

## Yang perlu diganti

- `pages/index.vue`
  - Isi array `projects` — sesuaikan deskripsi, stack, dan link repo tiap proyek.
  - Data kontak (email, phone, LinkedIn, GitHub) di bagian `#contact`.
- `nuxt.config.ts` — judul, meta description, dan atribut head lainnya.
- `public/favicon.svg` — ganti kalau mau pakai favicon lain.

## Struktur

```
pages/index.vue         halaman utama (satu halaman, dibagi per section)
assets/css/main.css     token warna monokrom + utilitas terminal (caret, dsb)
tailwind.config.ts      warna & font (Space Grotesk untuk display, JetBrains Mono untuk teks)
nuxt.config.ts          meta, font Google, module Tailwind
```
