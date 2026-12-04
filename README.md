# Tona

**Tona** adalah aplikasi web minimalis berbasis satu file (`index.html`) untuk menghasilkan *voice over* menggunakan **Google Gemini Text-to-Speech API** (`gemini-3.8-flash-tts`, `gemini-3.8-flash-lite-tts`, `gemini-2.5-flash-preview-tts`, dan `gemini-2.5-pro-preview-tts`).

## Fitur Utama

- **86 Bahasa Resmi + Auto-Detect:** Mendukung seluruh kode bahasa BCP-47 resmi Google Gemini-TTS, termasuk deteksi otomatis dan dukungan teks RTL (Arab, Ibrani, Persia, Urdu, Pashto, Sindhi).
- **3 Mode Pembuatan Suara:**
  - **1 Pembicara:** Narasi / *voice over* dengan 30 suara studio bawaan, *Extended Voice Library* (`GET /v1beta/voices`), pilihan gaya penyampaian, dan tag ekspresi (`<short pause>`, `<laugh>`, `<sigh>`, dll.).
  - **2 Pembicara:** Dialog / podcast dengan pengaturan nama, suara, dan gaya terpisah untuk masing-masing pembicara.
  - **Per Segmen:** Buat banyak klip audio sekaligus (1 baris = 1 segmen, mendukung format `nama-scene | teks`), lengkap dengan durasi tiap segmen, *timeline* akumulatif, tombol *re-generate* per segmen, dan ekspor `segments-manifest.json` untuk **Remotion** atau **HyperFrames**.
- **Penyimpanan Lokal Aman (BYOK):**
  - API Key dan pelacak kuota (RPD, RPM, TPM) disimpan secara lokal di `localStorage` browser Anda (tidak ada API Key yang tertanam di kode).
  - Riwayat audio WAV tersimpan otomatis di **IndexedDB** sehingga tetap ada setelah halaman di-*refresh*.
- **Tema System / Light / Dark:** Mengikuti tema OS secara default dengan opsi manual di header.

## Cara Menggunakan

1. Buka [index.html](index.html) lewat server lokal atau hasil deploy (misal Cloudflare Pages):
   ```sh
   python3 -m http.server 8080
   ```
   Lalu buka `http://localhost:8080`.
2. Masuk ke tab **API & Kuota**, tempel Google AI API Key dari [Google AI Studio](https://aistudio.google.com/apikey).
3. Kembali ke tab **Studio**, pilih model, bahasa, suara, tulis naskah, lalu klik **Generate Voice Over**.

## Privasi & Keamanan

- **API Key dan riwayat tidak terpublish dan tersimpan di lokal:** Seluruh API Key, catatan kuota, dan riwayat audio hanya disimpan di browser Anda (`localStorage` dan `IndexedDB`), tidak pernah dikirim atau disimpan di server pihak ketiga.
- **Koneksi Langsung (Client-Side):** Permintaan *Text-to-Speech* dikirim langsung dari browser Anda ke endpoint resmi Google AI (`generativelanguage.googleapis.com`).
- **Transparan:** Aplikasi berjalan dalam satu file statis (`index.html`) tanpa *tracker*, analitik, atau skrip pelacakan.

## Deploy ke Cloudflare Pages

Karena proyek ini hanya berupa file statis (`index.html`), Anda dapat langsung men-deploy ke **Cloudflare Pages** tanpa *build step*:
- **Build command:** *(kosongkan)*
- **Build output directory:** `/`

## Lisensi

Proyek ini dirilis dengan lisensi **PolyForm Noncommercial 1.0.0** (lihat file [LICENSE](LICENSE)). Anda bebas menggunakan, mempelajari, memodifikasi, dan membagikan kode ini untuk keperluan **non-komersial**, dan **dilarang memperjualbelikan atau menggunakannya untuk tujuan komersial**.
