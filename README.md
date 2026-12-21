# `rattle-aes256`

**NIST FIPS 197 `AES-256`** (14-round block cipher), **NIST SP 800-38A `AES-256-CTR`**, **NIST SP 800-38D `AES-256-GCM` AEAD**, and **RFC 3394 `AES-256-KW` Key Wrap / Unwrap** written in 100% pure Rattle.

## Features

- **FIPS 197 `Aes256` Encrypt & Decrypt**: Full 14-round ($N_k = 8, N_r = 14$) key schedule (with mid-round `SubWord` at $i \equiv 4 \pmod 8$), `encrypt_block`, and `decrypt_block` (`InvShiftRows`, `InvSubBytes`, `InvMixColumns`) verified against FIPS 197 Appendix C.3.
- **NIST SP 800-38D `AES-256-GCM`**: Constant-time 128-bit `GHASH` over $\text{GF}(2^{128})$ and constant-time tag verification (`aes256_gcm_seal` / `aes256_gcm_open`) verified against NIST SP 800-38D Test Case 16.
- **RFC 3394 `AES-256-KW` & `AES-256-CTR`**: 6-pass 64-bit register key wrap/unwrap (`aes256_key_wrap` / `aes256_key_unwrap` with `0xA6A6A6A6A6A6A6A6` constant-time integrity check) verified against RFC 3394 §4.6, plus 128-bit big-endian counter `aes256_ctr_xor`.

## License

Apache-2.0
