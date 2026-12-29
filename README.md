# mime

`hirsel.ai/mime@2` depends only on `std@1` and needs no capability grants.

- `mime.build(message, allow_eight_bit, limit)` writes RFC 5322 and MIME wire bytes within the
  given byte limit. It folds headers, encodes UTF-8 header words, selects a text transfer
  encoding, and writes multipart messages and base64 attachments. Read the result through
  `mime.wire_bytes` and `mime.is_eight_bit`.
- `mime.validate_mailbox(address)` validates an ASCII mailbox and returns the byte offset of its
  domain. It reports the offset of invalid syntax or the need for SMTPUTF8.
- `mime.for_extension(extension)` looks up a lowercase extension without its leading dot.
  Unknown extensions return `None`. Callers choose a fallback and any charset parameter.

SMTP session handling, envelope commands and DATA transparency live in `hirsel.ai/smtp`.

## Media types and Content-Disposition

Pass one unfolded field value as `Bytes` to `mime.parse_media_type` or
`mime.parse_content_disposition`. The results expose lowercase `kind`,
`subtype` (media only), and ordered `parameters` of type `List[(Bytes, Bytes)]`.
Values retain their case. Use `mime.matches_essence(m, b"text/plain")` to
ignore parameters and `mime.parameter(d.parameters, b"filename")` for a
case-insensitive lookup that borrows the value.

The parsers unescape quoted pairs, join contiguous RFC 2231 sections in
numeric order, and decode RFC 5987 extended values once. A valid extended
filename wins over a plain fallback in either order. Duplicate names,
ambiguous sections, extended boundary or charset overrides, malformed
escapes, and unsupported charsets return a `ParseError` with a zero-based
byte offset. Invalid extended values fail even when a fallback exists.
UTF-8, US-ASCII and ISO-8859-1 are supported. Ordinary quoted field bytes
are opaque.

The parser follows RFC 2045 and RFC 9110, not the repairing algorithm of the
WHATWG MIME Sniffing standard: where a browser drops a bad or repeated
parameter, closes an open quote or keeps the last text after one, this parser
refuses the field. It reads white space around `=` as RFC 2045 mail does, so
`charset= gbk` is `gbk`. `wpt_mime.hirsel` lists every Web Platform Tests case
with its outcome here. The package never guesses a type from content: there is
no byte-pattern sniffing, and `for_extension` knows 30 web extensions.

`mime.format_media_type(m)` and `mime.format_content_disposition(d)`
validate names and values, preserve parameter order, and emit tokens,
escaped quoted strings or UTF-8 extended values. For RFC 7578 form-data
the writer uses quoted field bytes, including UTF-8 filenames, and never
emits `filename*`. Field processing uses space proportional to the input.
Apply the enclosing protocol's field size limit before parsing.

`mime.safe_filename(value)` strips slash and backslash directories and
returns `None` for empty, invalid UTF-8, dot, control-bearing or reserved
basenames. Treat the result as an untrusted display or storage hint.
The caller still controls the destination, file type and overwrite policy.

## Multipart

```hirsel
let limits = mime.MultipartLimits(
    max_total_bytes: 1048576,
    max_parts: 32,
    max_header_bytes: 8192,
    max_part_bytes: 262144,
)
let parts = mime.parse_multipart(content_type, body, limits)?
for part in parts {
    let payload = mime.bytes_at(body, part.body)
    let headers = mime.MultipartHeaders(wire: view body, fields: view part.headers)
    let media = mime.find_header(headers, b"Content-Type")
}
```

`parse_multipart` takes the complete Content-Type field value and returns a
`List[MultipartRange]`. Each `body` is a half-open `ByteRange` in the input.
Keep the buffer while using the ranges. `mime.bytes_at(body, part.body)`
borrows the slice. Use `clone` on that slice for an independent copy.

Call `nested_parts(body, part, limits)` with the **original buffer** at every
level. All offsets refer to that buffer. Each call reads one level, so the
caller chooses the nesting depth and aggregate budget. The reader always
scans raw bytes. RFC 2045 §6.4 allows only 7bit, 8bit and binary for multipart
containers. A base64-encoded container with no literal delimiter returns
`MissingFinalBoundary`. Decode transfer encodings on leaves separately.

Headers are ordered. Each `HeaderRange` has a name range and a value that is
either `Verbatim(range)` with surrounding whitespace trimmed or
`Unfolded(bytes)` with continuations joined by a space. `header_value(headers, i)`
borrows either form. `find_header` returns the first case-insensitive match.
Parse its value with `parse_content_disposition` for a disposition. A form-data
part requires a named disposition. Other multipart subtypes can have empty
headers. Content-Type, Content-Disposition, Content-Transfer-Encoding,
Content-Length and Content-ID are singletons. Other repeated fields are
preserved.

For streaming, start with `multipart_from_content_type(text, limits)` or
`multipart_reader(boundary, limits)` for a raw boundary without form
validation. Call `multipart_feed(mut reader, block, mut parts)` for each
chunk and `multipart_finish(take reader, mut parts)` at EOF. Both append
completed parts to a caller-owned `List[MultipartPart]`. Each part owns
its headers and body. Use `part_header` and `part_disposition` on these
parts or pass them to `format_multipart`. Drain the list between
chunks to bound storage. Errors are sticky and previously delivered parts
remain visible. Require successful finish before committing effects.
Buffered parsing returns all parts only on success.

The reader accepts CRLF and LF, transport padding and a final close without
a newline. It skips preamble and epilogue and requires a closing delimiter.
The total cap counts all wire bytes, including skipped bytes. The header
cap applies per part through the blank line. The payload cap excludes the
newline belonging to the next delimiter. Streaming retains only the current
part and header metadata, even for long speculative boundary lines.

Use `form_part(name, filename, content, take body)` to construct a named
form field with an optional filename and media type.

`format_multipart` writes CRLF delimiters and headers in caller order. Supply
a valid 1–70 byte boundary and advertise that same value in Content-Type.
The writer rejects header injection and any body line starting with the
delimiter prefix. It enforces the same four budgets before returning bytes.

## Transfer encodings

`mime.decode_header_word(word)` decodes a single RFC 2047 B or Q word
(up to 75 bytes) to a UTF-8 string using the charsets above. It rejects
malformed escapes, invalid base64 and header controls. It does not scan an
entire header for words.

`mime.encode_quoted_printable(data, limit)` uses binary mode, including
escaping CR and LF, and wraps lines at 76 columns. The message builder
continues to normalize text line endings. `mime.decode_quoted_printable(data)`
accepts CRLF or LF soft breaks, removes transport padding, preserves hard
line endings and rejects incomplete escapes and unescaped binary data.
