# RAG Parameter Exploration

## Informasi Eksperimen

**Nama PDF:**

`modul_arsitektur_microservices.pdf`

**Jumlah halaman PDF:**

5 halaman berbasis teks. `PyMuPDF` membaca seluruh 5 halaman tanpa kendala.

**Isi / topik PDF secara singkat:**

Dokumen ini adalah modul kuliah pengantar Arsitektur Microservices dan Manajemen Data Terdistribusi:

- Halaman 1 menguraikan perpindahan dari arsitektur monolitik ke microservices, empat karakteristik utamanya (independent deployment, bounded context, decentralized data management, fault isolation), serta pola migrasi Strangler Fig.
- Halaman 2 membahas komunikasi sinkron (REST dan gRPC) dibandingkan asinkron (Kafka dan RabbitMQ), fungsi API Gateway, serta pola Circuit Breaker dengan tiga status (Closed, Open, Half-Open) beserta ambang batas lebih dari 50% kegagalan dalam jendela 30 detik (minimal 20 request), masa cooldown 60 detik, dan 3 request probe.
- Halaman 3 menjelaskan pengelolaan data terdistribusi melalui Database-per-Service, pola Saga (Choreography dan Orchestration), Eventual Consistency, dan CQRS.
- Halaman 4 membahas tiga pilar observabilitas (Structured Logging, Metrics, Distributed Tracing dengan Trace ID dan Span ID), strategi deployment (Rolling Update, Blue-Green, Canary Release), serta metrik SLI, SLO, dan SLA.
- Halaman 5 menutup pembahasan dengan keamanan microservices (Zero Trust, OAuth 2.0, OIDC, JWT, mTLS pada Service Mesh) serta pertimbangan kapan Modular Monolith lebih masuk akal daripada microservices.

------------------------------------------------------

# Pertanyaan Pengujian

## Pertanyaan 1

> Bagaimana cara kerja pola Circuit Breaker dalam menangani kegagalan antar layanan, termasuk tiga status dan parameter ambang batas yang digunakan?

## Pertanyaan 2

> Bagaimana strategi menjaga konsistensi data antar layanan pada arsitektur microservices, dan apa peran tiga pilar observabilitas untuk memantau sistem tersebut?

------------------------------------------------------

# Baseline Configuration

Saya mencatat konfigurasi awal repository sebelum memulai eksperimen. Setelah ingestion awal `modul_arsitektur_microservices.pdf`, Qdrant menyimpan `41` chunk.

```text
Temperature: 0.2
TOP_K: 4
Chunk Size: 100
Chunk Overlap: 20
Embedding Model: sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
LLM Model: openai/gpt-oss-120b
```

------------------------------------------------------

# Experiment 1 - Temperature

Pada eksperimen ini saya mempertahankan `TOP_K = 4`, `CHUNK_SIZE = 100`, dan `CHUNK_OVERLAP = 20` (`chunks_stored = 41`), lalu hanya mengubah nilai `temperature` di `llm.py`.

Ketiga percobaan menghasilkan daftar source dan similarity score yang sama persis:

- Pertanyaan 1: `modul_arsitektur_microservices.pdf`, halaman 2 (score `0.8376`), halaman 4 (score `0.5311`), halaman 3 (score `0.4991`).
- Pertanyaan 2: `modul_arsitektur_microservices.pdf`, halaman 5 (score `0.7585`), halaman 4 (score `0.7478`), halaman 3 (score `0.7298`), halaman 1 (score `0.7086`).

*Catatan: seluruh bagian Actual Output di bawah merupakan kutipan verbatim hasil respons endpoint `/ask` tanpa penyuntingan teks.*

## Temperature = 0.0

### Actual Output

Pertanyaan 1:

> Pola **Circuit Breaker** berfungsi seperti sekering listrik: ia memutuskan pemanggilan ke layanan yang mengalami masalah secara otomatis sehingga kegagalan satu layanan tidak menyebar ke layanan-layanan lain.
>
> **Tiga status operasional utama**
>
> 1. **Closed (Tertutup)** – kondisi normal; semua permintaan diteruskan ke layanan tujuan sambil mencatat rasio kegagalan dan timeout.
> 2. **Open (Terbuka)** – ketika ambang batas kegagalan tercapai, sirkuit “terbuka” dan semua permintaan selanjutnya langsung ditolak (atau diarahkan ke fallback) tanpa menghubungi layanan yang bermasalah.
> 3. **Half-Open (Setengah Terbuka)** – setelah periode “cool-down” pada status Open, sirkuit membuka kembali sejumlah kecil permintaan uji coba; bila semua uji coba berhasil, sirkuit kembali ke status Closed, tetapi bila ada satu kegagalan, sirkuit kembali ke Open.
>
> *Sumber: modul_arsitektur_microservices.pdf, halaman 2.*
>
> **Parameter ambang batas** (misalnya persentase kegagalan, jumlah request gagal, atau waktu timeout) tidak dijelaskan dalam dokumen yang di-upload, sehingga detailnya tidak dapat disampaikan.

Pertanyaan 2:

> **Strategi menjaga konsistensi data antar layanan**
>
> - **Database-per-Service**: Setiap microservice memiliki basis data privat yang tidak boleh di-query secara langsung oleh layanan lain. Akses data antar layanan dilakukan hanya melalui **API** atau **event** resmi yang disediakan oleh layanan pemilik data. Dengan cara ini layanan tidak saling menulis ke database yang sama, sehingga konsistensi dikelola pada level aplikasi (misalnya melalui pola saga atau event-driven) dan risiko konflik data berkurang【Source: modul_arsitektur_microservices.pdf | Page: 3】.
>
> **Peran tiga pilar observabilitas**
>
> - Pada sistem terdistribusi, satu permintaan dapat melintasi banyak layanan, sehingga menemukan akar masalah menjadi sulit. Oleh karena itu arsitektur microservices harus menerapkan **tiga pilar observabilitas yang saling melengkapi**—biasanya meliputi **log**, **metrik**, dan **tracing**—untuk memberikan gambaran lengkap tentang perilaku layanan, performa, dan alur permintaan. Pilar-pilar ini memungkinkan tim memantau kesehatan layanan, mendeteksi anomali, dan melakukan analisis akar penyebab secara efektif【Source: modul_arsitektur_microservices.pdf | Page: 4】.

### Observation

- Jawaban keluar singkat, kaku, dan ketat mengikuti potongan konteks yang masuk ke prompt.
- Pada Pertanyaan 1, potongan teks berisi angka ambang batas (`> 50%`, 30 detik, 60 detik) berada di chunk lanjutan yang tidak masuk top-4. Model langsung menyatakan angka ambang batas tidak terdapat pada dokumen yang diterima, tanpa menebak angka.
- Format sitasi merujuk langsung ke nama file dan nomor halaman.

------------------------------------------------------

## Temperature = 0.2

### Actual Output

Pertanyaan 1:

> **Cara kerja pola Circuit Breaker**
>
> 1. **Pemantauan** – Setiap pemanggilan layanan dicatat rasio kegagalan dan waktu timeout.
> 2. **Trip ke status Open** – Jika rasio kegagalan (atau jumlah timeout) melewati ambang batas yang telah ditentukan, circuit “terbuka” (Open) dan semua permintaan selanjutnya langsung ditolak, sehingga layanan yang bermasalah tidak dibebani lagi.
> 3. **Cooldown & status Half-Open** – Setelah periode cooldown, circuit beralih ke **Half-Open** dan mengirimkan sejumlah request uji coba (misalnya 3 request).
> 4. **Kembali ke Closed** – Jika **semua** request uji coba berhasil, circuit kembali ke **Closed** (normal) dan lalu lintas dipulihkan.
> 5. **Kembali ke Open** – Jika **satu saja** request uji coba gagal, circuit kembali ke **Open** untuk siklus cooldown berikutnya.
>
> **Tiga status operasional utama**
> - **Closed** – Semua permintaan diteruskan, sambil mencatat rasio kegagalan/timeout.
> - **Open** – Pemanggilan diblokir karena ambang batas kegagalan tercapai.
> - **Half-Open** – Menguji kembali layanan dengan sejumlah request terbatas (biasanya 3) sebelum memutuskan kembali ke Closed atau tetap Open.
>
> **Parameter ambang batas yang dipakai**
> - **Rasio kegagalan** (failure-rate) dan/atau **timeout** yang dipantau selama status Closed.
> - **Jumlah request uji coba** pada status Half-Open (contoh: 3 request).
> - **Kondisi sukses** pada uji coba: semua request harus berhasil agar circuit kembali ke Closed; satu kegagalan saja membuatnya kembali ke Open.
>
> *Referensi: modul_arsitektur_microservices.pdf, halaman 2.*

