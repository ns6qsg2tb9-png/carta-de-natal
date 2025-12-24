<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Carta de Natal</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
  margin: 0;
  font-family: Georgia, serif;
  background: linear-gradient(120deg, #8b0000, #1b5e20);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow-x: hidden;
}

/* Neve */
.neve {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 200%;
  background-image: radial-gradient(white 1px, transparent 1px);
  background-size: 40px 40px;
  animation: snow 12s linear infinite;
  opacity: 0.3;
  pointer-events: none;
}

@keyframes snow {
  from { background-position: 0 0; }
  to { background-position: 0 1000px; }
}

/* Envelope */
.envelope {
  background: #c62828;
  width: 300px;
  height: 200px;
  border-radius: 10px;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2em;
  cursor: pointer;
  transition: 0.4s;
}

.envelope:hover {
  transform: scale(1.05);
}

/* Carta */
.carta {
  display: none;
  background: #fdf5e6;
  max-width: 800px;
  padding: 40px;
  border-radius: 15px;
  box-shadow: 0 20px 50px rgba(0,0,0,0.4);
  animation: aparecer 1s ease;
}

@keyframes aparecer {
  from { opacity: 0; transform: translateY(40px); }
  to { opacity: 1; transform: translateY(0); }
}

h1 {
  text-align: center;
  color: #8b0000;
}

p {
  font-size: 1.1em;
  line-height: 1.7;
  color: #333;
}

/* Galeria */
.galeria {
  margin-top: 40px;
}

.galeria h2 {
  text-align: center;
  color: #8b0000;
}

.fotos {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 15px;
  margin-top: 20px;
}

.fotos img {
  width: 100%;
  border-radius: 10px;
  cursor: pointer;
  transition: 0.3s;
}

.fotos img:hover {
  transform: scale(1.05);
}

/* Assinatura */
.assinatura {
  text-align: right;
  font-size: 1.3em;
  color: #8b0000;
  margin-top: 30px;
}

/* Música */
.musica {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: #8b0000;
  color: white;
  border: none;
  padding: 12px 18px;
  border-radius: 25px;
  cursor: pointer;
}
</style>
</head>

<body>

<div class="neve"></div>

<div class="envelope" onclick="abrirCarta()">
  ✉️ Clique para abrir
</div>

<div class="carta" id="carta">
  <h1>🎄 Querida família 🎄</h1>

  <p>Quero aproveitar este tempo de Natal para deixar algumas palavras simples, mas cheias de carinho.</p>

  <p>Que esses dias sejam de paz, amor e união, e que possamos valorizar ainda mais os momentos juntos, as conversas, as risadas e até as diferenças que nos fazem família.</p>

  <p>Que os ensinamentos de Jesus nos inspirem a ter mais empatia, respeito e cuidado uns com os outros no dia a dia.</p>

  <p>Sou muito grato(a) por tudo o que compartilhamos ao longo do ano e por saber que sempre temos uns aos outros.</p>

  <p>Desejo que não faltem saúde, harmonia e muitos motivos para sorrir, hoje e sempre. Que venham mais encontros, histórias boas e lembranças felizes para guardarmos no coração.</p>

  <div class="assinatura">
    Com todo meu carinho,<br>
    <strong>Lucas 🎄❤️</strong>
  </div>

  <div class="galeria">
    <h2>📸 Nossos Momentos</h2>
    <div class="fotos">
      <img src="foto1.jpg">
      <img src="foto2.jpg">
      <img src="foto3.jpg">
      <img src="foto4.jpg">
      <img src="foto5.jpg">
      <img src="foto6.jpg">
    </div>
  </div>
</div>

<audio id="audio" loop>
  <source src="https://cdn.pixabay.com/audio/2022/12/20/audio_0a35c2bb4d.mp3" type="audio/mpeg">
</audio>

<button class="musica" onclick="toggleMusica()">🎵 Música</button>

<script>
function abrirCarta() {
  document.querySelector('.envelope').style.display = 'none';
  document.getElementById('carta').style.display = 'block';
}

let tocando = false;
function toggleMusica() {
  const audio = document.getElementById('audio');
  tocando ? audio.pause() : audio.play();
  tocando = !tocando;
}
</script>

</body>
</html>
