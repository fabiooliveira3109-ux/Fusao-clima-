# Fusao-clima-/
├── index.html
├── style.css
└── logo.png   ← (a imagem do logo que você gerou)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Fusão Clima e Refrigeração</title>
  <meta name="description" content="Instalação e manutenção de ar-condicionado em São José dos Campos. Fusão Clima e Refrigeração.">
  <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
  <img src="logo.png" alt="Fusão Clima e Refrigeração" class="logo">
  <h1>Fusão Clima e Refrigeração</h1>
  <p>Soluções completas em climatização e refrigeração</p>
  <a href="https://wa.me/5512991210978" class="btn">Fale no WhatsApp</a>
</header>

<section class="servicos">
  <h2>Serviços</h2>
  <ul>
    <li>Instalação de ar-condicionado</li>
    <li>Manutenção preventiva e corretiva</li>
    <li>Limpeza e higienização</li>
    <li>Refrigeração residencial e comercial</li>
  </ul>
</section>

<section class="sobre">
  <h2>Sobre a empresa</h2>
  <p>
    A Fusão Clima e Refrigeração atua com qualidade, segurança e compromisso,
    oferecendo soluções eficientes em climatização para residências,
    comércios e empresas em São José dos Campos e região.
  </p>
</section>

<section class="contato">
  <h2>Contato</h2>
  <p>📞 (12) 99121-0978</p>
  <p>📧 fabiomirandadeoliveira@outlook.com</p>
  <p>📍 São José dos Campos - SP</p>
</section>

<footer>
  <p>© 2025 Fusão Clima e Refrigeração</p>
</footer>

</body>
</html>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, Helvetica, sans-serif;
}

body {
  background: #f5f7fa;
  color: #333;
}

header {
  background: linear-gradient(135deg, #0a74da, #00a859);
  color: white;
  text-align: center;
  padding: 40px 20px;
}

.logo {
  max-width: 160px;
  margin-bottom: 15px;
}

header h1 {
  font-size: 2rem;
  margin-bottom: 10px;
}

header p {
  font-size: 1.1rem;
  margin-bottom: 20px;
}

.btn {
  display: inline-block;
  background: #25d366;
  color: white;
  padding: 12px 25px;
  border-radius: 30px;
  text-decoration: none;
  font-weight: bold;
}

section {
  padding: 40px 20px;
  max-width: 900px;
  margin: auto;
}

section h2 {
  color: #0a74da;
  margin-bottom: 20px;
  text-align: center;
}

.servicos ul {
  list-style: none;
}

.servicos li {
  background: white;
  margin-bottom: 10px;
  padding: 15px;
  border-left: 5px solid #00a859;
}

.sobre, .contato {
  text-align: center;
}

footer {
  background: #0a74da;
  color: white;
  text-align: center;
  padding: 15px;
  margin-top: 30px;
}

/* Mobile */
@media (max-width: 600px) {
  header h1 {
    font-size: 1.6rem;
  }
}