Pertanyaan 2:

> **Strategi menjaga konsistensi data antar layanan**
>
> - Pada microservices diterapkan pola **Database-per-Service**: tiap layanan memiliki basis data privat yang tidak boleh di-query secara langsung oleh layanan lain [modul_arsitektur_microservices.pdf, hal 3].
> - Interaksi data antar layanan dilakukan **hanya melalui API resmi atau melalui event** yang dipublikasikan oleh layanan pemilik data [hal 3]. Dengan cara ini setiap layanan tetap menjadi pemilik tunggal data (single source of truth) dan konsistensi dijaga melalui kontrak API atau mekanisme event-driven (misalnya eventual consistency).
>
> **Peran tiga pilar observabilitas**
>
> - Pada sistem terdistribusi microservices, satu permintaan dapat melintasi banyak layanan, sehingga menemukan akar masalah menjadi sulit. Oleh karena itu sistem **harus menerapkan tiga pilar observabilitas yang saling melengkapi** untuk memberikan visibilitas penuh [modul_arsitektur_microservices.pdf, hal 4].
> - Ketiga pilar tersebut (meskipun tidak dirinci dalam dokumen) berfungsi untuk **memantau, mengukur, dan menelusuri** alur permintaan antar layanan, sehingga tim dapat mendeteksi inkonsistensi data, latensi, atau kegagalan layanan secara cepat.
>
> *Jawaban di atas didasarkan pada informasi yang terdapat pada halaman 3 dan 4 modul.*

### Observation

- Susunan jawaban lebih mudah dibaca daripada `0.0` karena model memisahkan alur kerja bernomor, ringkasan status, dan daftar parameter yang tertangkap.
- Pada Pertanyaan 1, detail `3 request` untuk fase Half-Open yang memang ada pada salah satu chunk ikut dimunculkan. Pada Pertanyaan 2, model tetap menuliskan catatan bahwa rincian nama ketiga pilar tidak muncul di potongan teks yang diterima.
- Tidak ada informasi yang bertentangan dengan isi PDF.

------------------------------------------------------

## Temperature = 0.8

### Actual Output

Pertanyaan 1:

> Pola **Circuit Breaker** berfungsi seperti sekering listrik: ia memantau setiap pemanggilan ke layanan lain dan secara otomatis memutuskan alur bila layanan tersebut menunjukkan kegagalan.
>
> - **Closed (Tertutup)** – kondisi normal; semua request diteruskan ke layanan tujuan sambil mencatat **rasio kegagalan** dan **timeout**.
> - **Open (Terbuka)** – ketika ambang kegagalan tercapai, circuit “terbuka” sehingga semua request selanjutnya **ditolak** (biasanya langsung mengembalikan error) selama periode *cool-down*.
> - **Half-Open (Setengah Terbuka)** – setelah periode cooldown berakhir, circuit mengizinkan sejumlah request percobaan. Jika **semua request percobaan berhasil**, circuit kembali ke **Closed**; bila **satu saja gagal**, circuit kembali ke **Open** untuk siklus berikutnya.
>
> Parameter ambang batas yang biasanya dipakai (misalnya jumlah request, persentase kegagalan, atau durasi timeout) **tidak disebutkan secara eksplisit** dalam dokumen yang di-upload.
>
> **Sumber:** modul_arsitektur_microservices.pdf, halaman 2.

Pertanyaan 2:

> **Strategi menjaga konsistensi data antar layanan**
>
> - **Database-per-Service**: Setiap microservice memiliki basis data privat yang tidak boleh di-query langsung oleh layanan lain. Akses data antar layanan dilakukan **hanya melalui API atau melalui event resmi** yang dipublikasikan oleh layanan pemilik data. Hal ini menghindari ketergantungan langsung pada skema data layanan lain dan memaksa tim untuk mengatur konsistensi (misalnya melalui pola *eventual consistency* atau transaksi sagas) pada level aplikasi.
>   *Sumber: modul_arsitektur_microservices.pdf, hal 3.*
>
> **Peran tiga pilar observabilitas**
>
> - Pada sistem terdistribusi, satu permintaan pengguna dapat melintasi banyak layanan (5-15 layanan). Karena itu **tiga pilar observabilitas** (meskipun tidak dirinci dalam cuplikan, biasanya meliputi *tracing, metrics, dan logging*) harus diterapkan secara bersamaan untuk:
>   1. **Mendeteksi masalah** secara cepat (mis. lonjakan latensi, error rate).
>   2. **Menelusuri alur permintaan** lintas layanan sehingga akar masalah dapat diidentifikasi (root-cause analysis).
>   3. **Memberikan visibilitas penuh** terhadap perilaku layanan sehingga tim dapat memantau kesehatan dan konsistensi data secara real-time.
>   *Sumber: modul_arsitektur_microservices.pdf, hal 4.*
>
> Singkatnya, konsistensi data dijaga dengan pola **Database-per-Service + komunikasi via API/event**, sementara tiga pilar observabilitas menyediakan **log, metrik, dan tracing** yang saling melengkapi untuk memantau dan men-debug sistem microservices yang kompleks.

### Observation

- Pilihan kata dan struktur paragraf berubah lebih bebas dibandingkan `0.0` dan `0.2`.
- Pada Pertanyaan 2, output memanjang dengan daftar tiga poin tambahan serta paragraf penutup yang dimulai dengan kata "Singkatnya". Model mulai menambahkan penjelasan umum di luar potongan konteks yang masuk (misalnya deteksi lonjakan latensi, error rate, dan debugging real-time).
- Sumber halaman dan nilai similarity score tetap identik dengan dua percobaan sebelumnya.

------------------------------------------------------

## Kesimpulan Experiment Temperature

Apa perubahan yang paling terlihat?

Perubahan hanya terjadi pada pilihan diksi, struktur kalimat, dan panjang elaborasi jawaban. Hasil retrieval (daftar halaman sumber dan similarity score) tetap sama persis pada `0.0`, `0.2`, dan `0.8`. Pada `0.0` kalimat cenderung kaku dan sangat hemat, pada `0.2` susunannya rapi dan masih ketat pada konteks, sedangkan pada `0.8` jawaban melebar dengan tambahan pengetahuan umum di luar chunk yang terambil.

Menurut kalian nilai mana yang paling cocok untuk aplikasi RAG ini?

`temperature = 0.2`.

Kenapa?

Untuk tanya jawab berbasis dokumen faktual, `0.2` menahan model agar tidak banyak menambah informasi di luar konteks sambil tetap menghasilkan kalimat yang enak dibaca. Nilai `0.8` terlalu mudah melebar, sedangkan `0.0` hanya saya perlukan jika output harus identik di setiap pemanggilan ulang.

------------------------------------------------------

# Experiment 2 - TOP_K

Pada eksperimen ini saya mengembalikan `temperature = 0.2` dengan `CHUNK_SIZE = 100` dan `CHUNK_OVERLAP = 20` (`chunks_stored = 41`), lalu hanya mengubah `TOP_K` di `config.py`.

## TOP_K = 1

### Actual Output

Pertanyaan 1:

> Jawaban tidak ditemukan dalam dokumen yang diunggah.

Pertanyaan 2:

> Jawaban tidak ditemukan dalam dokumen yang diunggah.

### Sources / Similarity Score

- Pertanyaan 1: `modul_arsitektur_microservices.pdf`, halaman 2 (score `0.8376`).
- Pertanyaan 2: `modul_arsitektur_microservices.pdf`, halaman 5 (score `0.7585`).

### Observation

- Kedua pertanyaan gagal dijawab sama sekali walaupun jawabannya ada di dalam PDF.
- Pada Pertanyaan 1, Qdrant hanya mengembalikan satu chunk berukuran 100 token dari halaman 2. Chunk tunggal itu baru memuat pengantar Circuit Breaker dan belum memuat rincian tiga status beserta ambang batasnya, sehingga model membalas bahwa jawaban tidak ditemukan.
- Pada Pertanyaan 2, satu-satunya chunk yang terambil justru berasal dari halaman 5 yang hanya menyinggung tantangan microservices secara umum. Isi utama mengenai konsistensi data (halaman 3) dan observabilitas (halaman 4) tidak ikut terkirim ke LLM.

