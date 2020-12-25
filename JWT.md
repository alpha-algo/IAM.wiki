Topic : JWT tokens

JWT token has 3 part
	1) Header
	2) Payload (Claim)
	3) Secret

Header and Payload is Base64URLencoded


Hashvalue is sent to user as a token .. Steps to create Hash/token	

HMACSHA256( 
    base64UrlEncode(header) + "." + 
    base64UrlEncode(payload), 
    secret
)

It’s super important to understand that this the signature does not provide confidentiality. This information is publicly visible. The signature guarantees that the token hasn’t been tampered with, but it doesn’t hide the data (a small child can decode Base64 on their uncle’s iPhone 4). A JWT must be encrypted if you want to send sensitive information.
It is generally accepted practice to store a user identifier in the form of a sub-claim. When a JWT is signed, it’s referred to as a JWS. When it’s encrypted, it’s referred to as a JWE.

From <https://developer.okta.com/blog/2018/10/16/token-auth-for-java> 






Cryptography Vs Encryption 
https://www.educba.com/cryptography-vs-encryption/

Cryptography is achieved thorough encryption. 
There are 2 types of encryption 
	1) Symmetric (shared key, single key for encryption and Decryption) 
	2) asymmetric ( public key to encrypt and private key to decrypt )
