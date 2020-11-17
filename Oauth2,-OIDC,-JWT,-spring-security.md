Authentication answers the question - "Who you are?", whereas authorisation is about - "What you can do?".  

**token**  
by reference token -> need to be authenticated with LDAP kind of system. services which are using need to make an additional call.  
by value token -> token itself has the details/state information, so no need to make an additional call but as it has details it's risk as well if exposed as it has details in it but it can be secured using public key encryption with the provider or through the use of opaque tokens.

**standard token formats:**  
kerberos (used in 90's)  
SAML (used in early 2000's)  
JSON Web Token (used now)   
split into 3 parts.  
Header - algorithm used to sign with JSON web algorithm.  
Body - JWT doesn't mandate what fields to be included in body but there are some standards which is good to use.  
Signature - JSON Web signature, which uses the algorithm defined in the header. It's basically the signature of the header and payload.  

**Oauth2**  
open standard used to protect a resource known as the protected resource.  
OAuth 2.0 is a security standard where you give one application permission to access your data in another application. The steps to grant permission, or consent, are often referred to as authorization or even delegated authorization. You authorize one application to access your data, or use features in another application on your behalf, without giving them your password.  
OAuth is a delegated authorization framework for REST/APIs. It enables apps to obtain limited access (scopes) to a user’s data without giving away a user’s password. It decouples authentication from authorization and supports multiple use cases addressing different device capabilities. It supports server-to-server apps, browser-based apps, mobile/native apps, and consoles/TVs.

**Terminologies**  
Resource owner -  You! You are the owner of your identity, your data, and any actions that can be performed with your accounts.  
Client - application that wants to access data/protected resource/perform actions on behalf of the Resource Owner.
Authorization Server: The application that knows the Resource Owner, where the Resource Owner already has an account.  
Resource server - entity capable of authorising access to a protected resource.  
Token - by reference token/by value token.  
Scope: These are the granular permissions the Client wants, such as access to data or to perform actions.  

**Oauth2 flows/grant types**  
1. Implicit flow (2 Legged OAuth)  
The reason it’s called the implicit flow is because all the communication is happening through the browser. There is no backend server redeeming the authorization grant for an access token. An SPA is a good example of this flow’s use case.  
Implicit flow is optimized for browser-only public clients. An access token is returned directly from the authorization request (front channel only). It typically does not support refresh tokens. It assumes the Resource Owner and Public Client are on the same device. Since everything happens on the browser, it’s the most vulnerable to security threats.  
2. Explicit/Authorisation code flow/grant (3 Legged OAuth)  
ex: single sign-on like using google or facebook. client id, redirect URI -> once user sign's in, SCOPE is presented -> user to grant permission ->  Auth server sends authorization code grant to client -> client back-end/API to send authorization code grant, client id, client secret -> access token, refresh token -> access token -> contacts, etc as defined in scope  
3. Client Credentials flow (server to server communication)  
In this scenario, the client application is a confidential client that’s acting on its own, not on behalf of the user. It’s more of a service account type of scenario. All you need is the client’s credentials to do the whole flow. It’s a back channel only flow to obtain an access token using the client’s credentials.  
4. Resource Owner Password flow (legacy to support desktop application)  
(client takes username & password from user and send it to Oauth provider on their behalf, least secure)  
5. Assertions flow  
6. Device flow  

**OpenID Connect (OIDC)**  
OAuth 2.0 is designed only for authorization, for granting access to data and features from one application to another. OpenID Connect (OIDC) is a thin layer that sits on top of OAuth 2.0 that adds login and profile information about the person who is logged in. Establishing a login session is often referred to as authentication, and information about the person logged in (i.e. the Resource Owner) is called identity. When an Authorization Server supports OIDC, it is sometimes called an identity provider, since it provides information about the Resource Owner back to the Client.  

OpenID Connect enables scenarios where one login can be used across multiple applications, also known as single sign-on (SSO). For example, an application could support SSO with social networking services such as Facebook or Twitter so that users can choose to leverage a login they already have and are comfortable using.  

The OpenID Connect flow looks the same as OAuth. The only differences are, in the initial request, a specific scope of openid is used, and in the final exchange the Client receives both an Access Token and an ID Token. The data inside the ID Token are called claims.  
With OIDC, there’s also a standard way the Client can request additional identity information from the Authorization Server, such as their email address, using the Access Token.

An ID Token is a JWT  
https://developer.okta.com/blog/2019/10/21/illustrated-guide-to-oauth-and-oidc

JWT format  
- Authentication claims:  
  sub: Subject  
  iss: Issuer  
  aud: Audience (client id)  
  exp: Expires  
  other optional claims  
  iat: Issued at  
- Standard scopes  
  openid  
  profile  
  Email  
  offline access  
  custom scopes also supported  
- Optional Endpoints  
WebFinder  
Provider metadata  
Client registration  
Session management  


