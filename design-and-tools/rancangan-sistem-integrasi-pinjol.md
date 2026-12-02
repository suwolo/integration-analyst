# Rancangan Sistem Integrasi – Aplikasi Pinjaman Online PT. XYZ

|             |                             |
| ----------- | --------------------------- |
| **Dokumen** | Integration Design Document |
| **Versi**   | 1.0 (Draft)                 |
| **Penulis** | Integration Analyst         |
| **Tanggal** | 2 Desember 2026             |
| **Status**  | Untuk review                |

---

## 1. Latar Belakang & Tujuan

PT. XYZ (fintech) akan meluncurkan aplikasi mobile pinjaman online untuk menjangkau pengguna yang lebih luas. Dokumen ini merancang **bagaimana komponen pada diagram teknis** (Spring Boot microservices, Service Worker, SOA, Core Banking System, OpenAPI 3.1, Kibana, Jenkins) **diintegrasikan** menjadi satu sistem yang aman, andal, dan mudah dioperasikan.

**Tujuan integrasi**

1. Mobile app dapat mengajukan, memantau, dan melunasi pinjaman secara real-time.
2. Pencairan dan pembayaran tercatat konsisten di Core Banking System (CBS).
3. Setiap integrasi memiliki kontrak yang jelas (OpenAPI 3.1) dan dapat diuji otomatis.
4. Seluruh transaksi dapat ditelusuri end-to-end (audit & observability).
5. Perubahan dapat dirilis cepat dan aman lewat CI/CD.

## 2. Ruang Lingkup & Asumsi

**Dalam lingkup:** onboarding & KYC, simulasi, pengajuan, credit scoring, approval, pencairan, penagihan & pembayaran cicilan, notifikasi.

**Di luar lingkup:** desain UI mobile, model credit scoring detail, penagihan oleh pihak ketiga.

**Asumsi** (diagram tidak memuat garis relasi, sehingga berikut adalah interpretasi):

| #   | Asumsi                                                                                                         |
| --- | -------------------------------------------------------------------------------------------------------------- |
| A1  | Tiga ikon Spring pada diagram merepresentasikan tiga microservice inti: **User/KYC**, **Loan**, **Payment**.   |
| A2  | _Service Worker_ adalah proses background yang memproses event/job secara asinkron.                            |
| A3  | SOA berperan sebagai prinsip desain: service _loosely coupled_, reusable, berkomunikasi lewat kontrak.         |
| A4  | CBS adalah sistem eksternal/legacy yang diakses lewat API, SOAP, atau MQ melalui sebuah adapter.               |
| A5  | Kibana dipakai bersama stack Elastic (Elasticsearch + Beats/Logstash) untuk log.                               |
| A6  | Message broker (Kafka) belum ada di diagram dan **ditambahkan** sebagai rekomendasi untuk komunikasi asinkron. |
| A7  | Regulasi yang berlaku: OJK, UU PDP, dan standar keamanan data keuangan.                                        |

## 3. Arsitektur Target

![alt text](image.png)

**Prinsip arsitektur**

- **API-first:** kontrak OpenAPI 3.1 ditulis sebelum kode.
- **Sinkron untuk interaksi pengguna, asinkron untuk proses berat** (scoring, pencairan, notifikasi).
- **Isolasi sistem legacy:** CBS hanya diakses lewat satu adapter (Anti-Corruption Layer), sehingga perubahan CBS tidak menjalar ke service lain.
- **Database per service**, tidak ada akses langsung antar database.
- **Observable by default:** setiap request membawa `traceId`.

## 4. Pemetaan Komponen Diagram ke Peran Sistem

| Komponen Diagram        | Peran dalam Rancangan                                                         | Teknologi / Catatan                                 |
| ----------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------- |
| Spring Boot (3 service) | Logika bisnis: User/KYC, Loan, Payment                                        | Spring Boot, Spring Cloud, PostgreSQL per service   |
| Service Worker          | Job asinkron: credit scoring, notifikasi, jadwal tagihan, rekonsiliasi, retry | Spring Boot worker, consumer Kafka, Quartz/ShedLock |
| SOA                     | Prinsip desain & lapisan integrasi (kontrak, reuse, loose coupling)           | Adapter + event bus, bukan ESB monolitik            |
| Core Banking System     | _System of record_ untuk rekening, saldo, pencairan, pelunasan                | Diakses via CBS Adapter                             |
| OpenAPI 3.1             | Kontrak API untuk semua service dan mitra                                     | Repo spec terpusat, linting (Spectral), mock server |
| Kibana                  | Pencarian log, dashboard, alerting, audit                                     | Elasticsearch + Filebeat, APM opsional              |
| Jenkins                 | CI/CD: build, test, scan, deploy                                              | Pipeline as code (Jenkinsfile)                      |

