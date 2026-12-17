**[Home](Home)**

<details>
<summary><a href="tgpack.buffer">tgpack.buffer</a></summary>

* [`Buffer`](tgpack.buffer#tgpack.buffer.Buffer)
* [`Reader`](tgpack.buffer#tgpack.buffer.Reader)

</details>

<details>
<summary><a href="tgpack.encoding">tgpack.encoding</a></summary>

* [`CALLBACK_DATA_MAX_BYTES`](tgpack.encoding#tgpack.encoding.CALLBACK_DATA_MAX_BYTES)
* [`ENCODING_CAPACITIES`](tgpack.encoding#tgpack.encoding.ENCODING_CAPACITIES)
* [`SUPPORTED_ENCODINGS`](tgpack.encoding#tgpack.encoding.SUPPORTED_ENCODINGS)
* [`binary_capacity`](tgpack.encoding#tgpack.encoding.binary_capacity)
* [`check_size`](tgpack.encoding#tgpack.encoding.check_size)
* [`decode`](tgpack.encoding#tgpack.encoding.decode)
* [`decode_base64`](tgpack.encoding#tgpack.encoding.decode_base64)
* [`decode_base85`](tgpack.encoding#tgpack.encoding.decode_base85)
* [`decode_hex`](tgpack.encoding#tgpack.encoding.decode_hex)
* [`encode`](tgpack.encoding#tgpack.encoding.encode)
* [`encode_base64`](tgpack.encoding#tgpack.encoding.encode_base64)
* [`encode_base85`](tgpack.encoding#tgpack.encoding.encode_base85)
* [`encode_hex`](tgpack.encoding#tgpack.encoding.encode_hex)
* [`get_default_encoding`](tgpack.encoding#tgpack.encoding.get_default_encoding)
* [`set_default_encoding`](tgpack.encoding#tgpack.encoding.set_default_encoding)

</details>

<details>
<summary><a href="tgpack.exceptions">tgpack.exceptions</a></summary>

* [`HandlerNotFoundError`](tgpack.exceptions#tgpack.exceptions.HandlerNotFoundError)
* [`PackError`](tgpack.exceptions#tgpack.exceptions.PackError)
* [`PrefixConflictError`](tgpack.exceptions#tgpack.exceptions.PrefixConflictError)
* [`SchemaError`](tgpack.exceptions#tgpack.exceptions.SchemaError)
* [`SizeLimitError`](tgpack.exceptions#tgpack.exceptions.SizeLimitError)
* [`TgPackError`](tgpack.exceptions#tgpack.exceptions.TgPackError)
* [`UnpackError`](tgpack.exceptions#tgpack.exceptions.UnpackError)
* [`ValidationError`](tgpack.exceptions#tgpack.exceptions.ValidationError)

</details>

<details>
<summary><a href="tgpack.fields">tgpack.fields</a></summary>

* [`Array`](tgpack.fields#tgpack.fields.Array)
* [`BitFlags`](tgpack.fields#tgpack.fields.BitFlags)
* [`BitStruct`](tgpack.fields#tgpack.fields.BitStruct)
* [`Bits`](tgpack.fields#tgpack.fields.Bits)
* [`Bool`](tgpack.fields#tgpack.fields.Bool)
* [`Enum16`](tgpack.fields#tgpack.fields.Enum16)
* [`Enum8`](tgpack.fields#tgpack.fields.Enum8)
* [`Field`](tgpack.fields#tgpack.fields.Field)
* [`FieldInfo`](tgpack.fields#tgpack.fields.FieldInfo)
* [`FieldSpec`](tgpack.fields#tgpack.fields.FieldSpec)
* [`FixedBytes`](tgpack.fields#tgpack.fields.FixedBytes)
* [`FixedStr`](tgpack.fields#tgpack.fields.FixedStr)
* [`Float16`](tgpack.fields#tgpack.fields.Float16)
* [`Float32`](tgpack.fields#tgpack.fields.Float32)
* [`Int16`](tgpack.fields#tgpack.fields.Int16)
* [`Int32`](tgpack.fields#tgpack.fields.Int32)
* [`Int64`](tgpack.fields#tgpack.fields.Int64)
* [`Int8`](tgpack.fields#tgpack.fields.Int8)
* [`MISSING`](tgpack.fields#tgpack.fields.MISSING)
* [`Maybe`](tgpack.fields#tgpack.fields.Maybe)
* [`RawBytes`](tgpack.fields#tgpack.fields.RawBytes)
* [`SVarInt`](tgpack.fields#tgpack.fields.SVarInt)
* [`Str`](tgpack.fields#tgpack.fields.Str)
* [`Timestamp32`](tgpack.fields#tgpack.fields.Timestamp32)
* [`UInt16`](tgpack.fields#tgpack.fields.UInt16)
* [`UInt32`](tgpack.fields#tgpack.fields.UInt32)
* [`UInt64`](tgpack.fields#tgpack.fields.UInt64)
* [`UInt8`](tgpack.fields#tgpack.fields.UInt8)
* [`UUID`](tgpack.fields#tgpack.fields.UUID)
* [`VarInt`](tgpack.fields#tgpack.fields.VarInt)
* [`custom_type`](tgpack.fields#tgpack.fields.custom_type)
* [`field`](tgpack.fields#tgpack.fields.field)

</details>

<details>
<summary><a href="tgpack.primitives">tgpack.primitives</a></summary>

* [`pack_array`](tgpack.primitives#tgpack.primitives.pack_array)
* [`pack_bitflags`](tgpack.primitives#tgpack.primitives.pack_bitflags)
* [`pack_bits`](tgpack.primitives#tgpack.primitives.pack_bits)
* [`pack_bitstruct`](tgpack.primitives#tgpack.primitives.pack_bitstruct)
* [`pack_bool`](tgpack.primitives#tgpack.primitives.pack_bool)
* [`pack_fixed_bytes`](tgpack.primitives#tgpack.primitives.pack_fixed_bytes)
* [`pack_fixed_string`](tgpack.primitives#tgpack.primitives.pack_fixed_string)
* [`pack_float16`](tgpack.primitives#tgpack.primitives.pack_float16)
* [`pack_float32`](tgpack.primitives#tgpack.primitives.pack_float32)
* [`pack_int16`](tgpack.primitives#tgpack.primitives.pack_int16)
* [`pack_int32`](tgpack.primitives#tgpack.primitives.pack_int32)
* [`pack_int64`](tgpack.primitives#tgpack.primitives.pack_int64)
* [`pack_int8`](tgpack.primitives#tgpack.primitives.pack_int8)
* [`pack_many`](tgpack.primitives#tgpack.primitives.pack_many)
* [`pack_raw_bytes`](tgpack.primitives#tgpack.primitives.pack_raw_bytes)
* [`pack_string`](tgpack.primitives#tgpack.primitives.pack_string)
* [`pack_svarint`](tgpack.primitives#tgpack.primitives.pack_svarint)
* [`pack_timestamp32`](tgpack.primitives#tgpack.primitives.pack_timestamp32)
* [`pack_uint16`](tgpack.primitives#tgpack.primitives.pack_uint16)
* [`pack_uint32`](tgpack.primitives#tgpack.primitives.pack_uint32)
* [`pack_uint64`](tgpack.primitives#tgpack.primitives.pack_uint64)
* [`pack_uint8`](tgpack.primitives#tgpack.primitives.pack_uint8)
* [`pack_uuid`](tgpack.primitives#tgpack.primitives.pack_uuid)
* [`pack_varint`](tgpack.primitives#tgpack.primitives.pack_varint)
* [`unpack_array`](tgpack.primitives#tgpack.primitives.unpack_array)
* [`unpack_bitflags`](tgpack.primitives#tgpack.primitives.unpack_bitflags)
* [`unpack_bits`](tgpack.primitives#tgpack.primitives.unpack_bits)
* [`unpack_bitstruct`](tgpack.primitives#tgpack.primitives.unpack_bitstruct)
* [`unpack_bool`](tgpack.primitives#tgpack.primitives.unpack_bool)
* [`unpack_fixed_bytes`](tgpack.primitives#tgpack.primitives.unpack_fixed_bytes)
* [`unpack_fixed_string`](tgpack.primitives#tgpack.primitives.unpack_fixed_string)
* [`unpack_float16`](tgpack.primitives#tgpack.primitives.unpack_float16)
* [`unpack_float32`](tgpack.primitives#tgpack.primitives.unpack_float32)
* [`unpack_int16`](tgpack.primitives#tgpack.primitives.unpack_int16)
* [`unpack_int32`](tgpack.primitives#tgpack.primitives.unpack_int32)
* [`unpack_int64`](tgpack.primitives#tgpack.primitives.unpack_int64)
* [`unpack_int8`](tgpack.primitives#tgpack.primitives.unpack_int8)
* [`unpack_raw_bytes`](tgpack.primitives#tgpack.primitives.unpack_raw_bytes)
* [`unpack_string`](tgpack.primitives#tgpack.primitives.unpack_string)
* [`unpack_svarint`](tgpack.primitives#tgpack.primitives.unpack_svarint)
* [`unpack_timestamp32`](tgpack.primitives#tgpack.primitives.unpack_timestamp32)
* [`unpack_uint16`](tgpack.primitives#tgpack.primitives.unpack_uint16)
* [`unpack_uint32`](tgpack.primitives#tgpack.primitives.unpack_uint32)
* [`unpack_uint64`](tgpack.primitives#tgpack.primitives.unpack_uint64)
* [`unpack_uint8`](tgpack.primitives#tgpack.primitives.unpack_uint8)
* [`unpack_uuid`](tgpack.primitives#tgpack.primitives.unpack_uuid)
* [`unpack_varint`](tgpack.primitives#tgpack.primitives.unpack_varint)

</details>

<details>
<summary><a href="tgpack.registry">tgpack.registry</a></summary>

* [`CallbackRouter`](tgpack.registry#tgpack.registry.CallbackRouter)

</details>

<details>
<summary><a href="tgpack.schema">tgpack.schema</a></summary>

* [`CallbackData`](tgpack.schema#tgpack.schema.CallbackData)
* [`decode_prefix`](tgpack.schema#tgpack.schema.decode_prefix)
* [`encode_prefix`](tgpack.schema#tgpack.schema.encode_prefix)

</details>

<details>
<summary><a href="tgpack.validators">tgpack.validators</a></summary>

* [`EmailValidator`](tgpack.validators#tgpack.validators.EmailValidator)
* [`FilenameValidator`](tgpack.validators#tgpack.validators.FilenameValidator)
* [`IPv4Validator`](tgpack.validators#tgpack.validators.IPv4Validator)
* [`IPv6Validator`](tgpack.validators#tgpack.validators.IPv6Validator)
* [`IpAddressValidator`](tgpack.validators#tgpack.validators.IpAddressValidator)
* [`NoPathTraversalValidator`](tgpack.validators#tgpack.validators.NoPathTraversalValidator)
* [`RegexValidator`](tgpack.validators#tgpack.validators.RegexValidator)
* [`SafePathValidator`](tgpack.validators#tgpack.validators.SafePathValidator)
* [`UrlValidator`](tgpack.validators#tgpack.validators.UrlValidator)
* [`between`](tgpack.validators#tgpack.validators.between)
* [`custom`](tgpack.validators#tgpack.validators.custom)
* [`email`](tgpack.validators#tgpack.validators.email)
* [`filename`](tgpack.validators#tgpack.validators.filename)
* [`ip_address`](tgpack.validators#tgpack.validators.ip_address)
* [`ipv4`](tgpack.validators#tgpack.validators.ipv4)
* [`ipv6`](tgpack.validators#tgpack.validators.ipv6)
* [`length`](tgpack.validators#tgpack.validators.length)
* [`matches`](tgpack.validators#tgpack.validators.matches)
* [`no_path_traversal`](tgpack.validators#tgpack.validators.no_path_traversal)
* [`non_negative`](tgpack.validators#tgpack.validators.non_negative)
* [`one_of`](tgpack.validators#tgpack.validators.one_of)
* [`positive`](tgpack.validators#tgpack.validators.positive)
* [`regex`](tgpack.validators#tgpack.validators.regex)
* [`safe_path`](tgpack.validators#tgpack.validators.safe_path)
* [`url`](tgpack.validators#tgpack.validators.url)

</details>
