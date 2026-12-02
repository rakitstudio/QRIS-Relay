# QRIS Relay

Aplikasi Android yang membaca **notifikasi pembayaran QRIS** dari aplikasi merchant
(BRImerchant, GoPay Merchant, DANA Bisnis, InterActive QRIS) lalu meneruskannya ke
**webhook milikmu sendiri** — supaya sistemmu tahu uang sudah masuk tanpa menunggu
siapa pun menekan tombol.

> **Fork notice (EN).** This is a fork of
> [suriyadi15/qrishook](https://github.com/suriyadi15/qrishook) (MIT), maintained by
> rakitstudio. All credit for the original work goes to the upstream author. Changes
> made in this fork are listed below; upstream's copyright is retained in `LICENSE`.

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Min SDK](https://img.shields.io/badge/Min%20SDK-26-3DDC84)](app/build.gradle.kts)
[![Target SDK](https://img.shields.io/badge/Target%20SDK-36-3DDC84)](app/build.gradle.kts)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.20-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

---

## Kenapa fork ini ada

QRIS tidak punya callback bawaan ke merchant. Yang tahu uang masuk cuma *acquirer* —
dan satu-satunya kanal yang mereka berikan ke merchant kecil adalah **notifikasi di
aplikasi**. Aplikasi ini mengubah notifikasi itu jadi webhook.

Fork ini dibuat karena kami memakainya untuk memproses pembayaran sungguhan, dan untuk
itu kami perlu **tahu persis apa yang berjalan di perangkat** — bukan memasang biner
yang tidak bisa kami cocokkan dengan kode sumbernya. Jadi kami membangun sendiri dari
sumber, menandatanganinya dengan kunci kami, dan menerbitkan sidik jarinya di sini.

## Beda dengan upstream

| | upstream `qrishook` | fork ini |
|---|---|---|
| `applicationId` | `io.github.suriyadi15.qrishook` | **`id.rakitstudio.qrisrelay`** — bisa dipasang berdampingan dengan versi upstream |
| Nama aplikasi | QRIS Hook | **QRIS Relay** |
| Penandatangan | kunci upstream | **kunci rakitstudio** (sidik jari di bawah) |
| Landing page + workflow Cloudflare | ada | dihapus (milik upstream) |
| Kode parser/relay | — | **tidak diubah** |

`namespace` (paket kode) sengaja **tetap** milik upstream supaya diff terhadap sumber
aslinya tetap kecil dan bisa diperiksa siapa pun. Yang dipisah hanya `applicationId`,
yaitu identitas aplikasi di Android.

## Verifikasi rilis

Setiap APK di halaman Releases ditandatangani kunci berikut. Cocokkan sebelum memasang:

```
Penandatangan : CN=rakitstudio, O=rakitstudio, L=Bogor, C=ID
SHA-256 (cert): 5B:A2:2A:32:2B:A5:DC:65:3D:1D:29:26:CA:4F:B6:DB:
                74:5F:CB:4C:0A:99:14:93:8F:DC:E9:60:DE:CA:7C:B3
```

Cara memeriksa APK yang sudah diunduh:

```bash
apksigner verify --print-certs qris-relay-*.apk
```

**Play Protect akan tetap memperingatkan.** Itu normal dan bukan tanda APK bermasalah:
Play Protect menilai *reputasi tanda tangan*, dan kunci kami memang baru. Lanjutkan
lewat **Detail selengkapnya → Tetap instal** — setelah memverifikasi sidik jari di atas.

## Konfigurasi

1. Beri izin **Akses Notifikasi** ke QRIS Relay.
2. Aktifkan **hanya** merchant yang kamu pakai. Setiap parser yang aktif berarti satu
   aplikasi lagi yang notifikasinya dibaca — nyalakan seperlunya.
3. Isi **Webhook URL** milikmu, dan **Webhook Secret** (dikirim sebagai header
   `X-Webhook-Secret`). Pakai HTTPS.
4. **Debug Mode: OFF** di penggunaan nyata. Debug mengirim isi notifikasi mentah.
5. Tekan **Send test** untuk memastikan URL + secret benar.

> **Catatan untuk penerima webhook:** tombol *Send test* mengirim event dengan
> `merchant_id: "test"` dan nominal Rp1.000. Server kamu **harus menolak** event itu,
> atau satu ketukan tombol tes bisa melunasi tagihan Rp1.000 yang kebetulan hidup.

## Keandalan di Xiaomi / HyperOS

Catatan lapangan dari pemakaian nyata di Redmi Pad 2 (HyperOS, WiFi-only), karena ini
sumber kegagalan paling umum dan paling membingungkan:

- **Mode Jangan Ganggu adalah tersangka pertama.** Ia menyembunyikan notifikasi dari
  layar kunci sehingga terlihat seperti "notifikasi tidak datang" — padahal datang.
- **Doze menunda push** saat perangkat diam. Yang mengecualikannya bukan *Autostart*,
  melainkan **Setelan → Baterai → Optimasi baterai → aplikasi merchant → Jangan
  optimalkan**.
- Tambahan yang tetap perlu: **Autostart ON**, **Penghemat baterai → Tanpa batasan**,
  kunci aplikasi di *Recent Apps*, dan masukkan ke **Never sleeping apps**.
- Aplikasi yang sudah *force-stop* oleh MIUI **tidak menerima FCM sama sekali** — bukan
  ditunda, melainkan dibuang.
- Perangkat relay sebaiknya didedikasikan: tercolok daya, tanpa akun pribadi. Akses
  Notifikasi membaca **semua** notifikasi di perangkat itu.

## Build sendiri

Tanpa Android Studio, cukup JDK + command-line tools:

```bash
# JDK 17 dan Android SDK (platform 36 + build-tools 36.0.0)
export JAVA_HOME=/path/ke/jdk17
export ANDROID_HOME=/path/ke/android-sdk
echo "sdk.dir=$ANDROID_HOME" > local.properties

# Penandatanganan dibaca dari environment (lihat app/build.gradle.kts)
export ANDROID_KEYSTORE_PATH=/path/ke/keystore
export ANDROID_KEYSTORE_PASSWORD=...
export ANDROID_KEY_ALIAS=...
export ANDROID_KEY_PASSWORD=...
export ANDROID_VERSION_CODE=1800
export ANDROID_VERSION_NAME="1.8.0-rakitstudio.1"

./gradlew assembleRelease
# hasil: app/build/outputs/apk/release/app-release.apk
```

Tanpa keempat variabel penandatanganan, Gradle tetap membangun APK **tidak
bertanda tangan** — berguna untuk memeriksa kode, tidak untuk dipasang.

Toolchain yang kami pakai: JDK 17 (Temurin), Gradle 9.4.1 (lewat wrapper),
AGP 9.2.1, Kotlin 2.2.20, compileSdk 36, minSdk 26.

## Lisensi & kredit

MIT. Karya asli oleh **[suriyadi15](https://github.com/suriyadi15)**
([qrishook](https://github.com/suriyadi15/qrishook)); hak ciptanya dipertahankan di
`LICENSE` bersama hak cipta untuk modifikasi di fork ini. Kalau fork ini berguna buatmu,
dukung pembuat aslinya — dia yang menulis bagian tersulitnya.
