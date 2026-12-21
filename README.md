# Pengujian Tanah Android
1. Buat repository GitHub, ekstrak ZIP ini, upload seluruh isi termasuk folder tersembunyi `.github` (gunakan git jika upload web tidak menyertakan folder tersebut).
2. Buka Actions > Build APK > Run workflow (atau otomatis saat push).
3. Setelah berhasil, unduh artifact Pengujian-Tanah-APK, ekstrak dan instal app-debug.apk. APK debug bukan rilis Play Store.
4. Offline adalah mode default. Library XLSX diunduh saat build dan disertakan dalam APK.
5. Untuk online, unduh artifact HTML-GitHub-Pages, ekstrak ke folder docs pada repository, commit, lalu Settings > Pages > Deploy from a branch > main /docs. Masukkan URL Pages pada pengaturan aplikasi.
6. Data localStorage online dan offline terpisah; tidak ada sinkronisasi. Tombol cetak native tersedia, tetapi format cetak dan ekspor Excel dari HTML asli belum diuji pada Android. Link eksternal memerlukan internet. Perhitungan HTML asli tidak diubah atau divalidasi. Build belum dijalankan di lingkungan pembuat.
