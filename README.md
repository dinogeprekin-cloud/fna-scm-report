# FNA SCM — Multiuser Finance Monitoring

Aplikasi web statis untuk GitHub Pages dengan Firebase Authentication + Cloud Firestore sebagai database online bersama.

## Fitur
- Login email/password untuk Admin dan Staff.
- Semua pengguna aktif dapat membaca laporan bersama.
- Staff membuat laporan atas nama profilnya sendiri dan dapat menghapus laporan miliknya.
- Admin dapat menghapus semua laporan dan mengelola master data.
- Laporan harian, invoice supplier, kendala purchasing, kendala outlet, status, tindak lanjut, dan tautan lampiran.
- Dashboard ringkasan dan ekspor Excel.
- Master awal dari sumber: 117 supplier, 1.372 outlet, 6 nama karyawan. File master dipisah dari kode website agar tidak ikut terekspos di repository publik.

## A. Buat project Firebase
1. Buka https://console.firebase.google.com/ dan login dengan akun Google perusahaan/pribadi yang akan menjadi pemilik sistem.
2. Klik **Add project / Tambahkan project**.
3. Isi nama project, misalnya `fna-scm-monitoring`, lanjutkan sampai project selesai dibuat.
4. Di halaman Overview, klik ikon **Web** (`</>`) untuk menambahkan aplikasi web.
5. Isi nama aplikasi `FNA SCM Web`, lalu klik **Register app**.
6. Firebase menampilkan `firebaseConfig`. Simpan nilai `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, dan `appId`.

## B. Aktifkan login
1. Menu **Build → Authentication**.
2. Klik **Get started**.
3. Tab **Sign-in method** → pilih **Email/Password** → aktifkan pilihan pertama → **Save**.
4. Jangan aktifkan pendaftaran umum dari halaman website. Admin membuat akun staff di Firebase Console agar orang luar tidak bisa mendaftarkan diri sendiri.

## C. Buat database Firestore
1. Menu **Build → Firestore Database** → **Create database**.
2. Pilih lokasi server yang paling dekat/tersedia untuk organisasi (pilihan lokasi tidak bisa diganti setelah database dibuat).
3. Pilih **Start in production mode**.
4. Setelah database aktif, buka tab **Rules**.
5. Ganti seluruh isi rules dengan file `firebase/firestore.rules` pada paket ini.
6. Klik **Publish**.

## D. Masukkan konfigurasi Firebase ke website
1. Buka file `index.html` di komputer menggunakan Notepad atau VS Code.
2. Cari bagian `const firebaseConfig = {`.
3. Ganti semua nilai `GANTI_DENGAN_...` dengan nilai asli dari Firebase Web App config.
4. Simpan file. Jangan mengunggah file konfigurasi service-account/private key. Web config Firebase memang digunakan di sisi browser; keamanan data ditegakkan oleh Firestore Security Rules.

Contoh bentuknya (nilai di bawah hanya contoh, jangan disalin):
```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "nama-project.firebaseapp.com",
  projectId: "nama-project",
  storageBucket: "nama-project.firebasestorage.app",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
};
```

## E. Buat akun Admin pertama
1. Firebase Console → **Authentication → Users → Add user**.
2. Masukkan email dan password admin. Klik **Add user**.
3. Klik akun yang baru dibuat dan salin **User UID**.
4. Buka **Firestore Database → Data → Start collection**.
5. Collection ID: `users`.
6. Document ID: tempel UID admin tadi (harus persis sama).
7. Tambahkan fields:
   - `displayName` — string — nama admin
   - `role` — string — `admin`
   - `active` — boolean — `true`
8. Klik **Save**.

## F. Upload website ke GitHub
1. Login ke https://github.com/.
2. Klik tombol **+** kanan atas → **New repository**.
3. Repository name: `fna-scm-report`.
4. Pilih **Public** (GitHub Pages gratis untuk repository public pada akun umum) atau Private jika paket akun mendukung Pages untuk private repo.
5. Klik **Create repository**.
6. Pada halaman repository, klik **Add file → Upload files**.
7. Buka folder hasil ekstrak ZIP ini di komputer.
8. Upload `index.html` saja ke root repository (file harus terlihat langsung di halaman utama repository, bukan berada di dalam folder tambahan).
9. Klik **Commit changes**.

## G. Aktifkan GitHub Pages
1. Di repository, klik **Settings**.
2. Menu kiri → **Pages**.
3. Bagian **Build and deployment**: Source = **Deploy from a branch**.
4. Branch = `main`, folder = `/(root)`.
5. Klik **Save**.
6. Tunggu beberapa menit, lalu refresh halaman Settings → Pages. GitHub akan menampilkan URL, biasanya:
   `https://USERNAME.github.io/fna-scm-report/`
