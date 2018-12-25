# Backgrounds
```
.header {
	background-color: #fff;
	background-image: url(image.gif);
	background-repeat: no-repeat;
	background-position: top left; 
}

It can be short-handed into the following:

.header {
      background: #fff url(image.gif) no-repeat top left
    }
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