------------------------------------------------------

## TOP_K = 4

### Actual Output

Pertanyaan 1:

> Pola **Circuit Breaker** berfungsi seperti sekering listrik: ketika sebuah layanan tujuan mulai sering gagal, circuit breaker secara otomatis memutuskan pemanggilan ke layanan tersebut sehingga beban tidak terus-menerus menumpuk pada layanan yang bermasalah.
>
> **Tiga status operasional utama** (dari konteks modul Arsitektur Microservices, hal 2):
>
> 1. **Closed** – kondisi normal; semua permintaan diteruskan ke layanan tujuan sambil mencatat rasio kegagalan dan timeout.
> 2. **Open** – dipicu ketika ambang batas kegagalan tercapai; semua permintaan selanjutnya ditolak selama periode “cool-down”.
> 3. **Half-Open** – setelah periode cooldown, circuit breaker mengizinkan sejumlah kecil request uji coba; jika semua berhasil, status kembali ke **Closed**, tetapi bila ada satu kegagalan, kembali ke **Open**.
>
> **Parameter ambang batas** (misalnya failure-rate threshold, jumlah request minimum, dan waktu cooldown) tidak dijelaskan secara rinci dalam dokumen yang di-upload, sehingga informasinya tidak tersedia.
>
> *Source: modul_arsitektur_microservices.pdf, Page 2*

Pertanyaan 2:

> **Strategi menjaga konsistensi data antar layanan**
>
> - **Database-per-Service** – Setiap microservice memiliki basis data privat yang **tidak boleh diakses secara langsung** oleh layanan lain (halaman 3).
> - **Akses melalui API atau event** – Layanan lain hanya boleh memperoleh atau memperbarui data dengan memanggil **API resmi** atau dengan **mengirim/menangkap event** yang dipublikasikan oleh layanan pemilik data (halaman 3).
> - Pendekatan ini menghindari query lintas-skema dan memaksa tim untuk merancang **mekanisme sinkronisasi** (misalnya event-driven eventual consistency) sehingga konsistensi tetap terjaga meski data tersebar (halaman 5 menekankan bahwa konsistensi data menjadi lebih rumit pada microservices).
>
> **Peran tiga pilar observabilitas**
>
> - Pada sistem terdistribusi, satu permintaan dapat melewati banyak layanan, sehingga **menemukan akar masalah** menjadi sulit. Oleh karena itu, arsitektur microservices harus menerapkan **tiga pilar observabilitas yang saling melengkapi** (halaman 4).
> - Meskipun dokumen tidak merinci ketiga pilar secara eksplisit, mereka dimaksudkan untuk menyediakan **informasi lengkap** (misalnya log, metrik, dan tracing) yang memungkinkan tim memantau alur permintaan, mengukur performa, dan mengidentifikasi kegagalan lintas layanan.
>
> **Sumber**
> - Strategi konsistensi data: *modul_arsitektur_microservices.pdf*, halaman 3 & 5.
> - Tiga pilar observabilitas: *modul_arsitektur_microservices.pdf*, halaman 4.

### Sources / Similarity Score

- Pertanyaan 1:
  - `modul_arsitektur_microservices.pdf`, halaman 2 (score `0.8376`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.5311`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.4991`)
- Pertanyaan 2:
  - `modul_arsitektur_microservices.pdf`, halaman 5 (score `0.7585`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.7478`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.7298`)
  - `modul_arsitektur_microservices.pdf`, halaman 1 (score `0.7086`)

### Observation

- Dibandingkan `TOP_K = 1`, kedua pertanyaan kini terjawab.
- Pada Pertanyaan 1, dua chunk dari halaman 2 masuk ke konteks sehingga tiga status Circuit Breaker (Closed, Open, Half-Open) terjawab. Namun chunk lanjutan halaman 2 yang memuat angka ambang batas (`> 50%`, 30 detik, minimal 20 request, cooldown 60 detik) belum ikut masuk karena kalah peringkat dari potongan halaman 4 dan halaman 3.
- Pada Pertanyaan 2, potongan dari halaman 3 dan halaman 4 sama-sama terambil sehingga dua bagian pertanyaan bisa dijawab sekaligus.

------------------------------------------------------

## TOP_K = 8

### Actual Output

Pertanyaan 1:

> **Cara kerja pola Circuit Breaker**
>
> 1. **Closed (Tertutup)** – Status normal. Semua request diteruskan ke layanan tujuan sambil mencatat rasio kegagalan dan timeout. Jika terjadi kegagalan, data ini digunakan untuk mengevaluasi ambang batas.
>    *Sumber: modul_arsitektur_microservices.pdf, hal 2*
>
> 2. **Open (Terbuka)** – Jika dalam **jendela waktu 30 detik** tercatat **lebih dari 50 % request gagal** dengan **minimal 20 request**, circuit breaker langsung berpindah ke status Open. Selama **periode pendinginan 60 detik**, semua request ditolak secara “fail-fast” atau dialihkan ke fallback, sehingga layanan yang bermasalah tidak terbebani lagi.
>    *Sumber: modul_arsitektur_microservices.pdf, hal 2*
>
> 3. **Half-Open (Setengah Terbuka)** – Setelah cooldown 60 detik berakhir, circuit breaker masuk ke status Half-Open dan **mengizinkan sejumlah kecil request percobaan (3 request probe)**. Jika ketiga request tersebut berhasil tanpa galat, circuit breaker kembali ke status **Closed**; bila ada kegagalan, ia kembali ke **Open** untuk siklus cooldown berikutnya.
>    *Sumber: modul_arsitektur_microservices.pdf, hal 2*
>
> Dengan tiga status ini dan parameter ambang batas (50 % kegagalan, jendela 30 detik, minimal 20 request, cooldown 60 detik, 3 request probe), Circuit Breaker mencegah kegagalan berantai (cascading failure) antar layanan.

Pertanyaan 2:

> **Strategi menjaga konsistensi data antar layanan**
>
> - **Database-per-Service**: Setiap microservice memiliki basis data privat yang tidak boleh di-query secara langsung oleh layanan lain (halaman 3).
> - **Akses melalui API atau event**: Layanan lain hanya boleh memperoleh atau memperbarui data dengan memanggil API resmi atau mengirim/menangkap event yang dipublikasikan oleh layanan pemilik data (halaman 3).
> - **Mekanisme kompensasi**: Karena konsistensi menjadi lebih rumit pada arsitektur terdistribusi, biasanya dipadukan dengan pola saga atau transaksi kompensasi untuk menangani kegagalan pada alur lintas layanan (disebutkan secara implisit pada bahasan “konsistensi data yang lebih rumit” – halaman 5).
>
> **Peran tiga pilar observabilitas**
>
> - Sistem microservices harus menerapkan **tiga pilar observabilitas** yang saling melengkapi untuk menemukan akar masalah (root-cause) ketika satu permintaan melewati banyak layanan (halaman 4).
> - Pilar-pilar tersebut (biasanya log, metrik, dan tracing) memberikan visibilitas:
>   1. **Log** – mencatat peristiwa dan error di tiap layanan.
>   2. **Metrik** – mengukur performa (latensi, throughput, error rate).
>   3. **Tracing** – melacak alur permintaan lintas layanan sehingga dapat mengidentifikasi titik bottleneck atau kegagalan.
>
> Dengan kombinasi strategi data (Database-per-Service + API/event) dan observabilitas (log, metrik, tracing), tim dapat menjaga konsistensi data sekaligus memantau kesehatan sistem secara end-to-end.
>
> *Sources: modul_arsitektur_microservices.pdf, hal 3, 4, 5.*

### Sources / Similarity Score

- Pertanyaan 1:
  - `modul_arsitektur_microservices.pdf`, halaman 2 (score `0.8376`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.5311`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.4991`)
  - `modul_arsitektur_microservices.pdf`, halaman 1 (score `0.4914`)
