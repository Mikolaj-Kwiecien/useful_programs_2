
<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Symulator rzutu ukośnego</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 20px;
    font-family: Arial, sans-serif;
    background: #eef2f7;
    color: #222;
}

.container {
    max-width: 1000px;
    margin: auto;
    background: white;
    padding: 25px;
    border-radius: 15px;
    box-shadow: 0 3px 15px #0002;
}

h1 {
    text-align: center;
    color: #174b85;
}

.opis {
    text-align: center;
    color: #555;
}

.controls {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
    margin: 25px 0;
}

.control {
    background: #f3f6fa;
    padding: 15px;
    border-radius: 10px;
}

label {
    display: block;
    font-weight: bold;
    margin-bottom: 10px;
}

input[type="range"] {
    width: 100%;
    cursor: pointer;
}

.value {
    color: #1768b2;
    font-weight: bold;
}

.buttons {
    display: flex;
    justify-content: center;
    gap: 10px;
    flex-wrap: wrap;
    margin: 20px 0;
}

button {
    border: none;
    padding: 12px 22px;
    border-radius: 7px;
    color: white;
    background: #1768b2;
    cursor: pointer;
    font-size: 15px;
}

button:hover {
    background: #104b82;
}

#pause {
    background: #e39b20;
}

#reset {
    background: #d64545;
}

canvas {
    width: 100%;
    height: 400px;
    border: 1px solid #ccc;
    border-radius: 10px;
    background: #fafdff;
    display: block;
}

.results {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 12px;
    margin-top: 20px;
}

.result {
    background: #eaf3ff;
    padding: 15px;
    border-radius: 8px;
    text-align: center;
}

.result strong {
    display: block;
    color: #1768b2;
    font-size: 20px;
    margin-top: 8px;
}

.legend {
    margin-top: 20px;
    line-height: 2;
}

.red { color: red; }
.blue { color: blue; }
.green { color: green; }

footer {
    text-align: center;
    margin-top: 25px;
    color: #777;
}

</style>
</head>

<body>

<div class="container">

    <h1>Symulator rzutu ukośnego</h1>

    <p class="opis">
        Zmieniaj parametry rzutu i obserwuj ruch piłki
        w polu grawitacyjnym.
    </p>

    <div class="controls">

        <div class="control">
            <label>
                Kąt rzutu:
                <span class="value" id="angleValue">45°</span>
            </label>
            <input type="range" id="angle"
                   min="5" max="85" value="45">
        </div>

        <div class="control">
            <label>
                Prędkość początkowa:
                <span class="value" id="speedValue">30 m/s</span>
            </label>
            <input type="range" id="speed"
                   min="5" max="60" value="30">
        </div>

        <div class="control">
            <label>
                Grawitacja:
                <span class="value" id="gravityValue">9.81 m/s²</span>
            </label>
            <input type="range" id="gravity"
                   min="1" max="20" step="0.01" value="9.81">
        </div>

    </div>

    <div class="buttons">
        <button id="start">Start</button>
        <button id="pause">Pauza</button>
        <button id="reset">Reset</button>
    </div>

    <canvas id="canvas" width="900" height="400"></canvas>

    <div class="legend">
        <span class="red">● Tor lotu piłki</span><br>
        <span class="blue">→ Wektor prędkości</span><br>
        <span class="green">↓ Wektor przyspieszenia</span>
    </div>

    <div class="results">

        <div class="result">
            Zasięg rzutu
            <strong id="range">0 m</strong>
        </div>

        <div class="result">
            Maksymalna wysokość
            <strong id="height">0 m</strong>
        </div>

        <div class="result">
            Czas lotu
            <strong id="time">0 s</strong>
        </div>

        <div class="result">
            Aktualny czas
            <strong id="currentTime">0 s</strong>
        </div>

    </div>

</div>

<footer>
    Projekt edukacyjny – fizyka: rzut ukośny
</footer>

<script>

const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

const angleInput = document.getElementById("angle");
const speedInput = document.getElementById("speed");
const gravityInput = document.getElementById("gravity");

const angleValue = document.getElementById("angleValue");
const speedValue = document.getElementById("speedValue");
const gravityValue = document.getElementById("gravityValue");

const rangeOutput = document.getElementById("range");
const heightOutput = document.getElementById("height");
const timeOutput = document.getElementById("time");
const currentTimeOutput = document.getElementById("currentTime");

let angle = 45;
let speed = 30;
let gravity = 9.81;

let t = 0;
let running = false;
let lastFrame = 0;

const ground = 340;
const margin = 55;

let scaleX = 1;
let scaleY = 1;

function calculate() {

    const radians = angle * Math.PI / 180;

    const vx = speed * Math.cos(radians);
    const vy = speed * Math.sin(radians);

    const flightTime = 2 * vy / gravity;
    const maxHeight = vy * vy / (2 * gravity);
    const distance = vx * flightTime;

    return {
        vx,
        vy,
        flightTime,
        maxHeight,
        distance
    };
}

