## This was an in class assignment to add Ionic Framework UI to Application.

When the assignment is completed, you will have a basic application with a single view and a single controller. This is part two of the assignment, please see previous sections before going forward.

In part three, we will add a Ionic Framwork UI components and styles to application so it will begin to look more like a mobile application. We will not go into detail regarding any of the Ionic specific components and styles since they are clearly documented in the Ionic Framework documentation found here.

> [http://ionicframework.com/docs/components/](http://ionicframework.com/docs/components/)

### Step One: Modify `index.html` to `ion-header-bar`

````HTML
<body ng-controller="FirstController">
   <!-- add some ionic style with header -->
   <ion-header-bar class="bar-royal">
        <h1 class="title">Home Page Title</h1>
   </ion-header-bar>
   <p>this should display Aaron Saunders -   {{ myName }}</p>
   <p>
   this should display Aaron -   {{ fullName.first }} <br/>
   this should display Saunders -   {{ fullName.last }}
   </p>
</body>
</html>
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