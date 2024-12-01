# Feature Overview

## Blockchain Ticketing will offer these following features initially to enhance the users experience

1. **NetID Login and Logout**: This feature will allow the user to sign in with the University of Connecticut's existing central authentication service, Duo Mobile. Additionally the ability to sign out while inside the application.
2. **Ticket Generation**: Ticket Generation will allow the user to generate a ticket that is accepted on the blockchain with the use of their NetId, therefore it can be used for any game it's generated for.
3. **Ticket Transference**: Ticket transference will allow the user to receive a ticket or give another user with a valid NetId a ticket that they own.
4. **Ticket Redemption**: Ticket redemption will allow the user to use the tickets in their possession whenever they want to enter a game. The existing ticket will then be invalid if used again. 
5. **Ticket History Access**(maybe, if too hard to integrate, not part of mvp): Ticket history access will allow the user to view the existing history that is associated with their account, see the tickets they have generated and where it has been spent. Also to see who they sent the ticket to since the data is all stored on the blockchain.

## What Each Feature Relies Upon

### NetID Login and Logout

The authentication feature is implemented using NodeJS. This particular feature pairs extremely well with Vue because Vue is a JavaScript framework and NodeJS is built right on-top of JavaScript to help run frameworks. Essentially the Nodejs framework allows us to run JS code on the server-side for both frontend and backend events. To enable and streamline the use of different development tools and frameworks, it typically involves utilizing a Node Package Manager. The manager simplifies the process of many dependencies and packages which allows the developers to focus on coding.

The authentication feature requires the following packages:
+ Express, a Framework. Its a web application framework that handles HTTP request and responses.
+ Axios, a Library. Another HTTP type package, but it is used to send requests to external API's such as UCONN's login portal.
+ Cookie-Parser, a Middleware Library. It parses cookies, cookies can remember information passed along and therefore it will manage the session of the user.

In NodeJS Packages are a collection of files created to better help developers. It includes a package.json file and all of its subfolders that come along with the installation. Node Package Managers will do much of the heavy lifting to help packages interact with each other so the developer can worry about the coding. Packages are essentially code that will perform a task that has already been programmed by a different developer, so we can use the existing works that others have done with their permission.

Specifically, the package.json file has key scripts, names, versions, and the different dependencies the project runs on. A dependency is the situation in which a piece of code will 'depend' on another piece of work to be able to function.

In all, Nodejs is a great way to compile all different aspects that are needed in the project. NPM is key for handling much of the integration of packages and dependencies which the project relies upon to operate. This can only be done because of the code developed and put online for us to use. The initial developers could have made it private but they allow us to use it.

A Framework is a collection of libraries, tools, and pre-built components that developers can use to build applications.

Libraries are code that are already compiled by other developers that are free to use for others. They are typically functions and methods which do a specific task. 

Cookie-parser is just a library that parses incoming cookies from an HTTP request. It can make it so we can use server-sided code to display it to the user and store it elsewhere. 

This combined will allow for the authentication service to work:
Express will initialize the application and serve the static files inside the vue-app directory. It can also handle the routes to the different parts of the applciation such as /login and /login/callback. The callback is where the ticket of the validation goes.
Axios handles the HTTP request sent to the CAS endpoint API. This is crucial as without it there wouldn't be a request that the CAS server can do anything to. 
Then Cookie-Parser will parse the cookie in the HTTP request. It essentially sets up the NETID inside of a cookie that is located with the users session. This can also handle the act of re-logging because it will just need to check if the correct cookie is present.
Finally to logout, the cookie is cleared with the manager.






* Screenshots or diagrams if applicable.
* User Stories
* Examples of how users will interact with the features.
* Benefits
* Advantages and improvements offered by the features.