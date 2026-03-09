<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Anoop's Portfolio</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #6a11cb, #2575fc);
      color: #fff;
    }
    header {
      text-align: center;
      padding: 60px 20px;
    }
    header h1 {
      font-size: 3em;
      margin: 0;
    }
    header p {
      font-size: 1.2em;
      opacity: 0.8;
    }
    nav {
      display: flex;
      justify-content: center;
      gap: 30px;
      margin-top: 20px;
    }
    nav a {
      color: #fff;
      text-decoration: none;
      font-weight: bold;
      transition: color 0.3s;
    }
    nav a:hover {
      color: #ffd700;
    }
    section {
      padding: 60px 20px;
      text-align: center;
    }
    .card {
      background: rgba(255,255,255,0.1);
      border-radius: 12px;
      padding: 20px;
      margin: 20px auto;
      max-width: 600px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      transition: transform 0.3s;
    }
    .card:hover {
      transform: scale(1.05);
    }
    footer {
      text-align: center;
      padding: 20px;
      background: rgba(0,0,0,0.3);
    }
  </style>
</head>
<body>
  <header>
    <h1>Welcome to My World</h1>
    <p>Showcasing my creativity and web skills</p>
    <nav>
      <a href="#about">About</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section id="about">
    <div class="card">
      <h2>About Me</h2>
      <p>Hello! I'm Anoop, passionate about web development and design. This site is a reflection of my talent and creativity.</p>
    </div>
  </section>

  <section id="projects">
    <div class="card">
      <h2>Projects</h2>
      <p>Here you can showcase your best work — websites, designs, or experiments.</p>
    </div>
  </section>

  <section id="contact">
    <div class="card">
      <h2>Contact</h2>
      <p>Email: ay5665271@gmail.com</p>
      <p>instagram : ahir__anoop__08</p>
    </div>
  </section>

  <footer>
    <p>© 2026 Anoop | Crafted with ❤️</p>
  </footer>
</body>
</html>
