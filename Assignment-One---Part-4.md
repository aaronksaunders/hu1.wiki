## This was an in class assignment to add additional interaction to Application.

When the assignment is completed, you will have a basic application integrating `ng-click` with a `controller` `$scope` function. This is part four of the assignment, please see previous sections before going forward.

In part four please see angularjs documentation for additional information in `ng-click`

> [https://docs.angularjs.org/api/ng/directive/ngClick](https://docs.angularjs.org/api/ng/directive/ngClick)

### Step One: Modify `index.html` to include `ng-click`

Add the code below to have the button call the `$scope` function `handleButtonClick` when the user clicks the button. We will add the function in the `controller` `FirstController` that we created in the second part of this exercise. The the elements below are contained in the parent element `<body ng-controller="FirstController">` adding the function to `FirstController` will make this work.

````HTML
 <ion-item>
    <!-- button goes here -->
    <button class="button button-stable"
            ng-click="handleButtonClick()">
       Click Me Please!
    </button>
 </ion-item>
````

### Step Two: Modify `index.html` to `ion-content`
````HTML
<body ng-controller="FirstController">
   <!-- add some ionic style with header -->
   <ion-header-bar class="bar-royal">
        <h1 class="title">Home Page Title</h1>
   </ion-header-bar>
   <!-- ionic content area -->
   <ion-content class="padding">
       <p>this should display Aaron Saunders -   {{ myName }}</p>
       <p>
       this should display Aaron -   {{ fullName.first }} <br/>
       this should display Saunders -   {{ fullName.last }}
      </p>
   </ion-content>
</body>
</html>
````
When you refresh your page in the browser's, your browser should look similar to the image below
![](https://github.com/aaronksaunders/hu1/blob/master/images/Screenshot 2015-09-21 21.41.39.png)

### Step Three: Modify `index.html` to include an Ionic styled button

We will separate the content area that contains the `$scope` variable into two seperate sections, one for the variables above and another for the new button using the ionic `item` class.
````HTML
   <!-- ionic content area -->
   <ion-content class="padding">
       <ion-item>
          <p>this should display Aaron Saunders -   {{ myName }}</p>
          <p>
          this should display Aaron -   {{ fullName.first }} <br/>
          this should display Saunders -   {{ fullName.last }}
          </p>
      </ion-item>
      <ion-item>
      <!-- button goes here -->
      </ion-item>
   </ion-content>
````
The `Button` is defined in the Ionic Framework components documentation. We will have the button respond to clicks in the next section but for now lets focus on getting in rendered in the html view. Use the code below to render the button.

````HTML
   <ion-item>
   <!-- button goes here -->
      <button class="button button-stable">
            Click Me Please!
      </button>
   </ion-item>
````

When you refresh your page in the browser's, your browser should look similar to the image below
![](https://github.com/aaronksaunders/hu1/blob/master/images/Screenshot 2015-09-21 22.07.27.png)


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
<body ng-controller="FirstController"> <!-- ADDED ATTRIBUTE HERE -->
   <!-- add some ionic style with header -->
   <ion-header-bar class="bar-royal">
        <h1 class="title">Home Page Title</h1>
   </ion-header-bar>
   <!-- ionic content area -->
   <ion-content class="padding">
       <ion-item>
          <p>this should display Aaron Saunders -   {{ myName }}</p>
          <p>
          this should display Aaron -   {{ fullName.first }} <br/>
          this should display Saunders -   {{ fullName.last }}
          </p>
      </ion-item>
      <ion-item>
         <!-- button goes here -->
         <button class="button button-stable">
            Click Me Please!
         </button>
      </ion-item>
   </ion-content>
</body>
</html>
````

`app.js`
````Javascript
// this will be the javascript file to hold
// all of the code for my first app
// create the angular module
angular.module('firstApp',['ionic'])
.controller('FirstController', function($scope) {
  /* BODY OF CONTROLLER - ADD CODE HERE */

   $scope.myName = "Aaron Saunders"

   $scope.fullName = {
      "first" : "Aaron",
      "last"  : "Saunders"
   };
});
````