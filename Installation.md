# Installation

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

### Requirements

- PHP 8.0+ (7.4 is not supported: `src/` uses `match` and `?->`)
- `guzzlehttp/guzzle` ^7.8
- `illuminate/config`, `illuminate/database`, `illuminate/support` ^8.0–^13.0 (required by the package; the
  Laravel service provider is optional)
- `jeroenzwart/laravel-csv-seeder` ^1.6, `phpseclib/phpseclib` ^3.0, `vlucas/phpdotenv` ^5.5

### Install

```bash
composer require ivanwilliammd/satusehat-integration
```

### Laravel setup

#### 1. Publish the config

```bash
php artisan vendor:publish --provider="Satusehat\Integration\SatusehatIntegrationServiceProvider"
```

This creates `config/satusehatintegration.php`.

#### 2. Environment variables

```env
# Environment (DEV | STG | PROD)
SATUSEHAT_ENV=DEV

# DEV
SATUSEHAT_BASE_URL_DEV=https://api-satusehat-dev.dto.kemkes.go.id
CLIENTID_DEV=your_client_id_here
CLIENTSECRET_DEV=your_client_secret_here
ORGID_DEV=your_org_id_here

# STG
SATUSEHAT_BASE_URL_STG=https://api-satusehat-stg.dto.kemkes.go.id
CLIENTID_STG=your_client_id_here
CLIENTSECRET_STG=your_client_secret_here
ORGID_STG=your_org_id_here

# PROD
SATUSEHAT_BASE_URL_PROD=https://api-satusehat.kemkes.go.id
CLIENTID_PROD=your_client_id_here
CLIENTSECRET_PROD=your_client_secret_here
ORGID_PROD=your_org_id_here

# Optional: override the config programmatically (bypasses env vars)
# SATUSEHAT_PARAMETER_OVERRIDE=true

# Transaction logging
SATUSEHAT_LOG_ENABLED=true
SATUSEHAT_LOG_USER_ID=system

# Queue
SATUSEHAT_QUEUE_MAX_ATTEMPTS=5

# Database connections
DB_CONNECTION_MASTER=mysql
DB_CONNECTION=satusehat
```

Credentials live in `.env` only. Never commit them, and never print them in a log line — the package writes
`satusehat_log.payload` and `response`, which is exactly where a leaked token would end up.

#### 3. Migrations

```bash
php artisan migrate
```

#### 4. Master data (CSV)

