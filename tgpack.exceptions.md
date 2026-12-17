<a id="module-tgpack.exceptions"></a>

<a id="tgpack-exceptions-module"></a>

# tgpack.exceptions module

Exceptions hierarchy for the tgpack library.

All exceptions inherit from [`TgPackError`](#tgpack.exceptions.TgPackError) so callers can catch everything with a
single `except TgPackError`.

**Contents**

* [`HandlerNotFoundError`](#tgpack.exceptions.HandlerNotFoundError)
* [`PackError`](#tgpack.exceptions.PackError)
* [`PrefixConflictError`](#tgpack.exceptions.PrefixConflictError)
* [`SchemaError`](#tgpack.exceptions.SchemaError)
* [`SizeLimitError`](#tgpack.exceptions.SizeLimitError)
* [`TgPackError`](#tgpack.exceptions.TgPackError)
* [`UnpackError`](#tgpack.exceptions.UnpackError)
* [`ValidationError`](#tgpack.exceptions.ValidationError)

<a id="tgpack.exceptions.HandlerNotFoundError"></a>

### *exception* tgpack.exceptions.HandlerNotFoundError

Bases: [`UnpackError`](#tgpack.exceptions.UnpackError)

Raised when a decoded schema has no handler registered in a router.

<a id="paraeters"></a>

## Paraeters

message
: Description including the schema name lacking a handler.

<a id="tgpack.exceptions.PackError"></a>

### *exception* tgpack.exceptions.PackError

Bases: [`TgPackError`](#tgpack.exceptions.TgPackError)

Raised when serialization (packing) fails.

* **Parameters:**
  **message** (*str*) – Description of what went wrong during packing.

<a id="tgpack.exceptions.PrefixConflictError"></a>

### *exception* tgpack.exceptions.PrefixConflictError

Bases: [`TgPackError`](#tgpack.exceptions.TgPackError)

Raised when two schemas share the same prefix in a router.

* **Parameters:**
  **message** (*str*) – Description including the conflicting prefix and schema names.

<a id="tgpack.exceptions.SchemaError"></a>

### *exception* tgpack.exceptions.SchemaError

Bases: [`TgPackError`](#tgpack.exceptions.TgPackError)

Raised for invalid schema definitions.

* **Parameters:**
  **message** (*str*) – Description of the schema configuration problem.

<a id="tgpack.exceptions.SizeLimitError"></a>

### *exception* tgpack.exceptions.SizeLimitError

Bases: [`TgPackError`](#tgpack.exceptions.TgPackError)

Raised when packed data exceeds the Telegram 64-byte limit.

* **Parameters:**
  **message** (*str*) – Description including the actual vs allowed size.

<a id="tgpack.exceptions.TgPackError"></a>

### *exception* tgpack.exceptions.TgPackError

Bases: `Exception`

Base exception for all tgpack errors.

* **Parameters:**
  **message** (*str*) – Human-readable description of the error.

<a id="tgpack.exceptions.UnpackError"></a>

### *exception* tgpack.exceptions.UnpackError

Bases: [`TgPackError`](#tgpack.exceptions.TgPackError)

Raised when deserialization (unpacking) fails.

* **Parameters:**
  **message** (*str*) – Description of what went wrong during unpacking.

<a id="tgpack.exceptions.ValidationError"></a>

### *exception* tgpack.exceptions.ValidationError

Bases: [`TgPackError`](#tgpack.exceptions.TgPackError)

Raised when a field value fails validation.

* **Parameters:**
  **message** (*str*) – Description of the validation failure.
