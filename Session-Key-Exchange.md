While it's more efficient to encrypt the actual messaging between clients using symmetric encryption, it's necessary to first communicate the session key (the [Secret Address Generation Algorithm](https://xerocrypt.wordpress.com/2017/06/11/an-ipv6-secret-address-generation-algorithm/) code) for this using an asymmetric cipher. The options we have for doing this with Python are PyCrypto, ncrypt and Python-RSA.

The difference between this and other examples I've published in the past is that the RSA keys and the data to be encrypted are stored in an [SQLite3 application database](https://github.com/xerocrypt/IPv6-Secure/wiki/SQLite3-Python). Therefore, the program should provide the following operations:

* getKeysFromDB() -Get RSA keys from database
* genLocalKeys() - Generate client RSA keys
* writeKeysToDB() - Write RSA keys to database
* encryptSessionKey() - Encrypt session key
* decryptSessionKey() - Decrypt session key
* writeSessionKeyToDB() - Store session key


## PyCrypto
This is the default option, and one that I've used in the past.

`Using PyCrypto`

`Using Crypto.PublicKey`

We have two options with this import:
Crypto.PublicKey.ElGamal
Crypto.PublicKey.RSA
Both could be used for encryption and signing.

I think we should use the RSA algorithm, as it's the most widely included across the crypto libraries. This could later be substituted for something else, if needed.

Example:

`from Crypto.PublicKey import RSA`

`key = RSA.generate(2048)`

`f = open('mykey.pem','w')`

`f.write(RSA.exportKey('PEM'))`

`f.close()`

`...`

`f = open('mykey.pem','r')`

`key = RSA.importKey(f.read())`


## Key Generation
The option to generate a new key could be added later, but I think it would be essential in a finished version of the software to make it accessible.
Keys generated within the software client can be added to the application database.

What I'm attempting to do for the moment is to declare existing key files as variables, and use those to perform the encryption and decryption operations on a third variable representing a session key between two client applications.


## Python-RSA
Generating a new key pair is very straightforward if the Python-RSA module is used, which makes this module an attractive option:
import rsa
crypto = rsa.encrypt(message, bob_pub)






## Links
[PyCrypto RSA API Documentation](https://www.dlitz.net/software/pycrypto/api/current/Crypto.PublicKey.RSA-module.html)

[Python-RSA](https://stuvel.eu/python-rsa-doc/index.html)

[Python ncrypt](https://pypi.python.org/pypi/ncrypt/)