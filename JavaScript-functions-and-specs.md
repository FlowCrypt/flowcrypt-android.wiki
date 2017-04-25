For now, I have only surfaced the following methods: `str_is_email_valid`, `crypto_key_normalize`, `crypto_message_encrypt`

There are many more and upcoming two weeks I will work on creating a Java interface for all of the useful ones. Here is a list of functions that I think will be useful.

It contains: string operations, PGP conventions, MIME operations, all cryptography

```
str_is_email_valid
str_parse_email,
str_normalize_spaces,
str_number_format,
str_random,
str_html_attribute_encode,
str_html_attribute_decode,
str_html_escape,
str_html_unescape,
str_base64url_encode,
str_base64url_decode,
str_from_uint8,
str_to_uint8,
str_from_equal_sign_notation_as_utf,
str_uint8_as_utf,
str_to_hex,
str_extract_cryptup_attachments,
str_extract_cryptup_reply_token,
str_strip_cryptup_reply_token,
str_int_to_hex,

env_url_params,
env_url_create,

file_pgp_name_patterns,

mime_headers_to_from,
mime_resembles_message,
mime_format_content_to_display, // todo - should be refactored into two
mime_decode,
mime_encode,
mime_parse_message_with_detached_signature,

crypto_armor_strip,
crypto_armor_clip,
crypto_armor_headers,
crypto_armor_replace_blocks,
crypto_armor_normalize,

crypto_hash_sha1,
crypto_hash_double_sha1_upper,
crypto_hash_sha256,
crypto_hash_challenge_answer,

crypto_key_decrypt,
crypto_key_expired_for_encryption,
crypto_key_normalize,
crypto_key_fingerprint,
crypto_key_longid,
crypto_key_test,
crypto_key_usable,

crypto_message_sign,
crypto_message_verify,
crypto_message_verify_detached,
crypto_message_decrypt,
crypto_message_encrypt,
```