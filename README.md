# sc-izin

Edisi berlisensi dari script FST Panel VPN (Xray / OVPN / SSH / Shadowsocks).
Instalasi membutuhkan kunci lisensi yang valid.

## Cara lisensi bekerja

- 1 limit = 30 hari masa berlaku untuk 1 VPS.
- Aktivasi VPS baru memakan 1 limit. Perpanjangan dari menu VPS memakan 1 limit per +30 hari.
- Masa berlaku dihitung per VPS (per IP internal), bukan per lisensi.
- Sisa 3 hari muncul peringatan perbarui. Lewat masa tenggang 3 hari setelah expired, akun dibackup ke server lisensi lalu layanan di-uninstall.

## Instalasi

VPS biasa:

```bash
bash <(curl -sL https://raw.githubusercontent.com/feri99/sc-izin/main/installgo.sh)
```

VPS UpCloud:

```bash
bash <(curl -sL https://raw.githubusercontent.com/feri99/sc-izin/main/installgo-upcloud.sh)
```

Installer akan meminta domain dan kunci lisensi. Kunci divalidasi dulu ke server lisensi sebelum instalasi berjalan.

## Update

Dari menu utama pilih update — update sekarang dijalankan oleh binary `fst-update` (tidak lagi mengunduh script update.sh).

## Kelola lisensi di VPS

Menu Features → [16] Lisensi & Backup Server: cek status, perbarui lisensi, ganti kunci, backup akun ke server, restore dari server. Panel web juga menampilkan status lisensi dan terkunci bila lisensi tidak aktif.
