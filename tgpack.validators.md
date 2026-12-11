<a id="module-tgpack.validators"></a>

<a id="tgpack-validators-module"></a>

# tgpack.validators module

Built-in validators for use with [`tgpack.fields.field()`](tgpack.fields#tgpack.fields.field).

Validators are callables that accept a value and raise
[`ValidationError`](tgpack.exceptions#tgpack.exceptions.ValidationError) on failure. Three kinds
exist:

* **Direct Validators**: call with a value: `email(value)`
* **Factory Validators**: call to *create* a validator:
  : `between(1, 10)` returns a callable that checks `1 <= value <= 10`
* **RegexValidator**: acts as both a validator and a match utility;
  : `regex(r'...')` validates, `.test()` returns `re.Match`,
    `.extract()` / `.groups()` / `.groupdict()` pull out captures

Categories of direct validators:

* **Format**: `email`, `url`, `ip_address`, `ipv4`, `ipv6`
  : (expose `.parse()` returning stdlib objects; `email` and `url`
    also expose `.normalize()` for Punycode/Unicode)
* **Numeric**: `positive`, `non_negative`
* **Path safety**: `safe_path`, `no_path_traversal`, `filename`
  : (expose `.parse()` returning `pathlib.PurePosixPath`)

### Examples

```pycon
>>> from tgpack import CallbackData, UInt8, Str, field
>>> from tgpack import validators as V
>>>
>>> class Contact(CallbackData, prefix=1):
...     age: UInt8 = field(ge=0, le=150)
...     email: Str = field(check=V.email)
...     code: Str = field(check=V.regex(r'^[A-Z]{2,3}$'))
```

IDN / Punycode normalization and parsing:

```pycon
>>> V.url.normalize("https://例え.example.com/パス/ページ")
'https://xn--r8jz45g.example.com/%E3%83%91%E3%82%B9/%E3%83%9A%E3%83%BC%E3%82%B8'
>>> V.ip_address.parse("10.0.0.1")
IPv4Address('10.0.0.1')
>>>
>>> # Path safety:
>>> V.safe_path("images/photo.jpg") # OK
>>> V.safe_path("../etc/passwd")    # raises ValidationError
>>> V.filename("report.pdf")        # OK
>>> V.filename("sub/report.pdf")    # raises ValidationError
```

**Contents**

* [`EmailValidator`](#tgpack.validators.EmailValidator)
  * [`normalize`](#tgpack.validators.EmailValidator.normalize)
  * [`parse`](#tgpack.validators.EmailValidator.parse)
* [`FilenameValidator`](#tgpack.validators.FilenameValidator)
  * [`parse`](#tgpack.validators.FilenameValidator.parse)
* [`IPv4Validator`](#tgpack.validators.IPv4Validator)
  * [`parse`](#tgpack.validators.IPv4Validator.parse)
* [`IPv6Validator`](#tgpack.validators.IPv6Validator)
  * [`parse`](#tgpack.validators.IPv6Validator.parse)
* [`IpAddressValidator`](#tgpack.validators.IpAddressValidator)
  * [`parse`](#tgpack.validators.IpAddressValidator.parse)
* [`NoPathTraversalValidator`](#tgpack.validators.NoPathTraversalValidator)
  * [`parse`](#tgpack.validators.NoPathTraversalValidator.parse)
* [`RegexValidator`](#tgpack.validators.RegexValidator)
  * [`extract`](#tgpack.validators.RegexValidator.extract)
  * [`findall`](#tgpack.validators.RegexValidator.findall)
  * [`groupdict`](#tgpack.validators.RegexValidator.groupdict)
  * [`groups`](#tgpack.validators.RegexValidator.groups)
  * [`pattern`](#tgpack.validators.RegexValidator.pattern)
  * [`sub`](#tgpack.validators.RegexValidator.sub)
  * [`test`](#tgpack.validators.RegexValidator.test)
* [`SafePathValidator`](#tgpack.validators.SafePathValidator)
  * [`parse`](#tgpack.validators.SafePathValidator.parse)
* [`UrlValidator`](#tgpack.validators.UrlValidator)
  * [`normalize`](#tgpack.validators.UrlValidator.normalize)
  * [`parse`](#tgpack.validators.UrlValidator.parse)
* [`between`](#tgpack.validators.between)
* [`custom`](#tgpack.validators.custom)
* [`email`](#tgpack.validators.email)
* [`filename`](#tgpack.validators.filename)
* [`ip_address`](#tgpack.validators.ip_address)
* [`ipv4`](#tgpack.validators.ipv4)
* [`ipv6`](#tgpack.validators.ipv6)
* [`length`](#tgpack.validators.length)
* [`matches`](#tgpack.validators.matches)
* [`no_path_traversal`](#tgpack.validators.no_path_traversal)
* [`non_negative`](#tgpack.validators.non_negative)
* [`one_of`](#tgpack.validators.one_of)
* [`positive`](#tgpack.validators.positive)
* [`regex`](#tgpack.validators.regex)
* [`safe_path`](#tgpack.validators.safe_path)
* [`url`](#tgpack.validators.url)

<a id="tgpack.validators.EmailValidator"></a>

### *class* tgpack.validators.EmailValidator(, allow_idn: bool = True)

Bases: `object`

Validates and parses email addresses.

Validates domain names with IDNA (supporting both ASCII/Punycode and
internationalized Unicode domains when *allow_idn* is `True`).

* **Parameters:**
  **allow_idn** (*bool* *,* *optional*) – Allow non-ASCII internationalized domains (default `True`).

### Examples

As a validator:

```pycon
>>> from tgpack import validators as V
>>> V.email("user@example.com")      # OK
>>> V.email("user@例え.example.com") # OK
>>> V.email("bad")                   # raises ValidationError
```

Parsing and normalizing:

```pycon
>>> V.email.parse("user@example.com")
{'local': 'user', 'domain': 'example.com', 'display_name': ''}
>>> V.email.normalize("user@例え.example.com")
'user@xn--r8jz45g.example.com'
```

<a id="tgpack.validators.EmailValidator.normalize"></a>

#### normalize(value: str, , encoding: str = 'punycode') → str

Validate and normalize an email address domain.

* **Parameters:**
  * **value** (*str*) – Email address string.
  * **encoding** (*str* *,* *optional*) – `"punycode"` or `"ascii"` (default) to encode IDN domains to ASCII
    Punycode, or `"unicode"` / `"non_ascii"` to decode Punycode domains to
    Unicode.
* **Returns:**
  Normalized `local@domain` string.
* **Return type:**
  str
* **Raises:**
  * [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not a valid email.
  * **ValueError** – If *encoding* is unknown.

<a id="tgpack.validators.EmailValidator.parse"></a>

#### parse(value: str) → dict[str, str]

Validate and parse an email address.

* **Parameters:**
  **value** (*str*) – Email address string.
* **Returns:**
  Dictionary with `local`, `domain`, and `display_name` keys.
* **Return type:**
  dict[str, str]
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not a valid email.

<a id="tgpack.validators.FilenameValidator"></a>

### *class* tgpack.validators.FilenameValidator

Bases: `object`

Validates a bare filename (no directory separators or traversal).

### Examples

```pycon
>>> V.filename("photo.jpg")     # OK
>>> V.filename("sub/photo.jpg") # raises ValidationError
>>> V.filename("..")            # raises ValidationError
>>> V.filename.parse("report.pdf")
PurePosixPath('report.pdf')
```

<a id="tgpack.validators.FilenameValidator.parse"></a>

#### parse(value: str) → PurePosixPath

Validate and parse a filename.

* **Parameters:**
  **value** (*str*) – Bare filename string.
* **Returns:**
  Parsed path object.
* **Return type:**
  pathlib.PurePosixPath
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not a valid filename.

<a id="tgpack.validators.IPv4Validator"></a>

### *class* tgpack.validators.IPv4Validator

Bases: `object`

Validates and parses IPv4 addresses.

Accepts only IPv4 addresses (dotted quad notation).

### Examples

```pycon
>>> V.ipv4("192.168.1.1")    # OK
>>> V.ipv4("::1")            # raises ValidationError
>>> V.ipv4.parse("10.0.0.1")
IPv4Address('10.0.0.1')
```

<a id="tgpack.validators.IPv4Validator.parse"></a>

#### parse(value: str) → IPv4Address

Validate and parse an IPv4 address.

* **Parameters:**
  **value** (*str*) – IPv4 address string.
* **Returns:**
  Parsed IPv4 address object.
* **Return type:**
  ipaddress.IPv4Address
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not a valid IPv4 address.

<a id="tgpack.validators.IPv6Validator"></a>

### *class* tgpack.validators.IPv6Validator

Bases: `object`

Validates and parses IPv6 addresses.

Accepts only IPv6 addresses.

### Examples

```pycon
>>> V.ipv6("::1")         # OK
>>> V.ipv6("2001:db8::1") # OK
>>> V.ipv6("192.168.1.1") # raises ValidationError
>>> V.ipv6.parse("::1")
```

<a id="tgpack.validators.IPv6Validator.parse"></a>

#### parse(value: str) → IPv6Address

Validate and parse an IPv6 address.

* **Parameters:**
  **value** (*str*) – IPv6 address string.
* **Returns:**
  Parsed IPv6 address object.
* **Return type:**
  ipaddress.IPv6Address
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not a valid IPv6 address.

<a id="tgpack.validators.IpAddressValidator"></a>

### *class* tgpack.validators.IpAddressValidator

Bases: `object`

Validates and parses IP addresses.

Accepts both IPv4 and IPv6 addresses. The [`parse()`](#tgpack.validators.IpAddressValidator.parse) method returns an
`IPv4Address` or `IPv6Address` object.

### Examples

```pycon
>>> V.ip_address("192.168.1.1")    # OK (IPv4)
>>> V.ip_address("::1")            # OK (IPv6)
>>> V.ip_address.parse("10.0.0.1")
IPv4Address('10.0.0.1')
>>> V.ip_address("::1")
IPv6Address('::1')
```

<a id="tgpack.validators.IpAddressValidator.parse"></a>

#### parse(value: str) → IPv4Address | IPv6Address

Validate and parse an IP address.

* **Parameters:**
  **value** (*str*) – IP address string (v4 or v6).
* **Returns:**
  Parsed IP address object.
* **Return type:**
  ipaddress.IPv4Address | ipaddress.IPv6Address
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not a valid IP address.

<a id="tgpack.validators.NoPathTraversalValidator"></a>

### *class* tgpack.validators.NoPathTraversalValidator

Bases: `object`

Validates that a path has no `..` traversal or null bytes.

Unlike [`SafePathValidator`](#tgpack.validators.SafePathValidator), allows absolute paths.

### Examples

```pycon
>>> V.no_path_traversal("/var/log/app.log") # OK
>>> V.no_path_traversal("../../etc/passwd") # raises ValidationError
>>> V.no_path_traversal.parse("a/b.txt")
PurePosixPath('a/b.txt')
```

<a id="tgpack.validators.NoPathTraversalValidator.parse"></a>

#### parse(value: str) → PurePosixPath

Validate and parse a path.

* **Parameters:**
  **value** (*str*) – Path string.
* **Returns:**
  Parsed path object.
* **Return type:**
  pathlib.PurePosixPath
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* contains traversal sequences.

<a id="tgpack.validators.RegexValidator"></a>

### *class* tgpack.validators.RegexValidator(pattern: str, , fullmatch: bool = False, flags: int = 0)

Bases: `object`

Regex validator that doubles as a match extraction utility.

When called, it acts as a standard validator, raises
[`ValidationError`](tgpack.exceptions#tgpack.exceptions.ValidationError) if the value doesn’t match. It also
exposes methods to retrieve match results without raising.

* **Parameters:**
  * **pattern** (*str*) – Regular expression pattern.
  * **fullmatch** (*bool* *,* *optional*) – If `True`, the **entire** string must match (like `re.fullmatch`).  Default
    `False` (prefix match).
  * **flags** (*int* *,* *optional*) – Regex flags (e.g. `re.IGNORECASE`).

### Examples

As a validator in `field()`:

```pycon
>>> class Code(CallbackData, prefix=1):
...     value: Str = field(check=V.regex(r'^[A-Z]{2,3}$'))
```

As a standalone match utility:

```pycon
>>> rv = V.regex(r'(?P<prefix>[A-Z]+)(?P<num>\d+)')
>>> rv.test("ABC123").group("prefix")
'ABC'
>>> rv.groupdict("XY99")
{'prefix': 'XY', 'num': '99'}
>>> rv.extract("AB42", group="num")
'42'
```

<a id="tgpack.validators.RegexValidator.extract"></a>

#### extract(value: str, group: int | str = 0) → str | None

Extract a single capture group from the match.

* **Parameters:**
  * **value** (*str*) – String to match.
  * **group** (*int* *|* *str* *,* *optional*) – Group index (`0` = whole match) or named group.
* **Returns:**
  The captured text, or `None` if no match.
* **Return type:**
  str | None

### Examples

```pycon
>>> rv = V.regex(r'(?P<code>[A-Z]+)(?P<num>\d+)')
>>> rv.extract("AB42", group="num")
'42'
```

<a id="tgpack.validators.RegexValidator.findall"></a>

#### findall(value: str) → list[Any]

Find all non-overlapping matches.

* **Parameters:**
  **value** (*str*) – String to search.
* **Returns:**
  List of matches (strings or tuples of groups).
* **Return type:**
  list[Any]

<a id="tgpack.validators.RegexValidator.groupdict"></a>

#### groupdict(value: str) → dict[str, str | Any] | None

Return named capture groups as a dictionary.

* **Parameters:**
  **value** (*str*) – String to match.
* **Returns:**
  `{name: value}` mapping, or `None` if no match.
* **Return type:**
  dict[str, str | Any] | None

### Examples

```pycon
>>> rv = V.regex(r'(?P<code>[A-Z]+)(?P<num>\d+)')
>>> rv.groupdict("AB42")
{'code': 'AB', 'num': '42'}
```

<a id="tgpack.validators.RegexValidator.groups"></a>

#### groups(value: str) → tuple[str | Any, ...] | None

Return all positional capture groups.

* **Parameters:**
  **value** (*str*) – String to match.
* **Returns:**
  Captured groups, or `None` if no match.
* **Return type:**
  tuple[str | Any, …] | None

### Examples

```pycon
>>> rv = V.regex(r'([A-Z]+)(\d+)')
>>> rv.groups("AB42")
('AB', '42')
```

<a id="tgpack.validators.RegexValidator.pattern"></a>

#### pattern

<a id="tgpack.validators.RegexValidator.sub"></a>

#### sub(repl: str, value: str, count: int = 0) → str

Replace matches with *repl*.

* **Parameters:**
  * **repl** (*str*) – Replacement string (may contain backreferences).
  * **value** (*str*) – Input string.
  * **count** (*int* *,* *optional*) – Max replacements (`0` = unlimited).
* **Returns:**
  String with replacements applied.
* **Return type:**
  str

<a id="tgpack.validators.RegexValidator.test"></a>

#### test(value: str) → Match[str] | None

Test *value* against the pattern without raising.

* **Parameters:**
  **value** (*str*) – String to test.
* **Returns:**
  The match object, or `None` if no match.
* **Return type:**
  re.Match | None

<a id="tgpack.validators.SafePathValidator"></a>

### *class* tgpack.validators.SafePathValidator

Bases: `object`

Validates that path is safe (no traversal, no absolute, no null bytes).

### Examples

```pycon
>>> V.safe_path("images/photo.jpg") # OK
>>> V.safe_path("../etc/passwd")    # raises ValidationError
>>> V.safe_path.parse("a/b/c.txt")
PurePosixPath('a/b/c.txt')
```

<a id="tgpack.validators.SafePathValidator.parse"></a>

#### parse(value: str) → PurePosixPath

Validate and parse a safe path.

* **Parameters:**
  **value** (*str*) – Relative path string.
* **Returns:**
  Parsed path object.
* **Return type:**
  pathlib.PurePosixPath
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not a safe path.

<a id="tgpack.validators.UrlValidator"></a>

### *class* tgpack.validators.UrlValidator(allowed_schemes: tuple[str, ...] = ('http', 'https'), , allow_idn: bool = True)

Bases: `object`

Validates and parses URLs.

Validates scheme, host (including IPv4, IPv6, ASCII domains, Punycode, and
internationalized Unicode domains when *allow_idn* is `True`), and port numbers.

* **Parameters:**
  * **allowed_schemes** (*tuple* *[**str* *,*  *...* *]* *,* *optional*) – URL schemes to accept. Defaults to `("http", "https")`.
  * **allow_idn** (*bool* *,* *optional*) – Allow non-ASCII internationalized hostnames (default `True`).

### Examples

```pycon
>>> V.url("http://example.com/path?q=1") # OK
>>> V.url("https://例え.example.com")    # OK
>>> V.url("ftp://example.com")           # raises ValidationError
>>> V.url("https://例え.example.com/パス/ページ")
'https://xn--r8jz45g.example.com/%E3%83%91%E3%82%B9/%E3%83%9A%E3%83%BC%E3%82%B8'
```

<a id="tgpack.validators.UrlValidator.normalize"></a>

#### normalize(value: str, , encoding: str = 'punycode') → str

Validate and normalize a URL to Punycode/ASCII or Unicode.

* **Parameters:**
  * **value** (*str*) – URL string.
  * **encoding** (*str* *,* *optional*) – `"punycode"` / `"ascii"` (default) to encode the host to Punycode and
    percent-encode non-ASCII path/query/fragment, or `"unicode"` /
    `"non_ascii"` to decode Punycode host and percent-encoded UTF-8 sequences
    to readable Unicode.
* **Returns:**
  Normalized URL string.
* **Return type:**
  str
* **Raises:**
  * [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not a valid URL.
  * **ValueError** – If *encoding* is unknown.

<a id="tgpack.validators.UrlValidator.parse"></a>

#### parse(value: str) → ParseResult

Validate and parse a URL.

* **Parameters:**
  **value** (*str*) – URL string.
* **Returns:**
  Parsed URL with `scheme`, `netloc`, `path`, `params`, `query`, and
  `fragment` attributes.
* **Return type:**
  urllib.parse.ParseResult

<a id="tgpack.validators.between"></a>

### tgpack.validators.between(low: int | float, high: int | float) → Callable[[Any], None]

Create a validator that checks `low <= value <= high`.

* **Parameters:**
  * **low** (*int* *or* *float*) – Lower bound (inclusive).
  * **high** (*int* *or* *float*) – Upper bound (inclusive).
* **Returns:**
  A validator function.
* **Return type:**
  callable

### Examples

```pycon
>>> check = between(1, 100)
>>> check(50)  # OK
>>> check(200) # raises ValidationError
```

<a id="tgpack.validators.custom"></a>

### tgpack.validators.custom(fn: Callable[[Any], bool | None], msg: str | None = None) → Callable[[Any], None]

Wrap an arbitrary function as a validator.

* **Parameters:**
  * **fn** (*callable*) – A function that takes a value and returns `True`/`None` on success, or
    `False`/raises on failure.
  * **msg** (*str* *,* *optional*) – Custom error message.  If omitted, a generic message is used.
* **Returns:**
  A validator function that raises `ValidationError`.
* **Return type:**
  callable

### Examples

```pycon
>>> is_even = custom(lambda v: v % 2 == 0, "Must be even")
>>> is_even(4) # OK
>>> is_even(3) # raises ValidationError
```

<a id="tgpack.validators.email"></a>

### tgpack.validators.email *= EmailValidator(allow_idn=True)*

Default [`EmailValidator`](#tgpack.validators.EmailValidator) singleton.

Email address and IDNA domain validation. Supports both ASCII/Punycode and
Unicode domains while rejecting whitespace and control characters.

* `V.email(value)` — validate (raises [`ValidationError`](tgpack.exceptions#tgpack.exceptions.ValidationError))
* `V.email.parse(value)` — return `{'local', 'domain', 'display_name'}`
* `V.email.normalize(value, encoding='punycode')` — convert domain between Punycode
  : (`'punycode'` / `'ascii'`) and Unicode (`'unicode'` / `'non_ascii'`)

To disallow non-ASCII local parts or domains, instantiate
`EmailValidator(allow_idn=False)`.

### Examples

```pycon
>>> from tgpack import Str, field, validators as V
>>> email_field : Str = field(check=V.email)
>>> V.email("user@例え.example.com")
>>> V.email.normalize("user@例え.example.com")
'user@xn--r8jz45g.example.com'
```

<a id="tgpack.validators.filename"></a>

### tgpack.validators.filename *= FilenameValidator()*

Default [`FilenameValidator`](#tgpack.validators.FilenameValidator) singleton.

Rejects empty strings, null bytes (`\x00`), directory separators
(`/` and `\`), and directory references (`.` and `..`).

* `V.filename(value)` — validate (raises [`ValidationError`](tgpack.exceptions#tgpack.exceptions.ValidationError))
* `V.filename.parse(value)` — return `pathlib.PurePosixPath`

### Examples

```pycon
>>> V.filename("report.pdf")
>>> V.filename.parse("report.pdf").suffix
'.pdf'
```

<a id="tgpack.validators.ip_address"></a>

### tgpack.validators.ip_address *= IpAddressValidator()*

Default [`IpAddressValidator`](#tgpack.validators.IpAddressValidator) singleton.

Accepts both IPv4 and IPv6 addresses.

* `V.ip_address(value)` — validate (raises
  : [`ValidationError`](tgpack.exceptions#tgpack.exceptions.ValidationError))
* `V.ip_address.parse(value)` — return `IPv4Address` or
  : `IPv6Address`

### Examples

```pycon
>>> V.ip_address("192.168.1.1")
>>> V.ip_address("::1")
>>> V.ip_address.parse("10.0.0.1")
IPv4Address('10.0.0.1')
```

<a id="tgpack.validators.ipv4"></a>

### tgpack.validators.ipv4 *= IPv4Validator()*

Default [`IPv4Validator`](#tgpack.validators.IPv4Validator) singleton.

Accepts only IPv4 addresses (dotted quad notation).

* `V.ipv4(value)` — validate (raises [`ValidationError`](tgpack.exceptions#tgpack.exceptions.ValidationError))
* `V.ipv4.parse(value)` — return `IPv4Address`

### Examples

```pycon
>>> V.ipv4("192.168.1.1")
>>> V.ipv4.parse("10.0.0.1")
IPv4Address('10.0.0.1')
```

<a id="tgpack.validators.ipv6"></a>

### tgpack.validators.ipv6 *= IPv6Validator()*

Default [`IPv6Validator`](#tgpack.validators.IPv6Validator) singleton.

Accepts only IPv6 addresses.

* `V.ipv6(value)` — validate (raises [`ValidationError`](tgpack.exceptions#tgpack.exceptions.ValidationError))
* `V.ipv6.parse(value)` — return `IPv6Address`

### Examples

```pycon
>>> V.ipv6("::1")
>>> V.ipv6.parse("2001:db8::1")
IPv6Address('2001:db8::1')
```

<a id="tgpack.validators.length"></a>

### tgpack.validators.length(min_len: int | None = None, max_len: int | None = None) → Callable[[Any], None]

Create a validator that checks the length of a value.

* **Parameters:**
  * **min_len** (*int* *or* *None* *,* *optional*) – Minimum length (inclusive).
  * **max_len** (*int* *or* *None* *,* *optional*) – Maximum length (inclusive).
* **Returns:**
  A validator function.
* **Return type:**
  callable

### Examples

```pycon
>>> check = length(min_len=2, max_len=10)
>>> check("hi") # OK
>>> check("x")  # raises ValidationError
```

<a id="tgpack.validators.matches"></a>

### tgpack.validators.matches(pattern: str) → Callable[[Any], None]

Create a validator that checks a regex pattern.

* **Parameters:**
  **pattern** (*str*) – Regular expression pattern.
* **Returns:**
  A validator function.
* **Return type:**
  callable

### Examples

```pycon
>>> check = matches(r'^[A-Z]{2,3}$')
>>> check("US")  # OK
>>> check("usa") # raises ValidationError
```

<a id="tgpack.validators.no_path_traversal"></a>

### tgpack.validators.no_path_traversal *= NoPathTraversalValidator()*

Default [`NoPathTraversalValidator`](#tgpack.validators.NoPathTraversalValidator) singleton.

Rejects `..` traversal segments (`/` and `\`) and null bytes (`\x00`), while
allowing absolute paths (such as `/var/log/app.log` or `C:\\data\\file.txt`).

* `V.no_path_traversal(value)` — validate (raises
  : [`ValidationError`](tgpack.exceptions#tgpack.exceptions.ValidationError))
* `V.no_path_traversal.parse(value)` — return `pathlib.PurePosixPath`

### Examples

```pycon
>>> V.no_path_traversal("/var/log/app.log") # OK
>>> V.no_path_traversal.parse("a/b.txt")
PurePosixPath('a/b.txt')
```

<a id="tgpack.validators.non_negative"></a>

### tgpack.validators.non_negative(value: Any) → None

Validate that *value* is non negative (>= 0).

* **Parameters:**
  **value** (*Any*) – The value to check (should be numeric).
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is negative.

<a id="tgpack.validators.one_of"></a>

### tgpack.validators.one_of(\*choices: Any) → Callable[[Any], None]

Create a validator that checks membership in *choices*.

* **Parameters:**
  **\*choices** (*Any*) – Allowed value.
* **Returns:**
  A validator function.
* **Return type:**
  callable

### Examples

```pycon
>>> check = one_of("a", "b", "c")
>>> check("a")  # OK
>>> check("z")  # raises ValidationError
```

<a id="tgpack.validators.positive"></a>

### tgpack.validators.positive(value: Any) → None

Validate that *value* is a positive number (> 0).

* **Parameters:**
  **value** (*Any*) – The value to check (should be numeric).
* **Raises:**
  [**ValidationError**](tgpack.exceptions#tgpack.exceptions.ValidationError) – If *value* is not positive.

<a id="tgpack.validators.regex"></a>

### tgpack.validators.regex(pattern: str, , fullmatch: bool = False, flags: int = 0) → [RegexValidator](#tgpack.validators.RegexValidator)

Create a [`RegexValidator`](#tgpack.validators.RegexValidator) instance.

Use as a validator in [`field()`](tgpack.fields#tgpack.fields.field):

```default
code: Str = field(check=V.regex(r'^[A-Z]{2,3}$'))
```

Or use standalone for match extraction:

```default
rv = V.regex(r'(?P<prefix>[A-Z]+)(?P<num>\d+)')
rv.test("ABC123")         # re.Match object
rv.extract("AB42", "num") # '42'
rv.groupdict("XY99")      # {'prefix': 'XY', 'num': '99'}
```

* **Parameters:**
  * **pattern** (*str*) – Regular expression pattern.
  * **fullmatch** (*bool* *,* *optional*) – Require the entire string to match (default `False`).
  * **flags** (*int* *,* *optional*) – Regex flags (e.g. `re.IGNORECASE`).
* **Returns:**
  A callable validator with match extraction methods.
* **Return type:**
  [RegexValidator](#tgpack.validators.RegexValidator)

<a id="tgpack.validators.safe_path"></a>

### tgpack.validators.safe_path *= SafePathValidator()*

Default [`SafePathValidator`](#tgpack.validators.SafePathValidator) singleton.

Accepts non-empty relative paths only; rejects `..` traversal (both
`/` and `\`), null bytes (`\x00`), and Unix/Windows/UNC absolute paths.

* `V.safe_path(value)` — validate (raises [`ValidationError`](tgpack.exceptions#tgpack.exceptions.ValidationError))
* `V.safe_path.parse(value)` — return `pathlib.PurePosixPath`

### Examples

```pycon
>>> V.safe_path("images/photo.jpg")
>>> V.safe_path.parse("a/b/c.txt")
PurePosixPath('a/b/c.txt')
```

<a id="tgpack.validators.url"></a>

### tgpack.validators.url *= UrlValidator(schemes=('http', 'https'), allow_idn=True)*

Default [`UrlValidator`](#tgpack.validators.UrlValidator) singleton.

Validates URL scheme, port, non-empty host (IPv4, IPv6, ASCII, Punycode,
or Unicode IDN), and rejects whitespace or control characters.

* `V.url(value)` — validate (raises [`ValidationError`](tgpack.exceptions#tgpack.exceptions.ValidationError))
* `V.url.parse(value)` — return `urllib.parse.ParseResult`
* `V.url.normalize(value, encoding='punycode')` — normalize host/path/query
  : to ASCII Punycode (`'punycode'` / `'ascii'`) or readable Unicode
    (`'unicode'` / `'non_ascii'`)

To customize schemes or disallow non-ASCII hosts, instantiate
`UrlValidator(allowed_schemes=('ftp',), allow_idn=False)`.

### Examples

```pycon
>>> V.url("https://例え.example.com")
>>> V.url.normalize("https://例え.example.com/パス/ページ")
'https://xn--r8jz45g.example.com/%E3%83%91%E3%82%B9/%E3%83%9A%E3%83%BC%E3%82%B8'
>>> V.url.parse("https://example.com/path?q=1").netloc
'example.com'
```
