# DuitKu — Aplikasi Pencatat Keuangan Pribadi (Android)

**DuitKu** adalah aplikasi pencatat keuangan pribadi *offline-first* dengan dukungan multi-buku catatan (*multi-ledger*), laporan grafik interaktif, serta export **PDF**, **Excel (.xlsx dengan rumus aktif)**, dan **Backup JSON** yang dapat langsung dibagikan ke WhatsApp, Email, dan Google Drive.

## Fitur Utama
- **Multi-Buku Catatan**: Pisahkan keuangan Pribadi, Keluarga, Usaha, atau Proyek.
- **Transaksi Lengkap**: Pemasukan, Pengeluaran, pencarian, filter, dan format Rupiah otomatis.
- **Laporan & Grafik**: Pie chart komposisi kategori dan *insight* otomatis.
- **Export & Bagikan**:
  - **PDF Rapi** (tabel ringkasan + rincian transaksi).
  - **Excel (.xlsx)** multi-sheet dengan rumus `SUM` aktif.
  - **Backup & Restore JSON**.
  - Terintegrasi dengan **Android Share Sheet** (WA, Email, Drive, dll).
- **Mode Privasi & Tema Gelap/Terang**.

## Cara Build APK
### Opsi 1: Otomatis via GitHub Actions (Tanpa Android Studio)
1. Upload seluruh isi folder ini ke repository GitHub baru.
2. Buka tab **Actions** di repository GitHub kamu.
3. Workflow **Build Android APK** akan berjalan otomatis setiap kali ada *push* ke branch `main` (atau klik **Run workflow**).
4. Setelah selesai, unduh file **`DuitKu-Debug-APK`** di bagian **Artifacts**.

### Opsi 2: Menggunakan Android Studio
1. Buka folder ini di **Android Studio** (Ladybug / Meerkat atau terbaru).
2. Tunggu proses **Gradle Sync** selesai.
3. Klik **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. File APK tersedia di `app/build/outputs/apk/debug/app-debug.apk`.
