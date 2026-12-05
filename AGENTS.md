# AGENTS.md

Edisi BERLISENSI dari script panel VPN FST. Repo kembarannya feri99/sc-new adalah edisi gratis tanpa lisensi — jangan campur keduanya.

## Branches & deploy

- `main` adalah satu-satunya branch.
- Server terpasang mengambil file dari `raw.githubusercontent.com/feri99/sc-izin/refs/heads/main/...` (hardcoded di setup.sh, upcloud.sh, menu.sh, package-gohide.sh, project/fst-license). Edit lokal sampai ke server setelah push ke `main`.

## Sistem lisensi

- Server lisensi: Worker `sc-izin` di https://ip.vstore.tech (sumber worker TIDAK ada di repo ini).
- Model kredit: 1 limit = 30 hari per VPS (per IP internal). Aktivasi dan perpanjangan masing-masing memakan 1 limit.
- Client di VPS: `project/fst-license` (cek berkala via systemd timer), gerbang panel di `fodder/fst-api.py`, menu Features [16].
- Installer `install-fst*` adalah binary Go terenkripsi (payload setup.sh / upcloud.sh) — bangun ulang dari sumber Go bila script berubah, jangan edit binary.
- Update di menu menjalankan binary `fst-update`.
- Uninstall saat lisensi expired dijalankan binary `fst-uninstall` saja; tanpa binary itu, enforcement batal dengan aman.
- Sumber setup.sh, upcloud.sh, update.sh, uninstall.sh TIDAK disimpan di repo ini — keempatnya sudah jadi binary Go; sumbernya dipegang lokal untuk rebuild binary.

## Layout

- `project/` — perintah manajemen akun yang terpasang ke /usr/bin di server.
- `fodder/` — config layanan + fst-api.py + unit fst-license.
- Verifikasi satu-satunya: `bash -n <script>` untuk file bash murni; file menu polyglot dicek per bagian.
