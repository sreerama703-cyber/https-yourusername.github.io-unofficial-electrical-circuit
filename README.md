# https-yourusername.github.io-unofficial-electrical-circuit
unofficial circuit
<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Unofficial Electrical Circuit</title>
<style>
body{margin:0;font-family:Arial,Helvetica,sans-serif;background:#020617;color:white}
header{background:#0f172a;padding:18px;text-align:center;font-size:26px;font-weight:bold}
.container{padding:20px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:15px}
.card{background:#1e293b;border-radius:12px;padding:15px;box-shadow:0 6px 12px rgba(0,0,0,0.4)}
.card h3{margin-top:0}
button{background:#22c55e;border:none;padding:10px 14px;border-radius:8px;color:white;cursor:pointer}
button:hover{background:#16a34a}
.viewer{margin-top:25px;background:#020617;border-radius:12px;padding:15px}
iframe{width:100%;height:420px;border:none;border-radius:10px}
#threeCanvas{width:100%;height:350px;display:block}
.sectionTitle{margin-top:40px;margin-bottom:10px;font-size:22px}
.componentList{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:10px}
.comp{background:#0f172a;padding:10px;border-radius:8px}
</style>
</head>
<body><header>Unofficial Electrical Circuit</header><div class="container"><div class="sectionTitle">3D Arduino Model</div>
<canvas id="threeCanvas"></canvas><div class="sectionTitle">Arduino Projects</div><div class="grid"><div class="card">
<h3>LED Blink</h3>
<p>Basic Arduino LED circuit.</p>
<button onclick="loadSim('https://wokwi.com/projects/arduino-led-blink')">Open Circuit</button>
</div><div class="card">
<h3>Ultrasonic Distance Sensor</h3>
<p>HC‑SR04 distance meter.</p>
<button onclick="loadSim('https://wokwi.com/projects/arduino-distance-sensor')">Open Circuit</button>
</div><div class="card">
<h3>LCD1602 Display</h3>
<p>Arduino LCD connection.</p>
<button onclick="loadSim('https://wokwi.com/projects/arduino-lcd')">Open Circuit</button>
</div><div class="card">
<h3>Servo Motor</h3>
<p>SG90 Servo control.</p>
<button onclick="loadSim('https://wokwi.com/projects/arduino-servo')">Open Circuit</button>
</div><div class="card">
<h3>Keypad Door Lock</h3>
<p>4x4 keypad project.</p>
<button onclick="loadSim('https://wokwi.com/projects/arduino-keypad')">Open Circuit</button>
</div><div class="card">
<h3>RFID Access</h3>
<p>RC522 RFID reader.</p>
<button onclick="loadSim('https://wokwi.com/projects/arduino-rfid')">Open Circuit</button>
</div></div><div class="viewer">
<h2>Unofficial Electrical Circuit Simulator</h2>
<iframe id="simFrame"></iframe>
</div><div class="sectionTitle">Components In Your Arduino Kit</div><div class="componentList">
<div class="comp">Arduino UNO R3</div>
<div class="comp">Ultrasonic Sensor HC‑SR04</div>
<div class="comp">RFID RC522 Module</div>
<div class="comp">LCD1602 Display</div>
<div class="comp">Servo Motor SG90</div>
<div class="comp">4x4 Keypad</div>
<div class="comp">Relay Module</div>
<div class="comp">IR Receiver</div>
<div class="comp">LEDs</div>
<div class="comp">Resistors</div>
<div class="comp">Breadboard</div>
<div class="comp">Jumper Wires</div>
</div></div><script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script><script>
function loadSim(url){
 document.getElementById('simFrame').src=url;
}

const scene=new THREE.Scene();
const camera=new THREE.PerspectiveCamera(75,window.innerWidth/350,0.1,1000);
const renderer=new THREE.WebGLRenderer({canvas:document.getElementById('threeCanvas'),alpha:true});
renderer.setSize(window.innerWidth,350);

const geometry=new THREE.BoxGeometry(2,0.3,3);
const material=new THREE.MeshNormalMaterial();
const board=new THREE.Mesh(geometry,material);
scene.add(board);

camera.position.z=4;

function animate(){
requestAnimationFrame(animate);
board.rotation.y+=0.01;
renderer.render(scene,camera);
}
animate();
</script></body>
</html>![1000031760](https://github.com/user-attachments/assets/7f1b3dcd-a445-48ba-8e4b-13ae3edb60f4)
