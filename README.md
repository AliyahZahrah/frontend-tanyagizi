# TanyaGizi

**Sistem Tanya Jawab Informasi Gizi Kesehatan Masyarakat Berbahasa Indonesia Berbasis *Retrieval-Augmented Generation* Menggunakan BGE-M3 dan Qwen3-8B**

Repositori ini berisi *source code* antarmuka web (*frontend*) TanyaGizi, yaitu bagian dari skripsi Program Studi Teknik Informatika, Fakultas Teknologi Informasi, Universitas Tarumanagara.

**Perancang:** Aliyah Zahrah (535220243)  
**Dosen pembimbing:** Bagus Mulyawan, S.Kom., M.M.

## Tautan

| Materi | Tautan |
|---|---|
| *Website* TanyaGizi | https://frontend-tanyagizi.vercel.app/ |
| *Source code backend* (Google Colab) | https://colab.research.google.com/drive/1A2LbnaoZ5zt27mlsGvb-3WjCtc48UAla |
| Dataset dalam format *markdown* | https://drive.google.com/drive/folders/1S2ZxIe2tVmgNw7VZb328ZPdZ--5q-XI5?usp=drive_link |
| *Source code* evaluasi (Google Colab) | https://colab.research.google.com/drive/1--JUrg5Q6OToEmuflH4jubnMGld7x9wI |
| *Source code* pengujian *whitebox* (Google Colab) | https://colab.research.google.com/drive/1sMHC_-MMTCCvgFyhPxEq5JGZhf3HxL7W |
| Desain antarmuka (Figma) | https://www.figma.com/design/AZZIuiXFG8xyL8HKFajpd3/TanyaGizi?node-id=0-1&t=xZqeBmqmZDGJdMpH-1 |
| Validasi dataset oleh ahli gizi | https://drive.google.com/file/d/185N76tsilx-ks7pT4PKzbrAYrfBg3QmO/view?usp=drive_link |
| Validasi sistem oleh ahli gizi | https://drive.google.com/file/d/1r194n5AeHeqfAjB2Csrb8P7Sm9KvyMb_/view?usp=drive_link |

## Buku Manual

- [Buku Manual Pengguna](docs/535220243_Buku%20Manual%20Pengguna.pdf): panduan penggunaan setiap halaman web.
- [Buku Manual Program](docs/535220243_Buku%20Manual%20Program.pdf): panduan menjalankan *backend*, mengakses web, dan memecahkan masalah.

## Deskripsi

TanyaGizi adalah *website* tanya jawab seputar gizi kesehatan masyarakat dalam bahasa Indonesia. Sistem ditujukan bagi masyarakat umum dari kelompok remaja, dewasa, dan lansia. Pertanyaan pengguna dicocokkan dengan dokumen gizi yang tersimpan, kemudian jawaban disusun oleh model bahasa **hanya dari isi dokumen yang ditemukan**. Setiap jawaban disertai sumber dokumen, persentase relevansi, dan waktu pemrosesan.

## Fitur

- **Dashboard**: beranda yang memperkenalkan sistem dan materi gizi berdasarkan kelompok usia.
- **Q&A**: tanya jawab gizi dengan contoh pertanyaan, sumber jawaban, dan tombol salin jawaban.
- **Information**: informasi gizi berdasarkan siklus hidup, mulai dari ibu hamil sampai lansia.
- **About**: identitas pengembang dan informasi skripsi.
- **Panduan & FAQ**: jendela bantuan pada halaman Q&A.
- Tema terang dan gelap serta tampilan responsif untuk *desktop*, *tablet*, dan *smartphone*.

## Arsitektur Singkat

Sistem terdiri atas tiga komponen.

| Komponen | Teknologi | Fungsi |
|---|---|---|
| *Knowledge base* | Dokumen *markdown*, BGE-M3, FAISS | Menyimpan *chunk* dokumen dan vektor *embedding* |
| *Backend* | Google Colab, FastAPI, ngrok, Qwen3-8B | *Retrieval*, pembuatan jawaban, dan penyajian API |
| *Frontend* | React, Vite, Tailwind CSS, Vercel | Antarmuka dan pengiriman pertanyaan ke *backend* |

Parameter utama sistem:

