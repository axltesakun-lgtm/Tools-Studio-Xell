<p align="center"><img src="assets/icon.png" width="120" alt="Ikon Tools Studio"></p>

# Tools Studio

**Studio editing video dan aset motion di Android.** Satu aplikasi berisi alat AI, alat motion, dan ekspor ke editor motion populer.

`Android` · `satu APK` · `package: com.generated.toolsstudio`

[**Download APK terbaru →**](../../releases/latest)

> **Status:** tahap awal. Fitur bisa berubah antar versi. Laporkan masalah lewat tab **Issues**.

---

## Apa itu Tools Studio?

Tools Studio adalah kumpulan alat untuk kreator yang mengedit video dan motion graphics di HP. Alat dikelompokkan per kategori, antarmuka mengikuti bahasa yang dipilih, dan proyek bisa diekspor ke alur kerja **Keyflow** (`.kf` / `.kfplug`) dan **Alight Motion**. Ini kelanjutan proyek *KF Studio*.

## Fitur utama

- **Hapus background dengan AI** untuk video dan gambar.
- **Auto-edit mengikuti beat**: potongan mengikuti musik.
- **Kurva easing dan speed ramp** supaya gerakan halus.
- **Pack transisi dan camera shake**.
- **Pembersih audio** untuk mengurangi noise.
- **Ekspor Lottie** untuk aset animasi.
- **Color grading dan LUT**.
- **Ekspor Keyflow dan Alight Motion**.
- **UI berkategori** dan **multi-bahasa** (tidak cuma Indonesia dan Inggris).

> Daftar fitur mengikuti rencana proyek Tools Studio. Cocokkan dengan versi APK yang kamu rilis, lalu ubah bagian ini kalau ada yang beda.

## Download dan install

1. Buka [**Releases**](../../releases/latest) dan download `Tools_Studio.apk`.
2. Di HP, izinkan **Install aplikasi tidak dikenal** untuk browser atau file manager.
3. Buka APK-nya lalu tap **Install**.

Ukuran APK: **3.4M**

### Cek keaslian file

```
SHA-256: f8c3fd54859e27bed462c7df98e02e54ab69b7f6a00517592f42c4d5dcc9c458
```

```bash
sha256sum Tools_Studio.apk
```

## Izin aplikasi

| Izin | Fungsi |
| --- | --- |
| `INTERNET`, `ACCESS_NETWORK_STATE` | Fitur jaringan dan download |
| `POST_NOTIFICATIONS` | Notifikasi progres dan status |
| `VIBRATE` | Getar |
| `WRITE_EXTERNAL_STORAGE` (Android lama) | Menyimpan hasil ekspor |
| `REQUEST_INSTALL_PACKAGES` | Memasang update |

## Struktur repo

| Path | Fungsi |
| --- | --- |
| `apk/` | APK hasil build |
| `assets/` | Ikon aplikasi |
| `docs/` | Panduan install dan rilis |
| `.github/workflows/release.yml` | Otomatis bikin GitHub Release saat push tag versi |
| `CHANGELOG.md` | Riwayat versi |
| `README.md` | README bahasa Inggris |

## Rilis versi baru

```bash
git add apk/Tools_Studio.apk CHANGELOG.md
git commit -m "Rilis v1.0.1"
git tag v1.0.1
git push origin main --tags
```

Workflow akan melampirkan `apk/Tools_Studio.apk` ke GitHub Release baru. Lihat [docs/RELEASING.md](docs/RELEASING.md).

## Privasi

Repo ini tidak mengklaim apa pun soal akun atau iklan. Cek perilaku jaringan aplikasinya sendiri sebelum menulis klaim privasi yang lebih kuat.

## Lisensi

[MIT](LICENSE) © 2026 Ryzen. "Keyflow" dan "Alight Motion" milik pemiliknya masing-masing; Tools Studio adalah alat independen dan tidak berafiliasi dengan mereka.
