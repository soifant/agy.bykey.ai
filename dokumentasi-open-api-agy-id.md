# Dokumentasi Open API (`agy.bykey.ai`)

Dokumentasi ini digunakan oleh skrip eksternal melalui antarmuka `/open/v1` untuk melakukan unggah akun tunggal, unggah akun massal, pemeriksaan status akun, dan otorisasi ulang.

## Informasi Umum

- **Alamat Dasar (Base URL):** `https://agy.bykey.ai/open/v1`
- **Format Permintaan:** Semua permintaan menggunakan `HTTPS + JSON` dengan awalan jalur `/open/v1`. Jalur dan struktur kolom sama dengan Open API Xingxu versi lama, sehingga skrip lama cukup mengganti nama domain.
- **Autentikasi:** Kecuali endpoint pengambilan token, seluruh *header* permintaan wajib menyertakan:
  ```http
  Authorization: Bearer <access_token>
  ```
- **Penanganan Kesalahan Bisnis:** Respons error mengembalikan kolom `error` dan `message` dengan kode status HTTP berikut:
  - `400` — Kesalahan parameter
  - `401` — Token tidak valid atau kedaluwarsa
  - `404` — Sumber daya tidak terlihat atau tidak ditemukan
  - `409` — Konflik status
  - `429` — Pembatasan laju (*rate limit*)
- **Keamanan Data Sensitif:** Jangan pernah menuliskan `access_token`, `refresh_token`, `callback`, atau informasi sensitif lainnya ke dalam log, pelacakan (*analytics*), URL, maupun laporan kesalahan.

---

## Daftar Isi