| Parameter | Nilai |
|---|---|
| Ukuran *chunk* dan *overlap* | 400 token dan 80 token |
| Jumlah dokumen dan *chunk* | 105 dokumen dan 20.189 *chunk* |
| *Embedding* | BAAI/bge-m3 (1024 dimensi) |
| Indeks vektor | FAISS `IndexFlatIP` (*cosine similarity*) |
| `TOP_K` dan `THRESHOLD` | 5 dan 0,5 |
| Model bahasa | Qwen/Qwen3-8B, kuantisasi 4-*bit* (NF4), *greedy decoding* |

## Hasil Pengujian

| Pengujian | Hasil |
|---|---|
| *Retrieval* | *Hit Rate@5* 0,98 (*chunk*) dan 1,00 (dokumen), MRR@5 0,8717 |
| Kualitas jawaban | *Precision* 0,9277, *Recall* 0,8526, F1 0,8737, ROUGE-L 0,8549 |
| RAGAS | *Faithfulness* 0,9835 dan *Answer Relevancy* 0,7308 |
| Latensi | Rata-rata 17,74 detik |
| *Blackbox* | 12 dari 12 skenario valid, termasuk 7 pertanyaan di luar cakupan |
| *Whitebox* | 22 *test case* lulus dengan *coverage* 99% |
| Validasi ahli gizi | Skor 3,94 (kategori Sesuai) |
| Kuesioner pengguna | 35 responden dengan rata-rata 4,67 |

## Instalasi dan Menjalankan *Frontend*

**Prasyarat:** Node.js dan npm.

1. *Clone* repositori.
   ```bash
   git clone https://github.com/AliyahZahrah/frontend-tanyagizi.git
   cd frontend-tanyagizi
   ```
2. Pasang *dependency*.
   ```bash
   npm install
   ```
3. Jalankan *server* pengembangan.
   ```bash
   npm run dev
   ```
   Aplikasi dapat dibuka pada `http://localhost:3000`.

Perintah lain:

| Perintah | Fungsi |
|---|---|
| `npm run build` | Membuat versi produksi pada folder `dist` |
| `npm run preview` | Mencoba hasil *build* secara lokal |
| `npm run lint` | Memeriksa tipe dengan TypeScript |

### Konfigurasi Alamat *Backend*

Alamat *backend* dibaca dari variabel `VITE_API_URL`. Jika variabel tidak diisi, permintaan dikirim ke `/api` dan diteruskan (*proxy*) ke alamat *backend* yang ditetapkan pada `server.proxy` di `vite.config.ts`. Pada pengembangan lokal, pengaturan `server.proxy` sudah cukup sehingga variabel ini tidak perlu diisi.

> Fitur tanya jawab hanya berfungsi jika *backend* sedang aktif. Tanpa *backend*, halaman Dashboard, Information, dan About tetap dapat dibuka.

## Menjalankan *Backend*

*Backend* dijalankan pada Google Colab menggunakan *notebook* pada bagian Tautan. Langkah ringkasnya:

1. Pilih *runtime* **T4 GPU**.
2. Jalankan *cell* secara berurutan untuk memasang *library*, mengunggah `dataset.zip`, membuat *chunk* dan *embedding*, membangun indeks FAISS, lalu memuat Qwen3-8B.
3. Isi `HF_TOKEN` (Hugging Face), `NGROK_AUTHTOKEN`, dan `NGROK_DOMAIN` dengan milik sendiri, lalu jalankan *Cell* 13 sampai muncul pesan **SERVER BERJALAN**.

Langkah lengkap dan pemecahan masalah tersedia pada [Buku Manual Program](docs/535220243_Buku%20Manual%20Program.pdf).

### Endpoint API

| Metode | *Endpoint* | Fungsi |
|---|---|---|
| GET | `/` | Status layanan, model, dan jumlah *chunk* |
| GET | `/health` | Pemeriksaan kesiapan *server* |
| POST | `/query` | Jawaban sinkron untuk uji manual |
| POST | `/jobs` | Membuat *job* pertanyaan dan mengembalikan `job_id` |
| GET | `/jobs/{job_id}` | Status *job* dan hasilnya |

## Catatan Penting

- **Token Hugging Face dan *authtoken* ngrok bersifat rahasia.** Kedua nilai tidak boleh dibagikan atau diunggah ke repositori publik.
- Tunnel ngrok hanya aktif selama sesi Colab berjalan.
- Jawaban sistem bersifat informatif dan **tidak menggantikan** diagnosis atau konsultasi dengan tenaga kesehatan.

## Lisensi dan Penggunaan

Repositori ini dibuat untuk keperluan akademik sebagai bagian dari skripsi.