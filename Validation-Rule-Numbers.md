# Validation rule numbers

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

A SATUSEHAT rejection almost always arrives as HTTP 400 with an `OperationOutcome`; the rule number inside
it is what actually identifies the problem.

| range | area |
|---|---|
| 10xxx | Patient — NIK, identifiers, demographics |
| 11xxx | Practitioner — practitioner ID, specialty |
| 12xxx | Organization — ID, type, structure |
| 13xxx | Location — ID, status, managing organisation |
| 14xxx | Encounter — class, status, patient reference |
| 15xxx | Observation — code, value, effective date |
| 16xxx | Condition — code, clinical status |
| 17xxx | Procedure — KPTL code, status, performer |
| 18xxx | MedicationRequest — KFA code, dosage |
| 20xxx | Bundle — reference resolution, entry order |
| 30xxx | Terminology — code validation against a value set |

The full map lives in `src/SSResponse/SSValidationError.php` (`RULE_MAP`), taken from the Ministry's
validation dictionary. Read it through the class rather than copying numbers into your own code:

```php
use Satusehat\Integration\SSResponse\SSValidationError;

$error = SSValidationError::fromResponse($response);
$error->getRuleNumbers();    // [10101]
$error->getRuleInfo(10101);  // ['code' => '...', 'description' => '...']
```

### Rules that are not server-side

Two checks happen locally and produce no rule number: a 16-digit NIK with a mod-11 checksum, and
conformance of top-level elements to R4 (`R4ElementGuard`). Catching them before the request saves a
round trip and a quota unit.

---

## Bahasa Indonesia

Penolakan SATUSEHAT hampir selalu datang sebagai HTTP 400 dengan `OperationOutcome`; nomor aturan di
dalamnya yang sebenarnya menunjukkan masalahnya.

| rentang | bidang |
|---|---|
| 10xxx | Patient — NIK, identifier, demografi |
| 11xxx | Practitioner — ID tenaga kesehatan, spesialisasi |
| 12xxx | Organization — ID, tipe, struktur |
| 13xxx | Location — ID, status, organisasi pengelola |
| 14xxx | Encounter — class, status, referensi pasien |
| 15xxx | Observation — kode, nilai, tanggal efektif |
| 16xxx | Condition — kode, status klinis |
| 17xxx | Procedure — kode KPTL, status, pelaksana |
| 18xxx | MedicationRequest — kode KFA, dosis |
| 20xxx | Bundle — resolusi referensi, urutan entri |
| 30xxx | Terminology — validasi kode terhadap value set |

Peta lengkapnya ada di `src/SSResponse/SSValidationError.php` (`RULE_MAP`), diambil dari kamus validasi
Kementerian. Bacalah lewat kelas itu, jangan menyalin nomornya ke kode Anda:

```php
use Satusehat\Integration\SSResponse\SSValidationError;

$error = SSValidationError::fromResponse($response);
$error->getRuleNumbers();    // [10101]
$error->getRuleInfo(10101);  // ['code' => '...', 'description' => '...']
```

### Aturan yang bukan dari server

Dua pemeriksaan berjalan lokal dan tidak menghasilkan nomor aturan: NIK 16 digit dengan checksum mod-11,
dan konformansi elemen tingkat atas terhadap R4 (`R4ElementGuard`). Menangkapnya sebelum permintaan
menghemat satu perjalanan dan satu unit kuota.
