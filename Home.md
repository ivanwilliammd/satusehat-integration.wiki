# SATUSEHAT Integration — PHP

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

Open-source PHP SDK for **SATUSEHAT**, Indonesia's national health data platform (FHIR R4).

```bash
composer require ivanwilliammd/satusehat-integration
```

| Item | Count | Evidence |
| --- | --- | --- |
| Version | 4.20.0 | this repository's tag / registry (Packagist) |
| Payload builders | 141 | `src/Builder` |
| Parsers | 142 | `src/Parser` |
| Datatypes | 33 | datatype module |
| R5 namespace | 142 + 34 | R5 namespace, derived from the R4 layer |
| Tests | 1.933 | CI on `main` |

Measured, not claimed: the counts above come from `scripts/parity-manifest.sh` in the PHP
repository, which greps each checkout. Cross-language parity, including what is **not** equal, is
in [Parity](Parity).

Why the numbers differ between languages: the manifest counts **classes and modules**, and module
granularity is a language choice, not a capability. PHP keeps one file per terminology family;
Go splits generated catalog readers into extra files. Read the capability table in [Parity](Parity)
before concluding that one port covers less.

Rules that apply to every port:

- Code names (classes, methods, columns, routes) are English; user-facing text is Indonesian.
- A rule change is a data change: `required-rules.json` is shared by all five SDKs and its
  fingerprint is asserted in tests.
- SATUSEHAT non-standard identifiers and extensions live in their own module, with the canonical
  URLs taken from the IG — never typed from memory.

---

## Bahasa Indonesia

SDK PHP sumber terbuka untuk **SATUSEHAT**, platform data kesehatan nasional Indonesia (FHIR R4).

```bash
composer require ivanwilliammd/satusehat-integration
```

| Bagian | Jumlah | Bukti |
| --- | --- | --- |
| Versi | 4.19.0 | tag repo ini / registry (Packagist) |
| Payload builder | 141 | `src/Builder` |
| Parser | 142 | `src/Parser` |
| Datatype | 33 | modul datatype |
| Namespace R5 | 142 + 34 | namespace R5, turunan dari lapisan R4 |
| Uji | 1.933 | CI di `main` |

Angka di atas **diukur**, bukan diklaim: berasal dari `scripts/parity-manifest.sh` di repo PHP yang
membaca setiap checkout. Perbandingan antar-bahasa, termasuk yang **tidak** sama, ada di
[Parity](Parity).

Kenapa angkanya berbeda antar bahasa: yang dihitung adalah **kelas dan modul**, dan banyaknya modul
adalah pilihan bahasa, bukan kemampuan. PHP menyatukan satu keluarga terminologi dalam satu berkas;
Go memecah pembaca katalog hasil generate ke berkas tambahan. Baca tabel kemampuan di
[Parity](Parity) sebelum menyimpulkan salah satu port lebih sempit.

Aturan yang berlaku di semua port:

- Nama kode (kelas, method, kolom, route) berbahasa Inggris; teks untuk pengguna berbahasa Indonesia.
- Perubahan aturan adalah perubahan data: `required-rules.json` dipakai kelima SDK dan sidik jarinya
  diuji.
- Identifier dan extension non-standar SATUSEHAT punya modul sendiri, URL kanoniknya diambil dari IG
  — tidak pernah diketik dari ingatan.

---

## Halaman lain / Other pages

- [Parity](Parity) — capability table across the five SDKs / tabel kemampuan kelima SDK
- [Installation](Installation) · [Seed data](Seed-Data) · [Usage](Usage) · [PayloadBuilder](PayloadBuilder)
- [Seed data](Seed-Data) — master-data CSVs come from terminology.ivanmd.id/unduh, not from `vendor/`
- [Error-Handling](Error-Handling) · [FHIR-Resources](FHIR-Resources) · [FHIR-DataTypes](FHIR-DataTypes) · [HL7v2](HL7v2)
- [CDA](CDA)
