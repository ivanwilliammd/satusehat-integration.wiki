# Usage

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

### Basic Usage Pattern

All API calls follow the same pattern:

1. Initialize `OAuth2Client` — auto-loads env credentials
2. Initialize `SSRequest` with the OAuth2 client
3. Build a FHIR payload using DataType + PayloadBuilder
4. Send via `$ss->post()` / `$ss->get()` / etc.
5. Inspect the `SSResponse`

```php
use Satusehat\Integration\SSRequest\SSRequest;
use Satusehat\Integration\OAuth2Client;

// Initialize
$ss = new SSRequest(new OAuth2Client());

// Send a POST request
$resp = $ss->post('Patient', $patientPayload);

// Check result
if ($resp->isSuccess()) {
    $id = $resp->getResourceId();
} else {
    $errors = $resp->getErrorMessages();
}
```

---

### OAuth2 Flow

The `OAuth2Client` handles the full OAuth2 flow automatically:

1. On first request, obtains a bearer token from SATUSEHAT auth endpoint
2. Attaches the token to all subsequent requests
3. When the server returns HTTP 401, automatically refreshes the token and retries

```php
use Satusehat\Integration\OAuth2Client;
use Satusehat\Integration\SSRequest\SSRequest;

// Token is obtained and refreshed automatically
$oauth2 = new OAuth2Client();
$ss = new SSRequest($oauth2);

// You can also provide a pre-existing token
$ss = new SSRequest(token: 'your-bearer-token-here');

// Or with a custom base URL
$ss = new SSRequest(
    oauth2: new OAuth2Client(),
    baseUrl: 'https://api-satusehat-stg.dto.kemkes.go.id/fhir-r4/v1'
);
```

#### Manual Token Access

```php
$oauth2 = new OAuth2Client();
$token = $oauth2->token(); // Get current bearer token

// Force token refresh
$oauth2->refreshToken();

// Check environment
$env = $oauth2->satusehat_env; // 'DEV' | 'STG' | 'PROD'
$orgId = $oauth2->organization_id;
```

---

### SSRequest Methods

#### GET — Read a resource

```php
// Get a single resource by ID
$resp = $ss->get('Patient/12345678-1234-1234-1234-123456789012');

// Search with query parameters
$resp = $ss->get('Patient', [
    'identifier' => 'https://fhir.kemkes.go.id/id/nik|3312345678901234',
    'birthdate' => '1990-01-15',
    '_count' => 20,
]);
```

#### POST — Create a resource

```php
$resp = $ss->post('Patient', $patientPayload);
```

#### PUT — Update (full) a resource

```php
$resp = $ss->put('Patient/12345678-1234-1234-1234-123456789012', $patientPayload);
```

#### PATCH — Partial update

```php
// JSON Patch (application/json-patch+json)
$resp = $ss->patch('Patient/12345678-1234-1234-1234-123456789012', [
    ['op' => 'replace', 'path' => '/name/0/given/0', 'value' => 'Jane']
]);

// FHIRPath Patch
$resp = $ss->patchFhirPath('Patient/12345678-1234-1234-1234-123456789012', [
    ['path' => 'Patient.name.given[0]', 'value' => 'Jane']
]);
```

#### DELETE — Remove a resource

```php
$resp = $ss->delete('Patient/12345678-1234-1234-1234-123456789012');
```

#### Bundle — Batch / Transaction

```php
$resp = $ss->postBundle('Bundle', $bundlePayload);
```

---

### SSResponse Methods

```php
$resp = $ss->post('Patient', $patientPayload);

// Check success
$resp->isSuccess();    // bool — true if 2xx
$resp->isError();      // bool — true if non-2xx

// Get HTTP status code
$resp->getHttpCode();  // int

// Get the parsed response body as array
$resp->getBody();      // array

// Get raw response string
$resp->getContent();   // string

// Extract resource ID (works for POST responses, Bundle entries)
$resp->getResourceId();     // string|null
$resp->get('Patient');     // alias for getResourceId()

// Extract OperationOutcome error messages
$resp->getErrorMessages();  // string[] — extracts issue[].details.text from OperationOutcome
```

---

### Retry & Error Handling

SSRequest handles retry automatically:

| HTTP Code | Behavior |
|-----------|----------|
| 401 Unauthorized | Auto-refresh token + retry (up to `maxRetries`) |
| 429 Rate Limited | Wait `Retry-After` header + retry |
| 5xx Server Error | Exponential backoff retry |
| 400/403/404/409/412/422 | Return immediately (no retry — likely a payload error) |

