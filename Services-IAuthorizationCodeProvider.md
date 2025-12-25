# Authorization Code Provider (IAuthorizationCodeProvider)

The Authorization Code Provider is responsible for initiating the OAuth 2.0 and OpenID Connect authorization code flow in a Blazor application. It constructs an authorization request, navigates the user to the identity provider’s authorization endpoint (typically via a popup), then returns the authorization code (or a failure reason) to the caller.

In Blazorade Id, the authorization code returned by this service is used by the Token Service to redeem tokens at the token endpoint.

## Responsibilities

* Create a complete authorization request, including PKCE and OpenID Connect parameters.
* Persist transient authorization request state needed later in the flow, such as the PKCE code verifier, nonce, and requested scopes, using the [Property Store](./Services-IPropertyStore).
* Send the user to the identity provider’s authorization endpoint and receive the redirect response URL.
* Extract the authorization code from the redirect response and return it to the caller.
* Report failure conditions in a structured way when an authorization code cannot be obtained.

## Members

* `GetAuthorizationCodeAsync`: Initiates an authorization request using the provided options and returns an authorization code result.

## Default implementation

The default implementation, `BlazorAuthorizationCodeProvider`, is designed for Blazor Server and Blazor WebAssembly applications.

Key behaviors:

* Redirect URI selection

  * Uses the configured redirect URI when available.
  * Otherwise uses the [Redirect URI Provider](./Services-IRedirectUriProvider) to compute one.

* PKCE setup

  * Generates a code verifier using the [Code Challenge Service](./Services-ICodeChallengeService).
  * Persists the code verifier using the [Property Store](./Services-IPropertyStore) so it can be used later when redeeming the code.

* OpenID Connect state

  * Generates a cryptographically strong nonce.
  * Persists the nonce using the [Property Store](./Services-IPropertyStore).

* Scopes

  * Joins the requested scopes into a space-delimited string.
  * Persists the resulting scope string using the [Property Store](./Services-IPropertyStore).

* Authorization endpoint URL

  * Uses the [Endpoint Service](./Services-IEndpointService) to create an authorization request URI builder.
  * Adds required parameters such as client id, response type, response mode, redirect URI, scope, nonce, and PKCE code challenge.
  * Adds `prompt` when specified in the options.

* User interaction and callback

  * Opens the authorization request in a popup through JavaScript interop.
  * Waits for a callback containing the redirect response URL.
  * Uses a timeout of 5 minutes.

* Result processing

  * Extracts the `code` query parameter from the redirect response URL.
  * Returns an `AuthorizationCodeResult` containing either the code or a failure reason.

## Usage notes

* This service is intentionally focused on obtaining an authorization code. Validation and any subsequent processing (for example, redeeming the code for tokens) is the responsibility of the caller, typically the [Token Service](./Services-ITokenService).
* The persisted values (nonce, code verifier, scopes) are part of the authorization request state and are expected to be consumed later in the flow by downstream components.
* Because the default implementation uses browser interaction and JavaScript interop, it is intended for interactive sign-in scenarios.

## References

* [The OAuth 2.0 Authorization Framework (RFC 6749)](https://www.rfc-editor.org/rfc/rfc6749)
* [Proof Key for Code Exchange by OAuth Public Clients (RFC 7636)](https://www.rfc-editor.org/rfc/rfc7636)
* [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
* [Microsoft identity platform and OAuth 2.0 authorization code flow](https://learn.microsoft.com/entra/identity-platform/v2-oauth2-auth-code-flow)
