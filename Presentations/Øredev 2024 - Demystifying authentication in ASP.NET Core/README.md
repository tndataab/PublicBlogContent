# Øredev - Demystifying authentication in ASP.NET Core
This folder contains the presentation and the demo code from my talk at the <a href="https://oredev.org" target="_blank">Øredev</a> 2024 conference in Malmö, Sweden.

In this talk, we'll explain how authentication works in ASP.NET Core 10, which can be 
complicated and have many different parts. We'll cover the main ideas, such as schemes, 
handlers, ClaimsPrincipal, claims, challenges, session cookies, and more. It will be a 
practical, in-depth look at how authentication actually works in ASP.NET Core 10. 

### Starter application
The [Starter Application](Starter%20Application/) folder has the ASP.NET Core MVC application (.NET 10) that I start from in the talk. It has no authentication yet. During the live coding we add the authentication middleware, the cookie handler, schemes, sign-in and sign-out, one step at a time, and you can follow the same steps yourself.

To run it, open `Auth - demo application.sln` in Visual Studio, or run `dotnet run` in the `Auth - demo application` folder. It starts on https://localhost:5001.

A newer version of this talk, with updated slides, is in [Demystifying-authentication-in-ASP.NETCore](../Demystifying-authentication-in-ASP.NETCore/).

### Blog post
The blog post mentioned in the talk can be found here:
* <a href="https://nestenius.se/net/improving-asp-net-core-security-by-putting-your-cookies-on-a-diet/">Improving ASP.NET Core Security By Putting Your Cookies On A Diet</a>


  

### More reading
* <a href="https://nestenius.se/net/exploring-what-is-inside-the-asp-net-core-cookies/" target="_blank">Exploring what is inside the ASP.NET Core cookies</a>
* <a href="https://nestenius.se/net/debugging-cookie-problems/" target="_blank">Debugging cookie problems in ASP.NET Core</a>
* <a href="https://dometrain.com/course/getting-started-authentication-and-authorization-in-dotnet/?ref=tore-nestenius" target="_blank">Getting Started: Authentication and Authorization in .NET</a>, my video course on Dometrain. It explains what happens inside ASP.NET Core: the ClaimsPrincipal, the authentication middleware and the cookie handler.

### Further resources
* <a href="https://nestenius.se/" target="_blank">My personal blog</a>
* <a href="https://tn-data.se/" target="_blank">TN-Data</a>, my consulting company
* <a href="https://dometrain.com/author/tore-nestenius/?ref=tore-nestenius" target="_blank">Dometrain author page</a>, my video courses
* <a href="https://www.linkedin.com/in/torenestenius/" target="_blank">LinkedIn profile</a>, feel free to connect!

 
 
