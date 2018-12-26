# Table of contents

* [Responsive image columns](#responsive-image-columns)
* [Sticky footer](#sticky-footer)
* [Centering things](#centering-things)
* [CSS Resets](#css-resets)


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

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <style>
    body{
      margin: 0;
    }
    .Site {
      display: flex;
      min-height: 100vh;
      flex-direction: column;
    }

    .Site-content {
      flex: 1;
    }
    footer{
      background: grey;
      padding: 1rem;
    }
  </style>
</head>

  <body class="Site">
  <header>Header</header>
  <main class="Site-content">Site content</main>
  <footer>Footer</footer>
</body>
</html>
```

# Centering things

## Vertically and horizontally

```
  <style>
    section {
        position: absolute;
        top: 50%;
        left: 50%;
        margin-right: -50%;
        transform: translate(-50%, -50%);
        border: 1px solid black;
    }
  </style>
  <section>
    <h1>Nicely centered</h1>
    <p>This text block is vertically centered.
    <p>Horizontally, too, if the window is wide enough.
  </section>
```

## Horizontally centering a block element
```
<style>
.center {
  margin: auto;
  width: 60%;
  border: 3px solid #73AD21;
  padding: 10px;
}
</style>
<div class="center">
  <p>Using margin:auto will not work in IE8, unless a !DOCTYPE is declared.</p>
</div>
```


## Horizontally centering an inline-block element
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <style>
    body{
      text-align: center;
    }
  .container {
    border: 1px solid black;
    width: 500px;
    display: inline-block;
  }
  </style>
  
</head>
<body>
  
<div class="container">
  <P>This small paragraph...
</div>
    
</body>
</html>
```

## Horizontally centering a block element

```
<!DOCTYPE html>
<html>
<head>
<style>
img {
  display: block;
  margin-left: auto;
  margin-right: auto;
  width:40%;
}
</style>
</head>
<body>

<h2>Center an Image</h2>
<p>To center an image, set left and right margin to auto, and make it into a block element.</p>

<img src="https://www.w3schools.com/css/paris.jpg" alt="Paris" >

</body>
</html>
```


# CSS Resets

* https://bitsofco.de/a-look-at-css-resets-in-2018
* https://meyerweb.com/eric/tools/css/reset
* https://css-tricks.com/reboot-resets-reasoning