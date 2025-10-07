# How-To: Alur Kerja Pengembangan Backend dengan Gemini AI 🚀

Dokumen ini adalah panduan langkah demi langkah untuk menggunakan template prompt dalam mengembangkan aplikasi backend secara efisien dan konsisten dengan bantuan Gemini AI di VS Code.

## Prasyarat

Sebelum memulai, pastikan Mas sudah memiliki:

1.  **Visual Studio Code** terinstal.
2.  Ekstensi **Google Gemini** untuk VS Code.
3.  **Lingkungan Backend** yang relevan (misal: Node.js, NPM/Yarn, Docker).
4.  Dua file template: `GEMINI.md` (template induk BE) dan `prompt_fitur_be_template.md`.

---

## Langkah 1: Setup Proyek Awal (Hanya Sekali per Proyek) 🏗️

Ini adalah langkah fondasi yang hanya perlu dilakukan satu kali di awal setiap proyek baru.

1.  **Inisialisasi Proyek**: Buat folder proyek baru dan lakukan inisialisasi dasar (misal: `npm init`, `npx nest new .`, dll.).

2.  **Buat `GEMINI.md`**: Di direktori _root_ proyek, buat file baru bernama `GEMINI.md`.

3.  **Isi `GEMINI.md`**: Salin seluruh konten dari `GEMINI.md` (template induk BE) ke dalam file yang baru saja Mas buat.

4.  **Konfigurasi Proyek**: **Langkah terpenting!** Buka file `GEMINI.md` tersebut dan isi semua bagian yang ada di dalam kurung siku `[...]` sesuai dengan spesifikasi proyek Mas:
    - Tumpukan Teknologi (Framework, Database, ORM, dll.).
    - Lokasi file skema database (misal: `/prisma/schema.prisma`).
    - Detail mekanisme autentikasi.
    - Aturan arsitektur spesifik lainnya.

Setelah langkah ini selesai, Gemini kini memiliki "DNA" atau "Konstitusi" dari proyek backend Mas dan akan selalu menggunakannya sebagai acuan utama.

---

## Langkah 2: Pengerjaan Fitur Baru (Proses Berulang) ⚙️

Setiap kali Mas akan membuat fitur baru (misalnya CRUD untuk "Products", "Orders", dll.), ikuti langkah-langkah berikut.

1.  **Buat File Prompt Fitur**: Di dalam proyek, buat file `.md` baru untuk fitur yang akan dikerjakan. Beri nama yang deskriptif, contoh: `prompt_fitur_products.md`.

2.  **Gunakan Template Fitur**: Salin seluruh konten dari `prompt_fitur_be_template.md` ke dalam file `prompt_fitur_products.md` yang baru.

3.  **Definisikan Endpoint**: Isi file tersebut dengan rincian semua endpoint yang dibutuhkan untuk fitur "Products". Jelaskan secara spesifik untuk setiap endpoint:
    - Method (`POST`, `GET`, `PUT`, `DELETE`).
    - URL (`/api/v1/products`).
    - Struktur Request Body (DTO).
    - Logika Bisnis yang harus dijalankan di _service layer_.
    - Contoh response sukses dan error yang diharapkan.

Semakin detail Mas menjelaskan logika bisnisnya, semakin akurat kode yang akan dihasilkan.

---

## Langkah 3: Eksekusi di VS Code Gemini 💬

Sekarang saatnya meminta Gemini untuk menulis kode.

1.  **Buka Chat Gemini**: Buka panel chat Gemini di VS Code.

2.  **Tulis Perintah Sederhana**: Karena `GEMINI.md` sudah dibaca otomatis, perintah Mas menjadi sangat singkat. Cukup rujuk ke file prompt fitur yang sudah dibuat.

    Contoh:

    > **Buat endpoint untuk fitur Products sesuai instruksi di @workspace /prompt_fitur_products.md**

3.  **Kirim dan Tunggu**: Kirim pesan tersebut. Gemini akan membaca `GEMINI.md` (untuk aturan umum) dan `prompt_fitur_products.md` (untuk tugas spesifik) lalu mulai menghasilkan kode.

---

## Langkah 4: Review dan Iterasi 🔄

AI adalah asisten, bukan pengganti. Kode yang dihasilkan perlu direview.

1.  **Salin Kode**: Gemini akan memberikan struktur folder dan kode. Salin kode tersebut ke file-file yang sesuai di proyek Mas.

2.  **Review Kode**: Periksa apakah kodenya sudah sesuai dengan logika yang Mas inginkan dan standar kualitas proyek.

3.  **Minta Perubahan (Iterasi)**: Jika ada yang perlu diubah atau ditambahkan, cukup minta di chat yang sama. Gunakan bahasa yang natural.
    - "Oke, untuk `createProduct`, tolong tambahkan logika untuk mengecek stok di inventory sebelum menyimpan."
    - "Revisi `updateProduct`, pastikan hanya admin yang bisa mengakses endpoint ini."
    - "Tolong buatkan unit test untuk `products.service.ts`."

Ulangi **Langkah 2, 3, dan 4** untuk setiap fitur baru yang akan dikembangkan. Selamat mencoba, Mas!
