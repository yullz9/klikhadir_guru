# Panduan Mengaktifkan Keamanan KlikHADIR

Versi baru KlikHADIR memakai **Firebase Authentication** (akun login sungguhan) dan
**aturan Firestore** (database dikunci). Ikuti langkah di bawah **berurutan**.

> ⏰ Kerjakan langkah 3–5 sekaligus, sebaiknya di luar jam sekolah. Setelah versi
> baru tayang, guru baru bisa login setelah akunnya dibuat di langkah 4.

---

## Apa yang berubah

| Sebelumnya | Sekarang |
|---|---|
| Password guru = `NIP+smk` atau `123456` | Akun login Firebase per guru. Password awal dari Admin, **wajib diganti** saat login pertama |
| Admin bisa masuk dengan `admin` / `123` | Hanya `admin@klikhadir.com` lewat Firebase |
| Database terbuka untuk siapa saja | Hanya Admin & guru terdaftar. Guru hanya bisa baca/tulis jurnal **miliknya sendiri** |
| Refresh halaman = harus login lagi | Login tetap tersimpan sampai menekan **Keluar** |

---

## Langkah 1 — Aktifkan login Email/Password
1. Buka <https://console.firebase.google.com> → pilih proyek **klikhadirguru**.
2. Menu **Build → Authentication → Sign-in method**.
3. Pastikan **Email/Password** berstatus **Enabled**. Kalau belum, klik → aktifkan → **Save**.

## Langkah 2 — Pastikan akun Admin ada
1. **Authentication → Users**.
2. Cari `admin@klikhadir.com`. Kalau belum ada: **Add user** → isi email itu dan password
   yang kuat (minimal 8 karakter, jangan `123`) → **Add user**.

## Langkah 3 — Tayangkan versi baru `index.html`
Unggah / publikasikan `index.html` versi baru dengan cara yang biasa dipakai
(misalnya gabungkan branch `perbaikan-bug` ke `main` lalu push ke GitHub).

## Langkah 4 — Buat akun semua guru
1. Buka aplikasi → tab **Admin** → login `admin@klikhadir.com`.
2. Menu **Data Jadwal** → tombol kuning **Akun Guru**.
3. Isi **Password Awal**: `klikhadir321` → klik **Buat Akun**.
4. Tunggu sampai muncul `Selesai: ... akun dibuat`.
   - Kalau muncul *"Dibatasi Firebase"*: tunggu ±1 jam, lalu klik **Buat Akun** lagi.
     Guru yang sudah punya akun otomatis dilewati.
   - Kalau ada guru baru ditambahkan ke jadwal nanti, ulangi langkah ini. Hanya guru baru yang dibuatkan akun.

## Langkah 5 — Kunci database (aturan Firestore)
1. **Build → Firestore Database → tab Rules**.
2. Hapus semua isi lama, lalu salin **seluruh isi file `firestore.rules`** ke sana.
3. Klik **Publish**. Kalau ada tulisan merah (salah ketik), jangan publish, lalu hubungi pembuat aplikasi.

## Langkah 6 — Bagikan ke guru
Kirim pesan seperti ini:

> Login KlikHADIR sekarang memakai **NIP** dan password awal **klikhadir321**.
> Saat login pertama, Bapak/Ibu akan diminta **mengganti password** (minimal 8 karakter,
> tidak boleh memuat NIP). Simpan password baru baik-baik.

⚠️ Selama seorang guru belum login dan mengganti password, orang lain yang tahu NIP-nya
bisa masuk dengan password awal. Minta semua guru segera login dan mengganti password.

## Langkah 7 — Cek cepat
- Login sebagai guru → muncul jendela **Ganti Password** → ganti → menu **Isi Jurnal** tampil.
- Coba `admin` / `123` di tab Admin → harus **ditolak**.

---

## Kalau guru lupa password
Aplikasi web tidak bisa mereset password orang lain, jadi lakukan lewat Console:
1. **Authentication → Users** → cari `NIP@guru.klikhadirguru.firebaseapp.com` → ⋮ → **Delete account**.
2. **Firestore Database → Data → koleksi `guruAkun`** → hapus dokumen bernama NIP guru tsb.
3. Di aplikasi: **Data Jadwal → Akun Guru** → isi password awal → **Buat Akun**.
   Guru login dengan password awal lalu menggantinya lagi.

## Menambah admin lain
Email admin tertulis di **dua tempat** dan keduanya harus sama:
- `index.html` → `window.ADMIN_EMAILS = ['admin@klikhadir.com'];`
- `firestore.rules` → `in ['admin@klikhadir.com']`

Tambahkan email baru di kedua tempat (pisahkan dengan koma), buat akunnya di
Authentication → Users, lalu tayangkan `index.html` dan publish ulang Rules.

## Catatan teknis
- Akun guru memakai email buatan `NIP@guru.klikhadirguru.firebaseapp.com`. Guru cukup mengetik NIP.
- Data akun guru ada di koleksi Firestore `guruAkun` (NIP, nama, uid, status sudah ganti password).
- Backup JSON tidak menyertakan `guruAkun`, dan *Reset Total Database* tidak menghapus akun guru.
- Untuk uji coba tanpa Firebase: ubah `window.IS_PREVIEW = true;` di salinan lokal, lalu login dengan
  NIP contoh dan password apa saja. Jangan pernah tayangkan file dengan `IS_PREVIEW = true`.
