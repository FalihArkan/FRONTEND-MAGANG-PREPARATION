# Frontend Magang Prep (Des 2026 – Feb 2027)

Catatan progres belajar persiapan magang Frontend Developer (target mulai Maret 2027).

## Hari 1 — Jumat, 18 Desember 2026 (Selesai ~19.51 WIB)

### Target & Hasil Hari Ini

- [x] Cek instalasi Node.js, npm, Git, dan pengaturan identitas Git (`user.name` & `user.email`)
- [x] Buat folder proyek `frontend-magang-prep` dan file awal `index.html`
- [x] Pahami alur `git init`, `branch -M main`, `add`, `commit`, `remote add`, dan `push -u origin main`
- [x] Pahami fungsi perintah bantu: `git status`, `git remote -v`, dan `git remote set-url`
- [x] Siapkan draf pesan tanya _tech stack_ ke HR/mentor (dijadwalkan kirim **Senin pagi, 21 Des 2026**)

### Kendala yang Ditemui & Solusi

| Kendala / Pesan                                                      | Penyebab                                                                                 | Solusi                                                                                                                                                   |
| :------------------------------------------------------------------- | :--------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Terminal berhenti di `(END)` saat `git config --list`                | Output panjang masuk ke mode baca (_pager_)                                              | Tekan `q` untuk keluar, atau cek spesifik pakai `git config user.name` & `git config user.email`                                                         |
| `Authentication failed` & `Password authentication is not supported` | URL remote masih tertulis placeholder `USERNAME` dan GitHub tidak menerima password akun | Ganti URL asli lewat `git remote set-url origin <URL_REPO_ASLI>`, hapus kredensial lama bila ada, lalu login lewat browser (`credential.helper=manager`) |
| `nothing to commit, working tree clean` saat ulang `git commit`      | Bukan error rusak; file terbaru sudah ter-commit dan belum ada perubahan baru            | Tidak perlu ulang `add`/`commit`; langsung cek `git remote -v` atau lanjut `git push`                                                                    |

### Catatan Cepat Git

- Rutinitas harian setiap selesai ngoding:
  ```powershell
  git status
  git add .
  git commit -m "feat: deskripsi singkat perubahan"
  git push
  ```
- Opsional sekali jalan (karena default branch awal di Git masih `master`):
  ```powershell
  git config --global init.defaultBranch main
  ```

### Rencana Berikutnya

- **Senin pagi, 21 Des 2026:** Kirim draf pesan tanya _tech stack_ ke mentor/HR tempat magang.
- **Minggu 1 (21–27 Des 2026):** Mulai HTML semantik, Box Model, dan Flexbox (dengan analogi Auto Layout di Figma).

## Catatan Diriku Sendiri

HARI INI TANGGAL 18 DESEMBER 2026

Saya memulai belajar menjadi frontend develop yang akan mulai magang dibulan maret nanti.

hari ini saya belajar membuat folder dan membuat file index.html

kemudian saya belajar push ke gihtub, mungkin baru belajar github.

dulu pernah post repo di github tapi udah 2025, ini baru buka lagi github dan yaps bingung belum tau perintah e dll, tapi ini bakal kuusahain cihuy.

seruu pokoknyaaa day 1 belajar frontend develop.
