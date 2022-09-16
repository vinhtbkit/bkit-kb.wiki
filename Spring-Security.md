## Understanding Filters
### Filter
![image](https://user-images.githubusercontent.com/10216111/190564765-9c1a125a-c25f-4d23-b2a7-955a5a07ff3f.png)
- The intermediate layer between client requests and servlet ( or `Controller`)
- Separate business logic with other concerns ( converting, encoding, securities)
 
### ApplicationFilterChain
- Contains a list of filters
- Requests should be applied with each filter, one by one

### SecurityFilterChain
![image](https://user-images.githubusercontent.com/10216111/190564951-24002054-ad13-43f0-b295-a4ac946538b9.png)
- A special type of filter, registered within `ApplicationFilterChain`
- Handle authentication
- There could be multiple SecurityFilterChain in same application, handle security for different url patterns

### AuthenticationManager
- Authenticate an authentication request and returns `Authentication` if the authentication is valid
- Throws an AuthenticationException if the credentials is invalid
- Returns `null` if can't decide
- Most common: `ProviderManager`

### AuthenticationProvider
- Decide if the type of `Authentication` is supported
- Perform authentication

## Understanding SecurityContext
### Context management
- Just like Application Context which manages Beans, etc... SecurityContext manages security information
- Valid for current thread

### SecurityContextHolder
![image](https://user-images.githubusercontent.com/10216111/190565240-a3a810ae-07dc-4c5c-95a5-7d2f86e9aba3.png)

- A convenient helper to manage `SecurityContext` for current thread

### AuthenticationPrincipal
- `@AuthenticationPrincipal` is an annotation, used to resolve `Authentication.getPrincipal()`

### Common Authentication process overview
![image](https://user-images.githubusercontent.com/10216111/190565371-95cc0dc2-1c62-4cc5-8add-394ccbf56d0c.png)


## Authorization Server
### What it does
- Manage clients: id, secret, endpoints, expiry, scopes, grant types...
- Manage, issues tokens
- Provide authentication / authorization endpoints
- Manage users
- Example setup: https://docs.spring.io/spring-authorization-server/docs/1.0.0-SNAPSHOT/reference/html/getting-started.html
### Keycloak
- For quick and ease of use setup
- Can separate user domains with `realm`
- Supports OIDC / SAML protocols

## Authorization
Under construction...

## Debugging tips
1. Turn on DEBUG/TRACE log level to understand which filters were called
2. Debug into `FilterChainProxy` 's `doFilter` method.
3. Pay attention to CORS or CSRF issues  
4. When having authorization issues, look for `AccessDecisionManager` subclasses .
5. Beware of using the legacy spring-security-oauth2: https://github.com/spring-projects/spring-security/wiki/OAuth-2.0-Migration-Guide

## References
- https://docs.spring.io/spring-security/reference/servlet/architecture.html
- https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html
- https://docs.spring.io/spring-security/reference/servlet/authorization/architecture.html