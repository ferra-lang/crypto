# Ferra Crypto

Standard cryptographic primitives in pure [Ferra](https://github.com/ferra-lang/ferra).

Ferra Crypto implements hashing, MACs, key derivation, AEAD ciphers, elliptic-curve key exchange and signatures, RSA, and post-quantum ML-KEM / ML-DSA as ordinary Ferra code. No home-grown ciphers: every algorithm follows its specification. It is the crypto layer used by the `tls` package.

## Features

- Hashes: SHA-256, SHA-384, SHA-512, SHA3-256, SHA3-512, SHAKE128, SHAKE256.
- HMAC-SHA-256/384, HKDF-SHA-256/384, and the TLS 1.3 `HKDF-Expand-Label`.
- AEAD: AES-128/256-GCM and ChaCha20-Poly1305.
- X25519, plus ECDH and ECDSA on P-256, P-384 and P-521.
- RSA: key parsing (PKCS#1 / PKCS#8 / SubjectPublicKeyInfo), PKCS#1 v1.5 and PSS verification, PSS signing.
- ML-KEM-768 (FIPS 203), ML-DSA-65 (FIPS 204), and a hybrid X25519 + ML-KEM-768 combiner.
- Argon2id password hashing / key derivation (RFC 9106) with Blake2b (RFC 7693), PHC format.
- Hex, Base64 and PEM helpers; `random_bytes` from `/dev/urandom`.

## Install

```sh
ferra add crypto
```

Packages are published through the [Ferra registry](https://github.com/ferra-lang/registry).

## Quick start

```ferra
let data: Vec<u8> = Vec::new();
println!("{}", crypto::sha256_hex(&data));

let key = crypto::random_bytes(32)?;
let nonce = crypto::random_bytes(12)?;
let aad: Vec<u8> = Vec::new();
let sealed = crypto::aes_gcm_encrypt(&key, &nonce, &data, &aad)?; // ciphertext || 16-byte tag
let opened = crypto::aes_gcm_decrypt(&key, &nonce, &sealed, &aad)?;

let tag = crypto::hmac_sha256(&key, &data);
let okm = crypto::hkdf_sha256(&key, &data, &aad, 32)?;
```

## API overview

| Area | Functions |
| --- | --- |
| Hashing | `sha256`, `sha384`, `sha512`, `sha3_256`, `sha3_512`, `shake128(data, out_len)`, `shake256(data, out_len)`, `*_hex` variants |
| MAC / KDF | `hmac_sha256`, `hmac_sha384`, `hkdf_sha256`, `hkdf_sha384`, `hkdf_expand_label`, `hkdf_expand_label_sha384` |
| AEAD | `aes_gcm_encrypt` / `aes_gcm_decrypt`, `chacha20_poly1305_encrypt` / `chacha20_poly1305_decrypt` (key, nonce, data, aad) |
| X25519 | `x25519(scalar, point)`, `x25519_base(scalar)` |
| NIST curves | `p256_base_mult`, `p256_point_mult`, `p256_ecdh`, `ecdsa_p256_sign(key, hash)`, `ecdsa_p256_verify(point, hash, sig)`; same set for `p384` / `p521` |
| RSA | `rsa_parse_public_key`, `rsa_parse_private_key`, `rsa_verify_pkcs1v15`, `rsa_verify_pss`, `rsa_verify_pss_salt`, `rsa_sign_pss`, `bn_modexp` |
| ML-KEM-768 | `ml_kem768_keygen`, `ml_kem768_encapsulate`, `ml_kem768_decapsulate`, `*_seeded` variants |
| ML-DSA-65 | `ml_dsa65_keygen`, `ml_dsa65_sign`, `ml_dsa65_sign_deterministic`, `ml_dsa65_verify`, `*_internal` / `*_seeded` variants |
| Hybrid KEM | `hybrid_x25519_mlkem768_client_keygen`, `hybrid_x25519_mlkem768_server_encapsulate`, `hybrid_x25519_mlkem768_client_decapsulate` |
| Encoding / RNG | `to_hex`, `from_hex`, `base64_encode`, `base64_decode`, `pem_decode`, `random_bytes(n)` |

RSA functions select the hash with `alg`: 1 = SHA-256, 2 = SHA-384, 3 = SHA-512. ECDSA and PKCS#1 v1.5 take a precomputed digest; PSS functions take the message.

## Build and test

```sh
ferra build
ferra test
```

Run the example:

```sh
cd examples/demo
ferra run
```

## Current scope

- `random_bytes` reads `/dev/urandom` and has no other entropy source.
- RSA signing is PSS only, with salt length = hash length and MGF1 on the same hash (the TLS 1.3 profile). `rsa_verify_pss_salt` allows another salt length.
- AES-GCM accepts 16- or 32-byte keys and 12-byte nonces only.
- The hybrid X25519 + ML-KEM-768 API is the combiner only. The `tls` package does not negotiate it yet.
- Ferra integers are 64-bit slots, so 32-bit arithmetic is masked by hand. The test vectors each algorithm passes are listed in the Ferra design docs (V4.2 section 4.8, V4.4), not in this repo.
- There are no `#[test]` cases in this package yet.

## License

See [LICENSE](LICENSE).