- Pertanyaan 2:
  - `modul_arsitektur_microservices.pdf`, halaman 5 (score `0.7585`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.7478`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.7298`)
  - `modul_arsitektur_microservices.pdf`, halaman 1 (score `0.7086`)
  - `modul_arsitektur_microservices.pdf`, halaman 2 (score `0.6665`)

### Observation

- Menaikkan `TOP_K` ke `8` membawa chunk lanjutan halaman 2 yang sebelumnya tidak masuk top-4. Pada Pertanyaan 1, seluruh angka ambang batas (`> 50%` gagal, jendela 30 detik, minimal 20 request, cooldown 60 detik, dan 3 request probe) muncul lengkap sesuai isi PDF.
- Efek sampingnya juga terlihat pada daftar source: chunk dengan skor lebih rendah ikut terbawa ke prompt, seperti halaman 1 (score `0.4914`) pada Pertanyaan 1 dan halaman 2 (score `0.6665`) pada Pertanyaan 2. Pada Pertanyaan 2, kelima halaman PDF akhirnya masuk semua ke konteks, yang menambah jumlah token prompt dan berisiko membawa potongan tidak relevan jika dokumennya jauh lebih panjang.

------------------------------------------------------

## Kesimpulan Experiment TOP_K

Apakah TOP_K yang lebih besar selalu menghasilkan jawaban yang lebih baik?

Tidak selalu. Menaikkan `TOP_K` dari `1` ke `4` lalu `8` memang menaikkan kelengkapan konteks, terbukti seluruh angka ambang batas pada Pertanyaan 1 baru muncul di `TOP_K = 8`. Meski begitu, nilai yang terlalu besar juga memasukkan chunk ber-similarity rendah yang tidak relevan, memperbesar pemakaian token, dan pada dokumen besar bisa mengaburkan fokus LLM.

Menurut kalian TOP_K mana yang paling cocok untuk PDF yang digunakan?

`TOP_K = 8` (atau `TOP_K = 4` jika `CHUNK_SIZE` diperbesar ke `120`).

Kenapa?

Dengan ukuran chunk 100 token, satu sub-bab teknis seperti Circuit Breaker atau Manajemen Data Terdistribusi terbagi menjadi 3 sampai 5 chunk. Pada `TOP_K = 1` aplikasi gagal menjawab kedua pertanyaan, `TOP_K = 4` masih melewatkan angka ambang batas, sementara `TOP_K = 8` sanggup menarik potongan lanjutan tersebut secara utuh tanpa membuat jawaban melenceng pada dokumen 5 halaman ini.

------------------------------------------------------

# Experiment 3 - Chunk Size

Gunakan:

```text
CHUNK_OVERLAP = 20
```

Saya mempertahankan `temperature = 0.2` dan `TOP_K = 4`. Sebelum menguji setiap nilai `CHUNK_SIZE`, saya menghentikan server, menghapus folder `qdrant_data/`, menjalankan server kembali, lalu mengunggah dan melakukan ingestion ulang PDF yang sama.

------------------------------------------------------

## Chunk Size = 50

### Chunks Stored

`92` chunks (dari 5 halaman)

### Actual Output

Pertanyaan 1:

> Pola **Circuit Breaker** berfungsi seperti sekering listrik: ketika sebuah layanan downstream menunjukkan kegagalan atau latensi yang tinggi, circuit breaker secara otomatis **memutuskan** pemanggilan ke layanan tersebut sehingga layanan upstream tidak menunggu atau menghabiskan sumber daya.
>
> ### Tiga status operasional
> 1. **Closed** – Semua permintaan diteruskan ke layanan downstream. Jika terjadi kegagalan melebihi ambang batas, circuit breaker beralih ke status Open.
> 2. **Open** – Semua permintaan langsung ditolak (atau diberikan fallback) tanpa diteruskan ke layanan downstream. Status ini dipertahankan selama periode timeout yang telah ditentukan.
> 3. **Half-Open** – Setelah timeout berakhir, circuit breaker mengizinkan sejumlah kecil permintaan percobaan (misalnya **3 request**) untuk menguji apakah layanan sudah pulih. Jika ketiga percobaan berhasil, circuit breaker kembali ke status **Closed**; bila masih gagal, ia kembali ke **Open**.
>
> *Sumber: modul_arsitektur_microservices.pdf, halaman 2.*
>
> ### Parameter ambang batas yang dipakai
> - **Threshold kegagalan** – jumlah kegagalan (misalnya 3 kegagalan) yang harus tercapai dalam jendela waktu tertentu agar circuit breaker beralih dari Closed ke Open.
> - **Timeout (reset period)** – lama waktu circuit breaker berada dalam status Open sebelum beralih ke Half-Open.
> - **Jumlah request percobaan** – banyaknya permintaan yang diizinkan pada status Half-Open (dalam contoh di atas, **3 request**).
>
> Dengan menggabungkan tiga status ini dan parameter-parameter ambang batas, circuit breaker mencegah **cascading failure** dengan menghentikan aliran permintaan ke layanan yang bermasalah sampai layanan tersebut terbukti kembali stabil.

Pertanyaan 2:

> **Strategi menjaga konsistensi data antar layanan**
>
> - Pada arsitektur microservices diterapkan pola **Database-per-Service**: setiap layanan memiliki basis data privat yang **tidak boleh diakses secara langsung** oleh layanan lain melalui query. Dengan begitu, konsistensi data dijaga melalui interaksi antar-layanan (misalnya API atau event) alih-alih berbagi tabel atau query lintas layanan [Source: modul_arsitektur_microservices.pdf | Page: 3].
>
> **Peran tiga pilar observabilitas**
>
> - Observabilitas pada sistem terdistribusi terdiri dari **tiga pilar** (misalnya log, metrik, dan tracing). Ketiganya memberikan visibilitas yang diperlukan untuk **menemukan akar masalah (root-cause)** yang jauh lebih menantang pada arsitektur microservices [Source: modul_arsitektur_microservices.pdf | Page: 4].
> - Dengan log, metrik, dan tracing, tim dapat memantau alur data antar layanan, mendeteksi inkonsistensi, dan mempercepat pemulihan bila terjadi penyimpangan.

### Sources / Similarity Score

- Pertanyaan 1:
  - `modul_arsitektur_microservices.pdf`, halaman 2 (score `0.7958`, keempat chunk top-4 berasal dari halaman 2)
- Pertanyaan 2:
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.7319`)
  - `modul_arsitektur_microservices.pdf`, halaman 5 (score `0.7306`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.7187`)
  - `modul_arsitektur_microservices.pdf`, halaman 1 (score `0.7156`)

### Observation

- Jumlah chunk melonjak menjadi 92 buah, lebih dari dua kali lipat konfigurasi baseline.
- Similarity score tertinggi justru turun (`0.7958` untuk Pertanyaan 1 dan `0.7319` untuk Pertanyaan 2) karena potongan 50 token terlalu pendek untuk menampung satu gagasan utuh.
- Pemecahan teks yang terlalu kecil menurunkan akurasi. Pada Pertanyaan 1, LLM menulis "misalnya 3 kegagalan" sebagai threshold kegagalan, padahal di PDF angka `3` adalah jumlah request probe pada status Half-Open, sedangkan threshold kegagalannya `> 50%` dalam 30 detik.

------------------------------------------------------

## Chunk Size = 100

### Chunks Stored

`41` chunks (dari 5 halaman)

### Actual Output

Pertanyaan 1:

> Pola **Circuit Breaker** berfungsi seperti sekering listrik: ketika sebuah layanan tujuan mulai sering gagal, circuit breaker secara otomatis memutuskan pemanggilan ke layanan tersebut sehingga beban tidak terus-menerus menumpuk pada layanan yang bermasalah.
>
> **Tiga status operasional utama**
>
> 1. **Closed (tertutup)** – kondisi normal; semua permintaan diteruskan ke layanan tujuan sambil mencatat rasio kegagalan dan timeout.
> 2. **Open (terbuka)** – ketika ambang batas kegagalan tercapai, circuit breaker membuka sirkuit dan menolak semua permintaan selama periode “cool-down”.
> 3. **Half-Open (setengah terbuka)** – setelah masa cooldown berakhir, circuit breaker mengizinkan sejumlah kecil request percobaan; jika semua percobaan berhasil, sirkuit kembali ke status **Closed**, tetapi jika ada satu saja yang gagal, sirkuit kembali ke **Open**.
>
> *Sumber: modul_arsitektur_microservices.pdf, halaman 2.*
>
> **Parameter ambang batas**
>
> Dokumen yang diberikan tidak menyebutkan secara spesifik nilai-nilai ambang batas (misalnya persentase kegagalan, jumlah request minimum, atau durasi timeout) yang dipakai untuk berpindah antar status. Jadi informasi tentang parameter-parameter tersebut **tidak ditemukan** dalam dokumen yang di-upload.

