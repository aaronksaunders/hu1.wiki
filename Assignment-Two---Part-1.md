When the assignment is completed, you will have a basic application integrating `ng-repeat` with a list of data objects from the `controller` `$scope`. 

Please see AngularJS documentation for additional information in `ngRepeat`

> [https://docs.angularjs.org/api/ng/directive/ngRepeat](https://docs.angularjs.org/api/ng/directive/ngRepeat)

### Step One: Update `app.js` to include `itemsList` object
### Step Two: Update `index.html` to include `ngRepeat` with `itemsList` object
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
