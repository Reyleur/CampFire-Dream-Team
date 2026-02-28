<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Under the Surface</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Orbitron:wght@400;700;900&display=swap');
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { background: #050810; color: #c8f0d0; font-family: 'Share Tech Mono', monospace; overflow: hidden; user-select: none; }

  #ui {
    position: fixed; top: 0; left: 0; right: 0;
    display: flex; justify-content: space-between; align-items: flex-start;
    padding: 12px 18px; z-index: 10;
    background: linear-gradient(to bottom, rgba(0,0,0,0.85), transparent);
    pointer-events: none;
  }
  .stat-block { display: flex; flex-direction: column; gap: 6px; }
  .stat-label { font-family: 'Orbitron', monospace; font-size: 9px; letter-spacing: 3px; color: #5a9970; text-transform: uppercase; }
  .stat-bar-wrap { display: flex; align-items: center; gap: 8px; }
  .stat-bar { width: 120px; height: 7px; background: rgba(255,255,255,0.08); border: 1px solid rgba(100,200,120,0.2); overflow: hidden; }
  .stat-fill { height: 100%; transition: width 0.3s ease; }
  #health-fill { background: linear-gradient(90deg, #c0392b, #e74c3c); }
  #oxygen-fill { background: linear-gradient(90deg, #2980b9, #3498db); }
  #hunger-fill { background: linear-gradient(90deg, #d35400, #e67e22); }
  .stat-val { font-size: 11px; color: #8fc9a0; min-width: 28px; }

  #inventory-bar {
    position: fixed; bottom: 0; left: 50%; transform: translateX(-50%);
    display: flex; gap: 6px; padding: 10px 16px 14px;
    background: linear-gradient(to top, rgba(0,0,0,0.9), transparent); z-index: 10;
  }
  .inv-slot {
    width: 52px; height: 52px; border: 1px solid rgba(100,200,120,0.3);
    background: rgba(0,20,10,0.7); display: flex; flex-direction: column;
    align-items: center; justify-content: center; font-size: 20px;
    position: relative; cursor: pointer; transition: border-color 0.2s, background 0.2s;
  }
  .inv-slot:hover { border-color: rgba(100,200,120,0.8); background: rgba(0,40,20,0.8); }
  .inv-slot.selected { border-color: #7dff9e; box-shadow: 0 0 10px rgba(125,255,158,0.3); }
  .inv-count { position: absolute; bottom: 2px; right: 4px; font-size: 9px; color: #7dff9e; }
  .inv-label { font-size: 7px; color: #5a9970; font-family: 'Orbitron', monospace; letter-spacing: 1px; margin-top: 1px; }

  #right-ui { text-align: right; }
  #day-display { font-family: 'Orbitron', monospace; font-size: 18px; font-weight: 700; color: #7dff9e; text-shadow: 0 0 15px rgba(125,255,158,0.5); }
  #depth-display { font-family: 'Orbitron', monospace; font-size: 11px; color: #5a9970; letter-spacing: 2px; }
  #score-display { font-family: 'Orbitron', monospace; font-size: 11px; color: #5a9970; letter-spacing: 2px; margin-top: 4px; }

  #message {
    position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);
    font-family: 'Orbitron', monospace; font-size: 13px; letter-spacing: 2px;
    color: #7dff9e; text-shadow: 0 0 20px rgba(125,255,158,0.8);
    pointer-events: none; opacity: 0; transition: opacity 0.3s; z-index: 20;
    text-align: center; padding: 12px 20px; background: rgba(0,0,0,0.7);
    border: 1px solid rgba(125,255,158,0.3);
  }

  #overlay {
    position: fixed; inset: 0; background: rgba(5,8,16,0.97);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    z-index: 30; gap: 18px;
  }
  #overlay .sub { font-family: 'Orbitron', monospace; font-size: 9px; letter-spacing: 6px; color: #3a6050; text-transform: uppercase; }
  #overlay h1 { font-family: 'Orbitron', monospace; font-size: clamp(26px, 5vw, 52px); font-weight: 900; color: #7dff9e; letter-spacing: 6px; text-shadow: 0 0 40px rgba(125,255,158,0.5); text-align: center; }
  #overlay .desc { font-size: 12px; color: #8fc9a0; text-align: center; max-width: 380px; line-height: 2; border: 1px solid rgba(100,200,120,0.15); padding: 16px 24px; background: rgba(0,20,10,0.4); }
  #start-btn { font-family: 'Orbitron', monospace; font-size: 13px; font-weight: 700; letter-spacing: 4px; color: #050810; background: #7dff9e; border: none; padding: 13px 38px; cursor: pointer; transition: box-shadow 0.2s, transform 0.1s; }
  #start-btn:hover { box-shadow: 0 0 30px rgba(125,255,158,0.7); transform: scale(1.03); }

  #controls-hint { position: fixed; bottom: 80px; right: 14px; font-size: 9px; color: #3a6050; letter-spacing: 1px; line-height: 1.9; text-align: right; pointer-events: none; z-index: 10; }

  #game-over { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.94); flex-direction: column; align-items: center; justify-content: center; z-index: 30; gap: 14px; }
  #game-over h2 { font-family: 'Orbitron', monospace; font-size: 36px; font-weight: 900; color: #e74c3c; letter-spacing: 5px; text-shadow: 0 0 30px rgba(231,76,60,0.6); }
  #game-over p { color: #8fc9a0; font-size: 12px; letter-spacing: 2px; }
  #restart-btn { font-family: 'Orbitron', monospace; font-size: 12px; letter-spacing: 3px; color: #050810; background: #e74c3c; border: none; padding: 12px 32px; cursor: pointer; margin-top: 8px; }
  #restart-btn:hover { box-shadow: 0 0 25px rgba(231,76,60,0.6); }
  canvas { display: block; }
</style>
</head>
<body>

<div id="overlay">
  <div class="sub">— survival game —</div>
  <h1>UNDER<br>THE SURFACE</h1>
  <div class="desc">
    The city above has collapsed.<br>
    You survive in the sewers and tunnels below.<br><br>
    🔦 Explore dark tunnels ・ ⛏ Mine for resources<br>
    🍄 Scavenge food ・ Avoid toxic waste & creatures<br><br>
    Manage your <span style="color:#e74c3c">health</span>, <span style="color:#3498db">oxygen</span> &amp; <span style="color:#e67e22">hunger</span>
  </div>
  <button id="start-btn" onclick="startGame()">DESCEND</button>
</div>

<div id="game-over">
  <h2>YOU PERISHED</h2>
  <p id="death-reason">The darkness claimed you.</p>
  <p id="final-score"></p>
  <button id="restart-btn" onclick="restartGame()">TRY AGAIN</button>
</div>

<div id="ui">
  <div class="stat-block">
    <div class="stat-label">Health</div>
    <div class="stat-bar-wrap">
      <div class="stat-bar"><div class="stat-fill" id="health-fill" style="width:100%"></div></div>
      <span class="stat-val" id="health-val">100</span>
    </div>
    <div class="stat-label">Oxygen</div>
    <div class="stat-bar-wrap">
      <div class="stat-bar"><div class="stat-fill" id="oxygen-fill" style="width:100%"></div></div>
      <span class="stat-val" id="oxygen-val">100</span>
    </div>
    <div class="stat-label">Hunger</div>
    <div class="stat-bar-wrap">
      <div class="stat-bar"><div class="stat-fill" id="hunger-fill" style="width:100%"></div></div>
      <span class="stat-val" id="hunger-val">100</span>
    </div>
  </div>
  <div id="right-ui">
    <div id="day-display">DAY 1</div>
    <div id="depth-display">DEPTH: 0m</div>
    <div id="score-display">SCORE: 0</div>
  </div>
</div>

<div id="inventory-bar">
  <div class="inv-slot selected" id="slot-0">🔦<div class="inv-label">TORCH</div><div class="inv-count" id="count-0">∞</div></div>
  <div class="inv-slot" id="slot-1">⛏<div class="inv-label">PICK</div><div class="inv-count" id="count-1">1</div></div>
  <div class="inv-slot" id="slot-2">🍄<div class="inv-label">MUSHROOM</div><div class="inv-count" id="count-2">0</div></div>
  <div class="inv-slot" id="slot-3">💊<div class="inv-label">MEDKIT</div><div class="inv-count" id="count-3">0</div></div>
  <div class="inv-slot" id="slot-4">⚙️<div class="inv-label">SCRAP</div><div class="inv-count" id="count-4">0</div></div>
  <div class="inv-slot" id="slot-5">🔋<div class="inv-label">BATTERY</div><div class="inv-count" id="count-5">0</div></div>
</div>

<div id="controls-hint">
  WASD / ARROWS — MOVE<br>
  E — MINE / INTERACT<br>
  1–6 — SELECT SLOT<br>
  F — USE ITEM
</div>

<div id="message"></div>
<canvas id="canvas"></canvas>

<script>
const canvas = document.getElementById('canvas');
const ctx = canvas.getContext('2d');
let W, H;
function resize(){ W = canvas.width = window.innerWidth; H = canvas.height = window.innerHeight; }
resize(); window.addEventListener('resize', resize);

let gameRunning = false, keys = {}, gameTime = 0, score = 0, day = 1, msgTimer = 0;
const TILE = 48, MAP_W = 55, MAP_H = 55;
const T = { EMPTY:0, WALL:1, TUNNEL:2, WATER:3, TOXIC:4, ORE:5, FOOD:6, MED:7, BATTERY:8, LADDER_DOWN:9, LADDER_UP:10 };

let map = [], particles = [], enemies = [], floatTexts = [];
let player = { x:0, y:0, health:100, oxygen:100, hunger:100, depth:0, selectedSlot:0,
  inventory:{mushroom:0,medkit:0,scrap:0,battery:0}, torchR:190, moving:false, facing:1, anim:0 };
let cam = { x:0, y:0 };

// Map generation
function genMap(){
  map = Array.from({length:MAP_H}, ()=>new Array(MAP_W).fill(T.WALL));
  let rooms = [];
  function carveRect(rx,ry,rw,rh){
    for(let y=ry;y<ry+rh;y++) for(let x=rx;x<rx+rw;x++)
      if(y>0&&y<MAP_H-1&&x>0&&x<MAP_W-1) map[y][x]=T.TUNNEL;
    rooms.push({cx:rx+Math.floor(rw/2), cy:ry+Math.floor(rh/2)});
  }
  function carveTunnel(x1,y1,x2,y2){
    let x=x1,y=y1;
    while(x!==x2){x+=x<x2?1:-1; if(y>0&&y<MAP_H-1&&x>0&&x<MAP_W-1)map[y][x]=T.TUNNEL;}
    while(y!==y2){y+=y<y2?1:-1; if(y>0&&y<MAP_H-1&&x>0&&x<MAP_W-1)map[y][x]=T.TUNNEL;}
  }
  for(let i=0;i<22;i++){
    let rw=3+Math.floor(Math.random()*7), rh=3+Math.floor(Math.random()*5);
    let rx=1+Math.floor(Math.random()*(MAP_W-rw-2)), ry=1+Math.floor(Math.random()*(MAP_H-rh-2));
    carveRect(rx,ry,rw,rh);
  }
  for(let i=1;i<rooms.length;i++) carveTunnel(rooms[i-1].cx,rooms[i-1].cy,rooms[i].cx,rooms[i].cy);

  // Water / toxic patches
  for(let i=0;i<9;i++){
    let px=2+Math.floor(Math.random()*(MAP_W-4)), py=2+Math.floor(Math.random()*(MAP_H-4));
    let sz=2+Math.floor(Math.random()*4), type=Math.random()<0.5?T.WATER:T.TOXIC;
    for(let dy=-sz;dy<=sz;dy++) for(let dx=-sz;dx<=sz;dx++){
      let nx=px+dx,ny=py+dy;
      if(ny>=0&&ny<MAP_H&&nx>=0&&nx<MAP_W&&map[ny][nx]===T.TUNNEL&&dx*dx+dy*dy<=sz*sz) map[ny][nx]=type;
    }
  }

  // Resources on walls adjacent to tunnels
  let resTypes=[T.ORE,T.FOOD,T.MED,T.BATTERY];
  for(let i=0;i<45;i++){
    let rx=1+Math.floor(Math.random()*(MAP_W-2)), ry=1+Math.floor(Math.random()*(MAP_H-2));
    if(map[ry][rx]===T.WALL){
      let adj=[[0,1],[0,-1],[1,0],[-1,0]];
      if(adj.some(([dx,dy])=>ry+dy>=0&&ry+dy<MAP_H&&rx+dx>=0&&rx+dx<MAP_W&&map[ry+dy][rx+dx]===T.TUNNEL))
        map[ry][rx]=resTypes[Math.floor(Math.random()*resTypes.length)];
    }
  }

  // Ladders
  let tunnels=[];
  for(let y=1;y<MAP_H-1;y++) for(let x=1;x<MAP_W-1;x++) if(map[y][x]===T.TUNNEL) tunnels.push({x,y});
  if(tunnels.length>4){
    let i1=Math.floor(Math.random()*tunnels.length);
    map[tunnels[i1].y][tunnels[i1].x]=T.LADDER_DOWN;
    let i2; do{i2=Math.floor(Math.random()*tunnels.length);}while(i2===i1);
    map[tunnels[i2].y][tunnels[i2].x]=T.LADDER_UP;
  }

  // Place player
  player.x=rooms[0].cx*TILE+TILE/2; player.y=rooms[0].cy*TILE+TILE/2;

  // Enemies
  enemies=[];
  for(let i=0;i<5+player.depth*2;i++){
    let ri=Math.floor(Math.random()*tunnels.length), et=tunnels[ri];
    let ex=et.x*TILE+TILE/2, ey=et.y*TILE+TILE/2;
    if(Math.hypot(ex-player.x,ey-player.y)>TILE*5)
      enemies.push({x:ex,y:ey,vx:0,vy:0,hp:2+player.depth,type:Math.floor(Math.random()*3),angle:Math.random()*Math.PI*2,spd:0.6+player.depth*0.15});
  }
}

function tileAt(wx,wy){ let tx=Math.floor(wx/TILE),ty=Math.floor(wy/TILE); if(ty<0||ty>=MAP_H||tx<0||tx>=MAP_W)return T.WALL; return map[ty][tx]; }
function walkable(t){ return t!==T.WALL&&t!==T.ORE&&t!==T.FOOD&&t!==T.MED&&t!==T.BATTERY; }

function spawnParts(x,y,col,n=8){ for(let i=0;i<n;i++){let a=Math.random()*Math.PI*2,s=0.5+Math.random()*2; particles.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s,life:40+Math.random()*30,color:col,sz:1+Math.random()*3});} }
function floatText(x,y,txt,col='#7dff9e'){ floatTexts.push({x,y,text:txt,color:col,life:80,vy:-0.7}); }

