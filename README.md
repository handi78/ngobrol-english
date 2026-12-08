# Ngobrol English

Aplikasi Android untuk latihan speaking bahasa Inggris dengan tutor AI (Gemini, tier gratis).
Mic dan suara memakai fitur bawaan Android.

## Cara pakai
1. Unduh `NgobrolEnglish.apk` dari halaman **Releases** terbaru, lalu pasang di HP.
2. Buat kunci API gratis di https://aistudio.google.com/apikey
3. Buka aplikasi → **Pengaturan** → tempel kunci → **Simpan & tes kunci**.

## Cara build
Setiap `push` ke branch `main` otomatis membangun APK baru lewat GitHub Actions
(`.github/workflows/build-apk.yml`) dan menaruhnya di Releases.

Isi aplikasi ada di `www/index.html`.
