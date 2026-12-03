
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Ultimate Getaway</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#101820;font-family:Arial;color:white}
#game{width:100vw;height:100vh;display:block}
#hud{position:absolute;top:12px;left:12px;right:12px;display:flex;justify-content:space-between;pointer-events:none}
.panel{background:#101820cc;padding:12px 16px;border-radius:12px}
#speed{font-size:25px;font-weight:bold;color:#39e6ff}
#controls{position:absolute;bottom:20px;left:0;right:0;display:flex;justify-content:space-between;align-items:end;padding:0 20px}
.group{display:flex;gap:12px}
.control{width:68px;height:68px;border:2px solid #ffffff99;border-radius:50%;background:#142c43dd;color:white;font-size:27px;font-weight:bold;touch-action:none}
.control:active,.control.active{background:#168bd9}
#gas{background:#087c45dd}
#brake{background:#9e2727dd}
#message{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);text-align:center;background:#101820dd;padding:20px;border-radius:15px;pointer-events:none}
</style>
</head>
<body>
<canvas id="game"></canvas>

<div id="hud">
 <div class="panel">
  <b>THE ULTIMATE GETAWAY</b><br>
  <span id="speed">0 KM/H</span>
 </div>
 <div class="panel">MISSION: ESCAPE<br><span id="distance">0 m</span></div>
</div>

<div id="message">
 <h2>THE ULTIMATE GETAWAY</h2>
 <p>Drive forward and escape!</p>
 <small>Use the controls below</small>
</div>

<div id="controls">
 <div class="group">
  <button class="control" id="left">◀</button>
  <button class="control" id="right">▶</button>
 </div>
 <div class="group">
  <button class="control" id="brake">▼</button>
  <button class="control" id="gas">▲</button>
 </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const canvas=document.getElementById("game");
const scene=new THREE.Scene();
scene.background=new THREE.Color(0x87ceeb);
scene.fog=new THREE.Fog(0x87ceeb,35,180);

const camera=new THREE.PerspectiveCamera(
 65,window.innerWidth/window.innerHeight,0.1,500
);

const renderer=new THREE.WebGLRenderer({
 canvas:canvas,antialias:true
});
renderer.setSize(window.innerWidth,window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio,2));
renderer.shadowMap.enabled=true;
renderer.shadowMap.type=THREE.PCFSoftShadowMap;

scene.add(new THREE.HemisphereLight(0xffffff,0x52634b,1.7));

const sunlight=new THREE.DirectionalLight(0xffffff,2);
sunlight.position.set(-20,35,15);
sunlight.castShadow=true;
scene.add(sunlight);

// Ground
const ground=new THREE.Mesh(
 new THREE.PlaneGeometry(500,500),
 new THREE.MeshStandardMaterial({color:0x397c35})
);
ground.rotation.x=-Math.PI/2;
ground.position.y=-0.12;
ground.receiveShadow=true;
scene.add(ground);

// Road
const road=new THREE.Mesh(
 new THREE.PlaneGeometry(15,500),
 new THREE.MeshStandardMaterial({color:0x292d32})
);
road.rotation.x=-Math.PI/2;
road.position.y=0;
road.receiveShadow=true;
scene.add(road);

// Road edges
function makeBox(w,h,d,color,x,y,z){
 const mesh=new THREE.Mesh(
  new THREE.BoxGeometry(w,h,d),
  new THREE.MeshStandardMaterial({color})
 );
 mesh.position.set(x,y,z);
 mesh.castShadow=true;
 mesh.receiveShadow=true;
 scene.add(mesh);
 return mesh;
}

makeBox(.3,.15,500,0xffffff,-7.4,.08,0);
makeBox(.3,.15,500,0xffffff,7.4,.08,0);

// Road markings
const markings=[];
for(let z=-240;z<250;z+=12){
 markings.push(makeBox(.16,.04,5,0xffffff,0,.06,z));
}

// Car
const car=new THREE.Group();
scene.add(car);

const red=new THREE.MeshStandardMaterial({
 color:0xd90019,metalness:.65,roughness:.25
});
const black=new THREE.MeshStandardMaterial({
 color:0x10141b,metalness:.5,roughness:.3
});
const glass=new THREE.MeshStandardMaterial({
 color:0x142c42,metalness:.6,roughness:.15
});

// Main car body
const body=new THREE.Mesh(
 new THREE.BoxGeometry(2.15,.65,4.3),red
);
body.position.y=.85;
body.castShadow=true;
car.add(body);

// Bonnet
const bonnet=new THREE.Mesh(
 new THREE.BoxGeometry(2,.18,1.25),red
);
bonnet.position.set(0,1.18,-1.35);
car.add(bonnet);

// Cabin
const cabin=new THREE.Mesh(
 new THREE.BoxGeometry(1.65,.8,1.85),glass
);
cabin.position.set(0,1.5,.15);
cabin.castShadow=true;
car.add(cabin);

// Roof
const roof=new THREE.Mesh(
 new THREE.BoxGeometry(1.55,.12,1.5),red
);
roof.position.set(0,1.94,.15);
car.add(roof);

// Front bumper
makeCarPart(2.1,.2,.2,0x111111,0,.48,-2.15);
function makeCarPart(w,h,d,color,x,y,z){
 const m=new THREE.Mesh(
  new THREE.BoxGeometry(w,h,d),
  new THREE.MeshStandardMaterial({color})
 );
 m.position.set(x,y,z);
 car.add(m);
}

// Wheels
const wheels=[];
const wheelMaterial=new THREE.MeshStandardMaterial({color:0x101010});
const rimMaterial=new THREE.MeshStandardMaterial({
 color:0xb8c1c8,metalness:.8,roughness:.2
});

for(const x of [-1.12,1.12]){
 for(const z of [-1.35,1.35]){
  const wheel=new THREE.Mesh(
   new THREE.CylinderGeometry(.43,.43,.28,24),
   wheelMaterial
  );
  wheel.rotation.z=Math.PI/2;
  wheel.position.set(x,.55,z);
  car.add(wheel);
  wheels.push(wheel);

  const rim=new THREE.Mesh(
   new THREE.CylinderGeometry(.22,.22,.30,16),
   rimMaterial
  );
  rim.rotation.z=Math.PI/2;
  rim.position.set(x,.55,z);
  car.add(rim);
 }
}

// Headlights
for(const x of [-.72,.72]){
 const light=new THREE.Mesh(
  new THREE.BoxGeometry(.48,.18,.08),
  new THREE.MeshBasicMaterial({color:0xffffdd})
 );
 light.position.set(x,1.03,-2.17);
 car.add(light);
}

// Rear lights
for(const x of [-.72,.72]){
 makeCarPart(.4,.16,.08,0xff0000,x,1.03,2.17);
}

// Trees and roadside buildings
const scenery=[];
function addTree(x,z){
 const tree=new THREE.Group();
 const trunk=new THREE.Mesh(
  new THREE.CylinderGeometry(.18,.25,2,8),
  new THREE.MeshStandardMaterial({color:0x694329})
 );
 trunk.position.y=1;
 tree.add(trunk);

 const leaves=new THREE.Mesh(
  new THREE.ConeGeometry(1.15,3,8),
  new THREE.MeshStandardMaterial({color:0x145c24})
 );
 leaves.position.y=3;
 tree.add(leaves);
 tree.position.set(x,0,z);
 scene.add(tree);
 scenery.push(tree);
}

for(let z=-240;z<240;z+=12){
 addTree(-12-Math.random()*5,z);
 addTree(12+Math.random()*5,z);
}

for(let z=-220;z<220;z+=55){
 for(const x of [-23,23]){
  const building=makeBox(
   9,8+Math.random()*10,12,
   0x8999a8,x,4,z
  );
  scenery.push(building);
 }
}

// Driving variables
let speed=0;
let distance=0;
let steering=0;
let acceleration=false;
let braking=false;
let turnLeft=false;
let turnRight=false;
let playerX=0;
let autoDrive=true;

const maxSpeed=0.75;

// Touch controls
function holdButton(id,onStart,onEnd){
 const button=document.getElementById(id);
 button.addEventListener("pointerdown",e=>{
  e.preventDefault();
  button.setPointerCapture(e.pointerId);
  onStart();
  button.classList.add("active");
 });
 const stop=()=>{
  onEnd();
  button.classList.remove("active");
 };
 button.addEventListener("pointerup",stop);
 button.addEventListener("pointercancel",stop);
 button.addEventListener("lostpointercapture",stop);
}

holdButton("left",()=>turnLeft=true,()=>turnLeft=false);
holdButton("right",()=>turnRight=true,()=>turnRight=false);
holdButton("gas",()=>acceleration=true,()=>acceleration=false);
holdButton("brake",()=>braking=true,()=>braking=false);

// Keyboard controls
window.addEventListener("keydown",e=>{
 if(e.key==="ArrowUp"||e.key==="w")acceleration=true;
 if(e.key==="ArrowDown"||e.key==="s")braking=true;
 if(e.key==="ArrowLeft"||e.key==="a")turnLeft=true;
 if(e.key==="ArrowRight"||e.key==="d")turnRight=true;
});
window.addEventListener("keyup",e=>{
 if(e.key==="ArrowUp"||e.key==="w")acceleration=false;
 if(e.key==="ArrowDown"||e.key==="s")braking=false;
 if(e.key==="ArrowLeft"||e.key==="a")turnLeft=false;
 if(e.key==="ArrowRight"||e.key==="d")turnRight=false;
});

// Initial camera position
car.position.set(0,0,0);
camera.position.set(0,5.5,9);
camera.lookAt(0,1,0);

function animate(){
 requestAnimationFrame(animate);

 // Automatic slow forward movement
 if(autoDrive && !braking){
  speed=Math.min(speed+0.0015,maxSpeed*.45);
 }

 if(acceleration){
  speed=Math.min(speed+0.009,maxSpeed);
 }

 if(braking){
  speed=Math.max(speed-0.018,0);
 }

 if(!acceleration && !autoDrive && !braking){
  speed=Math.max(speed-0.003,0);
 }

 // Steering
 if(turnLeft)playerX-=0.09;
 if(turnRight)playerX+=0.09;
 playerX=Math.max(-5.5,Math.min(5.5,playerX));

 car.position.x+=(playerX-car.position.x)*.12;

 // Drive forward
 car.position.z-=speed;
 distance+=speed;

 // Wheels rotate
 wheels.forEach(w=>w.rotation.x+=speed*.8);

 // Move road markings towards player
 markings.forEach(mark=>{
  mark.position.z+=speed*2;
  if(mark.position.z>12)mark.position.z-=480;
 });

 // Move scenery towards player to create endless road
 scenery.forEach(obj=>{
  obj.position.z+=speed*2;
  if(obj.position.z>18){
   obj.position.z-=440;
  }
 });

 // Camera follows behind the car
 const targetCamera=new THREE.Vector3(
  car.position.x*.65,
  5.2,
  car.position.z+9
 );
 camera.position.lerp(targetCamera,.08);
 camera.lookAt(
  car.position.x,
  1,
  car.position.z-4
 );

 // HUD
 document.getElementById("speed").textContent=
  Math.round(speed*180)+" KM/H";
 document.getElementById("distance").textContent=
  Math.floor(distance*2)+" m";

 renderer.render(scene,camera);
}

animate();

document.getElementById("message").style.display="none";

window.addEventListener("resize",()=>{
 camera.aspect=window.innerWidth/window.innerHeight;
 camera.updateProjectionMatrix();
 renderer.setSize(window.innerWidth,window.innerHeight);
});
</script>
</body>
</html>
