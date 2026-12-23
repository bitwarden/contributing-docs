---
adr: "0049"
status: Proposed
date: 2026-12-23
tags: [clients, mobile, server, sdk]
---

# 0049 - COSE for cryptographic encoding

<AdrTable frontMatter={frontMatter}></AdrTable>

{/* cspell:ignore CBOR XAES ciphertext */}

## Context and problem statement

Bitwarden stores and exchanges encrypted data, keys, and signatures. Each needs an encoding that
tells the reader how to process it. Historically, each type of object had its own: `EncString` for
encrypted data, raw bytes for symmetric keys, and PKCS#8 for private keys.

Between them, these encodings have four problems:

- **They are ambiguous.** Parsers infer the algorithm from an object's shape: its length for a raw
  symmetric key, or its number of parts for an `EncString` without a type prefix.
- **They do not bind keys to an algorithm.** A raw key does not state its algorithm, and the type
  prefix of an `EncString` is not authenticated. Together, these led to a security issue: removing
  the authentication code from an `EncString` and changing its type
  [downgraded it](https://github.com/bitwarden/sdk-internal/blob/6d320ac05fbec0fa9bdaf95e2af9bca5af7b5fad/crates/bitwarden-crypto/src/enc_string/symmetric.rs#L903)
  to unauthenticated encryption. Decryption now rejects this.
- **They lack metadata.** An `EncString` in the original formats does not record which key encrypted
  it or what it contains. Decryption failures are hard to debug, and nothing in the object prevents
  its use in the wrong context.
- **They are hard to extend.** A new field or algorithm needs a new format, and a parser for it in
  every implementation.

This ADR decides which encoding new cryptographic objects use.

## Decision criteria

1. **Unambiguous parsing:** objects and keys state their algorithm explicitly, so a key can be
   refused for any other algorithm.
2. **Authenticated metadata:** objects can carry new fields, protected against tampering. This
   allows cryptographic namespaces, which bind an object to its intended use.
3. **Algorithm agility:** a new algorithm does not need a new format. Post-quantum cryptography
   makes this a current need.
4. **One format:** keys, encrypted data, and signatures share an encoding.
5. **Standardized:** the format is publicly specified and reviewed.
6. **Compact:** encoding adds little to the size of small objects and nested objects.

## Considered options

- **COSE:** [CBOR Object Signing and Encryption](https://www.rfc-editor.org/info/rfc9052/), a format
  for keys, encryption, and signatures. It is built on CBOR, a binary counterpart to JSON.
- **JOSE:** the JSON equivalent, including [JWE](https://www.rfc-editor.org/info/rfc7516/),
  [JWS](https://www.rfc-editor.org/info/rfc7515/), and
  [JWK](https://www.rfc-editor.org/info/rfc7517/).
- **PKCS#8:** a format for private keys, built on the binary encoding ASN.1 and now specified as
  [Asymmetric Key Packages](https://www.rfc-editor.org/info/rfc5958/).
- **Hand-rolled:** a new Bitwarden format, or an extension of `EncString`.

✅ yes, ❌ no, ⚠️ only if we design it ourselves.

|                        | COSE | JOSE | PKCS#8 | Hand-rolled |
| ---------------------- | :--: | :--: | :----: | :---------: |
| Unambiguous parsing    |  ✅  |  ✅  |   ✅   |     ⚠️      |
| Authenticated metadata |  ✅  |  ✅  |   ❌   |     ⚠️      |
| Algorithm agility      |  ✅  |  ✅  |   ✅   |     ⚠️      |
| One format             |  ✅  |  ✅  |   ❌   |     ⚠️      |
| Standardized           |  ✅  |  ✅  |   ✅   |     ❌      |
| Compact                |  ✅  |  ❌  |   ✅   |     ✅      |

### JOSE

JOSE covers the same ground as COSE. Browsers natively support its key format, JWK, but not JWE or
JWS. Its cost is size: binary values are base64url-encoded, and each level of nesting encodes them
again.

Size in bytes of a payload encrypted with AES-256-GCM, including a 16-byte key ID:

| Payload                      |  COSE | COSE in base64 | JOSE (compact JWE) |
| ---------------------------- | ----: | -------------: | -----------------: |
| 64 bytes                     |   121 |            164 |                208 |
| 1,024 bytes                  | 1,082 |          1,444 |              1,488 |
| 1,024 bytes, encrypted twice | 1,140 |          1,520 |              2,106 |

Where an object must be text, `EncString` type 7 carries COSE in base64. For a single large payload,
that is about the same size as JOSE. The difference matters for small objects, such as wrapped keys,
and for nested objects.

### PKCS#8

PKCS#8 is widely supported, but it only encodes private keys:

- Symmetric keys, encrypted data, and signatures would need another format.
- An encrypted key exposes only its encryption algorithm. Other attributes are inside the
  ciphertext, so they cannot be checked before decryption.
- It has no dedicated field for a key ID or for the operations a key allows.
- It states the algorithm, but one key can have several encodings. We have had several bugs where
  browsers' PKCS#8 parsers were incompatible with one another. For the post-quantum algorithm
  ML-KEM, [RFC 9935](https://www.rfc-editor.org/info/rfc9935/) allows a private key to be a seed, an
  expanded key, or both, and the two can disagree.

[CMS](https://www.rfc-editor.org/info/rfc5652/), the related format for encrypted data and
signatures, fills some of these gaps. It would add a second ASN.1 format with many legacy options.

### Hand-rolled

A format of our own could meet all criteria except standardization. We would have to specify and
analyze it ourselves, and mistakes in the specification or its parsers become security issues.
`EncString` and our raw key encoding are hand-rolled, and have the problems described in the
context.

## Decision outcome

Chosen option: **COSE**, because it meets all criteria.

- New cryptographic objects are encoded with COSE.
- Existing formats remain readable. This ADR does not specify when to migrate existing data.
- Formats set by an external protocol, such as SSH keys, are exempt.
- Algorithms and header parameters registered with
  [IANA](https://www.iana.org/assignments/cose/cose.xhtml) are preferred. Private-use values, which
  we define ourselves, need a documented reason. Documented cases include:
  - Password-based key derivation functions as recipients.
  - XAES-256-GCM as a symmetric algorithm.
  - Post-quantum KEM recipients, which follow an IETF draft that is not yet an RFC.

### Positive consequences

- Objects and keys get key IDs. This enables validation and makes debugging easier.
- Content types and namespaces can be authenticated with the object they describe.
- Keys state their algorithm and allowed operations.
- New algorithms fit the existing format. The encryption algorithm XAES-256-GCM and post-quantum
  algorithms have already been added this way.

### Negative consequences

- Several of our main algorithms and all namespaces use private-use values, which other COSE
  implementations do not understand.
- COSE does not prevent downgrades by itself. Implementations must check that an object's algorithm
  matches its key, and restrict which algorithms each type of object accepts.
- Implementations must support both COSE and the older formats while existing data remains.

### Plan

Implemented:

- COSE for `EncString`, as type 7.
- COSE encodings for symmetric, signature, and post-quantum keys.
- COSE encodings for the [safe cryptographic primitives](../cryptography/crypto-guide.md), such as
  `DataEnvelope`.

To do:

- Migrate old keys and old data to the safe primitives and COSE encryption.

## Metadata examples

COSE objects describe themselves without being decrypted. The examples below are debug output from
the SDK, which leaves out key material and ciphertext.

A key states its ID and allowed operations:

```text
SymmetricKey::XAes256Gcm {
    key_id: KeyId(d9e55501e05c6c7eea1eb16abc3f1540),
    supported_operations: [
        "Decrypt",
        "Encrypt",
        "WrapKey",
        "UnwrapKey",
    ],
}
```

An `EncString` states its algorithm, the key that encrypted it, and the type of its content:

```text
EncString::CoseEncrypt0 {
    algorithm: "XAES-256-GCM",
    key_id: KeyId(d9e55501e05c6c7eea1eb16abc3f1540),
    nonce: "9dfd07b18265bee5033b2badf61c283a85003f71f1dc835d",
    content_type: Text(
        "application/x.bitwarden.utf8-padded",
    ),
}
```

A password-protected key envelope states how the password is processed, what the envelope is for,
and which key it contains:

```text
PasswordProtectedKeyEnvelope {
    kdf: "Argon2id",
    argon2_iterations: 3,
    argon2_memory_kib: 65536,
    argon2_parallelism: 4,
    object_namespace: PasswordProtectedKeyEnvelope,
    content_namespace: PinUnlock,
    content_encryption_algorithm: "AES-256-GCM",
    contained_key_id: KeyId(d9e55501e05c6c7eea1eb16abc3f1540),
}
```

A symmetric key envelope states which key seals it, what it is for, and which key it contains:

```text
SymmetricKeyEnvelope {
    sealing_key_id: [125, 2, 123, 20, 227, 20, 251, 159, 37, 246, 23, 187, 191, 211, 233, 209],
    object_namespace: SymmetricKeyEnvelope,
    content_namespace: SessionKey,
    content_encryption_algorithm: "XAES-256-GCM",
    contained_key_id: KeyId(d9e55501e05c6c7eea1eb16abc3f1540),
}
```

The matching key IDs show that the key encrypted the `EncString` and is the one in both envelopes.
The older formats print only their type: `SymmetricKey::Aes256CbcHmac` and
`EncString::Aes256CbcHmacSha256`.
