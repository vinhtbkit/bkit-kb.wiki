## Understanding Filters
### Filter

### ApplicationFilterChain

### SecurityFilterChain - FilterChainProxy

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


## Debugging tips
1. Turn on DEBUG/TRACE log level to understand which filters were called
2. Debug into `FilterChainProxy` 's `doFilter` method.
3. Pay attention to CORS or CSRF issues  
4. When having authorization issues, look for `RoteVoter` class.