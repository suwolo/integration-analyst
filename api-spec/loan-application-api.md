# Loan Application API - PT. XYZ

**Versi:** 1.0.0  
**OpenAPI:** 3.1.0  
**Ringkasan:** Fitur Pengajuan Pinjaman (produk, simulasi, pengajuan, status, pembatalan, pencairan).

Spesifikasi fitur **Pengajuan Pinjaman** pada aplikasi pinjaman online PT. XYZ.
Dimiliki oleh **Loan Service**; diakses mobile app lewat API Gateway.

## Alur singkat

1. `GET /loan-products` - tampilkan produk dan batasnya.
2. `POST /loan-simulations` - hitung cicilan (sinkron, tanpa menyimpan data).
3. `POST /loan-applications` - ajukan pinjaman. Respons **202**, proses scoring berjalan asinkron.
4. `GET /loan-applications/{applicationId}` - pantau status (polling atau lewat push notification).
5. Setelah `APPROVED`, pencairan diproses CBS Adapter; status menjadi `DISBURSING` lalu `DISBURSED`.

## Standar umum

- Format JSON UTF-8, field `camelCase`, waktu ISO 8601 UTC, nominal Rupiah dalam integer.
- POST yang mengubah data wajib membawa header `Idempotency-Key` (UUID). Key yang sama dengan payload
  berbeda menghasilkan `409 IDEMPOTENCY_CONFLICT`. Key disimpan 24 jam.
- Semua respons membawa `X-Trace-Id`; semua error memakai skema `Error` dan memuat `traceId`.
- Klien harus mengabaikan field yang tidak dikenal (backward compatibility).
- Data sensitif (nomor rekening) tidak pernah dikembalikan utuh; selalu dalam bentuk masking.

## 1. Informasi Layanan

- **Production:** `https://api.xyz.co.id/v1`
- **Staging (CBS sandbox):** `https://api-stg.xyz.co.id/v1`

### Kontak

- **Nama:** Tim Integrasi PT. XYZ
- **Email:** integration@xyz.co.id
- **Lisensi:** Proprietary

## 2. Autentikasi dan Standar Umum

- Keamanan default: `bearerAuth`
- Format payload: JSON UTF-8.
- Nama field menggunakan `camelCase`.
- Waktu menggunakan ISO 8601 UTC.
- Nominal Rupiah menggunakan integer tanpa desimal.
- Semua respons membawa header `X-Trace-Id`; seluruh error memuat `traceId`.
- POST yang mengubah data wajib menggunakan `Idempotency-Key` (UUID), kecuali operasi yang tidak mengubah data.
- Idempotency key berlaku 24 jam; key sama dengan payload berbeda menghasilkan `409 IDEMPOTENCY_CONFLICT`.
- Klien harus mengabaikan field yang tidak dikenal untuk menjaga backward compatibility.
- Nomor rekening tidak pernah dikembalikan secara utuh dan selalu dimasking.

## 3. Daftar Endpoint

### GET `/loan-products`

**Daftar produk pinjaman**

- **Tag:** Loan Products
- **Operation ID:** `listLoanProducts`

Mengembalikan produk aktif beserta batas nominal, tenor, bunga, dan biaya. Dapat di-cache klien (lihat `Cache-Control`).

**Respons:**

- **`200`:** Daftar produk.
  - Schema: `object`
- **`401`:** Referensi `#/components/responses/Unauthorized`
- **`429`:** Referensi `#/components/responses/TooManyRequests`
- **`503`:** Referensi `#/components/responses/ServiceUnavailable`

### POST `/loan-simulations`

**Simulasi cicilan**

- **Tag:** Loan Simulations
- **Operation ID:** `simulateLoan`

Menghitung cicilan bulanan, biaya, dan total pembayaran. Tidak mengubah data sehingga tidak memerlukan `Idempotency-Key`.

**Request body:** Wajib

- Content-Type: `application/json`
- Schema: `#/components/schemas/LoanSimulationRequest`

**Contoh request (enamBulan):**

```json
{
  "amount": 6000000,
  "tenorMonths": 6
}
```

**Respons:**

- **`200`:** Hasil simulasi.
  - Schema: `#/components/schemas/LoanSimulation`

  Contoh (enamBulan):

```json
{
  "amount": 6000000,
  "tenorMonths": 6,
  "interestRatePerMonth": 2.0,
  "adminFee": 50000,
  "monthlyInstallment": 1120000,
  "totalInterest": 720000,
  "totalRepayment": 6720000,
  "disbursedAmount": 5950000
}
```

- **`400`:** Referensi `#/components/responses/BadRequest`
- **`401`:** Referensi `#/components/responses/Unauthorized`
- **`422`:** Referensi `#/components/responses/BusinessRuleViolation`
- **`429`:** Referensi `#/components/responses/TooManyRequests`

### POST `/loan-applications`

**Ajukan pinjaman**

- **Tag:** Loan Applications
- **Operation ID:** `createLoanApplication`

