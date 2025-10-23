<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Lander Portalo</title>
  <style>
    body {
      background-color: lightblue;
    <style>
        body { font-family: Arial, sans-serif; }
        h1 { color: #020508; }
        nav a { margin-right: 10px; font-weight: bold; text-decoration: none; color: #0056b3; }
    </style>
</head>
<body>
    <h1>TENISA Munduan</h1>
    <nav>
        <a href="lehena.html">Jokalari hoberenak</a>
        <a href="bigarrena.html">Rafael Nadal</a>
        <a href="hirugarrena.html">Carlos Alcaraz</a>
    </nav>
    <marquee>Web orri honetan, tenisaren inguruko hainbat zehaztapen aurkitu daitezke. Klikatu atal desberdinak eta ezagutu tenisaren mundua!</marquee> 
</body>
</html>
 <!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Imagen Grande</title>
<style>
  body {
    text-align: center; /* zentratu irudia */
    background-color: #f0f0f0;
  }

  img {
    width: 80%; /* pantailaren zabaleraren % 80 hartzen du */
    max-width: 1200px; /* oso handia egitea saihestu */
    height: auto; /* proportzioa mantendu */
    display: block;
    margin: 20px auto; /* separazioa eta zentratuta */
  }
</style>
</head>
<body>
<img src="Tenisa.jpeg" alt="Imagen grande">

</body>
</html>
<h2>Musika</h2>
    <audio controls>
        <source src="./musika (1).mp3" type="audio/mpeg">
        Zure nabigatzaileak ez du audioa erakusten.
    </audio>
</body>
</html>
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>jokua</title>
<style>
  #boton {
    padding: 20px;
    font-size: 20px;
    cursor: pointer;
  }
</style>
</head>
<body>

<h1>Klikatu hemen, jokoa!</h1>
<button id="boton">¡Klikatu!</button>

<script>
  const boton = document.getElementById("boton");
  boton.addEventListener("click", () => {
    const colores = ["red", "green", "blue", "orange", "purple"];
    const color = colores[Math.floor(Math.random() * colores.length)];
    document.body.style.backgroundColor = color;
  });
</script>

</body>
</html>
