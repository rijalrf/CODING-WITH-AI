# Panduan Penggunaan Template AI Frontend Development

Selamat datang di kerangka kerja pengembangan frontend dengan bantuan AI Gemini. Dokumen ini akan memandu Anda dalam menggunakan template ini secara efektif.

## Struktur File Template

- **`AI_INTRUCTION.md`**: Instruksi dasar dan permanen untuk proyek Anda. (Konstitusi Proyek)
- **`api.spec.md`**: Placeholder untuk dokumentasi API Anda.
- **`prompt_fitur_template.md`**: Template untuk setiap tugas/fitur baru.
- **`HOW_TO_USE.md`**: Panduan yang sedang Anda baca ini.

## Alur Kerja (Langkah per Langkah)

### Langkah 1: Persiapan Awal Proyek Baru

1.  Salin file `AI_INTRUCTION.md`, `api.spec.md`, dan `prompt_fitur_template.md` ke direktori root proyek baru Anda.

### Langkah 2: Konfigurasi Proyek (`AI_INTRUCTION.md`)

1.  Buka file `AI_INTRUCTION.md`.
2.  Isi semua bagian yang ada di dalam kurung siku `[...]` sesuai dengan spesifikasi proyek Anda (Tumpukan Teknologi, detail Autentikasi, dll).
3.  Pastikan nama file API di dalam `AI_INTRUCTION.md` sudah sesuai (misalnya, menunjuk ke `api.spec.md`).
4.  Simpan file. Langkah ini hanya dilakukan **sekali** di awal proyek.

### Langkah 3: Definisikan API (`api.spec.md`)

1.  Buka file `api.spec.md`.
2.  Isi dengan dokumentasi API dari backend yang relevan dengan proyek Anda. Semakin detail, semakin baik.

### Langkah 4: Mengerjakan Fitur Baru

1.  Salin file `prompt_fitur_template.md` dan ganti namanya sesuai dengan fitur yang akan dikerjakan. Contoh: `prompt_fitur_users.md`.
2.  Buka file baru tersebut (`prompt_fitur_users.md`).
3.  Isi detail fitur yang ingin Anda buat, seperti route, fungsionalitas, dan endpoint API yang digunakan.
4.  Buka chat Gemini di VS Code, lalu tulis prompt singkat untuk memulai:

    **`Kerjakan fitur Users sesuai instruksi di @workspace /prompt_fitur_users.md`**

    Gemini akan secara otomatis membaca `AI_INTRUCTION.md` dan `api.spec.md` sebagai konteks tambahan.

### Langkah 5: Iterasi

Ulangi **Langkah 4** untuk setiap fitur atau tugas baru dalam sprint Anda.

Selamat bekerja!
