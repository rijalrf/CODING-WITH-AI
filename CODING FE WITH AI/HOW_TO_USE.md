# HOW_TO_USE — Cara Memakai Prompt AI Frontend Development

Dokumen ini ditujukan **untuk orang yang ingin memakai prompt AI** (mis. GPT) agar bisa bekerja sebagai _frontend engineer_ dengan aman (anti-halu), terarah, dan berkelanjutan.

---

## 1) Konsep Utama (yang perlu dipahami dulu)

- **AI_INTRUCTION.md** → "Konstitusi". Aturan global, failsafe anti-halu, format output, dan template autentikasi.
- **api.spec.md** → Hanya **endpoints** (kontrak FE↔BE). Tidak berisi kebijakan auth — rujuk ke AI_INTRUCTION.
- **prompt_fitur_template.md** → Brief per fitur/sprint. Inilah yang Anda kirim ke AI saat ingin membangun fitur tertentu.

> **Aturan emas**: AI hanya boleh merujuk ke file-file ini. Jika sesuatu tidak tertulis di sini, **AI wajib bertanya** (tidak boleh berasumsi).

---

## 2) Prasyarat Singkat

- Editor (VS Code atau sejenis) + ekstensi chat AI (opsional) atau gunakan ChatGPT Web.
- Kode proyek FE (mis. Next.js) dengan struktur dasar sesuai `AI_INTRUCTION.md`.
- Tautan/berkas desain (Figma/PNG/PDF) bila ada.

---

## 3) Quickstart (5 langkah)

1. **Letakkan file** `AI_INTRUCTION.md`, `api.spec.md`, dan `prompt_fitur_template.md` di root proyek.
2. **Isi placeholder** di `AI_INTRUCTION.md` (tech stack, aturan, template auth—pilih salah satu).
3. **Pastikan** `api.spec.md` hanya berisi endpoint yang valid & konsisten.
4. Untuk fitur baru, **duplikasi** `prompt_fitur_template.md` → `prompt_fitur_<nama>.md`, lalu **isi** placeholdernya.
5. **Panggil AI** dengan instruksi ringkas, mis.:
   `Kerjakan fitur Users sesuai instruksi di @workspace /prompt_fitur_users.md`

> Tips: Beberapa tool mendukung mention file `@workspace`/"Attach file". Kalau tidak, **paste isi file** ke chat.

---

## 4) Cara Memanggil AI (contoh prompt)

**Skenario 1 — Build fitur dari nol**

```
Kerjakan fitur Users sesuai instruksi di dokumen berikut.
- AI Rules: (tempel isi AI_INTRUCTION.md)
- API: (tempel isi api.spec.md atau bagian Users saja)
- Fitur: (tempel isi prompt_fitur_users.md)
Berikan output: struktur direktori + semua file kode terkait.
```

**Skenario 2 — Iterasi kecil (bugfix/penyempurnaan)**

```
Perbaiki validasi email pada form create user sesuai prompt_fitur_users.md.
Output: diff patch + file lengkap yang terdampak.
```

**Skenario 3 — Tambah halaman**

```
Tambahkan halaman edit user sesuai prompt_fitur_users.md §Rincian Implementasi poin 2.
Output: file halaman + komponen pendukung + service bila perlu.
```

---

## 5) Do & Don't (agar AI tidak halu)

**Do**

- Paste/attach **AI_INTRUCTION.md** + **api.spec.md** + **prompt fitur** saat memulai.
- Minta **best-effort** + AI **wajib bertanya** jika ambigu.
- Minta **validasi diri** sebelum output (buildable, tidak ada placeholder tersisa).

**Don't**

- Jangan memberi instruksi di luar tiga dokumen itu.
- Jangan membiarkan AI menambah endpoint/fitur yang **tidak ada** di `api.spec.md`/prompt.
- Jangan mengabaikan error/ambigu—harus dikonfirmasi dulu.

---

## 6) Alur Continuous Development (sinkron & berkelanjutan)

1. **Ubah `api.spec.md`** → Segera **sinkronkan** service layer, test (MSW/Jest), dan prompt fitur terkait.
2. **Ubah `AI_INTRUCTION.md`** (aturan global) → Review prompt fitur yang terdampak.
3. **Tambah fitur baru** → Duplikasi template fitur, isi placeholder, panggil AI.
4. **Catat perubahan** (semver & changelog) sesuai §15 di AI_INTRUCTION.

Checklist cepat sebelum commit:

- [ ] Endpoint cocok dengan `api.spec.md`
- [ ] Tidak ada improvisasi di luar prompt
- [ ] Tersedia test minimal (RTL/Jest) + MSW handler
- [ ] Build lulus (tsc + `npm run build`)

---

## 7) Troubleshooting

- **AI mengarang (halu)** → Pastikan Anda mengirimkan ketiga file; tegaskan failsafe; minta AI menyebutkan sumber yang dipakai.
- **Request mutasi gagal** → Pastikan `withCredentials: true` dan header `X-CSRF-Token` (lihat template autentikasi di AI_INTRUCTION).
- **Ketidakselarasan UI ↔ API** → Periksa tabel pemetaan endpoint di prompt fitur; revisi jika ada perubahan di `api.spec.md`.
- **Output tidak buildable** → Minta AI lakukan self-check (lint/tsc) dan koreksi hingga lulus build.

---

## 8) FAQ Singkat

**Q: Bolehkah menambah file referensi lain?**
A: Boleh, selama **disebutkan eksplisit** di prompt dan tidak bertentangan dengan tiga dokumen utama.

**Q: Bolehkah AI browsing atau pakai sumber eksternal?**
A: Hanya jika diinstruksikan jelas dan sumbernya **wajib** dikutip; default-nya **tidak**.

**Q: Bagaimana jika ada konflik antar dokumen?**
A: Ikuti hierarki di AI_INTRUCTION §1.2 dan failsafe §1.3. Jika masih ragu, **minta konfirmasi**.

---

## 9) Contoh Alur Nyata (Users CRUD)

1. Duplikasi template → `prompt_fitur_users.md` dan isi placeholder.
2. Jalankan prompt "Kerjakan fitur Users ..." (lihat §4).
3. Tinjau output: halaman list, create, edit; service & hooks; test & MSW.
4. Jika API berubah, update `api.spec.md` → jalankan kembali sinkronisasi (§6).

> Dengan pola ini, Anda bisa menambah fitur berikutnya (Topics/Materials/Assignments) tanpa kehilangan konsistensi.

---

## 10) Ringkasan

- **AI_INTRUCTION.md** menjaga AI tetap **grounded & anti-halu**.
- **api.spec.md** adalah sumber kebenaran untuk endpoint.
- **prompt*fitur*\*.md** adalah kontrak kerja per fitur.
- Patuhi alur **continuous development** agar proyek tumbuh tanpa utang teknis.
