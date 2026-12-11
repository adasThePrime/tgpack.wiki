<a id="module-tgpack.encoding"></a>

<a id="tgpack-encoding-module"></a>

# tgpack.encoding module

String encoding/decoding utilities for converting binary data to Telegram-safe
callback data.

Telegram `callback_data` is limited to 64 **bytes** of UTF-8. URL-safe Base64
(without padding) is the default encoding because it achieves ~75% efficiency
(48 usable binary bytes).

**Contents**

* [`check_size`](#tgpack.encoding.check_size)
* [`decode`](#tgpack.encoding.decode)
* [`decode_base64`](#tgpack.encoding.decode_base64)
* [`decode_hex`](#tgpack.encoding.decode_hex)
* [`encode`](#tgpack.encoding.encode)
* [`encode_base64`](#tgpack.encoding.encode_base64)
* [`encode_hex`](#tgpack.encoding.encode_hex)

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

### tgpack.encoding.decode(text: str, encoding: str = 'base64') → bytes

Decode a string back to binary data.

* **Parameters:**
  * **text** (*str*) – Encoded string.
  * **encoding** (*str optional*) – `"base64"` (default) or `"hex"`.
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

### tgpack.encoding.encode(data: bytes, encoding: str = 'base64') → str

Encode binary data using the specified encoding.

* **Parameters:**
  * **data** (*bytes*) – Raw binary data.
  * **encoding** (*str* *,* *optional*) – `"base64"` (default) or `"hex"`.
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
