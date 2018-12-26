


# Responsive image columns
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
    img{
      width:100%;
      margin-bottom: 1rem;
    }
    @media (max-width: 500px) {
        .wrapper {
            column-count: 2;
            -webkit-column-count: 2; /* Chrome, Safari, Opera */
            -moz-column-count: 2; /* Firefox */
        }
    }

    @media (min-width: 500px) {
        .wrapper {
            column-count: 3;
            -webkit-column-count: 3; /* Chrome, Safari, Opera */
            -moz-column-count: 3; /* Firefox */
        }
    }
    @media (min-width: 800px) {
        .wrapper {
            column-count: 4;
            -webkit-column-count: 4; /* Chrome, Safari, Opera */
            -moz-column-count: 4; /* Firefox */
        }
    }
  </style>
</head>
<body>

  
  <div class="wrapper">
    <img src="https://www.w3schools.com/w3images/wedding.jpg">
    <img src="https://www.w3schools.com/w3images/rocks.jpg">
    <img src="https://www.w3schools.com/w3images/falls2.jpg">
    <img src="https://www.w3schools.com/w3images/paris.jpg">
    <img src="https://www.w3schools.com/w3images/nature.jpg">
    <img src="https://www.w3schools.com/w3images/mist.jpg">
    <img src="https://www.w3schools.com/w3images/paris.jpg">
    <img src="https://www.w3schools.com/w3images/rocks.jpg">
    <img src="https://www.w3schools.com/w3images/falls2.jpg">
    <img src="https://www.w3schools.com/w3images/paris.jpg">
    <img src="https://www.w3schools.com/w3images/nature.jpg">
    <img src="https://www.w3schools.com/w3images/mist.jpg">
    <img src="https://www.w3schools.com/w3images/paris.jpg">
    <img src="https://www.w3schools.com/w3images/underwater.jpg">
    <img src="https://www.w3schools.com/w3images/ocean.jpg">
    <img src="https://www.w3schools.com/w3images/wedding.jpg">
    <img src="https://www.w3schools.com/w3images/mountainskies.jpg">
    <img src="https://www.w3schools.com/w3images/rocks.jpg">
    <img src="https://www.w3schools.com/w3images/underwater.jpg">
  </div>
  
</body>
</html>
```


# Sticky footer

#footer {
   position:fixed;
   left:0px;
   bottom:0px;
   height:32px;
   width:100%;
   background:#333;
}
/* IE 6 */
* html #footer {
   position:absolute;
   top:expression((0-(footer.offsetHeight)+(document.documentElement.clientHeight ? document.documentElement.clientHeight : document.body.clientHeight)+(ignoreMe = document.documentElement.scrollTop ? document.documentElement.scrollTop : document.body.scrollTop))+'px');
}



# Add a “loading image” to, well, loading images
img {
   background: url(loader.gif) no−repeat 50% 50%;
}



# Add a drop cap
A.k.a. how to make the first letter of your article bigger than the rest, all classic style.




# Having multiple columns
#columns-3 {
   text-align: justify;
   -moz-column-count: 3;
   -moz-column-gap: 12px;
   -moz-column-rule: 1px solid #c4c8cc;
   -webkit-column-count: 3;
   -webkit-column-gap: 12px;
   -webkit-column-rule: 1px solid #c4c8cc;
}



# Basic Link Rollover as CSS Sprite

a {
       display: block;
       background: url(sprite.png) no-repeat;
       height: 30px;
       width: 250px;
}

a:hover {
       background-position: 0 -30px;
}




# CSS Resets

https://bitsofco.de/a-look-at-css-resets-in-2018/
https://meyerweb.com/eric/tools/css/reset/
https://css-tricks.com/reboot-resets-reasoning/
