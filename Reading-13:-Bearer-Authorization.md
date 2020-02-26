### Bearer Tokens
* Encoded JSON objects that "bear" enough information for the server to say that any client request with a valid token must have originated from a client that has already been authenticated using Basic or OAuth
* When the server receives a Bearer Token, it can decode it and inspect the JSON object inside. It looks up the account and re-authenticates the user in a single lookup.
* In express servers, this process can be done in middleware

### JSON Web Tokens (JWT)
* JWT defines a way for securely transmitting information between parties as a JSON object.  It can be trusted because it is digitally signed.
* Signed tokens verify the integrity of the contents.  They do not secure the contents.

### When should you use JSON web tokens?
* Authorization: Once a user has logged in, each following request will include. JWT.
* Information Exchange: They ensure that the senders are who they say they are.

### JSON Web Token Structure
* JWTs consist of 3 parts:
  - Header
  - Payload
  - Signature
The structure looks like the following: ```xxxxx.yyyyy.zzzzz```
* The header:  Typically has two parts; the type of token, and the signing algorithm
```
{
  "alg": "HS256",
  "typ": "JWT"
}
``` 
* Payload:
  - Contains the claims: statements about an entity and additional data.
* Signature: Consists of taking the encoded header, the encoded payload, a secret, the algorithm specified in the header, and signing it.


