# slideshow
<!DOCTYPE html>
<html>
<head>
  <title>Simple Slideshow</title>
  <style>
    #slideshow {
      width: 600px;
      height: 400px;
      margin: auto;
      overflow: hidden;
      position: relative;
    }
    #slideshow img {
      width: 100%;
      height: 100%;
      position: absolute;
      opacity: 0;
      transition: opacity 1s;
    }
    #slideshow img.active {
      opacity: 1;
    }
  </style>
</head>
<body>
  <div id="slideshow">
    <img src="image1.jpg" class="active">
    <img src="image2.jpg">
    <img src="image3.jpg">
  </div>

  <script>
    let slides = document.querySelectorAll("#slideshow img");
    let current = 0;

    function showNextSlide() {
      slides[current].classList.remove("active");
      current = (current + 1) % slides.length;
      slides[current].classList.add("active");
    }

    setInterval(showNextSlide, 3000); // change every 3 seconds
  </script>
</body>
</html>
