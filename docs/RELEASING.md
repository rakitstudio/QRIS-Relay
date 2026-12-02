# Menerbitkan rilis QRIS Relay

Dua jalur. Keduanya sah; bedanya **di mana kunci penandatangan berada**.

---

## Jalur A — unggah manual (kunci tidak pernah meninggalkan kendali kamu)

APK sudah dibangun di server dan ditandatangani kunci rakitstudio.

1. Buka https://github.com/rakitstudio/QRIS-Relay/releases/new
2. **Tag**: `v1.8.0-rakitstudio.1` · target `main` · judul sama dengan tag
3. Tempel isi `docs/RELEASE-NOTES-1.8.0.md` ke kolom deskripsi
4. Unggah berkas APK (yang sudah ada di laptop kamu)
5. Publish

Cocok kalau kamu ingin kunci penandatangan tetap hanya di server + backup
terenkripsi milikmu.

---

## Jalur B — CI menandatangani otomatis saat tag dibuat

`.github/workflows/release.yml` (warisan upstream, sengaja dipertahankan)
membangun + menandatangani + menerbitkan rilis begitu sebuah tag `v*` di-push.

Butuh 4 **repository secret**:

| Secret | Isi |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | `base64 -w0 rakitstudio-release.keystore` |
| `ANDROID_KEYSTORE_PASSWORD` | password keystore |
| `ANDROID_KEY_ALIAS` | `rakitstudio` |
| `ANDROID_KEY_PASSWORD` | sama dengan password keystore |

Lalu cukup:

```bash
git tag v1.8.1-rakitstudio.1 && git push origin v1.8.1-rakitstudio.1
```

Versi APK diambil dari nama tag (`v` dibuang), `versionCode` dari nomor run.

**Konsekuensi yang harus disadari:** kunci penandatangan jadi berada di GitHub
(terenkripsi, dan workflow dari fork tidak menerima secret — tapi tetap satu
tempat lagi yang memegangnya). Kunci ini yang menentukan apakah update APK bisa
dipasang menimpa yang sudah terpasang; kalau bocor, orang lain bisa menerbitkan
APK yang dianggap Android sebagai update sah dari aplikasi ini.

Rekomendasi: pakai Jalur A sampai ada kebutuhan nyata merilis sering.
