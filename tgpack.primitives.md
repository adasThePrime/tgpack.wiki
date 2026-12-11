<a id="module-tgpack.primitives"></a>

<a id="tgpack-primitives-module"></a>

# tgpack.primitives module

Low-level standalone pack/unpack functions for every primitive type.

These functions work directly with `bytes` object and byte offsets, without requiring
schema definitions.

All `unpack_*` functions return `(value, new_offset)` tuples so they can be chained
sequentially over a byte buffer.

**Contents**

* [`pack_bitflags`](#tgpack.primitives.pack_bitflags)
* [`pack_bool`](#tgpack.primitives.pack_bool)
* [`pack_fixed_bytes`](#tgpack.primitives.pack_fixed_bytes)
* [`pack_fixed_string`](#tgpack.primitives.pack_fixed_string)
* [`pack_float16`](#tgpack.primitives.pack_float16)
* [`pack_float32`](#tgpack.primitives.pack_float32)
* [`pack_int16`](#tgpack.primitives.pack_int16)
* [`pack_int32`](#tgpack.primitives.pack_int32)
* [`pack_int64`](#tgpack.primitives.pack_int64)
* [`pack_int8`](#tgpack.primitives.pack_int8)
* [`pack_many`](#tgpack.primitives.pack_many)
* [`pack_raw_bytes`](#tgpack.primitives.pack_raw_bytes)
* [`pack_string`](#tgpack.primitives.pack_string)
* [`pack_uint16`](#tgpack.primitives.pack_uint16)
* [`pack_uint32`](#tgpack.primitives.pack_uint32)
* [`pack_uint64`](#tgpack.primitives.pack_uint64)
* [`pack_uint8`](#tgpack.primitives.pack_uint8)
* [`pack_varint`](#tgpack.primitives.pack_varint)
* [`unpack_bitflags`](#tgpack.primitives.unpack_bitflags)
* [`unpack_bool`](#tgpack.primitives.unpack_bool)
* [`unpack_fixed_bytes`](#tgpack.primitives.unpack_fixed_bytes)
* [`unpack_fixed_string`](#tgpack.primitives.unpack_fixed_string)
* [`unpack_float16`](#tgpack.primitives.unpack_float16)
* [`unpack_float32`](#tgpack.primitives.unpack_float32)
* [`unpack_int16`](#tgpack.primitives.unpack_int16)
* [`unpack_int32`](#tgpack.primitives.unpack_int32)
* [`unpack_int64`](#tgpack.primitives.unpack_int64)
* [`unpack_int8`](#tgpack.primitives.unpack_int8)
* [`unpack_raw_bytes`](#tgpack.primitives.unpack_raw_bytes)
* [`unpack_string`](#tgpack.primitives.unpack_string)
* [`unpack_uint16`](#tgpack.primitives.unpack_uint16)
* [`unpack_uint32`](#tgpack.primitives.unpack_uint32)
* [`unpack_uint64`](#tgpack.primitives.unpack_uint64)
* [`unpack_uint8`](#tgpack.primitives.unpack_uint8)
* [`unpack_varint`](#tgpack.primitives.unpack_varint)

<a id="tgpack.primitives.pack_bitflags"></a>

### tgpack.primitives.pack_bitflags(\*\*flags: bool) → bytes

Pack named boolean flags into a single byte.

* **Parameters:**
  **\*\*flags** (*bool*) – Named flags (up to 8).
* **Returns:**
  1-byte bitmask.
* **Return type:**
  bytes
* **Raises:**
  **ValueError** – If more than 8 flags are passed or a flag value is not `bool` or `int`.

### Examples

```python
>>> pack_bitflags(a=True, b=False, c=True)
b'\x05'
```

<a id="tgpack.primitives.pack_bool"></a>

### tgpack.primitives.pack_bool(value: bool) → bytes

Pack a boolean as a single byte (0x00 for False, 0x01 for True).

* **Parameters:**
  **value** (*bool*) – Boolean value.
* **Returns:**
  1-byte representation.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_fixed_bytes"></a>

### tgpack.primitives.pack_fixed_bytes(value: bytes | bytearray | memoryview, size: int) → bytes

Pack bytes into exactly *size* bytes (zero-padded).

* **Parameters:**
  * **value** (*bytes* *|* *bytearray* *|* *memoryview*) – Bytes to pack.
  * **size** (*int*) – Fixed byte width.
* **Returns:**
  Exactly *size* bytes.
* **Return type:**
  bytes
* **Raises:**
  **ValueError** – If *value* exceeds *size* bytes.

<a id="tgpack.primitives.pack_fixed_string"></a>

### tgpack.primitives.pack_fixed_string(value: str, size: int) → bytes

Pack a string into exactly *size* bytes (zero-padded).

* **Parameters:**
  * **value** (*str*) – String to pack.
  * **size** (*int*) – Fixed byte width.
* **Returns:**
  Exactly *size* bytes.
* **Return type:**
  bytes
* **Raises:**
  **ValueError** – If the UTF-8 encoding exceeds *size* bytes.

<a id="tgpack.primitives.pack_float16"></a>

### tgpack.primitives.pack_float16(value: float) → bytes

Pack a half-precision (16-bit) float.

* **Parameters:**
  **value** (*float*) – Floating-point value.
* **Returns:**
  2-byte IEEE 754 half-precision.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_float32"></a>

### tgpack.primitives.pack_float32(value: float) → bytes

Pack a single-precision (32-bit) float.

* **Parameters:**
  **value** (*float*) – Floating-point value.
* **Returns:**
  4-byte IEEE 754 single-precision.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_int16"></a>

### tgpack.primitives.pack_int16(value: int) → bytes

Pack a signed 16-bit integer.

* **Parameters:**
  **value** (*int*) – Value in range -32,768 to 32,767.
* **Returns:**
  2-byte big-endian two’s complement.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_int32"></a>

### tgpack.primitives.pack_int32(value: int) → bytes

Pack a signed 32-bit integer.

* **Parameters:**
  **value** (*int*) – Value in range -2,147,483,648 to 2,147,483,647.
* **Returns:**
  4-byte big-endian two’s complement.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_int64"></a>

### tgpack.primitives.pack_int64(value: int) → bytes

Pack a signed 64-bit integer.

* **Parameters:**
  **value** (*int*) – Value in range -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807.
* **Returns:**
  8-byte big-endian two’s complement.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_int8"></a>

### tgpack.primitives.pack_int8(value: int) → bytes

Pack a signed 8-bit integer.

* **Parameters:**
  **value** (*int*) – Value in range -128 to 127.
* **Returns:**
  1-byte two’s complement representation.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_many"></a>

### tgpack.primitives.pack_many(\*items: tuple) → bytes

Pack multiple values by calling their pack functions.

* **Parameters:**
  **\*items** (*tuple*) – Each item is `(pack_func, value)` or
  `(pack_func, value, extra_arg)`.
* **Returns:**
  Concatenated packed bytes.
* **Return type:**
  bytes

### Examples

```python
>>> data = pack_many(
...    (pack_uint8, 0x01),
...    (pack_uint16, 1000),
...    (pack_bool, True)
... )
```

<a id="tgpack.primitives.pack_raw_bytes"></a>

### tgpack.primitives.pack_raw_bytes(value: bytes | bytearray | memoryview) → bytes

Pack raw bytes with a varint length prefix.

* **Parameters:**
  **value** (*bytes* *|* *bytearray* *|* *memoryview*) – Bytes to pack.
* **Returns:**
  Varint-prefixed bytes.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_string"></a>

### tgpack.primitives.pack_string(value: str) → bytes

Pack a UTF-8 string with a varint length prefix.

* **Parameters:**
  **value** (*str*) – String to pack.
* **Returns:**
  Varint-prefixed UTF-8 bytes.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_uint16"></a>

### tgpack.primitives.pack_uint16(value: int) → bytes

Pack an unsigned 16-bit integer.

* **Parameters:**
  **value** (*int*) – Value in range 0 to 65,535.
* **Returns:**
  2-byte big-endian representation.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_uint32"></a>

### tgpack.primitives.pack_uint32(value: int) → bytes

Pack an unsigned 32-bit integer.

* **Parameters:**
  **value** (*int*) – Value in range 0 to 4,294,967,295.
* **Returns:**
  4-byte big-endian representation.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_uint64"></a>

### tgpack.primitives.pack_uint64(value: int) → bytes

Pack an unsigned 64-bit integer.

* **Parameters:**
  **value** (*int*) – Value in range 0 to 18,446,744,073,709,551,615.
* **Returns:**
  8-byte big-endian representation.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_uint8"></a>

### tgpack.primitives.pack_uint8(value: int) → bytes

Pack an unsigned 8-bit integer.

* **Parameters:**
  **value** (*int*) – Value in range 0 to 255.
* **Returns:**
  1-byte unsigned representation.
* **Return type:**
  bytes

<a id="tgpack.primitives.pack_varint"></a>

### tgpack.primitives.pack_varint(value: int) → bytes

Pack a non-negative integer as a variable-length integer.

Uses the LEB128-style encoding: 7 data bits per byte, with the high bit set on all
bytes except the last.

* **Parameters:**
  **value** (*int*) – Non-negative integer to pack (0 to 4,294,967,295).
* **Returns:**
  1-5 byte varint encoding.
* **Return type:**
  bytes
* **Raises:**
  **ValueError** – If the value is negative, exceeds 4,294,967,295, or is not an integer.

<a id="tgpack.primitives.unpack_bitflags"></a>

### tgpack.primitives.unpack_bitflags(data: bytes | bytearray | memoryview, names: list[str], offset: int = 0) → tuple[dict[str, bool], int]

Unpack a bitmask byte into named boolean flags.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **names** (*list* *[**str* *]*) – Flag names in bit order (LSB first, up to 8 unique names).
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(flags_dict, new_offset)`
* **Return type:**
  tuple[dict[str, bool], int]
* **Raises:**
  **ValueError** – If *names* has more than 8 items, contains duplicates, or the
      buffer is truncated.

<a id="tgpack.primitives.unpack_bool"></a>

### tgpack.primitives.unpack_bool(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[bool, int]

Unpack a boolean from a single byte.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[bool, int]

<a id="tgpack.primitives.unpack_fixed_bytes"></a>

### tgpack.primitives.unpack_fixed_bytes(data: bytes | bytearray | memoryview, size: int, offset: int = 0) → tuple[bytes, int]

Unpack exactly *size* bytes.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **size** (*int*) – Fixed byte width.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[bytes, int]

<a id="tgpack.primitives.unpack_fixed_string"></a>

### tgpack.primitives.unpack_fixed_string(data: bytes | bytearray | memoryview, size: int, offset: int = 0) → tuple[str, int]

Unpack a fixed-width string (strips trailing NUL bytes).

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **size** (*int*) – Fixed byte width.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[str, int]

<a id="tgpack.primitives.unpack_float16"></a>

### tgpack.primitives.unpack_float16(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[float, int]

Unpack a half-precision (16-bit) float.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[float, int]

<a id="tgpack.primitives.unpack_float32"></a>

### tgpack.primitives.unpack_float32(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[float, int]

Unpack a single-precision (32-bit) float.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[float, int]

<a id="tgpack.primitives.unpack_int16"></a>

### tgpack.primitives.unpack_int16(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[int, int]

Unpack a signed 16-bit integer.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[int, int]

<a id="tgpack.primitives.unpack_int32"></a>

### tgpack.primitives.unpack_int32(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[int, int]

Unpack a signed 32-bit integer.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[int, int]

<a id="tgpack.primitives.unpack_int64"></a>

### tgpack.primitives.unpack_int64(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[int, int]

Unpack a signed 64-bit integer.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[int, int]

<a id="tgpack.primitives.unpack_int8"></a>

### tgpack.primitives.unpack_int8(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[int, int]

Unpack a signed 8-bit integer.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[int, int]

<a id="tgpack.primitives.unpack_raw_bytes"></a>

### tgpack.primitives.unpack_raw_bytes(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[bytes, int]

Unpack varint-prefixed raw bytes.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[bytes, int]

<a id="tgpack.primitives.unpack_string"></a>

### tgpack.primitives.unpack_string(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[str, int]

Unpack a varint-prefixed UTF-8 string.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[str, int]

<a id="tgpack.primitives.unpack_uint16"></a>

### tgpack.primitives.unpack_uint16(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[int, int]

Unpack an unsigned 16-bit integer.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[int, int]

<a id="tgpack.primitives.unpack_uint32"></a>

### tgpack.primitives.unpack_uint32(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[int, int]

Unpack an unsigned 32-bit integer.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[int, int]

<a id="tgpack.primitives.unpack_uint64"></a>

### tgpack.primitives.unpack_uint64(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[int, int]

Unpack an unsigned 64-bit integer.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[int, int]

<a id="tgpack.primitives.unpack_uint8"></a>

### tgpack.primitives.unpack_uint8(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[int, int]

Unpack an unsigned 8-bit integer.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`.
* **Return type:**
  tuple[int, int]

<a id="tgpack.primitives.unpack_varint"></a>

### tgpack.primitives.unpack_varint(data: bytes | bytearray | memoryview, offset: int = 0) → tuple[int, int]

Unpack a variable-length integer.

* **Parameters:**
  * **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Source buffer.
  * **offset** (*int* *,* *optional*) – Byte offset (default `0`).
* **Returns:**
  `(value, new_offset)`
* **Return type:**
  tuple[int, int]
* **Raises:**
  **ValueError** – If the varint is truncated or exceeds 4,294,967,295.