```php
// Custom config
$ss = new SSRequest($oauth2, config: [
    'timeout' => 60,
    'maxRetries' => 3,
    'verify' => true,
    'headers' => ['X-Custom-Header' => 'value'],
]);
```
---

## Bahasa Indonesia

### Pola pemakaian dasar

Semua panggilan API mengikuti pola yang sama:

1. Siapkan `OAuth2Client` — memuat kredensial dari env
2. Siapkan `SSRequest` dengan klien OAuth2 tersebut
3. Bangun payload FHIR memakai DataType + PayloadBuilder
4. Kirim lewat `$ss->post()` / `$ss->get()` / dan seterusnya
5. Periksa `SSResponse`

```php
use Satusehat\Integration\SSRequest\SSRequest;
use Satusehat\Integration\OAuth2Client;

$ss = new SSRequest(new OAuth2Client());

$resp = $ss->post('Patient', $patientPayload);

if ($resp->isSuccess()) {
    $id = $resp->getResourceId();
} else {
    $errors = $resp->getErrorMessages();
}
```

### Alur OAuth2

`OAuth2Client` menangani seluruh alur OAuth2 secara otomatis:

1. Pada permintaan pertama, mengambil bearer token dari endpoint auth SATUSEHAT
2. Menempelkan token ke semua permintaan berikutnya
3. Ketika server membalas HTTP 401, token disegarkan lalu permintaan diulang

```php
use Satusehat\Integration\OAuth2Client;
use Satusehat\Integration\SSRequest\SSRequest;

$oauth2 = new OAuth2Client();
$ss = new SSRequest($oauth2);

// Token yang sudah ada bisa diberikan langsung
$ss = new SSRequest(token: 'your-bearer-token-here');

// Atau dengan base URL khusus
$ss = new SSRequest(
    oauth2: new OAuth2Client(),
    baseUrl: 'https://api-satusehat-stg.dto.kemkes.go.id/fhir-r4/v1'
);
```

#### Akses token manual

```php
$oauth2 = new OAuth2Client();
$token = $oauth2->token(); // token bearer saat ini

// Memaksa penyegaran
$oauth2->refreshToken();

// Memeriksa lingkungan
$env = $oauth2->satusehat_env; // 'DEV' | 'STG' | 'PROD'
$orgId = $oauth2->organization_id;
```

### Metode SSRequest

#### GET — membaca resource

```php
// Satu resource berdasarkan ID
$resp = $ss->get('Patient/12345678-1234-1234-1234-123456789012');

// Pencarian dengan parameter kueri
$resp = $ss->get('Patient', [
    'identifier' => 'https://fhir.kemkes.go.id/id/nik|3312345678901234',
    'birthdate' => '1990-01-15',
    '_count' => 20,
]);
```

#### POST — membuat resource

```php
$resp = $ss->post('Patient', $patientPayload);
```

#### PUT — memperbarui seluruh resource

```php
$resp = $ss->put('Patient/12345678-1234-1234-1234-123456789012', $patientPayload);
```

#### PATCH — pembaruan sebagian

```php
// JSON Patch (application/json-patch+json)
$resp = $ss->patch('Patient/12345678-1234-1234-1234-123456789012', [
    ['op' => 'replace', 'path' => '/name/0/given/0', 'value' => 'Jane']
]);

// FHIRPath Patch
$resp = $ss->patchFhirPath('Patient/12345678-1234-1234-1234-123456789012', [
    ['path' => 'Patient.name.given[0]', 'value' => 'Jane']
]);
```

#### DELETE — menghapus resource

```php
$resp = $ss->delete('Patient/12345678-1234-1234-1234-123456789012');
```

#### Bundle — batch / transaksi

```php
$resp = $ss->postBundle('Bundle', $bundlePayload);
```

### Metode SSResponse

```php
$resp = $ss->post('Patient', $patientPayload);

$resp->isSuccess();    // bool — true bila 2xx
$resp->isError();      // bool — true bila bukan 2xx

$resp->getHttpCode();  // int — kode status HTTP
$resp->getBody();      // array — body respons terurai
$resp->getContent();   // string — respons mentah

$resp->getResourceId();     // string|null — id resource (POST, entri Bundle)
$resp->get('Patient');      // alias getResourceId()

$resp->getErrorMessages();  // string[] — issue[].details.text dari OperationOutcome
```