The CSV exports are no longer shipped in the package. Download what you need from
[terminology.ivanmd.id/unduh](https://terminology.ivanmd.id/unduh), save each file as
`database/seeders/csv/<dataset>.csv`, then publish and run its seeder. The file list, column
alignment, and the four licence-restricted exports (SNOMED CT, LOINC, FHIR term/valueset) are in
[Seed data](Seed-Data).

The tables are `satusehat_log`, `satusehat_token`, and `satusehat_queue`. Their names are configurable (see
below), so a second installation in the same database does not collide.

### Standalone PHP (no Laravel)

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

use Satusehat\Integration\OAuth2Client;
use Satusehat\Integration\SSRequest\SSRequest;

$ss = new SSRequest(new OAuth2Client());
```

The library loads `.env` through `vlucas/phpdotenv`; the same `CLIENTID_DEV` / `CLIENTSECRET_DEV` /
`ORGID_DEV` variables apply.

### Config reference

```php
return [
    'log_table_name'   => env('SATUSEHAT_LOG_TABLE', 'satusehat_log'),
    'token_table_name' => env('SATUSEHAT_TOKEN_TABLE', 'satusehat_token'),
    'queue_table_name' => env('SATUSEHAT_QUEUE_TABLE', 'satusehat_queue'),
    'icd10_table_name' => env('SATUSEHAT_ICD10_TABLE', 'satusehat_icd10'),
    'kode_wilayah_table_name' => env('SATUSEHAT_KODE_WILAYAH_TABLE', 'kode_wilayah_indonesia'),

    // Transaction logging — disable in high-throughput environments
    'log_enabled' => env('SATUSEHAT_LOG_ENABLED', true),

    // user_id written to log and queue when there is no auth context
    'log_user_id' => env('SATUSEHAT_LOG_USER_ID', 'system'),

    'queue_max_attempts' => env('SATUSEHAT_QUEUE_MAX_ATTEMPTS', 5),

    // Override SATUSEHAT env/org/credentials programmatically
    'ss_parameter_override' => false,

    'database_connection_master'    => env('DB_CONNECTION_MASTER', 'mysql'),
    'database_connection_satusehat' => env('DB_CONNECTION', 'mysql'),
];
```

---

## Bahasa Indonesia

### Kebutuhan

- PHP 8.0+ (7.4 tidak didukung: `src/` memakai `match` dan `?->`)
- `guzzlehttp/guzzle` ^7.8
- `illuminate/config`, `illuminate/database`, `illuminate/support` ^8.0–^13.0 (diwajibkan paket; service
  provider Laravel bersifat opsional)
- `jeroenzwart/laravel-csv-seeder` ^1.6, `phpseclib/phpseclib` ^3.0, `vlucas/phpdotenv` ^5.5

### Pemasangan

```bash
composer require ivanwilliammd/satusehat-integration
```

### Penyiapan Laravel

#### 1. Publikasikan konfigurasi

```bash
php artisan vendor:publish --provider="Satusehat\Integration\SatusehatIntegrationServiceProvider"
```

Perintah ini membuat `config/satusehatintegration.php`.

#### 2. Variabel environment

```env
# Environment (DEV | STG | PROD)
SATUSEHAT_ENV=DEV

# DEV
SATUSEHAT_BASE_URL_DEV=https://api-satusehat-dev.dto.kemkes.go.id
CLIENTID_DEV=your_client_id_here
CLIENTSECRET_DEV=your_client_secret_here
ORGID_DEV=your_org_id_here

# STG
SATUSEHAT_BASE_URL_STG=https://api-satusehat-stg.dto.kemkes.go.id
CLIENTID_STG=your_client_id_here
CLIENTSECRET_STG=your_client_secret_here
ORGID_STG=your_org_id_here

# PROD
SATUSEHAT_BASE_URL_PROD=https://api-satusehat.kemkes.go.id
CLIENTID_PROD=your_client_id_here
CLIENTSECRET_PROD=your_client_secret_here
ORGID_PROD=your_org_id_here

# Opsional: menimpa konfigurasi secara programatik (melewati env)
# SATUSEHAT_PARAMETER_OVERRIDE=true

# Pencatatan transaksi
SATUSEHAT_LOG_ENABLED=true
SATUSEHAT_LOG_USER_ID=system

# Antrean
SATUSEHAT_QUEUE_MAX_ATTEMPTS=5

# Koneksi basis data
DB_CONNECTION_MASTER=mysql
DB_CONNECTION=satusehat
```

Kredensial hanya di `.env`. Jangan di-commit, dan jangan pernah dicetak ke baris log — paket ini menulis
`satusehat_log.payload` dan `response`, justru di situ token yang bocor akan berakhir.

#### 3. Migrasi

```bash
php artisan migrate
```

#### 4. Data master (CSV)

Ekspor CSV tidak lagi disertakan di paket. Unduh yang Anda perlukan dari
[terminology.ivanmd.id/unduh](https://terminology.ivanmd.id/unduh), simpan tiap berkas sebagai
`database/seeders/csv/<dataset>.csv`, lalu publikasikan dan jalankan seedernya. Daftar berkas,
kesesuaian kolom, dan empat ekspor yang dibatasi lisensi (SNOMED CT, LOINC, FHIR term/valueset) ada di
[Seed data](Seed-Data).

Tabelnya `satusehat_log`, `satusehat_token`, dan `satusehat_queue`. Nama tabel bisa diatur (lihat di bawah),
jadi instalasi kedua di basis data yang sama tidak bertabrakan.

### PHP mandiri (tanpa Laravel)

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

use Satusehat\Integration\OAuth2Client;
use Satusehat\Integration\SSRequest\SSRequest;

$ss = new SSRequest(new OAuth2Client());
```

Pustaka memuat `.env` lewat `vlucas/phpdotenv`; variabel `CLIENTID_DEV` / `CLIENTSECRET_DEV` / `ORGID_DEV`
yang sama tetap berlaku.

### Referensi konfigurasi

```php
return [
    'log_table_name'   => env('SATUSEHAT_LOG_TABLE', 'satusehat_log'),
    'token_table_name' => env('SATUSEHAT_TOKEN_TABLE', 'satusehat_token'),
    'queue_table_name' => env('SATUSEHAT_QUEUE_TABLE', 'satusehat_queue'),
    'icd10_table_name' => env('SATUSEHAT_ICD10_TABLE', 'satusehat_icd10'),
    'kode_wilayah_table_name' => env('SATUSEHAT_KODE_WILAYAH_TABLE', 'kode_wilayah_indonesia'),

    // Pencatatan transaksi — matikan pada lingkungan bervolume tinggi
    'log_enabled' => env('SATUSEHAT_LOG_ENABLED', true),

    // user_id yang ditulis ke log dan antrean bila tidak ada konteks autentikasi
    'log_user_id' => env('SATUSEHAT_LOG_USER_ID', 'system'),

    'queue_max_attempts' => env('SATUSEHAT_QUEUE_MAX_ATTEMPTS', 5),

    // Menimpa env/org/kredensial SATUSEHAT secara programatik
    'ss_parameter_override' => false,

    'database_connection_master'    => env('DB_CONNECTION_MASTER', 'mysql'),
    'database_connection_satusehat' => env('DB_CONNECTION', 'mysql'),
];
```
