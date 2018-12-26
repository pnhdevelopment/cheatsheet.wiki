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