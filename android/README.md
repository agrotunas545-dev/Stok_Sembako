# Toko Sembako Android (WebView Wrapper)

Project Android native sederhana yang memuat URL PWA Toko Sembako di dalam WebView.

## Cara build APK

1. Buka folder `android/` dengan Android Studio (Ladybug atau terbaru).
2. Biarkan Gradle sync selesai.
3. Pilih menu **Build → Generate Signed Bundle / APK → Generate APK**.
4. Pilih variant `release` atau `debug`, lalu APK akan dihasilkan di:
   `android/app/build/outputs/apk/`

## Build otomatis dengan GitHub Actions

Workflow di `.github/workflows/build-android.yml` akan:

- Build **debug APK** setiap ada pull request yang mengubah folder `android/`.
- Build **release APK** setiap push ke branch `main`.

Untuk release APK yang sudah di-sign, tambahkan secrets berikut di GitHub repository (**Settings → Secrets and variables → Actions**):

- `ANDROID_KEYSTORE_BASE64` — isi file `.jks`/`.keystore` yang di-encode Base64.
- `ANDROID_KEYSTORE_PASSWORD` — password keystore.
- `ANDROID_KEY_ALIAS` — alias key.
- `ANDROID_KEY_PASSWORD` — password key.

Jika secrets tersebut tidak diisi, release APK tetap bisa di-build tetapi **unsigned**.

## Mengubah URL aplikasi

Edit file `android/app/src/main/res/values/strings.xml` pada bagian:

```xml
<string name="app_url">https://win-e7gejo6e8f1.taile4a03b.ts.net/pos/</string>
```

Ganti dengan URL HTTPS aplikasi web Anda.