function showMsg(txt){ const m=document.getElementById('message'); m.textContent=txt; m.style.opacity='1'; msgTimer=130; }

function updateInvUI(){
  document.getElementById('count-2').textContent=player.inventory.mushroom||0;
  document.getElementById('count-3').textContent=player.inventory.medkit||0;
  document.getElementById('count-4').textContent=player.inventory.scrap||0;
  document.getElementById('count-5').textContent=player.inventory.battery||0;
}
function addItem(t){ player.inventory[t]=(player.inventory[t]||0)+1; updateInvUI(); }

function useItem(){
  let s=player.selectedSlot;
  if(s===2&&player.inventory.mushroom>0){player.hunger=Math.min(100,player.hunger+35);player.inventory.mushroom--;floatText(player.x,player.y-24,'+35 HUNGER','#e67e22');showMsg('Sewer mushroom eaten — hunger restored!');}
  else if(s===3&&player.inventory.medkit>0){player.health=Math.min(100,player.health+40);player.inventory.medkit--;floatText(player.x,player.y-24,'+40 HEALTH','#e74c3c');showMsg('Medkit used!');}
  else if(s===5&&player.inventory.battery>0){player.oxygen=Math.min(100,player.oxygen+50);player.inventory.battery--;floatText(player.x,player.y-24,'+50 OXYGEN','#3498db');showMsg('Battery recycled oxygen supply!');}
  updateInvUI();
}

