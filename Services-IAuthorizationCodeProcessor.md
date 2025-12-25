# Authorization Code Processor (IAuthorizationCodeProcessor)

The Authorization Code Processor processes authorization codes produced by the [Authorization Code Provider](./Services-IAuthorizationCodeProvider). Its job is to complete the OAuth 2.0 authorization code flow by exchanging the code at the token endpoint, persisting the resulting refresh token, and then using refresh token based exchanges to acquire access tokens and identity tokens for the requested scopes.

## Responsibilities

* Read the transient authorization flow values required for the code exchange from the [Property Store](./Services-IPropertyStore).
* Exchange the authorization code for tokens at the token endpoint.
* Persist the refresh token through the [Refresh Token Store](./Services-IRefreshTokenStore).
* Use the [Scope Sorter](./Services-IScopeSorter) to group requested scopes and acquire tokens for each group.
* Use the [Token Refresher](./Services-ITokenRefresher) to acquire access tokens and identity tokens based on the stored refresh token.

## Members

* `ProcessAuthorizationCodeAsync`: Processes an authorization code and returns a value indicating whether the processing was successful.

## How it works

The default implementation reads the following values from the Property Store.

* Nonce
* Scope
* Code verifier

After these values have been read, they are removed from the Property Store to avoid reusing them in a later flow.

The service then determines the redirect URI to use for the token request. If a redirect URI is configured via authority options, that value is used. Otherwise, the service uses the [Redirect URI Provider](./Services-IRedirectUriProvider) to resolve the redirect URI.

To exchange the authorization code, the service asks the [Endpoint Service](./Services-IEndpointService) to create a token request builder, configures the builder for the authorization code grant including the PKCE code verifier and redirect URI, and sends the request using the [HTTP Service](./Services-IHttpService).

If the token exchange succeeds and the response contains a refresh token, the refresh token is persisted using the Refresh Token Store. The service then sorts the requested scopes into groups using the Scope Sorter and calls the Token Refresher once per group to acquire and persist tokens for those scopes.

The method returns `true` if a refresh token was obtained and stored, otherwise it returns `false`.

## Default implementation

`AuthorizationCodeProcessor` is the default implementation.

### Notable behaviors

* The service requires a nonce, scope, and code verifier to be present in the Property Store. Missing values cause an exception.
* The service removes nonce, scope, and code verifier from the Property Store immediately after reading them.
* The service only proceeds to refresh token based acquisitions if a refresh token was obtained.
* Failures during the token exchange are written to standard output using `Console.WriteLine`.

## Usage

The Authorization Code Processor is typically invoked by components that handle the redirect back to the application, after extracting the authorization code from the redirect URL.

Call `ProcessAuthorizationCodeAsync` with the authorization code.

* If it returns `true`, token acquisition for the requested scopes has been initiated.
* If it returns `false`, the authorization code exchange did not yield a usable refresh token.

## Related services

* [Authorization Code Provider](./Services-IAuthorizationCodeProvider)
* [Property Store](./Services-IPropertyStore)
* [Refresh Token Store](./Services-IRefreshTokenStore)
* [Endpoint Service](./Services-IEndpointService)
* [HTTP Service](./Services-IHttpService)
* [Redirect URI Provider](./Services-IRedirectUriProvider)
* [Scope Sorter](./Services-IScopeSorter)
* [Token Refresher](./Services-ITokenRefresher)

## References

* [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
* [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636)
* [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
* [Microsoft identity platform and OAuth 2.0 authorization code flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow)
* [Microsoft identity platform token endpoint](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow#redeem-a-code-for-an-access-token)
