Welcome to the Moshate-website wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Moshate Wa Thuto Youth Upliftment</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <div class="container">
      <h1>Welcome to Moshate Wa Thuto Youth Upliftment</h1>
      <nav>
        <ul>
          <li><a href="#about">About</a></li>
          <li><a href="#services">Services</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <section class="hero">
    <div class="hero-content">
      <h2>Empowering Youth Through Education and Social Awareness</h2>
      <p>Join us in building a brighter future!</p>
      <a href="#services" class="cta-btn">Get Involved</a>
    </div>
  </section>

  <section id="about" class="about">
    <h2>About Us</h2>
    <p>Moshate Wa Thuto Youth Upliftment is dedicated to empowering youth through education, social awareness, and community engagement. Our mission is rooted in the belief that education is the key to liberation.</p>
  </section>

  <section id="services" class="services">
    <h2>Our Services</h2>
    <div class="service-card">
      <h3>School Retention & Performance</h3>
      <p>We ensure no learner misses school due to lack of resources.</p>
    </div>
    <div class="service-card">
      <h3>Social Awareness</h3>
      <p>We raise awareness on important issues like teenage pregnancy and gangsterism.</p>
    </div>
    <div class="service-card">
      <h3>Matriculant Empowerment</h3>
      <p>We assist matriculants with higher education and bursary applications.</p>
    </div>
  </section>

  <footer id="contact">
    <p>Contact us at: <a href="mailto:donaldkamogelo85@gmail.com">donaldkamogelo85@gmail.com</a></p>
    <p>&copy; 2025 Moshate Wa Thuto Youth Upliftment. All rights reserved.</p>
  </footer>
</body>
</html>
/* Reset default styles */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Arial', sans-serif;
  line-height: 1.6;
}

header {
  background: linear-gradient(to right, #ff7f50, #ff1493);
  color: #fff;
  padding: 20px 0;
  text-align: center;
}

header h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
}

header nav ul {
  list-style: none;
}

header nav ul li {
  display: inline-block;
  margin: 0 15px;
}

header nav ul li a {
  color: #fff;
  font-size: 1.2rem;
  text-decoration: none;
}

.hero {
  background: url('hero-banner.jpg') no-repeat center center/cover;
  color: #fff;
  text-align: center;
  padding: 80px 20px;
}

.hero-content h2 {
  font-size: 2.5rem;
  margin-bottom: 20px;
}

.hero-content p {
  font-size: 1.2rem;
  margin-bottom: 30px;
}

.cta-btn {
  padding: 10px 20px;
  background: #ff1493;
  color: #fff;
  font-size: 1.2rem;
  text-decoration: none;
  border-radius: 5px;
  transition: background-color 0.3s ease;
}

.cta-btn:hover {
  background-color: #ff7f50;
}

.about, .services {
  text-align: center;
  padding: 50px 20px;
}

.about h2, .services h2 {
  font-size: 2rem;
  margin-bottom: 20px;
}

.service-card {
  background-color: #f0f8ff;
  border-radius: 8px;
  padding: 20px;
  margin: 10px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  display: inline-block;
  width: 30%;
  text-align: center;
}

.service-card h3 {
  font-size: 1.5rem;
  color: #ff1493;
}

footer {
  background: #333;
  color: #fff;
  text-align: center;
  padding: 20px 0;
}

footer a {
  color: #ff1493;
  text-decoration: none;
}

footer a:hover {
  text-decoration: underline;
}
