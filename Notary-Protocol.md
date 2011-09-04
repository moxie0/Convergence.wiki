Notary servers run on 3 ports, by default this is 80, 443 and 4242.

80 is just a standard HTTP proxy used for the anonymous notary proxy.

443 and 4242 are the actual RESTful notary interface, running HTTPS.
API is as follows:
POST to `/target/<host to validate>+<port>`
with the following in post data
`fingerprint=<SHA1 hash fingerprint of cert for that host>`