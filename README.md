# AR Fire Pump — Website Pembelajaran

Website statis untuk GitHub Pages. Isi folder:
- `index.html` — halaman utama, katalog pompa, viewer 3D, dan pemindai AR.
- `assets/*.webp` — lima gambar 2D untuk katalog.
- `assets/*.jpg` — salinan gambar target yang dipakai saat kompilasi.
- `assets/*.glb` — lima model 3D.
- `assets/targets.mind` — data pengenal kelima gambar untuk MindAR.

## Menjalankan
Buka melalui GitHub Pages (HTTPS) atau local web server seperti Live Server di VS Code. Jangan membuka `index.html` langsung dengan `file://`, karena browser membatasi akses kamera.

## Deploy ke GitHub Pages
1. Ekstrak ZIP.
2. Upload `index.html`, folder `assets`, dan `README.md` ke repository GitHub.
3. Pastikan GitHub Pages menggunakan branch `main` dan folder `/root`.
4. Buka URL GitHub Pages melalui HTTPS.
5. Tekan **Aktifkan Kamera AR** dan izinkan akses kamera.

## Urutan target
File `targets.mind` dibuat dari lima gambar dalam urutan:
1. Diesel Engine
2. Horizontal Split Case
3. Vertical Turbine
4. End Suction
5. Jockey Pump

Urutan ini harus tetap sama dengan urutan `targetIndex` di website.

## Catatan
- Viewer 3D di katalog menggunakan `<model-viewer>`.
- Image tracking memakai MindAR + A-Frame dari CDN, sehingga koneksi internet diperlukan.
- Jika model AR terlalu besar/kecil atau orientasinya tidak sesuai, nilai `scale`, `position`, dan `rotation` di fungsi pembentuk target dapat disesuaikan.
