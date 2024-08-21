* https://api.intra.42.fr/apidoc/guides/web_application_flow
* https://auth0.com/intro-to-iam/what-is-oauth-2#how-does-oauth-20-work
* https://auth0.com/docs/authenticate/protocols/oauth

# create a url with a random code

the url contains:
## client_id of 42 API 
* can be seen in the intra / API app we created
* setup as environment variable

## redirect uri
* can be seen in the intra / API app we created
* hardcoded as 'https://localhost:8000/callback'

## scope
* can be seen in the intra / API app we created
* hardcoded as 'public' since we do not need any other authorisation **_because we do not buy CS :-(_**

## state: a random string different for each oauth2 workflow
* is generated in backend

## response type:

OAuth 2.0 defines four flows to get an access token. These flows are called grant types. [Deciding which one is suited for your case](https://auth0.com/docs/get-started/authentication-and-authorization-flow/which-oauth-2-0-flow-should-i-use) depends mostly on your application type

### code: For the Authorization Code grant

used by Web Apps executing on a server. This is also used by mobile apps, using the Proof Key for Code 
https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow

### token: For Implicit Flow with Form Post

used by JavaScript-centric apps (Single-Page Applications) executing on the user's browser.
not recomended

### xxx: Resource Owner Password Flow

used by highly-trusted apps.

### xxx: Client Credentials Flow

used for machine-to-machine communication.