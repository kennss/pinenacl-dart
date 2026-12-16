# Changelog
## v0.6.0+calidalab.2 (fork: kennss/pinenacl-dart)
- Constant-time fixes found in Flutter's arm64 AOT output (Android ELF and
  iOS assembly from Flutter 3.47.9):
  - The carries of `_car25519`, `_M_off` and `_modL` divided secret values
    with `~/ 0x10000` / `~/ 256`, which compiled to SDIV (35 in the field
    arithmetic, 1 in `_modL`); division latency can depend on its operands.
    They now use `_floor16` / `_floor8`: an arithmetic shift natively (no
    SDIV left in `_M_off`, `_pack25519`, `_modL`) and floating-point
    division with floor under dart2js, where `>>` works on 32 bits. The
    carries now round down, as TweetNaCl's `>> 16` does, instead of toward
    zero; intermediate limbs can differ for negative values, but field
    elements and every output are unchanged.
  - `_core_salsa20` and `_core_hsalsa20` built `Int32List.fromList` from a
    `List<int>` literal of the key, nonce and constant words. On
    compressed-pointer builds (Android arm64) a word >= 2^30 was boxed, so a
    branch and a heap allocation depended on key bits. The words are now
    stored straight into `Int32List(16)`.
  - Outputs are byte-identical to 0.6.0+calidalab.1 (X25519, Ed25519 with
    seed keys and with the largest clamped scalar, XSalsa20-Poly1305;
    240,000 outputs on the VM and 10,000 under dart2js).
- `crypto_verify_64` compared only its first 32 bytes (`_vn(..., 32)`); it
  compares all 64 now. Nothing in pinenacl calls it. Regression test:
  `test/verify64_test.dart` (fails on calidalab.1 at byte 32).

## v0.6.0+calidalab.1 (fork: kennss/pinenacl-dart)
- Fix Ed25519 signing for large secret scalars: `_modL` stored
  `16 * x[i] * L[k]` (up to about 2^31.2) into an `Int32List` before the carry
  was taken from it, so the value wrapped to 32 bits and the signature's S was
  wrong (the signature then failed verification). TweetNaCl keeps that array
  as i64. The sum is now computed in a local int and only the normalised
  remainder is stored; the carry uses an exact floor division instead of `>>`
  so the fix also holds under dart2js. Signatures that were correct before are
  byte-identical. Regression test: `test/modl_overflow_test.dart`.
- Not published to pub.dev; the pub.dev publish workflow is removed in this fork.

## v0.6.0
- Updated for the 3.x SDK version.
- Updated CI

## v0.5.1
Increased ByteList's max length to 1MB

## v0.5.0
API Break changes see details below:
- Renamed HexCoder to Base16Encoder to align with Base32, Bech32 implementations
- Rename Bech32Coder to Bech32Encoder for similar reasons above.
- Added decodeNoHrpCheck static fucntion to Bech32Encoder for being able to decode and alreay encoded bech32 string.
- Made internal Bech32 classes private.
- Removed unnecessary fromList constructors, as ByteList based default constructors require Iterable
- Added 
  - ByteList.withConstraint: Create a ByteList wit min, max length set to constraint specified
  - ByteList.decodeWithConstraint: Same as above but from (base16, bech32 etc) encoded strings.
  - ByteList.withConstraintRange: Create a ByteList within the min, max length range i.e., 
    the created ByteList mist be in the range.
  - ByteList.decodeWithConstraintRange: Same as above but from (base16, bech32 etc) encoded strings.
- Refactored the code based on these above changes.
## v0.4.2
Added bytes length for decoding ByteList

## v0.4.1
Updated CHANGELOG
Updated README.md
Switched to lint

## v0.4.0
Bumped to v0.4.0 due to the v0.3.5's API breaks

