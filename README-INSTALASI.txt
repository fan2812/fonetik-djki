PENELUSURAN FONETIK & LOGO MEREK — PATCH UI KONSEP B LENGKAP

ISI PAKET
- templates/: seluruh template UI Konsep B dan penyesuaian terbaru
- static/css/dashboard.css: stylesheet dashboard, modal konfirmasi, toast, dan perbaikan pratinjau gambar
- static/logo_dgip.png: aset logo DJKI asli dari project yang dikirim (tidak diedit)
- penelusuran_fonetik/views.py: view project dengan format persentase kemiripan tanpa desimal nol
- templates.zip: arsip template yang diselaraskan dengan folder templates/

FITUR YANG DICAKUP
1. Layout dashboard Konsep B dengan sidebar dan topbar konsisten.
2. Logo DJKI asli dipertahankan.
3. Perbaikan indikator proses analisis logo.
4. Pembatasan ukuran gambar pratinjau agar tetap di dalam kotak.
5. Format skor: 100.0 menjadi 100; 95.62 tetap 95.62.
6. Dialog konfirmasi sebelum hapus logo/merek.
7. Toast sukses setelah penghapusan berhasil dan toast error jika gagal.

CARA MEMASANG
1. Backup folder project terlebih dahulu.
2. Ekstrak isi ZIP ini ke folder utama project (folder yang berisi manage.py).
3. Izinkan Windows mengganti file yang ada.
4. Jalankan pemeriksaan:
   .\venv\Scripts\python.exe manage.py check
5. Jalankan server:
   .\venv\Scripts\python.exe manage.py runserver

CATATAN
- Paket ini adalah kumpulan semua file yang diubah untuk UI dan fitur notifikasi, bukan salinan seluruh project.
- File backend lain, database, model AI, OCR, ResNet50, konfigurasi, .env, dan media tidak disertakan atau diubah.
- Aksi hapus tetap menggunakan endpoint POST Django yang sudah ada. Dialog hanya mengonfirmasi, sedangkan toast sukses hanya tampil jika server mengembalikan status ok.
