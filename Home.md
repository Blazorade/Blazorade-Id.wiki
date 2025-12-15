# Blazorade Id

***Blazorade Id*** is an authentication library for Blazor applications that **acquires** and manages **access tokens** and **identity tokens** using the OAuth and OpenID Connect protocols. It applies a **consistent programming model across all Blazor application types** so authentication logic can be shared without special handling for each hosting model.

## Key Design Principles

Blazorade Id is built on two core principles:

- **On-demand token acquisition**

  Tokens are obtained only when needed for a specific purpose, ensuring minimal consent prompts and scopes that match the task being performed.

- **Unified programming model**

  The same authentication APIs work across **Blazor Server**, **Blazor WebAssembly** and **.NET MAUI Blazor Hybrid** without platform-specific branching.

## On-Demand Token Acquisition

When an application needs a token for a particular task, Blazorade Id checks whether a valid cached token already is stored in the token store. If it does, the token is returned immediately. If not, or if no token exists, Blazorade Id automatically initiates the authorization flow and acquires a token containing exactly the scopes requested.

## Flexible Authorization Model

The on-demand approach supports fine-grained, task-specific authorization. Applications can offer functionality that not all users are allowed to perform without blocking those users from signing in or using other features. Instead of requiring broad consent up front, Blazorade Id requests only the permissions needed for each task at the moment they are needed, allowing a wider audience to use the application while still respecting the authorization boundaries enforced by the identity provider.

## Unified Programming Model

The unified programming model ensures that the same authentication APIs, interface contracts and usage patterns work identically across Blazor Server, Blazor WebAssembly and .NET MAUI Blazor Hybrid. Developers do not need separate code paths, conditional logic or platform-specific implementations to handle authentication. This reduces complexity, eliminates duplication and allows shared libraries and components to rely on a single consistent authentication behavior regardless of hosting model. The result is a cleaner architecture, easier testing and a significantly more maintainable codebase for applications that may target multiple Blazor environments.
