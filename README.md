<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Misión: Encuentra el Corazón ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

body{
    background: linear-gradient(135deg,#ff9a9e,#fad0c4);
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    padding:20px;
}

.container{
    background:white;
    max-width:600px;
    width:100%;
    padding:30px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 10px 30px rgba(0,0,0,.2);
}

h1{
    color:#e63946;
    margin-bottom:15px;
}

p{
    margin-bottom:20px;
    line-height:1.6;
}

button{
    background:#e63946;
    color:white;
    border:none;
    padding:12px 20px;
    border-radius:10px;
    cursor:pointer;
    font-size:16px;
    margin:8px;
}

button:hover{
    opacity:.9;
}

.hidden{
    display:none;
}

.option{
    display:block;
    width:100%;
}

.hearts{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:15px;
    margin-top:20px;
}

.heart{
    font-size:50px;
    cursor:pointer;
    transition:.3s;
}

.heart:hover{
    transform:scale(1.2);
}

.final{
    animation:fade 1s ease;
}

@keyframes fade{
    from{
        opacity:0;
        transform:translateY(20px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

.big-heart{
    font-size:90px;
    animation:pulse 1s infinite;
}

@keyframes pulse{
    0%{transform:scale(1);}
    50%{transform:scale(1.15);}
    100%{transform:scale(1);}
}
</style>
</head>

<body>

<div class="container">

    <!-- Inicio -->
    <div id="start">
        <h1>Misión: Encuentra el Corazón ❤️</h1>
        <p>
            He escondido un corazón especial.
            Solo alguien que me conoce tan bien como tú podrá encontrarlo.
        </p>

        <button onclick="showLevel1()">Comenzar</button>
    </div>

    <!-- Nivel 1 -->
    <div id="level1" class="hidden">
        <h1>Nivel 1</h1>

        <p><strong>¿Dónde fue nuestra primera cita?</strong></p>

        <button class="option" onclick="wrong()">Parque</button>
        <button class="option" onclick="correct1()">museo</button>
        <button class="option" onclick="wrong()">libreria</button>
        <button class="option" onclick="wrong()">estadio</button>

        <p id="msg1"></p>
    </div>

    <!-- Nivel 2 -->
    <div id="level2" class="hidden">
        <h1>Nivel 2</h1>

        <p>Selecciona el recuerdo correcto ✨</p>

        <button onclick="wrong()">🏛️</button>
        <button onclick="wrong()">🍔</button>
        <button onclick="correct2()">🎵</button>
        <button onclick="wrong()">🏩</button>

        <p id="msg2"></p>
    </div>

    <!-- Nivel 3 -->
    <div id="level3" class="hidden">
        <h1>Nivel 3</h1>

        <p>Encuentra el corazón escondido ❤️</p>

        <div class="hearts">
            <div class="heart" onclick="wrong()">💙</div>
            <div class="heart" onclick="wrong()">💚</div>
            <div class="heart" onclick="wrong()">🖤</div>
            <div class="heart" onclick="wrong()">💜</div>
            <div class="heart" onclick="finish()">❤️</div>
            <div class="heart" onclick="wrong()">🤍</div>
        </div>

        <p id="msg3"></p>
    </div>

    <!-- Final -->
    <div id="final" class="hidden final">

        <div class="big-heart">❤️</div>

        <h1>¡Lo lograste!</h1>

        <p>
            Felicidades, encontraste el corazón que escondí.
        </p>

        <p>
            Pero la verdad es que nunca estuvo aquí...
            siempre ha estado contigo. ❤️
        </p>

        <p>
            Gracias por todos los momentos que compartimos.
            Eres una persona muy especial para mí.
        </p>

        <h2>Te quiero muchísimo 💕</h2>

    </div>

</div>

<script>

function showLevel1(){
    document.getElementById("start").classList.add("hidden");
    document.getElementById("level1").classList.remove("hidden");
}

function wrong(){
    alert("Ups... intenta de nuevo ❤️");
}

function correct1(){
    document.getElementById("msg1").innerHTML =
    "¡Correcto! Sabía que lo recordarías 😊";

    setTimeout(()=>{
        document.getElementById("level1").classList.add("hidden");
        document.getElementById("level2").classList.remove("hidden");
    },1200);
}

function correct2(){
    document.getElementById("msg2").innerHTML =
    "¡Sí! Esa canción me recuerda mucho a nosotros 🎵❤️";

    setTimeout(()=>{
        document.getElementById("level2").classList.add("hidden");
        document.getElementById("level3").classList.remove("hidden");
    },1500);
}

function finish(){
    document.getElementById("level3").classList.add("hidden");
    document.getElementById("final").classList.remove("hidden");
}

</script>

</body>
</html>
