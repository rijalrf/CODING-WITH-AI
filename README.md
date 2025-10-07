# Alur Kerja Pengembangan Full-Stack dengan Gemini AI

Selamat datang di kerangka kerja prompt untuk pengembangan aplikasi full-stack! Koleksi template `.md` ini dirancang untuk memaksimalkan efisiensi dan konsistensi saat membangun aplikasi Frontend dan Backend menggunakan **Gemini AI di Visual Studio Code**.

Tujuan utamanya adalah mengubah cara kita berinteraksi dengan AI, dari sekadar tanya-jawab menjadi sebuah proses rekayasa perangkat lunak yang terstruktur.

---

## Konsep Utama 💡

Alur kerja ini didasarkan pada **pemisahan konteks** instruksi untuk AI:

1.  **`GEMINI.md` (Instruksi Permanen)**:

    - Bertindak sebagai "DNA" atau fondasi untuk sebuah proyek (baik FE maupun BE).
    - Berisi semua aturan dasar: tumpukan teknologi, arsitektur, standar kualitas kode, dan aturan desain API.
    - File ini ditempatkan di _root_ proyek dan **dibaca secara otomatis** oleh Gemini di setiap sesi chat, memastikan konsistensi jangka panjang.

2.  **`prompt_fitur_*.md` (Instruksi Tugas Spesifik)**:
    - Bertindak sebagai "tiket tugas" atau _brief_ teknis untuk satu fitur spesifik.
    - Berisi rincian implementasi yang mendetail, seperti halaman UI yang harus dibuat atau endpoint API yang harus dirancang.
    - File ini bersifat sementara dan hanya direferensikan saat mengerjakan tugas tersebut.

## 🚀 Cara Menggunakan

Berikut adalah alur kerja langkah demi langkah untuk proyek baru.

### ### Frontend (FE) Workflow

1.  **Setup Proyek (Sekali per Proyek)**:

    - Salin file `fe-prompts/GEMINI.md` ke direktori _root_ proyek frontend Anda.
    - Buka file tersebut dan **isi semua placeholder `[...]`** sesuai dengan tumpukan teknologi dan arsitektur frontend Anda.

2.  **Membuat Fitur Baru (Proses Berulang)**:

    - Salin file `fe-prompts/prompt_fitur_fe.md` ke dalam proyek Anda (beri nama deskriptif, misal: `prompt_halaman_login.md`).
    - Buka file tersebut dan **jelaskan secara detail** halaman atau komponen yang ingin dibuat, termasuk referensi desain dan logika interaksinya.

3.  **Eksekusi di VS Code Gemini**:
    - Buka panel chat Gemini dan tulis perintah yang merujuk ke file fitur Anda:
    ```bash
    Buat Halaman Login sesuai instruksi di @workspace /prompt_halaman_login.md
    ```

### ### Backend (BE) Workflow

1.  **Setup Proyek (Sekali per Proyek)**:

    - Salin file `be-prompts/GEMINI.md` ke direktori _root_ proyek backend Anda.
    - Buka file tersebut dan **konfigurasikan placeholder `[...]`** sesuai dengan framework, database, dan arsitektur backend Anda.

2.  **Membuat Fitur Baru (Proses Berulang)**:

    - Salin file `be-prompts/prompt_fitur_be.md` ke dalam proyek Anda (beri nama deskriptif, misal: `prompt_endpoint_auth.md`).
    - Buka file tersebut dan **definisikan setiap endpoint** yang dibutuhkan, termasuk method, URL, DTO (request body), dan logika bisnisnya.

3.  **Eksekusi di VS Code Gemini**:
    - Buka panel chat Gemini dan berikan perintah spesifik:
    ```bash
    Buat endpoint autentikasi sesuai @workspace /prompt_endpoint_auth.md
    ```

---

## ✅ Praktik Terbaik

- **Detail adalah Kunci**: Semakin spesifik Anda dalam `prompt_fitur`, semakin akurat kode yang dihasilkan.
- **Satu Tugas per Prompt**: Fokuskan setiap file prompt fitur pada satu lingkup pekerjaan yang koheren (misal: CRUD untuk satu entitas).
- **Review dan Iterasi**: Selalu tinjau kode yang dihasilkan. Gunakan chat untuk meminta perbaikan atau penyesuaian lebih lanjut. AI adalah asisten Anda, bukan pengganti Anda.

Dengan mengikuti alur kerja ini, Anda dapat membangun aplikasi full-stack dengan lebih
