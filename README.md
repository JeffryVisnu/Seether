# 🌦️ Seether

Aplikasi cuaca berbasis **Flutter** yang menampilkan kondisi cuaca terkini sesuai lokasi pengguna, memakai data dari [OpenWeatherMap](https://openweathermap.org/api).

## ✨ Fitur

- Splash screen dan halaman login
- Deteksi lokasi otomatis (GPS) atau pilih lokasi manual
- Informasi cuaca terkini dan detail cuaca per lokasi
- Side menu, halaman feedback, syarat & ketentuan, dan info versi

## 🛠️ Teknologi

- Flutter (Dart)
- `http` untuk memanggil OpenWeatherMap API
- `geolocator` & `location` untuk mendapatkan lokasi pengguna

## 🚀 Menjalankan Secara Lokal

```bash
git clone https://github.com/JeffryVisnu/seether-weather-app.git
cd seether-weather-app
flutter pub get
flutter run
```

Pastikan emulator atau perangkat Android/iOS sudah terhubung dan izin lokasi diaktifkan.

## 📁 Struktur Singkat

```
lib/
├── main.dart          Entry point
├── SplashScreen.dart  Splash screen
├── login.dart         Halaman login
├── utama.dart         Halaman utama (cuaca terkini)
├── location.dart, pilLoc.dart, noLoc.dart   Pengaturan lokasi
├── detail.dart, detail_loc.dart             Detail cuaca
├── api/cuaca.dart     Pemanggilan API cuaca
└── model/class.dart   Model data
```
