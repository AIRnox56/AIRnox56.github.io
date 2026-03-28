<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Surprise 🎉</title>
<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        text-align: center;
        background: linear-gradient(to right, #ff7eb9, #ff65a3, #ffb347);
        color: white;
        overflow-x: hidden;
    }

    h1 {
        margin-top: 100px;
        font-size: 50px;
        display: none; /* غادي يظهر غير بعد الضغط */
        animation: pop 1s ease-in-out infinite alternate;
    }

    @keyframes pop {
        0% { transform: scale(1); color: #fff; }
        50% { transform: scale(1.2); color: #ff0; }
        100% { transform: scale(1); color: #fff; }
    }

    button {
        margin-top: 150px;
        padding: 20px 50px;
        font-size: 25px;
        border: none;
        border-radius: 15px;
        background-color: #ff4081;
        color: white;
        cursor: pointer;
        box-shadow: 0 0 15px rgba(0,0,0,0.3);
        transition: transform 0.2s;
    }

    button:hover {
        transform: scale(1.1);
    }

    #confetti {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        pointer-events: none;
        overflow: hidden;
    }

    .confetti-piece {
        position: absolute;
        width: 10px;
        height: 10px;
        opacity: 0.8;
        animation: fall 5s linear infinite;
    }

    @keyframes fall {
        0% { transform: translateY(-10px) rotate(0deg); }
        100% { transform: translateY(100vh) rotate(360deg); }
    }
</style>
</head>
<body>

<button id="surpriseBtn">Click Me!</button>

<h1 id="birthdayText">🎂 Happy Birthday NAAAAADIIIIIIIIIIIIAAAAAAA 🎂</h1>

<div id="confetti"></div>

<script>
const button = document.getElementById('surpriseBtn');
const birthdayText = document.getElementById('birthdayText');
const confettiContainer = document.getElementById('confetti');

function createConfetti() {
    const confetti = document.createElement('div');
    confetti.classList.add('confetti-piece');
    confetti.style.left = Math.random() * window.innerWidth + 'px';
    confetti.style.backgroundColor = `hsl(${Math.random()*360}, 100%, 50%)`;
    confetti.style.width = Math.random() * 8 + 5 + 'px';
    confetti.style.height = confetti.style.width;
    confetti.style.animationDuration = Math.random() * 3 + 2 + 's';
    confettiContainer.appendChild(confetti);
    setTimeout(() => { confetti.remove(); }, 5000);
}

button.addEventListener('click', () => {
    birthdayText.style.display = 'block';
    setInterval(createConfetti, 200);
});
</script>

</body>
</html>
