<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>GAMING NINJA's</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #0b0b12;
      color: white;
    }
    header {
      position: fixed;
      top: 0; left: 0; right: 0;
      background: rgba(0,0,0,0.7);
      display: flex; justify-content: space-between; align-items: center;
      padding: 15px 30px;
      backdrop-filter: blur(6px);
      z-index: 1000;
    }
    header h1 {
      font-size: 20px;
      font-weight: bold;
      background: linear-gradient(to right, fuchsia, cyan);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    nav a {
      margin: 0 10px;
      text-decoration: none;
      color: #ccc;
    }
    nav a:hover { color: white; }
    section {
      padding: 100px 20px;
      max-width: 1000px;
      margin: auto;
    }
    #hero {
      text-align: center;
      padding-top: 120px;
    }
    #hero h2 {
      font-size: 40px;
      background: linear-gradient(to right, fuchsia, cyan);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    #about, #games, #contact {
      margin-top: 50px;
    }
    .games-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }
    .game-card {
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 15px;
      overflow: hidden;
    }
    .game-card img {
      width: 100%;
      height: 150px;
      object-fit: cover;
    }
    .game-card h3 { margin: 10px; }
    .game-card p { margin: 0 10px 10px; font-size: 14px; color: #ccc; }
    footer {
      text-align: center;
      padding: 20px;
      border-top: 1px solid rgba(255,255,255,0.1);
      color: #aaa;
      margin-top: 40px;
      font-size: 14px;
    }
    button {
      background: linear-gradient(to right, fuchsia, cyan);
      border: none;
      padding: 10px 20px;
      color: white;
      border-radius: 20px;
      cursor: pointer;
      font-weight: bold;
    }
    button:hover {
      opacity: 0.9;
    }
  </style>
</head>
<body>
  <header>
    <h1>GAMING NINJA's</h1>
    <nav>
      <a href="#hero">Home</a>
      <a href="#about">About</a>
      <a href="#games">Games</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section id="hero">
    <h2>Enter the Ninja-Verse</h2>
    <p>Welcome to GAMING NINJA's — A modern hub for gamers, esports & community!</p>
    <button onclick="document.getElementById('games').scrollIntoView({behavior:'smooth'})">
      🎮 Play Now
    </button>
  </section>

  <section id="about">
    <h2>About Us</h2>
    <p>
      GAMING NINJA’s is a next-gen gaming collective. We bring you esports, indie games, and weekly challenges.
      Our mission is to create stylish experiences and a strong gamer community.
    </p>
    <ul>
      <li>✔ Esports tournaments & ladders</li>
      <li>✔ Curated game library</li>
      <li>✔ Community events & challenges</li>
    </ul>
  </section>

  <section id="games">
    <h2>Featured Games</h2>
    <div class="games-grid">
      <div class="game-card">
        <img src="https://images.unsplash.com/photo-1610897644087-123a041b9c53?q=80&w=600&auto=format&fit=crop" alt="BGMI"/>
        <h3>BGMI</h3>
        <p>India’s #1 battle royale game — survive till the last circle!</p>
      </div>
      <div class="game-card">
        <img src="https://images.unsplash.com/photo-1605462863863-10d9e47e15ee?q=80&w=600&auto=format&fit=crop" alt="Shadow Blitz"/>
        <h3>Shadow Blitz</h3>
        <p>Fast-paced neon arcade runner with traps and power-ups.</p>
      </div>
      <div class="game-card">
        <img src="https://images.unsplash.com/photo-1511512578047-dfb367046420?q=80&w=600&auto=format&fit=crop" alt="Mecha Arena"/>
        <h3>Mecha Arena</h3>
        <p>4v4 futuristic mech battles with boosters & ultimates.</p>
      </div>
    </div>
  </section>

  <section id="contact">
    <h2>Join Our Community</h2>
    <p>Get updates, tournaments & exclusive drops. Enter your email below:</p>
    <input type="email" placeholder="Enter your email" style="padding:10px; border-radius:10px; border:none; width:200px;"/>
    <button>Subscribe</button>
  </section>

  <footer>
    © 2025 GAMING NINJA’s — Built with ❤️ for gamers. <br/>
    <strong>Made By : Atharv Shukla</strong>
  </footer>
</body>
</html>
