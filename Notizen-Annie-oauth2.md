* https://api.intra.42.fr/apidoc/guides/web_application_flow
* https://auth0.com/intro-to-iam/what-is-oauth-2#how-does-oauth-20-work
* https://auth0.com/docs/authenticate/protocols/oauth

# 1. Authorisation grants

RFC 6749 defines 4 types of grants used by the client to obtain an access token as well as an extensibility mechanism for defining additional types (not seen in the 42 API documentation).
Since we are building a single page application we will use the Authorization Code grant type with PKCE

### 1. 1. Authorisation Code (for apps running on a web server)

[diagram](https://images.ctfassets.net/cdy7uua7fh8z/7mWk9No612EefC8uBidCqr/821eb60b0aa953b0d8e4afe897228844/Auth-code-flow-diagram.png)

concerns: authorization code is visible in the browser

### 1. 2. Implicit (for clients without a secret, but now they should use the Authorization Code grant with PKCE)

[diagram](https://images.ctfassets.net/cdy7uua7fh8z/6m0uE4E7Hpzbdhyh9dEuYK/e36c910ff47a7540bf27e23c02822624/auth-sequence-implicit-form-post.png)

### 1. 3. Ressource Owner Credentials (only for first-party apps)

[diagram](https://images.ctfassets.net/cdy7uua7fh8z/4EeYNcnVX1RFcTy5z4lP4v/c3e4d22e6f8bf558caf07338a7388097/ROP_Grant.png)

### 1. 4. Client Credentials (for application access without a user present)

[diagram](https://images.ctfassets.net/cdy7uua7fh8z/4Ph562CAccmCUkKNXuEIlQ/47581872e40e87b2cca95aecf7f42c5b/diagram.pn)

# 2. the PKCE-enhanced Authorisation Code Flow

OAuth 2.0 public clients utilizing the Authorization Code Grant are susceptible to the authorization code interception attack.
The RFC7636 describes the attack as well as a technique to mitigate against the threat through the use of PKCE 

![PKCE-enhanced-authorisation-code-flow](https://images.ctfassets.net/cdy7uua7fh8z/3pstjSYx3YNSiJQnwKZvm5/33c941faf2e0c434a9ab1f0f3a06e13a/auth-sequence-auth-code-pkce.png)

## 1. create a url with a random code

the url contains:
### 2. 1. client_id of 42 API 
* can be seen in the intra / API app we created
* setup as environment variable

### 2. 2. redirect uri
* can be seen in the intra / API app we created
* hardcoded as 'https://localhost:8000/callback'

### 2. 3. scope
* can be seen in the intra / API app we created
* hardcoded as 'public' since we do not need any other authorisation

### 2. 4. state: a random string different for each oauth2 workflow
* is generated in backend

### 2. 5. response type:
according to RFC 6749 Section 3.1.1, it can have either the value 
- "code" for Authorization Code Grant
- "token" for Implicit Grant 
- some other key for registred extensions which is not used by the 42 api)


## 4. Same Origin Policy

We use Cross Origin Ressource Sharinge (CORS) for the intra