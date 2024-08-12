# Testing with Hoppscotsch
## Install/setup
1) install the browser extension - https://docs.hoppscotch.io/documentation/features/interceptor#browser-extension
2) for the moment we should browse https://localhost:8000 and accept the risks so that the connection is possible
## Using variables in requests
1) Contrary to Postman using placeholders like '<<$randomUserName>>' is not possible - we need to write a pre-request script (https://docs.hoppscotch.io/documentation/getting-started/rest/pre-request-scripts) 
2) Sometimes it is necessary to refresh the website so that the environment variables from the environment Transcendence are recognized. Variables should be called with '<<variable_name>>' without $ athe beginning (this is for global variables, not the environment variables).
# zwei

# drei
