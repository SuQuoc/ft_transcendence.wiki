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

## scope: public (setup when we created the ft_transcendence app in the intra)
* can be seen in the intra / API app we created
* hardcoded as 'public' since we do not need any other authorisation **_because we do not buy CS :-(_**

## state: a random string different for each oauth2 workflow
* is generated in backend

## response type:
can have different values depending on the grant type we want 42 to use
* code:  means we want to receive an authorisation code which has a short lifetime 
[to be finished]
