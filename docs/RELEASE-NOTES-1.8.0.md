Build pertama rakitstudio, dikompilasi dari tag upstream `v1.8.0`
([suriyadi15/qrishook](https://github.com/suriyadi15/qrishook)) tanpa perubahan
pada kode parser maupun relay — yang berbeda hanya identitas rilis.

## Verifikasi sebelum memasang

```
Penandatangan : CN=rakitstudio, O=rakitstudio, L=Bogor, C=ID
SHA-256 (cert): 5B:A2:2A:32:2B:A5:DC:65:3D:1D:29:26:CA:4F:B6:DB:
                74:5F:CB:4C:0A:99:14:93:8F:DC:E9:60:DE:CA:7C:B3
SHA-256 (apk) : 6c003fa8d8c33bb3da22c7cbfe0854fa7806df73fe08df0baeeabd2a90644a2f
```

```bash
apksigner verify --print-certs qris-relay-1.8.0-rakitstudio.1.apk
sha256sum qris-relay-1.8.0-rakitstudio.1.apk
```

## Yang berbeda dari upstream

- `applicationId` → `id.rakitstudio.qrisrelay` (bisa terpasang berdampingan
  dengan versi upstream; update keduanya tidak saling menimpa)
- Nama aplikasi → **QRIS Relay**
- Ditandatangani kunci rakitstudio
- Landing page + workflow Cloudflare milik upstream dihapus dari fork ini

## Play Protect akan memperingatkan — itu normal

Play Protect menilai **reputasi tanda tangan**, bukan isi aplikasi. Kunci ini
baru, jadi belum punya reputasi. Lanjutkan lewat **Detail selengkapnya → Tetap
instal**, setelah mencocokkan sidik jari di atas.

## Catatan pemasangan

Beri izin **Akses Notifikasi**, aktifkan hanya merchant yang dipakai, isi
Webhook URL + Secret milikmu, dan **matikan Debug Mode** di penggunaan nyata.
Penerima webhook wajib menolak event uji bawaan aplikasi (`merchant_id: "test"`,
Rp1.000) — lihat README.

Keandalan di Xiaomi/HyperOS (Jangan Ganggu, Doze, force-stop): lihat bagian
khusus di README.
