# Rumahku - Progress Pembangunan (PWA)

Folder ini siap upload ke GitHub Pages dan diinstall sebagai app di Android.

## Isi folder
- index.html
- manifest.json
- sw.js
- icon-192.png, icon-512.png, icon-512-maskable.png
- .nojekyll (supaya GitHub Pages tidak memproses file dengan Jekyll)

## Langkah upload ke GitHub Pages
1. Buat akun GitHub (kalau belum punya) di github.com.
2. Buat repository baru, misalnya nama `rumahku-app`. Pilih Public.
3. Upload semua file di folder ini ke repository tsb (drag & drop lewat web GitHub, atau via git push).
4. Buka tab Settings di repo -> menu Pages (di sidebar kiri).
5. Di bagian "Build and deployment" -> Source pilih "Deploy from a branch".
6. Branch pilih `main`, folder pilih `/ (root)`, lalu Save.
7. Tunggu 1-2 menit, GitHub akan kasih link seperti:
   https://USERNAME.github.io/rumahku-app/

## Langkah install di HP Android (Chrome)
1. Buka link GitHub Pages di atas pakai Chrome.
2. Ketuk menu titik tiga (⋮) di pojok kanan atas Chrome.
3. Pilih "Tambahkan ke layar utama" (Add to Home screen).
4. Konfirmasi nama app "Rumahku" -> Tambahkan.
5. Ikon Rumahku akan muncul di homescreen HP, dan bisa dibuka fullscreen seperti app asli.
