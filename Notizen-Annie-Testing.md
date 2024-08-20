# Testing with Hoppscotsch

## Install/setup
1) install the browser extension - https://docs.hoppscotch.io/documentation/features/interceptor#browser-extension
2) for the moment we should browse https://localhost:8000 and accept the risks so that the connection is possible

## Using variables in requests
1) Contrary to Postman using placeholders like '<<$randomUserName>>' is not possible - we need to write a pre-request script (https://docs.hoppscotch.io/documentation/getting-started/rest/pre-request-scripts) 
2) Sometimes it is necessary to refresh the website so that the environment variables from the environment Transcendence are recognized. Variables should be called with '<<variable_name>>' without $ athe beginning (this is for global variables, not the environment variables).

## Testing one complete collection
1) To avoid errors because of missing TLS Certificate for our website we should set the following variable (we should only do it in dev environments): export NODE_TLS_REJECT_UNAUTHOIZED=0
2) We can download the current version of the collections and the environment from Hoppscotsch Website
3) A whole collection can only be tested in the CLI wtith: hopp test -e envfile.json collectionfile.json

As an alternative we can run the complete collection with a generated command line after having setup a token.

# Testing with VS Code extension "REST Client"

When Hoppscotch is not working or to make quick tests we can use the "REST Client" extension from VS Code (file examples under tests/rest_api_extension_tests)

It is important to change the vscode extension setting 'rest-client.rememberCookiesForSubsequentRequest' to 'false' to avoid sending request with cookies and JWT that we created previously.

# Testing with Django

[to be continued]

# Testing with Playwright

[to be continued]