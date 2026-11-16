# Status paritas PHP — R4 kanon dan lapisan R5

Halaman ini menjawab satu pertanyaan: **sejauh mana lapisan R5 di paket PHP sudah berbeda dari R4?**
Jawabannya diukur dari `src/`, bukan dari ingatan.

Angka di blok berikut dibangkitkan oleh `docs/scripts/build-wiki-status-parity.php`. Jangan
menyuntingnya: sunting sumbernya, lalu jalankan ulang skrip.

```
php docs/scripts/build-wiki-status-parity.php                     # cetak blok
php docs/scripts/build-wiki-status-parity.php --splice=Status-Parity.md   # tulis ulang blok
php docs/scripts/build-wiki-status-parity.php --check=Status-Parity.md    # keluar 1 bila basi
```

<!-- GENERATED:status-parity:start -->
Diukur dari `src/` oleh `docs/scripts/build-wiki-status-parity.php` pada 2026-11-16 — jangan disunting tangan.

| bagian | R4 (kanon) | R5 (`src/R5`) | berbeda dari R4 |
|---|---|---|---|
| payload builder | 141 | 141 | 0 |
| datatype | 33 | 33 | 0 |
| parser | 142 | — | — |

Builder R5 yang implementasinya berbeda dari kanon: belum ada — semuanya masih turunan apa adanya.
Datatype R5 yang berbeda dari kanon: belum ada.
<!-- GENERATED:status-parity:end -->

## Cara membaca angka "berbeda dari R4"

`src/R5` **bukan salinan** `src`. Tiap kelas R5 adalah turunan kelas kanon, dan berkasnya membawa
penanda `@generated` dari `scripts/generate_r5_namespace.py`. Definisi "berbeda" di halaman ini
adalah definisi yang sama dengan yang dipakai generator: **berkas tanpa `@generated` adalah milik
manusia**, jadi generator berhenti menimpanya.

Artinya selama angka "berbeda dari R4" masih 0, memakai R5 cukup dengan mengganti satu baris:

```php
// sebelum
use Satusehat\Integration\Builder\PayloadBuilderPatient;

// sesudah — perilaku identik
use Satusehat\Integration\R5\Builder\PayloadBuilderPatient;
```

Namespace, nama kelas, nama method, dan hasil JSON tetap sama. Itu janji yang dijaga
`tests/Version/R5NamespaceTest.php`, bukan sekadar klaim halaman ini.

## Cara menambah perbedaan R5 (resep)

Hanya lakukan kalau elemen FHIR R5-nya punya rujukan resmi yang sudah diverifikasi — halaman
`https://hl7.org/fhir/R5/<resource>.html`. Tanpa rujukan, jangan menambah apa pun.

1. **Tulis implementasinya.** Buka `src/R5/Builder/PayloadBuilderX.php`, hapus kalimat
   `@generated` dari docblock kelas, lalu tulis method R5 di dalamnya. Setelah penanda hilang,
   `scripts/generate_r5_namespace.py` tidak akan menyentuh berkas itu lagi.
   Kelas tetap harus **turunan** kelas kanon (`extends \Satusehat\Integration\Builder\PayloadBuilderX`),
   supaya pemanggil R4 tidak pecah.
2. **Daftarkan perbedaannya.** Tambahkan `'Builder\PayloadBuilderX'` ke konstanta `BEDA_R5` di
   `tests/Version/R5NamespaceTest.php`. Konstanta itu kosong dan harus tetap kecil: ia satu-satunya
   tempat di mana permukaan method R5 boleh berbeda dari kanon. Tanpa pendaftaran, uji akan merah —
   itu disengaja, supaya perbedaan tidak pernah tersembunyi.
3. **Buktikan perbedaannya.** Tambah uji yang membandingkan keluaran R5 dengan elemen R5 resmi
   (bukan hanya "tidak error"). Uji inilah yang menanggung kebenaran resource tersebut.
4. **Pastikan generator tidak menimpa.** `python3 scripts/generate_r5_namespace.py --check` harus
   keluar 0; `git status --short` harus bersih sesudah `scripts/generate_parsers.py` bila builder
   berubah.
5. **Perbarui halaman ini.** Jalankan `--splice`, lalu `--check` (harus "segar").

## Batas yang diketahui

- Lapisan R5 **additif**: bawaan paket tetap R4. Karena itu namespace R5 tidak memaksa versi mayor
  baru; ia menjadi 5.0.0 hanya kalau R5 dijadikan default atau ada perubahan yang memutus pemanggil lama.
- Halaman ini mengukur **berkas dan penanda**, bukan kebenaran isi FHIR. Kesalahan struktur resource
  ditangkap uji FHIR dan audit R4, bukan oleh angka di atas.
- Angka datatype dan parser mengikuti `PARITY.md` (kelas dasar `DataType.php`/`Builder.php` tidak
  dihitung sebagai artefak). Kalau `PARITY.md` berbeda dari halaman ini, yang salah adalah skrip —
  perbaiki skripnya, jangan angka di dokumen.