## 5. Deskripsi Tools & Teknologi

Bagian ini menjelaskan setiap teknologi pada diagram (dan pendukung yang direkomendasikan), apa fungsinya, serta untuk apa dipakai pada aplikasi pinjol.

| Tools                                   | Deskripsi                                                                                                                                                  | Kegunaan di Sistem Pinjol                                                                                                                                                          | Alasan Dipilih                                                                                         |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Spring Boot**                         | Framework Java untuk membangun aplikasi/microservice siap produksi dengan konfigurasi minimal (embedded server, auto-configuration, Actuator).             | Dasar implementasi **User & KYC, Loan, Payment Service**, **Service Worker**, dan **CBS Adapter**. Mengekspos REST API, mengakses database, dan mengonsumsi/mempublikasikan event. | Ekosistem matang, dukungan keamanan dan transaksi kuat, banyak talenta, cocok untuk sistem keuangan.   |
| **Spring Cloud**                        | Kumpulan library pola microservices di atas Spring Boot: gateway, config server, service discovery, resilience.                                            | **Spring Cloud Gateway** sebagai API Gateway; **Config Server** untuk konfigurasi terpusat; integrasi load balancing antar service.                                                | Standardisasi cara service berkomunikasi dan dikonfigurasi.                                            |
| **Service Worker**                      | Komponen _background processing_: aplikasi terpisah yang menjalankan job asinkron dan terjadwal (bukan service worker browser).                            | Credit scoring, pengiriman notifikasi, penjadwalan pengingat jatuh tempo, perhitungan denda, retry pencairan, dan rekonsiliasi harian.                                             | Menjaga API tetap cepat; proses berat tidak memblokir request pengguna.                                |
| **SOA (Service Oriented Architecture)** | Gaya arsitektur: fungsi bisnis dipecah menjadi service independen yang berkomunikasi lewat kontrak yang terdefinisi.                                       | Prinsip desain keseluruhan: tiap domain (KYC, Loan, Payment) menjadi service yang _loosely coupled_ dan reusable, serta lapisan adapter untuk sistem eksternal.                    | Memudahkan integrasi banyak sistem (CBS, Dukcapil, bank) dan pengembangan paralel antar tim.           |
| **Core Banking System (CBS)**           | Sistem inti lembaga keuangan yang mengelola rekening, saldo, transaksi, dan pembukuan.                                                                     | _System of record_ keuangan: pencairan dana ke nasabah, posting pembayaran cicilan, jurnal akuntansi, dan data mutasi untuk rekonsiliasi.                                          | Sumber kebenaran data finansial; tidak boleh diduplikasi oleh aplikasi.                                |
| **OpenAPI 3.1**                         | Standar spesifikasi kontrak REST API (YAML/JSON) yang terbaca manusia dan mesin; v3.1 selaras penuh dengan JSON Schema 2020-12 serta mendukung `webhooks`. | Kontrak API mobile ↔ backend dan antar service; basis dokumentasi (Swagger UI), mock server, generator client/server, dan contract test di pipeline.                               | Satu sumber kebenaran API; mencegah salah paham antar tim dan mendeteksi _breaking change_ lebih awal. |
| **Kibana**                              | Antarmuka visualisasi dan pencarian untuk Elasticsearch (bagian dari Elastic Stack).                                                                       | Mencari log berdasarkan `traceId`, membuat dashboard bisnis dan teknis, alerting, dan bukti audit transaksi.                                                                       | Memudahkan troubleshooting lintas service dan pemantauan real-time.                                    |
| **Jenkins**                             | Server otomasi open-source untuk CI/CD dengan pipeline as code (`Jenkinsfile`) dan banyak plugin.                                                          | Otomatis lint OpenAPI, build, unit/contract test, security scan, build image, deploy ke staging/production, dan rollback.                                                          | Fleksibel, dapat di-host sendiri (penting bagi data/regulasi keuangan), ekosistem plugin luas.         |
