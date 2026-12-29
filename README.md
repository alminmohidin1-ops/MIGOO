# SIMPAN
Aplikasi tabungan digital (HTML, CSS, JavaScript) tanpa login.

## Menjalankan
Buka `index.html` di browser, atau di VS Code klik kanan > **Open with Live Server** (disarankan).
Internet dibutuhkan untuk Download PNG/PDF dan Bagikan.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub.
2. Unggah isi folder `simpan` (index.html harus berada di paling atas).
3. Buka **Settings > Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Buka alamat yang ditampilkan GitHub.

## Catatan data
Data ada di localStorage dan foto di IndexedDB, hanya di browser ini dan belum tersinkron antarperangkat.
Data hilang jika data situs dihapus, jadi buat backup di menu Profil.
PIN hanya pengaman sederhana: data di browser tetap bisa dibaca orang yang memakai perangkat ini.
