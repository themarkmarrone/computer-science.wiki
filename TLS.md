# TLS (Transport Layer Security)

Former SSL protocol. Is a result of standardizing the proprietary SSL protocol by IETF.

Provides:

- ***Encryption***:
A mechanism to obfuscate what is sent from one host to another.
- ***Authentication***:
A mechanism to verify the validity of provided identification material.
- ***Integrity***:
A mechanism to detect message tampering and forgery.

<img src="https://user-images.githubusercontent.com/18613713/247194553-180e0f40-8d69-4180-a6c5-cdcde52f0e59.svg" alt="tls-handshake" width="600">

- The handshake begins when a client connects to a TLS-enabled server requesting a secure connection, and the client presents a list of supported cypher suites (cyphers and hash functions).
- From this list, the server picks a cypher and hash function that also supports and notifies the client of the decision.
- The server usually then provides identification in the form of a digital certificate. The certificate contains the server name, the trusted certificate authority (CA) that vouches for the authenticity of the certificate, and the server's public encryption key.
- The client confirms the validity of the certificate before proceeding.
- To generate the session keys used for the secure connection, the client either:
  - encrypts a random number (PreMasterSecret) with the server's public key and sends the result to the server (which only the server should be able to decrypt with its private key); both parties then use the random number to generate a unique session key for subsequent encryption and decryption of data during the session
  - uses Diffie–Hellman key exchange to securely generate a random and unique session key for encryption and decryption that has the additional property of the forward secrecy: if the server's private key is disclosed in the future, it cannot be used to decrypt the current session, even if the session is intercepted and recorded by a third party.

## _Links_
- [TLS](https://hpbn.co/transport-layer-security-tls/)