7. Buka URL tersebut. Login dengan akun Admin yang dibuat di langkah E.
8. Kembali ke Firebase Console → **Authentication → Settings → Authorized domains**.
9. Klik **Add domain**, masukkan domain GitHub Pages Anda saja, misalnya `USERNAME.github.io` (tanpa `https://` dan tanpa path repository), lalu simpan. Jika domain sudah terdaftar, lewati langkah ini.

## H. Muat master data awal
1. Login ke website sebagai Admin.
2. Buka tab **Master Data**.
3. Klik **Muat master data awal** satu kali.
4. Tunggu notifikasi selesai. Data awal supplier, outlet, dan karyawan akan dimasukkan ke Firestore.
5. Jika koleksi master sudah berisi data, proses seed akan melewati koleksi tersebut dan tidak menimpa isinya.

## I. Tambahkan akun staff
Untuk setiap staff:
1. Firebase Console → Authentication → Users → **Add user**. Masukkan email staff dan password sementara.
2. Salin UID akun tersebut.
3. Firestore Database → Data → collection `users` → **Add document**.
4. Document ID = UID staff.
5. Isi fields:
   - `displayName` — string — nama staff (harus sama dengan nama yang ingin tampil di laporan)
   - `role` — string — `staff`
   - `active` — boolean — `true`
6. Berikan email, password sementara, dan link website kepada staff melalui jalur aman.
7. Staff dapat klik **Lupa password** pada halaman login, masukkan email, lalu mengikuti link reset yang dikirim Firebase. Pastikan template email dan authorized domain dikonfigurasi pada Authentication Settings jika diminta.

## J. Uji sebelum dipakai
- Login Admin dan pastikan dashboard terbuka.
- Muat master data awal.
- Buat 1 akun staff dan profil `users/{UID}`.
- Login staff dari browser/perangkat lain dan buat laporan uji.
- Login Admin lagi: laporan staff harus muncul di dashboard dan Data Laporan.
- Uji export Excel.
- Uji hapus laporan milik sendiri dan hak akses staff terhadap laporan staff lain.

## Penting: keamanan dan batasan versi ini
- **Jangan** mengubah Firestore Rules menjadi `allow read, write: if true`. Itu akan membuka database ke publik.
- Admin dan staff diatur melalui Firebase Authentication + dokumen `users/{UID}`.
- GitHub Pages untuk repository GitHub Free memerlukan repository public. Website tetap dapat dibuka publik, tetapi login dan Firestore Rules membatasi akses data. Jangan pernah mengunggah file `private-setup/master-data.json` atau data laporan ke repository. GitHub menjelaskan ketersediaan Pages dan sifat publik situs pada dokumentasi resminya.
- Lampiran saat ini berupa **tautan Google Drive** yang dimasukkan pada form. Pastikan izin berbagi file di Drive sesuai kebijakan perusahaan; jangan tempel tautan sensitif yang dapat diakses publik.
- Storage upload langsung belum diaktifkan. `firebase/storage.rules` default-deny dan tidak diperlukan untuk fungsi inti.
- Semua staff aktif dapat melihat seluruh laporan. Staff hanya dapat menghapus laporan yang dibuat oleh akunnya; Admin dapat menghapus semua laporan. Pengeditan laporan belum disediakan pada UI.
- `index.html` memuat Firebase SDK dan SheetJS dari CDN, sehingga browser memerlukan koneksi internet.
- File ini sudah disiapkan, tetapi **belum live** sampai Anda membuat project Firebase, memasukkan config, membuat akun Admin, mengatur Rules, dan mengaktifkan GitHub Pages.
- Jika perusahaan membutuhkan pembatasan hanya email domain perusahaan, audit log, backup terjadwal, atau unggah file langsung, itu perlu konfigurasi/pengembangan tambahan.
