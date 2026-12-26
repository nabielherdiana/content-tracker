# Content Tracker

Aplikasi web untuk merencanakan dan memantau produksi konten, dari ide sampai terbit. Saya membuatnya untuk kreator yang mengerjakan lebih dari 40 konten per bulan.

Situs: [aicontenttracker.netlify.app](https://aicontenttracker.netlify.app) (masuk dengan akun Google)

## Yang bisa dilakukan

- Melihat daftar konten sebagai tabel, kartu, atau kanban, lengkap dengan pencarian, filter, dan urutan
- Menambah kolom sendiri: teks, angka, tanggal, pilihan, ya/tidak, atau tautan
- Mengubah status banyak konten sekaligus
- Memantau tenggat hari ini, minggu ini, dan yang sudah lewat di dashboard
- Menempel catatan bebas, lalu AI menyusunnya menjadi daftar konten. Hasilnya bisa diperiksa dan diubah sebelum disimpan
- Memakai bahasa Indonesia atau Inggris, tema terang atau gelap

## Dibuat dengan

Next.js, TypeScript, Tailwind CSS, shadcn/ui, Supabase (login dan database), Zod, TanStack Table, dan Recharts. Fitur AI memakai API yang kompatibel dengan OpenAI, dengan Google Gemini sebagai cadangan.

## Menyiapkan database (Supabase)

1. Buka Supabase Project -> SQL Editor.
2. Jalankan file schema:
   - `src/lib/supabase/schema.sql`
3. Jika project sudah pernah jalan sebelumnya dan muncul error `preferred_language`/`preferred_theme`:
   - Jalankan migration:
   - `src/lib/supabase/migrations/20260331_add_profile_preferences.sql`
4. (Opsional) isi dummy data:
   - `src/lib/supabase/seed.sql`

Tabel utama:

- `profiles`
- `content_items`
- `custom_field_definitions`
- `custom_field_options`
- `content_item_custom_values`
- `activity_logs`
- `ai_prompt_logs`

## Environment variables

Copy `.env.example` ke `.env.local` lalu isi nilainya.

Required:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `NEXT_PUBLIC_SITE_URL`

AI parser default:

- `OPENAI_API_KEY`
- `OPENAI_API_BASE_URL` (default `https://api.openai.com/v1`)
- `OPENAI_MODEL`

Fallback (opsional):

- `GOOGLE_GENERATIVE_AI_API_KEY`
- `GOOGLE_MODEL`

AI anti-spam (opsional, direkomendasikan):

- `AI_PARSE_COOLDOWN_MS` (default `3000`)
- `AI_PARSE_MAX_PER_10_MIN` (default `40`)

Catatan provider AI:

- Jika `OPENAI_API_KEY` diisi, parser akan mencoba provider OpenAI-compatible lebih dulu.
- Jika ingin full Gemini, kosongkan `OPENAI_API_KEY` dan isi `GOOGLE_GENERATIVE_AI_API_KEY`.

## Login Google (Supabase Auth)

1. Google Cloud Console:
   - Buat OAuth Client ID (Web application)
   - Authorized redirect URI local: `http://localhost:3000/auth/callback`
   - Authorized redirect URI production: `https://<your-domain>/auth/callback`
2. Supabase -> Authentication -> Providers -> Google:
   - Isi Client ID + Client Secret
3. Supabase -> Authentication -> URL Configuration:
   - Site URL local: `http://localhost:3000`
   - Tambahkan redirect URL production

## Menjalankan di komputer sendiri

```bash
npm install
npm run dev
```

Akses:

- `http://localhost:3000`

## Deploy ke Vercel

1. Push repo ke GitHub.
2. Import project di Vercel.
3. Isi env vars yang sama dengan `.env.example`.
4. Tambahkan domain bila perlu.
5. Di Supabase, update redirect URL ke domain Vercel.

## Deploy ke Netlify

1. Connect repo ke Netlify.
2. Netlify akan membaca `netlify.toml` otomatis.
3. Pastikan settings berikut:
   - Build command: `npm run build`
   - Publish directory: kosongkan (otomatis ditangani Next.js runtime Netlify)
4. Isi environment variables di Netlify UI:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `NEXT_PUBLIC_SITE_URL` = URL site Netlify production (contoh: `https://aicontenttracker.netlify.app`)
   - `GOOGLE_GENERATIVE_AI_API_KEY`
   - `GOOGLE_MODEL` (disarankan: `gemini-2.0-flash` atau model Gemini aktif lain)
   - Optional: `OPENAI_API_KEY`, `OPENAI_API_BASE_URL`, `OPENAI_MODEL`
5. Di Supabase Auth > URL Configuration:
   - Site URL: URL Netlify production
   - Redirect URL: `https://<netlify-domain>/auth/callback`
6. Di Google Cloud OAuth client:
   - Authorized redirect URI: `https://<netlify-domain>/auth/callback`
7. Trigger deploy.

## Sebelum deploy ke Netlify

Jalankan ini di lokal sebelum push:

```bash
npm run predeploy:netlify
```

Checklist:

- Migration Supabase sudah dijalankan.
- OAuth redirect URL sudah sinkron (Google + Supabase + Netlify domain).
- Variable `NEXT_PUBLIC_SITE_URL` mengarah ke domain production.
- Jika pakai Gemini saja, `OPENAI_API_KEY` dikosongkan.

## Domain sendiri

1. Tambahkan custom domain di Vercel/Netlify.
2. Arahkan DNS di registrar:
   - `A` / `CNAME` sesuai instruksi hosting.
3. Tunggu propagasi DNS.
4. Update:
   - `NEXT_PUBLIC_SITE_URL`
   - Supabase Auth redirect URLs
   - Google OAuth authorized redirect URIs

## Keamanan

- Jangan pernah menaruh service role key Supabase di sisi client. Frontend hanya memakai anon key.
- Row Level Security aktif di tabel data pengguna, dan endpoint AI hanya bisa dipakai setelah login.
