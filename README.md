# java-coursh 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Java Course ₹99</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #f4f7fb;
      color: #222;
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, #ff9800, #ff5722);
      color: white;
      text-align: center;
      padding: 60px 20px;
    }

    header h1 {
      font-size: 42px;
      margin-bottom: 10px;
    }

    header p {
      font-size: 20px;
      margin-bottom: 25px;
    }

    .btn {
      display: inline-block;
      background: #fff;
      color: #ff5722;
      padding: 14px 28px;
      border-radius: 8px;
      text-decoration: none;
      font-weight: bold;
      transition: 0.3s;
    }

    .btn:hover {
      background: #222;
      color: white;
    }

    .container {
      width: 90%;
      max-width: 1100px;
      margin: auto;
      padding: 50px 0;
    }

    .section-title {
      text-align: center;
      margin-bottom: 40px;
      font-size: 32px;
      color: #ff5722;
    }

    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 20px;
    }

    .feature-box {
      background: white;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.08);
      text-align: center;
    }

    .feature-box h3 {
      margin-bottom: 12px;
      color: #ff5722;
    }

    .price-box {
      background: white;
      padding: 40px;
      border-radius: 15px;
      text-align: center;
      box-shadow: 0 4px 15px rgba(0,0,0,0.1);
      margin-top: 40px;
    }

    .old-price {
      text-decoration: line-through;
      color: gray;
      font-size: 22px;
    }

    .new-price {
      font-size: 48px;
      color: #28a745;
      margin: 15px 0;
      font-weight: bold;
    }

    .testimonial {
      background: white;
      padding: 25px;
      border-radius: 12px;
      margin-bottom: 20px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.08);
    }

    footer {
      background: #222;
      color: white;
      text-align: center;
      padding: 25px;
      margin-top: 40px;
    }

    .whatsapp {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #25D366;
      color: white;
      padding: 14px 20px;
      border-radius: 50px;
      text-decoration: none;
      font-weight: bold;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }

    @media(max-width:600px){
      header h1 {
        font-size: 30px;
      }

      .new-price {
        font-size: 36px;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>Complete Java Course</h1>
    <p>Learn Java from Beginner to Advanced — Only ₹99</p>
    <a href="#buy" class="btn">Enroll Now</a>
  </header>

  <section class="container">
    <h2 class="section-title">What You Will Learn</h2>

    <div class="features">
      <div class="feature-box">
        <h3>Java Basics</h3>
        <p>Variables, Loops, Arrays, Methods and Core Concepts.</p>
      </div>

      <div class="feature-box">
        <h3>OOPs Concepts</h3>
        <p>Class, Object, Inheritance, Polymorphism and Encapsulation.</p>
      </div>

      <div class="feature-box">
        <h3>Projects</h3>
        <p>Real-world mini projects to improve your coding skills.</p>
      </div>

      <div class="feature-box">
        <h3>Interview Prep</h3>
        <p>Important interview questions and practice programs.</p>
      </div>
    </div>
  </section>

  <section class="container" id="buy">
    <div class="price-box">
      <p class="old-price">Original Price ₹999</p>
      <div class="new-price">₹99</div>
      <p>Lifetime Access + Notes + Certificate</p>
      <br>
      <a href="https://rzp.io" class="btn" target="_blank">Buy Now</a>
    </div>
  </section>

  <section class="container">
    <h2 class="section-title">Student Reviews</h2>

    <div class="testimonial">
      ⭐⭐⭐⭐⭐ <br>
      “Very easy explanation and beginner friendly course.”
    </div>

    <div class="testimonial">
      ⭐⭐⭐⭐⭐ <br>
      “Best Java course in low budget.”
    </div>
  </section>

  <footer>
    <p>© 2026 Java Course | All Rights Reserved</p>
  </footer>

  <a class="whatsapp" href="https://wa.me/916387166858" target="_blank">
    WhatsApp
  </a>

</body>
</html>
