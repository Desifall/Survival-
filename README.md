import os, zipfile
base="/mnt/data/SURVIVAL_JavaScript_Game"
os.makedirs(base,exist_ok=True)
html=r'''<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>SURVIVAL — Zombie Island</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#101710;color:#fff;font-family:Arial,sans-serif;overflow:hidden}
#game{display:block;width:100vw;height:100vh;background:#203c27;touch-action:none}
#hud{position:fixed;left:12px;top:12px;background:#07120dcc;padding:10px 14px;border:1px solid #71816a;border-radius:10px;font-size:14px;line-height:1.5}
#title{position:fixed;top:12px;right:12px;text-align:right;text-shadow:0 2px 5px #000;font-weight:bold;font-size:20px}
#owner{font-size:10px;color:#c6d4bd;font-weight:normal}
#help{position:fixed;bottom:12px;left:12px;font-size:12px;background:#07120dcc;padding:8px;border-radius:8px}
#mobile{position:fixed;bottom:22px;right:20px;display:flex;gap:12px;align-items:end}
button{border:2px solid #c4d2b8;background:#17251ddd;color:white;border-radius:50%;width:72px;height:72px;font-size:13px;font-weight:bold;touch-action:none}
#stick{width:100px;height:100px;border-radius:50%;background:#ffffff22;border:2px solid #ffffff66;position:relative}
#knob{width:42px;height:42px;background:#d9e7ccaa;border-radius:50%;position:absolute;left:27px;top:27px}
@media(min-width:800px){#mobile{opacity:.45}}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud">❤️ Health: <span id="health">100</span><br>🔫 Ammo: <span id="ammo">30</span><br>🧟 Zombies: <span id="count">0</span><br>🌴 Survive as long as you can</div>
<div id="title">SURVIVAL <div id="owner">OWNER & CREATOR</div></div>
<div id="help">PC: WASD move · Mouse aim · Click shoot · Shift sprint<br>Mobile: joystick move · FIRE button</div>
<div id="mobile"><div id="stick"><div id="knob"></div></div><button id="fire">FIRE</button></div>
<script>
const canvas=document.getElementById('game'),ctx=canvas.getContext('2d');
let W,H,scale=1;
function resize(){W=canvas.width=innerWidth*devicePixelRatio;H=canvas.height=innerHeight*devicePixelRatio;scale=devicePixelRatio;ctx.setTransform(scale,0,0,scale,0,0);}
resize();addEventListener('resize',resize);
const player={x:0,y:0,r:13,hp:100,ammo:30,speed:190};
let keys={},mouse={x:innerWidth/2,y:innerHeight/2},mobile={x:0,y:0},fire=false,score=0,lastShot=0;
const zombies=[],trees=[],rocks=[],bullets=[];
for(let i=0;i<100;i++){trees.push({x:(Math.random()-.5)*2500,y:(Math.random()-.5)*2500,r:18+Math.random()*20});}
for(let i=0;i<55;i++){rocks.push({x:(Math.random()-.5)*2200,y:(Math.random()-.5)*2200,r:8+Math.random()*15});}
function spawn(){let a=Math.random()*Math.PI*2,d=500+Math.random()*350;zombies.push({x:player.x+Math.cos(a)*d,y:player.y+Math.sin(a)*d,r:13,hp:50,speed:35+Math.random()*25,attack:0});}
for(let i=0;i<12;i++)spawn();
addEventListener('keydown',e=>keys[e.key.toLowerCase()]=true);addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);
canvas.addEventListener('mousemove',e=>{mouse.x=e.clientX;mouse.y=e.clientY});
canvas.addEventListener('mousedown',()=>fire=true);addEventListener('mouseup',()=>fire=false);
const stick=document.getElementById('stick'),knob=document.getElementById('knob');let stickOn=false,center={x:0,y:0};
stick.addEventListener('pointerdown',e=>{stickOn=true;stick.setPointerCapture(e.pointerId);let r=stick.getBoundingClientRect();center={x:r.left+r.width/2,y:r.top+r.height/2};moveStick(e)});
stick.addEventListener('pointermove',e=>{if(stickOn)moveStick(e)});
stick.addEventListener('pointerup',()=>{stickOn=false;mobile={x:0,y:0};knob.style.left='27px';knob.style.top='27px'});
function moveStick(e){let dx=e.clientX-center.x,dy=e.clientY-center.y,m=Math.hypot(dx,dy),max=35;if(m>max){dx=dx/m*max;dy=dy/m*max;}mobile={x:dx/max,y:dy/max};knob.style.left=(27+dx)+'px';knob.style.top=(27+dy)+'px';}
document.getElementById('fire').addEventListener('pointerdown',()=>fire=true);document.getElementById('fire').addEventListener('pointerup',()=>fire=false);
function shoot(){if(!fire||player.ammo<=0||performance.now()-lastShot<180)return;lastShot=performance.now();player.ammo--;let sx=innerWidth/2,sy=innerHeight/2,dx=mouse.x-sx,dy=mouse.y-sy;if(innerWidth<800){let z=zombies[0];if(z){dx=z.x-player.x;dy=z.y-player.y;}}let a=Math.atan2(dy,dx);bullets.push({x:player.x,y:player.y,dx:Math.cos(a),dy:Math.sin(a),life:0.5});}
function update(dt){let x=(keys.a||keys.arrowleft?-1:0)+(keys.d||keys.arrowright?1:0)+mobile.x,y=(keys.w||keys.arrowup?-1:0)+(keys.s||keys.arrowdown?1:0)+mobile.y,m=Math.hypot(x,y);if(m){x/=m;y/=m;}let speed=player.speed*(keys.shift?1.5:1);player.x+=x*speed*dt;player.y+=y*speed*dt;
shoot();
for(let z of zombies){let dx=player.x-z.x,dy=player.y-z.y,d=Math.hypot(dx,dy)||1;if(d>player.r+z.r){z.x+=dx/d*z.speed*dt;z.y+=dy/d*z.speed*dt;}else if(performance.now()-z.attack>850){z.attack=performance.now();player.hp=Math.max(0,player.hp-7);}}
for(let b of bullets){b.x+=b.dx*650*dt;b.y+=b.dy*650*dt;b.life-=dt;for(let z of zombies){if(Math.hypot(z.x-b.x,z.y-b.y)<z.r+5){z.hp-=25;b.life=0;}}}
for(let i=zombies.length-1;i>=0;i--)if(zombies[i].hp<=0){zombies.splice(i,1);score++;if(zombies.length<25)spawn();}
for(let i=bullets.length-1;i>=0;i--)if(bullets[i].life<=0)bullets.splice(i,1);
document.getElementById('health').textContent=player.hp;document.getElementById('ammo').textContent=player.ammo;document.getElementById('count').textContent=zombies.length;
if(player.hp<=0){fire=false;ctx.fillStyle='#000b';ctx.fillRect(0,0,innerWidth,innerHeight);ctx.fillStyle='white';ctx.font='bold 42px Arial';ctx.textAlign='center';ctx.fillText('YOU DIED',innerWidth/2,innerHeight/2);ctx.font='20px Arial';ctx.fillText('Reload page to try again',innerWidth/2,innerHeight/2+40);}}
function draw(){ctx.clearRect(0,0,innerWidth,innerHeight);let camx=player.x-innerWidth/2,camy=player.y-innerHeight/2;
ctx.fillStyle='#25472c';ctx.fillRect(0,0,innerWidth,innerHeight);
// ground tile pattern
ctx.strokeStyle='#315637';ctx.lineWidth=1;for(let x=-((camx%100)+100)%100;x<innerWidth;x+=100){ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,innerHeight);ctx.stroke();}for(let y=-((camy%100)+100)%100;y<innerHeight;y+=100){ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(innerWidth,y);ctx.stroke();}
for(let t of trees){let x=t.x-camx,y=t.y-camy;if(x<-50||y<-50||x>innerWidth+50||y>innerHeight+50)continue;ctx.fillStyle='#193322';ctx.beginPath();ctx.arc(x,y,t.r,0,Math.PI*2);ctx.fill();ctx.fillStyle='#376b3e';ctx.beginPath();ctx.arc(x-4,y-5,t.r*.7,0,Math.PI*2);ctx.fill();}
for(let r of rocks){let x=r.x-camx,y=r.y-camy;ctx.fillStyle='#68715e';ctx.beginPath();ctx.arc(x,y,r.r,0,Math.PI*2);ctx.fill();}
for(let z of zombies){let x=z.x-camx,y=z.y-camy;ctx.fillStyle='#a4a88b';ctx.beginPath();ctx.arc(x,y,z.r,0,Math.PI*2);ctx.fill();ctx.fillStyle='#651d1d';ctx.fillRect(x-7,y-3,4,4);ctx.fillRect(x+3,y-3,4,4);}
for(let b of bullets){ctx.fillStyle='#ffe58b';ctx.beginPath();ctx.arc(b.x-camx,b.y-camy,4,0,Math.PI*2);ctx.fill();}
ctx.fillStyle='#d6d9dc';ctx.beginPath();ctx.arc(innerWidth/2,innerHeight/2,player.r,0,Math.PI*2);ctx.fill();ctx.fillStyle='#29313b';ctx.fillRect(innerWidth/2-5,innerHeight/2-3,22,6);
ctx.strokeStyle='#ffffff88';ctx.beginPath();ctx.arc(innerWidth/2,innerHeight/2,24,0,Math.PI*2);ctx.stroke();
}
let last=performance.now();function loop(now){let dt=Math.min((now-last)/1000,.04);last=now;if(player.hp>0)update(dt);draw();requestAnimationFrame(loop);}requestAnimationFrame(loop);
</script>
</body>
</html>
'''
with open(os.path.join(base,"index.html"),"w",encoding="utf-8") as f:f.write(html)
with open(os.path.join(base,"README.md"),"w",encoding="utf-8") as f:
 f.write("""# SURVIVAL — JavaScript Zombie Island Prototype
Owner & Creator: Carl Ivan S. Velasquez

## Run locally
Open `index.html` in a modern browser. No build tools are needed.

## GitHub Pages
1. Create a GitHub repository named `SURVIVAL`.
2. Upload `index.html` and this README.
3. Go to Settings → Pages.
4. Under Build and deployment, select Deploy from a branch, branch `main`, folder `/root`.
5. Save. GitHub Pages will publish your browser game.

## Controls
- PC: WASD / arrow keys to move, Shift sprint, mouse aim, click shoot.
- Mobile: touch joystick and FIRE button.

## Prototype note
This is a single-player browser prototype. Online multiplayer requires a Node.js server and WebSocket/Socket.IO synchronization, which is not included in this first playable demo.
""")
zip_path="/mnt/data/SURVIVAL_JavaScript_Game.zip"
with zipfile.ZipFile(zip_path,"w",zipfile.ZIP_DEFLATED) as z:
 for root,dirs,fs in os.walk(base):
  for n in fs:
   p=os.path.join(root,n);z.write(p,os.path.relpath(p,base))
print(zip_path)
