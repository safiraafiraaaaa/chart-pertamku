# Dashboard Penjualan - Praktikum Web Visualization

## Menjalankan di komputer
1. Ekstrak folder `chart-pertamaku`.
2. Buka folder di VS Code.
3. Buka `index.html` melalui browser (atau gunakan ekstensi Live Server).
4. Pastikan internet aktif karena Chart.js dimuat dari CDN.

## Fitur interaktif
- Grafik Bar untuk penjualan bulanan.
- Grafik Line untuk tren pengunjung.
- Grafik Pie untuk kategori produk.
- Filter periode 3 bulan, 6 bulan, atau semua bulan.
- Ubah nilai penjualan per bulan dan grafik/tabel/ringkasan akan diperbarui.
- Tombol Reset untuk mengembalikan data awal.
- Tampilan responsif untuk desktop dan smartphone.

## Deploy ke Vercel melalui GitHub
1. Buat repository baru di GitHub, misalnya `chart-pertamaku`.
2. Upload `index.html` (README opsional) lalu klik **Commit changes**.
3. Masuk ke Vercel dan pilih **Continue with GitHub**.
4. Pilih **Add New → Project**, lalu import repository `chart-pertamaku`.
5. Klik **Deploy**. Untuk HTML statis, tidak perlu build command.
6. Setelah selesai, buka URL `.vercel.app` yang diberikan Vercel.

Catatan: angka penjualan, pengunjung, dan kategori pada dashboard adalah data contoh untuk praktikum. Silakan ganti dengan data milik sendiri.