### Retry dan penanganan galat

`SSRequest` menangani retry otomatis:

| Kode HTTP | Perilaku |
|-----------|----------|
| 401 Unauthorized | Segarkan token otomatis + ulangi (sampai `maxRetries`) |
| 429 Rate Limited | Tunggu header `Retry-After` + ulangi |
| 5xx Server Error | Ulangi dengan backoff eksponensial |
| 400/403/404/409/412/422 | Langsung dikembalikan (tidak diulang — kemungkinan galat payload) |

```php
// Konfigurasi khusus
$ss = new SSRequest($oauth2, config: [
    'timeout' => 60,
    'maxRetries' => 3,
    'verify' => true,
    'headers' => ['X-Custom-Header' => 'value'],
]);
```

---

## Complete example: Patient + Encounter + Observation

Contoh yang sama dipakai kedua bahasa; komentar di dalam kode berbahasa Inggris.

```php
use Satusehat\Integration\SSRequest\SSRequest;
use Satusehat\Integration\OAuth2Client;
use Satusehat\Integration\DataType\Identifier;
use Satusehat\Integration\DataType\HumanName;
use Satusehat\Integration\DataType\Address;
use Satusehat\Integration\DataType\ContactPoint;
use Satusehat\Integration\DataType\CodeableConcept;
use Satusehat\Integration\DataType\Reference;
use Satusehat\Integration\DataType\Period;
use Satusehat\Integration\DataType\Quantity;
use Satusehat\Integration\DataType\Range;
use Satusehat\Integration\DataType\Coding;
use Satusehat\Integration\Builder\PayloadBuilderPatient;
use Satusehat\Integration\Builder\PayloadBuilderEncounter;
use Satusehat\Integration\Builder\PayloadBuilderObservation;

$ss = new SSRequest(new OAuth2Client());

// --- Build Patient ---
$patient = (new PayloadBuilderPatient)
    ->addIdentifier(new Identifier(
        system: 'https://fhir.kemkes.go.id/id/NIK',
        value: '3312345678901234'
    ))
    ->addName(new HumanName(
        family: 'Doe',
        given: ['John'],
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
if (!$resp->isSuccess()) {
    throw new \RuntimeException(implode('; ', $resp->getErrorMessages()));
}
$patientId = $resp->getResourceId();

// --- Build Encounter ---
$encounter = (new PayloadBuilderEncounter)
    ->setStatus('finished')
    ->setClass(new Coding(
        system: 'http://terminology.hl7.org/CodeSystem/v3-ActCode',
        code: 'AMB',
        display: 'ambulatory'
    ))
    ->setSubject(new Reference(
        reference: "Patient/{$patientId}",
        display: 'John Doe'
    ))
    ->setPeriodStart(date('c'))
    ->addReasonText('Pemeriksaan umum')
    ->build();

$resp = $ss->post('Encounter', $encounter);
if (!$resp->isSuccess()) {
    throw new \RuntimeException(implode('; ', $resp->getErrorMessages()));
}
$encounterId = $resp->getResourceId();

// --- Build Observation (Heart Rate) ---
$observation = (new PayloadBuilderObservation)
    ->setStatus('final')
    ->addCategory(new CodeableConcept(
        coding: [new Coding(
            system: 'http://terminology.hl7.org/CodeSystem/observation-category',
            code: 'vital-signs',
            display: 'Vital Signs'
        )]
    ))
    ->setCode(new CodeableConcept(
        coding: [new Coding(
            system: 'http://loinc.org',
            code: '8867-4',
            display: 'Heart rate'
        )]
    ))
    ->setSubject(new Reference(
        reference: "Patient/{$patientId}",
        display: 'John Doe'
    ))
    ->setEncounter(new Reference(
        reference: "Encounter/{$encounterId}"
    ))
    ->setEffectiveDateTime(date('c'))
    ->setValueQuantity(new Quantity(
        value: 72,
        unit: 'beats/minute',
        system: 'http://unitsofmeasure.org',
        code: '/min'
    ))
    ->addReferenceRange(
        low: new Quantity(value: 60, unit: 'bpm', system: 'http://unitsofmeasure.org', code: '/min'),
        high: new Quantity(value: 100, unit: 'bpm', system: 'http://unitsofmeasure.org', code: '/min'),
        text: '60-100 bpm'
    )
    ->build();

$resp = $ss->post('Observation', $observation);
```

---
