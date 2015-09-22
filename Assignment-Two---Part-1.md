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
### Step Three: Update `index.html` to include Ionic List styles & components

Add the code below to have the button call the `$scope` function `handleButtonClick` when the user clicks the button. We will add the function in the `controller` `FirstController` that we created in the second part of this exercise. The the elements below are contained in the parent element `<body ng-controller="FirstController">` adding the function to `FirstController` will make this work.

````HTML
<body ng-controller="FirstController">
  <!-- some code removed here for purpose of example -->
   <ion-item>
   <!-- button goes here -->
      <button class="button button-stable"
              ng-click="handleButtonClick()">
            Click Me Please!
      </button>
   </ion-item>
</body>
````
