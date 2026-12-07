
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
| Interaksi lokal (bukan INP resmi) | 316 ms | 32 ms |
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

## 4. Hasil Pengujian Network (TTFB)

Pengujian Network dilakukan menggunakan Chrome DevTools pada tab Network dengan mengaktifkan Disable Cache. Pengujian ini bertujuan membandingkan waktu respons awal server (Time to First Byte/TTFB) pada beberapa strategi rendering.

### 4.1 Perbandingan TTFB

| Halaman / Rute | Strategi Rendering | Waiting for Server Response (TTFB) |
|---|---|---:|
| `/baseline-csr` | CSR | 192,03 ms |
| `/isr` | ISR | 196,11 ms |
| `/ssg` | SSG | 189,49 ms |
| `/ssr` | SSR | 960,58 ms |

Hasil pengujian menunjukkan bahwa halaman SSG memiliki TTFB paling rendah, yaitu 189,49 ms. CSR dan ISR memiliki waktu respons awal yang relatif berdekatan. Sementara itu, SSR memiliki TTFB paling tinggi, yaitu 960,58 ms karena halaman diproses di server pada setiap permintaan.

### 4.2 Dokumentasi Network Timing

**Gambar 7. Network Timing SSG**

![Network Timing SSG](ssg-network-timing.png)

**Gambar 8. Network Timing ISR**

![Network Timing ISR](isr-network-timing.png)

**Gambar 9. Network Timing SSR**

![Network Timing SSR](ssr-network-timing.png)

## 5. Analisis Bottleneck

Berdasarkan hasil pengujian, terdapat beberapa hal yang perlu diperhatikan.

### 5.1 Pergeseran Tata Letak (Layout Shift)

Pada CSR, nilai CLS sebesar 0,122 menunjukkan masih terdapat pergeseran tata letak pada halaman. Salah satu penyebab yang terlihat adalah banner promo yang muncul terlambat sekitar 1,8 detik sehingga mendorong konten di bawahnya.

Sementara itu, ISR memiliki nilai CLS sebesar 0 sehingga tampilan halaman lebih stabil selama pengujian.

### 5.2 Aktivitas JavaScript pada Main Thread

Hasil Performance Profiling menunjukkan aktivitas scripting CSR sebesar 702 ms, sedangkan ISR sebesar 29 ms.

Interaksi lokal CSR sebesar 316 ms dan ISR sebesar 32 ms. Hal ini menunjukkan bahwa pada pengujian ini, ISR memiliki respons interaksi yang lebih cepat dibandingkan CSR. Nilai tersebut merupakan pengamatan lokal dan bukan pengukuran INP resmi.

### 5.3 Perbandingan Aktivitas Pemrosesan

CSR memiliki Main Thread Time sebesar 743,5 ms, sedangkan ISR sebesar 290,1 ms.

Hasil ini menunjukkan bahwa aktivitas pemrosesan pada main thread ISR lebih ringan dibandingkan CSR berdasarkan hasil rekaman pengujian.

## 6. Kesimpulan

Berdasarkan hasil pengujian Lighthouse dan Performance Profiling, halaman dengan strategi rendering CSR memperoleh skor Performance sebesar 92 dan SEO sebesar 100. Sementara itu, halaman ISR memperoleh skor Performance sebesar 100 dan SEO sebesar 100.

Hasil pengujian menunjukkan bahwa ISR memiliki keunggulan pada nilai LCP, TBT, CLS, Speed Index, interaksi lokal, serta aktivitas pemrosesan dibandingkan CSR. Namun, CSR memiliki FCP yang lebih cepat.

Pada pengujian Network, SSG memiliki TTFB sebesar 189,49 ms, CSR sebesar 192,03 ms, ISR sebesar 196,11 ms, dan SSR sebesar 960,58 ms. Hasil ini menunjukkan bahwa SSR memiliki waktu respons awal paling tinggi pada pengujian proyek.

Dengan demikian, strategi rendering ISR menunjukkan hasil performa yang lebih baik pada sebagian besar metrik yang diuji dibandingkan CSR. Hasil pengukuran ini dapat digunakan sebagai dasar untuk membandingkan strategi rendering lainnya pada proyek TokoKampus Rendering Lab.
