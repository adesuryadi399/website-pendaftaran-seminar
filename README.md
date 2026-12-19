# Website Pendaftaran Seminar Kampus – Seminar TI 2026

## Identitas Mahasiswa

| Keterangan | Detail |
|---|---|
| Nama | Ades Suryadi |
| NIM | 241091700240 |
| Nomor Urutan Absen | 1 |
| Mata Kuliah | Pemrograman Web 1 |
| Tema Website | Pendaftaran Seminar di Kampus |
| Nama Website | Seminar Teknologi Informasi 2026 |

## Deskripsi Website

Website **Seminar TI 2026** merupakan website informasi dan pendaftaran kegiatan seminar teknologi informasi di lingkungan kampus. Website ini dibuat untuk membantu calon peserta memperoleh informasi seminar, mengenal pembicara, melihat jadwal kegiatan dan dokumentasi, serta melakukan pendaftaran secara online.

Website memiliki beberapa halaman yang saling terhubung melalui navigasi utama. Data peserta yang telah mendaftar disimpan pada `localStorage` browser sehingga dapat ditampilkan kembali pada halaman Data Peserta selama data browser belum dihapus.

## Fitur Website

1. **Halaman Home** – menampilkan pengenalan Seminar TI 2026, informasi kegiatan, ringkasan materi, jadwal singkat, dan tombol menuju pendaftaran.
2. **Halaman Pembicara** – menampilkan empat pembicara beserta bidang dan materi yang dibawakan.
3. **Halaman Jadwal** – menampilkan daftar materi, nama pembicara, hari, dan jam seminar.
4. **Halaman Dokumentasi** – menampilkan galeri foto dan video kegiatan seminar.
5. **Halaman Registrasi** – menyediakan formulir pendaftaran yang berisi nama lengkap, email, NIM, program studi, materi pilihan, dan alasan mengikuti seminar.
6. **Validasi Formulir** – menggunakan atribut `required` dan tipe input email untuk membantu memeriksa kelengkapan serta format data. Sistem juga memeriksa agar email yang sama tidak didaftarkan dua kali.
7. **Penyimpanan Data** – data pendaftar disimpan menggunakan `localStorage` dengan key `pesertaSeminarTI2026`.
8. **Halaman Data Peserta** – menampilkan data peserta yang telah tersimpan.
9. **Hapus Data Peserta** – menyediakan tombol Hapus untuk menghapus data peserta dari daftar dan memperbarui tampilan tabel.
10. **Navigasi Antarhalaman** – memudahkan pengguna berpindah dari satu halaman ke halaman lainnya.
11. **Tampilan Responsif** – CSS menggunakan media query agar tata letak menyesuaikan layar yang lebih kecil seperti smartphone.

## Teknologi yang Digunakan

- **HTML5** – membangun struktur halaman, navigasi, tabel, galeri, video, dan formulir.
- **CSS3** – mengatur warna, tipografi, tata letak, kartu, tabel, galeri, serta responsivitas tampilan.
- **JavaScript** – menangani proses pendaftaran, validasi email ganda, penyimpanan, pembacaan, dan penghapusan data.
- **DOM (Document Object Model)** – digunakan untuk mengambil elemen halaman, membuat baris tabel, dan memperbarui tampilan data peserta.
- **Event Handling** – digunakan untuk menangani peristiwa `submit` pada formulir dan `click` pada tombol hapus.
- **localStorage** – menyimpan data pendaftaran pada browser.

### Catatan Kesesuaian Ketentuan UAS

Berdasarkan source code yang disertakan, penerapan HTML, CSS, JavaScript, DOM, Event Handling, dan `localStorage` sudah terlihat. Namun, **jQuery dan AJAX untuk mengambil data JSON belum terlihat diterapkan pada file yang tersedia**. Jika kedua materi tersebut diwajibkan dalam penilaian, tambahkan implementasinya ke project sebelum dikumpulkan. Penyimpanan `localStorage` bukan pengganti AJAX.

## Struktur Folder

Struktur berikut menggambarkan file halaman dan stylesheet yang tersedia. Folder `assets` berisi aset gambar/video yang dirujuk oleh halaman website.

```text
project-seminar-ti-2026/
├── index.html
├── pembicara.html
├── jadwal.html
├── dokumentasi.html
├── registrasi.html
├── data-peserta.html
├── style.css
├── assets/
│   ├── pemateri/
│   │   ├── dayat2.jpeg
│   │   ├── dayat 1.jpeg
│   │   ├── sri 1.jpeg
│   │   └── ades2.jfif
│   └── galeri/
│       ├── adesss.jfif
│       ├── kodel1.jpeg
│       ├── kodel2.jpeg
│       ├── kodel3.jpeg
│       └── ades2.mp4
└── README.md
```

Pastikan nama dan lokasi file aset di repository sama persis dengan path yang digunakan pada HTML. Tambahkan folder/file aset yang sebenarnya ke repository jika belum ada.

## Cara Menjalankan Website

1. Unduh atau clone repository project.
2. Pastikan seluruh file HTML, `style.css`, dan folder `assets` berada pada lokasi yang sesuai.
3. Buka file `index.html` menggunakan browser (misalnya Google Chrome).
4. Pilih menu **Registrasi** untuk mengisi formulir pendaftaran.
5. Setelah pendaftaran berhasil, website akan mengarahkan pengguna ke halaman Data Peserta.
6. Data dapat dilihat pada tabel dan dihapus menggunakan tombol **Hapus**.

> Catatan: Data disimpan di `localStorage` browser yang digunakan. Data tidak otomatis tersinkronisasi ke browser atau perangkat lain.

## Screenshot Website

Tambahkan screenshot asli dari website ke folder `screenshots/`, kemudian sesuaikan nama file pada bagian berikut.

| Halaman | Screenshot |
|---|---|
| Home | `screenshots/home.png` |
| Pembicara | `screenshots/pembicara.png` |
| Jadwal | `screenshots/jadwal.png` |
| Dokumentasi | `screenshots/dokumentasi.png` |
| Registrasi | `screenshots/registrasi.png` |
| Data Peserta | `screenshots/data-peserta.png` |

*Screenshot belum disertakan pada file project yang diperiksa. Ganti daftar di atas dengan gambar screenshot yang benar-benar sudah ditambahkan ke repository.*

## Video Tutorial dan Demonstrasi

Video tutorial berisi penjelasan struktur project, fungsi setiap halaman, cara menjalankan website, demonstrasi pendaftaran peserta, validasi email, penyimpanan data, serta proses menghapus data peserta.

**Tautan Video Tutorial:(https://drive.google.com/drive/folders/1-wAV9bATnd8SK6PVOuZWB9UXPshmOvVt?usp=sharing)

Pastikan akses tautan video telah diatur agar dosen dapat menonton.

## Penutup

Website Pendaftaran Seminar Kampus – Seminar TI 2026 dibuat sebagai project Ujian Akhir Semester mata kuliah Pemrograman Web 1. Website ini menyediakan informasi seminar dan fasilitas pendaftaran peserta dengan penyimpanan data pada browser. Pengembangan selanjutnya dapat mencakup penerapan jQuery dan AJAX sesuai ketentuan tugas.

---
**Dibuat oleh: Ades Suryadi**  
**NIM: 241091700240**
