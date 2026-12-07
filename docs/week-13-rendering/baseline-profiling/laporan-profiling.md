
# Laporan Browser Profiling dan Perbandingan Strategi Rendering

## 1. Informasi Pengujian

| Komponen | Keterangan |
|---|---|
| Nama Proyek | TokoKampus Rendering Lab |
| Halaman yang diuji | Baseline CSR, ISR, SSG, SSR, Streaming |
| Framework | Next.js 14.2.15 |
| Mode Pengujian | Production |
| Browser | Google Chrome |
| Perangkat Lighthouse | Mobile |
| CPU Throttling | 4x slowdown |
| Network Throttling | Fast 4G |

## 2. Hasil Pengujian Lighthouse

Pengujian dilakukan menggunakan Chrome Lighthouse untuk mengetahui performa dan kesiapan SEO pada halaman dengan strategi rendering CSR dan ISR.

### 2.1 Perbandingan Skor Lighthouse

| Kategori | CSR | ISR |
|---|---:|---:|
| Performance | 92 | 100 |
| SEO | 100 | 100 |

### 2.2 Perbandingan Metrik Performa

| Metrik | CSR | ISR |
|---|---:|---:|
| First Contentful Paint (FCP) | 0,8 detik | 1,1 detik |
| Largest Contentful Paint (LCP) | 1,9 detik | 1,4 detik |
| Total Blocking Time (TBT) | 210 ms | 80 ms |
| Cumulative Layout Shift (CLS) | 0,122 | 0 |
| Speed Index | 1,5 detik | 1,3 detik |

Berdasarkan hasil pengujian, ISR memiliki nilai LCP, TBT, CLS, dan Speed Index yang lebih baik dibandingkan CSR. Namun, CSR memiliki nilai FCP yang lebih cepat.

### 2.3 Dokumentasi Lighthouse

**Gambar 1. Hasil Lighthouse Baseline CSR**

![Lighthouse CSR](lighthouse-baseline-csr.png)

**Gambar 2. Detail Metrik Lighthouse CSR**

![Metrik CSR](lighthouse-metrics-csr.png)

**Gambar 3. Hasil Lighthouse ISR**

![Lighthouse ISR](lighthouse-isr.png)

**Gambar 4. Detail Metrik Lighthouse ISR**

![Metrik ISR](lighthouse-metrics-isr.png)

## 3. Hasil Performance Profiling

Pengujian Performance Profiling dilakukan menggunakan Chrome DevTools dengan pengaturan CPU 4x slowdown dan Network Fast 4G.

Pengujian dilakukan dengan merekam aktivitas halaman ketika pengguna melakukan interaksi.

### 3.1 Perbandingan Hasil Performance Profiling

| Komponen | CSR | ISR |
|---|---:|---:|
| INP lokal | 316 ms | 32 ms |
| Scripting | 702 ms | 29 ms |
| System | 354 ms | 267 ms |
| Painting | 45 ms | 0 ms |
| Rendering | 39 ms | 1 ms |
| Main Thread Time | 743,5 ms | 290,1 ms |

Hasil pengujian menunjukkan bahwa ISR memiliki aktivitas pemrosesan yang lebih ringan dibandingkan CSR pada pengujian ini.

### 3.2 Dokumentasi Performance Flame Chart

**Gambar 5. Hasil Performance Flame Chart Baseline CSR**

![Performance CSR](performance-flamechart-csr.png)

**Gambar 6. Hasil Performance Flame Chart ISR**

![Performance ISR](performance-flamechart-isr.png)

## 4. Analisis Bottleneck

Berdasarkan hasil pengujian, terdapat beberapa hal yang perlu diperhatikan:

### 4.1 Pergeseran Tata Letak (Layout Shift)

Pada CSR, nilai CLS sebesar 0,122 menunjukkan masih terdapat pergeseran tata letak pada halaman. Salah satu penyebab yang terlihat adalah banner promo yang muncul terlambat sekitar 1,8 detik sehingga mendorong konten di bawahnya.

Sementara itu, ISR memiliki nilai CLS sebesar 0 sehingga tampilan halaman lebih stabil selama pengujian.

### 4.2 Aktivitas JavaScript pada Main Thread

Hasil Performance Profiling menunjukkan aktivitas scripting CSR sebesar 702 ms, sedangkan ISR sebesar 29 ms.

INP lokal CSR sebesar 316 ms dan ISR sebesar 32 ms. Hal ini menunjukkan bahwa pada pengujian ini, ISR memiliki respons interaksi yang lebih cepat dibandingkan CSR.

### 4.3 Perbandingan Aktivitas Pemrosesan

CSR memiliki Main Thread Time sebesar 743,5 ms, sedangkan ISR sebesar 290,1 ms.

Hasil ini menunjukkan bahwa aktivitas pemrosesan pada main thread ISR lebih ringan dibandingkan CSR berdasarkan hasil rekaman pengujian.

## 5. Kesimpulan

Berdasarkan hasil pengujian Lighthouse dan Performance Profiling, halaman dengan strategi rendering CSR memperoleh skor Performance sebesar 92 dan SEO sebesar 100. Sementara itu, halaman ISR memperoleh skor Performance sebesar 100 dan SEO sebesar 100.

Hasil pengujian menunjukkan bahwa ISR memiliki keunggulan pada nilai LCP, TBT, CLS, Speed Index, INP lokal, serta aktivitas pemrosesan dibandingkan CSR. Namun, CSR memiliki FCP yang lebih cepat.

Dengan demikian, strategi ISR menunjukkan hasil performa yang lebih baik pada sebagian besar metrik yang diuji. Hasil pengukuran ini dapat digunakan sebagai dasar untuk membandingkan strategi rendering lainnya pada proyek TokoKampus Rendering Lab.
