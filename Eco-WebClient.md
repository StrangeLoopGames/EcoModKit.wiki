The Eco server starts a self-hosted webservice that browsers and other 3rd parties can connect to, using an HTTP interface or SignalR currently.

We also have a WebClient project, which will contain the browser tools needed for configuring the server, viewing the ecosystem, and other official ways to interact with the Eco Server.


***
# Setting up your dev environment
Devs are welcome to use whatever IDE setup they want, here are examples for various IDES

** Visual Studio **
* Install WebEssentials, this will give you JS management and other nice tools: https://visualstudiogallery.msdn.microsoft.com/ee6e6d8c-c837-41fb-886a-6b50ae2d06a2
* Configure the solution to have multiple startup projects, set Eco.Server and WebClient to both start. The WebClient will start IE at the page you specify, and breakpoints will work.