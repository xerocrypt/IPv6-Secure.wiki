Not used for encrypting messages - for that we use a session key and a symmetric algorithm. We'll use the public key encryption to communicate the session key. Our three remaining options are _PyCrypto_, _ncrypt_ and _Python-RSA_.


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