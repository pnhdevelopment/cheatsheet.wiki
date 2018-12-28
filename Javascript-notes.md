## fade in images as you scroll down

## slide in images as you scroll down

## form validation

## Primitive data types

JavaScript has only three primitive data types: String, Number, and Boolean. Everything else (if it’s not null or undefined) can have properties added to it.
Note: Even though String is a primitive type ("hi"), there is another incarnation of String in JavaScript which is an object (new String("hi"))


var a = {}; // create a new object 
a.b = 'hello';



## Accordion menu

See:
* https://www.w3schools.com/howto/tryit.asp?filename=tryhow_js_accordion_symbol
* https://codepen.io/fainder/pen/AydHJ



## Closures
JavaScript variables can belong to the local or global scope.

Global variables can be made local (private) with closures.


Variables created without the keyword var, are always global, even if they are created inside a function.




## var, let and const

var declarations are globally scoped or function/locally scoped. It is globally scoped when a var variable is declared outside a function.


let is preferred for variable declaration now. let is block scoped, not function scoped

Just like var, a variable declared with let can be updated within its scope. Unlikevar, a let variable cannot be re-declared within its scope. So while this will work,

    let greeting = "say Hi";
    greeting = "say Hello instead";
this will return an error.

    let greeting = "say Hi";
    let greeting = "say Hello instead";//error: Identifier 'greeting' has already been declared


However, if the same variable is defined in different scopes, there will be no error.

    let greeting = "say Hi";
    if (true) {
        let greeting = "say Hello instead";
        console.log(greeting);//"say Hello instead"
    }
    console.log(greeting);//"say Hi"
Why is there no error? This is because both instances are treated as different variables since they have different scopes.



See also: https://dev.to/sarah_chima/var-let-and-const--whats-the-difference-69e



## Node.js based tooling

* Mocha.js
* Express.js
* Broccoli
* Webpack
* Meteor
* Keystone
* Passport.js
* Socket.io
* MEAN.JS
* ActionHero
* Restify



## Fade in images on load

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
  img {
      opacity: 1;
      transition: opacity 0.3s;
  }

  img[data-src] {
      opacity: 0;
  }
  </style>
</head>
<body>

  <img data-src="https://via.placeholder.com/300/09f/fff.png" alt="">
  
  
  <script>
[].forEach.call(document.querySelectorAll('img[data-src]'), function(img) {
  img.setAttribute('src', img.getAttribute('data-src'));
  img.onload = function() {
    img.removeAttribute('data-src');
  };
});
  </script>

  
</body>
</html>
```





## Toggling classes
```
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
.mystyle {
  width: 100%;
  padding: 25px;
  background-color: coral;
  color: white;
  font-size: 25px;
  box-sizing: border-box;
}
</style>
</head>
<body>

<p>Click the "Try it" button to toggle between adding and removing the "mystyle" class name of the DIV element:</p>

<button>Try it</button>

<div id="myDIV">
This is a DIV element.
</div>

<script>

document.querySelectorAll("button")[0].addEventListener("click", myFunction);

function myFunction() {
   var element = document.getElementById("myDIV");
   element.classList.toggle("mystyle");
}
</script>

</body>
</html>
```



# Responsive image slider (with lazy loading) - pure JS

To be continued...





# Sequential image fade in
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
    body { 
      background: #000;
      margin: 0;
    }
    
    div#cars{
      font-size: 0;
      background: #000;
    }
    
    div#cars img {
      width: 50%;
      height: auto; 
      opacity: 0;
      transition: 0.8s opacity;
    }
    
    div#cars img.visible {
      opacity: 1;
    }
    
  </style>
</head>
<body>

<div id="cars">
  <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/4273/talbot-lago-t23-teardrop-coupé.jpg" alt="Photograph of black Talbot Lago T23 Teardrop Coupé">
  <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/4273/alfa-romeo-bat-7.jpg" alt="Photograph of blue Alfa Romeo BAT-7">
  <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/4273/hispano-suiza-dubonnet-xenia-top.jpg" alt="Photograoh of Hispano-Suiza Dubonnet Xenia from above">
  <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/4273/hispano-suiza-dubonnet-xenia-back.jpg" alt="Photograoh of Hispano-Suiza Dubonnet Xenia from behind">
</div>
  
  
  <script>
    window.onload = function() {
      var cars = document.querySelectorAll("#cars img"), i = 1;
      Array.prototype.forEach.call(cars, function(car) { 
        setTimeout(function(){ car.classList.add("visible") }, 250*i)
        i++;
      })
    };
  </script>
</body>
</html>
```