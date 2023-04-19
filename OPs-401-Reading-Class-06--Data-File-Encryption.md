### Readings: Data file encryption

Data file encryption is crucial for protecting sensitive information, ensuring compliance with regulations, verifying data integrity, mitigating risks, and facilitating secure data sharing.

[Applying The CIA Triad To Your Enterprise File Transfer](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)

[https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)

1. You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?

    To preserve the CIA triad (Confidentiality, Integrity, and Availability) for the company's file server, implement strong access controls, encryption for data at rest and in transit, regular backups, file integrity checking, and redundant hardware for high availability. Also, review and update security policies, conduct employee training, and stay informed about potential risks.

2. Explain how hashing verifies data integrity using non-technical terms.

   Hashing creates a unique "fingerprint" for data. When the data is hashed again, the hash value should match the original value. If they match, the data is intact. If they don't, it has been tampered with. Hashing is used to verify data integrity in various applications. 


3. How is hashing and encryption different?

    Hashing is a one-way process that takes input data and generates a fixed-length string of characters, known as a hash value or hash code. The hash value is unique to the input data, which means that even a small change in the input data will result in a completely different hash value. Hashing is primarily used for data integrity checking, where the hash value of a piece of data is compared with the original hash value to verify if the data has been altered or tampered with. However, hashing is not reversible, meaning that the original data cannot be retrieved from the hash value.

    Encryption is a process of converting data into a secret code or cipher, so that it can only be accessed by authorized parties who have the decryption key. Encryption is a two-way process, where data is transformed into an unreadable format (cipher text) using an encryption algorithm and a secret key, and then can be decrypted back into its original form (plain text) using the corresponding decryption key. Encryption is used to protect the confidentiality of data, ensuring that only authorized parties can access and understand the information.

### Things I Want to know more about: 