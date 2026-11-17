# FHIR resources

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

141 `PayloadBuilder` classes: 134 for resources that exist in FHIR R4, and 7 for names that do not
(`BillingStatus`, `ChargeItemResponse`, `GenomicStudy`, `ImagingManifest`, `ImagingSelection`,
`PurificationDecision`, `ResourceGuide`). The seven are kept so existing callers keep working and are
marked `@deprecated`; a FHIR R4 server rejects those payloads.

The authoritative per-class list is generated from `src/Builder/` by
`docs/scripts/build-wiki-builder-index.php` and lives on the [PayloadBuilder](PayloadBuilder) page — do not
maintain a second copy here, because a hand-written list drifts within one release.

To see what this package can build:

```bash
ls src/Builder/PayloadBuilder*.php | wc -l     # 141
php docs/scripts/build-wiki-builder-index.php  # regenerates the index
```

Which of those SATUSEHAT accepts is decided by the SATUSEHAT implementation guide, not by this package.
Use the guide to choose resources for a use case, then the index to check that a builder exists.

---

## Bahasa Indonesia

141 kelas `PayloadBuilder`: 134 untuk resource yang ada di FHIR R4, dan 7 untuk nama yang tidak ada
(`BillingStatus`, `ChargeItemResponse`, `GenomicStudy`, `ImagingManifest`, `ImagingSelection`,
`PurificationDecision`, `ResourceGuide`). Ketujuhnya dipertahankan agar pemanggil lama tetap jalan dan
bertanda `@deprecated`; server FHIR R4 akan menolak payload tersebut.

Daftar per kelas yang otoritatif dibangkitkan dari `src/Builder/` oleh
`docs/scripts/build-wiki-builder-index.php` dan berada di halaman [PayloadBuilder](PayloadBuilder) —
jangan memelihara salinan kedua di sini, karena daftar yang ditulis tangan menyimpang dalam satu rilis.

Untuk melihat apa yang bisa dibangun paket ini:

```bash
ls src/Builder/PayloadBuilder*.php | wc -l     # 141
php docs/scripts/build-wiki-builder-index.php  # membangkitkan ulang indeks
```

Resource mana yang diterima SATUSEHAT ditentukan implementation guide SATUSEHAT, bukan paket ini. Pakai IG
untuk memilih resource bagi satu kasus, lalu indeks untuk memastikan builder-nya ada.
