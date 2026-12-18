<a id="module-tgpack.fields"></a>

<a id="tgpack-fields-module"></a>

# tgpack.fields module

Field type definitions for Telegram callback data schemas.

Each field type knows how to validate, write (serialize) and read (deserialize) its
values. Field types are used as **annotations** on [`CallbackData`](tgpack.schema#tgpack.schema.CallbackData)
subclasses:

```python
class Vote(CallbackData, prefix=1):
    poll_id: UInt16
    option: UInt8
```

Parameterized fields use `__class_getitem__`:

```python
name: FixedStr[10]
color: Enum8[Color]
flags: BitFlags["read", "write"]
extra: Maybe[UInt32]
```

The [`field()`](#tgpack.fields.field) function provides defaults and validators:

```python
score: UInt8 = field(ge=0, le=100, default=50)
```

**Contents**

* [`Array`](#tgpack.fields.Array)
  * [`read`](#tgpack.fields.Array.read)
  * [`size_of`](#tgpack.fields.Array.size_of)
  * [`validate`](#tgpack.fields.Array.validate)
  * [`write`](#tgpack.fields.Array.write)
* [`BitFlags`](#tgpack.fields.BitFlags)
  * [`read`](#tgpack.fields.BitFlags.read)
  * [`validate`](#tgpack.fields.BitFlags.validate)
  * [`write`](#tgpack.fields.BitFlags.write)
* [`BitStruct`](#tgpack.fields.BitStruct)
  * [`read`](#tgpack.fields.BitStruct.read)
  * [`validate`](#tgpack.fields.BitStruct.validate)
  * [`write`](#tgpack.fields.BitStruct.write)
* [`Bits`](#tgpack.fields.Bits)
  * [`read`](#tgpack.fields.Bits.read)
  * [`validate`](#tgpack.fields.Bits.validate)
  * [`write`](#tgpack.fields.Bits.write)
* [`Bool`](#tgpack.fields.Bool)
  * [`read`](#tgpack.fields.Bool.read)
  * [`validate`](#tgpack.fields.Bool.validate)
  * [`write`](#tgpack.fields.Bool.write)
* [`Enum16`](#tgpack.fields.Enum16)
* [`Enum8`](#tgpack.fields.Enum8)
* [`Field`](#tgpack.fields.Field)
  * [`min_size`](#tgpack.fields.Field.min_size)
  * [`max_size`](#tgpack.fields.Field.max_size)
  * [`fixed_size`](#tgpack.fields.Field.fixed_size)
  * [`read`](#tgpack.fields.Field.read)
  * [`size_of`](#tgpack.fields.Field.size_of)
  * [`validate`](#tgpack.fields.Field.validate)
  * [`write`](#tgpack.fields.Field.write)
* [`FieldInfo`](#tgpack.fields.FieldInfo)
  * [`name`](#tgpack.fields.FieldInfo.name)
  * [`field`](#tgpack.fields.FieldInfo.field)
  * [`default`](#tgpack.fields.FieldInfo.default)
  * [`validators`](#tgpack.fields.FieldInfo.validators)
  * [`has_default`](#tgpack.fields.FieldInfo.has_default)
  * [`is_maybe`](#tgpack.fields.FieldInfo.is_maybe)
  * [`has_validators`](#tgpack.fields.FieldInfo.has_validators)
* [`FieldSpec`](#tgpack.fields.FieldSpec)
  * [`default`](#tgpack.fields.FieldSpec.default)
  * [`validators`](#tgpack.fields.FieldSpec.validators)
* [`FixedBytes`](#tgpack.fields.FixedBytes)
  * [`read`](#tgpack.fields.FixedBytes.read)
  * [`validate`](#tgpack.fields.FixedBytes.validate)
  * [`write`](#tgpack.fields.FixedBytes.write)
* [`FixedStr`](#tgpack.fields.FixedStr)
  * [`read`](#tgpack.fields.FixedStr.read)
  * [`validate`](#tgpack.fields.FixedStr.validate)
  * [`write`](#tgpack.fields.FixedStr.write)
* [`Float16`](#tgpack.fields.Float16)
* [`Float32`](#tgpack.fields.Float32)
* [`Int16`](#tgpack.fields.Int16)
* [`Int32`](#tgpack.fields.Int32)
* [`Int64`](#tgpack.fields.Int64)
* [`Int8`](#tgpack.fields.Int8)
  * [`read`](#tgpack.fields.Int8.read)
  * [`write`](#tgpack.fields.Int8.write)
* [`MISSING`](#tgpack.fields.MISSING)
* [`Maybe`](#tgpack.fields.Maybe)
  * [`read`](#tgpack.fields.Maybe.read)
  * [`validate`](#tgpack.fields.Maybe.validate)
  * [`write`](#tgpack.fields.Maybe.write)
* [`RawBytes`](#tgpack.fields.RawBytes)
  * [`read`](#tgpack.fields.RawBytes.read)
  * [`validate`](#tgpack.fields.RawBytes.validate)
  * [`write`](#tgpack.fields.RawBytes.write)
* [`SVarInt`](#tgpack.fields.SVarInt)
  * [`read`](#tgpack.fields.SVarInt.read)
  * [`size_of`](#tgpack.fields.SVarInt.size_of)
  * [`validate`](#tgpack.fields.SVarInt.validate)
  * [`write`](#tgpack.fields.SVarInt.write)
* [`Str`](#tgpack.fields.Str)
  * [`read`](#tgpack.fields.Str.read)
  * [`size_of`](#tgpack.fields.Str.size_of)
  * [`validate`](#tgpack.fields.Str.validate)
  * [`write`](#tgpack.fields.Str.write)
* [`Timestamp32`](#tgpack.fields.Timestamp32)
  * [`read`](#tgpack.fields.Timestamp32.read)
  * [`validate`](#tgpack.fields.Timestamp32.validate)
  * [`write`](#tgpack.fields.Timestamp32.write)
* [`UInt16`](#tgpack.fields.UInt16)
* [`UInt32`](#tgpack.fields.UInt32)
* [`UInt64`](#tgpack.fields.UInt64)
* [`UInt8`](#tgpack.fields.UInt8)
  * [`read`](#tgpack.fields.UInt8.read)
  * [`write`](#tgpack.fields.UInt8.write)
* [`UUID`](#tgpack.fields.UUID)
  * [`read`](#tgpack.fields.UUID.read)
  * [`validate`](#tgpack.fields.UUID.validate)
  * [`write`](#tgpack.fields.UUID.write)
* [`VarInt`](#tgpack.fields.VarInt)
  * [`read`](#tgpack.fields.VarInt.read)
  * [`size_of`](#tgpack.fields.VarInt.size_of)
  * [`validate`](#tgpack.fields.VarInt.validate)
  * [`write`](#tgpack.fields.VarInt.write)
* [`custom_type`](#tgpack.fields.custom_type)
* [`field`](#tgpack.fields.field)

<a id="tgpack.fields.Array"></a>

### *class* tgpack.fields.Array

Bases: [`Field`](#tgpack.fields.Field)

Variable-length list of homogeneous items with a VarInt length prefix.

Supports both unbounded `Array[T]` and bounded `Array[T, max_len]` forms:

- `Array[UInt8]` - any number of `UInt8` items
- `Array[UInt8, 8]` - up to 8 `UInt8` items (enables `fits()`)

Accepts `list` or `tuple` on input and returns a `list` on unpack.

<a id="tgpack.fields.Array.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → list[Any]

Deserialize a length-prefixed list of items from *reader*.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  Deserialized list of items.
* **Return type:**
  list[Any]
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If the length exceeds `max_len` or bytes are truncated/malformed.

<a id="tgpack.fields.Array.size_of"></a>

#### size_of(value: list[Any] | tuple[Any, ...]) → int

Exact packed byte size of *value*.

* **Parameters:**
  **value** (*list* *[**Any* *]*  *|* *tuple* *[**Any* *,*  *...* *]*) – Sequence of items to measure.
* **Returns:**
  Total byte size including the VarInt length prefix.
* **Return type:**
  int

<a id="tgpack.fields.Array.validate"></a>

#### validate(value: Any) → None

Validate a sequence of items against length and inner-field constraints.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not a `list`/`tuple`, exceeds `max_len`, or any element
      fails inner validation.

<a id="tgpack.fields.Array.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: list[Any] | tuple[Any, ...]) → None

Serialize the length prefix and each item into *buf*.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*list* *[**Any* *]*  *|* *tuple* *[**Any* *,*  *...* *]*) – Sequence of items to serialize.

<a id="tgpack.fields.BitFlags"></a>

### *class* tgpack.fields.BitFlags

Bases: [`Field`](#tgpack.fields.Field)

Named boolean flags packed into a single byte (up to 8 flags).

Must be parameterized: `BitFlags["flag1", "flag2", ...]`.

Accepts either a `dict[str, bool]` or an `int` bitmask.

### Examples

```python
>>> perms: BitFlags["read", "write", "exec"]
```

<a id="tgpack.fields.BitFlags.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → dict[str, bool]

Deserialize a bitmask byte to named flags.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  Flag name -> boolean mapping.
* **Return type:**
  dict[str, bool]
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If unused high bits are non-zero

<a id="tgpack.fields.BitFlags.validate"></a>

#### validate(value: Any) → None

Validate flags dict or int bitmask.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If the value is not a dict or int, contains unknown flags, or has invalid
      types. Also raises if the int is out of range for the number of flags.

<a id="tgpack.fields.BitFlags.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: dict[str, bool] | int) → None

Serialize flags to a single bitmask byte.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*dict* *[**str* *,* *bool* *]*  *|* *int*) – Flag values.

<a id="tgpack.fields.BitStruct"></a>

### *class* tgpack.fields.BitStruct

Bases: [`Field`](#tgpack.fields.Field)

Pack multiple named unsigned bit-fields into the minimum number of bytes.

Must be parameterized with `(name, bits)` pairs:

```python
settings: BitStruct[("mode", 3), ("active", 1), ("level", 4)] # 1 byte
```

<a id="tgpack.fields.BitStruct.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → dict[str, int]

Deserialize packed bit-fields.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  Field name -> unsigned integer mapping.
* **Return type:**
  dict[str, int]
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If bytes are truncated or unused high padding bits are non-zero.

<a id="tgpack.fields.BitStruct.validate"></a>

#### validate(value: Any) → None

Validate a dictionary of named bit-field values.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not a `dict`, contains unknown keys, has invalid types, or
      any field value exceeds its configured bit width.

<a id="tgpack.fields.BitStruct.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: dict[str, int]) → None

Pack named bit-fields LSB-first into `ceil(total_bits / 8)` little-endian
bytes.

Omitted fields default to 0.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*dict* *[**str* *,* *int* *]*) – Field name -> value mapping.

<a id="tgpack.fields.Bits"></a>

### *class* tgpack.fields.Bits

Bases: [`Field`](#tgpack.fields.Field)

Unsigned N-bit integer field packed into `ceil(N / 8)` big-endian bytes.

Must be parameterized with a bit width 1 to 64: `Bits[4]`

<a id="tgpack.fields.Bits.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → int

Deserialize an unsigned N-bit integer.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  The deserialized unsigned integer.
* **Return type:**
  int
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If bytes are truncated or the value exceeds the configured bit width.

<a id="tgpack.fields.Bits.validate"></a>

#### validate(value: Any) → None

Validate an unsigned integer fits in the configured bit width.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not an `int` or is outside range 0 to 2\*\*width - 1.

<a id="tgpack.fields.Bits.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: int) → None

Serialize the unsigned N-bit integer in big-endian byte order.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*int*) – Unsigned integer to write.

<a id="tgpack.fields.Bool"></a>

### *class* tgpack.fields.Bool

Bases: [`Field`](#tgpack.fields.Field)

Boolean field stored as a single byte (`0x00` / `0x01`).

Accepts both `bool` and `int` types on input.

<a id="tgpack.fields.Bool.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → bool

Deserialize a boolean.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  The deserialized boolean value.
* **Return type:**
  bool
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If the byte is not `0x00` or `0x01`.

<a id="tgpack.fields.Bool.validate"></a>

#### validate(value: Any) → None

Validate that a value is an integer or boolean.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If the value is neither bool nor int.

<a id="tgpack.fields.Bool.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: Any) → None

Serialize the boolean.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*bool* *|* *int*) – Truthy/falsy value.

<a id="tgpack.fields.Enum16"></a>

### *class* tgpack.fields.Enum16

Bases: [`Field`](#tgpack.fields.Field)

16-bit enum field. Must be parameterized: `Enum16[MyEnum]`.

### Examples

```python
>>> class Status(IntEnum):
...     OK = 200
...     NOT_FOUND = 404
>>> status: Enum16[Status]
```

<a id="tgpack.fields.Enum8"></a>

### *class* tgpack.fields.Enum8

Bases: [`Field`](#tgpack.fields.Field)

8-bit enum field. Must be parameterized: `Enum8[MyEnum]`.

### Examples

```python
>>> class Color(IntEnum):
...     RED = 0
...     GREEN = 1
>>> color: Enum8[Color]
```

<a id="tgpack.fields.Field"></a>

### *class* tgpack.fields.Field

Bases: `object`

Abstract base for all field types.

Subclasses must implement [`validate()`](#tgpack.fields.Field.validate), [`write()`](#tgpack.fields.Field.write) and [`read()`](#tgpack.fields.Field.read). They
should also set [`min_size`](#tgpack.fields.Field.min_size) and [`max_size`](#tgpack.fields.Field.max_size).

<a id="tgpack.fields.Field.min_size"></a>

#### min_size

Minimum number of bytes this field occupies.

* **Type:**
  int | float

<a id="tgpack.fields.Field.max_size"></a>

#### max_size

Maximum number of bytes this field occupies.

* **Type:**
  int | float

<a id="tgpack.fields.Field.fixed_size"></a>

#### *property* fixed_size *: int | None*

Fixed byte size or `None` if variable-length.

* **Returns:**
  The fixed byte width, or `None` if variable-length.
* **Return type:**
  int | None

<a id="tgpack.fields.Field.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → Any

Deserialize a value from *reader*.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  The deserialized value.
* **Return type:**
  Any

<a id="tgpack.fields.Field.size_of"></a>

#### size_of(value: Any) → int

Exact byte size of *value* when serialized.

* **Parameters:**
  **value** (*Any*) – The value to measure.
* **Returns:**
  Byte count.
* **Return type:**
  int

<a id="tgpack.fields.Field.validate"></a>

#### validate(value: Any) → None

Validate that *value* is acceptable for this field.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If the value is invalid.

<a id="tgpack.fields.Field.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: Any) → None

Serialize *value* into *buf*.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*Any*) – Value to serialize.

<a id="tgpack.fields.FieldInfo"></a>

### *class* tgpack.fields.FieldInfo(name: str, field: [Field](#tgpack.fields.Field), default: Any = MISSING, validators: list[Callable] | None = None)

Bases: `object`

Metadata for a single field within a schema.

* **Parameters:**
  * **name** (*str*) – Field name.
  * **field** ([*Field*](#tgpack.fields.Field)) – The field type instance.
  * **default** (*Any* *,* *optional*) – Default value, or [`MISSING`](#tgpack.fields.MISSING).
  * **validators** (*list* *[**callable* *]* *,* *optional*) – Extra validators from [`field()`](#tgpack.fields.field).

<a id="tgpack.fields.FieldInfo.name"></a>

#### name

The field name.

* **Type:**
  str

<a id="tgpack.fields.FieldInfo.field"></a>

#### field

The field type instance.

* **Type:**
  [Field](#tgpack.fields.Field)

<a id="tgpack.fields.FieldInfo.default"></a>

#### default

Default value or [`MISSING`](#tgpack.fields.MISSING).

* **Type:**
  Any

<a id="tgpack.fields.FieldInfo.validators"></a>

#### validators

Extra validators to run after type-level validation.

* **Type:**
  list[callable]

<a id="tgpack.fields.FieldInfo.has_default"></a>

#### has_default

`True` if a default value was provided, `False` otherwise.

* **Type:**
  bool

<a id="tgpack.fields.FieldInfo.is_maybe"></a>

#### is_maybe

`True` if *field* is an instance of [`Maybe`](#tgpack.fields.Maybe).

* **Type:**
  bool

<a id="tgpack.fields.FieldInfo.has_validators"></a>

#### has_validators

`True` if *validators* is non-empty.

* **Type:**
  bool

<a id="tgpack.fields.FieldSpec"></a>

### *class* tgpack.fields.FieldSpec(default: Any = MISSING, validators: list[Callable] | None = None)

Bases: `object`

Configuration object returned by [`field()`](#tgpack.fields.field).

Holds a default value and a list of validator callables. The metaclass inspects this
to populate [`FieldInfo`](#tgpack.fields.FieldInfo).

* **Parameters:**
  * **default** (*Any*) – Default value, or [`MISSING`](#tgpack.fields.MISSING).
  * **validators** (*list* *[**callable* *]*) – List of validator functions `(value) -> None`.

<a id="tgpack.fields.FieldSpec.default"></a>

#### default

The default value.

* **Type:**
  Any

<a id="tgpack.fields.FieldSpec.validators"></a>

#### validators

Validator functions to run after field-level validation.

* **Type:**
  list[callable]

<a id="tgpack.fields.FixedBytes"></a>

### *class* tgpack.fields.FixedBytes

Bases: [`Field`](#tgpack.fields.Field)

Fixed-width byte field (zero-padded).

Trailing NUL bytes are preserved on read.

Must be parameterized: `FixedBytes[size]`.

<a id="tgpack.fields.FixedBytes.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → bytes

Deserialize exactly `_size` bytes.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  The raw fixed-width byte slice.
* **Return type:**
  bytes

<a id="tgpack.fields.FixedBytes.validate"></a>

#### validate(value: Any) → None

Validate that bytes fit in the fixed width.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If the data is too long or not bytes.

<a id="tgpack.fields.FixedBytes.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: bytes) → None

Serialize zero-padded to exactly `_size` bytes.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*bytes*) – Byte data.

<a id="tgpack.fields.FixedStr"></a>

### *class* tgpack.fields.FixedStr

Bases: [`Field`](#tgpack.fields.Field)

Fixed-width UTF-8 string field (zero-padded).

Trailing NUL bytes (`\x00`) are stripped on read, so strings ending in NUL bytes
will not preserve those trailing NULs.

Must be parameterized: `FixedStr[size]`.

### Examples

```python
>>> code: FixedStr[4]    # exactly 4 bytes
```

<a id="tgpack.fields.FixedStr.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → str

Deserialize a fixed-width string (strips NUL bytes).

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  The decoded UTF-8 string with trailing NUL bytes removed.
* **Return type:**
  str
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If the data contains invalid UTF-8 bytes.

<a id="tgpack.fields.FixedStr.validate"></a>

#### validate(value: Any) → None

Validate a string fits in the fixed width.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If the value is not a string, contains invalid UTF-8 characters or exceeds
      the maximum byte limit.

<a id="tgpack.fields.FixedStr.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: str) → None

Serialize zero-padded to exactly `_size` bytes.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*str*) – String value.

<a id="tgpack.fields.Float16"></a>

### *class* tgpack.fields.Float16

Bases: `_FloatField`

Half-precision (16-bit) float field (2 bytes).

<a id="tgpack.fields.Float32"></a>

### *class* tgpack.fields.Float32

Bases: `_FloatField`

Single-precision (32-bit) float field (4 bytes).

<a id="tgpack.fields.Int16"></a>

### *class* tgpack.fields.Int16

Bases: `_IntField`

Signed 16-bit integer field (2 bytes, range -32,768 to 32,767).

<a id="tgpack.fields.Int32"></a>

### *class* tgpack.fields.Int32

Bases: `_IntField`

Signed 32-bit integer field (4 bytes, range -2,147,483,648 to 2,147,483,647).

<a id="tgpack.fields.Int64"></a>

### *class* tgpack.fields.Int64

Bases: `_IntField`

Signed 64-bit integer field (8 bytes, range -9,223,372,036,854,775,808 to
9,223,372,036,854,775,807).

<a id="tgpack.fields.Int8"></a>

### *class* tgpack.fields.Int8

Bases: `_IntField`

Signed 8-bit integer field (1 byte, range -128 to 127).

<a id="tgpack.fields.Int8.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → int

Deserialize a signed 8-bit integer from a single byte.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  The deserialized integer value (-128 to 127).
* **Return type:**
  int
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If no bytes remain in *reader*.

<a id="tgpack.fields.Int8.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: int) → None

Serialize a signed 8-bit integer directly as a single byte.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*int*) – Integer value (-128 to 127)

<a id="tgpack.fields.MISSING"></a>

### tgpack.fields.MISSING *= MISSING*

Sentinel indicating no default value was provided.

<a id="tgpack.fields.Maybe"></a>

### *class* tgpack.fields.Maybe

Bases: [`Field`](#tgpack.fields.Field)

Optional field: 1 byte presence flag + inner field if present.

`None` encodes as `0x00` (1 byte), a present value encodes as `0x01` + the
inner field’s bytes.

Must be parameterized: `Maybe[UInt32]`.

<a id="tgpack.fields.Maybe.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → Any

Deserialize with presence byte.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  `None` if absent, otherwise the inner value.
* **Return type:**
  Any

<a id="tgpack.fields.Maybe.validate"></a>

#### validate(value: Any) → None

Validate `None` or a valid inner value.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If the value is not None and fails inner validation

<a id="tgpack.fields.Maybe.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: Any) → None

Serialize with presence byte.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*Any*) – `None` or inner value.

<a id="tgpack.fields.RawBytes"></a>

### *class* tgpack.fields.RawBytes

Bases: [`Field`](#tgpack.fields.Field)

Variable-length byte sequence with varint length prefix.

<a id="tgpack.fields.RawBytes.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → bytes

Deserialize a varint-prefixed byte sequence.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  The deserialized byte sequence.
* **Return type:**
  bytes

<a id="tgpack.fields.RawBytes.validate"></a>

#### validate(value: Any) → None

Validate a bytes value.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If the value is not bytes.

<a id="tgpack.fields.RawBytes.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: bytes) → None

Serialize with varint length prefix.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*bytes*) – Byte data.

<a id="tgpack.fields.SVarInt"></a>

### *class* tgpack.fields.SVarInt

Bases: [`Field`](#tgpack.fields.Field)

Signed variable-length integer (ZigZag + LEB128, 32-bit signed).

Encodes small negative and positive integers compactly: 0, -1, 1 each take 1 byte
(up to 5 bytes for -2,147,483,648 to 2,147,483,647).

<a id="tgpack.fields.SVarInt.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → int

Deserialize a ZigZag + LEB128 signed integer.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  Decoded signed 32-bit integer.
* **Return type:**
  int

<a id="tgpack.fields.SVarInt.size_of"></a>

#### size_of(value: int) → int

Exact byte size of *value* in ZigZag + LEB128 (1-5 bytes).

* **Parameters:**
  **value** (*int*) – Signed 32-bit integer to calculate the serialized size of.
* **Returns:**
  Serialized size in bytes (1-5).
* **Return type:**
  int

<a id="tgpack.fields.SVarInt.validate"></a>

#### validate(value: Any) → None

Validate that the value is a signed 32-bit integer.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If the value is not an integer or falls outside the signed 32-bit range.

<a id="tgpack.fields.SVarInt.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: int) → None

Serialize a 32-bit signed integer using ZigZag + LEB128.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*int*) – Signed 32-bit integer to serialize.

<a id="tgpack.fields.Str"></a>

### *class* tgpack.fields.Str

Bases: [`Field`](#tgpack.fields.Field)

Variable-length UTF-8 string with varint length prefix.

Use `Str[max_bytes]` to constrain the maximum encoded size.

### Examples

```python
>>> tag: Str             # unlimited
>>> short: Str[32]       # max 32 UTF-8 bytes
```

<a id="tgpack.fields.Str.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → str

Deserialize a varint-prefixed string.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  The decoded UTF-8 string.
* **Return type:**
  str
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If the data contains invalid UTF-8 bytes.

<a id="tgpack.fields.Str.size_of"></a>

#### size_of(value: str) → int

Byte size including varint length prefix.

* **Parameters:**
  **value** (*str*) – String value.
* **Returns:**
  Total encoded byte size (length prefix + UTF-8 payload).
* **Return type:**
  int

<a id="tgpack.fields.Str.validate"></a>

#### validate(value: Any) → None

Validate a string value.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If the value is not a string, contains invalid UTF-8 characters or exceeds
      the maximum byte limit.

<a id="tgpack.fields.Str.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: str) → None

Serialize the string with varint length prefix.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*str*) – String value.

<a id="tgpack.fields.Timestamp32"></a>

### *class* tgpack.fields.Timestamp32

Bases: [`Field`](#tgpack.fields.Field)

4-byte unsigned UTC Unix epoch timestamp (1970-01-01 to 2106-02-07).

Requires a timezone-aware `datetime.datetime` on input and returns a UTC
`datetime.datetime` (whole-second precision) on unpack.

<a id="tgpack.fields.Timestamp32.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → datetime

Deserialize a big-endian 4-byte unsigned epoch into a UTC datetime.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  UTC timezone-aware datetime (whole-second precision).
* **Return type:**
  datetime.datetime

<a id="tgpack.fields.Timestamp32.validate"></a>

#### validate(value: Any) → None

Validate a timezone-aware `datetime.datetime` within 32-bit epoch range.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not a timezone-aware `datetime` or its epoch is out of range.

<a id="tgpack.fields.Timestamp32.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: datetime) → None

Serialize a timezone-aware datetime as a big-endian 4-byte unsigned epoch.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*datetime.datetime*) – Timezone-aware datetime to write.

<a id="tgpack.fields.UInt16"></a>

### *class* tgpack.fields.UInt16

Bases: `_IntField`

Unsigned 16-bit integer field (2 bytes, range 0 to 65,535).

<a id="tgpack.fields.UInt32"></a>

### *class* tgpack.fields.UInt32

Bases: `_IntField`

Unsigned 32-bit integer field (4 bytes, range 0 to 4,294,967,295).

<a id="tgpack.fields.UInt64"></a>

### *class* tgpack.fields.UInt64

Bases: `_IntField`

Unsigned 64-bit integer field (8 bytes, range 0 to
18,446,744,073,709,551,615).

<a id="tgpack.fields.UInt8"></a>

### *class* tgpack.fields.UInt8

Bases: `_IntField`

Unsigned 8-bit integer field (1 byte, range 0 to 255).

<a id="tgpack.fields.UInt8.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → int

Deserialize an unsigned 8-bit integer from a single byte.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  The deserialized integer value (0-255).
* **Return type:**
  int

<a id="tgpack.fields.UInt8.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: int) → None

Serialize an unsigned 8-bit integer directly as a single byte.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*int*) – Integer value (0-255).

<a id="tgpack.fields.UUID"></a>

### *class* tgpack.fields.UUID

Bases: [`Field`](#tgpack.fields.Field)

128-bit UUID stored as 16 raw bytes (`uuid.UUID`).

<a id="tgpack.fields.UUID.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → UUID

Deserialize 16 raw bytes into a `uuid.UUID`.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  The deserialized UUID.
* **Return type:**
  uuid.UUID

<a id="tgpack.fields.UUID.validate"></a>

#### validate(value: Any) → None

Validate that *value* is a `uuid.UUID`.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not a `uuid.UUID`.

<a id="tgpack.fields.UUID.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: UUID) → None

Serialize a UUID as 16 raw bytes.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*uuid.UUID*) – UUID instance to write.

<a id="tgpack.fields.VarInt"></a>

### *class* tgpack.fields.VarInt

Bases: [`Field`](#tgpack.fields.Field)

Variable-length unsigned integer (LEB128 encoding).

Uses 1-5 bytes depending on magnitude.

<a id="tgpack.fields.VarInt.read"></a>

#### read(reader: [Reader](tgpack.buffer#tgpack.buffer.Reader)) → int

Deserialize a LEB128-encoded integer.

* **Parameters:**
  **reader** ([*Reader*](tgpack.buffer#tgpack.buffer.Reader)) – Source reader.
* **Returns:**
  The deserialized non-negative integer.
* **Return type:**
  int

<a id="tgpack.fields.VarInt.size_of"></a>

#### size_of(value: int) → int

Exact byte size of *value* in LEB128.

* **Parameters:**
  **value** (*int*) – Non-negative integer.
* **Returns:**
  Number of bytes (1-5).
* **Return type:**
  int
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is negative or exceeds `0xFFFFFFFF`.

<a id="tgpack.fields.VarInt.validate"></a>

#### validate(value: Any) → None

Validate a non-negative integer.

* **Parameters:**
  **value** (*Any*) – Value to validate.
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If the value is not a valid non-negative 32-bit integer.

<a id="tgpack.fields.VarInt.write"></a>

#### write(buf: [Buffer](tgpack.buffer#tgpack.buffer.Buffer), value: int) → None

Serialize using LEB128 encoding.

* **Parameters:**
  * **buf** ([*Buffer*](tgpack.buffer#tgpack.buffer.Buffer)) – Target buffer.
  * **value** (*int*) – Non-negative integer.

<a id="tgpack.fields.custom_type"></a>

### tgpack.fields.custom_type(name: str, , encode: Callable[[Any], bytes], decode: Callable[[bytes], Any], size: int, check: Callable[[Any], None] | None = None) → type[[Field](#tgpack.fields.Field)]

Create a fixed-size custom field type from encode/decode functions.

This is the simplest way to add a new field type without manually subclassing
[`Field`](#tgpack.fields.Field). For variable-size types, subclass [`Field`](#tgpack.fields.Field) directly.

* **Parameters:**
  * **name** (*str*) – Name for the generated field class.
  * **encode** (*callable*) – `(value) -> bytes`. Must return `bytes` (or `bytearray`)
    of length *size*.  Any exception raised or invalid return
    value is wrapped in [`PackError`](tgpack.exceptions#tgpack.exceptions.PackError).
  * **decode** (*callable*) – `(bytes) -> value`. Receives exactly *size* bytes. Any
    exception raised is wrapped in
    [`UnpackError`](tgpack.exceptions#tgpack.exceptions.UnpackError).
  * **size** (*int*) – Fixed byte width of the serialized form.
  * **check** (*callable* *,* *optional*) – Validation function `(value) -> None`. Any exception raised
    is wrapped in [`ValidationError`](tgpack.exceptions#tgpack.exceptions.ValidationError).
* **Returns:**
  A new [`Field`](#tgpack.fields.Field) subclass ready for use in schemas.
* **Return type:**
  type[[Field](#tgpack.fields.Field)]
* **Raises:**
  * **TypeError** – If *size* is not an integer.
  * **ValueError** – If *size* is not positive.

### Examples

A 3-byte RGB color field:

```python
>>> from tgpack import custom_type, CallbackData, ValidationError
>>>
>>> def encode_rgb(value):
...     r, g, b = value
...     return bytes([r, g, b])
>>>
>>> def decode_rgb(data):
...     return (data[0], data[1], data[2])
>>>
>>> def check_rgb(value):
...     if not (isinstance(value, (tuple, list)) and len(value) == 3):
...         raise ValidationError("RGB must be a 3-tuple")
...     if not all(0 <= c <= 255 for c in value):
...         raise ValidationError("RGB components must be 0-255")
>>>
>>> RGB = custom_type("RGB", encode=encode_rgb, decode=decode_rgb,
...                   size=3, check=check_rgb)
>>>
>>> class Theme(CallbackData, prefix=1):
...     color: RGB
```

A 4-byte Unix timestamp:

```python
>>> import struct
>>> Timestamp = custom_type(
...     "Timestamp",
...     encode=lambda v: struct.pack("!I", int(v)),
...     decode=lambda b: struct.unpack("!I", b)[0],
...     size=4
... )
```

<a id="tgpack.fields.field"></a>

### tgpack.fields.field(default: Any = MISSING, , ge: int | float | None = None, le: int | float | None = None, gt: int | float | None = None, lt: int | float | None = None, check: Callable | list[Callable] | None = None, pattern: str | None = None, validator: Callable | None = None) → [FieldSpec](#tgpack.fields.FieldSpec)

Configure a schema field with defaults and validators.

* **Parameters:**
  * **default** (*Any* *,* *optional*) – Default value for the field.
  * **ge** (*int* *|* *float* *|* *None* *,* *optional*) – Minimum value (inclusive): `value >= ge`.
  * **le** (*int* *|* *float* *|* *None* *,* *optional*) – Maximum value (inclusive): `value <= le`.
  * **gt** (*int* *|* *float* *|* *None* *,* *optional*) – Strict lower bound: `value > gt`.
  * **lt** (*int* *|* *float* *|* *None* *,* *optional*) – Strict upper bound: `value < lt`.
  * **check** (*callable* *|* *list* *[**callable* *]*  *|* *None* *,* *optional*) – One or more validator functions `(value) -> None`.
  * **pattern** (*str* *,* *optional*) – Regex pattern the value must match (for string fields).
    Uses `re.match` (prefix match); anchor with `^...$` for
    a full-string match.
  * **validator** (*callable* *|* *None* *,* *optional*) – A callable `(value) -> bool`. Returns `False` to reject.
* **Returns:**
  Configuration object for the metaclass.
* **Return type:**
  [FieldSpec](#tgpack.fields.FieldSpec)

### Examples

```python
>>> class Profile(CallbackData, prefix=1):
...     age: UInt8 = field(ge=0, le=150)
...     code: Str = field(pattern=r'^[A-Z]{2}$')
...     score: UInt8 = field(default=50, ge=0, le=100)
```
