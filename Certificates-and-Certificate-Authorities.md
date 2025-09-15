Digital certificates provide:

confidentiality, contains the public key used for encryption

authentication, signed by trusted certificate authority 

certificates contain the public key plus other public information about a server or user

certificates must have a corresponding private key that only the server or user should have

How CA's work with TLS
1. CA has a private/public key pair
2. Client (alice) has a copy of the CA public key in trusted CA list
3. Server (bob) has it's certificate signed by the CA's private key
4. Client knows that the server certificate is valid by checking the signature with CA public key

Certificate Revocation - How do you know if a certificate has been compromised, should it still be trusted?

2 Common methods

1. Certificate revocation list (CRL): the certificate authority publishes a list with the certificates it has revoked
> * Clients check that website to verify that the cert is still valid
> * Must parse the full list to see if revoked

2. Online Certificate Status Protocol (OCSP)
> * Clients poll a web service for the specific certificate
> * More efficient

3. In the real world, Certificate revocation checking can be difficult
> * CRL lists are long files and hard to keep synced, lots of traffic, OCSP services by CA's can be unreliable

OCSP Stapling is the compromise approach and gaining popularity
> * Web server checks its own status with OCSP
> * And then sends certificate to the client
> * OCSP response is signed by the CA and the client then trusts it