Membuat pengajuan baru dengan status `SUBMITTED`. Respons **202 Accepted** karena scoring dan approval
diproses asinkron (event `loan.application.submitted`).

**Prasyarat:** KYC pengguna `VERIFIED` dan tidak ada pinjaman/pengajuan aktif.

**Idempotensi:** retry dengan `Idempotency-Key` dan payload yang sama mengembalikan respons pertama
(tanpa membuat pengajuan baru).

**Parameter:**

| Nama                                     | Lokasi    | Wajib | Keterangan                      |
| ---------------------------------------- | --------- | ----: | ------------------------------- |
| `#/components/parameters/IdempotencyKey` | Referensi |     - | Lihat bagian Parameter Komponen |

**Request body:** Wajib

- Content-Type: `application/json`
- Schema: `#/components/schemas/LoanApplicationRequest`

**Contoh request (modalUsaha):**

```json
{
  "amount": 6000000,
  "tenorMonths": 6,
  "purpose": "MODAL_USAHA",
  "disbursementAccount": {
    "bankCode": "BCA",
    "accountNumber": "1234567890",
    "accountName": "Budi Santoso"
  },
  "consent": {
    "termsAccepted": true,
    "dataSharingAccepted": true
  }
}
```

**Respons:**

- **`202`:** Pengajuan diterima dan sedang diproses.
  - Schema: `#/components/schemas/LoanApplication`

  Contoh (diterima):

```json
{
  "applicationId": "LA-20261202-000123",
  "status": "SUBMITTED",
  "amount": 6000000,
  "tenorMonths": 6,
  "purpose": "MODAL_USAHA",
  "disbursementAccount": {
    "bankCode": "BCA",
    "accountNumberMasked": "******7890",
    "accountName": "Budi Santoso"
  },
  "createdAt": "2026-12-02T03:15:00Z",
  "updatedAt": "2026-12-02T03:15:00Z"
}
```

- **`400`:** Referensi `#/components/responses/BadRequest`
- **`401`:** Referensi `#/components/responses/Unauthorized`
- **`403`:** KYC belum terverifikasi.
  - Schema: `#/components/schemas/Error`

  Contoh:

```json
{
  "code": "KYC_NOT_VERIFIED",
  "message": "Verifikasi identitas belum selesai",
  "traceId": "3f1c9b7a2d"
}
```

- **`409`:** Konflik, yaitu pinjaman aktif sudah ada atau `Idempotency-Key` dipakai dengan payload berbeda.
  - Schema: `#/components/schemas/Error`

  Contoh (pinjamanAktif):

```json
{
  "code": "ACTIVE_LOAN_EXISTS",
  "message": "Masih ada pinjaman atau pengajuan yang aktif",
  "traceId": "3f1c9b7a2d"
}
```

Contoh (idempotencyBentrok):

```json
{
  "code": "IDEMPOTENCY_CONFLICT",
  "message": "Idempotency-Key sudah dipakai dengan payload berbeda",
  "traceId": "3f1c9b7a2d"
}
```

- **`422`:** Referensi `#/components/responses/BusinessRuleViolation`
- **`429`:** Referensi `#/components/responses/TooManyRequests`
- **`503`:** Referensi `#/components/responses/ServiceUnavailable`

### GET `/loan-applications`

**Daftar pengajuan milik pengguna**

- **Tag:** Loan Applications
- **Operation ID:** `listLoanApplications`

Hanya mengembalikan pengajuan milik pengguna pada JWT (`sub`). Urutan terbaru lebih dulu.

**Parameter:**

| Nama                           | Lokasi    | Wajib | Keterangan                      |
| ------------------------------ | --------- | ----: | ------------------------------- |
| `#/components/parameters/Page` | Referensi |     - | Lihat bagian Parameter Komponen |
| `#/components/parameters/Size` | Referensi |     - | Lihat bagian Parameter Komponen |
| `status`                       | query     | Tidak | Filter berdasarkan status.      |

**Respons:**

- **`200`:** Daftar pengajuan.
  - Schema: `object`
- **`400`:** Referensi `#/components/responses/BadRequest`
- **`401`:** Referensi `#/components/responses/Unauthorized`
- **`429`:** Referensi `#/components/responses/TooManyRequests`

### GET `/loan-applications/{applicationId}`

**Status dan detail pengajuan**

- **Tag:** Loan Applications
- **Operation ID:** `getLoanApplication`

Memverifikasi kepemilikan terhadap `sub` JWT. Pengajuan milik orang lain mengembalikan `404` (bukan `403`) agar keberadaan data tidak bocor.

**Parameter:**

| Nama                                    | Lokasi    | Wajib | Keterangan                      |
| --------------------------------------- | --------- | ----: | ------------------------------- |
| `#/components/parameters/ApplicationId` | Referensi |     - | Lihat bagian Parameter Komponen |

**Respons:**

- **`200`:** Detail pengajuan.
  - Schema: `#/components/schemas/LoanApplicationDetail`

  Contoh (disetujui):

