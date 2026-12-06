# hypercore_handshake

# ⚠️  WARNING 🚧 API unstable ⚒️  and still in development 👷

[![crates.io](https://img.shields.io/crates/v/hypercore_handshake.svg)](https://crates.io/crates/hypercore_handshake)
[![docs.rs](https://docs.rs/hypercore_handshake/badge.svg)](https://docs.rs/hypercore_handshake)

Encrypted connections between Hypercore peers: a Noise handshake (IK or XX) followed by
libsodium secretstream encryption. Wire-compatible with JavaScript's
[`@hyperswarm/secret-stream`](https://github.com/holepunchto/hyperswarm-secret-stream).

## Usage

[`Cipher`](https://docs.rs/hypercore_handshake/latest/hypercore_handshake/struct.Cipher.html)
runs the handshake and then encrypts and decrypts messages. Use it either way:

- **With IO:** give it a transport (a `Stream` + `Sink` of byte messages) and use it as a
  `Stream` of events and a `Sink` of plaintext.
- **Sans-IO:** create it without IO and drive it yourself with `receive_next`,
  `get_next_sendable_message`, `next_decrypted_message` and `queue_msg`.

`hypercore-protocol` and `hyperdht` build on it.

## Testing

`cargo test` also runs integration tests against the JavaScript implementation. They need
Node.js and `yarn`; JavaScript dependencies are installed on the first run.

## License

MIT OR Apache-2.0
