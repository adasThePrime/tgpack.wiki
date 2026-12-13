<a id="module-tgpack.encoding"></a>

<a id="tgpack-encoding-module"></a>

# tgpack.encoding module

String encoding/decoding utilities for converting binary data to Telegram-safe
callback data.

Telegram `callback_data` is limited to 64 **bytes** of UTF-8. Supported
encodings ([`SUPPORTED_ENCODINGS`](#tgpack.encoding.SUPPORTED_ENCODINGS)):

- `"base64"` (default): URL-safe Base64 without padding (~75% efficiency, 48 raw bytes).
- `"base85"`: RFC 1924 Base85 (~80% efficiency, 51 raw bytes).
- `"hex"`: Lowercase hexadecimal (50% efficiency, 32 raw bytes).

Use [`set_default_encoding()`](#tgpack.encoding.set_default_encoding) / [`get_default_encoding()`](#tgpack.encoding.get_default_encoding) to configure the
global default encoding, and [`binary_capacity()`](#tgpack.encoding.binary_capacity) to query the raw-byte
budget for an encoding.

**Contents**

* [`CALLBACK_DATA_MAX_BYTES`](#tgpack.encoding.CALLBACK_DATA_MAX_BYTES)
* [`ENCODING_CAPACITIES`](#tgpack.encoding.ENCODING_CAPACITIES)
* [`SUPPORTED_ENCODINGS`](#tgpack.encoding.SUPPORTED_ENCODINGS)
* [`binary_capacity`](#tgpack.encoding.binary_capacity)
* [`check_size`](#tgpack.encoding.check_size)
* [`decode`](#tgpack.encoding.decode)
* [`decode_base64`](#tgpack.encoding.decode_base64)
* [`decode_base85`](#tgpack.encoding.decode_base85)
* [`decode_hex`](#tgpack.encoding.decode_hex)
* [`encode`](#tgpack.encoding.encode)
* [`encode_base64`](#tgpack.encoding.encode_base64)
* [`encode_base85`](#tgpack.encoding.encode_base85)
* [`encode_hex`](#tgpack.encoding.encode_hex)
* [`get_default_encoding`](#tgpack.encoding.get_default_encoding)
* [`set_default_encoding`](#tgpack.encoding.set_default_encoding)

<a id="tgpack.encoding.CALLBACK_DATA_MAX_BYTES"></a>

### tgpack.encoding.CALLBACK_DATA_MAX_BYTES *: int* *= 64*

Telegram’s maximum size of `callback_data` in bytes.

<a id="tgpack.encoding.ENCODING_CAPACITIES"></a>

### tgpack.encoding.ENCODING_CAPACITIES *: dict[str, int]* *= {'base64': 48, 'base85': 51, 'hex': 32}*

Maximum raw byte count per encoding that fits in [`CALLBACK_DATA_MAX_BYTES`](#tgpack.encoding.CALLBACK_DATA_MAX_BYTES).

<a id="tgpack.encoding.SUPPORTED_ENCODINGS"></a>

### tgpack.encoding.SUPPORTED_ENCODINGS *: tuple[str, ...]* *= ('base64', 'base85', 'hex')*

Names of the supported encodings.

<a id="tgpack.encoding.binary_capacity"></a>

### tgpack.encoding.binary_capacity(encoding: str | None = None) → int

Return the maximum raw binary byte count that fits in Telegram’s 64-byte
`callback_data` limit for *encoding*.

* **Parameters:**
  **encoding** (*str* *,* *optional*) – One of [`SUPPORTED_ENCODINGS`](#tgpack.encoding.SUPPORTED_ENCODINGS). Defaults to
  [`get_default_encoding()`](#tgpack.encoding.get_default_encoding).
* **Returns:**
  Maximum raw byte capacity (`48` for base64, `51` for base85,
  `32` for hex).
* **Return type:**
  int
* **Raises:**
  **ValueError** – If *encoding* is not recognized.

<a id="tgpack.encoding.check_size"></a>

### tgpack.encoding.check_size(encoded: str, limit: int = 64) → bool

Check if an encoded string fits within the Telegram byte limit (1-64).

* **Parameters:**
  * **encoded** (*str*) – The encoded callback data string.
  * **limit** (*int* *,* *optional*) – Maximum UTF-8 byte count (default `64`).
* **Returns:**
  `True` if the string is between 1 and *limit* UTF-8 bytes.
* **Return type:**
  bool

<a id="tgpack.encoding.decode"></a>

### tgpack.encoding.decode(text: str, encoding: str | None = None) → bytes

Decode a string back to binary data.

* **Parameters:**
  * **text** (*str*) – Encoded string.
  * **encoding** (*str* *,* *optional*) – One of [`SUPPORTED_ENCODINGS`](#tgpack.encoding.SUPPORTED_ENCODINGS).
* **Returns:**
  Original binary data.
* **Return type:**
  bytes
* **Raises:**
  **ValueError** – If *encoding* is not recognized.

<a id="tgpack.encoding.decode_base64"></a>

### tgpack.encoding.decode_base64(text: str) → bytes

Decode a URL-safe Base64 string (with or without padding).

* **Parameters:**
  **text** (*str*) – Base64-encoded string.
* **Returns:**
  Original binary data.
* **Return type:**
  bytes

### Examples

```python
>>> decode_base64('AQID')
b'\x01\x02\x03'
```

<a id="tgpack.encoding.decode_base85"></a>

### tgpack.encoding.decode_base85(text: str) → bytes

Decode a Base85 string to bytes.

* **Parameters:**
  **text** (*str*) – Base85-encoded string.
* **Returns:**
  Original binary data.
* **Return type:**
  bytes

<a id="tgpack.encoding.decode_hex"></a>

### tgpack.encoding.decode_hex(text: str) → bytes

Decode a hexadecimal string to bytes.

* **Parameters:**
  **text** (*str*) – Hex-encoded string.
* **Returns:**
  Original binary data.
* **Return type:**
  bytes

### Examples

```python
>>> decode_hex('dead')
b'\xde\xad'
```

<a id="tgpack.encoding.encode"></a>

### tgpack.encoding.encode(data: bytes, encoding: str | None = None) → str

Encode binary data using the specified encoding.

* **Parameters:**
  * **data** (*bytes*) – Raw binary data.
  * **encoding** (*str* *,* *optional*) – One of [`SUPPORTED_ENCODINGS`](#tgpack.encoding.SUPPORTED_ENCODINGS). Defaults to
    [`get_default_encoding()`](#tgpack.encoding.get_default_encoding).
* **Returns:**
  Encoded string.
* **Return type:**
  str
* **Raises:**
  **ValueError** – If *encoding* is not recognized.

<a id="tgpack.encoding.encode_base64"></a>

### tgpack.encoding.encode_base64(data: bytes) → str

Encode bytes to URL-safe Base64 without padding.

* **Parameters:**
  **data** (*bytes*) – Raw binary data.
* **Returns:**
  URL-safe Base64 string (no `=` padding).
* **Return type:**
  str

### Examples

```python
>>> encode_base64(b"\x01\x02\x03")
'AQID'
```

<a id="tgpack.encoding.encode_base85"></a>

### tgpack.encoding.encode_base85(data: bytes) → str

Encode bytes to RFC 1924 / git-style Base85.

Achieves ~80% efficiency (up to 51 raw bytes in Telegram’s 64-byte limit).

* **Parameters:**
  **data** (*bytes*) – Raw binary data.
* **Returns:**
  ASCII Base85 string.
* **Return type:**
  str

<a id="tgpack.encoding.encode_hex"></a>

### tgpack.encoding.encode_hex(data: bytes) → str

Encode bytes to lowercase hexadecimal.

* **Parameters:**
  **data** (*bytes*) – Raw binary data.
* **Returns:**
  Hex string (2 characters per byte).
* **Return type:**
  str

### Examples

```python
>>> encode_hex(b"\xDE\xAD")
'dead'
```

<a id="tgpack.encoding.get_default_encoding"></a>

### tgpack.encoding.get_default_encoding() → str

Return the current global default encoding.

* **Returns:**
  One of [`SUPPORTED_ENCODINGS`](#tgpack.encoding.SUPPORTED_ENCODINGS).
* **Return type:**
  str

<a id="tgpack.encoding.set_default_encoding"></a>

### tgpack.encoding.set_default_encoding(encoding: str) → None

Set the global default encoding used by `pack()`, `unpack()`, `fits()`,
`encode()`, `decode()`, and [`CallbackRouter`](tgpack.registry#tgpack.registry.CallbackRouter).

* **Parameters:**
  **encoding** (*str*) – One of [`SUPPORTED_ENCODINGS`](#tgpack.encoding.SUPPORTED_ENCODINGS).
* **Raises:**
  **ValueError** – If *encoding* is not recognized.
