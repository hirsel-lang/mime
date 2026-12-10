# mime

`hirsel.ai/mime@1` depends only on `std@1` and needs no capability grants.

- `mime.build(message, allow_eight_bit, limit)` writes RFC 5322 and MIME wire bytes within the
  given byte limit. It folds headers, encodes UTF-8 header words, selects a text transfer
  encoding, and writes multipart messages and base64 attachments. Read the result through
  `mime.wire_bytes` and `mime.is_eight_bit`.
- `mime.validate_mailbox(address)` validates an ASCII mailbox and returns the byte offset of its
  domain. It reports the offset of invalid syntax or the need for SMTPUTF8.
- `mime.for_extension(extension)` looks up a lowercase extension without its leading dot.
  Unknown extensions return `None`. Callers choose a fallback and any charset parameter.

SMTP session handling, envelope commands and DATA transparency live in `hirsel.ai/smtp`.
