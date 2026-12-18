# Panduan Build APK

## Prasyarat (di komputer Anda)
1. Flutter SDK (channel stable) — cek dengan `flutter doctor`
2. Android Studio + Android SDK (cmdline-tools, platform terbaru)
3. JDK 17 (biasanya sudah terbawa Android Studio)
4. HP Android dengan mode developer + USB debugging, atau emulator

## 1. Buat proyek dan masukkan file starter
```bash
flutter create --org id.esteh.teras --project-name esteh_teras_kasir esteh_teras_kasir
cd esteh_teras_kasir
# salin starter/pubspec.yaml, starter/lib/core/theme/*, data/menu_es_teh_teras.json (ke assets/seed/)
flutter pub get
```
Atau biarkan AI (prompt utama) melakukan langkah ini.

## 2. Jalankan
```bash
flutter run
```

## 3. Ikon & splash
Taruh `assets/images/icon.png` (1024×1024) dan `icon_foreground.png`, lalu gunakan `flutter_launcher_icons` dan `flutter_native_splash` (tambahkan sebagai dev_dependencies).

## 4. Buat keystore (sekali saja, SIMPAN BAIK-BAIK)
```bash
keytool -genkey -v -keystore ~/esteh-upload.jks -keyalg RSA -keysize 2048 -validity 10000 -alias esteh
```
Buat `android/key.properties` (JANGAN di-commit):
```
storePassword=KATA_SANDI
keyPassword=KATA_SANDI
keyAlias=esteh
storeFile=/lokasi/lengkap/esteh-upload.jks
```
Lalu hubungkan di `android/app/build.gradle(.kts)` pada blok `signingConfigs` dan `buildTypes.release` (minta AI melakukannya, atau ikuti dokumentasi resmi Flutter "Build and release an Android app").

## 5. Build
```bash
flutter clean
flutter build apk --release --split-per-abi
```
Hasil: `build/app/outputs/flutter-apk/app-arm64-v8a-release.apk` (cocok untuk hampir semua HP modern).
Satu APK untuk semua perangkat: `flutter build apk --release`.

## 6. Install ke HP
```bash
adb install build/app/outputs/flutter-apk/app-arm64-v8a-release.apk
```
atau kirim file APK ke HP dan izinkan "Install dari sumber tidak dikenal".

## Izin Android yang Dibutuhkan (AndroidManifest)
- `BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN` (Android 12+) dan `BLUETOOTH`, `BLUETOOTH_ADMIN` (maxSdkVersion 30) untuk printer
- Lokasi hanya jika paket printer memintanya pada Android ≤ 11

## Checklist Sebelum Dipakai di Kedai
- [ ] Ganti PIN Owner & Kasir
- [ ] Isi profil toko, footer struk, gambar QRIS
- [ ] Pasangkan printer Bluetooth dan tes cetak
- [ ] Cek harga menu sesuai kondisi sebenarnya
- [ ] Coba 5 transaksi uji, lalu void, lalu cek laporan
- [ ] Lakukan backup pertama