Pertanyaan 2:

> **Strategi menjaga konsistensi data antar layanan**
>
> - **Database-per-Service**: Setiap microservice memiliki basis data privat yang tidak boleh di-query secara langsung oleh layanan lain. Interaksi data dilakukan melalui **API** layanan pemilik data atau melalui **event** resmi (misalnya publish-subscribe). Dengan cara ini setiap layanan tetap bertanggung jawab atas integritas data miliknya, sementara konsistensi lintas layanan dicapai lewat koordinasi berbasis API atau event ([modul_arsitektur_microservices.pdf, hal 3]).
> - **Kendala tambahan**: Karena data tersebar, konsistensi menjadi lebih rumit dan harus dipertimbangkan secara eksplisit dalam desain (misalnya pola saga atau eventual consistency), meskipun dokumen hanya menekankan bahwa “konsistensi data … lebih rumit” ([modul_arsitektur_microservices.pdf, hal 5]).
>
> **Peran tiga pilar observabilitas**
>
> - Pada sistem terdistribusi microservices, satu permintaan dapat melewati 5-15 layanan. Oleh karena itu **tiga pilar observabilitas** (meskipun tidak dirinci dalam teks) harus diterapkan secara bersamaan untuk **menemukan akar masalah (root-cause)**, memantau performa, dan memastikan keandalan layanan ([modul_arsitektur_microservices.pdf, hal 4]).
> - Pilar-pilar tersebut saling melengkapi: satu memberikan visibilitas tentang jejak permintaan (tracing), yang lain tentang keadaan internal layanan (metrics), dan yang ketiga tentang log peristiwa (logging). Kombinasi ini memungkinkan tim operasi mengawasi konsistensi data dan perilaku layanan secara real-time.

### Sources / Similarity Score

- Pertanyaan 1:
  - `modul_arsitektur_microservices.pdf`, halaman 2 (score `0.8376`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.5311`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.4991`)
- Pertanyaan 2:
  - `modul_arsitektur_microservices.pdf`, halaman 5 (score `0.7585`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.7478`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.7298`)
  - `modul_arsitektur_microservices.pdf`, halaman 1 (score `0.7086`)

### Observation

- Jumlah chunk turun menjadi 41 buah, sementara similarity score top-1 naik ke `0.8376` pada Pertanyaan 1 dan `0.7585` pada Pertanyaan 2.
- Konteks tiap chunk lebih utuh sehingga tidak terjadi salah tafsir angka seperti pada `CHUNK_SIZE = 50`.
- Pada `TOP_K = 4`, kalimat berisi angka ambang batas pada status Open masih terpisah ke chunk lain yang tidak masuk top-4.

------------------------------------------------------

## Chunk Size = 120

### Chunks Stored

`35` chunks (dari 5 halaman)

### Actual Output

Pertanyaan 1:

> Pola **Circuit Breaker** berfungsi seperti sekering listrik: ia memutuskan pemanggilan ke layanan yang bermasalah secara otomatis.
>
> **Cara kerjanya**
>
> 1. **Closed (Tertutup)** – kondisi normal. Semua request diteruskan ke layanan tujuan sambil mencatat rasio kegagalan dan timeout.
> 2. **Open (Terbuka)** – ketika rasio kegagalan melewati ambang batas, sirkuit “terbuka” dan semua request selanjutnya langsung ditolak tanpa diteruskan. Contoh ambang batas: > 50 % permintaan gagal dalam jendela waktu 30 detik dengan minimal 20 permintaan.
> 3. **Half-Open (Setengah terbuka)** – setelah periode “cool-down”, sirkuit mengizinkan sejumlah kecil request uji coba.
>    - Jika **semua** request uji coba berhasil, sirkuit kembali ke **Closed**.
>    - Jika **satu saja** gagal, sirkuit kembali ke **Open** untuk siklus cooldown berikutnya.
>
> **Parameter ambang batas** yang disebutkan:
> - Tingkat kegagalan > 50 %
> - Jendela waktu 30 detik
> - Minimal 20 request dalam jendela tersebut
>
> (Sumber: *modul_arsitektur_microservices.pdf*, halaman 2).

Pertanyaan 2:

> Strategi menjaga konsistensi data antar layanan pada arsitektur micro-services adalah **menggunakan pola *Database-per-Service***, di mana setiap layanan memiliki basis data privat yang tidak boleh diakses langsung oleh layanan lain. Interaksi data dilakukan **melalui API atau event resmi** yang disediakan oleh layanan pemilik data, sehingga perubahan data dapat dikelola secara terkontrol dan konsistensi tetap terjaga [Source: modul_arsitektur_microservices.pdf | Page: 3].
>
> Untuk memantau sistem yang tersebar, diperlukan **tiga pilar observabilitas** yang saling melengkapi: **logging, metrics, dan tracing**. Ketiganya memungkinkan tim menemukan akar masalah (root-cause) dengan melacak alur satu permintaan yang melewati banyak layanan, memantau performa (latensi, error rate), dan mengumpulkan jejak (trace) lintas layanan [Source: modul_arsitektur_microservices.pdf | Page: 4].

### Sources / Similarity Score

- Pertanyaan 1:
  - `modul_arsitektur_microservices.pdf`, halaman 2 (score `0.8332`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.5311`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.4991`)
- Pertanyaan 2:
  - `modul_arsitektur_microservices.pdf`, halaman 5 (score `0.7776`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.7478`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.7298`)
  - `modul_arsitektur_microservices.pdf`, halaman 1 (score `0.7086`)

### Observation

- Jumlah chunk paling sedikit (35 buah), dan 120 token masih berada di bawah batas maksimal 128 token milik `paraphrase-multilingual-MiniLM-L12-v2` sehingga tokenizer tidak memotong teks di akhir chunk.
- Meskipun `TOP_K` tetap `4`, detail angka ambang batas (`> 50%` kegagalan, jendela waktu 30 detik, minimal 20 request) kini ikut terbawa utuh dalam satu chunk pada Pertanyaan 1.
- Pada Pertanyaan 2, similarity score top-1 naik ke `0.7776`, tertinggi dibandingkan dua nilai sebelumnya, dan jawabannya lebih ringkas.

------------------------------------------------------

## Kesimpulan Experiment Chunk Size

Apa hubungan Chunk Size dengan jumlah chunk yang tersimpan?

Berbanding terbalik. Semakin kecil `CHUNK_SIZE`, semakin banyak potongan yang tersimpan di Qdrant: `CHUNK_SIZE = 50` menghasilkan 92 chunk, `CHUNK_SIZE = 100` menghasilkan 41 chunk, dan `CHUNK_SIZE = 120` menghasilkan 35 chunk.

Apakah chunk yang lebih kecil selalu menghasilkan retrieval yang lebih baik?

Tidak. Pada `CHUNK_SIZE = 50`, similarity score tertinggi justru turun (`0.7958` dibandingkan `0.8376` dan `0.8332`), kalimat dalam satu topik terpecah ke terlalu banyak chunk, dan model keliru menyebut angka `3` sebagai threshold kegagalan.

Menurut kalian Chunk Size mana yang paling cocok?

`CHUNK_SIZE = 120`.

Kenapa?

Ukuran 120 token mendekati batas 128 token milik model embedding tanpa terkena pemotongan, menyimpan chunk paling sedikit (35 buah), serta menjaga penjelasan teknis dan angka ambang batas tetap berada dalam satu chunk utuh sehingga Pertanyaan 1 bisa dijawab dengan angka yang benar bahkan pada `TOP_K = 4`.

------------------------------------------------------

# Experiment 4 - Chunk Overlap

Gunakan:

```text
CHUNK_SIZE = 100
```

Saya mempertahankan `temperature = 0.2` dan `TOP_K = 4`. Sebelum setiap nilai `CHUNK_OVERLAP`, saya menghentikan server, menghapus `qdrant_data/`, menyalakan server lagi, dan melakukan ingestion ulang PDF.

