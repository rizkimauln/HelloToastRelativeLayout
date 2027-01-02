# HelloToast · Tata letak vertikal dengan XML

Aplikasi Kotlin satu layar dengan penghitung dan pesan Toast yang membaca angka pada layar.

## Percobaan

Buka [activity_main.xml](app/src/main/res/layout/activity_main.xml) di Layout Editor. Bandingkan urutan `button_toast`, `show_count`, dan `button_count` dengan layar emulator. Coba ubah jarak antarkomponen pada salinan lokal.

Latihan ini memakai implementasi yang sama dengan [HelloToast](https://github.com/rizkimauln/HelloToast). Fokus pembacaan kode berbeda pada tiap panduan.

## Menjalankan aplikasi

1. Buka folder `HelloToast-Kotlin-Lab-03` di Android Studio. Pilih folder yang berisi [settings.gradle.kts](settings.gradle.kts).
2. Pasang Android SDK 36, lalu tunggu sinkronisasi Gradle selesai.
3. Jalankan modul `app` pada emulator atau perangkat API 26 ke atas.

Untuk membuat APK debug di Windows, jalankan `.\gradlew.bat :app:assembleDebug`. Di macOS atau Linux gunakan `sh gradlew :app:assembleDebug`. Hasil build berada di `app/build/outputs/apk/debug/`.

[MainActivity](app/src/main/java/com/example/hellotoast/MainActivity.kt) · [Layout XML](app/src/main/res/layout/) · [Konfigurasi modul](app/build.gradle.kts)
