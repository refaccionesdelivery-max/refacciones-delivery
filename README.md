[index.html](https://github.com/user-attachments/files/22625911/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Refacciones Delivery — Catálogo</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #f4f4f4;
      color: #333;
    }
    header {
      background-color: #0c1b2e;
      color: white;
      padding: 20px;
      text-align: center;
    }
    header img.logo {
      max-width: 140px;
      margin-bottom: 10px;
    }
    header h1 {
      margin: 5px 0;
    }
    header p.frase {
      font-size: 1.2em;
      margin: 5px 0;
    }
    .catalogo {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 20px;
      max-width: 1200px;
      margin: auto;
    }
    .producto {
      background-color: white;
      border: 1px solid #ddd;
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .producto img {
      width: 100%;
      height: auto;
      object-fit: cover;
    }
    .prod-info {
      padding: 15px;
      flex-grow: 1;
    }
    .prod-info h3 {
      margin: 0 0 10px 0;
      font-size: 1.1em;
      color: #0c1b2e;
    }
    .prod-info p.desc {
      margin: 5px 0;
      font-size: 0.95em;
    }
    .prod-info p.precio {
      font-weight: bold;
      color: #c00;
      margin: 10px 0;
      font-size: 1.1em;
    }
    .prod-info a.btn-whatsapp {
      display: inline-block;
      background-color: #25D366;
      color: white;
      text-decoration: none;
      padding: 10px 15px;
      border-radius: 5px;
      font-weight: bold;
    }
    footer {
      background-color: #0c1b2e;
      color: white;
      padding: 20px;
      text-align: center;
    }
  </style>
</head>
<body>

  <header>
    <img class="logo" src="logo.png" alt="Logo Refacciones Delivery" />
    <h1>Refacciones Delivery</h1>
    <p class="frase">¡Urgencia, nuestro lema!</p>
  </header>

  <div class="catalogo" id="catalogo"></div>

  <footer>
    &copy; 2025 Refacciones Delivery | Todos los derechos reservados
  </footer>

  <script>
    const productos = [
      {
        img: "https://i.imgur.com/G7m0HnF.png",
        parte: "23670-0L090",
        marca: "Denso",
        desc: "Inyector Toyota Hilux 2.4 Diesel 100% original",
        precio: "9850",
        wa: "https://wa.me/5216183098635?text=Cotizar%20Inyector%2023670-0L090"
      },
      {
        img: "https://i.imgur.com/1Jdf1dE.png",
        parte: "897354-9320",
        marca: "Holset",
        desc: "Turbo para motor Cummins ISB 6.7L nuevo",
        precio: "14800",
        wa: "https://wa.me/5216183098635?text=Cotizar%20Turbo%20897354-9320"
      },
      {
        img: "https://i.imgur.com/xQC8F8q.png",
        parte: "VG1500040049",
        marca: "Cummins",
        desc: "Empaque de cabeza motor Komatsu 6D114",
        precio: "1900",
        wa: "https://wa.me/5216183098635?text=Cotizar%20Empaque%20VG1500040049"
      },
      {
        img: "https://i.imgur.com/UyXbn9N.png",
        parte: "2654407",
        marca: "Fleetguard",
        desc: "Filtro de combustible Caterpillar C7",
        precio: "320",
        wa: "https://wa.me/5216183098635?text=Cotizar%20Filtro%202654407"
      },
      {
        img: "https://i.imgur.com/3YoGyvP.png",
        parte: "16210-E0340",
        marca: "Toyota",
        desc: "Fan Clutch original Toyota Hilux",
        precio: "2600",
        wa: "https://wa.me/5216183098635?text=Cotizar%20Fan%20Clutch%2016210-E0340"
      }
    ];

    const contenedor = document.getElementById("catalogo");

    productos.forEach(p => {
      const ficha = document.createElement("div");
      ficha.className = "producto";
      ficha.innerHTML = `
        <img src="${p.img}" alt="${p.marca} ${p.parte}" />
        <div class="prod-info">
          <h3>${p.marca} – ${p.parte}</h3>
          <p class="desc">${p.desc}</p>
          <p class="precio">$${p.precio} MXN</p>
          <a class="btn-whatsapp" href="${p.wa}" target="_blank">Cotizar por WhatsApp</a>
        </div>
      `;
      contenedor.appendChild(ficha);
    });
  </script>

</body>
</html>
