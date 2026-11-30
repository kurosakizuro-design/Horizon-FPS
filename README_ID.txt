HORIZON FPS - PROYEK ANDROID STUDIO

PENTING:
Proyek ini membungkus game HTML yang disediakan ke dalam Android WebView.
Ini bukan konversi ke engine native. Performa game tetap bergantung pada HP.

CARA MEMBUKA:
1. Ekstrak ZIP ini ke folder biasa (jangan buka file HTML-nya saja).
2. Android Studio > File > Open.
3. Pilih folder HorizonFPS_AndroidStudio yang berisi settings.gradle.
4. Tunggu Gradle Sync selesai.
5. Pastikan Android SDK Platform 35 terpasang lewat Tools > SDK Manager.
6. Atur Gradle JDK ke Embedded JDK 17 melalui Settings > Build, Execution, Deployment > Build Tools > Gradle.
7. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).

VERSI BUILD:
Android Gradle Plugin: 8.7.3
Gradle yang dibutuhkan: 8.9 atau lebih baru yang kompatibel dengan AGP 8.7.3
Compile SDK: Android API 35
Minimum Android: Android 6.0 (API 23)

Jika Android Studio menampilkan error saat Sync, kirim screenshot bagian Build/Sync Output.
Jangan mengubah versi Gradle/AGP secara acak karena versinya harus cocok.
