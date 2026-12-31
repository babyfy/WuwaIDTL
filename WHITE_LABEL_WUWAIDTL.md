# WuwaIDTL — White-Label Launcher

Dokumen ini merangkum perubahan white-label dari upstream
[TitoTFP/WuwaIDLauncher](https://github.com/TitoTFP/WuwaIDLauncher) ke repo
[`babyfy/WuwaIDTL`](https://github.com/babyfy/WuwaIDTL), sesuai lisensi GPL-3.0.

## Status saat ini (2026-12-31)

- Repo: `https://github.com/babyfy/WuwaIDTL` — branch `main`, satu commit awal
  (`initial commit`), tanpa remote lain.
- Dependabot dimatikan lewat `.github/dependabot.yml` (`open-pull-requests-limit: 0`).
- Endpoint rilis, checksum, atom feed, pembaruan launcher, media, dan support
  mengarah ke `babyfy/WuwaIDTL` dan `babyfy/WuwaID`.
- Manifest Web (`Web/assets.json` + `Web/assets.json.sig`) sudah ditandatangani
  ulang dengan key-id `wuwaidtl-web-2026-12`.
- CSP di `src-tauri/tauri.conf.json` dirapatkan; host yang tidak diperlukan
  dihapus.

## Kunci penandatanganan

- Key-id yang dipercaya build ini hanya `wuwaidtl-web-2026-12`.
- Kunci publik (hex):
  `eaa361e82723343b5fe100c34787085a84cc6994de95171683a54d1b7039e216`.
- Kunci privat **tidak disimpan di repo**; simpan di luar working tree dan
  jangan pernah di-commit. Contoh pemakaian ada di [`docs/theming.md`](docs/theming.md).

## Yang belum dikerjakan

1. Siapkan repo patch `babyfy/WuwaID` (endpoint patch dan feed rilis belum ada).
2. Rebrand biner/artefak (`WuwaIDLauncher.exe`, `WuwaIDLauncher-vX.Y.Z.zip`),
   identifier aplikasi, dan label UI yang masih memakai nama upstream.
3. Rilis pertama `WuwaIDTL` beserta `SHA256sums.txt`.

Catatan atribusi: proyek asal tetap disebut di README dan lisensi GPL-3.0
dipertahankan.
