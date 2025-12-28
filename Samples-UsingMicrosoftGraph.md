# Using Microsoft Graph

This sample shows you how you use Blazorade ID to get an access token that you use when accessing [Microsoft Graph](https://learn.microsoft.com/graph/). A similar sample is also available on the [Blazorade ID repository on Github](https://github.com/Blazorade/Blazorade-Id/blob/main/BlazoradeIdSampleComponents/UsingMicrosoftGraph.razor).

## Create a TokenCredential

[`Microsoft.Graph`](https://www.nuget.org/packages/Microsoft.Graph) uses [`TokenCredential`](https://learn.microsoft.com/dotnet/api/azure.core.tokencredential) objects as one way of authorizing requests to *Microsoft Graph*. We can create our own implementation that uses an access token received from [`ITokenService`](./Services-ITokenService).

``` C#
using Azure.Core;

public class StaticTokenCredential : TokenCredential
{

    public StaticTokenCredential(string token, DateTimeOffset expiresOn)
    {
        this.AccessToken = new AccessToken(token, expiresOn);
    }

    private readonly AccessToken AccessToken;

    public override ValueTask<AccessToken> GetTokenAsync(TokenRequestContext requestContext, CancellationToken cancellationToken)
    {
        return ValueTask.FromResult(this.AccessToken);
    }

    public override AccessToken GetToken(TokenRequestContext requestContext, CancellationToken cancellationToken)
    {
        return this.AccessToken;
    }
}
```

## Add `@using` Statements and Services

Add the following @using statements to your Blazor component.

```
@using Microsoft.Graph
@using Microsoft.Graph.Models
@using Azure.Core
@using Blazorade.Id
@using Mdl = Blazorade.Id.Model
@using Blazorade.Id.Services
```

Then inject the following service into your component.

```
@inject ITokenService TokenService
```

## Add Code Block

Next, add the following code block to your component.

``` C#
@code {
    User? user;

    protected async override Task OnAfterRenderAsync(bool firstRender)
    {
        await base.OnAfterRenderAsync(firstRender);
        if(firstRender)
        {
            await this.LoadUserAsync(Mdl.Prompt.None);
        }
    }

    private async Task<GraphServiceClient?> GetGraphServiceClientAsync(Mdl.Prompt? prompt = null)
    {
        var tokenCredential = await this.GetTokenCredentialAsync(prompt);
        if(null != tokenCredential)
        {
            var graphClient = new GraphServiceClient(tokenCredential);
            return graphClient;
        }
        return null;
    }

    private async Task<TokenCredential?> GetTokenCredentialAsync(Mdl.Prompt? prompt = null)
    {
        var tokens = await this.TokenService.GetAccessTokensAsync(new GetTokenOptions { Prompt = prompt, Scopes = ["User.Read"] });
        if(tokens.Count > 0)
        {
            var token = tokens.First().Value;
            var expires = token.GetExpirationTimeUtc() ?? DateTime.UtcNow.AddHours(1);
            return new StaticTokenCredential(token.RawData, expires);
        }

        return null;
    }

    private async Task LoadUserAsync(Mdl.Prompt? prompt = null)
    {
        var client = await this.GetGraphServiceClientAsync(prompt);
        if(null != client)
        {
            this.user = await client.Me.GetAsync();
            this.StateHasChanged();
        }
    }
}
```

### The `User? user` Variable

This variable holds a reference to the user object received from *Microsoft Graph*.

### The `GetTokenCredentialAsync` Method

This method uses the injected [`ITokenService`](./Services-ITokenService) implementation to get an access token with the `User.Read` scope. It then uses that token to create an instance of the [`StaticTokenCredential`](#create-a-tokencredential) class that you implemented.

If an access token is not found, the method returns `null`.

### The `GetGraphServiceClientAsync` Method

This method calls the [`GetTokenCredentialAsync`](#the-gettokencredentialasync-method) method to get a token credential. If a token credential is available, the method creates a new instance of the [`GraphServiceClient`](https://learn.microsoft.com/graph/sdks/create-client) class and returns it. If a token credential is not found, the method returns `null`.

### The `LoadUserAsync` Method

This method is responsible for getting a `GraphServiceClient` instance using the method [`GetGraphServiceClientAsync`](#the-getgraphserviceclientasync-method). The method also defines an optional `Prompt` parameter which is sent down the method chain when getting a `GraphServiceClient` instance.

This allows us to attempt to load the user data without user interaction on the page. This is important, because most browsers block popup windows that are not created as a direct result of a user action, like clicking a button.

That would also be quite distractive to users, if all of a sudden, a popup window would appear on top of the page.

### The `OnAfterRenderAsync` Method

This method is called when the component has been rendered. Here, we attempt to automatically load the user data by calling the [`LoadUserAsync`](#the-loaduserasync-method) and setting the `prompt` parameter to `Prompt.None` so that the [`ITokenService`](./Services-ITokenService) implementation we are using does not require any user interaction when getting the requested access token.

## Add UI Code

The final step is to add UI code to your component that displays the [`User`](https://learn.microsoft.com/graph/api/resources/user) object loaded from *Microsoft Graph*.

``` HTML
<button @onclick="async () => await this.LoadUserAsync()">Get User Info</button>

@if(null != this.user)
{
    <h2>User Information</h2>
    <ul>
        <li><strong>Display Name:</strong> @this.user.DisplayName</li>
        <li><strong>Mail:</strong> @this.user.Mail</li>
        <li><strong>Id:</strong> @this.user.Id</li>
    </ul>
}
```

If the user variable has been set, then we display the information in a simple unordered list. The button allows the user to explicitly start the process of getting an access token that is used to create a `GraphServiceClient` instance, which is then used to get the user information with.