function interact(){
  let px=Math.floor(player.x/TILE), py=Math.floor(player.y/TILE);
  for(let[dx,dy] of [[0,0],[1,0],[-1,0],[0,1],[0,-1],[1,1],[-1,1],[1,-1],[-1,-1]]){
    let nx=px+dx,ny=py+dy;
    if(ny<0||ny>=MAP_H||nx<0||nx>=MAP_W) continue;
    let t=map[ny][nx];
    if(t===T.ORE){map[ny][nx]=T.WALL;addItem('scrap');addItem('scrap');score+=10;spawnParts(nx*TILE+TILE/2,ny*TILE+TILE/2,'#c8a000',14);floatText(nx*TILE+TILE/2,ny*TILE,'⚙️ +2 SCRAP','#e2b800');showMsg('Mined ore — scrap metal found!');return;}
    if(t===T.FOOD){map[ny][nx]=T.TUNNEL;addItem('mushroom');addItem('mushroom');score+=8;spawnParts(nx*TILE+TILE/2,ny*TILE+TILE/2,'#9b59b6',10);floatText(nx*TILE+TILE/2,ny*TILE,'🍄 +2 MUSHROOMS','#c39bd3');showMsg('Found sewer mushrooms!');return;}
    if(t===T.MED){map[ny][nx]=T.TUNNEL;addItem('medkit');score+=15;spawnParts(nx*TILE+TILE/2,ny*TILE+TILE/2,'#e74c3c',10);floatText(nx*TILE+TILE/2,ny*TILE,'💊 +1 MEDKIT','#ff6b6b');showMsg('Found a medkit in the rubble!');return;}
    if(t===T.BATTERY){map[ny][nx]=T.TUNNEL;addItem('battery');score+=12;spawnParts(nx*TILE+TILE/2,ny*TILE+TILE/2,'#f1c40f',10);floatText(nx*TILE+TILE/2,ny*TILE,'🔋 +1 BATTERY','#f1c40f');showMsg('Battery found!');return;}
    if(t===T.LADDER_DOWN){player.depth++;score+=50;genMap();showMsg(`Descended deeper — Level ${player.depth+1}`);return;}
    if(t===T.LADDER_UP&&player.depth>0){player.depth--;genMap();showMsg(`Ascended — Level ${player.depth+1}`);return;}
  }
}

