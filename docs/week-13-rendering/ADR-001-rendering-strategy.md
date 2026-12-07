
# ADR-001: Pemilihan Strategi Rendering Modern

- **Tanggal:** 2026-12-07
- **Penyusun:** A. Hasriayu – 60900124070
- **Proyek / Repositori:** tokokampus-rendering-lab – https://github.com/andihasriayu/tokokampus-rendering-lab

## 1. Context (Konteks & Permasalahan)

Proyek tokokampus-rendering-lab merupakan aplikasi web berbasis Next.js App Router yang digunakan untuk mempelajari dan membandingkan strategi rendering modern, yaitu Client-Side Rendering (CSR), Server-Side Rendering (SSR), Static Site Generation (SSG), dan Incremental Static Regeneration (ISR). Setiap strategi memiliki karakteristik berbeda dalam hal kecepatan pemuatan halaman, interaktivitas, SEO, dan kesegaran data.

### Ringkasan Kebutuhan Aplikasi

- **Jenis Aplikasi:** Aplikasi web simulasi toko online untuk pengujian strategi rendering.
- **Kebutuhan SEO:** Sedang hingga tinggi, terutama pada halaman publik seperti katalog dan informasi produk agar dapat ditemukan melalui mesin pencari.
- **Karakteristik Data:** Data produk dan stok dapat berubah, sedangkan beberapa konten dapat disimpan secara statis. Interaksi pengguna seperti keranjang membutuhkan respons langsung.

### Temuan Baseline Profiling (Kondisi Awal)

Pengujian awal dilakukan pada halaman `/baseline-csr` dan `/isr` menggunakan Lighthouse serta Chrome DevTools.

| Halaman / Rute | Strategi Awal | LCP (detik) | Interaksi lokal (ms) | CLS | Hambatan Utama |
|---|---|---:|---:|---:|---|
| `/baseline-csr` | CSR | 1,9 | 316* | 0,122 | Aktivitas JavaScript pada main thread cukup tinggi dan kemunculan banner terlambat menyebabkan pergeseran tata letak. |
| `/isr` | ISR | 1,4 | 32* | 0 | Hasil interaksi lebih ringan, tetapi pembaruan data bergantung pada waktu revalidasi. |

*Nilai interaksi merupakan pengamatan lokal dari profiling, bukan INP resmi.*

Hasil Lighthouse menunjukkan Performance CSR sebesar 92 dengan TBT 210 ms, sedangkan ISR memperoleh Performance 100 dengan TBT 80 ms.

Hasil pengujian Network menunjukkan TTFB CSR sebesar 192,03 ms, ISR 196,11 ms, SSG 189,49 ms, dan SSR 960,58 ms. Pada halaman SSR, waktu respons awal lebih tinggi karena proses rendering dilakukan di server.

Referensi hasil pengujian terdapat pada folder `./baseline-profiling/`.

## 2. Decision (Keputusan Arsitektur)

Kami memutuskan menggunakan pendekatan hybrid rendering, yaitu memilih strategi rendering berdasarkan karakteristik dan kebutuhan setiap halaman.

| Halaman / Rute | Strategi Terpilih | Teknik Pendukung |
|---|---|---|
| `/` | SSG | HTML statis dan caching agar halaman dapat dimuat dengan cepat. |
| `/ssg` | SSG | Static generation dan caching untuk menyajikan halaman statis. |
| `/isr` | ISR | Caching dan revalidasi setiap 30 detik sesuai konfigurasi proyek. |
| `/ssr` | SSR | Server-side rendering agar data dapat diperbarui setiap permintaan. |
| `/streaming` | SSR + Streaming | React Suspense untuk menampilkan konten utama lebih dahulu dan ulasan secara bertahap. |
| `/baseline-csr` | CSR | Client-side rendering dan pengambilan data melalui API di browser. |

## 3. Justification (Justifikasi Metrik & Arsitektur)

1. **Halaman `/` dan `/ssg` menggunakan SSG.**
   - **Alasan Performa:** HTML sudah tersedia sejak proses build sehingga halaman dapat disajikan dengan cepat tanpa rendering ulang pada setiap permintaan.
   - **Alasan Bisnis/SEO:** Cocok untuk halaman publik yang kontennya relatif jarang berubah dan perlu ditemukan mesin pencari.

2. **Halaman `/isr` menggunakan ISR.**
   - **Alasan Performa:** Hasil pengujian menunjukkan LCP 1,4 detik dan CLS 0, lebih baik dibandingkan baseline CSR.
   - **Alasan Bisnis/SEO:** Halaman dapat disajikan melalui cache dan diperbarui secara berkala tanpa membangun ulang seluruh aplikasi.

3. **Halaman `/ssr` menggunakan SSR.**
   - **Alasan Performa:** Data dapat diperbarui setiap permintaan sehingga sesuai untuk informasi yang sering berubah.
   - **Alasan Bisnis/SEO:** HTML dibuat di server sehingga konten dapat tersedia bagi mesin pencari.

4. **Halaman `/streaming` menggunakan SSR dengan Streaming.**
   - **Alasan Performa:** Konten utama dapat ditampilkan lebih dahulu, sedangkan bagian ulasan dimuat secara bertahap.
   - **Alasan Bisnis/SEO:** Pengguna dapat melihat informasi utama tanpa harus menunggu seluruh bagian halaman selesai dimuat.

5. **Halaman `/baseline-csr` menggunakan CSR.**
   - **Alasan Performa:** Strategi ini mendukung interaksi melalui browser, tetapi hasil profiling menunjukkan aktivitas JavaScript yang tinggi dan CLS 0,122.
   - **Alasan Bisnis/SEO:** Cocok untuk bagian aplikasi yang membutuhkan interaksi pengguna, seperti keranjang belanja.

## 4. Consequences (Konsekuensi & Mitigasi)

### Dampak Positif

- Halaman statis dapat dimuat lebih cepat karena HTML sudah tersedia sejak proses build.
- ISR membantu menjaga keseimbangan antara kecepatan pemuatan halaman dan pembaruan data.
- SSR mendukung halaman yang membutuhkan data terbaru pada setiap permintaan.
- Streaming memungkinkan konten utama tampil lebih dahulu tanpa menunggu seluruh komponen selesai dimuat.
- CSR tetap dapat digunakan untuk fitur yang membutuhkan interaksi pengguna.

### Dampak Negatif (Trade-off) & Rencana Mitigasi

- **Risiko 1:** Data pada halaman ISR dapat sementara menampilkan versi lama sebelum proses revalidasi selesai.
  - **Mitigasi:** Mengatur waktu revalidasi sesuai kebutuhan pembaruan data dan menggunakan revalidasi sesuai kebutuhan ketika data berubah.

- **Risiko 2:** SSR membutuhkan sumber daya server lebih besar dan dapat meningkatkan waktu respons awal.
  - **Mitigasi:** Menggunakan SSR hanya pada halaman yang benar-benar membutuhkan data terbaru dan memanfaatkan caching jika memungkinkan.

- **Risiko 3:** CSR dapat mengalami keterlambatan tampilan konten dan pergeseran tata letak.
  - **Mitigasi:** Mengoptimalkan JavaScript, melakukan code splitting, serta menyediakan ruang untuk elemen yang muncul secara dinamis.

## 5. Referensi & Lampiran

- Matriks Perbandingan: `./matriks-perbandingan.md`
- Hasil Baseline Profiling: `./baseline-profiling/`
- Dokumentasi Next.js: https://nextjs.org/docs/14/app/building-your-application/rendering
- Web Vitals: https://web.dev/articles/vitals
