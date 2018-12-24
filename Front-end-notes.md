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