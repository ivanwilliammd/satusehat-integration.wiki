# Seed data

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

### The CSVs are not shipped any more

Up to 4.19 the package carried the master-data exports inside `vendor/` — 107 MB of SNOMED CT,
LOINC, LOINC answer, FHIR R4 term/valueset, KFA, KPTL, ICD-10, ICD-9-CM, Kemkes Term, kode wilayah,
CVX and UCUM. From 4.20 they are not in the package: download them once from the terminology portal
and place each file where the seeder reads it.

```text
database/seeders/csv/<dataset>.csv
```

### Steps

```text
1. open https://terminology.ivanmd.id/unduh
2. choose a dataset; a 6-digit code is e-mailed to you (the link is valid for 24 hours)
3. save the file as database/seeders/csv/<dataset>.csv  (e.g. icd10.csv)
4. publish the seeder and run it
   php artisan vendor:publish --provider="Satusehat\Integration\SatusehatIntegrationServiceProvider" --tag=icd10
   php artisan db:seed --class=Icd10Seeder
```

The portal serves CSV with `;` as the separator; `Icd9cmSeeder` is the one exception (`,`).

### Which file for which seeder

| Dataset on /unduh | File to save | Seeder | Delimiter |
| --- | --- | --- | --- |
| `cvx` | `cvx.csv` | `CvxSeeder` | `;` |
| `icd10` | `icd10.csv` | `Icd10Seeder` | `;` |
| `icd9cm` | `icd9cm.csv` | `Icd9cmSeeder` | `,` |
| `kemkesterm` | `kemkesterm.csv` | `KemkesTermSeeder` | `;` |
| `kfa_obat` | `kfa_obat.csv` | `KfaObatSeeder` (`KfaSeeder` is the legacy alias) | `;` |
| `kfa_alkes` | `kfa_alkes.csv` | `KfaAlkesSeeder` | `;` |
| `kfa_bza` | `kfa_bza.csv` | `KfaBzaSeeder` | `;` |
| `kode_wilayah_indonesia` | `kode_wilayah_indonesia.csv` | `KodeWilayahIndonesiaSeeder` | `;` |
| `kptl_base` | `kptl_base.csv` | `KptlBaseSeeder` | `;` |
| `kptl_base_modifier_mapping` | `kptl_base_modifier_mapping.csv` | `KptlBaseModifierMappingSeeder` | `;` |
| `kptl_kamar` | `kptl_kamar.csv` | `KptlKamarSeeder` | `;` |
| `kptl_modifier` | `kptl_modifier.csv` | `KptlModifierSeeder` | `;` |
| `ucum` | `ucum.csv` | `UcumSeeder` | `;` |

Columns in this package are aligned with the current exports: KFA (`display_name`,
`product_template_code`, `registrar`, `fornas`, `zat_aktif`, `kfa_updated_at` …) and KPTL kamar
(`nama_tindakan_dan_layanan`). A table created by an older release is missing those columns; publish
the new migration or add the columns before seeding.

### What the portal will not give you

The portal only redistributes data its licence allows. These four files must come from elsewhere:

| File | Why | Where |
| --- | --- | --- |
| `snomedct.csv` | SNOMED CT licence | your SNOMED International / NLM licensed export |
| `loinc.csv`, `loinc_answer.csv` | LOINC licence | your own LOINC account download |
| `fhirr4term.csv`, `fhirr4vs.csv` | derived from the FHIR R4 specification, not a terminology dataset | build from the R4 packages |

For KFA you may prefer not to seed at all: `TerminologyClient` (`GET /api/v1/public/kfa/search`) gives
the current product data without a nightly copy going stale.

Datasets on the portal with no seeder in this package — `kfa_obat_ingredient`, `icd9cm_codes`,
`kptl_base_codes`, `kptl_entries`, `kptl_modifiers`, `kptl_room_services` — are for your own importer.

---

## Bahasa Indonesia

### CSV tidak lagi disertakan

Sampai 4.19 paket membawa ekspor master data di dalam `vendor/` — 107 MB berisi SNOMED CT, LOINC,
LOINC answer, FHIR R4 term/valueset, KFA, KPTL, ICD-10, ICD-9-CM, Kemkes Term, kode wilayah, CVX,
dan UCUM. Sejak 4.20 berkas itu tidak lagi ada di paket: unduh sekali dari portal terminologi lalu
letakkan berkasnya di tempat yang dibaca seeder.

```text
database/seeders/csv/<dataset>.csv
```

### Langkah

```text
1. buka https://terminology.ivanmd.id/unduh
2. pilih dataset; kode 6 digit dikirim ke email (tautan berlaku 24 jam)
3. simpan sebagai database/seeders/csv/<dataset>.csv  (mis. icd10.csv)
4. publikasikan seeder lalu jalankan
   php artisan vendor:publish --provider="Satusehat\Integration\SatusehatIntegrationServiceProvider" --tag=icd10
   php artisan db:seed --class=Icd10Seeder
```

Pemisah kolom di portal adalah `;`; hanya `Icd9cmSeeder` yang memakai `,`.

### Berkas untuk tiap seeder

Tabel yang sama seperti di bagian English: nama dataset di /unduh → nama berkas → seeder → pemisah.
Berkas yang tidak bisa disediakan portal karena lisensi: `snomedct.csv`, `loinc.csv`,
`loinc_answer.csv`; `fhirr4term.csv` dan `fhirr4vs.csv` berasal dari spesifikasi FHIR R4, bukan
dataset terminologi. Untuk KFA, `TerminologyClient` bisa dipakai tanpa menyalin data sama sekali.
