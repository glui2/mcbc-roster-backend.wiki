# Okta OAuth Authentication 
The MCBC Okta application can be accessed by logging into https://dev-973680-admin.okta.com/dev/console

## Okta base URL 
Can be obtained by logging into Okta and checking the top right hand corner, where it will bbe listed as mcbc-{base}.
The base URL will then be: https://{base}.okta.com 

## retrieving app Client ID 
This app's Client ID can be found by logging into Okta, and navigating to Applications Tab > MCBC SPA App > General tab, where it can be found.

## Authorization URL 
https://{base url}/oauth2/v1/authorize?nonce=<string>
Please refer to the [Okta Authorization URL page](https://developer.okta.com/docs/guides/add-an-external-idp/azure/create-authz-url/) page to understand how this URL was formed.

## get authentication access token
Before testing an Okta API in Postman, an Okta token is required. To do this: 
* Go to Authorization tab 
* Click the orange "Get New Access Token" button 
* fill in the respective details:
** Token Name: eg. okta test token
** Grant Type: Implicit
** Callback URL: The callback URL as listed in the Okta Applications page
** Auth URL: as specified in the [Okta Authorization URL page](https://developer.okta.com/docs/guides/add-an-external-idp/azure/create-authz-url/). 
** Client ID: as obtained from above 
** Scope: open id profile
** State: any string should be fine 
** Client Authentication: Send as Basic Auth Header
* Click Request Token, and it should require you to sign into Okta and authenticate.
* Upon successful authentication it will provide you with a new access token which you can use. 




