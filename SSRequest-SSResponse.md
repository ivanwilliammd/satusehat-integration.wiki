# SSRequest and SSResponse

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

The HTTP layer, and the two classes that make a SATUSEHAT call readable.

### SSRequest

```php
use Satusehat\Integration\OAuth2Client;
use Satusehat\Integration\SSRequest\SSRequest;

$oauth2 = new OAuth2Client();
$request = new SSRequest($oauth2, null, null, ['timeout' => 30, 'maxRetries' => 5]);

$response = $request->get('Patient', ['name' => 'Sitorus']);
$response = $request->post('Patient', $payload);
$response = $request->put('Patient/abc-123', $payload);
$response = $request->delete('Encounter/xyz-789');
$response = $request->patch('Patient/abc-123', $operations);
$response = $request->postBundle('', $bundle);
```

Constructor: `(OAuth2Client $oauth2 = null, string $token = null, string $baseUrl = null, array $config = [])`.
`timeout` is in seconds. When `$oauth2` is given, the base URL and the token come from it; passing
`$token` bypasses OAuth2 entirely.

Behaviour:

- 401 → the token is refreshed through `OAuth2Client` and the call is retried
- 429 → `Retry-After` is honoured, otherwise exponential backoff
- 5xx → exponential backoff, capped at 60 seconds
- 4xx → returned immediately, never retried

### SSResponse

```php
use Satusehat\Integration\SSResponse\SSResponse;

$response = new SSResponse($httpCode, $body, $content);

$response->isSuccess();        // 2xx
$response->isError();          // the inverse
$response->getHttpCode();
$response->getBody();
$response->getErrorMessages(); // OperationOutcome texts, flattened
$response->getResourceId();    // id from the body, a Bundle link, or the first entry
```

### SSValidationError

```php
use Satusehat\Integration\SSResponse\SSValidationError;

$error = SSValidationError::fromResponse($response);   // or new SSValidationError($issues)

$error->getRuleNumbers();      // [10101, 10402]
$error->getRuleInfo(10101);    // ['code' => ..., 'description' => ...]
$error->getAffectedPaths();    // ['Patient.identifier[0].value']
$error->isDuplicate();
$error->isDateTimeError();
$error->getSummary();
```

A rule number is the only stable handle on a rejection: the HTTP status is nearly always 400 and the
message text changes between releases.

---

## Bahasa Indonesia

Lapisan HTTP, dan dua kelas yang membuat panggilan SATUSEHAT bisa dibaca.

### SSRequest

```php
use Satusehat\Integration\OAuth2Client;
use Satusehat\Integration\SSRequest\SSRequest;

$oauth2 = new OAuth2Client();
$request = new SSRequest($oauth2, null, null, ['timeout' => 30, 'maxRetries' => 5]);

$response = $request->get('Patient', ['name' => 'Sitorus']);
$response = $request->post('Patient', $payload);
$response = $request->put('Patient/abc-123', $payload);
$response = $request->delete('Encounter/xyz-789');
$response = $request->patch('Patient/abc-123', $operations);
$response = $request->postBundle('', $bundle);
```

Konstruktor: `(OAuth2Client $oauth2 = null, string $token = null, string $baseUrl = null, array $config = [])`.
`timeout` dalam detik. Bila `$oauth2` diberikan, base URL dan token diambil dari sana; memberi `$token`
melewati OAuth2 sepenuhnya.

Perilaku:

- 401 → token disegarkan lewat `OAuth2Client` lalu panggilan diulang
- 429 → `Retry-After` diikuti, bila tidak ada memakai backoff eksponensial
- 5xx → backoff eksponensial, dibatasi 60 detik
- 4xx → langsung dikembalikan, tidak pernah diulang

### SSResponse

```php
use Satusehat\Integration\SSResponse\SSResponse;

$response = new SSResponse($httpCode, $body, $content);

$response->isSuccess();        // 2xx
$response->isError();          // kebalikannya
$response->getHttpCode();
$response->getBody();
$response->getErrorMessages(); // teks OperationOutcome, diratakan
$response->getResourceId();    // id dari body, tautan Bundle, atau entri pertama
```

### SSValidationError

```php
use Satusehat\Integration\SSResponse\SSValidationError;

$error = SSValidationError::fromResponse($response);   // atau new SSValidationError($issues)

$error->getRuleNumbers();      // [10101, 10402]
$error->getRuleInfo(10101);    // ['code' => ..., 'description' => ...]
$error->getAffectedPaths();    // ['Patient.identifier[0].value']
$error->isDuplicate();
$error->isDateTimeError();
$error->getSummary();
```

Nomor aturan adalah satu-satunya pegangan stabil pada penolakan: status HTTP hampir selalu 400 dan teks
pesannya berubah antar-rilis.