1. [Dapatkan Token](#1-dapatkan-token)
2. [Opsi Input](#2-opsi-input)
3. [Input Tunggal](#3-input-tunggal)
4. [Unggah Massal](#4-unggah-massal)
5. [Akun & Otorisasi Ulang](#5-akun--otorisasi-ulang)

---

## 1. Dapatkan Token

Gunakan nama pengguna (*username*) dan kata sandi (*password*) login web untuk menukarkannya dengan token Open API. Token berlaku sesuai izin akun dan harus diambil kembali setelah masa berlakunya habis.

### `POST /open/v1/auth/token`

**Deskripsi:** Mendapatkan token akses (*access token*). *Request body* menggunakan akun login platform. Login web dan Open API berbagi waktu tunggu (*cooldown*) kesalahan kata sandi.

#### Parameter Permintaan

| Kolom | Tipe | Wajib | Keterangan |
| :--- | :--- | :---: | :--- |
| `username` | `string` | Ya | Nama pengguna login platform |
| `password` | `string` | Ya | Kata sandi login platform |

#### Contoh Permintaan

```json
{
  "username": "your-platform-user",
  "password": "your-platform-password"
}
```

#### Contoh Respons

```json
{
  "access_token": "<token heksadesimal 64 karakter>",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

#### Catatan
- Permintaan selanjutnya wajib menyertakan *header* `Authorization: Bearer <access_token>`.
- Masa berlaku token adalah `3600` detik (1 jam); panggil kembali endpoint ini setelah kedaluwarsa.
- Jika menerima status `429`, tunggu sesuai *header* respons `Retry-After` sebelum mencoba lagi.

---

## 2. Opsi Input

Sebelum membuat tugas input, baca terlebih dahulu templat (*template*), *batch*, dan status kuota yang tersedia. Nilai templat dan *batch* harus diambil dari elemen `templates[]` yang sama.

### `GET /open/v1/intake/options`

**Deskripsi:** Mengambil daftar templat, *batch*, metode kredensial, status kuota, serta aturan sumber proxy yang tersedia untuk akun saat ini.

#### Contoh Respons

```json
{
  "templates": [
    {
      "templateKey": "agy-json",
      "templateRevision": 1,
      "name": "AGY JSON",
      "credentialTypes": ["AGY_LOGIN", "AGY_REFRESH_TOKEN"],
      "batches": [
        {
          "batchId": "<UUID>",
          "code": "hub_default",
          "name": "Batch Default"
        }
      ]
    }
  ],
  "quota": {
    "canCreate": true,
    "sharedAvailable": null,
    "sharedHeld": 0,
    "dedicatedAvailable": null,
    "nextClaimAt": null
  },
  "catalogueStale": false,
  "proxySourceControl": "unrestricted",
  "batchProxySourceControl": "unrestricted"
}
```

#### Catatan
- Jika `quota.canCreate` bernilai `false`, panggil endpoint `POST /open/v1/intake/quota/claim` terlebih dahulu.
- Jika `templates` kosong (`[]`), artinya saat ini tidak ada templat atau *batch* yang tersedia (misalnya penerimaan akun sedang dihentikan sementara).
- Jika `catalogueStale` bernilai `true`, berarti katalog *upstream* sedang tidak tersedia sementara dan data yang dikembalikan berasal dari *cache*.

---

### `POST /open/v1/intake/quota/claim`

**Deskripsi:** Mengklaim kuota input saat `quota.canCreate` bernilai `false`. Percobaan ulang dengan `requestId` yang sama akan mengembalikan hasil yang sama.

#### Parameter Permintaan

| Kolom | Tipe | Wajib | Keterangan |
| :--- | :--- | :---: | :--- |
| `requestId` | `string(uuid)` | Ya | Kunci idempotensi |

#### Contoh Permintaan

```json
{
  "requestId": "6f9619ff-8b86-d011-b42d-00c04fc964ff"
}
```

#### Contoh Respons

```json
{
  "quota": {
    "canCreate": true,
    "sharedAvailable": null,
    "sharedHeld": 0,
    "dedicatedAvailable": null
  }
}
```

---

## 3. Input Tunggal

Alur kerja input tunggal sama dengan unggah akun melalui web:
1. Buat tugas input (`POST /open/v1/intake/jobs`).
2. Lakukan otorisasi atau kirim kredensial sesuai daftar tindakan pada `availableActions`.
3. Lakukan *polling* status tugas hingga `state` mencapai `completed`.

---

### `POST /open/v1/intake/jobs`

**Deskripsi:** Membuat tugas input akun tunggal. Mendukung dua metode: Otorisasi Google (`AGY_LOGIN`) dan JSON Akun (`AGY_REFRESH_TOKEN`). Mengembalikan kode `202` jika berhasil diterima.

#### Parameter Permintaan

| Kolom | Tipe | Wajib | Keterangan |
| :--- | :--- | :---: | :--- |
| `email` | `string` | Ya | Alamat email valid, maks. 254 karakter |
| `templateKey` | `string` | Ya | Diambil dari respons `options` |
| `templateRevision` | `integer` | Ya | Diambil dari respons `options`, bernilai `>= 1` |
| `batchId` | `string(uuid)` | Ya | Diambil dari `batches` pada templat yang sama |
| `clientSubmissionId` | `string` | Ya | 1–128 karakter, unik per pengguna, untuk idempotensi |
| `credentialType` | `string` | Tidak | `AGY_LOGIN` (default) atau `AGY_REFRESH_TOKEN` |
| `antigravityAccount` | `object` | Kondisional | Wajib untuk metode JSON akun; berisi `email` dan `refresh_token` |
| `randomProxy` / `proxyId` / `proxyUrl` | `boolean` / `integer` / `string` | Tidak | Pilih salah satu; jika dikosongkan, proxy dialokasikan secara acak |

#### Contoh Permintaan — Otorisasi Google (`AGY_LOGIN`)

```json
{
  "email": "member@example.com",
  "templateKey": "agy-json",
  "templateRevision": 1,
  "batchId": "<UUID>",
  "clientSubmissionId": "703c1a5e-1726-4c36-9487-6a1b2c3d4e5f",
  "credentialType": "AGY_LOGIN"
}
```

#### Contoh Permintaan — JSON Akun (`AGY_REFRESH_TOKEN`)

```json
{
  "email": "member@example.com",
  "templateKey": "agy-json",
  "templateRevision": 1,
  "batchId": "<UUID>",
  "clientSubmissionId": "703c1a5e-1726-4c36-9487-6a1b2c3d4e60",
  "credentialType": "AGY_REFRESH_TOKEN",
  "antigravityAccount": {
    "email": "member@example.com",
    "refresh_token": "<refresh_token asli hasil ekspor agy CLI>"
  },
  "randomProxy": true
}
```

#### Contoh Respons

```json
{
  "item": {
    "jobId": "<UUID>",
    "accountId": null,
    "email": "member@example.com",
    "serial": "20261212_000001",
    "state": "preparing",
    "credentialType": "AGY_LOGIN",
    "credentialReplacementVersion": null,
    "availableActions": ["authorize"],
    "authorizationUrl": null,
    "verificationUrl": null,
    "errorCode": null,
    "message": null,
    "createdAt": "2026-12-12T00:00:00.000Z",
    "updatedAt": "2026-12-12T00:00:05.000Z"
  }
}
```

#### Catatan
- `clientSubmissionId` yang sama dengan parameter yang sama akan mengembalikan tugas yang sama; jika parameter diubah, akan mengembalikan `409 idempotency_conflict`.
- `refresh_token` harus berupa nilai asli hasil ekspor dari `agy CLI`, jangan gunakan token yang diawali `ya29.`.

---

### `GET /open/v1/intake/jobs/{jobId}`

**Deskripsi:** Melakukan *polling* status tugas. Struktur respons sama dengan objek `item` pada endpoint pembuatan tugas. Disarankan memeriksa setiap 3–5 detik sekali.

#### Catatan
- Jika `state` bernilai `finalizing`, lanjutkan *polling*; `completed` menandakan akun telah masuk ke *pool*.
- Jika `verificationUrl` memiliki nilai, ingatkan pemilik akun untuk menyelesaikan verifikasi tambahan Google.

---

### `POST /open/v1/intake/jobs/{jobId}/refresh`

**Deskripsi:** Menyegarkan dan membaca progres terbaru secara aktif tanpa memicu otorisasi atau percobaan ulang. *Request body* boleh berupa `{}`.

---

### `POST /open/v1/intake/jobs/{jobId}/authorize`

**Deskripsi:** Memulai proses otorisasi Google. Dipanggil saat `availableActions` mengandung `authorize`. Setelah itu, lakukan *polling* untuk mendapatkan `authorizationUrl` dan berikan kepada pemilik akun untuk dibuka.

---

### `POST /open/v1/intake/jobs/{jobId}/callback`

**Deskripsi:** Mengirimkan hasil *callback* otorisasi setelah pemilik akun menyelesaikan login Google.

#### Parameter Permintaan

| Kolom | Tipe | Wajib | Keterangan |
| :--- | :--- | :---: | :--- |
| `callback` | `string` | Ya | URL *callback* lengkap atau pasangan `code` & `state`, maks. 16384 karakter |

#### Contoh Permintaan

```json
{
  "callback": "https://.../callback?code=...&state=..."
}
```

---

### `POST /open/v1/intake/jobs/{jobId}/credentials`

**Deskripsi:** Mengganti kredensial JSON akun. Dipanggil saat `availableActions` mengandung `credentials`. Alamat email harus sama dengan tugas aslinya.

#### Contoh Permintaan

```json
{
  "expectedVersion": 7,
  "antigravityAccount": {
    "email": "member@example.com",
    "refresh_token": "<refresh_token baru>"
  }
}
```

#### Catatan
- Isi `expectedVersion` dengan nilai `credentialReplacementVersion` saat ini; jika sudah kedaluwarsa akan mengembalikan `409 job_changed`.

---

### `POST /open/v1/intake/jobs/{jobId}/check`

**Deskripsi:** Melakukan verifikasi ulang. Dipanggil saat `availableActions` mengandung `check`, tanpa *request body*.

---

### `POST /open/v1/intake/jobs/{jobId}/retry`

**Deskripsi:** Mempersiapkan ulang tugas. Dipanggil saat `availableActions` mengandung `retry`, tanpa *request body*. Jangan mencoba ulang terus-menerus jika mengembalikan `409 creation_unresolved`.

---

## 4. Unggah Massal

Mengirimkan array JSON akun sebanyak 1–500 baris sekaligus (ukuran total `<= 2 MiB`). Kode respons `202` hanya menandakan permintaan diterima; hasil akhir tetap harus dikonfirmasi per baris.

### `POST /open/v1/intake/batches`

**Deskripsi:** Membuat tugas input massal. Jika mengirim ulang *batch* yang sama, gunakan kembali `requestId` dan parameter yang sama.

#### Parameter Permintaan

| Kolom | Tipe | Wajib | Keterangan |
| :--- | :--- | :---: | :--- |
| `requestId` | `string(uuid)` | Ya | Kunci idempotensi untuk permintaan massal ini |
| `templateKey` | `string` | Ya | Diambil dari respons `options` |
| `templateRevision` | `integer` | Ya | Diambil dari respons `options` |
| `batchId` | `string(uuid)` | Ya | Diambil dari templat yang sama |
| `accounts` | `array` | Ya | 1–500 baris berisi `email`, `refresh_token`, dan opsional `proxy_url` |

#### Contoh Permintaan

```json
{
  "requestId": "<UUID permintaan massal ini>",
  "templateKey": "agy-json",
  "templateRevision": 1,
  "batchId": "<UUID>",
  "accounts": [
    {
      "email": "first@example.com",
      "refresh_token": "<kredensial akun pertama>",
      "proxy_url": "socks5://user:password@proxy.example.com:1080"
    },
    {
      "email": "second@example.com",
      "refresh_token": "<kredensial akun kedua>"
    }
  ]
}
```

#### Contoh Respons

```json
{
  "id": "<UUID tugas massal>"
}
```

#### Catatan
- Jika `proxy_url` tidak disertakan atau dikosongkan, proxy akan dialokasikan secara acak; format yang tidak valid hanya akan menggagalkan baris tersebut.
- Jika `batchProxySourceControl` bernilai `supplier_address_only`, setiap baris wajib menyertakan `proxy_url`; jika tidak, API akan mengembalikan `409 intake_rules_changed`.

---

### `GET /open/v1/intake/batches/{batchId}`

**Deskripsi:** Memeriksa progres input massal. Mengembalikan `row`, `email`, `state`, `jobId`, dan `message` untuk setiap baris sesuai urutan input.

#### Contoh Respons

```json
{
  "items": [
    {
      "row": 1,
      "email": "first@example.com",
      "state": "queued",
      "jobId": null,
      "message": null
    }
  ]
}
```

#### Catatan
- Baris dengan status `queued` atau `dispatching` mungkin belum memiliki `jobId`. Setelah `jobId` tersedia, lanjutkan pemantauan melalui endpoint tugas tunggal (`GET /open/v1/intake/jobs/{jobId}`).

---

## 5. Akun & Otorisasi Ulang

Digunakan untuk memeriksa akun yang sudah masuk ke *pool*. Jika `canReauthorize` bernilai `true`, lakukan proses otorisasi ulang dengan alur interaksi yang sama seperti input akun tunggal.

---

### `GET /open/v1/accounts`

**Deskripsi:** Mengambil daftar akun yang telah masuk ke *pool*. Mengembalikan `items`, `total`, `page`, dan `pageSize` (default 20 per halaman, maksimal 100).

#### Parameter Query

| Kolom | Tipe | Wajib | Keterangan |
| :--- | :--- | :---: | :--- |
| `page` | `integer` | Tidak | Nomor halaman, default `1` |
| `pageSize` | `integer` | Tidak | Jumlah data per halaman (`1–100`), default `20` |
| `reauthorizable` | `boolean` | Tidak | `true` / `false`; menyaring akun yang dapat diotorisasi ulang |

#### Contoh Permintaan

```http
GET /open/v1/accounts?page=1&pageSize=20&reauthorizable=true
```

---

### `GET /open/v1/accounts/{accountId}/status`

**Deskripsi:** Memeriksa status akun. Objek `item` berisi ID akun, email, nomor seri, `runtimeStatus`, `deliveryState`, `canReauthorize`, dan `syncedAt`.

---

### `GET /open/v1/accounts/{accountId}/reauth`

**Deskripsi:** Membaca status otorisasi ulang untuk melihat `credentialType`, `state`, dan `availableActions`. Langkah lanjutan mengikuti alur input akun tunggal.

---

### `POST /open/v1/accounts/{accountId}/reauth/refresh`

**Deskripsi:** Memaksa pembacaan ulang status otorisasi ulang dengan mengabaikan status gagal lokal dan membaca langsung dari *upstream*.

---

### `POST /open/v1/accounts/{accountId}/reauth/authorize`

**Deskripsi:** Memulai otorisasi Google untuk akun bertipe `AGY_LOGIN`. Dipanggil saat `availableActions` mengandung `authorize`, lalu lakukan *polling* `GET /reauth` untuk mengambil `authorizationUrl`.

---

### `POST /open/v1/accounts/{accountId}/reauth/callback`

**Deskripsi:** Mengirimkan *callback* otorisasi ulang.

#### Contoh Permintaan

```json
{
  "callback": "<konten callback>"
}
```

---

### `POST /open/v1/accounts/{accountId}/reauth/credentials`

**Deskripsi:** Mengganti JSON akun untuk akun bertipe `AGY_REFRESH_TOKEN`. Kirimkan `antigravityAccount` dengan email yang sama beserta `expectedVersion` terbaru.

---

### `POST /open/v1/accounts/{accountId}/reauth/check`

**Deskripsi:** Melakukan verifikasi ulang pada proses otorisasi ulang. Dipanggil saat `availableActions` mengandung `check`.

---

### `POST /open/v1/accounts/{accountId}/reauth/retry`

**Deskripsi:** Mencoba ulang proses otorisasi ulang akun. Dipanggil saat `availableActions` mengandung `retry`.
