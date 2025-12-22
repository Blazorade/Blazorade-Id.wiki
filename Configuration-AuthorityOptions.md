# AuthorityOptions Class

The `Blazorade.Id.Configuration.AuthorityOptions` class is defined in the [`Blazorade.Id.Core`](https://www.nuget.org/packages/Blazorade.Id.Core/) assembly.

You use this class to configure different options for Blazorade ID. The properties that you can set on this class are described below.

## ClientId

Specifies the client ID of your application. This is provided by your IdP. Blazorade ID cannot communicate with the IdP without this information.

## DiscoveryDocumentUri

This is the URI to the OpenID Discovery Document for your IdP. The OpenID specification requires that all OpenID / OAuth compliant Identity Providers (IdP) publish a discovery document that is located at a predictable location.

For Microsoft Entra ID, the discovery document is located at:

`https://login.microsoftonline.com/{tenant-id}/v2.0/.well-known/openid-configuration`

For Microsoft Entra External ID, the discovery document is located at:

`https://{tenant-name}.ciamlogin.com/{tenant-id}/v2.0/.well-known/openid-configuration`

Here, `{tenant-id}` is either the ID (Guid) that represents the tenant, the default domain for the tenant, or any additional domain you have registered with the tenant. `{tenant-name}` is the first part of the default domain for the tenant. So, for instance in `mycompany.onmicrosoft.com`, `mycompany` is the tenant name.

## Scope

Defines the default scopes that you application will use, in case you acquire tokens without specifying scopes. The default value for this property is: `openid profile email`

Whenever you call the [`ITokenService.GetAccessTokensAsync()`](./Services-ITokenService) or [`ITokenService.GetIdentityTokenAsync()`](./Services-ITokenService) and do not explicitly specify the scopes you want to be included in the tokens, the scopes defined here are used.

## AuthorizationEndpoint

## TokenEndpoint

## EndSessionEndpoint

## RedirectUri