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

> Introduction of concept of promises with the `$q` library
>    [https://docs.angularjs.org/api/ng/service/$q](https://docs.angularjs.org/api/ng/service/$q)

We need two functions in our service, one to get all of the items in the list and the other to get individual items from the list, `getAllItems()` and `getItemById()`. In this example we will simulate the asynchronous calls by using a timeout before returning the data. In most situations you will be accessing data remotely and it will be asynchronous, promises with the `$q` library help us to manage this.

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
                    if (_itemId > itemsList.length || (_itemId < 0)) {
                        deferred.reject("Invalid Object Id");
                    } else {
                        deferred.resolve(itemsList[_itemId]);
                    } 
                }, 1000);
                return deferred.promise;
            }
          }
    })
````
Please take the time to review the `$q` library to understand how promises work. In the example above in order to simulate the behavior of the `$http` clients we are using [`setTimeout`](https://developer.mozilla.org/en-US/docs/Web/API/WindowTimers/setTimeout) to simulate a delay like you would get from a request to  server.
### Step Three: Update `FirstController` to get data objects from service

We can remove the functions and variables from the earlier exercises. Here we have the controller simplified such that it is using the service `MyDataService`, which is passed in as a parameter to the controller function, to get the data for the view.

Since we have introduced the `$q` library and promises we now need to manage the result or returned value from the promise. we do that using the `then(function(){}, function error(_err){})` pattern.

````Javascript
MyDataService.getAllItems().then(function (_data) 
   // THIS IS CALLED WHEN THE PROMISE IS RESOLVED, ACCEPTED
}, function error(_error){
   // THIS IS CALLED WHEN THE PROMISE IS REJECTED
});
````
In this simple example, we are not going to handle the error condition so the code you will need to added to the `app.js` file inside of the controller is below, please notice the code from the previous example has been removed
````Javascript
.controller('FirstController', function ($scope, MyDataService) {
    /* BODY OF CONTROLLER - ADD CODE HERE */

    $scope.itemsList = [];

    MyDataService.getAllItems().then(function (_data) {
        $scope.itemsList = _data;
    });
});
````
> More information on Promises as a software pattern here [Promises in AngularJS, Explained as a Cartoon](http://andyshora.com/promises-angularjs-explained-as-cartoon.html)

When you run the application, you should get a view that looks similar to the image below.

![](https://github.com/aaronksaunders/hu1/blob/master/images/Screenshot 2015-09-22 11.27.34.png)

### Step Four: Update `FirstController` to support additional actions
In the service, we have a function to get all items, and a function to get an individual item; we have already utilized `MyDataService.getAllItems()` now lets update the application so we can reset the list using that function.

Lets wrap the call in a new private function called `populateList()`, that function will be called when the controller first starts and also when the user clicks a button to refresh the list.

Update the controller in the `app.js` file to the following:
```Javascript
.controller('FirstController', function ($scope, MyDataService) {

    $scope.itemsList = [];

    /**
     * called when user click button in ui to refresh the list
     * 
     * this function is exposed to view
     */
    $scope.getAllItemsBtnClicked = function () {
        populateList();
    }

    /**
     * calls the service to get the data to populate the list
     * 
     * this function is NOT exposed to view
     */
    function populateList() {
        MyDataService.getAllItems().then(function (_data) {
            $scope.itemsList = _data;
        });
    }

    // To initialize the view, call populateList when controller
    // starts
    populateList();

});
```
Next up we need to add a new function to handle getting the individual item, this function will use the `MyDataService.getItemById()` function. I this function we will use the [javascript prompt function](https://developer.mozilla.org/en-US/docs/Web/API/Window/prompt) to get the user to enter an object id to be passed to the function call as a parameter.

We will use the error path of the promise returned from the function call to `MyDataService.getItemById()` to alert the user if a bad id was entered.

Update the controller in the `app.js` file to include the following new function:
```Javascript
// 
/**
 * called when user click button to get one item based
 * on the items id
 * 
 * this function is exposed to view
 */
$scope.getOneItemBtnClicked = function () {
    var objectId = prompt("Please enter object ID", "");
    if (objectId != null) {
        // call service to get data
        MyDataService.getItemById(objectId).then(function (_data) {
            // promise resolved with data
            $scope.itemsList = [_data];
        }, function error(_error) {
            // error trying to get data, promise rejected
            alert("Error accessing data " + _error);
        });
    }
}
```

### Step Five: Update `index.html` to get one item and to also reset the list

Finally we will connect the two new functions to the view by adding new buttons and associating the buttons `ng-click` actions to the new functions we created.

Replace the contents of  the `ion-content` element with the following html
```HTML
<ion-list>
    <!-- add a section header -->
    <ion-item class="item-divider">List of Objects</ion-item>
    <!-- iterate thru each item in the list, use $index as item identifier -->
    <ion-item ng-repeat="item in itemsList track by $index">
        {{$index}} - {{item.name}} - {{item.room}}
        <p>Item = {{item | json}} $index= {{$index}}</p>
    </ion-item>
    <ion-item class="item-divider">Actions</ion-item>
</ion-list>
<ion-item>
    <Button class="button" ng-click="getOneItemBtnClicked()">
        Get Item By ID
    </Button>&nbsp;
    <Button class="button" ng-click="getAllItemsBtnClicked()">
        Reset List
    </Button>
</ion-item>
```
When you run the application, you should see something similar to the images below.

#####List View
![](https://github.com/aaronksaunders/hu1/blob/master/images/Screenshot 2015-09-22 22.02.07.png)
#####Prompt to Select Specific Item by Id
![](https://github.com/aaronksaunders/hu1/blob/master/images/Screenshot 2015-09-22 22.02.31.png)
#####List View with One Item Selected
![](https://github.com/aaronksaunders/hu1/blob/master/images/Screenshot 2015-09-22 22.02.51.png)
#####Prompt to Select Specific Item by Bad Id
![](https://github.com/aaronksaunders/hu1/blob/master/images/Screenshot 2015-09-22 22.03.11.png)
#####Error Message From Rejected Promise
![](https://github.com/aaronksaunders/hu1/blob/master/images/Screenshot 2015-09-22 22.03.24.png)

Final Source of Working Application
===
`index.html`

````HTML
<!DOCTYPE html>
<html ng-app="firstApp">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="initial-scale=1, maximum-scale=1, 
                   user-scalable=no, width=device-width">
    <link href="http://code.ionicframework.com/1.0.0/css/ionic.min.css" rel="stylesheet">
    <script src="http://code.ionicframework.com/1.0.0/js/ionic.bundle.js"></script>
    <!-- include the javascript app.js source file -->
    <script src="app.js"></script>
</head>

<body ng-controller="FirstController">
    <!-- add some ionic style with header -->
    <ion-header-bar class="bar-royal">
        <h1 class="title">Home Page Title</h1>
    </ion-header-bar>
    <!-- ionic content area -->
    <ion-content class="padding">
        <ion-list>
            <!-- add a section header -->
            <ion-item class="item-divider">List of Objects</ion-item>
            <!-- iterate thru each item in the list, use $index as item identifier -->
            <ion-item ng-repeat="item in itemsList track by $index">
                {{$index}} - {{item.name}} - {{item.room}}
                <p>Item = {{item | json}} $index= {{$index}}</p>
            </ion-item>
            <ion-item class="item-divider">Actions</ion-item>
        </ion-list>
        <ion-item>
            <Button class="button" ng-click="getOneItemBtnClicked()">
                Get Item By ID
            </Button>&nbsp;
            <Button class="button" ng-click="getAllItemsBtnClicked()">
                Reset List
            </Button>
        </ion-item>
    </ion-content>
</body>
</html>
````

`app.js`
````Javascript
// this will be the javascript file to hold all of the code for my first app
// create the angular module
angular.module('firstApp', ['ionic'])
    .service('MyDataService', function ($q) {
        // Setup data
        var itemsList = [];
        itemsList.push({
            "name": "big screen TV",
            "room": "Basement"
        });
        itemsList.push({
            "name": "Xbox One",
            "room": "Basement"
        });
        itemsList.push({
            "name": "Ice Maker",
            "room": "Kitchen"
        });
        itemsList.push({
            "name": "China Cabinet",
            "room": "Dining Room"
        });
        itemsList.push({
            "name": "Formal Dinning Set",
            "room": "Dining Room"
        });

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
                    if (_itemId > itemsList.length || (_itemId < 0)) {
                        deferred.reject("Invalid Object Id");
                    } else {
                        deferred.resolve(itemsList[_itemId]);
                    }
                }, 1000);
                return deferred.promise;
            }
        }

    })
.controller('FirstController', function ($scope, MyDataService) {
    /* BODY OF CONTROLLER - ADD CODE HERE */

    $scope.itemsList = [];

// 
/**
 * called when user click button to get one item based
 * on the items id
 * 
 * this function is exposed to view
 */
$scope.getOneItemBtnClicked = function () {
    var objectId = prompt("Please enter object ID", "");
    if (objectId != null) {
        // call service to get data
        MyDataService.getItemById(objectId).then(function (_data) {
            // promise resolved with data
            $scope.itemsList = [_data];
        }, function error(_error) {
            // error trying to get data
            alert("Error accessing data " + _error);
        });
    }
}

    /**
     * called when user click button in ui to refresh the list
     * 
     * this function is exposed to view
     */
    $scope.getAllItemsBtnClicked = function () {
        populateList();
    }

    /**
     * calls the service to get the data to populate the list
     * 
     * this function is NOT exposed to view
     */
    function populateList() {
        MyDataService.getAllItems().then(function (_data) {
            $scope.itemsList = _data;
        });
    }

    // To initialize the view, call populateList when controller
    // starts
    populateList();

});
````