# Demystifying authentication in ASP.NET Core

Thanks for attending the talk! The slides are here, together with links if you want to learn more.

- Slides: [Demystifying-authentication-in-ASP.NETCore.pdf](Demystifying-authentication-in-ASP.NETCore.pdf)
- Code: [Starter Application](Starter%20Application/)

## The Starter Application

This is the same ASP.NET Core MVC application (.NET 10) that I start from in the talk. It has no authentication yet. During the live coding we add the authentication middleware, the cookie handler, schemes, sign-in and sign-out, one step at a time, and you can follow the same steps yourself.

To run it, open `Auth - demo application.sln` in Visual Studio, or run `dotnet run` in the `Auth - demo application` folder. It starts on https://localhost:5001.

## About the Talk

Authentication in ASP.NET Core has many moving parts, and it is easy to get lost in them. In this talk, I explain how it actually works under the hood. We cover the main ideas, such as schemes, handlers, the ClaimsPrincipal, claims, challenges and session cookies, and how they fit together. It is a practical, in-depth talk with a lot of live coding, where we build up cookie authentication in a sample application step by step.

## What You Will Learn

- What the `ClaimsPrincipal`, `ClaimsIdentity` and claims are, and how `User` gets set on every request
- Where the authentication middleware sits in the request pipeline, and what it does
- How authentication handlers (Cookie, JwtBearer, OpenID Connect) plug into the middleware
- The five authentication operations: Authenticate, Challenge, Forbid, SignIn and SignOut
- The different ways to trigger them, and why a challenge does not always mean a redirect
- How schemes let you combine several handlers, and how the default schemes are chosen
- How to sign in a user: building the claims, the identity, the principal and the `AuthenticationProperties`
- What happens inside `SignInAsync`, and what is stored inside the authentication cookie
- Why signing out does not always redirect you, and how `LogoutPath` and `ReturnUrl` affect it
- Why a copied authentication cookie can still work after the user has signed out
- What happens when your cookies grow too large

## Read More on My Blog

- [Exploring what is inside the ASP.NET Core cookies](https://nestenius.se/net/exploring-what-is-inside-the-asp-net-core-cookies/)
- [Improving ASP.NET Core Security By Putting Your Cookies On A Diet](https://nestenius.se/net/improving-asp-net-core-security-by-putting-your-cookies-on-a-diet/)
- [Debugging cookie problems in ASP.NET Core](https://nestenius.se/net/debugging-cookie-problems/)

## Go Deeper with My Video Courses

- [Getting Started: Authentication and Authorization in .NET](https://dometrain.com/course/getting-started-authentication-and-authorization-in-dotnet/?ref=tore-nestenius), my video course on Dometrain. It covers what happens inside ASP.NET Core in more depth: the ClaimsPrincipal, the authentication middleware, the cookie handler, and cookie and ticket lifetimes.
- [Getting Started: OpenID Connect](https://dometrain.com/course/getting-started-openid-connect/?ref=tore-nestenius), my video course on Dometrain. It picks up where this talk ends and explains the OAuth 2 and OpenID Connect flows and tokens at the protocol level.

## Interested in a Workshop or Training?

I offer in-house workshops and training on .NET, Azure and authentication. If you want to bring this (or another topic) to your team or conference, [get in touch](https://tn-data.se/contact/).

## Further Resources

- [My personal blog](https://nestenius.se/)
- [TN-Data](https://tn-data.se/), my consulting company
- [Dometrain author page](https://dometrain.com/author/tore-nestenius/?ref=tore-nestenius), my video courses
- [LinkedIn profile](https://www.linkedin.com/in/torenestenius/), feel free to connect!
