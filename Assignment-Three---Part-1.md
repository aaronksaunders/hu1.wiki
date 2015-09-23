Here we will build a simple app to demonstrate integrating with the angular $http service. In this example, we will only focus on one of the HTTP Verbs, `GET` to keep focus on the concepts and not so much the implementation. In the next section, we will cover all of the HTTP verbs and have a more complete example

>Please review the [documentation on angular `$http`](https://docs.angularjs.org/api/ng/service/$http). Also please review the [documentation and videos on `$http` provided by Ionic](http://www.appcamp.io/courses/networking) 

Step One: Create app.js to include service module & controller app

```Javascript
// this will be the javascript file to hold all of the code for my first app
// create the angular module
angular.module('serviceTestApp', ['ionic'])
    .service('MyHttpService', function () {
        // CODE GOES HERE
    })
    .controller('MainController', function ($scope) {
       // CODE GOES HERE
    });
```

Step Two: Modify `MyHttpService` to get some data

In this example we will use the [randomuser.me API](https://randomuser.me/) to get complex JSON object with user information to display in a list. Please review the [randomuser.me API](https://randomuser.me/) documentation for additional details that are beyond the scope of this material.

The documentation from says to get 25 users you need to call this url `http://api.randomuser.me/?results=25` so lets set up the service to get 25 users from [randomuser.me API](https://randomuser.me/)

Using the `$http` service with this API is as simple as specifying the url to get and the service will make a http request and wrap the request in a promise that we then return to the caller.

```Javascript
.service('MyHttpService', function ($http) {

    // these are functions exposed to public
    return {
        /**
         * returns 25 users from the API
         */
        getAllUsers: function () {
            // this call returns a promise that is managed in the controller,
            // all we need to do is specify the url for the API request
            // see http service documentation for more information
            return $http.get('https://randomuser.me/api/?results=20');
        }
    }
})
```