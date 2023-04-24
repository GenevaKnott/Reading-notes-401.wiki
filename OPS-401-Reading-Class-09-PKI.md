## Readings: Public Key Infrastructure (PKI)

[Public Key Infrastructure](https://www.ssh.com/academy/pki)


### Public Key Infrastructure (PKI) is a technology for authenticating users and devices in the digital world. 

1. Name the three main components which make up PKI.

    **Certificate Authority (CA):** responsible for issuing and managing digital certificates. Digital certificates contain a public key and other information, and they are used to verify the authenticity of parties in a communication. CAs act as trusted entities that validate the identity of individuals, organizations, or devices, and issue certificates to them.

    **Public and Private Key Pair:** PKI uses asymmetric cryptography, which involves a pair of keys - a public key and a private key. The public key is used to encrypt data, while the private key is used to decrypt it. The public key can be freely shared, while the private key must be kept secret and used only by the owner.

    **Registration Authority (RA):** The RA is responsible for verifying the identity of individuals or organizations before issuing digital certificates. RAs act as intermediaries between the end-users and the CA, ensuring that the information provided during the certificate request process is accurate and authentic.

2. How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.

    PKI, or Public Key Infrastructure, protects the communication between your web browser and a web server, like a locked box and a key for a secret message. Your browser uses a public key from the web server to encrypt data, which can only be decrypted by the web server's private key. This ensures that your information remains secure during transmission, like passwords or credit card details.

3. What is the main weakness of the PKI architecture?

    The main weakness of public PKI is that any certificate authority can sign a certificate for any person or computer. This means you may not always be able to trust the key if someone vouches for someone they dont have business to authorize. 

### I Watched this Video:

[PKI](https://www.youtube.com/watch?v=3yuad7_bszE)