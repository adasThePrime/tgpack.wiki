<a id="module-tgpack.schema"></a>

<a id="tgpack-schema-module"></a>

# tgpack.schema module

Declarative schema system for Telegram callback data.

Provides [`CallbackData`](#tgpack.schema.CallbackData), the base class for defining typed callback-data schemas
with compact binary serialization.

### Examples

```python
>>> from tgpack import CallbackData, UInt8, UInt16, Bool
>>>
>>> class Vote(CallbackData, prefix=1):
...     poll_id: UInt16
...     option_id: UInt8
...     anon: Bool = False
>>> data = Vote(poll_id=67, option_id=3).pack()
>>> v = Vote.unpack(data)
>>> v.poll_id, v.option_id, v.anon
(67, 3, False)
```

**Contents**

* [`CallbackData`](#tgpack.schema.CallbackData)
  * [`byte_size`](#tgpack.schema.CallbackData.byte_size)
  * [`copy`](#tgpack.schema.CallbackData.copy)
  * [`describe`](#tgpack.schema.CallbackData.describe)
  * [`fits`](#tgpack.schema.CallbackData.fits)
  * [`from_dict`](#tgpack.schema.CallbackData.from_dict)
  * [`hexdump`](#tgpack.schema.CallbackData.hexdump)
  * [`max_size`](#tgpack.schema.CallbackData.max_size)
  * [`min_size`](#tgpack.schema.CallbackData.min_size)
  * [`pack`](#tgpack.schema.CallbackData.pack)
  * [`pack_bytes`](#tgpack.schema.CallbackData.pack_bytes)
  * [`to_dict`](#tgpack.schema.CallbackData.to_dict)
  * [`unpack`](#tgpack.schema.CallbackData.unpack)
  * [`unpack_bytes`](#tgpack.schema.CallbackData.unpack_bytes)
* [`decode_prefix`](#tgpack.schema.decode_prefix)
* [`encode_prefix`](#tgpack.schema.encode_prefix)

<a id="tgpack.schema.CallbackData"></a>

### *class* tgpack.schema.CallbackData(\*\*kwargs: Any)

Bases: `object`

Declarative base class for Telegram callback-data schemas.

Subclass this and annotate fields with [`tgpack.fields`](tgpack.fields#module-tgpack.fields) types. Set `prefix=N`
to assign a unique routing prefix.

* **Parameters:**
  **\*\*kwargs** – Field values matching the class annotations.

### Examples

```python
>>> from tgpack import CallbackData, UInt8, UInt16
>>>
>>> class Vote(CallbackData, prefix=1):
...     poll_id: UInt16
...     option_id: UInt8
>>>
>>> v = Vote(poll_id=67, option_id=3)
>>> data = v.pack()
>>> Vote.unpack(data).poll_id
67
```

<a id="tgpack.schema.CallbackData.byte_size"></a>

#### byte_size() → int

Packed byte count for this instance.

* **Returns:**
  Number of raw bytes when packed.
* **Return type:**
  int

<a id="tgpack.schema.CallbackData.copy"></a>

#### copy(\*\*overrides: Any) → \_T

Create a copy, optionally overriding field values.

* **Parameters:**
  **\*\*overrides** – Field values to override in the copy.
* **Returns:**
  A new instance with the same (or overridden) values.
* **Return type:**
  [CallbackData](#tgpack.schema.CallbackData)

<a id="tgpack.schema.CallbackData.describe"></a>

#### *classmethod* describe() → None

Print a human-readable description of the schema and its fields to stdout.

<a id="tgpack.schema.CallbackData.fits"></a>

#### *classmethod* fits(encoding: str | None = None) → bool

Check if worst-case size fits Telegram’s callback-data limit.

* **Parameters:**
  **encoding** (*str* *,* *optional*) – Encoding to check against. One of
  [`SUPPORTED_ENCODINGS`](tgpack.encoding#tgpack.encoding.SUPPORTED_ENCODINGS).
* **Returns:**
  `True` if the schema always fits.
* **Return type:**
  bool

<a id="tgpack.schema.CallbackData.from_dict"></a>

#### *classmethod* from_dict(data: dict[str, Any]) → \_T

Create an instance from a dictionary.

* **Parameters:**
  **data** (*dict* *[**str* *,* *Any* *]*) – Field name -> value mapping.
* **Returns:**
  A new instance.
* **Return type:**
  [CallbackData](#tgpack.schema.CallbackData)

<a id="tgpack.schema.CallbackData.hexdump"></a>

#### hexdump() → str

Hex dump of the packed binary data.

* **Returns:**
  Class name followed by space-separated hex bytes.
* **Return type:**
  str

<a id="tgpack.schema.CallbackData.max_size"></a>

#### *classmethod* max_size() → int | float

Maximum packed size in bytes.

* **Returns:**
  Sum of prefix size and all fields’ maximum sizes (`float("inf")` if any
  field is unbounded).
* **Return type:**
  int | float

<a id="tgpack.schema.CallbackData.min_size"></a>

#### *classmethod* min_size() → int

Minimum packed size in bytes.

* **Returns:**
  Sum of prefix and all fields’ minimum sizes.
* **Return type:**
  int

<a id="tgpack.schema.CallbackData.pack"></a>

#### pack(, encoding: str | None = None, validate_size: bool = True) → str

Pack the callback data into a compact string.

* **Parameters:**
  * **encoding** (*str* *,* *optional*) – Encoding to use for the packed data. One of
    [`SUPPORTED_ENCODINGS`](tgpack.encoding#tgpack.encoding.SUPPORTED_ENCODINGS).
  * **validate_size** (*bool* *,* *optional*) – Raise [`SizeLimitError`](tgpack.exceptions#tgpack.exceptions.SizeLimitError) if the result exceeds
    Telegram’s 64-byte limit (default: `True`).
* **Returns:**
  Packed callback data as a string.
* **Return type:**
  str
* **Raises:**
  [**SizeLimitError**](tgpack.exceptions#tgpack.exceptions.SizeLimitError) – If *validate_size* is `True` and the packed data exceeds 64 bytes.

<a id="tgpack.schema.CallbackData.pack_bytes"></a>

#### pack_bytes() → bytes

Pack the callback data into raw bytes.

* **Returns:**
  Packed callback data as raw bytes.
* **Return type:**
  bytes

<a id="tgpack.schema.CallbackData.to_dict"></a>

#### to_dict() → dict[str, Any]

Convert to a plain dictionary.

Enum values are converted to their integer representation.

* **Returns:**
  Field name -> value mapping.
* **Return type:**
  dict[str, Any]

<a id="tgpack.schema.CallbackData.unpack"></a>

#### *classmethod* unpack(data: str | bytes | bytearray | memoryview, , encoding: str | None = None) → \_T

Unpack callback data from a string or bytes.

Accepts both encoded strings and raw bytes. When *data* is `bytes` it is
treated as raw packed data and the *encoding* parameter is ignored.

* **Parameters:**
  * **data** (*str* *|* *bytes* *|* *bytearray* *|* *memoryview*) – The packed callback data to unpack.
  * **encoding** (*str* *,* *optional*) – Encoding of the packed data if *data* is a string. One of
    [`SUPPORTED_ENCODINGS`](tgpack.encoding#tgpack.encoding.SUPPORTED_ENCODINGS).
* **Returns:**
  An instance of this schema class.
* **Return type:**
  [CallbackData](#tgpack.schema.CallbackData)
* **Raises:**
  * **ValueError** – If *encoding* is not supported.
  * [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If the data is malformed or does not match the expected schema.

<a id="tgpack.schema.CallbackData.unpack_bytes"></a>

#### *classmethod* unpack_bytes(data: bytes | bytearray | memoryview) → \_T

Unpack callback data from raw bytes.

* **Parameters:**
  **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Raw binary data (as produced by [`pack_bytes()`](#tgpack.schema.CallbackData.pack_bytes)).
* **Returns:**
  An instance of this schema class.
* **Return type:**
  [CallbackData](#tgpack.schema.CallbackData)
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If the data is malformed or does not match the expected schema.

<a id="tgpack.schema.decode_prefix"></a>

### tgpack.schema.decode_prefix(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → int

Decode a VarInt prefix from *reader*.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  Decoded prefix value.
* **Return type:**
  int
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If the prefix is overlong, truncated, or exceeds 3 bytes.

<a id="tgpack.schema.encode_prefix"></a>

### tgpack.schema.encode_prefix(prefix: int) → bytes

Encode a schema prefix as a 1-3 byte VarInt.

* **Parameters:**
  **prefix** (*int*) – Non-negative prefix value.
* **Returns:**
  VarInt-encoded prefix.
* **Return type:**
  bytes
