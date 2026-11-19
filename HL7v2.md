# HL7 v2 and MLLP / HL7 v2 dan MLLP

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

A hospital is rarely one standard. This SDK speaks HL7 v2 for analyzers and LIS, and FHIR R4 for
SATUSEHAT, from the same install.
Satu rumah sakit jarang memakai satu standar saja. SDK ini berbicara HL7 v2 untuk analyzer dan LIS,
serta FHIR R4 untuk SATUSEHAT, dari instalasi yang sama.

## English

### What is implemented

- **ER7 parsing and serialisation.** Line endings may be `CR`, `LF` or `CRLF`; encoding characters
  are read from MSH-2, not assumed. `Message::parse($er7)` throws if MSH is missing or not first.
- **Field access by path.** `PID.5.1` is field 5, component 1. `fieldAll()` returns repetitions.
  Values are returned with HL7 escape sequences decoded.
- **Escapes.** `\F\ \S\ \R\ \E\ \T\` and `\Xdd..\` hexadecimal. `\Z..\` (locally defined) and
  `\.br\` (formatting) are passed through untouched — inventing a meaning for them would change
  clinical text.
- **Charset reporting.** MSH-18 is reported (`ASCII`, `ISO-8859-1`, `UTF-8`). It is not used to
  re-encode bytes, because a wrong declared charset is common in the field and re-encoding then
  corrupts the message.
- **MLLP.** `frame()` / `unframe()` plus `read()`, which tolerates a frame split across arbitrary TCP
  chunks — the case that breaks naive implementations.
- **ACK/NAK.** `Ack::build()` produces `AA`/`AE`/`AR` with MSA-2 echoing MSH-10, so the sender can
  correlate the acknowledgement with what it sent.

### Sending: `Client`

```php
$client = new Client('10.0.0.21:2575', timeout: 10.0, retries: 2);
$result = $client->send($msg);          // SendResult: code, controlId, text, attempts, latencyMs
```

Two rules that matter operationally:

- **Transport failures retry, verdicts do not.** A timeout or a closed socket is retried with linear
  backoff; an `AE`/`AR` is returned to the caller. Retrying an application rejection turns one bad
  message into a thousand.
- **MSA-2 must echo MSH-10.** A reply with a different control id is a stale or misrouted ACK and
  raises instead of being counted as success.

### Validation: profiles are data

```php
$issues = Profiles::oruR01()->validate($msg);   // ADT_A01, ADT_A08, ORU_R01 built in
$issues = Profile::fromArray([
    'required_segments' => ['MSH', 'PID', 'OBR', 'OBX'],
    'required_fields' => ['OBX.5' => 'Observation value'],
    'allowed_values' => ['OBX.11' => ['F', 'P', 'C', 'X']],
])->validate($msg);
```

Errors block, warnings do not (`passes()`). A new vendor is one array, not a class ported to five
languages.


### Batches

A batch is not a message: it starts with `FHS`, so `Message::parse()` would refuse the whole file.

```php
$messages = Batch::parse($fileEr7);             // FHS/BHS … BTS/FTS, or bare messages
Batch::declaredCount($fileEr7);                 // from BTS|2 — compare with count($messages)
$file = Batch::wrap($messages, 'SIMRS', 'LAB');
```

A truncated transfer produces fewer messages than the trailer promised, and that comparison is the
cheapest integrity check HL7 v2 offers.

### Persistent connections

```php
$results = (new Client('10.0.0.21:2575'))->session($messages);
```

One socket, one result per message, in order; reconnect only when the link died. `MllpReader` keeps
the bytes that arrive after a complete frame, because one `fread()` on a persistent connection often
returns two or three ACKs at once — a stateless reader would return the first and discard the rest,
then wait forever for a reply it already had.

### What is not implemented

Vendor profiles beyond the three built in, HL7 v2 table validation, batch messages, and a supervised
MLLP daemon. The framing primitives and `Mllp::read()` exist; the supervisor loop is the operator's.

### Minimal server

```php
$server = stream_socket_server('tcp://0.0.0.0:2575');
$conn   = stream_socket_accept($server, 30);
while (($er7 = Mllp::read($conn)) !== null) {
    $in  = Message::parse($er7);
    Mllp::write($conn, Ack::build($in, Ack::ACCEPT)->toString());
}
```

## Bahasa Indonesia

### Yang sudah ada

- **Parsing dan serialisasi ER7.** Akhir baris boleh `CR`, `LF`, atau `CRLF`; karakter encoding
  dibaca dari MSH-2, tidak diasumsikan. `Message::parse($er7)` melempar galat bila MSH tidak ada
  atau bukan segmen pertama.
- **Akses field lewat path.** `PID.5.1` berarti field 5 komponen 1. `fieldAll()` mengembalikan
  repetisi. Nilai dikembalikan sudah didekode dari escape HL7.
- **Escape.** `\F\ \S\ \R\ \E\ \T\` dan hex `\Xdd..\`. `\Z..\` (lokal) dan `\.br\`
  (formatting) dibiarkan apa adanya — memberi arti sendiri akan mengubah teks klinis.
- **Charset dilaporkan, bukan ditebak.** MSH-18 dibaca (`ASCII`, `ISO-8859-1`, `UTF-8`) tetapi tidak
  dipakai untuk mengubah byte, karena charset yang salah dideklarasikan lazim di lapangan dan
  konversi justru merusak pesan.
- **MLLP.** `frame()` / `unframe()` plus `read()` yang tahan terhadap frame terpotong di batas chunk
  TCP — kasus yang mematahkan implementasi naif.
- **ACK/NAK.** `Ack::build()` menghasilkan `AA`/`AE`/`AR` dengan MSA-2 memantulkan MSH-10, sehingga
  pengirim bisa mencocokkan ACK dengan pesan yang dikirimnya.

### Mengirim: `Client`

```php
$client = new Client('10.0.0.21:2575', timeout: 10.0, retries: 2);
$result = $client->send($msg);          // SendResult: code, controlId, text, attempts, latencyMs
```

Dua aturan yang menentukan di lapangan:

- **Kegagalan transport diulang, keputusan aplikasi tidak.** Timeout atau socket tertutup diulang
  dengan backoff linear; `AE`/`AR` dikembalikan ke pemanggil. Mengulang penolakan aplikasi mengubah
  satu pesan buruk menjadi seribu.
- **MSA-2 wajib memantulkan MSH-10.** Balasan dengan control id berbeda adalah ACK basi atau salah
  rute, dan harus melempar galat — bukan dihitung sukses.

### Validasi: profil adalah data

```php
$issues = Profiles::oruR01()->validate($msg);   // ADT_A01, ADT_A08, ORU_R01 bawaan
$issues = Profile::fromArray([
    'required_segments' => ['MSH', 'PID', 'OBR', 'OBX'],
    'required_fields' => ['OBX.5' => 'Observation value'],
    'allowed_values' => ['OBX.11' => ['F', 'P', 'C', 'X']],
])->validate($msg);
```

Error memblokir, warning tidak (`passes()`). Vendor baru cukup satu array, bukan kelas yang harus
diport ke lima bahasa.


### Batch

Batch bukan pesan: segmen pertamanya `FHS`, sehingga `Message::parse()` akan menolak seluruh berkas.

```php
$messages = Batch::parse($fileEr7);             // FHS/BHS … BTS/FTS, atau rangkaian pesan tanpa amplop
Batch::declaredCount($fileEr7);                 // dari BTS|2 — bandingkan dengan count($messages)
$file = Batch::wrap($messages, 'SIMRS', 'LAB');
```

Transfer terpotong menghasilkan pesan lebih sedikit daripada yang dijanjikan trailer, dan perbandingan
itu pemeriksaan integritas termurah yang dimiliki HL7 v2.

### Koneksi persisten

```php
$results = (new Client('10.0.0.21:2575'))->session($messages);
```

Satu socket, satu hasil per pesan, berurutan; reconnect hanya bila koneksi benar-benar putus.
`MllpReader` menyimpan byte yang datang setelah frame lengkap, karena satu `fread()` pada koneksi
persisten sering mengembalikan dua atau tiga ACK sekaligus — reader tanpa state akan mengembalikan
yang pertama dan membuang sisanya, lalu menunggu selamanya balasan yang sudah diterima.

### Yang belum ada

Profil vendor di luar tiga yang bawaan, validasi tabel HL7 v2, pesan batch, dan daemon MLLP yang
diawasi supervisor. Primitive framing dan `Mllp::read()` sudah ada; loop supervisornya milik
operator.

### Server minimal

```php
$server = stream_socket_server('tcp://0.0.0.0:2575');
$conn   = stream_socket_accept($server, 30);
while (($er7 = Mllp::read($conn)) !== null) {
    $in  = Message::parse($er7);
    Mllp::write($conn, Ack::build($in, Ack::ACCEPT)->toString());
}
```

## Lihat juga / See also

- [FHIR-Resources](FHIR-Resources) — the FHIR R4 builders this SDK already had.
- [Error-Handling](Error-Handling) — how failures are reported in both directions.