function update(){
  if(!gameRunning)return;
  gameTime++;
  day=1+Math.floor(gameTime/3600);
  document.getElementById('day-display').textContent=`DAY ${day}`;
  document.getElementById('depth-display').textContent=`DEPTH: ${player.depth*12+Math.floor(player.y/TILE)}m`;
  document.getElementById('score-display').textContent=`SCORE: ${score}`;

  // Movement
  let dx=0,dy=0;
  if(keys['w']||keys['ArrowUp'])dy=-1;
  if(keys['s']||keys['ArrowDown'])dy=1;
  if(keys['a']||keys['ArrowLeft']){dx=-1;player.facing=-1;}
  if(keys['d']||keys['ArrowRight']){dx=1;player.facing=1;}
  player.moving=dx!==0||dy!==0;
  if(player.moving&&gameTime%6===0)player.anim=(player.anim+1)%4;
  if(dx&&dy){dx*=0.707;dy*=0.707;}
  let spd=2.2,r=14;
  let nx=player.x+dx*spd,ny=player.y+dy*spd;
  if(walkable(tileAt(nx+r,player.y))&&walkable(tileAt(nx-r,player.y))&&walkable(tileAt(nx+r,player.y-r))&&walkable(tileAt(nx-r,player.y-r))&&walkable(tileAt(nx+r,player.y+r))&&walkable(tileAt(nx-r,player.y+r)))player.x=nx;
  if(walkable(tileAt(player.x,ny+r))&&walkable(tileAt(player.x,ny-r))&&walkable(tileAt(player.x+r,ny+r))&&walkable(tileAt(player.x+r,ny-r))&&walkable(tileAt(player.x-r,ny+r))&&walkable(tileAt(player.x-r,ny-r)))player.y=ny;

  // Tile hazards
  let ct=tileAt(player.x,player.y);
  if(ct===T.WATER){player.oxygen=Math.max(0,player.oxygen-0.18);if(gameTime%4===0)spawnParts(player.x+(-10+Math.random()*20),player.y,'rgba(52,152,219,0.6)',1);}
  if(ct===T.TOXIC){player.health=Math.max(0,player.health-0.09);if(gameTime%3===0)spawnParts(player.x+(-10+Math.random()*20),player.y,'rgba(39,174,96,0.5)',1);}

  // Decay
  if(gameTime%110===0)player.hunger=Math.max(0,player.hunger-1);
  if(gameTime%170===0)player.oxygen=Math.max(0,player.oxygen-1);
  if(player.hunger<=0)player.health=Math.max(0,player.health-0.05);
  if(player.oxygen<=0)player.health=Math.max(0,player.health-0.12);

  // Drip ambience
  if(gameTime%18===0&&Math.random()<0.25)spawnParts((Math.floor(player.x/TILE)+(-2+Math.random()*4))*TILE+24,(Math.floor(player.y/TILE)-1)*TILE+TILE,'rgba(20,60,40,0.4)',1);

  // Score for surviving
  if(gameTime%600===0){score+=5;floatText(player.x,player.y-35,'+5 SURVIVE','#7dff9e');}

  // Enemies
  for(let e of enemies){
    e.angle+=0.018;
    let edx=player.x-e.x,edy=player.y-e.y,edist=Math.hypot(edx,edy);
    if(edist<TILE*9&&edist>0){e.vx+=(edx/edist)*0.1;e.vy+=(edy/edist)*0.1;}
    else{e.vx+=Math.cos(e.angle)*0.04;e.vy+=Math.sin(e.angle)*0.04;}
    let ms=e.spd,es=Math.hypot(e.vx,e.vy);
    if(es>ms){e.vx=e.vx/es*ms;e.vy=e.vy/es*ms;}
    e.vx*=0.9;e.vy*=0.9;
    let enx=e.x+e.vx,eny=e.y+e.vy;
    if(walkable(tileAt(enx,e.y)))e.x=enx;
    if(walkable(tileAt(e.x,eny)))e.y=eny;
    if(edist<22){player.health=Math.max(0,player.health-0.25);if(gameTime%80===0)floatText(player.x,player.y-20,'-HP','#e74c3c');}
  }

  // Update particles
  for(let p of particles){p.x+=p.vx;p.y+=p.vy;p.vy+=0.06;p.vx*=0.94;p.vy*=0.94;p.life--;}
  particles=particles.filter(p=>p.life>0);
  for(let ft of floatTexts){ft.y+=ft.vy;ft.life--;}
  floatTexts=floatTexts.filter(f=>f.life>0);

  // Camera
  cam.x+=(player.x-W/2-cam.x)*0.12;
  cam.y+=(player.y-H/2-cam.y)*0.12;

  // UI bars
  document.getElementById('health-fill').style.width=player.health+'%';
  document.getElementById('oxygen-fill').style.width=player.oxygen+'%';
  document.getElementById('hunger-fill').style.width=player.hunger+'%';
  document.getElementById('health-val').textContent=Math.floor(player.health);
  document.getElementById('oxygen-val').textContent=Math.floor(player.oxygen);
  document.getElementById('hunger-val').textContent=Math.floor(player.hunger);

  if(msgTimer>0){msgTimer--;if(msgTimer===0)document.getElementById('message').style.opacity='0';}
  if(player.health<=0)endGame();
}