------------------------------------------------------

## Chunk Overlap = 0

### Chunks Stored

`40` chunks (dari 5 halaman)

### Actual Output

Pertanyaan 1:

> Pola **Circuit Breaker** berfungsi seperti sekering listrik: ia memantau panggilan ke layanan lain dan secara otomatis memutuskan alur bila terdeteksi kegagalan.
>
> **Tiga status operasional utama** (halaman 2):
> 1. **Closed (Tertutup)** – kondisi normal; semua permintaan diteruskan ke layanan tujuan sambil mencatat **rasio kegagalan** dan **timeout**.
> 2. **Open (Terbuka)** – bila satu atau lebih request uji coba gagal, sirkuit beralih ke status ini dan menghentikan panggilan ke layanan bermasalah selama periode **cool-down**.
> 3. **Half-Open** – (status ketiga yang melengkapi pola, memungkinkan percobaan terbatas setelah cooldown untuk menentukan apakah layanan sudah pulih).
>
> **Parameter ambang batas** yang dipakai untuk memicu perubahan status:
> - **Rasio kegagalan** (jumlah kegagalan dibanding total request)
> - **Timeout** (waktu respons yang melebihi batas yang ditentukan)
>
> Jika ambang-batas ini terlampaui, Circuit Breaker beralih dari **Closed** ke **Open**, kemudian setelah cooldown dapat masuk ke **Half-Open** untuk menguji kembali layanan.
>
> *Source: modul_arsitektur_microservices.pdf, halaman 2.*

Pertanyaan 2:

> **Strategi menjaga konsistensi data antar layanan**
>
> - **Database-per-Service**: Setiap microservice memiliki basis data privat yang tidak boleh di-query secara langsung oleh layanan lain. Interaksi data dilakukan hanya melalui **API** yang disediakan layanan pemilik data atau melalui **event** resmi (misalnya publish/subscribe). Dengan cara ini setiap layanan tetap bertanggung jawab atas integritas data miliknya, sementara konsistensi lintas layanan dipertahankan lewat pola komunikasi terdefinisi (API atau event) 【Source: modul_arsitektur_microservices.pdf | Page: 3】.
> - Karena konsistensi menjadi lebih rumit pada arsitektur terdistribusi, tim harus merancang mekanisme **synchronization** (mis. saga, outbox pattern) dan memastikan **retry** serta **idempotensi** pada panggilan API/event untuk menghindari data yang tidak sinkron 【Source: modul_arsitektur_microservices.pdf | Page: 5】.
>
> **Peran tiga pilar observabilitas**
>
> - Pada sistem terdistribusi, satu permintaan dapat melewati banyak layanan (5-15 layanan). Oleh karena itu diperlukan tiga pilar observabilitas yang saling melengkapi untuk **menemukan akar masalah (root-cause)** secara efektif 【Source: modul_arsitektur_microservices.pdf | Page: 4】.
> - Meskipun dokumen tidak merinci nama pilar, pada praktik umum pilar tersebut meliputi **logging**, **metrics**, dan **tracing**; bersama-sama mereka memberikan visibilitas penuh terhadap alur permintaan, performa, dan kegagalan layanan, sehingga tim dapat memantau konsistensi data dan kesehatan keseluruhan sistem microservices.

### Sources / Similarity Score

- Pertanyaan 1:
  - `modul_arsitektur_microservices.pdf`, halaman 2 (score `0.8376`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.5311`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.4991`)
- Pertanyaan 2:
  - `modul_arsitektur_microservices.pdf`, halaman 5 (score `0.7585`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.7478`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.7298`)
  - `modul_arsitektur_microservices.pdf`, halaman 1 (score `0.7086`)

### Observation

- Tanpa overlap (`0`), teks terpotong tajam di perbatasan antar chunk. Pada Pertanyaan 1, rincian `3 request uji coba` pada fase Half-Open hilang dari konteks, sehingga model menuliskan definisi Half-Open secara umum dan mencampur kondisi kegagalan request uji coba ke bagian status Open.
- Jumlah chunk memang paling kecil (40 buah), tetapi informasi di batas chunk terputus.

------------------------------------------------------

## Chunk Overlap = 20

### Chunks Stored

`41` chunks (dari 5 halaman)

### Actual Output

Pertanyaan 1:

> **Cara kerja pola Circuit Breaker**
>
> 1. **Pemantauan permintaan** – Setiap panggilan ke layanan lain dicatat rasio kegagalan dan timeout-nya.
> 2. **Ambang batas (threshold)** – Jika dalam sekumpulan *test request* (misalnya 3 request) muncul **≥ 1 kegagalan**, circuit breaker “menyentuh” ambang batas dan beralih ke status **Open**. Sebaliknya, bila **semua 3 request berhasil**, circuit kembali ke **Closed**.
> 3. **Tiga status operasional**
>    - **Closed** – Kondisi normal; semua request diteruskan ke layanan tujuan sambil mengumpulkan statistik kegagalan/timeout.
>    - **Open** – Semua request diblokir (ditolak atau diarahkan ke fallback) selama periode *cool-down* untuk mencegah beban lebih pada layanan yang bermasalah.
>    - **Half-Open** – Setelah masa *cool-down* berakhir, circuit membuka kembali secara terbatas dengan mengirimkan sejumlah request uji coba; bila semua berhasil, status kembali ke **Closed**, bila ada kegagalan, kembali ke **Open**.
>
> **Parameter yang dipakai**
> - **Rasio kegagalan** (failure ratio) yang dihitung dari request yang gagal vs total.
> - **Timeout** pada tiap request.
> - **Jumlah request uji coba** (misalnya 3) dan **batas kegagalan** (≥ 1) untuk memicu transisi status.
> - **Waktu cooldown** sebelum masuk ke status Half-Open.
>
> *Referensi:* modul_arsitektur_microservices.pdf, halaman 2 (penjelasan tiga status dan ambang batas).

Pertanyaan 2:

> **Strategi menjaga konsistensi data**
>
> - **Database-per-Service**: Setiap microservice memiliki basis data privat yang tidak boleh di-query secara langsung oleh layanan lain. Akses data antar layanan dilakukan **hanya melalui API resmi atau melalui event** yang dipublikasikan oleh layanan pemilik data. Dengan cara ini setiap layanan tetap bertanggung jawab atas integritas dan konsistensinya, meskipun data tersebar [modul_arsitektur_microservices.pdf, hal 3].
>
> **Peran tiga pilar observabilitas**
>
> - Pada sistem terdistribusi microservices, satu permintaan dapat melintasi banyak layanan, sehingga **menemukan akar masalah menjadi jauh lebih sulit**. Oleh karena itu sistem harus menerapkan **tiga pilar observabilitas yang saling melengkapi** (meski pilar-pilar spesifik tidak dirinci dalam dokumen, mereka disebutkan sebagai keharusan untuk memantau dan menganalisis perilaku layanan) [modul_arsitektur_microservices.pdf, hal 4].
>
> Singkatnya, konsistensi dijaga lewat pola Database-per-Service dengan komunikasi via API/event, sementara tiga pilar observabilitas menyediakan kerangka kerja pemantauan yang diperlukan untuk mendeteksi dan memecahkan masalah di lingkungan microservices yang kompleks.

### Sources / Similarity Score

- Pertanyaan 1:
  - `modul_arsitektur_microservices.pdf`, halaman 2 (score `0.8376`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.5311`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.4991`)
- Pertanyaan 2:
  - `modul_arsitektur_microservices.pdf`, halaman 5 (score `0.7585`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.7478`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.7298`)
  - `modul_arsitektur_microservices.pdf`, halaman 1 (score `0.7086`)

### Observation

- Jumlah chunk hanya bertambah satu (dari 40 menjadi 41), namun overlap 20 token sudah cukup menyambung kalimat di batas chunk sehingga detail `3 request uji coba` dan transisi fase Half-Open kembali muncul pada Pertanyaan 1.
- Pada Pertanyaan 2, jawaban juga lebih dekat dengan isi dokumen; model tidak lagi menyelipkan istilah outbox pattern atau idempotensi yang sebenarnya tidak tertulis di PDF seperti pada overlap 0.

------------------------------------------------------

## Chunk Overlap = 40

### Chunks Stored

`43` chunks (dari 5 halaman)

### Actual Output

