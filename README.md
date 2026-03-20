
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
<div class="comp">Relay 