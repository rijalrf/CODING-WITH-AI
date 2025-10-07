# Template Prompt Fitur Backend: [Tulis Nama Fitur atau Sprint]

Merujuk pada `GEMINI.md` untuk aturan dasar proyek, tugas Anda sekarang adalah membuat endpoint-endpoint baru untuk fungsionalitas **[Nama Fitur, contoh: Manajemen Topik]**.

---

## Rincian Implementasi Endpoint:

### Endpoint 1: [Judul Endpoint, contoh: Membuat Topik Baru]

- **Method**: `POST`
- **URL**: `/api/v1/topics`
- **Request Body (DTO)**:
  ```json
  {
    "title": "string",
    "description": "string"
  }
  ```
- **Logika Bisnis**:
  1.  Validasi request body. `title` tidak boleh kosong.
  2.  Simpan data topik baru ke dalam database.
  3.  Pastikan tidak ada duplikasi `title` jika diperlukan.
- **Response Sukses (201 Created)**:
  - Kembalikan data topik yang baru saja dibuat.
- **Response Error**:
  - `400 Bad Request`: Jika validasi gagal.
  - `409 Conflict`: Jika judul sudah ada.

### Endpoint 2: [Judul Endpoint, contoh: Mendapatkan Semua Topik]

- **Method**: `GET`
- **URL**: `/api/v1/topics`
- **Query Params**: `page` (number, optional), `limit` (number, optional).
- **Logika Bisnis**:
  1.  Ambil semua data topik dari database.
  2.  Implementasikan paginasi menggunakan `page` dan `limit`.
- **Response Sukses (200 OK)**:
  - Kembalikan array berisi data topik beserta objek paginasi.

**(Salin dan ulangi format di atas untuk setiap endpoint yang perlu dibuat dalam fitur ini, seperti GET by ID, PUT, dan DELETE)**

---

## Output yang Diharapkan

Sediakan kode lengkap untuk semua file baru atau yang dimodifikasi, termasuk:

- `module`, `controller`, dan `service` untuk fitur ini.
- File DTO (Data Transfer Object) untuk request body.
- Pembaruan pada file routing utama jika diperlukan.
