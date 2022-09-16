## Understanding Filters
### Filter

### ApplicationFilterChain
- Contains a list of filters
- Requests should be applied with each filter, one by one

### SecurityFilterChain - FilterChainProxy
- A special type of filter, registered within `ApplicationFilterChain`
- Handle authentication

### AuthenticationManager

### AuthenticationProvider

## Understanding SecurityContext
### Context management
- Just like Application Context which manages Beans, etc... SecurityContext manages security information
- Valid for current thread

### SecurityContextHolder
- A convenient helper to manage `SecurityContext` for current thread

### AuthenticationPrincipal
- `@AuthenticationPrincipal` is an annotation, used to resolve `Authentication.getPrincipal()`

## Authorization
### PrePost authorization

## Debugging tips
1. Turn on DEBUG/TRACE log level to understand which filters were called
2. Debug into `FilterChainProxy` 's `doFilter` method.
3. Pay attention to CORS or CSRF issues  
4. When having authorization issues, look for `RoteVoter` class.