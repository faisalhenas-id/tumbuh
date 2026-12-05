# Tumbuh

Website sederhana untuk melacak pengembangan diri: kebiasaan, olahraga, membaca, dan belajar.
Satu file (`index.html`), tanpa framework, data tersimpan di browser (localStorage).

## Fitur versi 1
- Dashboard: streak (toleransi libur 1 hari), ringkasan 7 hari, heatmap 15 minggu
- Habit tracker harian
- Log olahraga
- Daftar bacaan dengan progres halaman
- Timer fokus 25 menit + catatan belajar
- Ekspor / impor data JSON

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub (misalnya `tumbuh`)
2. Upload `index.html` dan `README.md` ke repository
3. Buka **Settings -> Pages**
4. Pada **Source** pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**
5. Tunggu 1-3 menit, website aktif di `https://USERNAME.github.io/tumbuh/`

## Catatan
- Data hanya ada di browser dan perangkat yang dipakai. Gunakan tombol **Ekspor JSON** secara berkala.
- Untuk memasang di HP: buka website di Chrome, lalu menu -> **Tambahkan ke layar utama**.
