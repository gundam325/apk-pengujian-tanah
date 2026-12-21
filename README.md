# Pengujian Tanah 2.0 — kandidat stabil offline

Android minSdk 23. Tiga modul asli, rumus tidak diubah. Mode online dinonaktifkan agar data dan bridge native hanya digunakan pada halaman lokal. Impor Excel memerlukan library XLSX yang dibundel oleh workflow saat build. Internet diperlukan pada CI, bukan saat menjalankan APK.

## Build APK
Upload isi ZIP ke root repository GitHub, buka Actions > Build APK > Run workflow. Setelah sukses, unduh artifact Pengujian-Tanah-2.0-APK dan ekstrak app-debug.apk. APK debug untuk pengujian, bukan rilis produksi bertanda tangan sendiri.

## Validasi
Sintaks JavaScript diperiksa dengan Node. Android SDK/Gradle dan akses CDN tidak tersedia di lingkungan revisi, sehingga kompilasi APK dan pengujian perangkat belum dilakukan. Uji mode pesawat, ketiga modul, impor Excel valid/tidak valid, pemilihan logo, unduh template, cetak PDF, rotasi, navigasi kembali dan kesesuaian hasil hitung dengan laporan referensi sebelum penggunaan resmi. Data pengujian aktif belum dijamin tersimpan saat keluar modul.
