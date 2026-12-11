<a id="module-tgpack.buffer"></a>

<a id="tgpack-buffer-module"></a>

# tgpack.buffer module

Low-level byte buffer utilities for binary serialization.

Provides [`Buffer`](#tgpack.buffer.Buffer) for writing and [`Reader`](#tgpack.buffer.Reader) for reading binary data with
bounds-checking.

**Contents**

* [`Buffer`](#tgpack.buffer.Buffer)
  * [`clear`](#tgpack.buffer.Buffer.clear)
  * [`getvalue`](#tgpack.buffer.Buffer.getvalue)
  * [`write`](#tgpack.buffer.Buffer.write)
  * [`write_byte`](#tgpack.buffer.Buffer.write_byte)
* [`Reader`](#tgpack.buffer.Reader)
  * [`exhausted`](#tgpack.buffer.Reader.exhausted)
  * [`peek`](#tgpack.buffer.Reader.peek)
  * [`position`](#tgpack.buffer.Reader.position)
  * [`read`](#tgpack.buffer.Reader.read)
  * [`read_byte`](#tgpack.buffer.Reader.read_byte)
  * [`remaining`](#tgpack.buffer.Reader.remaining)

<a id="tgpack.buffer.Buffer"></a>

### *class* tgpack.buffer.Buffer

Bases: `object`

Growable byte buffer for building packed binary data.

Wraps `bytearray` and adds convenience helpers for writing individual bytes
and querying the current size.

### Examples

```python
>>> buf = Buffer()
>>> buf.write(b"\x01\x02")
>>> buf.write_byte(0xFF)
>>> buf.getvalue()
b'\x01\x02\xff'
```

<a id="tgpack.buffer.Buffer.clear"></a>

#### clear() → None

Discard all written data and reset the buffer.

<a id="tgpack.buffer.Buffer.getvalue"></a>

#### getvalue() → bytes

Return all bytes written so far.

* **Returns:**
  Complete buffer contents.
* **Return type:**
  bytes

<a id="tgpack.buffer.Buffer.write"></a>

#### write(data: bytes | bytearray | memoryview) → None

Append raw bytes-like data to the buffer.

* **Parameters:**
  **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Bytes-like object to append.

<a id="tgpack.buffer.Buffer.write_byte"></a>

#### write_byte(value: int) → None

Append a single byte (masked to 0-255).

* **Parameters:**
  **value** (*int*) – Integer whose lowest 8 bits are written.

<a id="tgpack.buffer.Reader"></a>

### *class* tgpack.buffer.Reader(data: bytes | bytearray | memoryview)

Bases: `object`

Sequential reader over an immutable byte sequence.

Provides bounds-checked reads, peek and position control.

* **Parameters:**
  **data** (*bytes* *|* *bytearray* *|* *memoryview*) – The raw bytes-like sequence to read from.

### Examples

```python
>>> r = Reader(b"\x01\x02\x03")
>>> r.read(2)
b'\x01\x02'
>>> r.remaining
1
```

<a id="tgpack.buffer.Reader.exhausted"></a>

#### *property* exhausted *: bool*

Whether all bytes have been consumed.

* **Returns:**
  `True` if no bytes remain.
* **Return type:**
  bool

<a id="tgpack.buffer.Reader.peek"></a>

#### peek(n: int) → bytes

Look at the next *n* bytes without consuming them.

* **Parameters:**
  **n** (*int*) – Number of bytes to peek.
* **Returns:**
  The next *n* bytes (or fewer if near the end).
* **Return type:**
  bytes
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If *n* is negative.

<a id="tgpack.buffer.Reader.position"></a>

#### *property* position *: int*

Current read position (byte offset).

* **Returns:**
  Current offset into the data.
* **Return type:**
  int

<a id="tgpack.buffer.Reader.read"></a>

#### read(n: int) → bytes

Read exactly *n* bytes, advancing the position.

* **Parameters:**
  **n** (*int*) – Number of bytes to read.
* **Returns:**
  The next *n* bytes.
* **Return type:**
  bytes
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If *n* is negative or fewer than *n* bytes remain.

<a id="tgpack.buffer.Reader.read_byte"></a>

#### read_byte() → int

Read a single byte and return it as an integer.

* **Returns:**
  The byte value (0-255).
* **Return type:**
  int
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If no bytes remain.

<a id="tgpack.buffer.Reader.remaining"></a>

#### *property* remaining *: int*

Number of unread bytes.

* **Returns:**
  Bytes left to read.
* **Return type:**
  int
