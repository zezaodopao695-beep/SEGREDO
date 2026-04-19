<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Sorteio</title>

<style>
body {
    font-family: Arial;
    background: linear-gradient(135deg, #1e3c72, #2a5298);
    color: white;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

.box {
    background: rgba(0,0,0,0.3);
    padding: 30px;
    border-radius: 15px;
    width: 320px;
    text-align: center;
}

input {
    width: 90%;
    padding: 10px;
    margin: 5px 0;
    border: none;
    border-radius: 8px;
}

button {
    margin-top: 8px;
    padding: 10px;
    width: 100%;
    border: none;
    border-radius: 10px;
    background: #00c9a7;
    color: white;
    font-weight: bold;
    cursor: pointer;
}

.reset {
    background: #ff4b2b;
}

.resultado {
    margin-top: 20px;
    font-size: 20px;
    font-weight: bold;
    min-height: 40px;
}

.rodando {
    animation: piscar 0.1s infinite;
}

@keyframes piscar {
    0% { opacity: 0.2; }
    100% { opacity: 1; }
}
</style>
</head>

<body>

<div class="box">
    <h2>🎡 Sorteio secreto</h2>

    <input type="text" id="nome" placeholder="Nome">
    <input type="text" id="gosto" placeholder="Gosta de...">

    <button onclick="salvar()">Salvar</button>
    <button onclick="sortear()">Sortear</button>
    <button class="reset" onclick="resetar()">Resetar tudo</button>

    <div class="resultado" id="resultado"></div>
</div>

<script>
let todos = JSON.parse(localStorage.getItem("todos")) || [];
let restantes = JSON.parse(localStorage.getItem("restantes")) || [...todos];

function salvar() {
    let nome = document.getElementById("nome").value;
    let gosto = document.getElementById("gosto").value;

    if (nome === "" || gosto === "") {
        alert("Preencha tudo!");
        return;
    }

    let pessoa = {nome, gosto};

    todos.push(pessoa);
    restantes.push(pessoa);

    localStorage.setItem("todos", JSON.stringify(todos));
    localStorage.setItem("restantes", JSON.stringify(restantes));

    document.getElementById("nome").value = "";
    document.getElementById("gosto").value = "";

    alert("Salvo!");
}

function sortear() {
    let resultado = document.getElementById("resultado");

    if (restantes.length === 0) {
        resultado.innerHTML = "⚠️ Todos já foram sorteados!";
        return;
    }

    resultado.classList.add("rodando");

    let contador = 0;

    let intervalo = setInterval(() => {
        let aleatorio = todos[Math.floor(Math.random() * todos.length)];
        resultado.innerHTML = `🎲 ${aleatorio.nome}...`;
        contador++;

        if (contador > 15) {
            clearInterval(intervalo);

            let index = Math.floor(Math.random() * restantes.length);
            let sorteado = restantes.splice(index, 1)[0];

            localStorage.setItem("restantes", JSON.stringify(restantes));

            resultado.classList.remove("rodando");
            resultado.innerHTML = `🎉 ${sorteado.nome} gosta de ${sorteado.gosto}`;
        }

    }, 100);
}

function resetar() {
    if (confirm("Tem certeza que quer apagar tudo?")) {
        localStorage.clear();
        todos = [];
        restantes = [];
        document.getElementById("resultado").innerHTML = "";
    }
}
</script>

</body>
</html>
