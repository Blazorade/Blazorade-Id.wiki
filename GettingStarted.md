# Getting Started With Blazorade ID

This page walks you through the necessary steps to get Blazorade ID configured in your application. Blazorade ID supports the following types of Blazor applications.

- [Blazor Server Apps](https://learn.microsoft.com/aspnet/core/blazor/hosting-models#blazor-server)
- [Blazor WebAssembly Apps](https://learn.microsoft.com/aspnet/core/blazor/hosting-models#blazor-webassembly)
- [.NET MAUI Blazor Hybrid Apps](https://learn.microsoft.com/aspnet/core/blazor/hybrid/tutorials/maui)

Each of these applications have slightly different setup steps, and are separately described below.

## Overview

The following list provides a brief overview of the steps required. You can use this as a checklist if you are not configuring Blazorade ID for the first time.

1. Add Nuget package [Blazorade.Id](https://www.nuget.org/packages/Blazorade.Id/)
2. Add `@using` statements to your `_Imports.razor` file
3. Add router assemblies (`Router.AdditionalAssemblies`)
4. Register Blazorade ID services that match your Blazor application type
5. Configure your authority settings

When you have completed, the setup, head over to the [Blazorade ID Samples](./Samples) section for more information on how to use Blazorade ID in your application.

## Setup Steps

Follow the steps below to configure Blazorade ID in your application.

### 1. Blazorade ID Nuget Package

Add the [Blazorade.Id](https://www.nuget.org/packages/Blazorade.Id/) Nuget package to your Blazor application.

### 2. @using Statements

Locate your `_Imports.razor` file. It it typically in the root of your project, but can be stored in other locations as well. Add the following `@using` statements to it.

``` razor
@using Blazorade.Id.Services
@using Blazorade.Id.Configuration
@using Blazorade.Id.Model
@using Blazorade.Id.Components
@using Blazorade.Id.Components.Pages
```

### 3. Register Blazorade ID Services

Blazorade ID relies heavily on a set of services that are registered in a standard [.NET Dependency Injection](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection) service collection.

You do this typically in your `Program.cs` file where all the other services are also registered.

Regardless of what your application type is, you should find a [`WebApplicationBuilder`](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.builder.webapplicationbuilder) variable in that file. This builder should expose a [`Services`](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.builder.webapplicationbuilder.services) collection property.

Add the necessary Blazorade ID services to that collection as shown below.

For **Blazor Server** applications, you register the required services like this:

``` C#
builder.Services
    .AddBlazoradeIdServerApplication();
```

In **Blazor WebAssembly (WASM)** applications, the services are registered like this:

``` C#
builder.Services
    .AddBlazoradeIdWasmApplication();
```

The `AddBlazoradeIdServerApplication()` / `AddBlazoradeIdWasmApplication()` methods both return an instance of the `BlazoradeIdBuilder` class. You use this builder instance to further configure your application. You can also use it as a short cut to register your custom service implementations, if you need to customize Blazorade ID.

### 4. Configure Authority Settings

You need to register your Identity Provider (IdP) as an authority with Blazorade ID. You do this by adding options to the same service collection you added the services to above.

The sample below describes how you configure your authority for Blazor WASM applications, but you do the same in Blazor Server applications as well.

``` C#
builder.Services
    .AddBlazoradeIdWasmApplication()
    .AddAuthority((sp, options) => 
    {
        var config = sp.GetRequiredService<IConfiguration>();
        config.GetRequiredSection("blazorade:id").Bind(options);
    });
```

You can of course get the necessary option values from any service that is available through the [`IServiceProvider`](https://learn.microsoft.com/dotnet/api/system.iserviceprovider) instance passed to the delegate. The code above assumes that you have the following section in your application configuration file.

``` JSON
{
  "blazorade": {
    "id": {
      "discoverydocumenturi": "https://yourtenant.ciamlogin.com/yourtenant.onmicrosoft.com/v2.0/.well-known/openid-configuration",
      "clientid": "{Your application Client ID}",
      "scope": "{Default scopes to use in your application}"
    }
  }
}
```

The example above assumes that you are using a Microsoft Entra External ID tenant called `yourtenant`. See [Configuring Your Application in Microsoft Entra ID](./Configuration-EntraAppReg) for details on how to register your application in Microsoft Entra ID.

For details on how to configure Blazorade ID in your application, please refer to the docs for the [`AuthorityOptions` class](./Configuration-AuthorityOptions).

> Note! Blazorade ID does not require any secrets to be stored in the application settings. **DO NOT** store secrets such as client secrets or passwords in the application settings.

### 5. Router Assemblies

Blazorade ID handles all communications with your selected IdP for you. In order to do this, Blazorade ID publishes a page (`Blazorade.Id.Components.Pages.OAuthCallback`) that is by default configured as the page that your IdP redirects to after authenticating your users at the authorization endpoint.

This requires that you add the Blazorade.Id assembly to the router of your application. The router can be defined in different pages depending on how your application has been created, and what type of application you are building. Locate the .razor file that defines the `Router` component. It typically looks something like this.

``` C#
<Router AppAssembly="typeof(Program).Assembly">
    <!-- ... -->
</Router>
```

Add the Blazorade.Id assembly to the additional assemblies like this.

``` C#
@using System.Reflection

@code {
    Assembly[] assemblies = new Assembly[]
    {
        typeof(OAuthCallback).Assembly
    };
}

<Router AppAssembly="typeof(Program).Assembly" AdditionalAssemblies="assemblies">
    <!-- ... -->
</Router>
```

#### Blazor Server Applications

For Blazor Server applications, you also need to configure the Blazorade ID assembly as additional assembly in the Razor Component Map for your application. You do this typically in the same file where you register the Blazorade ID services, i.e. the `Program.cs` file above.

Find the code that looks something like this:

``` C#
app.MapRazorComponents<App>()
```

Next, add the following line to the mapping.

``` C#
app.MapRazorComponents<App>()
    .AddAdditionalAssemblies(typeof(OAuthCallback).Assembly)
```

The `OAuthCallback` type is found in the `Blazorade.Id.Components.Pages` namespace.
