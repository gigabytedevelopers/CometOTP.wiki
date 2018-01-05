## Encrypted data files

The data files are encrypted with a symmetric key (AES) `K1` and a random `IV`.

There are two options for generating `K1`:
1. Randomly generated and wrapped with a second asymmetric (RSA) key `K2`. The key `K2` is securely stored in the Android KeyStore and with that can be backed by hardware cryptography (if the device and ROM support it).
2. Generated from a user-defined password using [PBKDF2](http://en.wikipedia.org/wiki/PBKDF2)

The `IV` is newly generated every time the database is written to the storage and is prepended to it.

## Generation of `K2` from a password

1. Use [PBKDF2](http://en.wikipedia.org/wiki/PBKDF2) to generate a temporary key `Ktmp` from `PW` and `S`
2. Split `Ktmp` into two single keys `K1` and `K3` (converted to a byte array and split in half)
3. Use `K1` to encrypt the database
4. Store `K3` and `S` in the preferences

## Validation of the password

1. Use [PBKDF2](http://en.wikipedia.org/wiki/PBKDF2) to generate a temporary key `Ktmp` from the entered password and the stored salt `S`
2. Split `Ktmp` into two single keys `K1` and `K3` (see above)
3. Compare `K3` to the stored value
4. If it matches use `K1` to decrypt the database

**Never store `K2'` directly!**

# TODO (target v0.4.0)

- [ ] Heavy testing
- [ ] Allow the user the change the password when password-based encryption is enabled