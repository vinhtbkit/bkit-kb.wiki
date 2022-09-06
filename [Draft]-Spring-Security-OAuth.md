TOC
- About OAuth2
  - Resource owner
  - Client
  - Authorization Server
  - Resource server
- Authorization flows
  - Authorization code - PKCE
  - Client credentials
  - Implicit flow
  - Device authorization flow
- Tokens
  - Access tokens
  - Refresh tokens
  - ID tokens
- Spring Security OAuth (end of life)
- Spring Security and Spring Authorization Server
- Using Keycloak

## About OAuth2
- An Authorization Framework
- Grant a 3rd party application access to user's protected resources
- Do not reveal credentials / identity to 3rd party applications
- Client obtain an access token to access resources

### Roles
- Resource Owner: Entity that can grant access to a protected resource. Typically, this is the end-user.
- Resource Server: Server hosting the protected resources. This is the API you want to access.
- Client: Application requesting access to a protected resource on behalf of the Resource Owner.
- Authorization Server: Server that authenticates the Resource Owner and issues access tokens after getting proper authorization.

### Authorization Endpoints
- authorize
- token

## Authorization flows
### Authorization Code
![image](https://user-images.githubusercontent.com/10216111/188540507-be43b171-672c-485a-9fd1-321c3ba06f01.png)

### Implicit
### Resource Owner Password
### Client credentials

