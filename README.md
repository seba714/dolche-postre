# dolche-postre
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Dolche Postre</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background-color: #fff5f7;
    }
    header {
      background-color: #ff6b81;
      color: white;
      text-align: center;
      padding: 20px;
    }
    header img {
      max-width: 250px;
      margin-bottom: 10px;
    }
    h2 {
      text-align: center;
      margin-top: 30px;
      color: #444;
    }
    .container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 20px;
    }
    .card {
      background: white;
      border-radius: 15px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      overflow: hidden;
      transition: transform 0.2s;
      text-align: center;
    }
    .card:hover {
      transform: scale(1.05);
    }
    .card img {
      width: 100%;
      height: 180px;
      object-fit: cover;
    }
    .card h3 {
      margin: 10px;
    }
    .card p {
      margin: 10px;
      color: #555;
    }
    .price {
      font-weight: bold;
      color: #ff6b81;
      margin-bottom: 10px;
    }
    footer {
      text-align: center;
      padding: 15px;
      background-color: #ff6b81;
      color: white;
      margin-top: 20px;
    }
  </style>
</head>
<body>

<header>
  <img src="logo.png" alt="Dolche Postre">
  <p>Postres & Bombones</p>
  <p><strong>$60 c/u | 2x $110 | 3x $150</strong></p>
</header>

<h2>Postres</h2>
<div class="container">

  <div class="card">
    <img src="https://source.unsplash.com/300x200/?peach-dessert" alt="Durazno">
    <h3>Postre Durazno</h3>
    <p>Galletitas de vainilla, chantilly, dulce de leche y durazno.</p>
    <div class="price">$60</div>
  </div>

  <div class="card">
    <img src="https://source.unsplash.com/300x200/?chocolate-dessert" alt="Chocolinas">
    <h3>Postre Chocolinas</h3>
    <p>Chocolinas, chantilly y dulce de leche.</p>
    <div class="price">$60</div>
  </div>

  <div class="card">
    <img src="https://source.unsplash.com/300x200/?oreo-dessert" alt="Oreo">
    <h3>Postre Oreo</h3>
    <p>Oreo, chantilly y dulce de leche.</p>
    <div class="price">$60</div>
  </div>

</div>

<h2>Bombones</h2>
<div class="container">

  <div class="card">
    <img src="https://source.unsplash.com/300x200/?chocolate-heart" alt="Corazon">
    <h3>Corazón Grande</h3>
    <p>Rellenos: Oreo, Chocolinas o Mini bombones.</p>
    <div class="price">$390</div>
  </div>

  <div class="card">
    <img src="https://source.unsplash.com/300x200/?chocolates" alt="Mini bombones">
    <h3>Mini Bombones Rellenos</h3>
    <p>6x $120 | 9x $150 | 12x $200<br>10 sin relleno $140</p>
  </div>

</div>

<footer>
  <p>📞 093 708 244</p>
  <p>© 2026 Dolche Postre</p>
</footer>

</body>
</html>
