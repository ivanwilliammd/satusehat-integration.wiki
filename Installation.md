# Installation

## Requirements

- PHP 8.0+ (7.4 tidak didukung: `src/` memakai `match`/`?->`)
- `guzzlehttp/guzzle` ^7.8
- `illuminate/config` ^8.0|^9.0|^10.0|^11.0|^12.0|^13.0 (optional, for Laravel)
- `illuminate/database` ^8.0|^9.0|^10.0|^11.0|^12.0|^13.0 (optional, for Laravel)
- `illuminate/support` ^8.0|^9.0|^10.0|^11.0|^12.0|^13.0 (optional, for Laravel)
- `jeroenzwart/laravel-csv-seeder` ^1.6
- `phpseclib/phpseclib` ^3.0
- `vlucas/phpdotenv` ^5.5

---

## Install via Composer

```bash
composer require ivanwilliammd/satusehat-integration
```

---

## Laravel Setup

### 1. Publish Config (Laravel)

```bash
php artisan vendor:publish --provider="Satusehat\Integration\SatusehatIntegrationServiceProvider"
```

This creates `config/satusehatintegration.php`.

### 2. Configure Environment Variables

Add to your `.env`:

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

# Optional: override config programmatically (bypasses env vars)
# SATUSEHAT_PARAMETER_OVERRIDE=true

# Transaction logging
SATUSEHAT_LOG_ENABLED=true
SATUSEHAT_LOG_USER_ID=system

# Queue settings
SATUSEHAT_QUEUE_MAX_ATTEMPTS=5

# Database connections
DB_CONNECTION_MASTER=mysql
DB_CONNECTION=satusehat
```

### 3. Run Migrations (for logging + token storage)

```bash
php artisan migrate
```

Or create the tables manually:

```sql
CREATE TABLE satusehat_log (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    action VARCHAR(20),
    url TEXT,
    payload JSON,
    response JSON,
    http_code INT,
    user_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE satusehat_token (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    access_token TEXT,
    token_type VARCHAR(50),
    expires_in INT,
    expires_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE satusehat_queue (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    job VARCHAR(255),
    payload JSON,
    attempts TINYINT UNSIGNED DEFAULT 0,
    reserved_at TIMESTAMP NULL,
    available_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Standalone PHP Setup (No Laravel)

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

use Satusehat\Integration\OAuth2Client;
use Satusehat\Integration\SSRequest\SSRequest;

$ss = new SSRequest(new OAuth2Client());
```

Create a `.env` file in your project root:

```env
SATUSEHAT_ENV=DEV
SATUSEHAT_BASE_URL_DEV=https://api-satusehat-dev.dto.kemkes.go.id
CLIENTID_DEV=your_client_id_here
CLIENTSECRET_DEV=your_client_secret_here
ORGID_DEV=your_org_id_here
```

The library auto-loads `.env` via `vlucas/phpdotenv`.

---

## Config Options Reference

Published config at `config/satusehatintegration.php`:

```php
return [
    // Table names (prefix via env or use defaults)
    'log_table_name'    => env('SATUSEHAT_LOG_TABLE', 'satusehat_log'),
    'token_table_name'  => env('SATUSEHAT_TOKEN_TABLE', 'satusehat_token'),
    'queue_table_name'  => env('SATUSEHAT_QUEUE_TABLE', 'satusehat_queue'),
    'icd10_table_name'  => env('SATUSEHAT_ICD10_TABLE', 'satusehat_icd10'),
    'kode_wilayah_table_name' => env('SATUSEHAT_KODE_WILAYAH_TABLE', 'kode_wilayah_indonesia'),

    // Transaction logging — disable for high-throughput environments
    'log_enabled' => env('SATUSEHAT_LOG_ENABLED', true),

    // Default user_id written to log / queue when no auth context available
    'log_user_id' => env('SATUSEHAT_LOG_USER_ID', 'system'),

    // Queue defaults
    'queue_max_attempts' => env('SATUSEHAT_QUEUE_MAX_ATTEMPTS', 5),

    // Override SATUSEHAT env/org/credentials programmatically
    'ss_parameter_override' => false,

    // Database connections
    'database_connection_master'   => env('DB_CONNECTION_MASTER', 'mysql'),
    'database_connection_satusehat' => env('DB_CONNECTION', 'mysql'),
];
```
