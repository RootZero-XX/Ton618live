# 618 Lite Live — Proyek APK Live Wallpaper Android

Proyek Android Kotlin siap build yang membungkus live wallpaper WebGL (`app/src/main/assets/wallpaper.html`) ke dalam `WallpaperService` berakselerasi GPU.

## Spesifikasi Konfigurasi
- **Package ID:** `id.wallpaper.lite618`
- **Versi:** `1.0.0` (code `1`)
- **Min SDK / Target SDK:** API 24 / API 35
- **Target FPS:** 24 fps
- **Resolusi Maks:** 720px
- **Kualitas Adaptif:** Nonaktif
- **Sensor Giroskop:** Aktif
- **Paralaks Sentuh:** Aktif (intensitas 30)
- **Tahan untuk Percepat:** Aktif (4×)

---

## Cara 1 — Build APK Otomatis di GitHub (Tanpa Android Studio)
1. Buat repository baru di GitHub (boleh private).
2. Ekstrak seluruh isi file ZIP ini dan upload ke repository tersebut (pastikan folder `.github/workflows/build-apk.yml` ikut terupload).
3. Buka tab **Actions** → pilih **Build Android APK** → klik **Run workflow**.
4. Tunggu sekitar 2–3 menit sampai selesai, lalu unduh file **app-debug.apk** dari bagian **Artifacts**.

## Cara 2 — Build Lokal di Android Studio
1. Ekstrak ZIP ini, lalu buka folder tersebut lewat **Android Studio → Open**.
2. Tunggu Gradle Sync selesai (JDK 17 & Android SDK 35).
3. Klik menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. File APK akan muncul di `app/build/outputs/apk/debug/app-debug.apk`.

## Cara Memasang di HP Android
1. Salin dan install file `app-debug.apk` di HP Android kamu (izinkan *Install from unknown sources* jika diminta).
2. Buka aplikasi **618 Lite Live** → ketuk **Pasang sebagai Live Wallpaper**.
3. Pilih **Set wallpaper** (Layar Utama atau Layar Utama & Kunci).

> **Catatan:** Untuk rilis ke Google Play Store, lakukan *Generate Signed Bundle / APK* di Android Studio dengan keystore pribadi milikmu.