Pertanyaan 1:

> Pola **Circuit Breaker** berfungsi seperti sekering listrik: ia memutuskan pemanggilan ke layanan yang bermasalah secara otomatis sehingga mencegah kegagalan berantai (cascading failure) [modul_arsitektur_microservices.pdf, hal 2].
>
> **Cara kerjanya**
>
> 1. **Closed (tertutup)** – kondisi normal. Semua request diteruskan ke layanan tujuan sambil mencatat **rasio kegagalan** dan **timeout**.
> 2. **Open (terbuka)** – bila ambang batas kegagalan tercapai, sirkuit “terbuka” dan semua request selanjutnya langsung ditolak (fallback) selama periode **cool-down**.
> 3. **Half-Open (setengah terbuka)** – setelah masa cooldown berakhir, circuit melakukan **3 request uji coba**.
>    - Jika **semua 3 request** berhasil, sirkuit kembali ke **Closed**.
>    - Jika **satu saja** gagal, sirkuit kembali ke **Open** untuk siklus cooldown berikutnya [modul_arsitektur_microservices.pdf, hal 2].
>
> **Parameter ambang batas yang dipakai**
>
> - **Rasio kegagalan / timeout** yang dipantau saat status Closed.
> - **Jumlah request uji coba** (3) pada fase Half-Open.
> - **Batas kegagalan** pada fase uji coba (≥1 gagal → kembali ke Open).
> - **Periode cooldown** (tidak disebutkan secara eksplisit dalam dokumen, tetapi merupakan bagian standar dari pola).
>
> Dengan tiga status ini dan ambang-batas di atas, Circuit Breaker secara otomatis melindungi layanan lain dari beban berlebih ketika sebuah layanan mengalami gangguan.

Pertanyaan 2:

> **Strategi menjaga konsistensi data antar layanan**
>
> - Setiap microservice memiliki **database-per-service** yang bersifat privat — tidak boleh di-query secara langsung oleh layanan lain (halaman 3).
> - Interaksi data antar layanan dilakukan **hanya melalui API resmi atau melalui event** yang dipublikasikan oleh layanan pemilik data (halaman 3).
> - Dengan pola ini, konsistensi data dipertahankan melalui mekanisme **synchronisasi berbasis event** (misalnya event-driven atau eventual consistency) dan tidak ada akses lintas-skema yang dapat menimbulkan inkonsistensi (halaman 5 menekankan bahwa konsistensi data menjadi tantangan yang lebih rumit pada microservices).
>
> **Peran tiga pilar observabilitas**
>
> - Pada sistem terdistribusi, satu permintaan pengguna dapat melewati banyak layanan, sehingga **menemukan akar masalah (root-cause) menjadi jauh lebih sulit** (halaman 4).
> - Oleh karena itu, arsitektur microservices harus menerapkan **tiga pilar observabilitas yang saling melengkapi** untuk memantau dan menganalisis sistem (halaman 4).
> - Ketiga pilar ini menyediakan data-visualisasi yang diperlukan—misalnya jejak permintaan lintas layanan, metrik kinerja, dan log per-layanan—sehingga tim dapat **memantau konsistensi data, mendeteksi anomali, dan melakukan troubleshooting secara efektif**.
>
> **Sumber**: modul_arsitektur_microservices.pdf, halaman 3, 4, 5.

### Sources / Similarity Score