function updateValues() {

    angle = Number(angleInput.value);
    speed = Number(speedInput.value);
    gravity = Number(gravityInput.value);

    angleValue.textContent = angle + "°";
    speedValue.textContent = speed + " m/s";
    gravityValue.textContent = gravity.toFixed(2) + " m/s²";

    const data = calculate();

    rangeOutput.textContent = data.distance.toFixed(2) + " m";
    heightOutput.textContent = data.maxHeight.toFixed(2) + " m";
    timeOutput.textContent = data.flightTime.toFixed(2) + " s";

    t = 0;
    running = false;

    draw();
}

function coordinates(x, y) {
    return {
        x: margin + x * scaleX,
        y: ground - y * scaleY
    };
}

function drawArrow(x1, y1, x2, y2, color) {

    ctx.strokeStyle = color;
    ctx.fillStyle = color;
    ctx.lineWidth = 3;

    ctx.beginPath();
    ctx.moveTo(x1, y1);
    ctx.lineTo(x2, y2);
    ctx.stroke();

    const angle = Math.atan2(y2 - y1, x2 - x1);
    const size = 9;

    ctx.beginPath();
    ctx.moveTo(x2, y2);
    ctx.lineTo(
        x2 - size * Math.cos(angle - 0.5),
        y2 - size * Math.sin(angle - 0.5)
    );
    ctx.lineTo(
        x2 - size * Math.cos(angle + 0.5),
        y2 - size * Math.sin(angle + 0.5)
    );
    ctx.closePath();
    ctx.fill();
}

function draw() {

    const data = calculate();

    ctx.clearRect(0, 0, canvas.width, canvas.height);

    const maxX = data.distance * 1.15 + 1;
    const maxY = data.maxHeight * 1.3 + 1;

    scaleX = (canvas.width - 2 * margin) / maxX;
    scaleY = (ground - 35) / maxY;

    // Podłoże

    ctx.strokeStyle = "#555";
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(0, ground);
    ctx.lineTo(canvas.width, ground);
    ctx.stroke();

    // Siatka

    ctx.strokeStyle = "#e3e8ef";
    ctx.lineWidth = 1;

    for (let x = margin; x < canvas.width; x += 50) {
        ctx.beginPath();
        ctx.moveTo(x, 20);
        ctx.lineTo(x, ground);
        ctx.stroke();
    }

    // Tor lotu

    ctx.strokeStyle = "#e53935";
    ctx.lineWidth = 3;
    ctx.beginPath();

    const steps = 100;

    for (let i = 0; i <= steps; i++) {

        const time = data.flightTime * i / steps;

        const x = data.vx * time;
        const y = data.vy * time - 0.5 * gravity * time * time;

        const p = coordinates(x, Math.max(0, y));

        if (i === 0) {
            ctx.moveTo(p.x, p.y);
        } else {
            ctx.lineTo(p.x, p.y);
        }
    }

    ctx.stroke();

    // Pozycja piłki

    const x = data.vx * t;
    const y = Math.max(0,
        data.vy * t - 0.5 * gravity * t * t
    );

    const position = coordinates(x, y);

    // Wektor prędkości

    const velocityX = data.vx;
    const velocityY = data.vy - gravity * t;

    const vectorLength = 1.2;

    drawArrow(
        position.x,
        position.y,
        position.x + velocityX * vectorLength,
        position.y - velocityY * vectorLength,
        "blue"
    );

    // Wektor przyspieszenia

    drawArrow(
        position.x,
        position.y,
        position.x,
        position.y + 35,
        "green"
    );

    // Piłka

    ctx.fillStyle = "#e53935";
    ctx.beginPath();
    ctx.arc(position.x, position.y, 9, 0, Math.PI * 2);
    ctx.fill();

    // Podpisy

    ctx.fillStyle = "#222";
    ctx.font = "14px Arial";
    ctx.fillText("Start", margin - 10, ground + 22);
    ctx.fillText("X [m]", canvas.width - 60, ground + 22);
    ctx.fillText("Y [m]", 10, 25);

    currentTimeOutput.textContent = t.toFixed(2) + " s";
}

function animate(timestamp) {

    if (!running) return;

    if (!lastFrame) lastFrame = timestamp;

    const delta = Math.min((timestamp - lastFrame) / 1000, 0.05);
    lastFrame = timestamp;

    t += delta;

    const data = calculate();

    if (t >= data.flightTime) {
        t = data.flightTime;
        running = false;
    }

    draw();

    if (running) {
        requestAnimationFrame(animate);
    }
}

document.getElementById("start").addEventListener("click", () => {

    const data = calculate();

    if (t >= data.flightTime) {
        t = 0;
    }

    if (!running) {
        running = true;
        lastFrame = 0;
        requestAnimationFrame(animate);
    }
});

document.getElementById("pause").addEventListener("click", () => {
    running = false;
    lastFrame = 0;
});

document.getElementById("reset").addEventListener("click", () => {
    running = false;
    lastFrame = 0;
    t = 0;
    draw();
});

angleInput.addEventListener("input", updateValues);
speedInput.addEventListener("input", updateValues);
gravityInput.addEventListener("input", updateValues);

updateValues();

</script>

</body>
</html>
