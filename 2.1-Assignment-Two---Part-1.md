When the assignment is completed, you will have a basic application integrating `ng-repeat` with a list of data objects from the `controller` `$scope`. 

Please see AngularJS documentation for additional information in `ngRepeat`

> [https://docs.angularjs.org/api/ng/directive/ngRepeat](https://docs.angularjs.org/api/ng/directive/ngRepeat)

### Step One: Update `app.js` to include `itemsList` object

Lets clean up some of the code from the previous example, start by removing everything from inside of the `ion-content` element in the `index.html` file, code should look like this.

````HTML
<!DOCTYPE html>
<html  ng-app="firstApp">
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
   </ion-content>
</body>
</html>
````
### Step Two: Update `index.html` to include `ngRepeat` with `itemsList` object

We will create a list in the page that will show data from a `$scope` variable called `itemsList` that will be created in the controller. The components and styling will be default Ionic Framework content, please see documentation for additional information in the `ion-list` and `ion-item`.

Our data that we will display in the list is a JSON object with two properties, `name` and `room`, this is how the HTML and Ionic components using `ng-repeat` would look to render the list

````HTML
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
            </ion-item>
      </ion-list>
   </ion-content>
</body>
````
### Step Three: Update `app.js` to include `$scope` variable for the view

We are going to do this in two steps so the code is prepared for the next assignment. So we will first create the variable to hold the data. Since this data needs to be visible in the view, we need to create a `$scope` variable.

The code below is added to the controller `FirstController` since that controller is bound to the `body` element in the view, `index.html` file.

````Javascript
$scope.itemsList = [];
````
Next we want to have a function that can be called to set the data in `$scope.itemsList` so we will add a function called `populateList` that will added items to the array.

For the javascript beginner, `push` just adds the object to the array, [see documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push) 

````Javascript
   /**
   * fills the itemsList variable with data to be displayed on the page
   */
   function populateList() {
      // adds a new element (specified JSON object) to $scope.itemsList
      $scope.itemsList.push({"name":"big screen TV", "room":"Basement"});
      $scope.itemsList.push({"name":"Xbox One", "room":"Basement"});
      $scope.itemsList.push({"name":"Ice Maker", "room":"Kitchen"});
      $scope.itemsList.push({"name":"China Cabinet", "room":"Dining Room"});
   }
````
Finally we will call the function in the controller to get the data to display in the view

````Javascript
   // call function to populate list
   populateList();
````
When you run the application, you should get a view that looks similar to the image below.

![](https://github.com/aaronksaunders/hu1/blob/master/images/Screenshot 2015-09-22 11.03.45.png)


Final Source of Working Application
===
`index.html`

````HTML
<!DOCTYPE html>
<html  ng-app="firstApp">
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
            </ion-item>
      </ion-list>
   </ion-content>
</body>
</html>
````

`app.js`
````Javascript
// this will be the javascript file to hold all of the code for my first app
// create the angular module
angular.module('firstApp',['ionic'])
.controller('FirstController', function($scope) {
  /* BODY OF CONTROLLER - ADD CODE HERE */

    $scope.itemsList = [];

    // this function is exposed to view
    $scope.handleButtonClick = function() {
        alert("User Clicked Me");
    }

   $scope.myName = "Aaron Saunders"

   $scope.fullName = {
      "first" : "Aaron",
      "last"  : "Saunders"
   };

   /**
   * fills the itemsList variable with data to be displayed on the page
   */
   function populateList() {
      // adds a new element (specified JSON object) to $scope.itemsList
      $scope.itemsList.push({"name":"big screen TV", "room":"Basement"});
      $scope.itemsList.push({"name":"Xbox One", "room":"Basement"});
      $scope.itemsList.push({"name":"Ice Maker", "room":"Kitchen"});
      $scope.itemsList.push({"name":"China Cabinet", "room":"Dining Room"});
   }

   // call function to populate list
   populateList();
});
````
