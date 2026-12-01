# CryptSki Web

CryptSki Web is the companion web app for the CryptSki Android app. It uses the same encryption format, so the two apps work together.

## Install on iPhone

1. Open https://koqtek.github.io/cryptski/ in Safari.
2. Tap the Share button.
3. Tap Add to Home Screen.

The app then opens full screen from your home screen and can run offline once it has loaded.

## Swapping keys

To start a conversation, swap keys in one of two ways:

- Scan each other's QR code, or
- Copy and paste the key text.

Then compare safety numbers on both devices. If they match, the keys you exchanged are the ones you intended. Do this in person or over a channel you trust.

## Encryption

- Key agreement: X25519 combined with ML-KEM-768 (a hybrid, so it stays secure against classical and quantum attacks)
- Message encryption: AES-256-GCM
- Signatures: Ed25519
- Key protection: Argon2id, used to derive a key from your passphrase

## Keeping your keys safe

Your keys live only in your browser. They are stored encrypted with your passphrase.

If you clear your browser data or lose the device, your keys are gone. Use "Back up my keys" regularly and keep the backup somewhere safe.
