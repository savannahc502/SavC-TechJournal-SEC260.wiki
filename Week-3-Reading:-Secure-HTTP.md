Gourley, David, and Brian Totty. HTTP: The Definitive Guide. O’Reilly, 2002. 

Notes from Chapter 14: Secure HTTP

***
# Making HTTP Safe
* HTTPS provides: server authentication, client authentication, integrity, encryption, efficiency, ubiquity, administrative scalability, adaptability, and social viability. 
  - HTTPS is the most popular form of HTTP for such reasons 
* In HTTPS, all request/response data is encrypted before being sent 
  - HTTPS does this by "providing a transport-level cryptographic security layer—using either the Secure Sockets Layer (SSL) or its successor, Transport Layer Security (TLS)—underneath HTTP" (Gourley). 
  - Both TLS and SSL are very similar and thus sometimes are used interchangeably (in a vocabulary sense) 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/f5f9829d-86a3-4777-81bd-4053cc5c2eab)

***
# Digital Cryptography 

[NET-215 Notes on Cryptography and TLS](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-15-Preview%3A-Cryptography-and-TLS)

[SEC-250 Notes on Symmetric vs. Asymmetric Keys](https://github.com/savannahc502/SavC-TechJournal-FirstYear/wiki/SEC-250_SP23#week-8-encryption-continued)

* Cryptography: art/science of encoding and decoding messages 
  - Can be used for data integrity and authentication 
* Ciphers: Algorithms for encoding
* Keys: Numeric parameters for ciphers 
* Symmetric Key vs Asymmetric Key
* Public-Keys 
* Digital Signatures 

## Ciphers 
* Cipher has a way to encode and decode a message
  - Plaintext > ciphertext > plaintext 
* Rotating the alphabet by three, for example, would be called a Caesar Cipher rot3 (rotation three). 

## Cipher Machines 
* Instead of simple cipher rotations (which are easily decipherable), machines can come up with much more complex cipher machines 

## Keyed Ciphers 
* Most cipher machines have keys (cipher parameters) that a required to encode/decode messages 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/98a64634-62ae-4abb-af5f-0c763b22ce54)
* The algorithm is the "1 + N rotation" and the key is the value of N

## Digital Ciphers 
* Now we get into the digital computation of encoding/decoding cryptography
  - "It became possible to support very large keys, so that a single cipher algorithm could yield trillions of virtual cipher algorithms, each differing by the value of the key. The longer the key, the more combinations of encodings are possible, and the harder it is to crack the code by randomly guessing keys."

***
# Symmetric-Key Cryptography 
* "Many digital cipher algorithms are called symmetric-key ciphers, because they use the same key value for encoding as they do for decoding" 
  - Both sender and receiver need the same key 
    - Examples of sy