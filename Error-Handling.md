# Error handling

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

Three failure surfaces, three different answers.

### 1. Local validation, before the network

```php
use Satusehat\Integration\Conformance\R4ElementGuard;

$guard = new R4ElementGuard();          // active when SATUSEHAT_STRICT_R4=1
$violations = $guard->check($payload);  // ['deceasedBoolean', ...]
```

The guard compares top-level elements against `data/r4_elements.json`, generated from the official HL7
definitions. It is opt-in: switching it on by default breaks callers that still use legacy setters.

### 2. Rule numbers, after the server answers

```php
use Satusehat\Integration\SSResponse\SSValidationError;

$error = SSValidationError::fromResponse($response);

foreach ($error->getParsedIssues() as $issue) {
    printf("%s %s: %s\n", $issue['severity'], $issue['path'], $issue['text']);
}
```

`getRuleNumbers()` gives the numbers, `getAffectedPaths()` the paths, `isDuplicate()` and
`isDateTimeError()` the two shortcuts worth memorising.

### 3. Transport and HTTP

```php
$response = $request->post('Patient', $payload);

if (! $response->isSuccess()) {
    foreach ($response->getErrorMessages() as $message) {
        echo $message . PHP_EOL;
    }
}
```

`SSRequest` already retries 401 (after refreshing the token), 429 (honouring `Retry-After`), and 5xx
(exponential backoff, capped at 60 s). A 4xx is never retried — retrying a payload the server has already
rejected only burns quota.

---

## Bahasa Indonesia

Tiga permukaan kegagalan, tiga jawaban berbeda.

### 1. Validasi lokal, sebelum jaringan

```php
use Satusehat\Integration\Conformance\R4ElementGuard;

$guard = new R4ElementGuard();          // aktif bila SATUSEHAT_STRICT_R4=1
$violations = $guard->check($payload);  // ['deceasedBoolean', ...]
```

Penjaga ini membandingkan elemen tingkat atas dengan `data/r4_elements.json` yang dihasilkan dari definisi
HL7 resmi. Sifatnya opt-in: menyalakannya secara bawaan mematahkan pemanggil yang masih memakai setter
lama.

### 2. Nomor aturan, setelah server menjawab

```php
use Satusehat\Integration\SSResponse\SSValidationError;

$error = SSValidationError::fromResponse($response);

foreach ($error->getParsedIssues() as $issue) {
    printf("%s %s: %s\n", $issue['severity'], $issue['path'], $issue['text']);
}
```

`getRuleNumbers()` memberi nomornya, `getAffectedPaths()` path-nya, `isDuplicate()` dan
`isDateTimeError()` dua pintasan yang layak dihafal.

### 3. Transport dan HTTP

```php
$response = $request->post('Patient', $payload);

if (! $response->isSuccess()) {
    foreach ($response->getErrorMessages() as $message) {
        echo $message . PHP_EOL;
    }
}
```

`SSRequest` sudah mengulang 401 (setelah menyegarkan token), 429 (mengikuti `Retry-After`), dan 5xx
(backoff eksponensial, dibatasi 60 detik). 4xx tidak pernah diulang — mengulang payload yang sudah
ditolak server hanya membakar kuota.
