# Panduan Instalasi — Website UPTD Puskesmas Mekar Karya

```
puskesmas-mekar-karya/   ← folder yang di-"git init"
├── index.html  admin.html  README.md  LICENSE.md
├── css/ style.css admin.css
└── js/  config.js theme.js util.js app.js admin.js
```

## A. Backend (Google Apps Script)
1. Buka https://script.google.com → **Proyek baru**.
2. Tempel isi `Kode.gs` ke file kode, ubah nama file menjadi **Kode**.
3. ⚙️ Project Settings → centang *Show "appsscript.json"* → ganti isinya dengan `appsscript.json`.
4. Pilih fungsi **setupAppEnvironment** → ▶ Run → izinkan akses Drive & Sheets. (Aman diulang; data dan rahasia tidak ditimpa.)
5. Buka `tambahAdmin`, ubah `EMAIL`, `NAMA`, `PERAN` → pilih fungsi itu → ▶ Run. **Sandi sementara muncul di Execution log satu kali.** Catat, lalu ganti di menu Akun setelah login.
6. Jalankan **pasangBackupOtomatis** (salinan database tiap Minggu, 8 terakhir disimpan).
7. **Deploy → New deployment → Web app** → *Execute as*: **Me**, *Who has access*: **Anyone** → salin URL berakhiran `/exec`.

Setiap `Kode.gs` berubah: **Deploy → Manage deployments → ✏️ → New version → Deploy**.

## B. Frontend
1. Isi `js/config.js` → ganti `GANTI_DENGAN_URL_EXEC` dengan URL `/exec`.
2. Push ke GitHub (`git init`, `git add .`, `git commit`, `git push`), lalu repo → Settings → Pages → *main / (root)*.
3. Situs: `https://USERNAME.github.io/puskesmas-mekar-karya/` · Admin: `.../admin.html`.

## C. Mengisi konten
Masuk ke admin → isi **Profil & Kontak** dulu (nama, alamat, jam, telepon, WhatsApp, peta, logo, banner), lalu Tenaga Kesehatan, Jadwal, Berita, Pengumuman, Galeri. Dashboard menampilkan daftar “Yang perlu dilengkapi”.

## D. Keamanan — wajib dibaca
- Sandi **tidak pernah** disimpan sebagai teks; sheet `Admin_Users` hanya berisi hash + salt. Minimal 10 karakter, huruf + angka.
- **Lupa sandi / tambah / hapus admin**: jalankan `resetSandi`, `tambahAdmin`, atau `hapusAdmin` dari editor Apps Script (isi EMAIL di dalam fungsi).
- 5× salah sandi → akun terkunci 15 menit. Sesi 6 jam, tutup otomatis setelah 30 menit tidak aktif.
- Bila curiga ada kebocoran: jalankan `rotasiSecretSesi` (semua admin harus masuk ulang) lalu periksa sheet `Audit_Log`.
- **Jangan** menambah editor proyek Apps Script sembarangan (editor bisa melihat Script Properties) dan jangan membagikan Spreadsheet database.
- Jangan simpan sandi, token, atau ID rahasia di `js/config.js` / repo GitHub (repo publik).

## E. Uji
| Skenario | Hasil |
|---|---|
| Beranda dibuka | Tampil cepat, kunjungan berikutnya dari cache |
| Login benar / salah | Masuk / “Email atau kata sandi salah” |
| 5× salah | Terkunci 15 menit |
| Foto > 5 MB | Dikompres otomatis |
| Ubah sandi | Sesi perangkat lain keluar, sesi ini tetap |
| HP 375 px | Menu hamburger, jadwal jadi kartu |

## Troubleshooting
| Gejala | Solusi |
|---|---|
| “GAS_URL belum diisi” | Isi `js/config.js`, commit & push |
| “Tidak dapat terhubung” / “Respons server tidak valid” | Deployment bukan *Anyone* atau URL bukan `/exec` |
| Perubahan backend tak berlaku | Buat **New version** |
| “Folder Drive belum disiapkan” | Jalankan `setupAppEnvironment` |
| CSS tidak muncul / 404 | Push dari dalam folder proyek (bukan upload manual) |
| Tampilan lama | Ctrl+Shift+R |
