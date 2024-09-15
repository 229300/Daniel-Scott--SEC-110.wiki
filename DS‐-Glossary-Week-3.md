**Steganography**- is a method used to hide secret messages in various types of media, including digital images, in such a way that no one apart from the sender and intended recipient even realizes there is a hidden message

Cryptography-

is the practice of transforming (“scrambling”) information so that its meaning cannot be understood by unauthorized parties

-One method is **transposition**, in which **each letter of the message is rearranged** 

-Another method is **substitution**, where **one letter is substituted for another letter**


− **Plaintext** is **unencrypted data** that is **input for encryption** or is the **output of decryption**

− **Ciphertext** is the **scrambled** and **unreadable** output of **encryption**

− **Cleartext** is **unencrypted** data that is **not intended to be encrypted**


Plaintext data is **input** into a **cryptographic algorithm** (also called a **cipher**), which **consists of procedures based on a mathematical formula** used **to encrypt and decrypt the data**


A **key** is a mathematical value **entered into the algorithm** to **produce ciphertext**
The reverse will decrypt the message



**The critical factor in cryptography is that one or more elements must be kept secret at all costs.  The key for the algorithm must always be kept secret**

-**Nonrepudiation** proves that a **user performed an action**

-**Obfuscation** is **making something obscure** or **unclear**

**Security through obscurity** is an approach in security where virtually **any system can be made secure** as long as **outsiders are unaware of it or how it functions**

3 Categories of Cryptographic Algorithms


**Hash algorithms**- creates a unique “digital fingerprint” of a set of data and is commonly called **hashing**.

**Hashing** is often used as a check to verify that the original contents of an item **have not been changed**

**Symmetric cryptographic algorithms**- use the **same key** to **encrypt** and **decrypt** data

**Reminder**- Symmetric starts with S and uses the Same key

It is also called **private key cryptography** because the key is kept **private between the sender and receiver**
 
Symmetric cryptography can provide strong encryption **if the key is kept secure between the sender and the recipient**

**Asymmetric cryptographic algorithms**- use **two** mathematically related keys known as the **public key** and the **private key**.

It is also known as **public key cryptography **

The public key is **available to everyone and is freely distributed**

The private key is **known only to the individual to whom it belongs**

**All modern OSs and web browsers rely on ECC (Elliptic Curve Cryptography)**

Cryptography can be embedded in hardware, which provides a higher degree of security

Disk Encryption-

Full-disk encryption (FDE)- **protects all data** on a **hard drive**

Volume-level encryption- **protects a** volume, which is a **section of a drive that is accessible by a user and has a file system associated with it**

Self-encrypting drives (SEDs)- drives that can **protect all data written to them**

A hardware security model (HSM)- a removable external cryptographic device that includes an onboard key generator and key storage facility.  **It performs accelerated symmetric and asymmetric encryption**

The Trusted Platform Module (TPM)- an international standard for cryptoprocessors that provides cryptographic services.  A TPM **includes a random number generator** and **full support for asymmetric encryption** and can also **generate public and private keys**.


