# Ivy-s-love
&lt;3
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Playlist</title>
<style>
    body {
        margin: 0;
        background: #e6f2ff;
        font-family: 'Arial Rounded MT', sans-serif;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        overflow: hidden;
    }

    /* Pantalla de bienvenida */
    #welcome {
        position: absolute;
        width: 100%;
        height: 100%;
        background: #e6f2ff;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        transition: opacity 0.6s ease;
        z-index: 10;
    }

    #welcome h1 {
        font-size: 32px;
        color: #6ba4d9;
        margin-bottom: 10px;
    }

    #welcome p {
        font-size: 18px;
        color: #7fb1e0;
        margin-bottom: 25px;
    }

    #enter-btn {
        background: #bcdcff;
        padding: 12px 28px;
        border-radius: 25px;
        cursor: pointer;
        color: white;
        border: none;
        font-size: 18px;
        transition: transform 0.2s ease;
    }

    #enter-btn:hover {
        transform: scale(1.08);
    }

    /* Kaoemoji explosion <3 */
    .heart {
        position: absolute;
        font-size: 22px;
        color: #a3d4ff;
        opacity: 0;
        animation: fly 1s ease forwards;
    }

    @keyframes fly {
        0% { transform: translateY(0) scale(1); opacity: 1; }
        100% { transform: translateY(-60px) scale(1.8); opacity: 0; }
    }

    /* Contenedor principal */
    .player-container {
        width: 360px;
        background: white;
        border-radius: 28px;
        padding: 20px;
        border: 3px solid #bad7ff;
        display: none;
        flex-direction: column;
        box-shadow: 0 8px 20px rgba(0,0,0,0.1);
    }

    .title-left {
        font-size: 26px;
        color: #6ba4d9;
        margin-bottom: 5px;
        text-align: center;
    }

    .subtitle-left {
        font-size: 14px;
        color: #7faedd;
        text-align: center;
        margin-bottom: 18px;
    }

    /* Carrusel */
    .carousel {
        position: relative;
        width: 100%;
        height: 200px;
        overflow: hidden;
        border-radius: 16px;
        margin-bottom: 15px;
    }

    .slide {
        position: absolute;
        width: 100%;
        height: 100%;
        opacity: 0;
        transition: opacity 1.2s ease;
    }

    .slide.active {
        opacity: 1;
    }

    .slide img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        border-radius: 16px;
        transition: transform 0.4s ease;
    }

    .slide img:hover {
        transform: scale(1.05);
    }

    /* Botones */
    .controls {
        display: flex;
        justify-content: space-between;
        margin-bottom: 15px;
    }

    .controls button {
        background: #c4e1ff;
        border: none;
        padding: 8px 15px;
        border-radius: 20px;
        color: white;
        cursor: pointer;
        font-size: 14px;
        transition: 0.2s;
    }

    .controls button:hover {
        transform: scale(1.1);
    }

    audio {
        width: 100%;
        margin-top: 10px;
    }

    .lyrics {
        margin-top: 10px;
        color: #7faedd;
        font-size: 13px;
        text-align: center;
    }

</style>
</head>

<body>

<!-- BIENVENIDA -->
<div id="welcome">
    <h1>someone sent you a playlist</h1>
    <p>for my one and only love, sebas</p>
    <button id="enter-btn">Ingresar</button>
</div>

<!-- CONTENIDO PRINCIPAL -->
<div class="player-container" id="main">

    <div class="title-left">Playlist</div>
    <div class="subtitle-left">Songs that remind me of you</div>

    <div class="carousel" id="carousel">
        <!-- Slide 1 -->
        <div class="slide active">
            <img src="AQUI-TU-FOTO-1.jpg">
        </div>
        <!-- Slide 2 -->
        <div class="slide">
            <img src="AQUI-TU-FOTO-2.jpg">
        </div>
        <!-- Slide 3 -->
        <div class="slide">
            <img src="AQUI-TU-FOTO-3.jpg">
        </div>
    </div>

    <div class="controls">
        <button id="prev">◀</button>
        <button id="next">▶</button>
    </div>

    <audio id="audio" controls>
        <source src="AQUI-TU-CANCION.mp3" type="audio/mp3">
    </audio>

    <div class="lyrics" id="lyrics">
        Aquí irán letras o subtítulos de tu canción 💙
    </div>

</div>

<script>
/* ❤️ Animación Kaoemoji <3 */
document.getElementById("enter-btn").addEventListener("click", () => {
    for (let i = 0; i < 10; i++) {
        let heart = document.createElement("div");
        heart.className = "heart";
        heart.innerHTML = "&lt;3";
        heart.style.left = (window.innerWidth / 2 + (Math.random() * 100 - 50)) + "px";
        heart.style.top = (window.innerHeight / 2) + "px";
        document.body.appendChild(heart);

        setTimeout(() => heart.remove(), 1200);
    }

    document.getElementById("welcome").style.opacity = 0;
    setTimeout(() => {
        document.getElementById("welcome").style.display = "none";
        document.getElementById("main").style.display = "flex";
    }, 600);
});

/* 🎵 Carrusel suave */
let index = 0;
const slides = document.querySelectorAll(".slide");

function showSlide(i) {
    slides.forEach(slide => slide.classList.remove("active"));
    slides[i].classList.add("active");
}

document.getElementById("next").onclick = () => {
    index = (index + 1) % slides.length;
    showSlide(index);
};

document.getElementById("prev").onclick = () => {
    index = (index - 1 + slides.length) % slides.length;
    showSlide(index);
};

/* Automático */
setInterval(() => {
    index = (index + 1) % slides.length;
    showSlide(index);
}, 4000);
</script>

</body>
</html>
