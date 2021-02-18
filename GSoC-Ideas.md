Below is a list of ideas for [Google Summer of Code 2021](https://summerofcode.withgoogle.com/) projects for students to potentially work on

# Implement a cryptographic algorithm in Rust

Our project is organized into several families of cryptographic algorithms, and for each of those algorithm families, we maintain a list of algorithms in that family which are presently unimplemented. Students who are interesting in learning about particular families of cryptographic algorithms can pick the one they're interested in most, look at the list of unimplemented algorithms for that family, and select a particular one to work on.

Significant prior background knowledge in Rust and cryptography is *not* a prerequisite. We will be happy to teach you about cryptography and provide resources to learn more, and are also happy to mentor newcomers to the Rust language.

The deliverable for this project will be a brand new Rust cryptography "crate" (i.e. library), written from scratch in pure Rust.

Below is the list of algorithm families students can select from:

- [Authenticated Encryption with Associated Data](https://github.com/RustCrypto/AEADs/issues/1)
- [Block Ciphers](https://github.com/RustCrypto/block-ciphers/issues/1)
- [Digital Signatures](https://github.com/RustCrypto/signatures/issues/8)
- [Elliptic Curves](https://github.com/RustCrypto/elliptic-curves/issues/114)
- [Hash Functions](https://github.com/RustCrypto/hashes/issues/1)
- [Message Authentication Codes](https://github.com/RustCrypto/MACs/issues/1)
- [Password-Authenticated Key Exchanges](https://github.com/RustCrypto/PAKEs/issues/1)
- [Password Hashing Functions](https://github.com/RustCrypto/password-hashes/issues/1)
- [Sponge Functions](https://github.com/RustCrypto/sponges/issues/1)
- [Stream Ciphers](https://github.com/RustCrypto/stream-ciphers/issues/219)

# ARM optimizations

Students interested in learning more about the ARM CPU architecture who want to get "close to the metal" may be interested in doing work to add hardware acceleration to a cryptographic algorithm.

We will provide an ARM development environment to use for testing, either as a cloud instance or physical hardware.

Here are some of our open issues about adding ARM acceleration to select cryptographic algorithms:

- [Advanced Encryption Standard (AES)](https://github.com/RustCrypto/block-ciphers/issues/10)
- [POLYVAL/GHASH universal hash functions](https://github.com/RustCrypto/universal-hashes/issues/88)