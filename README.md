# Encrypted Chat Application

A Python client and server for a shared-password group chat, built by Malaika Asif during the Syntecxhub cybersecurity internship.

## Run a local session

1. Install the dependency with `python -m pip install -r requirements.txt`.
2. Start `python server.py` and accept the loopback address for a local session.
3. In a second terminal, run `python client.py` and enter the same connection details and chat password. Open another client to try a group conversation.

## How messages are handled

[crypto_utils.py](crypto_utils.py) derives an AES key using PBKDF2 and encrypts message bodies with AES-CBC and a fresh IV. The server decrypts messages and writes readable history under `chat_logs/`. The encryption format does not authenticate ciphertext. Use fictional messages when demonstrating the project.