## v0.3.5
Fixing LateInitializationError: Field 'prefixLength' has not been initialized - take 2 (#18).

## v0.3.4
Fixing SigningKey decode issue (#17).

## v0.3.3
Remove unnecessry 0xff masks.

## v0.3.2
Fixed #15 that caused the ciphertext differ from messages bigger than 16KB

## v0.3.0

Breaking Changes

## [v0.2.1](https://github.com/ilap/pinenacl-dart/tree/v0.2.1) (2021-05-23)

## [v0.2.0](https://github.com/ilap/pinenacl-dart/tree/v0.2.0) (2021-03-06)

## [v0.2.0-nullsafety.8](https://github.com/ilap/pinenacl-dart/tree/v0.2.0-nullsafety.8) (2021-01-20)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.2.0-nullsafety.7...v0.2.0-nullsafety.8)

## [v0.2.0-nullsafety.7](https://github.com/ilap/pinenacl-dart/tree/v0.2.0-nullsafety.7) (2021-01-19)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.2.0-nullsafety.6...v0.2.0-nullsafety.7)

## [v0.2.0-nullsafety.6](https://github.com/ilap/pinenacl-dart/tree/v0.2.0-nullsafety.6) (2021-01-17)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.2.0-nullsafety.5...v0.2.0-nullsafety.6)

# Changelog

## [v0.2.0-nullsafety.5](https://github.com/ilap/pinenacl-dart/tree/v0.2.0-nullsafety.5) (2021-01-15)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.2.0-nullsafety.4...v0.2.0-nullsafety.5)

# Changelog

## [v0.2.0-nullsafety.4](https://github.com/ilap/pinenacl-dart/tree/v0.2.0-nullsafety.4) (2021-01-13)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.2.0-nullsafety.3...v0.2.0-nullsafety.4)

# Changelog

## [v0.2.0-nullsafety.3](https://github.com/ilap/pinenacl-dart/tree/v0.2.0-nullsafety.3) (2021-01-11)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.2.0-nullsafety.2...v0.2.0-nullsafety.3)

# Changelog

## [v0.2.0-nullsafety.2](https://github.com/ilap/pinenacl-dart/tree/v0.2.0-nullsafety.2) (2021-01-10)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.2.0-nullsafety.1...v0.2.0-nullsafety.2)

# Changelog

## [v0.2.0-nullsafety.1](https://github.com/ilap/pinenacl-dart/tree/v0.2.0-nullsafety.1) (2020-12-21)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.2.0-nullsafety.0...v0.2.0-nullsafety.1)

**Merged pull requests:**

- Pre-release for the null safety migration of this package. [\#7](https://github.com/ilap/pinenacl-dart/pull/7) ([ilap](https://github.com/ilap))

# Changelog

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.2.0-nullsafety.0...HEAD)

**Merged pull requests:**

- Pre-release for the null safety migration of this package. [\#7](https://github.com/ilap/pinenacl-dart/pull/7) ([ilap](https://github.com/ilap))

## [v0.2.0-nullsafety.0](https://github.com/ilap/pinenacl-dart/tree/v0.2.0-nullsafety.0) (2020-11-20)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.1.5...v0.2.0-nullsafety.0)

- Pre-release for the null safety migration of this package.
- Reformatted CHANGELOG.md
- Added `in-house` HexCoder class
- Refactored, cleaned the code for preparing `null-safety`
- Removed `hex`, `bech32` and `convert` package dependencies
- Added analyzer strong-mode's `implicit-casts: false` and `implicit-dynamic: false`


## [v0.1.5](https://github.com/ilap/pinenacl-dart/tree/v0.1.5) (2020-11-20)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.1.4...v0.1.5)

- Reverted SHA-256 changes back as it behaved differently on JIT and AOT
  i.e. failed test for `pub run test` but not for `pub run tests/all*dart`
- Fixed imports

## [v0.1.4](https://github.com/ilap/pinenacl-dart/tree/v0.1.4) (2020-11-20)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.1.3...v0.1.4)

- Removed fixnum dependency from poly1305
- Code cleanup and removing fixnum dependencies from some modules.
- Bumped version to 0.1.4

**Closed issues:**

- Will this project be supported and maintained going forward? [\#5](https://github.com/ilap/pinenacl-dart/issues/5)
- Support for HKDF \(RFC 5869\) [\#4](https://github.com/ilap/pinenacl-dart/issues/4)
- Second constructor for EncryptedMessage [\#3](https://github.com/ilap/pinenacl-dart/issues/3)

## [v0.1.3](https://github.com/ilap/pinenacl-dart/tree/v0.1.3) (2019-10-03)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.1.2...v0.1.3)

- Added constructor for `EncryptedMessage` class, see ilap/pinenacl-dart#3


## [v0.1.2](https://github.com/ilap/pinenacl-dart/tree/v0.1.2) (2019-10-01)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.1.1...v0.1.2)

- Complete refactor of the API and the base classes.
- Added API class diagrams.
- Swapped `Bech32` back to the latest and working pub package.
- Refactored the `decode` factories.

### v0.1.2-dev.4

- Refactored `SuffixByteList` class to `Suffix` mixin.
- Updated README.md (added HMAC, SHA-256)
- Refactored the `Encoding` classes.
- Swapped `Bech32` to the github version, as pub package does not have custom length for messages.

### v0.1.2-dev.3

- Added SHA-256.
- Added SHA-256 unit tests with the official testvectors.
- Fixed some typos.
- Added crypto_scalar_base for Ed25519Bip32 compatibility
- Added Encoding classes.
- Renamed `ed25519_vectors.json` (RFC8032's EdDSA) to `eddsa_ed25519_vectors.json`.

### v0.1.2-dev.2

- Added TweetNaclExt (Extension) class, that implements the HMAC-SHA-512's based `crypto_auth` 
and `crypto_auth_verify` functions of the `NaCl` library (does not exists in TweetNaCl).
- Added HMAC-SHA-512.
- Added HMAC-SHA-512 unit tests.
- Added some `TweetNaCl`'s tests.
- Cleaned some code.
- Fixed exports.
- Renamed _EncryptionMessage class to SuffixByteList.
- Fixed `ByteList`'s constructor

### v0.1.2-dev.1

- Added Class diagrams.
- Added ByteList's immutability tests.

## [v0.1.1](https://github.com/ilap/pinenacl-dart/tree/v0.1.1) (2019-09-08)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/v0.1.0...v0.1.1)

- Refactored the library for using a simplified API.
- Refactored `AsymmetricKey` and `AsymmetricPrivateKey` classes.
- Refactored `ByteList` to be `unmodofiable`
- Refactored `EncrytpionMessage` based classes e.g. `EncryptedMessage`, `SealedMessage` and `SignedMessage`.
- Refactored `SigningKey` and `VerifyKey` by adding `Sign` and `Verify` interfaces.
- Bumped version to 0.1.1

### v0.1.1-dev.2

- Refactored the `EncryptionMessage` classes

### v0.1.1-dev.1

- Added the `Curve25519`'s official `DH (Diffie-Hellman)` test vector.
- Added the `Wycheproof`'s X25519 test vectors.


## [v0.1.0](https://github.com/ilap/pinenacl-dart/tree/v0.1.0) (2019-09-07)

[Full Changelog](https://github.com/ilap/pinenacl-dart/compare/dec86ad613679b046dac1044db4744024efba6b9...v0.1.0)

- Added the `byte-length` official SHA-512 test vectors.
- Added `hashing` example
- Allowed `personalisation` paramater to be less then 16 bytes long by zero-padding to 16 bytes.

### v0.1.0-dev.1

- The initial `draft` version.
