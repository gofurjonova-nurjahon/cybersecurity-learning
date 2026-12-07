# 04 — Cryptography Fundamentals

## What I learned
The difference between encoding, hashing and encryption, and how to use each on Kali Linux.

## Encoding ≠ Hashing ≠ Encryption

| | Purpose | Reversible? | Key? | Examples |
|---|---|---|---|---|
| **Encoding** | Represent data in another format | ✅ Yes, by anyone | ❌ | Base64, Hex, URL |
| **Hashing** | Fingerprint / integrity check | ❌ One-way | ❌ | MD5, SHA-256 |
| **Encryption** | Confidentiality | ✅ With the key | ✅ | AES, RSA |

> Base64 is **not** security. Anyone can decode it.

## Commands

```bash
# Encoding
echo -n "hello" | base64          # aGVsbG8=
echo "aGVsbG8=" | base64 -d
echo -n "hello" | xxd -p          # hex

# Hashing
echo -n "hello" | sha256sum
md5sum file.iso                   # verify file integrity
```

## XOR
- `A XOR B XOR B = A`, so the same key encrypts and decrypts.
- Weak when the key is short or reused, which is why it's common in CTF challenges.

```python
def xor(data: bytes, key: bytes) -> bytes:
    return bytes(b ^ key[i % len(key)] for i, b in enumerate(data))
```

## Symmetric encryption (one shared key)
- Fast; used for bulk data. Example: **AES**.
```bash
openssl enc -aes-256-cbc -pbkdf2 -in secret.txt -out secret.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in secret.enc -out secret.txt
```

## Asymmetric encryption (public + private key)
- Encrypt with the **public** key, decrypt with the **private** key.
- Sign with the **private** key, verify with the **public** key.
- Example: **RSA**. Used for key exchange, signatures and TLS.
```bash
openssl genpkey -algorithm RSA -out private.pem
openssl rsa -in private.pem -pubout -out public.pem
```

## Takeaways
- Real systems combine both: asymmetric to exchange a key, symmetric for the data (this is how TLS works).
- Passwords should be stored as **salted, slow hashes** (bcrypt, Argon2), never as plain MD5.