```json
{
  "applicationId": "LA-20261202-000123",
  "status": "DISBURSING",
  "amount": 6000000,
  "tenorMonths": 6,
  "purpose": "MODAL_USAHA",
  "disbursementAccount": {
    "bankCode": "BCA",
    "accountNumberMasked": "******7890",
    "accountName": "Budi Santoso"
  },
  "createdAt": "2026-12-02T03:15:00Z",
  "updatedAt": "2026-12-02T03:17:40Z",
  "approvedAmount": 6000000,
  "interestRatePerMonth": 2.0,
  "adminFee": 50000,
  "monthlyInstallment": 1120000,
  "loanId": null,
  "rejectionReasonCode": null,
  "statusHistory": [
    {
      "status": "SUBMITTED",
      "at": "2026-12-02T03:15:00Z"
    },
    {
      "status": "UNDER_REVIEW",
      "at": "2026-12-02T03:15:02Z"
    },
    {
      "status": "APPROVED",
      "at": "2026-12-02T03:17:30Z"
    },
    {
      "status": "DISBURSING",
      "at": "2026-12-02T03:17:40Z"
    }
  ]
}
```

- **`401`:** Referensi `#/components/responses/Unauthorized`
- **`404`:** Referensi `#/components/responses/NotFound`
- **`429`:** Referensi `#/components/responses/TooManyRequests`

### POST `/loan-applications/{applicationId}/cancel`

**Batalkan pengajuan**

- **Tag:** Loan Applications
- **Operation ID:** `cancelLoanApplication`

Hanya boleh saat status `SUBMITTED` atau `UNDER_REVIEW`. Status lain mengembalikan `409 INVALID_STATE`.

**Parameter:**

| Nama                                     | Lokasi    | Wajib | Keterangan                      |
| ---------------------------------------- | --------- | ----: | ------------------------------- |
| `#/components/parameters/ApplicationId`  | Referensi |     - | Lihat bagian Parameter Komponen |
| `#/components/parameters/IdempotencyKey` | Referensi |     - | Lihat bagian Parameter Komponen |

**Request body:** Opsional

- Content-Type: `application/json`
- Schema tersedia.

**Respons:**

- **`200`:** Pengajuan dibatalkan.
  - Schema: `#/components/schemas/LoanApplication`
- **`401`:** Referensi `#/components/responses/Unauthorized`
- **`404`:** Referensi `#/components/responses/NotFound`
- **`409`:** Status saat ini tidak mengizinkan pembatalan, atau `Idempotency-Key` bentrok.
  - Schema: `#/components/schemas/Error`

  Contoh:

```json
{
  "code": "INVALID_STATE",
  "message": "Pengajuan berstatus APPROVED tidak dapat dibatalkan",
  "traceId": "3f1c9b7a2d"
}
```

- **`429`:** Referensi `#/components/responses/TooManyRequests`

### POST `/internal/cbs/disbursements`

**Minta pencairan ke Core Banking (internal)**

- **Tag:** Internal
- **Operation ID:** `requestDisbursement`

Dipanggil Loan Service / Service Worker ke CBS Adapter setelah pengajuan `APPROVED`
(event `loan.disbursement.requested`). Idempoten berdasarkan `referenceNo`; pemanggilan ulang
dengan `referenceNo` sama tidak membuat transfer ganda.
Hasil akhir dikirim lewat webhook `disbursementResult` dan event `cbs.disbursement.completed/failed`.

**Request body:** Wajib

- Content-Type: `application/json`
- Schema: `#/components/schemas/DisbursementRequest`

**Respons:**

- **`202`:** Permintaan diterima CBS Adapter.
  - Schema: `object`
- **`401`:** Referensi `#/components/responses/Unauthorized`
- **`409`:** `referenceNo` sudah diproses dengan payload berbeda.
  - Schema: `#/components/schemas/Error`
- **`503`:** Referensi `#/components/responses/ServiceUnavailable`

## 4. Webhook

### POST `disbursementResult`

**Callback hasil pencairan dari CBS**

Dikirim CBS ke CBS Adapter. Wajib membalas `200` maksimal 5 detik.
Verifikasi: `X-Signature` (HMAC-SHA256 atas raw body), `X-Timestamp` (toleransi 5 menit),
dan idempoten berdasarkan `eventId`. Callback hilang ditutup dengan polling
`GET /internal/cbs/disbursements/{referenceNo}` oleh Service Worker.

- **Keamanan:** `[{'webhookSignature': []}]`

**Parameter:**

- `X-Timestamp` (header, wajib):

**Request body (application/json):**

- Schema: `#/components/schemas/DisbursementResultEvent`

Contoh (berhasil):

```json
{
  "eventId": "7f9a2c1e-3d4b-4c6a-9d11-2b8e5f0a1c77",
  "referenceNo": "DSB-LA-20261202-000123",
  "status": "SUCCESS",
  "amount": 5950000,
  "cbsTransactionId": "CBS-88120045",
  "processedAt": "2026-12-02T03:18:10Z"
}
```

**Respons:**

- **`200`:** Callback diterima (juga untuk `eventId` duplikat).
- **`401`:** Signature atau timestamp tidak valid.
