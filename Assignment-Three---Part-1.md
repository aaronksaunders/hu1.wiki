Here we will build a simple app to demonstrate integrating with the angular $http service. In this example, we will only focus on one of the HTTP Verbs, `GET` to keep focus on the concepts and not so much the implementation. In the next section, we will cover all of the HTTP verbs and have a more complete example

>Please review the [documentation on angular `$http`](https://docs.angularjs.org/api/ng/service/$http). Also please review the [documentation and videos on `$http` provided by Ionic](http://www.appcamp.io/courses/networking) 

### Step One: Create app.js to include service module & controller app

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

### Step Two: Modify `MyHttpService` to get some data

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

### Step Three: Discuss the JSON object returned from `$http` Service
Also note the the `$http` service returns additional information with the response, beyond the data provided by the API. For example the API call above returns a complete JSON object that looks like the code below.
```Javascript
{
  "data": {
    "results": [
      {
        "user": {
          "gender": "female",
          "name": {
            "title": "mrs",
            "first": "lucy",
            "last": "daniels"
          },
          "location": {
            "street": "4214 washington ave",
            "city": "brisbane",
            "state": "victoria",
            "zip": 81509
          },
          "email": "lucy.daniels@example.com",
          "username": "bluepeacock740",
          "password": "daddy",
          "salt": "CawZQ37B",
          "md5": "4db5e91f45087f1a902e9e634f40ebc1",
          "sha1": "2486790cce62d590f132a4c408a3b5b9854e5aa8",
          "sha256": "12d1418781275f6623113d24b5f9b5e15065af98c373a84320c8bebe2288bbb3",
          "registered": 1388853967,
          "dob": 1340762785,
          "phone": "06-0677-5893",
          "cell": "0492-052-272",
          "TFN": "677168406",
          "picture": {
            "large": "https://randomuser.me/api/portraits/women/92.jpg",
            "medium": "https://randomuser.me/api/portraits/med/women/92.jpg",
            "thumbnail": "https://randomuser.me/api/portraits/thumb/women/92.jpg"
          }
        }
      }
    ],
    "nationality": "AU",
    "seed": "5cae2428f8a7be8800",
    "version": "0.7"
  },
  "status": 200,
  "config": {
    "method": "GET",
    "transformRequest": [
      null
    ],
    "transformResponse": [
      null
    ],
    "url": "https://randomuser.me/api/",
    "headers": {
      "Accept": "application/json, text/plain, */*"
    }
  },
  "statusText": "OK"
}
```
For the purposes of the list display we only need the `data.results` object which is an array of objects discussed below.

###Step Four: Discuss Part of Object Needed for UI

This API has a specific format of the data that is returned, understanding the format of the JSON object will help with rendering the results in `index.html`.

```Javascript
{
  results: [{
    user: {
      gender: "female",
      name: {
        title: "ms",
        first: "manuela",
        last: "velasco"
      },
      location: {
        street: "1969 calle de alberto aguilera",
        city: "la coruña",
        state: "asturias",
        zip: "56298"
      },
      email: "manuela.velasco50@example.com",
      username: "heavybutterfly920",
      password: "enterprise",
      salt: ">egEn6YsO",
      md5: "2dd1894ea9d19bf5479992da95713a3a",
      sha1: "ba230bc400723f470b68e9609ab7d0e6cf123b59",
      sha256: "f4f52bf8c5ad7fc759d1d4156b25a4c7b3d1e2eec6c92d80e508aa0b7946d4ba",
      registered: "1303647245",
      dob: "415458547",
      phone: "994-131-106",
      cell: "626-695-164",
      DNI: "52434048-I",
      picture: {
        large: "http://api.randomuser.me/portraits/women/39.jpg",
        medium: "http://api.randomuser.me/portraits/med/women/39.jpg",
        thumbnail: "http://api.randomuser.me/portraits/thumb/women/39.jpg",
      },
      version: "0.6"
      nationality: "ES"
    },
    seed: "graywolf"
  }]
}
```
based on the format of the data, to get the user first and last name we need to focus on the `user` object that is returned in the result set.
```Javascript
user: {
   gender: "female",
   name: {
      title: "ms",
      first: "manuela",
      last: "velasco"
  }
},
```

So to get the name, we would need Javascript code like this
```Javascript
var firstName = user.name.first;
var lastName = user.name.last;
```
###Step Five: Update controller in `app.js` to use the service

```Javascript
.controller('MainController', function ($scope, MyHttpService) {
    /* BODY OF CONTROLLER - ADD CODE HERE */

    $scope.itemsList = [];


    /**
     * calls the service to get the data to populate the list
     * 
     * this function is NOT exposed to view
     */
    function populateList() {
        MyHttpService.getAllUsers().then(function (_data) {
            $scope.userList = _data.data.results;
        }, function error(_error) {
            alert("Error", _error);
        });
    }

    // To initialize the view, call populateList when controller
    // starts
    populateList();

});
```

###Step Five: Update view in `index.html` to render users

```HTML
<ion-list>
    <!-- add a section header -->
    <ion-item class="item-divider">Some Users</ion-item>
    <!-- iterate thru the list, use data.user.registered as item identifier -->
    <ion-item ng-repeat="data in userList track by data.user.registered ">
        <!-- display the field being used as the id -->
        <div>{{data.user.registered}}</div>
        <!-- css styling to capitalize the user names -->
        <div style="text-transform:capitalize;">
            <!-- display the first and last name -->
            {{data.user.name.first }} {{data.user.name.last}}
        </div>
    </ion-item>
</ion-list>
```

This is what the application should look like when complete, the names displayed will vary for each run of the test application

![](https://github.com/aaronksaunders/hu1/blob/master/images/Screenshot 2015-09-23 00.23.59.png)

Final Source of Working Application
===
`index.html`
```HTML
<!DOCTYPE html>
<html ng-app="serviceTestApp">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="initial-scale=1, maximum-scale=1, 
                   user-scalable=no, width=device-width">
    <link href="http://code.ionicframework.com/1.0.0/css/ionic.min.css" rel="stylesheet">
    <script src="http://code.ionicframework.com/1.0.0/js/ionic.bundle.js"></script>
    <!-- include the javascript app.js source file -->
    <script src="app.js"></script>
</head>

<body ng-controller="MainController">
    <!-- add some ionic style with header -->
    <ion-header-bar class="bar-royal">
        <h1 class="title">Random User $http</h1>
    </ion-header-bar>
    <!-- ionic content area -->
    <ion-content class="padding">
        <ion-list>
            <!-- add a section header -->
            <ion-item class="item-divider">Some Users</ion-item>
            <!-- iterate thru the list, use data.user.registered as item identifier -->
            <ion-item ng-repeat="data in userList track by data.user.registered ">
                <div>{{data.user.registered}}</div>
                <div style="text-transform:capitalize;">
                    {{data.user.name.first }} {{data.user.name.last}}
                </div>
            </ion-item>
        </ion-list>
    </ion-content>
</body>
</html>
```

`app.js`
```Javascript
// this will be the javascript file to hold all of the code for my first app
// create the angular module
angular.module('serviceTestApp', ['ionic'])
    .service('MyHttpService', function ($http) {

        // these are functions exposed to public
        return {
            /**
             * returns all of the data
             */
            getAllUsers: function () {
                return $http.get('https://randomuser.me/api/?results=20');
            }
        }

    })
    .controller('MainController', function ($scope, MyHttpService) {
        /* BODY OF CONTROLLER - ADD CODE HERE */

        $scope.itemsList = [];


        /**
         * calls the service to get the data to populate the list
         * 
         * this function is NOT exposed to view
         */
        function populateList() {
            MyHttpService.getAllUsers().then(function (_data) {
                $scope.userList = _data.data.results;
            }, function error(_error) {
                alert("Error", _error);
            });
        }

        // To initialize the view, call populateList when controller
        // starts
        populateList();

    });
```