# JWT authentication

## Project structure:
* src
  * app
    * shared
      * guards
        * auth.guard.ts
      * helpers
        * error.interceptor.ts
        * jwt.interceptor.ts
      * models
        * user.ts
      * services
        * authentication.service.ts
      * config.ts
    * app-routing.module.ts
    * app.module.ts

## Auth Guard
### _Path: src\app\shared\guards\auth.guard.ts_
The auth guard is an angular route guard that's used to prevent unauthenticated users from accessing restricted routes, it does this by implementing the **CanActivate** interface which allows the guard to decide if a route can be activated with the **canActivate()** method. If the method returns **true** the route is activated (allowed to proceed), otherwise if the method returns **false** the route is blocked.

The auth guard uses the authentication service to check if the user is logged in, if they are logged in it returns **true** from the **canActivate()** method, otherwise it returns **false** and redirects the user to the login page.

Angular route guards are attached to routes in the router config, this auth guard is used in app.routing.ts to protect the home page route.

## Http Error Interceptor
### _Path: src\app\shared\helpers\error.interceptor.ts_
The Error Interceptor intercepts http responses from the api to check if there were any errors. If there is a 401 Unauthorized response the user is automatically logged out of the application, all other errors are re-thrown to be caught by the calling service so an alert can be displayed to the user.

It's implemented using the HttpInterceptor class that was introduced in Angular 4.3 as part of the new HttpClientModule. By extending the HttpInterceptor class you can create a custom interceptor to catch all error responses from the server in a single location.

Http interceptors are added to the request pipeline in the providers section of the app.module.ts file.

## JWT Interceptor
### _Path: src\app\shared\helpers\jwt.interceptor.ts_
The JWT Interceptor intercepts http requests from the application to add a JWT auth token to the Authorization header if the user is logged in.

It's implemented using the HttpInterceptor class that was introduced in Angular 4.3 as part of the new HttpClientModule. By extending the HttpInterceptor class you can create a custom interceptor to modify http requests before they get sent to the server.

Http interceptors are added to the request pipeline in the providers section of the app.module.ts file.

## User Model
### _Path: src\app\shared\models\user.ts_
The user model is a small class that defines the properties of a user.

## JWT Authentication Service
_Path: src\app\shared\services\authentication.service.ts_
The JWT authentication service is used to login and logout of the application, to login it posts the users credentials to the api and checks the response for a JWT token, if there is one it means authentication was successful so the user details are added to local storage with the token. The token is used by the JWT interceptor above to set the authorization header of http requests made to secure api endpoints.

The logged in user details are stored in local storage so the user will stay logged in if they refresh the browser and also between browser sessions until they logout. If you don't want the user to stay logged in between refreshes or sessions the behaviour could easily be changed by storing user details somewhere less persistent such as session storage which would persist between refreshes but not browser sessions, or in a private variable in the authentication service which would be cleared when the browser is refreshed.

There are two properties exposed by the authentication service for accessing the currently logged in user. The **currentUser** observable can be used when you want a component to reactively update when a user logs in or out, for example in the app.component.ts so it can show/hide the main nav bar when the user logs in/out. The **currentUserValue** property can be used when you just want to get the current value of the logged in user but don't need to reactively update when it changes, for example in the auth.guard.ts which restricts access to routes by checking if the user is currently logged in.

## App Module
### _Path: src\app\app.module.ts_
The app module defines the root module of the application along with metadata about the module. For more info about angular 7 modules check out [this page](https://angular.io/docs/ts/latest/guide/ngmodule.html) on the official docs site.

## App Routing
### _Path: src\app\app-routing.module.ts_
The app routing file defines the routes of the application, each route contains a path and associated component. The home route is secured by passing the **AuthGuard** to the **canActivate** property of the route.

## Config
### _Path: src\app\shared\config.ts_
Config it's a small class where we store the api url for reusable purpose.