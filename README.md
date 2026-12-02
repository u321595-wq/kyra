# kyra
Aplicativo social NÉBULA — uma rede simples para publicar mensagens e conectar usuários.


<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NÉBULA</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  background: #100c1b;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  padding: 24px;
  background: #211630;
  color: #d5b5ff;
  font-size: 27px;
  font-weight: bold;
}

main {
  padding: 20px;
  padding-bottom: 90px;
}

h2 { color: #d5b5ff; }

.card {
  background: #251b36;
  padding: 18px;
  border-radius: 16px;
  margin: 15px 0;
}

input, textarea {
  width: 100%;
  padding: 14px;
  margin: 8px 0;
  border: 1px solid #49365e;
  border-radius: 10px;
  background: #171123;
  color: white;
}

button {
  padding: 12px 18px;
  background: #9364ed;
  color: white;
  border: 0;
  border-radius: 10px;
  cursor: pointer;
}

nav {
  position: fixed;
  bottom: 0;
  width: 100%;
  display: flex;
  justify-content: space-around;
  padding: 15px;
  background: #211630;
}

nav button {
  background: transparent;
  color: #d5b5ff;
}

.hidden { display: none; }
</style>
</head>

<body>

<header>☾ NÉBULA</header>

<main>

<section id="login">
  <h2>Entre no seu universo</h2>
  <div class="card">
    <input id="username" placeholder="Seu nome">
    <button onclick="entrar()">Entrar no Nébula ✨</button>
  </div>
</section>

<section id="app" class="hidden">

  <h2 id="welcome"></h2>
  <p>Seu universo, suas conexões.</p>

  <div id="feed">
    <div class="card">
      <b>Luna ✦</b>
      <p>Bem-vindos à Nébula!</p>
      <button onclick="alert('Você curtiu!')">♡ Curtir</button>
    </div>
  </div>

  <div class="card">
    <h3>Nova publicação</h3>
    <textarea id="message"
    placeholder="Compartilhe seus pensamentos..."></textarea>
    <button onclick="publicar()">Publicar</button>
  </div>

  <div class="card">
    <h3>Meu perfil</h3>
    <p id="profile"></p>
    <button onclick="sair()">Sair da conta</button>
  </div>

</section>

</main>

<nav>
<button onclick="mostrar('feed')">⌂ Início</button>
<button onclick="mostrar('community')">♡ Comunidade</button>
<button onclick="mostrar('profile')">♙ Perfil</button>
</nav>

<script>
let usuario = "";

function entrar() {
  usuario = document.getElementById("username").value.trim();

  if (!usuario) {
    alert("Digite seu nome!");
    return;
  }

  document.getElementById("login").classList.add("hidden");
  document.getElementById("app").classList.remove("hidden");

  document.getElementById("welcome").textContent =
    "Olá, " + usuario + "! ✨";

  document.getElementById("profile").textContent =
    "Usuário: " + usuario;
}

function publicar() {
  const mensagem = document.getElementById("message").value.trim();

  if (!mensagem) return;

  const card = document.createElement("div");
  card.className = "card";

  const autor = document.createElement("b");
  autor.textContent = usuario;

  const texto = document.createElement("p");
  texto.textContent = mensagem;

  const curtir = document.createElement("button");
  curtir.textContent = "♡ Curtir";
  curtir.onclick = () => curtir.textContent = "♥ Curtido";

  card.append(autor, texto, curtir);
  document.getElementById("feed").prepend(card);

  document.getElementById("message").value = "";
}

function sair() {
  usuario = "";
  document.getElementById("app").classList.add("hidden");
  document.getElementById("login").classList.remove("hidden");
}

function mostrar(pagina) {
  if (!usuario) return;

  if (pagina === "profile") {
    document.getElementById("profile").scrollIntoView();
  } else if (pagina === "community") {
    alert("Bem-vindo à comunidade Nébula!");
  } else {
    window.scrollTo({top: 0, behavior: "smooth"});
  }
}
</script>

</body>
</html>
