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

![image](https://user-images.githubusercontent.com/10216111/189262967-36e40129-9b62-4dba-8263-3eee2987b07d.png)

## Authorization flows
### Authorization Code
- Resource owners are redirected to OAuth2 login, and provide their credentials
- Clients use authorization_code provided by Authorization Server and exchange for token
![image](https://user-images.githubusercontent.com/10216111/188540507-be43b171-672c-485a-9fd1-321c3ba06f01.png)

- This flow exposes client_secret on the web / app and can be exploited

**PKCE Enhancement**
- Proof Key for Code Exchange
- Replaces client_secret with `code_challenge` and `code_verifier`
![image](https://user-images.githubusercontent.com/10216111/189265975-3bf166e5-a11c-4db9-867e-2bff6b673dab.png)


### Implicit
- Get ID tokens without the use of backend site
- Should only be used to check for authentication
- No need to store for client id / secret 
![image](https://user-images.githubusercontent.com/10216111/188546498-8c11fa7c-c23b-4c52-8306-610f8c079c66.png)

### Resource Owner Password
- For highly trusted apps
- Authentication directly on client webapp
![image](https://user-images.githubusercontent.com/10216111/188546736-4ba1e3ce-cc27-498b-83da-ad2d90438102.png)


### Client credentials
- For Machine-to-Machine use ( like backend service...)
![image](https://user-images.githubusercontent.com/10216111/188546828-d9984acf-c6a2-4e94-aa16-4e9e8d71acfc.png)

### Device code 
- When authentication happens on a device which has difficulty to enter text (smart TV...)
![image](https://user-images.githubusercontent.com/10216111/188549617-8e768cbf-bf6d-4e7b-ac18-b6eefb7f0b59.png)


## Tokens
### Access Tokens
- Allow an application to access an API
- Contains information regarding user identity or scope 
- Issued by Identity Provider
**JWT access token**: self-contained token. No need to call server to validate
**Opaque access token**: need to call the issuer to validate / get info of token

- JWT Format: https://auth0.com/docs/secure/tokens/json-web-tokens/json-web-token-structure

Sample JWT (decoded):
```
{
  "iss": "https://my-domain.auth0.com/",
  "sub": "auth0|123456",
  "aud": [
    "https://example.com/health-api",
    "https://my-domain.auth0.com/userinfo"
  ],
  "azp": "my_client_id",
  "exp": 1311281970,
  "iat": 1311280970,
  "scope": "openid profile read:patients read:admin"
}
```

### ID tokens
- Used by applications to cache user profile
- Should never be used to access API
- Should be in JWT format

### Refresh token
- Used to exchange for new access token
- Should have a longer time to live than access token
- Should be invalidated once consumed (Refresh Token rotation)

## References
- OAuth2 playground: https://www.oauth.com/playground/
