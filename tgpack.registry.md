<a id="module-tgpack.registry"></a>

<a id="tgpack-registry-module"></a>

# tgpack.registry module

Callback router for dispatching packed data to the correct schema.

The [`CallbackRouter`](#tgpack.registry.CallbackRouter) reads the VarInt prefix from packed data and routes it to
the matching [`CallbackData`](tgpack.schema#tgpack.schema.CallbackData) subclass.

### Examples

```python
>>> from tgpack import CallbackData, CallbackRouter, UInt8, UInt16
>>>
>>> class Vote(CallbackData, prefix=1):
...     poll_id: UInt16
...     option: UInt8
>>>
>>> class Page(CallbackData, prefix=2):
...     page: UInt8
>>>
>>> router = CallbackRouter([Vote, Page])
>>> data = Vote(poll_id=42, option=1).pack()
>>> result = router.unpack(data)
>>> isinstance(result, Vote)
True
```

**Contents**

* [`CallbackRouter`](#tgpack.registry.CallbackRouter)
  * [`dispatch`](#tgpack.registry.CallbackRouter.dispatch)
  * [`dispatch_sync`](#tgpack.registry.CallbackRouter.dispatch_sync)
  * [`get_schema`](#tgpack.registry.CallbackRouter.get_schema)
  * [`on`](#tgpack.registry.CallbackRouter.on)
  * [`register`](#tgpack.registry.CallbackRouter.register)
  * [`schemas`](#tgpack.registry.CallbackRouter.schemas)
  * [`try_unpack`](#tgpack.registry.CallbackRouter.try_unpack)
  * [`try_unpack_bytes`](#tgpack.registry.CallbackRouter.try_unpack_bytes)
  * [`unpack`](#tgpack.registry.CallbackRouter.unpack)
  * [`unpack_bytes`](#tgpack.registry.CallbackRouter.unpack_bytes)
  * [`unregister`](#tgpack.registry.CallbackRouter.unregister)

<a id="tgpack.registry.CallbackRouter"></a>

### *class* tgpack.registry.CallbackRouter(schemas: list[type[[CallbackData](tgpack.schema#tgpack.schema.CallbackData)]] | None = None)

Bases: `object`

Routes packed callback data to the correct schema class.

* **Parameters:**
  **schemas** (*list* *[**type* *[*[*CallbackData*](tgpack.schema#tgpack.schema.CallbackData) *]* *]* *,* *optional*) – Initial schemas to register.

### Examples

```python
>>> router = CallbackRouter([Vote, Page])
>>> result = router.unpack(callback_data_string)
>>> match result:
...     case Vote(poll_id=pid):
...         handle_vote(pid)
...     case Page(page=p):
...         handle_page(p)
```

<a id="tgpack.registry.CallbackRouter.dispatch"></a>

#### *async* dispatch(data: str | bytes | bytearray | memoryview, , \*args: Any, encoding: str | None = None, \*\*kwargs: Any) → Any

Unpack *data* and invoke the registered handler (sync or async).

* **Parameters:**
  * **data** (*str* *|* *bytes* *|* *bytearray* *|* *memoryview*) – Encoded callback data string **or** raw packed bytes.
  * **\*args** (*Any*) – Extra positional arguments forwarded to the handler after the unpacked
    schema instance.
  * **encoding** (*str* *,* *optional*) – One of [`SUPPORTED_ENCODINGS`](tgpack.encoding#tgpack.encoding.SUPPORTED_ENCODINGS). Defaults to
    [`get_default_encoding()`](tgpack.encoding#tgpack.encoding.get_default_encoding).
  * **\*\*kwargs** (*Any*) – Extra keyword arguments forwarded to the handler.
* **Returns:**
  The handler’s return value.
* **Return type:**
  Any

<a id="tgpack.registry.CallbackRouter.dispatch_sync"></a>

#### dispatch_sync(data: str | bytes | bytearray | memoryview, , \*args: Any, encoding: str | None = None, \*\*kwargs: Any) → Any

Synchronously unpack *data* and invoke the registered sync handler.

* **Parameters:**
  * **data** (*str* *|* *bytes* *|* *bytearray* *|* *memoryview*) – Encoded callback data string **or** raw packed bytes.
  * **\*args** (*Any*) – Extra positional arguments forwarded to the handler after the unpacked
    schema instance.
  * **encoding** (*str* *,* *optional*) – One of [`SUPPORTED_ENCODINGS`](tgpack.encoding#tgpack.encoding.SUPPORTED_ENCODINGS). Defaults to
    [`get_default_encoding()`](tgpack.encoding#tgpack.encoding.get_default_encoding).
  * **\*\*kwargs** (*Any*) – Extra keyword arguments forwarded to the handler.
* **Returns:**
  The handler’s return value.
* **Return type:**
  Any
* **Raises:**
  **TypeError** – If the matched handler is asynchronous.

<a id="tgpack.registry.CallbackRouter.get_schema"></a>

#### get_schema(prefix: int) → type[[CallbackData](tgpack.schema#tgpack.schema.CallbackData)] | None

Look up a schema by its prefix.

* **Parameters:**
  **prefix** (*int*) – The prefix value.
* **Returns:**
  The matching schema, or `None`.
* **Return type:**
  type[[CallbackData](tgpack.schema#tgpack.schema.CallbackData)] | None

<a id="tgpack.registry.CallbackRouter.on"></a>

#### on(schema: type[[CallbackData](tgpack.schema#tgpack.schema.CallbackData)]) → Callable[[\_H], \_H]

Decorator to register a handler function for *schema*.

Automatically registers *schema* with the router if not already registered. Both
sync and async handlers are supported.

* **Parameters:**
  **schema** (*type* *[*[*CallbackData*](tgpack.schema#tgpack.schema.CallbackData) *]*) – A [`CallbackData`](tgpack.schema#tgpack.schema.CallbackData) subclass with a `prefix`.
* **Returns:**
  Decorator that binds the function to *schema* and returns it unchanged.
* **Return type:**
  callable
* **Raises:**
  **ValueError** – If *schema* has no prefix or already has a registered handler.

<a id="tgpack.registry.CallbackRouter.register"></a>

#### register(schema: type[[CallbackData](tgpack.schema#tgpack.schema.CallbackData)]) → [CallbackRouter](#tgpack.registry.CallbackRouter)

Register a schema class for routing.

* **Parameters:**
  **schema** (*type* *[*[*CallbackData*](tgpack.schema#tgpack.schema.CallbackData) *]*) – A schema class with a `prefix` set.
* **Returns:**
  `self`, for method chaining.
* **Return type:**
  [CallbackRouter](#tgpack.registry.CallbackRouter)
* **Raises:**
  * **ValueError** – If the schema has no prefix.
  * [**PrefixConflictError**](tgpack.exceptions#tgpack.exceptions.PrefixConflictError) – If another schema already uses the same prefix.

<a id="tgpack.registry.CallbackRouter.schemas"></a>

#### *property* schemas *: dict[int, type[[CallbackData](tgpack.schema#tgpack.schema.CallbackData)]]*

Read-only copy of the prefix -> schema mapping.

* **Returns:**
  Copy of the `{prefix: schema}` mapping.
* **Return type:**
  dict[int, type[[CallbackData](tgpack.schema#tgpack.schema.CallbackData)]]

<a id="tgpack.registry.CallbackRouter.try_unpack"></a>

#### try_unpack(data: str | bytes | bytearray | memoryview, , encoding: str | None = None) → [CallbackData](tgpack.schema#tgpack.schema.CallbackData) | None

Try to unpack, returning `None` on [`TgPackError`](tgpack.exceptions#tgpack.exceptions.TgPackError).

Accepts both encoded strings and raw `bytes`.

* **Parameters:**
  * **data** (*str* *|* *bytes* *|* *bytearray* *|* *memoryview*) – Encoded callback data string **or** raw packed bytes.
  * **encoding** (*str* *,* *optional*) – One of [`SUPPORTED_ENCODINGS`](tgpack.encoding#tgpack.encoding.SUPPORTED_ENCODINGS). Only used when
    *data* is a `str`.
* **Returns:**
  The unpacked instance, or `None` on unpacking or validation error.
* **Return type:**
  [CallbackData](tgpack.schema#tgpack.schema.CallbackData) | None

<a id="tgpack.registry.CallbackRouter.try_unpack_bytes"></a>

#### try_unpack_bytes(data: bytes | bytearray | memoryview) → [CallbackData](tgpack.schema#tgpack.schema.CallbackData) | None

Try to unpack raw bytes, returning `None` on
[`TgPackError`](tgpack.exceptions#tgpack.exceptions.TgPackError).

* **Parameters:**
  **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Raw packed bytes.
* **Returns:**
  The unpacked instance, or `None` on unpacking or validation error.
* **Return type:**
  [CallbackData](tgpack.schema#tgpack.schema.CallbackData) | None

<a id="tgpack.registry.CallbackRouter.unpack"></a>

#### unpack(data: str | bytes | bytearray | memoryview, , encoding: str | None = None) → [CallbackData](tgpack.schema#tgpack.schema.CallbackData)

Decode and route callback data to the correct schema.

Accepts both encoded strings and raw `bytes`. When *data* is `bytes` it is
treated as raw packed data and the **encoding** parameter is ignored.

* **Parameters:**
  * **data** (*str* *|* *bytes* *|* *bytearray* *|* *memoryview*) – Encoded callback data string **or** raw packed bytes.
  * **encoding** (*str* *,* *optional*) – One of [`SUPPORTED_ENCODINGS`](tgpack.encoding#tgpack.encoding.SUPPORTED_ENCODINGS). Only used when *data*
    is a `str`.
* **Returns:**
  An instance of the matching schema class.
* **Return type:**
  [CallbackData](tgpack.schema#tgpack.schema.CallbackData)
* **Raises:**
  * **ValueError** – If *encoding* is unknown (when *data* is `str`).
  * [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If the prefix is unknown or decoding fails.

<a id="tgpack.registry.CallbackRouter.unpack_bytes"></a>

#### unpack_bytes(data: bytes | bytearray | memoryview) → [CallbackData](tgpack.schema#tgpack.schema.CallbackData)

Route raw bytes to the correct schema.

* **Parameters:**
  **data** (*bytes* *|* *bytearray* *|* *memoryview*) – Raw packed bytes.
* **Returns:**
  An instance of the matching schema class.
* **Return type:**
  [CallbackData](tgpack.schema#tgpack.schema.CallbackData)
* **Raises:**
  [**UnpackError**](tgpack.exceptions#tgpack.exceptions.UnpackError) – If the prefix is unknown or data is malformed.

<a id="tgpack.registry.CallbackRouter.unregister"></a>

#### unregister(schema: type[[CallbackData](tgpack.schema#tgpack.schema.CallbackData)]) → None

Remove a schema from the router.

* **Parameters:**
  **schema** (*type* *[*[*CallbackData*](tgpack.schema#tgpack.schema.CallbackData) *]*) – The schema class to remove.
