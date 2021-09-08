# NON-PROD OKTA APP
* Guide: https://developer.okta.com/docs/guides/sign-into-web-app/aspnet/create-okta-application/

***

## SETTINGS:
================================================

Application > Type: Web

**Sign-in Redirect URIs:**

* https://mvp.sc.localhost
* https://mvp.sc.localhost/authorization-code/callback
* https://localhost:5001
* https://localhost:5001/authorization-code/callback

**Sign-out Redirect URIs:**
 
* https://mvp.sc.localhost
* https://mvp.sc.localhost/signout/callback
* https://localhost:5001
* https://localhost:5001/signout/callback

**Initiate login URI:**

* https://mvp.sc.localhost/user/signin

================================================

**Security > API > Trusted Origins**

* https://mvp.sc.localhost (type: CORS, redirect)
* https://localhost:5001 (type: CORS, redirect)


***

## Keys:
================================================

Need following data from Okta app definition for integration:

* Client ID
* Client secret 
* Okta domain
* AuthorizationServerId (Optional if different than "default")