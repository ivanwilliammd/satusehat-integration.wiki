# SATUSEHAT Integration Library — Home

> Open-source PHP library for integrating with **SATUSEHAT** — Indonesia's national health data platform powered by FHIR R4.

[![PHP](https://img.shields.io/badge/PHP-8.0%2B-purple)](https://php.net)
[![FHIR R4](https://img.shields.io/badge/FHIR-R4-orange)](https://hl7.org/fhir/R4/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Packagist](https://img.shields.io/packagist/v/ivanwilliammd/satusehat-integration)](https://packagist.org/packages/ivanwilliammd/satusehat-integration)

---

## Versi yang didokumentasikan

Wiki ini mendokumentasikan **v4.14.1** (tag rilis terakhir di repo). Cara memastikan versi yang
benar-benar terpasang di proyek Anda:

```bash
composer show ivanwilliammd/satusehat-integration | grep -E '^versions'
```

Gunakan `composer require ivanwilliammd/satusehat-integration:^4.14` untuk mengunci ke jalur 4.x.
Indeks builder di halaman [PayloadBuilder](PayloadBuilder) dibangkitkan dari `src/Builder/` oleh
`docs/scripts/build-wiki-builder-index.php` (`--check` keluar 1 bila wiki basi), sehingga jumlah
kelas di wiki selalu sama dengan jumlah kelas di kode.
Sejauh mana lapisan R5 sudah berbeda dari R4 ada di [Status-Parity](Status-Parity) — juga
dibangkitkan dari `src/`, dan memuat resep menambah perbedaan R5.

---

## Overview

`satusehat-integration` is an **open-source** PHP library for integrating with **SATUSEHAT** — Indonesia's national health data platform powered by FHIR R4.

Built on the official [SATUSEHAT Platform Guidelines](https://satusehat.kemkes.go.id/platform/docs). Ships with:

- **32 DataType** classes — composable FHIR R4 value objects
- **141 kelas PayloadBuilder** — 139 resource FHIR R4 + 2 pembangun NON-FHIR khusus SATUSEHAT (`BillingStatus`, `PurificationDecision`)
- **SSRequest / SSResponse** — HTTP client with OAuth2 + retry
- **Durable queue + worker** — SQLite-backed, retry/DLQ, rate limiting, monitoring
- **SSValidationError** — maps SATUSEHAT validation rule codes to human messages
- Master data: ICD-10, Kode Wilayah Indonesia, KFA v2

Works standalone (native PHP 8.0+) or integrated with Laravel via the service provider.

---

## Quick Start

```bash
composer require ivanwilliammd/satusehat-integration
```

```env
# .env
SATUSEHAT_ENV=DEV
SATUSEHAT_BASE_URL_DEV=https://api-satusehat-dev.dto.kemkes.go.id
CLIENTID_DEV=your_client_id
CLIENTSECRET_DEV=your_client_secret
ORGID_DEV=your_org_id
```

```php
use Satusehat\Integration\SSRequest\SSRequest;
use Satusehat\Integration\OAuth2Client;
use Satusehat\Integration\DataType\Identifier;
use Satusehat\Integration\DataType\HumanName;
use Satusehat\Integration\DataType\Address;
use Satusehat\Integration\DataType\ContactPoint;
use Satusehat\Integration\Builder\PayloadBuilderPatient;

$ss = new SSRequest(new OAuth2Client());

$patient = (new PayloadBuilderPatient)
    ->addIdentifier(new Identifier(
        system: 'https://fhir.kemkes.go.id/id/NIK',
        value: '3312345678901234'
    ))
    ->addName(new HumanName(
        family: 'Doe',
        given: ['John', 'Michael'],
        use: 'official'
    ))
    ->addTelecom(new ContactPoint(
        system: 'phone',
        value: '081234567890',
        use: 'mobile'
    ))
    ->addAddress(new Address(
        use: 'home',
        line: ['Jl. Sudirman No.1'],
        city: 'Jakarta Selatan',
        district: 'Kebayoran Baru',
        state: 'DKI Jakarta',
        postalCode: '12190',
        country: 'ID'
    ))
    ->setGender('male')
    ->setBirthDate('1990-01-15')
    ->setActive(true)
    ->build();

$resp = $ss->post('Patient', $patient);

if ($resp->isSuccess()) {
    $patientId = $resp->getResourceId();
    echo "Patient created: $patientId\n";
} else {
    foreach ($resp->getErrorMessages() as $msg) {
        echo "Error: $msg\n";
    }
}
```

---

## Architecture

### DataType Classes (`src/DataType/`)

Atomic FHIR R4 value objects. All extend `DataType` which provides a recursive `toArray()` method — nested DataType instances serialize to clean FHIR JSON automatically.

| Category | Classes |
|----------|---------|
| Core | `Coding`, `CodeableConcept`, `Identifier`, `Period`, `ContactPoint`, `Address`, `HumanName`, `Reference` |
| Quantity | `Quantity`, `SimpleQuantity`, `Range`, `Ratio`, `Age`, `Count`, `Distance`, `Duration`, `Money` |
| Structured | `Attachment`, `Narrative`, `Annotation`, `Timing`, `TimingRepeat`, `Dosage`, `DosageDoseAndRate` |
| Utility | `Extension`, `Signature`, `RelatedArtifact`, `Expression`, `TriggerDefinition`, `DataRequirement`, `ParameterDefinition` |

### PayloadBuilder Pattern (`src/Builder/`)

Fluent builder for each FHIR resource. Each builder accepts DataType instances and exposes a `build()` method returning a clean FHIR JSON payload.

Semua 141 kelas PayloadBuilder menutup ruang resource FHIR R4 (139) ditambah 2 pembangun NON-FHIR khusus SATUSEHAT. Daftar lengkap per kelas ada di [PayloadBuilder](PayloadBuilder) dan **dibangkitkan dari `src/Builder/`**, jadi angkanya tidak bisa menyimpang dari kode.

### SSRequest / SSResponse

- **SSRequest** — HTTP client with `get()`, `post()`, `put()`, `delete()`, `patch()` methods. Handles OAuth2 bearer tokens, auto-refresh on HTTP 401, retry with exponential backoff on 429/5xx, configurable timeout.
- **SSResponse** — Structured response wrapper: `isSuccess()` / `isError()`, `getErrorMessages()`, `getResourceId()`.

### Queue + Worker

Durable SQLite queue with background worker. Handles retry, DLQ, rate limiting, and monitoring. Works standalone (no Laravel needed).

---

## Environment Support

| Environment | Base URL |
|-------------|----------|
| DEV | `https://api-satusehat-dev.dto.kemkes.go.id` |
| STG | `https://api-satusehat-stg.dto.kemkes.go.id` |
| PROD | `https://api-satusehat.kemkes.go.id` |

---

## Resources

- [GitHub Repository](https://github.com/ivanwilliammd/satusehat-integration)
- [Full Documentation Wiki](https://github.com/ivanwilliammd/satusehat-integration/wiki)
- [SATUSEHAT Platform Docs](https://satusehat.kemkes.go.id/platform/docs)
- [HL7 FHIR R4 Spec](https://hl7.org/fhir/R4/)
- [Laravel Example App](https://github.com/ivanwilliammd/satusehat-laravel-example)
