# Encrypted Chat Application

> A Python client/server prototype for shared-password encrypted group communication.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Cryptography](https://img.shields.io/badge/Cryptography-AES--256--CBC-7254B3)

## Overview

An educational chat system that combines symmetric cryptography with client/server communication. Several clients can connect to the same local server and exchange messages using a shared password-derived key.

### Design

`Client A → AES-CBC ciphertext → TCP server → Client B`

- PBKDF2-HMAC-SHA256 derives a key from a shared password and salt.
- A random IV is generated for each message; PKCS#7 padding is applied before AES-CBC encryption.
- The server broadcasts ciphertext, handles joins/leaves, and maintains readable local history.

## Run locally

```bash
python -m pip install -r requirements.txt
python server.py
```

Open other terminals and run `python client.py`. Keep the server on loopback (`127.0.0.1`), use the same fictional demonstration passphrase for the clients, and choose distinct usernames. Type `/quit` to disconnect.

## Project files

| File | Purpose |
| --- | --- |
| [crypto_utils.py](crypto_utils.py) | Key derivation and encryption/decryption |
| [server.py](server.py) | TCP server, client handling and broadcast |
| [client.py](client.py) | Chat client and terminal interaction |
| [test_chat.py](test_chat.py) | Original manual test instructions |

## Verification

AES encryption/decryption round-trip, random IV behavior and two-client loopback message delivery passed using Python 3.12 and cryptography 50.0.0. No external network was contacted.

## Security boundaries

This is a learning prototype, not a secure messaging service. CBC ciphertext is **not authenticated**, the server can read and log messages, and the protocol does not provide robust TCP message framing. Never send real secrets or treat it as end-to-end encryption. Production messaging would require authenticated encryption, authenticated identity and a reviewed protocol.

**Developed by Malaika Asif** · Syntecxhub cybersecurity internship.
