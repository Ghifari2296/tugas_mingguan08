# Form Registrasi – Assessment I (Lab) Pemrograman Mobile

## Anggota Tim
- Ghifari Alif Auladi (NIM: 2310130006)

## Tema Aplikasi
**Form Registrasi Pengguna** – Aplikasi sederhana untuk mengumpulkan data pengguna melalui form input lengkap dengan validasi real-time.

> 💡 *Catatan: Meskipun tema utama Assessment I berfokus pada "List-based app" (To-Do, Shopping List, dll), aplikasi ini dikembangkan sebagai bentuk eksplorasi validasi form yang tetap menggunakan struktur data dasar dan memenuhi kompetensi penggunaan widget serta logika Dart. Namun, jika diperlukan, form ini dapat dengan mudah diintegrasikan ke dalam salah satu tema utama (misal: menyimpan data pengguna ke dalam `List<User>`).*

## Deskripsi Fitur
Aplikasi ini menyediakan:
- ✅ Input **Nama Lengkap** (minimal 2 kata)
- ✅ Input **Email** dengan validasi format
- ✅ Input **Password** (minimal 6 karakter)
- ✅ **Konfirmasi Password** dengan validasi kesesuaian
- ✅ **Toggle “Lihat Password”** untuk kenyamanan pengguna
- ✅ Validasi otomatis saat pengguna berinteraksi (`AutovalidateMode.onUserInteraction`)
- ✅ Feedback visual melalui **SnackBar**:
  - 🟢 Hijau: Registrasi berhasil
  - 🔴 Merah: Input tidak valid

## Pembagian Tugas
- **Ghifari Alif Auladi (2310130006)**:  
  Merancang UI/UX, mengimplementasikan logika validasi, mengelola state form, membuat dokumentasi, dan melakukan testing.

## Screenshot
![Form Input](screenshots/form_input.png)  
*Tampilan form registrasi lengkap dengan semua field*

![Validasi Error](screenshots/validasi_error.png)  
*Contoh pesan error saat input tidak valid*

> 📁 File screenshot disimpan dalam folder `screenshots/` pada repositori ini.

## Penjelasan Penggunaan List
Meskipun aplikasi ini berfokus pada **form input**, struktur logika validasi dan manipulasi data yang digunakan **sangat relevan dengan penggunaan `List`** dalam konteks Assessment I. Sebagai contoh, jika dikembangkan lebih lanjut:
- Data pengguna dapat disimpan dalam `List<Map<String, String>>` atau `List<User>`
- Setiap entri registrasi dapat ditambahkan ke list menggunakan `list.add(data)`
- Data dapat ditampilkan dalam `ListView.builder()` di halaman lain
- Penghapusan data dapat dilakukan via `list.removeAt(index)`

Dalam implementasi saat ini, **semua data tetap disimpan sementara di memori** (melalui `TextEditingController`) dan **tidak disimpan ke database**, sesuai ketentuan soal.

Aplikasi ini dibuat sebagai bagian dari **Assessment I (Lab)** mata kuliah **KBPR303 – Pemrograman Mobile**, Program Studi Ilmu Komputer, Universitas Ary Ginanjar.