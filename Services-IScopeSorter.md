# Scope Sorter Service (IScopeSorter)

The Scope Sorter Service is responsible for organizing OAuth 2.0 and OpenID Connect scopes into groups that represent the target resources they belong to. Each target resource requires its own access token, and correctly grouping scopes is a prerequisite for acquiring, caching, and using those tokens correctly.

This service plays a critical supporting role in token acquisition by ensuring that scopes intended for different APIs are never combined into a single token request.

## Responsibilities

* Analyze a set of requested scopes
* Determine the target resource for each scope
* Group scopes by target resource
* Produce a structure that allows downstream services to request one access token per resource

The service is intentionally limited to static, deterministic logic and must not rely on external systems or runtime lookups.

## Service Interface Members

The Scope Sorter Service defines the following members:

* `SortScopesAsync`

  * Sorts the provided scopes into groups representing the target resources they belong to
  * Supports asynchronous execution to allow implementations to consult external systems or metadata
  * Returns a dictionary where each key identifies a target resource and the value is the list of scopes associated with that resource

## Default Behavior

Blazorade ID provides a default implementation of the Scope Sorter Service with synchronous, in-memory logic wrapped in an asynchronous API:

* Scopes containing a forward slash (/) are treated as resource-specific scopes

  * The resource identifier is derived from the part of the scope preceding the last slash
* Scopes without a slash are treated as Microsoft Graph scopes

  * These scopes are grouped under the Microsoft Graph resource identifier

This implementation does not perform any asynchronous operations and instead returns a completed task, preserving low latency while remaining compatible with the asynchronous contract.

The default implementation is specifically designed for scopes defined for application registrations in Microsoft Entra ID and Microsoft Entra External ID, and follows the scope and resource conventions used by those platforms.

## Design Constraints and Async Behavior

The Scope Sorter Service is defined as an asynchronous service.

This explicitly allows implementations to:

* Consult external systems or metadata sources
* Perform dynamic scope-to-resource resolution
* Support identity providers with non-static or tenant-specific scope models

Despite being asynchronous, implementations should still aim to:

* Minimize latency, as scope sorting is part of the token acquisition path
* Avoid unnecessary external calls by applying caching where appropriate
* Produce stable and repeatable results for identical inputs

Introducing asynchronous behavior increases the risk of latency, failures, and throttling. Implementations must handle these risks explicitly to avoid destabilizing token acquisition.

## Customization

Applications may replace the default Scope Sorter Service implementation to support alternative scope formats, non-Microsoft identity providers, or custom resource identification rules.

Custom implementations should preserve the following invariants:

* One resource identifier per access token request
* Stable and repeatable sorting results
* No reliance on external data sources

## When This Service Is Used

The Scope Sorter Service is invoked during access token acquisition, before any interaction with an authorization or token endpoint. Its output determines:

* How many access tokens are requested
* Which scopes are included in each request
* Which target resources are contacted

Because this service may perform asynchronous operations, failures or delays will directly impact authentication and authorization flows. Incorrect or unstable scope sorting will result in invalid token requests, authorization failures, or unusable tokens.

## References

* OAuth 2.0 Authorization Framework (RFC 6749)
* OAuth 2.0 Scope Best Practices
* Microsoft identity platform access tokens
* OpenID Connect Core 1.0
