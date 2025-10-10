# Template Prompt Fitur: [Tulis Nama Fitur atau Sprint]

Merujuk pada `AI_INTRUCTION.md` untuk aturan dasar proyek dan `api.spec.md` untuk spesifikasi API.
Pastikan untuk **tidak menambah di luar instruksi** dan selalu merujuk ke file referensi yang disebutkan.
Jika ada ambiguitas atau instruksi yang tidak jelas, **berhenti dan ajukan konfirmasi** sebelum melanjutkan.

---

## Tujuan Fitur

[Jelaskan secara singkat tujuan dari fitur atau sprint ini. Fokus pada hasil utama, bukan detail implementasi.]

**Contoh:**

> Membuat sistem manajemen pengguna yang memungkinkan admin untuk menambah, melihat, mengedit, dan menghapus pengguna (CRUD Users).

---

## Rincian Implementasi

Gunakan format ini untuk menjelaskan setiap halaman atau komponen yang akan dibuat. Sertakan route, referensi desain, dan detail fungsionalitas beserta endpoint API yang relevan.

**1. [Nama Halaman/Komponen Pertama]**

- **Route**: `[Contoh: /dashboard/users]`
- **Desain**: `[Rujuk ke nama file di folder desain, contoh: 01_User_List.pdf]`
- **Fungsionalitas**:

  - `[Deskripsikan secara rinci apa yang dilakukan halaman ini, termasuk interaksi UI dan logika utama.]`
  - `[Tuliskan endpoint yang digunakan, method, dan parameter query/body yang dibutuhkan.]`

  **Contoh:**

  > Halaman daftar pengguna dengan tabel paginasi dan kolom: nama, email, divisi, jabatan, peran, dan aksi. Gunakan endpoint `GET /v1/api/users` dengan query `page` dan `limit`. Saat tombol "Delete" diklik, panggil `DELETE /v1/api/users/:id`.

**2. [Nama Halaman/Komponen Kedua]**

- **Route**: `[Contoh: /dashboard/users/create]`
- **Desain**: `[Contoh: 02_User_Create.pdf]`
- **Fungsionalitas**:

  - `[Jelaskan bagaimana form bekerja, validasi apa yang harus ada, dan endpoint mana yang dipakai untuk menyimpan data.]`

  **Contoh:**

  > Form tambah pengguna baru. Field wajib: name, email, password, divisi, position, roles. Kirim data ke `POST /v1/api/auth/register` dengan header `X-CSRF-Token`. Setelah sukses (201), tampilkan toast “User berhasil ditambahkan” dan navigasi kembali ke halaman daftar pengguna.

**(Tambahkan poin sebanyak yang dibutuhkan untuk fitur ini)**

---

## Kriteria Keberhasilan (Acceptance Criteria)

[Tuliskan poin-poin yang menjadi indikator bahwa fitur sudah selesai dan berfungsi sesuai kebutuhan.]

**Contoh:**

- Data pengguna muncul di tabel setelah ditambahkan tanpa reload halaman.
- Validasi form mencegah pengiriman data kosong.
- API `GET /v1/api/users` menampilkan hasil sesuai pagination.
- Tombol Delete memunculkan konfirmasi dan menghapus data dengan benar (200 OK).

---

## Output yang Diharapkan

[Tuliskan apa saja yang perlu dihasilkan oleh AI: file, komponen, service, hooks, dll.]

**Contoh:**

- File baru: `src/app/dashboard/users/page.tsx`, `src/components/users/UserTable.tsx`
- Modifikasi: `src/services/users.service.ts`
- Hooks: `useUsers()` untuk fetch dan pagination
- Pesan commit: `feat(users): implement CRUD users page`

---

## Testing & Mock (Wajib)

- MSW handlers untuk endpoint yang dipakai fitur ini.
- Unit/RTL:
  - Tabel: render + pagination
  - Form: validasi + error server
  - Delete flow: konfirmasi → panggil API → refresh data
- Acceptance Criteria (contoh terukur):
  - [ ] Create (201) → toast sukses + kembali ke list
  - [ ] Update (200) → data tabel terbarui tanpa reload penuh
  - [ ] Delete (200) → baris terhapus & tabel refresh

## Hal yang Perlu Dikonfirmasi

- [ ] Apakah perlu pencarian server-side?
- [ ] Apakah roles tertentu dibatasi (ADMIN only) untuk aksi ini?
- [ ] Apakah perlu sorting/filters pada daftar?

---

## Catatan Tambahan (Opsional)

[Tambahkan informasi tambahan seperti kebutuhan autentikasi, peran (ADMIN/USER), kondisi edge-case, atau instruksi QA.]

**Contoh:**

> Hanya ADMIN yang dapat menambah/menghapus pengguna. Gunakan `axios` dengan `withCredentials: true` dan set header `X-CSRF-Token` untuk setiap mutasi data.