// Tile base colors
const TCOLORS = {
  [T.WALL]: ['#151520','#181822','#1c1c28'],
  [T.TUNNEL]: ['#0b150d','#0d1a0f','#0f1e11'],
  [T.WATER]: ['#0a1628','#0c1e34','#0e2440'],
  [T.TOXIC]: ['#0a1a08','#0c2009','#0e2709'],
};

function draw(){
  ctx.fillStyle='#040709'; ctx.fillRect(0,0,W,H);
  ctx.save(); ctx.translate(-cam.x,-cam.y);

  let sx=Math.max(0,Math.floor(cam.x/TILE)-1), ex=Math.min(MAP_W,Math.ceil((cam.x+W)/TILE)+1);
  let sy=Math.max(0,Math.floor(cam.y/TILE)-1), ey=Math.min(MAP_H,Math.ceil((cam.y+H)/TILE)+1);

  for(let y=sy;y<ey;y++){
    for(let x=sx;x<ex;x++){
      let t=map[y][x], wx=x*TILE, wy=y*TILE;
      let dist=Math.hypot(wx+TILE/2-player.x, wy+TILE/2-player.y);
      let vis=Math.max(0,1-dist/player.torchR);
      if(vis<0.01){ctx.fillStyle='#000';ctx.fillRect(wx,wy,TILE,TILE);continue;}

      let cols=TCOLORS[t]||['#0f0f18','#111120','#131322'];
      ctx.fillStyle=cols[(x*7+y*13)%3]; ctx.fillRect(wx,wy,TILE,TILE);

      if(t===T.WATER){
        let w=Math.sin(gameTime*0.05+x*0.5)*3;
        ctx.fillStyle=`rgba(20,80,160,${0.28+Math.sin(gameTime*0.03+y)*0.08})`;
        ctx.fillRect(wx,wy+w,TILE,TILE);
        if(Math.abs(x+y)%4===0){ctx.strokeStyle=`rgba(52,152,219,${vis*0.2})`;ctx.lineWidth=1;ctx.beginPath();ctx.moveTo(wx+4,wy+TILE/2+w);ctx.lineTo(wx+TILE-4,wy+TILE/2+w);ctx.stroke();}
      }
      if(t===T.TOXIC){
        ctx.fillStyle=`rgba(30,120,20,${0.22+Math.sin(gameTime*0.04+x+y)*0.08})`;
        ctx.fillRect(wx,wy,TILE,TILE);
      }
      // Resource nodes
      if(t===T.ORE){
        let pulse=Math.sin(gameTime*0.06+x)*0.2;
        ctx.fillStyle=`rgba(200,150,0,${0.35+pulse})`;
        ctx.beginPath();ctx.arc(wx+TILE/2,wy+TILE/2,10,0,Math.PI*2);ctx.fill();
        ctx.fillStyle='rgba(255,220,60,0.7)';ctx.beginPath();ctx.arc(wx+TILE/2,wy+TILE/2,4,0,Math.PI*2);ctx.fill();
      }
      if(t===T.FOOD||t===T.MED||t===T.BATTERY){
        let emojis={[T.FOOD]:'🍄',[T.MED]:'💊',[T.BATTERY]:'🔋'};
        let glows={[T.FOOD]:'rgba(150,60,200,0.4)',[T.MED]:'rgba(220,50,50,0.4)',[T.BATTERY]:'rgba(240,200,0,0.4)'};
        let pulse=Math.sin(gameTime*0.07+x+y)*0.15;
        ctx.fillStyle=glows[t]; ctx.beginPath();ctx.arc(wx+TILE/2,wy+TILE/2,11+pulse*4,0,Math.PI*2);ctx.fill();
        ctx.font='18px serif';ctx.textAlign='center';ctx.fillText(emojis[t],wx+TILE/2,wy+TILE/2+7);
      }
      if(t===T.LADDER_DOWN||t===T.LADDER_UP){
        let col=t===T.LADDER_DOWN?'rgba(125,255,158,':'rgba(255,200,80,';
        let pulse=Math.sin(gameTime*0.07)*0.3;
        ctx.fillStyle=col+(0.12+pulse)+')';ctx.fillRect(wx+4,wy+4,TILE-8,TILE-8);
        ctx.strokeStyle=col+(0.6+pulse)+')';ctx.lineWidth=1.5;ctx.strokeRect(wx+4,wy+4,TILE-8,TILE-8);
        ctx.font='22px serif';ctx.textAlign='center';ctx.fillText(t===T.LADDER_DOWN?'🪜':'⬆',wx+TILE/2,wy+TILE/2+8);
      }

      // Darkness overlay
      ctx.fillStyle=`rgba(0,0,0,${1-vis*vis})`;ctx.fillRect(wx,wy,TILE,TILE);

      // Pipe/crack texture on walls
      if(t===T.WALL&&vis>0.1){
        if((x*3+y*5)%7===0){ctx.strokeStyle=`rgba(30,50,40,${vis*0.35})`;ctx.lineWidth=1.5;ctx.beginPath();ctx.moveTo(wx,wy+TILE/2);ctx.lineTo(wx+TILE,wy+TILE/2);ctx.stroke();}
        if((x*4+y*6)%9===0){ctx.strokeStyle=`rgba(25,40,35,${vis*0.3})`;ctx.lineWidth=1;ctx.beginPath();ctx.moveTo(wx+TILE/3,wy);ctx.lineTo(wx+TILE/3,wy+TILE);ctx.stroke();}
      }
    }
  }

  // Enemies
  for(let e of enemies){
    let d=Math.hypot(e.x-player.x,e.y-player.y),v=Math.max(0,1-d/player.torchR);
    if(v<0.05)continue;
    ctx.save();ctx.globalAlpha=v;
    let gc=ctx.createRadialGradient(e.x,e.y,0,e.x,e.y,22);
    let gcs=['rgba(200,30,30,0.5)','rgba(200,100,0,0.5)','rgba(100,0,200,0.5)'];
    gc.addColorStop(0,gcs[e.type]);gc.addColorStop(1,'rgba(0,0,0,0)');
    ctx.fillStyle=gc;ctx.beginPath();ctx.arc(e.x,e.y,22,0,Math.PI*2);ctx.fill();
    ctx.fillStyle=['#c0392b','#e67e22','#8e44ad'][e.type];
    ctx.beginPath();ctx.arc(e.x,e.y,10,0,Math.PI*2);ctx.fill();
    ctx.fillStyle='rgba(255,255,255,0.9)';ctx.beginPath();ctx.arc(e.x+4,e.y-3,2.5,0,Math.PI*2);ctx.fill();
    ctx.fillStyle='#111';ctx.beginPath();ctx.arc(e.x+4,e.y-3,1.2,0,Math.PI*2);ctx.fill();
    ctx.restore();
  }

  // Particles
  for(let p of particles){ctx.save();ctx.globalAlpha=Math.min(1,p.life/50);ctx.fillStyle=p.color;ctx.beginPath();ctx.arc(p.x,p.y,p.sz,0,Math.PI*2);ctx.fill();ctx.restore();}

  // Player
  let bob=player.moving?Math.sin(gameTime*0.28)*2.5:0;
  let px=player.x, py=player.y+bob;
  // Torch glow
  let tg=ctx.createRadialGradient(px,py,0,px,py,player.torchR*1.3);
  tg.addColorStop(0,'rgba(190,150,70,0.07)');tg.addColorStop(0.6,'rgba(160,110,40,0.03)');tg.addColorStop(1,'rgba(0,0,0,0)');
  ctx.fillStyle=tg;ctx.beginPath();ctx.arc(px,py,player.torchR*1.3,0,Math.PI*2);ctx.fill();
  // Player body
  ctx.save();ctx.translate(px,py);ctx.scale(player.facing,1);
  ctx.fillStyle='rgba(0,0,0,0.35)';ctx.beginPath();ctx.ellipse(0,16,10,4,0,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#2c3e50';ctx.fillRect(-7,-15,14,18);
  ctx.fillStyle='#d5c5b5';ctx.fillRect(-6,-27,12,13);
  ctx.fillStyle='#2c3e50';ctx.fillRect(-7,-31,14,7);
  ctx.fillStyle='rgba(255,220,100,0.9)';ctx.fillRect(7,-21,6,4);
  ctx.fillStyle='rgba(255,240,180,0.7)';ctx.beginPath();ctx.moveTo(13,-19);ctx.lineTo(32,-32);ctx.lineTo(32,-8);ctx.closePath();ctx.fill();
  ctx.fillStyle='#7dff9e';ctx.fillRect(0,-24,4,3);
  ctx.restore();

  // Floating texts
  for(let ft of floatTexts){ctx.save();ctx.globalAlpha=Math.min(1,ft.life/30);ctx.font='bold 12px "Share Tech Mono",monospace';ctx.fillStyle=ft.color;ctx.textAlign='center';ctx.fillText(ft.text,ft.x,ft.y);ctx.restore();}

  ctx.restore(); // camera

  // Vignette
  let vg=ctx.createRadialGradient(W/2,H/2,H*0.25,W/2,H/2,H*0.85);
  vg.addColorStop(0,'rgba(0,0,0,0)');vg.addColorStop(1,'rgba(0,0,0,0.88)');
  ctx.fillStyle=vg;ctx.fillRect(0,0,W,H);

  // Scanlines
  ctx.fillStyle='rgba(0,0,0,0.025)';
  for(let sy=0;sy<H;sy+=2)ctx.fillRect(0,sy,W,1);

  // Environmental color tint
  let ct2=tileAt(player.x,player.y);
  if(ct2===T.WATER){ctx.fillStyle='rgba(20,60,120,0.2)';ctx.fillRect(0,0,W,H);}
  if(ct2===T.TOXIC){ctx.fillStyle='rgba(20,80,20,0.18)';ctx.fillRect(0,0,W,H);}
}

function loop(){ update(); draw(); requestAnimationFrame(loop); }

function startGame(){
  document.getElementById('overlay').style.display='none';
  gameRunning=true;
  player.health=100;player.oxygen=100;player.hunger=100;
  player.depth=0;player.inventory={mushroom:0,medkit:0,scrap:0,battery:0};
  score=0;gameTime=0;day=1;particles=[];floatTexts=[];
  genMap(); updateInvUI();
  showMsg('You descend into the tunnels below the broken city...');
}
function endGame(){
  gameRunning=false;
  document.getElementById('game-over').style.display='flex';
  let r=player.oxygen<5?'You asphyxiated in the stale air.':player.hunger<5?'You starved in the darkness.':'Overwhelmed by the creatures below.';
  document.getElementById('death-reason').textContent=r;
  document.getElementById('final-score').textContent=`SCORE: ${score}  ·  DEPTH: ${player.depth}  ·  DAY: ${day}`;
}
function restartGame(){ document.getElementById('game-over').style.display='none'; startGame(); }

window.addEventListener('keydown',e=>{
  keys[e.key]=true;
  if(e.key==='e'||e.key==='E'){e.preventDefault();interact();}
  if(e.key==='f'||e.key==='F'){e.preventDefault();useItem();}
  if(e.key>='1'&&e.key<='6'){
    player.selectedSlot=parseInt(e.key)-1;
    document.querySelectorAll('.inv-slot').forEach((s,i)=>s.classList.toggle('selected',i===player.selectedSlot));
  }
  if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight',' '].includes(e.key))e.preventDefault();
});
window.addEventListener('keyup',e=>{keys[e.key]=false;});

document.querySelectorAll('.inv-slot').forEach((slot,i)=>{
  slot.addEventListener('click',()=>{
    player.selectedSlot=i;
    document.querySelectorAll('.inv-slot').forEach((s,j)=>s.classList.toggle('selected',j===i));
    if(gameRunning)useItem();
  });
});

loop();
</script>
</body>
</html>

