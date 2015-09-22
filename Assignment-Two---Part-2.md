When the assignment is completed, you will have a basic application integrating `ng-repeat` with a list of data objects from the `controller` `$scope`. We will introduce the concept of an AngularJS service for retrieve the data in your application. 

Please see AngularJS documentation for additional information on Services

> [https://docs.angularjs.org/guide/services](https://docs.angularjs.org/guide/services)

### Step One: Update `app.js` to include new service module in app
````Javascript
// this will be the javascript file to hold all of the code for my first app
// create the angular module
angular.module('firstApp', ['ionic'])
    .service('MyDataService', function () {
        // CODE GOES HERE
    })
    .controller('FirstController', function ($scope) {
       // CODE GOES HERE
    });
````
### Step Two: Create functions to hold logic for new service module

Introduction of concept of promises with the `$q` library
   [https://docs.angularjs.org/api/ng/service/$q](https://docs.angularjs.org/api/ng/service/$q)

We need two functions in our service, one to get all of the items in the list and the other to get individual items from the list, `getAllItems()` and `getItemById`. In this example we will simulate the asynchronous calls by using a timeout before returning the data. In most situations you will be accessing data remotely and it will be asynchronous, promises with the `$q` library help us to manage this.

In our service we will need access to the `$q` library so it must be passed in as a parameter

````Javascript
// this will be the javascript file to hold all of the code for my first app
// create the angular module
angular.module('firstApp', ['ionic'])
    .service('MyDataService', function ($q) {
        // CODE GOES HERE
        // these are functions exposed to public
        return {
            /**
            * returns all of the data
            */
            getAllItems: function () {
                var deferred = $q.defer();
                setTimeout(function () {
                    deferred.resolve(itemsList);
                }, 500);
                return deferred.promise;
            },
            /**
            * Gets item by specific id
            * @param   {Number}  _itemId index in the array
            * @returns {Promise}
            */
            getItemById: function (_itemId) {
                var deferred = $q.defer();
                setTimeout(function () {
                    deferred.resolve(itemsList[_itemId]);
                }, 1000);
                return deferred.promise;
            }
          }
    })
````
### Step Three: Update `index.html` to include `service.js` with `itemsList` object
### Step Four: Update `FirstController` to get data objects from service