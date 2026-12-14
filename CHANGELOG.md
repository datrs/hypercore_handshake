# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- next-header -->

## [Unreleased] - ReleaseDate

### Added

### Changed

### Fixed

### Removed



## [0.8.0] - 2026-12-14

### Added

### Changed

- Bump `ed25519-dalek` to 3, `curve25519-dalek` to 5, `blake2` to 0.11, `sha2` to 0.11 and `rand` to 0.10. `rand_core` 0.6 is now a direct dependency, only for `crypto_secretstream`'s `PushStream::init`.

### Fixed

### Removed



## [0.7.0] - 2026-12-06

### Added

* `SecStream::new_initiator_ik_with_keypair` and `Cipher::new_dht_init_from_private`: an IK
  initiator with the caller's static keypair, so the responder learns the initiator's identity
  from the handshake (hyperdht's `connect` with a keypair). `new_initiator_ik` still generates
  its key.
* Breaking: `Error::Io { operation, source }`. Send, flush, close and receive failures wrap the
  original IO error with the operation that failed and keep its kind, so callers can tell a
  remote close from a timeout. They used to become `ErrorKind::Other` with a placeholder
  message.

### Changed

* `Cipher`'s stream ends (`None`) once the other side closes the connection and everything it
  sent has been handed out, instead of staying pending forever.
* Breaking: `Error::NoIoSetError` and `Error::StdIoError` are renamed to `Error::NoIoSet` and
  `Error::StdIo`.
* Breaking: `Error` is `#[non_exhaustive]`; a `match` on it outside this crate needs a `_` arm.
  Adding a variant is no longer a breaking change.
* IO and state errors are returned instead of panicking. Any read error is queued in place of
  the next message and reaches the caller from `poll_next` or `poll_flush`; it used to hit a
  `todo!()` (killing the replication task when UDX timed out a stream), or, for
  `UnexpectedEof` and `ConnectionReset`, return `Pending` without a waker and hang. Starting a
  handshake in the wrong state returns an `InvalidInput` error.
* Clippy now lints the public API too (`avoid-breaking-exported-api = false` in `.clippy.toml`).

### Fixed

* `poll_flush` no longer spins while plaintext waits on an incomplete handshake.

### Removed



## [0.6.0] - 2026-02-18

### Added

### Changed

### Removed



## [0.5.0] - 2026-02-10

### Added

* Add `Cipher.handshake_hash`.
* Integration tests with JavaScripts `@hyperswarm/secret-stream`

### Changed

* Made some `Debug` impl's less verbose.

### Removed



## [0.4.0] - 2026-01-31

### Added

* Add `Cipher::get_remote_static` and `SecStream::get_remote_static` to retrieve the remote peer's static public key.

### Changed

### Removed



## [0.3.0] - 2026-01-15

This release is for helping implement HyperDHT server.

### Added

* Add `Cipher::queue_msg`. Needed for HyperDHT
* Add `SecStream::new_responder_with_prologue`. Needed because HyperDHT responder is created with prologue.

### Changed

* Don't add errors to encrypted_rx when they come in. We were getting some errors from udx that would happen for each `poll`, forever.

### Removed



## [0.2.0] - 2025-12-29

### Added

* Add `Cipher`, `CipherIo`, and `CipherEvent`

### Changed

### Removed

<!-- next-url -->
[Unreleased]: https://github.com/cowlicks/hypercore_handshake/compare/v0.8.0...HEAD
[0.8.0]: https://github.com/cowlicks/hypercore_handshake/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/cowlicks/hypercore_handshake/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/cowlicks/hypercore_handshake/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/cowlicks/hypercore_handshake/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/cowlicks/hypercore_handshake/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/cowlicks/hypercore_handshake/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/cowlicks/hypercore_handshake/compare/v0.1.0...v0.2.0
