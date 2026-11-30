# MONEYMO Android APK Build Kit

Ada 2 cara tercepat menjadikan aplikasi MONEYMO ini menjadi APK di HP Android Anda:

## Cara 1: Langsung Install sebagai WebAPK (Tanpa Komputer, 5 Detik)
1. Buka URL aplikasi MONEYMO langsung di browser **Google Chrome** Android (bukan di dalam preview iframe).
2. Ketuk ikon titik tiga (⋮) di pojok kanan atas Chrome, lalu pilih **"Tambahkan ke Layar utama" / "Install App"**.
3. Chrome akan otomatis membuat dan memasang **WebAPK** MONEYMO ke daftar aplikasi HP Anda (ikon di App Drawer, layar penuh tanpa address bar, dan berjalan 100% offline).

## Cara 2: Compile File .APK Native (Menggunakan Capacitor + GitHub Actions)
1. Download / clone source code proyek web ini, lalu salin file `capacitor.config.json` dan folder `.github/workflows/build-apk.yml` ke root proyek.
2. Push ke repository GitHub Anda.
3. Buka tab **Actions** di GitHub, jalankan workflow **"Build Android APK (MONEYMO)"**.
4. Setelah selesai (±2 menit), unduh file **MONEYMO-debug-apk** (`app-debug.apk`) langsung dari halaman Actions Artifacts!

Atau build manual di PC yang sudah terpasang Android Studio & JDK 17:
```bash
npm install
npm run build
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
Hasil APK berada di: `android/app/build/outputs/apk/debug/app-debug.apk`
