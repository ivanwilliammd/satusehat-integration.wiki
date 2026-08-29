# Error Handling

## SSValidationError

```php
use Satusehat\Integration\SSValidationError;

try {
    $builder->validate();
} catch (SSValidationError $e) {
    $errors = $e->getErrors();
    foreach ($errors as $error) {
        echo $error->getMessage();
    }
}
```

## HTTP Error Responses

```php
use Satusehat\Integration\SSResponse;

$response = new SSResponse($httpResponse);
if (!$response->isSuccess()) {
    $errors = $response->getErrors();
}
```