- Pertanyaan 1:
  - `modul_arsitektur_microservices.pdf`, halaman 2 (score `0.8376`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.5311`)
- Pertanyaan 2:
  - `modul_arsitektur_microservices.pdf`, halaman 5 (score `0.7585`)
  - `modul_arsitektur_microservices.pdf`, halaman 4 (score `0.7478`)
  - `modul_arsitektur_microservices.pdf`, halaman 3 (score `0.7298`)
  - `modul_arsitektur_microservices.pdf`, halaman 1 (score `0.7086`)

### Observation

- Jumlah chunk naik menjadi 43 karena 40% isi tiap chunk bertumpuk dengan chunk di sebelahnya.
- Pada Pertanyaan 1, sumber kurang relevan dari halaman 3 (`0.4991`) keluar dari daftar top-4 karena slotnya terisi oleh potongan tambahan dari halaman 2. Hasilnya, penjelasan Closed, Open, dan Half-Open beserta aturan 3 request probe tersusun rapi.
- Pada Pertanyaan 2 tidak ada kenaikan similarity score maupun tambahan fakta baru dibandingkan overlap 20, sementara duplikasi teks di Qdrant bertambah.

------------------------------------------------------

## Kesimpulan Experiment Chunk Overlap

Apa pengaruh Chunk Overlap yang kalian lihat?

`CHUNK_OVERLAP` menjaga kesinambungan kalimat yang jatuh tepat di titik pemotongan antar chunk. Saat diset `0`, detail `3 request uji coba` pada fase Half-Open hilang terpotong dan penjelasan model menjadi kabur. Saat dinaikkan ke `20` dan `40`, konteks perbatasan kembali utuh, diiringi kenaikan jumlah chunk dari 40 menjadi 41, lalu 43.

Apakah overlap yang lebih besar selalu menghasilkan jawaban yang lebih baik?

Tidak selalu. Overlap 40 pada `CHUNK_SIZE = 100` (40% irisan) membuat kalimat yang sama tersimpan berulang di beberapa chunk. Slot `TOP_K` bisa terpakai oleh chunk-chunk yang isinya nyaris kembar sehingga mengurangi keragaman informasi untuk pertanyaan lintas halaman seperti Pertanyaan 2.

Menurut kalian nilai mana yang paling cocok?

`CHUNK_OVERLAP = 20`. Nilai ini berkisar 15% sampai 20% dari ukuran chunk, cukup untuk menyambung konteks perbatasan tanpa menimbulkan duplikasi berlebihan di Qdrant.

------------------------------------------------------

# Final Configuration

Berdasarkan hasil keempat eksperimen pada `modul_arsitektur_microservices.pdf`, saya memilih dan menerapkan konfigurasi berikut pada `config.py` dan `llm.py`:

```text
Temperature: 0.2
TOP_K: 8
Chunk Size: 120
Chunk Overlap: 20
```

Saya memilih `Temperature = 0.2` karena model tetap patuh pada isi dokumen sekaligus menghasilkan susunan kalimat yang rapi. Saya menetapkan `TOP_K = 8` karena nilai ini satu-satunya yang menangkap seluruh parameter numerik Circuit Breaker (`> 50%`, 30 detik, minimal 20 request, cooldown 60 detik, dan 3 request probe) sekaligus memberi ruang bagi pertanyaan lintas halaman. Untuk pemotongan teks, `Chunk Size = 120` memaksimalkan batas 128 token pada model `paraphrase-multilingual-MiniLM-L12-v2` tanpa terpotong (hanya 35 chunk, similarity Pertanyaan 2 tertinggi di `0.7776`), dan `Chunk Overlap = 20` (sekitar 17% dari 120) cukup menjaga kesinambungan batas kalimat tanpa memboroskan slot retrieval.

------------------------------------------------------

# Final Questions

### 1. Parameter mana yang paling terasa memengaruhi hasil aplikasi kalian?

`TOP_K` dan `CHUNK_SIZE` memberi dampak paling besar. Mengubah `TOP_K` dari `1` ke `4` lalu `8` langsung membedakan aplikasi yang gagal menjawab sama sekali (`TOP_K = 1`) dengan aplikasi yang mampu menyajikan seluruh angka ambang batas (`TOP_K = 8`). Mengubah `CHUNK_SIZE` dari `50` ke `120` menurunkan jumlah chunk dari 92 menjadi 35, menaikkan similarity score, dan membuat angka ambang batas pada Pertanyaan 1 tertangkap utuh bahkan pada `TOP_K = 4`.

### 2. Apakah Temperature memengaruhi Retrieval atau Generation? Jelaskan.

`Temperature` hanya memengaruhi tahap Generation saat `llm.py` memanggil API Groq. Tahap Retrieval tidak terpengaruh sedikit pun. Pada Experiment 1, pengujian `0.0`, `0.2`, dan `0.8` menghasilkan daftar halaman sumber serta similarity score yang sama sampai empat angka di belakang koma (`0.8376`, `0.5311`, `0.4991` untuk Pertanyaan 1; `0.7585`, `0.7478`, `0.7298`, `0.7086` untuk Pertanyaan 2). Yang berubah hanya pilihan kata, panjang jawaban, dan tingkat elaborasi dari LLM.

### 3. Apakah TOP_K yang lebih besar selalu menghasilkan jawaban yang lebih baik?

Tidak selalu. `TOP_K = 1` gagal memberi konteks yang cukup sehingga kedua pertanyaan tidak terjawab. Menaikkannya ke `8` memang melengkapi seluruh angka ambang batas Circuit Breaker, tetapi sekaligus menarik halaman berskor rendah seperti halaman 1 (`0.4914`) pada Pertanyaan 1 dan seluruh 5 halaman PDF pada Pertanyaan 2. Pada dokumen yang jauh lebih tebal, chunk ber-similarity rendah seperti itu akan menambah biaya token dan berpotensi mengganggu jawaban LLM.

### 4. Apa yang terjadi ketika Chunk Size dibuat lebih kecil?

Saat saya menurunkan `CHUNK_SIZE` dari `100` ke `50`, jumlah chunk yang tersimpan di Qdrant melonjak dari 41 menjadi 92 buah. Similarity score top-1 malah turun (`0.8376` ke `0.7958` pada Pertanyaan 1; `0.7585` ke `0.7319` pada Pertanyaan 2) karena setiap potongan terlalu pendek untuk menyimpan satu konsep utuh. Akibatnya, rincian dalam satu paragraf terpecah ke beberapa chunk, dan pada Pertanyaan 1 model keliru menganggap angka `3` sebagai threshold kegagalan.

### 5. Setelah melakukan eksperimen, apa fungsi Chunk Overlap menurut pemahaman kalian?

`Chunk Overlap` menyalin sebagian token dari akhir satu chunk ke awal chunk berikutnya agar kalimat atau angka yang kebetulan jatuh di batas pemotongan tetap terhubung dengan konteksnya. Pada Experiment 4, saat overlap diset `0`, keterangan `3 request uji coba` pada status Half-Open terpotong hilang. Begitu saya menaikkan overlap menjadi `20`, detail tersebut langsung terambil kembali.

### 6. Kenapa perubahan Chunk Size dan Chunk Overlap membutuhkan ingestion ulang?

`CHUNK_SIZE` dan `CHUNK_OVERLAP` dipakai pada tahap indexing ketika PDF dipecah, diubah menjadi vektor embedding, lalu disimpan ke Qdrant (`qdrant_data/`). Mengubah angkanya di `config.py` tidak otomatis memotong ulang teks maupun menghitung ulang vektor yang sudah tersimpan di disk. Jika folder `qdrant_data/` tidak dihapus lebih dulu sebelum ingestion ulang, chunk lama dan chunk baru akan bercampur di koleksi yang sama.

### 7. Kenapa perubahan Temperature tidak membutuhkan ingestion ulang?

`Temperature` hanya dikirim sebagai parameter sampling ketika `llm.py` meminta Groq menyusun jawaban dari prompt dan konteks yang sudah diambil. Parameter ini tidak mengubah pemecahan chunk, tidak mengubah vektor embedding, dan tidak menyentuh isi Qdrant.

### 8. Menurut kalian, apakah ada satu konfigurasi RAG yang akan selalu paling bagus untuk semua jenis dokumen?

Tidak ada. Konfigurasi terbaik bergantung pada bentuk dokumen, tipe pertanyaan, dan batas panjang token model embedding. Dokumen pendek seperti FAQ atau glosarium biasanya cukup dengan `CHUNK_SIZE` dan `TOP_K` yang kecil agar hasilnya tajam. Sebaliknya, modul kuliah atau dokumentasi teknis dengan penjelasan beberapa paragraf membutuhkan `CHUNK_SIZE` mendekati batas model embedding (`120` token untuk MiniLM-L12-v2) dan `TOP_K` sekitar 4 sampai 8 agar rincian penting ikut terbawa. Kebutuhan determinisme juga berbeda: dokumen hukum atau medis lebih aman memakai `temperature = 0.0`, sedangkan ringkasan umum bisa memakai `0.2` sampai `0.3`.

------------------------------------------------------

# Personal Reflection

### Bagian eksperimen mana yang hasilnya paling berbeda dari dugaan kalian?

Hasil `TOP_K = 1` dan `CHUNK_SIZE = 50` paling meleset dari perkiraan awal saya. Saya mengira `TOP_K = 1` masih bisa memberi jawaban sebagian karena skor top-1 cukup tinggi (`0.8376` dan `0.7585`), tetapi kedua pertanyaan malah keluar dengan balasan bahwa jawaban tidak ditemukan. Pada `CHUNK_SIZE = 50`, saya sempat menduga chunk kecil akan membuat pencarian lebih tepat sasaran, padahal skor similarity justru turun dan model keliru menafsirkan angka `3`.

### Parameter mana yang awalnya kalian anggap tidak terlalu penting tetapi ternyata berpengaruh?

`CHUNK_OVERLAP`. Dari angka `chunks_stored`, selisih antara overlap `0` (40 chunk) dan `20` (41 chunk) cuma satu chunk, jadi awalnya tampak sepele. Setelah membandingkan jawaban Pertanyaan 1, ternyata satu chunk tambahan itulah yang menyelamatkan detail `3 request uji coba` pada fase Half-Open agar tidak hilang di batas pemotongan.

### Setelah mengerjakan tugas ini, bagaimana kalian menjelaskan hubungan antara Retrieval dan Generation pada RAG?

Kualitas jawaban di tahap Generation bergantung penuh pada potongan teks yang berhasil dibawa oleh tahap Retrieval. Model sebesar `openai/gpt-oss-120b` tetap gagal menjawab pada `TOP_K = 1` dan keliru menafsirkan angka pada `CHUNK_SIZE = 50` karena konteks yang masuk tidak lengkap. Ketika chunking dan `TOP_K` berhasil membawa konteks yang utuh, barulah parameter Generation seperti `temperature` mengatur seberapa ketat, konsisten, dan terstruktur model merangkai fakta tersebut menjadi jawaban.

### Jika aplikasi ini dikembangkan lebih lanjut, parameter atau bagian apa lagi yang ingin kalian coba?

1. Menambahkan tahap reranking dengan cross-encoder: mengambil 10 sampai 15 chunk dari Qdrant lalu menyaring ulang ke 4 chunk terbaik agar kelengkapan konteks tinggi tanpa membawa banyak potongan berskor rendah ke LLM.
2. Menggabungkan pencarian vektor dengan pencarian kata kunci BM25 (hybrid search) supaya istilah teknis seperti Circuit Breaker, CQRS, mTLS, atau angka ambang batas lebih mudah tertangkap.
3. Mencoba model embedding dengan batas token lebih panjang (misalnya 512 token) serta memperbaiki daftar separator di `chunker.py` agar menggunakan karakter newline aktual (`\n\n` dan `\n`), sehingga pemotongan teks mengikuti batas paragraf.

------------------------------------------------------

# AI Usage

### AI tools yang digunakan

Antigravity (AI Coding Assistant).

### AI digunakan untuk membantu bagian apa?

- Membantu setup awal project (`venv`, instalasi dependency, pembuatan `.env`, dan perbaikan `.gitignore`).
- Membantu membuat PDF modul uji coba (`modul_arsitektur_microservices.pdf`, 5 halaman) serta skrip pemanggilan endpoint lokal (`/ingest` dan `/ask`) agar keempat eksperimen berjalan konsisten terhadap aplikasi FastAPI, Qdrant, dan Groq.
- Membantu merapikan penulisan dan struktur `README.md` berdasarkan log output nyata dari aplikasi.

### Bagian eksperimen mana yang kalian lakukan dan evaluasi sendiri?

- Saya menjalankan keempat eksperimen (`Temperature`, `TOP_K`, `Chunk Size`, dan `Chunk Overlap`) secara nyata pada aplikasi `rag-app` menggunakan API Key Groq pribadi, termasuk menghapus `qdrant_data/` dan melakukan ingestion ulang di setiap pengujian chunking.
- Saya memeriksa langsung seluruh `actual output`, `chunks_stored`, dan `similarity score` dari hasil eksekusi aplikasi, lalu mengevaluasi pemilihan `Final Configuration`, jawaban `Final Questions`, serta catatan `Personal Reflection`.
