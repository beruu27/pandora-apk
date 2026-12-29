# pandora APK

1. Buat repo kosong di github.com/new, lalu di folder ini:

       git init
       git add .
       git commit -m "pandora apk"
       git branch -M main
       git remote add origin https://github.com/NAMAKAMU/pandora-apk.git
       git push -u origin main

2. Buka repo di GitHub, tab **Actions**, tunggu workflow "Build APK" hijau (sekitar 3-5 menit).
3. Klik run itu, scroll ke **Artifacts**, unduh **pandora-apk**, ekstrak, lalu pasang `app-debug.apk`
   (izinkan pemasangan dari sumber tidak dikenal).

## Cara pakai
Aplikasi membuka http://localhost:3000, jadi jalankan `npm start` di Termux dulu (proyek pandora yang asli).
Mau pakai versi Vercel? Ubah START_URL di app/src/main/java/com/pandora/app/MainActivity.java.
