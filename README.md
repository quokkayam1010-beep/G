<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>사격 아레나 - 멀티플레이</title>
<style>
:root{--card:#fff;--ink:#14171C;--muted:#5B6470;--accent:#FF4655;--on:#fff;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light;}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--card:#181B21;--ink:#ECEEF1;--muted:#98A1AD;color-scheme:dark;}}
:root[data-theme="dark"]{--card:#181B21;--ink:#ECEEF1;--muted:#98A1AD;color-scheme:dark;}
*,*::before,*::after{box-sizing:inherit;}
html,body{margin:0;height:100%;overflow:hidden;background:#9fb4c9;font-family:system-ui,-apple-system,"Apple SD Gothic Neo","Noto Sans KR",sans-serif;-webkit-user-select:none;user-select:none;-webkit-touch-callout:none;}
canvas{position:fixed;inset:0;width:100%;height:100%;touch-action:none;display:block;}
#hud{position:fixed;left:0;right:0;top:calc(env(safe-area-inset-top,0px) + 12px);display:flex;justify-content:space-between;padding:0 16px;color:#fff;font-weight:600;font-size:17px;text-shadow:0 1px 3px rgba(0,0,0,.6);pointer-events:none;font-variant-numeric:tabular-nums;}
#room-badge{position:fixed;left:16px;top:calc(env(safe-area-inset-top,0px) + 44px);padding:6px 10px;border-radius:8px;background:rgba(0,0,0,.45);color:#fff;font-size:13px;font-weight:600;cursor:pointer;z-index:5;}
#room-badge[hidden]{display:none;}
#cross{position:fixed;left:50%;top:50%;width:0;height:0;pointer-events:none;--c:#fff;}
#cross i,#cross::before,#cross::after{content:"";position:absolute;background:var(--c);box-shadow:0 0 2px #000;}
#cross::before{width:12px;height:2px;left:-6px;top:-1px;}
#cross::after{width:2px;height:12px;left:-1px;top:-6px;}
#cross.hit{--c:var(--accent);}
#ammo{position:fixed;right:16px;bottom:calc(env(safe-area-inset-bottom,0px) + 128px);color:#fff;font-weight:600;text-shadow:0 1px 3px rgba(0,0,0,.6);pointer-events:none;}
#inv-badge{position:fixed;left:50%;top:calc(env(safe-area-inset-top,0px) + 44px);transform:translateX(-50%);background:rgba(59,130,246,.85);color:#fff;padding:5px 12px;border-radius:14px;font-size:13px;font-weight:700;pointer-events:none;z-index:5;}
#inv-badge[hidden]{display:none;}
#lock-hint{position:fixed;left:50%;bottom:calc(env(safe-area-inset-bottom,0px) + 28px);transform:translateX(-50%);background:rgba(20,23,28,.65);color:#fff;padding:7px 14px;border-radius:16px;font-size:13px;font-weight:600;pointer-events:none;z-index:6;white-space:nowrap;}
#lock-hint[hidden]{display:none;}
body.touch #lock-hint{display:none!important;}
#hurt{position:fixed;inset:0;pointer-events:none;opacity:0;transition:opacity .4s;background:radial-gradient(transparent 45%,rgba(255,70,85,.75));}
#stick{position:fixed;left:24px;bottom:calc(env(safe-area-inset-bottom,0px) + 28px);width:110px;height:110px;border-radius:50%;background:rgba(255,255,255,.28);border:2px solid rgba(255,255,255,.7);touch-action:none;display:none;}
#knob{position:absolute;left:35px;top:35px;width:40px;height:40px;border-radius:50%;background:rgba(255,255,255,.9);}
#fire{position:fixed;right:24px;bottom:calc(env(safe-area-inset-bottom,0px) + 36px);width:84px;height:84px;border-radius:50%;background:var(--accent);color:var(--on);border:3px solid #fff;font:600 16px inherit;touch-action:none;display:none;}
#jump-btn{position:fixed;right:120px;bottom:calc(env(safe-area-inset-bottom,0px) + 44px);width:64px;height:64px;border-radius:50%;background:rgba(255,255,255,.32);color:#fff;border:2px solid rgba(255,255,255,.8);font:600 14px inherit;touch-action:none;display:none;text-shadow:0 1px 2px rgba(0,0,0,.5);}
#crouch-btn{position:fixed;right:196px;bottom:calc(env(safe-area-inset-bottom,0px) + 44px);width:64px;height:64px;border-radius:50%;background:rgba(20,23,28,.45);color:#fff;border:2px solid rgba(255,255,255,.8);font:600 14px inherit;touch-action:none;display:none;text-shadow:0 1px 2px rgba(0,0,0,.5);}
#crouch-btn.active{background:var(--accent);border-color:#fff;}
#auto-btn{position:fixed;right:120px;bottom:calc(env(safe-area-inset-bottom,0px) + 116px);padding:8px 14px;border-radius:18px;background:var(--accent);color:#fff;border:2px solid rgba(255,255,255,.85);font:600 13px inherit;touch-action:none;display:none;text-shadow:0 1px 2px rgba(0,0,0,.5);}
#auto-btn.off{background:rgba(20,23,28,.55);}
.touch #stick,.touch #fire,.touch #jump-btn,.touch #crouch-btn,.touch #auto-btn{display:block;}
#ov{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(10,14,20,.55);padding:24px;z-index:10;}
#ov[hidden]{display:none;}
.card{background:var(--card);color:var(--ink);border-radius:16px;padding:24px 22px;max-width:360px;width:100%;max-height:92vh;overflow-y:auto;}
.card h1{font-size:22px;margin:0 0 10px;letter-spacing:-.02em;}
.card p{margin:0 0 16px;color:var(--muted);line-height:1.55;font-size:14px;}
.card button{width:100%;font:600 15px inherit;padding:12px;border:0;border-radius:10px;background:var(--accent);color:var(--on);cursor:pointer;}
.card button:disabled{opacity:.6;cursor:not-allowed;}
.card button:focus-visible{outline:2px solid var(--ink);outline-offset:3px;}
.card .seg{display:flex;gap:8px;margin:0 0 12px;}
.card .seg button{flex:1;width:auto;padding:9px 0;font-size:14px;background:transparent;color:var(--ink);border:1.5px solid var(--muted);}
.card .seg button[aria-pressed="true"]{background:var(--accent);color:var(--on);border-color:var(--accent);}
.card .ghost{margin-top:8px;background:transparent;color:var(--ink);border:1.5px solid var(--muted);}
.card .pname{width:100%;margin:0 0 12px;padding:10px 12px;border-radius:10px;border:1.5px solid var(--muted);background:transparent;color:var(--ink);font:600 15px inherit;-webkit-user-select:text;user-select:text;}
.mp-box{margin-top:12px;padding-top:12px;border-top:1px solid rgba(128,128,128,.25);}
.mp-row{display:flex;gap:8px;margin-top:8px;}
.mp-row input{flex:1;min-width:0;padding:10px 12px;border-radius:10px;border:1.5px solid var(--muted);background:transparent;color:var(--ink);font:600 15px inherit;text-transform:uppercase;letter-spacing:.08em;}
.mp-row button{width:auto;padding:10px 16px;white-space:nowrap;}
#mp-status{margin:8px 0 0;font-size:13px;color:var(--accent);min-height:18px;}
#quit{position:fixed;right:16px;top:calc(env(safe-area-inset-top,0px) + 44px);padding:6px 12px;border-radius:8px;border:0;background:rgba(0,0,0,.45);color:#fff;font:600 14px inherit;cursor:pointer;z-index:5;}
#quit[hidden]{display:none;}
#toast{position:fixed;left:50%;bottom:calc(env(safe-area-inset-bottom,0px) + 165px);transform:translateX(-50%);background:rgba(20,23,28,.85);color:#fff;padding:8px 14px;border-radius:20px;font-size:13px;font-weight:600;opacity:0;pointer-events:none;transition:opacity .25s;z-index:20;}
</style>
</head>
<body>
<canvas id="cv"></canvas>
<div id="hud"><span id="sc">점수 0</span><span id="tm">60</span><span id="hp">HP 100</span></div>
<div id="room-badge" hidden title="클릭해서 방 코드 복사">방 코드: <b id="room-code-txt"></b> 📋</div>
<div id="inv-badge" hidden>🛡️ 부활 무적 중</div>
<div id="cross"></div>
<div id="ammo"></div>
<div id="lock-hint" hidden>마우스 잠금 해제됨 · V키를 눌러 고정 / 다시 누르면 해제 · 잠금 안 되면 드래그로 조준</div>
<div id="hurt"></div><button id="quit" hidden>나가기</button>
<div id="stick"><div id="knob"></div></div>
<button id="crouch-btn">앉기</button>
<button id="jump-btn">점프</button>
<button id="fire">발사</button>
<button id="auto-btn">오토 ON</button>
<div id="toast"></div>
<div id="ov"><div class="card">
<h1 id="ot">사격 아레나</h1>
<p id="op">60초 동안 사방에서 나타나는 로봇을 쓰러뜨리세요. 머리를 노리면 점수가 두 배예요.<br>대전은 3분 제한이고, 가장 많이 쓰러뜨린 사람이 이겨요. 맵은 방 만든 사람이 고른 걸로 정해져요.<br><br>폰: 조이스틱 이동 · 화면 드래그 조준 · 앉기/점프 버튼 · 오토 버튼으로 자동 조준·발사 켜기/끄기(쉬움·보통)<br>PC: WASD 이동 · C/Ctrl 앉기 · Space 점프 · 마우스 고정 조준(V키 토글) · 클릭 발사 · R 장전</p>
<input id="pname" class="pname" type="text" maxlength="10" placeholder="이름 (최대 10자)" autocomplete="off">
<div class="seg" id="mapseg"><button data-m="arena" aria-pressed="false">야외</button><button data-m="warehouse" aria-pressed="true">창고</button><button data-m="city" aria-pressed="false">도시 골목</button></div>
<div class="seg" id="seg">
<button data-d="easy" aria-pressed="false">쉬움</button>
<button data-d="normal" aria-pressed="true">보통</button>
<button data-d="hard" aria-pressed="false">어려움</button>
</div>
<button id="go">혼자 하기</button>
<div class="mp-box">
<button id="host-btn" class="ghost">친구와 대전 (방 만들기)</button>
<div class="mp-row">
<input id="join-code" type="text" maxlength="6" placeholder="방 코드 입력" autocomplete="off">
<button id="join-btn">입장</button>
</div>
<div id="mp-status"></div>
</div>
</div></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
(function(){
var T=THREE, $=function(i){return document.getElementById(i);}, cv=$('cv');
var touch=('ontouchstart' in window)||navigator.maxTouchPoints>0;var autoOn=true;
if(touch) document.body.classList.add('touch');
function toast(msg){var el=$('toast');el.textContent=msg;el.style.opacity=1;clearTimeout(toast._t);toast._t=setTimeout(function(){el.style.opacity=0;},2000);}
var guestName='플레이어'+Math.floor(100+Math.random()*900),myName=guestName;
function curName(){var n=($('pname').value||'').replace(/[<>&"'`]/g,'').trim().slice(0,10);return n||guestName;}
function saveName(){try{localStorage.setItem('arena-name',$('pname').value.trim().slice(0,10));}catch(e){}}
try{var sv=localStorage.getItem('arena-name');if(sv)$('pname').value=sv.slice(0,10);}catch(e){}
function esc(t){return String(t).replace(/[&<>"']/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];});}
var R=new T.WebGLRenderer({canvas:cv,antialias:true});
R.setPixelRatio(Math.min(window.devicePixelRatio||1,2));
var scene=new T.Scene(); scene.background=new T.Color(0x23272e); scene.fog=new T.Fog(0x23272e,18,60);
var cam=new T.PerspectiveCamera(75,1,.1,100); cam.rotation.order='YXZ'; cam.position.set(0,1.6,0);
var hemi=new T.HemisphereLight(0xffffff,0x6b7280,1.15);scene.add(hemi);
var sun=new T.DirectionalLight(0xffffff,.5); sun.position.set(10,20,5); scene.add(sun);
function rnd(a,b){return a+Math.random()*(b-a);}
var seed=12345;function srnd(a,b){seed=(seed*1664525+1013904223)>>>0;return a+(seed/4294967296)*(b-a);}
var covers=[], blocks=[], mapG=null, curMap='', selMap='warehouse';
function box(w,h,d,x,z,col){var m=new T.Mesh(new T.BoxGeometry(w,h,d),new T.MeshLambertMaterial({color:col})); m.position.set(x,h/2,z); m.add(new T.LineSegments(new T.EdgesGeometry(m.geometry),new T.LineBasicMaterial({color:0x000000,transparent:true,opacity:.3}))); mapG.add(m); covers.push(m); return m;}
function blk(w,h,d,x,z,col){box(w,h,d,x,z,col);blocks.push({x:x,z:z,h:h,r:Math.max(w,d)/2,hw:w/2,hd:d/2});}
function ground(col,gc){var f=new T.Mesh(new T.PlaneGeometry(80,80),new T.MeshLambertMaterial({color:col}));f.rotation.x=-Math.PI/2;mapG.add(f);var g=new T.GridHelper(80,40,gc,gc);g.position.y=.01;mapG.add(g);}
function walls(h,col){box(60,h,1,0,-30,col);box(60,h,1,0,30,col);box(1,h,60,-30,0,col);box(1,h,60,30,0,col);}
function sky(bg,fn,ff,hi,si){scene.background=new T.Color(bg);scene.fog=new T.Fog(bg,fn,ff);hemi.intensity=hi;sun.intensity=si;}
function strip(w,d,x,z,col){var m=new T.Mesh(new T.PlaneGeometry(w,d),new T.MeshBasicMaterial({color:col}));m.rotation.x=-Math.PI/2;m.position.set(x,.02,z);mapG.add(m);}
var MAPS={
arena:function(){
  sky(0x9fb4c9,20,70,1,.6);ground(0x6b7785,0x59636f);walls(5,0x3c4452);seed=12345;
  for(var i=0;i<14;i++){var w=srnd(2,4),h=srnd(1.2,2.6),d=srnd(1,3),x=srnd(-24,24),z=srnd(-24,24);if(Math.hypot(x,z)<5){x+=8;}blk(w,h,d,x,z,i%2?0xd7dde4:0x4b5563);}
},
warehouse:function(){
  sky(0x23272e,18,60,1.15,.5);ground(0x80858d,0x6f747d);walls(8,0x424a56);
  var ceil=new T.Mesh(new T.PlaneGeometry(60,60),new T.MeshLambertMaterial({color:0x2e343c}));ceil.rotation.x=Math.PI/2;ceil.position.y=8;mapG.add(ceil);
  var lm=new T.MeshBasicMaterial({color:0xfff1c0});
  [-18,0,18].forEach(function(gx){[-18,0,18].forEach(function(gz){var l=new T.Mesh(new T.PlaneGeometry(4,.7),lm);l.rotation.x=Math.PI/2;l.position.set(gx,7.95,gz);mapG.add(l);});});
  strip(.35,56,-3.5,0,0xe6b422);strip(.35,56,3.5,0,0xe6b422);
  var CC={g:0x5a7a45,m:0xc9972b,b:0x7a5a3c,s:0x6b7280,w:0xc9ccd1,k:0x56606e};
  blk(6,2.6,2.4,-18,-14,CC.g);blk(6,2.6,2.4,-6,-14,CC.m);blk(6,2.6,2.4,10,-14,CC.b);
  blk(2.4,2.6,6,20,-6,CC.s);blk(2.4,2.6,6,-23,0,CC.w);
  blk(6,2.6,2.4,-12,9,CC.m);blk(6,2.6,2.4,7,9,CC.g);
  blk(2.4,2.6,6,18,16,CC.b);blk(6,2.6,2.4,-4,21,CC.s);blk(6,2.6,2.4,-20,20,CC.w);
  blk(1.4,1,1.4,-12,5.3,CC.b);blk(1.4,2,1.4,-12,6.7,CC.b);
  blk(1.4,1,1.4,4.6,-14,CC.m);blk(1.4,2,1.4,6,-14,CC.m);
  blk(1.4,1.1,1.4,-3,-6,CC.m);blk(1.4,1.1,1.4,3.5,-5.5,CC.b);blk(1.4,1.1,1.4,0,14,CC.g);
  blk(1.4,1.1,1.4,-8,-24,CC.b);blk(1.4,1.1,1.4,12,-24,CC.m);blk(1.4,1.1,1.4,24,22,CC.g);
  blk(1.4,1.1,1.4,-26,-20,CC.m);blk(1.4,1.1,1.4,24,-24,CC.b);blk(1.4,1.1,1.4,2,26,CC.m);
  blk(1,5,1,-11,-3,CC.s);blk(1,5,1,11,-3,CC.s);blk(1,5,1,-11,16,CC.s);blk(1,5,1,11,16,CC.s);
  blk(8,2.2,.8,-8,-26.5,CC.k);blk(8,2.2,.8,8,-26.5,CC.k);blk(.8,2.2,8,26.5,6,CC.k);blk(.8,2.2,8,-26.5,-12,CC.k);
},
city:function(){
  sky(0xe8bf93,25,75,1.05,.7);ground(0x5d5f63,0x4e5054);walls(9,0x8b8478);
  strip(.3,56,0,0,0xe9e6dc);strip(56,.3,0,0,0xe9e6dc);
  var BC=[0x8c8478,0x6f7c85,0x9a8f7e,0x77706a,0x7e8a74];
  blk(9,8,9,-16,-16,BC[0]);blk(9,9,9,16,-16,BC[1]);blk(9,8,9,-16,16,BC[2]);blk(9,9,9,16,16,BC[3]);
  blk(7,8,6,0,-24,BC[4]);blk(7,9,6,0,24,BC[0]);blk(6,8,7,-24,0,BC[1]);blk(6,9,7,24,0,BC[2]);
  blk(3.6,1.2,1.7,-8,-5,0x4d6b5a);blk(3.6,1.2,1.7,8,5,0xc9972b);blk(3.6,1.2,1.7,-5,10,0x9aa0a6);blk(3.6,1.2,1.7,6,-10,0x4d6b5a);
  blk(1.7,1.2,3.6,-20,8,0x9aa0a6);blk(1.7,1.2,3.6,20,-8,0xc9972b);
  blk(2,1.1,1.2,-3,-14,0x3f5a48);blk(2,1.1,1.2,3,14,0x3f5a48);blk(2,1.1,1.2,-12,0,0x3f5a48);blk(2,1.1,1.2,12,0,0x3f5a48);
  blk(2.4,1,.6,0,-8,0xb8b2a6);blk(2.4,1,.6,0,8,0xb8b2a6);blk(.6,1,2.4,-8,0,0xb8b2a6);blk(.6,1,2.4,8,0,0xb8b2a6);
}
};
function buildMap(id){if(!MAPS[id])id='warehouse';if(curMap===id)return;curMap=id;if(mapG)scene.remove(mapG);mapG=new T.Group();scene.add(mapG);covers.length=0;blocks.length=0;MAPS[id]();}
buildMap('warehouse');
var enemies=[], ray=new T.Raycaster(), ray2=new T.Raycaster();
var gun=new T.Group(),gm=new T.MeshLambertMaterial({color:0x2b3038}),gm2=new T.MeshLambertMaterial({color:0x4a525e}),gr=0;
function gp(w,h,d,x,y,z,m){var q=new T.Mesh(new T.BoxGeometry(w,h,d),m);q.position.set(x,y,z);gun.add(q);}
gp(.07,.1,.34,0,0,0,gm);gp(.035,.035,.22,0,.025,-.26,gm2);gp(.05,.12,.07,0,-.1,.06,gm2);gp(.025,.03,.03,0,.065,-.1,gm2);gp(.05,.08,.08,0,-.07,.16,gm);
var mz=new T.Mesh(new T.SphereGeometry(.05,8,6),new T.MeshBasicMaterial({color:0xffd24a}));mz.position.set(0,.025,-.4);mz.visible=false;gun.add(mz);
scene.add(cam);cam.add(gun);gun.position.set(.2,-.22,-.5);
var dead=false,deadT=0,invT=0,pt=0,mode='solo',others={};
var feetY=0,velY=0,onGround=true,crouching=false,eyeOffset=1.6;
var peer=null,conns={},isHost=false,roomCode='';
var mpPhase='playing',mpVotes={},voteEndsAt=0,voteTimer=null;
var LV={easy:{hp:150,max:3,dmg:5,fm:1.5,as:.05,sp:1.2},normal:{hp:200,max:4,dmg:8,fm:1,as:.03,sp:1.5},hard:{hp:250,max:6,dmg:10,fm:.75,as:0,sp:2.2}},D=LV.normal;
var state='idle',score=0,hp=100,tl=60,ammo=20,rl=0,cd=0,sp=0,firing=false,yaw=0,pitch=0,f=0,s=0,mv={x:0,y:0},keys={},ac=null;
function isPointerLocked(){return document.pointerLockElement===cv;}
function updateLockHint(){if(state!=='play'||touch){$('lock-hint').hidden=true;return;}$('lock-hint').hidden=isPointerLocked();}
function tryPointerLock(){if(state!=='play')return;if(isPointerLocked()){updateLockHint();return;}if(!cv.requestPointerLock){toast('이 브라우저에서는 마우스 잠금을 지원하지 않아요.');return;}try{var result=cv.requestPointerLock();if(result&&typeof result.then==='function'){result.then(function(){updateLockHint();}).catch(function(){updateLockHint();toast('마우스 잠금에 실패했어요. HTTPS 또는 localhost에서 실행해 주세요.');});}else{setTimeout(function(){updateLockHint();if(!isPointerLocked())toast('마우스 잠금에 실패했어요. V키를 다시 눌러 보세요.');},150);}}catch(err){updateLockHint();toast('마우스 잠금 요청이 거부되었어요.');}}
function unlockPointer(){firing=false;mouseDragging=false;try{if(document.exitPointerLock)document.exitPointerLock();}catch(e){}updateLockHint();}
document.addEventListener('pointerlockchange',function(){if(!isPointerLocked()){firing=false;mouseDragging=false;}updateLockHint();});
document.addEventListener('pointerlockerror',function(){updateLockHint();toast('마우스 잠금에 실패했어요. V키를 다시 눌러 보세요.');});
function beep(fr,d){try{ac=ac||new(window.AudioContext||window.webkitAudioContext)();var o=ac.createOscillator(),g=ac.createGain();o.type='square';o.frequency.value=fr;g.gain.value=.03;o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+d);}catch(e){}}
function doJump(){if(state!=='play'||dead||!onGround)return;if(crouching){crouching=false;$('crouch-btn').classList.remove('active');}velY=7.2;onGround=false;beep(300,.04);}
function setCrouch(val){if(state!=='play'||dead)return;crouching=!!val;$('crouch-btn').classList.toggle('active',crouching);}
function spawn(){var x,z,k=0,ok;do{var a=rnd(0,6.283),dd=rnd(10,24);x=Math.sin(a)*dd;z=-Math.cos(a)*dd;ok=blocks.every(function(b){return Math.hypot(x-b.x,z-b.z)>b.r+1.2;});}while(!ok&&++k<12);var g=new T.Group(),mat=new T.MeshLambertMaterial({color:0xff4655});var body=new T.Mesh(new T.BoxGeometry(.7,1.1,.4),mat);body.position.y=.75;var head=new T.Mesh(new T.SphereGeometry(.22,12,10),new T.MeshLambertMaterial({color:0xffd2d6}));head.position.y=1.6;body.userData={e:g,head:false};head.userData={e:g,head:true};g.add(body,head);g.position.set(x,0,z);g.userData={hp:D.hp,life:rnd(6,9),dir:Math.random()<.5?1:-1,fire:rnd(1.2,2.4),parts:[body,head],mat:mat};scene.add(g);enemies.push(g);}
function kill(g){scene.remove(g);var i=enemies.indexOf(g);if(i>-1)enemies.splice(i,1);}
function flash(el,cls,ms){el.classList.add(cls);setTimeout(function(){el.classList.remove(cls);},ms);}
function broadcast(msg){Object.keys(conns).forEach(function(id){var c=conns[id];if(c&&c.open){try{c.send(msg);}catch(e){}}});}
function shoot(){if(state!=='play'||dead||cd>0||rl>0)return;if(ammo<=0){rl=1.2;return;}ammo--;cd=.27;pitch+=.012;gr=1;mz.visible=true;setTimeout(function(){mz.visible=false;},45);beep(180,.05);ray.setFromCamera({x:0,y:0},cam);var objs=covers.slice();enemies.forEach(function(g){objs.push(g.userData.parts[0],g.userData.parts[1]);});Object.keys(others).forEach(function(k){var o=others[k];if(o.g.visible&&!o.inv)objs.push(o.body,o.head);});var h=ray.intersectObjects(objs,false)[0];var as=null;if(!(h&&(h.object.userData.e||h.object.userData.rp))){as=assist();}if(as){h={object:as};}if(h&&h.object.userData.e){var g=h.object.userData.e,hd=h.object.userData.head;g.userData.hp-=hd?100:50;flash($('cross'),'hit',120);beep(hd?880:520,.06);g.userData.mat.emissive.setHex(0xffffff);setTimeout(function(){g.userData.mat.emissive.setHex(0);},70);if(g.userData.hp<=0){score+=hd?2:1;kill(g);}}if(h&&h.object.userData.rp){var targetId=h.object.userData.rp;var targetObj=others[targetId];if(targetObj&&targetObj.inv){toast('상대가 부활 무적 상태예요!');}else{var hd2=h.object.userData.head;flash($('cross'),'hit',120);beep(hd2?880:520,.06);var dmg=hd2?40:20;if(isHost){var tc=conns[targetId];if(tc&&tc.open)tc.send({t:'hit',from:peer.id,d:dmg});}else{broadcast({t:'hit',to:targetId,from:peer.id,d:dmg});}}}if(ammo===0)rl=1.2;}
function getSupportHeight(x,z,curFeetY){var support=0;blocks.forEach(function(b){if(Math.abs(x-b.x)<b.hw+.35&&Math.abs(z-b.z)<b.hd+.35){if(curFeetY>=b.h-.15&&b.h>support)support=b.h;}});return support;}
function push(p,rad,curFeetY){blocks.forEach(function(b){if(curFeetY>=b.h-.1)return;var cx=Math.max(b.x-b.hw,Math.min(b.x+b.hw,p.x)),cz=Math.max(b.z-b.hd,Math.min(b.z+b.hd,p.z)),dx=p.x-cx,dz=p.z-cz,d=Math.hypot(dx,dz);if(d>=rad)return;if(d>0){p.x+=dx/d*(rad-d);p.z+=dz/d*(rad-d);}else{var ox=b.hw-Math.abs(p.x-b.x),oz=b.hd-Math.abs(p.z-b.z);if(ox<oz)p.x+=(p.x>=b.x?1:-1)*(ox+rad);else p.z+=(p.z>=b.z?1:-1)*(oz+rad);}});}
function assist(){if(!touch||!D.as||!autoOn)return null;var fw=new T.Vector3(),best=null,ba=D.as*(mode==='mp'?.6:1);cam.getWorldDirection(fw);enemies.forEach(function(g){var P=g.userData.parts,hv=new T.Vector3(g.position.x,1.6,g.position.z).sub(cam.position),bv=new T.Vector3(g.position.x,1,g.position.z).sub(cam.position),ah=fw.angleTo(hv),ab=fw.angleTo(bv),isH=ah<.02,a=isH?ah:ab,dv=isH?hv:bv,dist=dv.length();if(a<ba){ray2.set(cam.position,dv.clone().normalize());ray2.far=dist;if(ray2.intersectObjects(covers,false).length===0){ba=a;best=P[isH?1:0];}}});if(mode==='mp'){Object.keys(others).forEach(function(k){var o=others[k];if(!o.g.visible||o.inv)return;var oy=o.g.position.y,cScale=o.crouch?0.65:1.0;var hv=new T.Vector3(o.g.position.x,oy+1.6*cScale,o.g.position.z).sub(cam.position),bv=new T.Vector3(o.g.position.x,oy+1.0*cScale,o.g.position.z).sub(cam.position),ah=fw.angleTo(hv),ab=fw.angleTo(bv),isH=ah<.02,a=isH?ah:ab,dv=isH?hv:bv,dist=dv.length();if(a<ba){ray2.set(cam.position,dv.clone().normalize());ray2.far=dist;if(ray2.intersectObjects(covers,false).length===0){ba=a;best=isH?o.head:o.body;}}});}return best;}
function update(dt){tl-=dt;if(cd>0)cd-=dt;if(invT>0){invT=Math.max(0,invT-dt);$('inv-badge').hidden=(invT<=0);if(invT>0)$('inv-badge').textContent='🛡️ 부활 무적 '+invT.toFixed(1)+'초';}if(rl>0){rl-=dt;if(rl<=0)ammo=20;}if(firing||(touch&&assist()))shoot();var keyCrouch=!!(keys.KeyC||keys.ControlLeft||keys.ControlRight);var isCrouchingNow=crouching||keyCrouch;f=Math.max(-1,Math.min(1,(keys.KeyW?1:0)-(keys.KeyS?1:0)+mv.y));s=Math.max(-1,Math.min(1,(keys.KeyD?1:0)-(keys.KeyA?1:0)+mv.x));var speedMult=isCrouchingNow?0.6:1.0;var v=5*speedMult*dt;cam.position.x=Math.max(-27,Math.min(27,cam.position.x+(-Math.sin(yaw)*f+Math.cos(yaw)*s)*v));cam.position.z=Math.max(-27,Math.min(27,cam.position.z+(-Math.cos(yaw)*f-Math.sin(yaw)*s)*v));push(cam.position,.45,feetY);velY-=19.5*dt;feetY+=velY*dt;var groundH=getSupportHeight(cam.position.x,cam.position.z,feetY);if(feetY<=groundH){feetY=groundH;velY=0;onGround=true;}else onGround=false;var targetEye=isCrouchingNow?1.05:1.6;eyeOffset+=(targetEye-eyeOffset)*Math.min(1,dt*14);pitch=Math.max(-1.2,Math.min(1.2,pitch));cam.rotation.set(pitch,yaw,0);sp-=dt;if(mode==='solo'&&sp<=0&&enemies.length<D.max){spawn();sp=1.2;}enemies.slice().forEach(function(g){var u=g.userData;u.life-=dt;if(u.life<=0){kill(g);return;}g.lookAt(cam.position.x,0,cam.position.z);g.translateX(u.dir*D.sp*dt);if(blocks.some(function(b){return Math.abs(g.position.x-b.x)<b.hw+.5&&Math.abs(g.position.z-b.z)<b.hd+.5;})){g.translateX(-u.dir*D.sp*dt);u.dir*=-1;}if(Math.abs(g.position.x)>26||Math.abs(g.position.z)>26||Math.random()<.004)u.dir*=-1;u.fire-=dt;if(u.fire<=0){u.fire=rnd(1.6,2.6)*D.fm;var o=new T.Vector3();u.parts[1].getWorldPosition(o);var dv=cam.position.clone().sub(o),dist=dv.length();ray2.set(o,dv.normalize());ray2.far=dist;if(ray2.intersectObjects(covers,false).length===0&&Math.random()<.7){hp-=D.dmg;beep(110,.12);var hu=$('hurt');hu.style.opacity=.8;setTimeout(function(){hu.style.opacity=0;},120);}}});if(mode==='mp'){mpTick(dt);}else{cam.position.y=feetY+eyeOffset;if(tl<=0||hp<=0)end();}}
function mkPlayer(id){var g=new T.Group(),mat=new T.MeshLambertMaterial({color:0x3b82f6,transparent:true,opacity:1});var body=new T.Mesh(new T.BoxGeometry(.7,1.1,.4),mat);body.position.y=.75;var headMat=new T.MeshLambertMaterial({color:0xffe3c2,transparent:true,opacity:1});var head=new T.Mesh(new T.SphereGeometry(.22,12,10),headMat);head.position.y=1.6;var gn=new T.Mesh(new T.BoxGeometry(.1,.1,.5),new T.MeshLambertMaterial({color:0x2b3038}));gn.position.set(.25,1,-.35);body.userData={rp:id,head:false};head.userData={rp:id,head:true};g.add(body,head,gn);scene.add(g);return{g:g,body:body,head:head,mat:mat,headMat:headMat,tx:0,tyPos:0,tz:0,ty:0,crouch:false,inv:false,lastSeen:performance.now()};}
function setTag(o){if(o.tag){o.g.remove(o.tag);if(o.tag.material.map)o.tag.material.map.dispose();o.tag.material.dispose();}var c=document.createElement('canvas');c.width=256;c.height=64;var x=c.getContext('2d');x.font='600 30px system-ui,sans-serif';x.textAlign='center';x.textBaseline='middle';x.lineWidth=6;x.strokeStyle='rgba(0,0,0,.7)';x.strokeText(o.name,128,32);x.fillStyle='#fff';x.fillText(o.name,128,32);var spr=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(c),transparent:true}));spr.scale.set(1.6,.4,1);spr.position.y=2.05;o.g.add(spr);o.tag=spr;}
function removePlayer(id){if(others[id]){scene.remove(others[id].g);delete others[id];}}
function respawn(withInv){var x,z,k=0;do{x=rnd(-24,24);z=rnd(-24,24);}while(blocks.some(function(b){return Math.abs(x-b.x)<b.hw+1&&Math.abs(z-b.z)<b.hd+1;})&&++k<20);feetY=0;velY=0;onGround=true;crouching=false;eyeOffset=1.6;$('crouch-btn').classList.remove('active');cam.position.set(x,1.6,z);hp=100;ammo=20;rl=0;dead=false;gun.visible=true;if(withInv){invT=2.0;$('inv-badge').hidden=false;$('inv-badge').textContent='🛡️ 부활 무적 2.0초';}else{invT=0;$('inv-badge').hidden=true;}}
function die(by){dead=true;deadT=3;invT=0;crouching=false;firing=false;gun.visible=false;$('crouch-btn').classList.remove('active');$('inv-badge').hidden=true;toast('쓰러졌어요! 3초 뒤 다시 나타나요');if(isHost){if(by===peer.id)score++;else if(conns[by]&&conns[by].open)conns[by].send({t:'kill',k:by,v:myName});}else broadcast({t:'kill',k:by,v:myName});}
function handleMsg(senderId,m){if(!m||typeof m!=='object')return;if(m.t==='pos'){var pid=m.id||senderId;if(peer&&pid===peer.id)return;var o=others[pid]||(others[pid]=mkPlayer(pid));o.tx=+m.x||0;o.tyPos=+m.h||0;o.tz=+m.z||0;o.ty=+m.y||0;o.g.visible=(m.a===1);o.crouch=(m.c===1);o.inv=(m.inv===1);o.score=+m.s||0;if(m.n&&o.name!==String(m.n).slice(0,10)){o.name=String(m.n).slice(0,10);setTag(o);}o.lastSeen=performance.now();if(isHost){Object.keys(conns).forEach(function(cid){if(cid!==senderId&&conns[cid]&&conns[cid].open)conns[cid].send(m);});}}else if(m.t==='hit'){if(isHost&&m.to&&m.to!==peer.id){if(conns[m.to]&&conns[m.to].open)conns[m.to].send(m);return;}if(mode!=='mp'||dead||invT>0)return;hp-=Math.max(0,Math.min(50,+m.d||0));beep(110,.12);var hu=$('hurt');hu.style.opacity=.8;setTimeout(function(){hu.style.opacity=0;},120);if(hp<=0)die(m.from);}else if(m.t==='kill'){if(isHost&&m.k&&m.k!==peer.id){if(conns[m.k]&&conns[m.k].open)conns[m.k].send(m);return;}if(mode==='mp'&&peer&&m.k===peer.id){score++;toast((m.v?String(m.v).slice(0,10):'상대')+'님을 쓰러뜨렸어요! (+1점)');}}else if(m.t==='vote'&&isHost&&mpPhase==='vote'){if(['arena','warehouse','city'].indexOf(m.map)>=0)mpVotes[senderId]=m.map;}else if(m.t==='lobby'&&!isHost){if(voteTimer){clearTimeout(voteTimer);voteTimer=null;}mpPhase='vote';mpVotes={};voteEndsAt=Date.now()+10000;if(m.map&&m.map!==curMap){buildMap(m.map);selMap=m.map;}tl=0;showMPVote();}else if(m.t==='roundstart'&&!isHost){startMPRound(m.map);}else if(m.t==='tl'){if(!isHost){if(typeof m.v==='number')tl=m.v;if(m.map&&m.map!==curMap){buildMap(m.map);respawn(false);}}}else if(m.t==='leave'){removePlayer(m.id||senderId);if(isHost)broadcast({t:'leave',id:m.id||senderId});toast('플레이어 1명이 나갔어요');}}
function bindConn(c){conns[c.peer]=c;c.on('data',function(d){handleMsg(c.peer,d);});c.on('close',function(){delete conns[c.peer];removePlayer(c.peer);if(isHost)broadcast({t:'leave',id:c.peer});toast('연결이 종료되었어요');});}
function genCode(){var chars='ABCDEFGHJKLMNPQRSTUVWXYZ23456789',s='';for(var i=0;i<5;i++)s+=chars[Math.floor(Math.random()*chars.length)];return s;}
function enterMPGame(code){mpPhase='playing';mpVotes={};voteEndsAt=0;if(voteTimer){clearTimeout(voteTimer);voteTimer=null;}roomCode=code;myName=curName();saveName();if(isHost)buildMap(selMap);enemies.slice().forEach(kill);mode='mp';score=0;hp=100;tl=180;ammo=20;rl=0;cd=0;dead=false;yaw=0;pitch=0;respawn(false);$('ov').hidden=true;$('quit').hidden=false;$('room-code-txt').textContent=roomCode;$('room-badge').hidden=false;state='play';beep(440,.08);updateLockHint();}
function createRoom(){if(typeof Peer==='undefined'){$('mp-status').textContent='통신 라이브러리 로드 실패. 인터넷 연결을 확인해 주세요.';return;}cleanupPeer();isHost=true;var code=genCode();var hb=$('host-btn');hb.disabled=true;$('mp-status').textContent='방 생성 중…';peer=new Peer('shoot-arena-'+code);peer.on('open',function() {hb.disabled=false;$('mp-status').textContent='';enterMPGame(code);toast('방 코드 ['+code+'] 생성! 친구에게 알려주세요');});peer.on('connection',function(c){bindConn(c);c.on('open',function(){toast('친구가 입장했어요!');});});peer.on('error',function(err){hb.disabled=false;$('mp-status').textContent='방 생성 오류 ('+err.type+'). 다시 시도해 주세요.';});}
function joinRoom(){var raw=$('join-code').value.trim().toUpperCase().replace(/[^A-Z0-9]/g,'');if(raw.length<4){$('mp-status').textContent='방 코드를 정확히 입력해 주세요.';return;}if(typeof Peer==='undefined'){$('mp-status').textContent='통신 라이브러리 로드 실패. 인터넷 연결을 확인해 주세요.';return;}cleanupPeer();isHost=false;var jb=$('join-btn');jb.disabled=true;$('mp-status').textContent='방 ['+raw+']에 연결 중…';peer=new Peer();peer.on('open',function(){var c=peer.connect('shoot-arena-'+raw,{reliable:false});var timeout=setTimeout(function(){if(!c.open){jb.disabled=false;$('mp-status').textContent='방을 찾을 수 없거나 응답이 없어요. 코드를 확인해 주세요.';cleanupPeer();}},7000);c.on('open',function(){clearTimeout(timeout);jb.disabled=false;$('mp-status').textContent='';bindConn(c);enterMPGame(raw);toast('방 ['+raw+'] 입장 완료!');});c.on('error',function(){clearTimeout(timeout);jb.disabled=false;$('mp-status').textContent='방 연결에 실패했어요.';});});peer.on('error',function(err){jb.disabled=false;$('mp-status').textContent='연결 오류 ('+err.type+'). 방 코드를 확인해 주세요.';});}
function cleanupPeer(){if(voteTimer){clearTimeout(voteTimer);voteTimer=null;}mpPhase='playing';mpVotes={};voteEndsAt=0;if(peer){try{broadcast({t:'leave',id:peer.id});peer.destroy();}catch(e){}}peer=null;conns={};isHost=false;roomCode='';Object.keys(others).forEach(function(k){scene.remove(others[k].g);});others={};}
function fmtT(t){t=Math.max(0,Math.ceil(t));return Math.floor(t/60)+':'+('0'+(t%60)).slice(-2);}
function mapLabel(id){return id==='arena'?'야외':id==='city'?'도시 골목':'창고';}
function showMPVote(){
  mpPhase='vote';state='lobby';firing=false;dead=false;gun.visible=true;
  var list=[{n:myName,s:score,me:true}];
  Object.keys(others).forEach(function(k){list.push({n:others[k].name||'플레이어',s:others[k].score||0});});
  list.sort(function(a,b){return b.s-a.s;});
  var rank=1+list.filter(function(x){return x.s>score;}).length;
  var tied=list.some(function(x){return x.s===score&&!x.me;});
  var html='<b>'+(rank===1?(tied?'공동 1위':'🏆 1위'):rank+'위')+'</b><br>'+list.map(function(x,j){return (x.me?'<b>':'')+(j+1)+'. '+esc(x.n)+(x.me?' (나)':'')+' - '+x.s+'점'+(x.me?'</b>':'');}).join('<br>');
  $('quit').hidden=false;$('room-badge').hidden=false;$('inv-badge').hidden=true;$('lock-hint').hidden=true;
  $('ot').textContent='대전 종료 · 다음 맵 투표';
  $('op').innerHTML=html+'<br><br>다음 맵을 선택하세요. 10초 후 자동으로 시작합니다.';
  $('go').textContent='10초 뒤 자동 시작';$('go').disabled=true;$('ov').hidden=false;
  updateLockHint();
}
function startMPRound(map){
  if(['arena','warehouse','city'].indexOf(map)<0)map='warehouse';
  if(voteTimer){clearTimeout(voteTimer);voteTimer=null;}
  mpPhase='playing';voteEndsAt=0;mpVotes={};
  buildMap(map);selMap=map;
  Array.prototype.forEach.call(document.querySelectorAll('#mapseg button'),function(b){b.setAttribute('aria-pressed',b.dataset.m===map?'true':'false');});
  enemies.slice().forEach(kill);
  score=0;hp=100;tl=180;ammo=20;rl=0;cd=0;dead=false;deadT=0;invT=0;
  feetY=0;velY=0;onGround=true;crouching=false;eyeOffset=1.6;yaw=0;pitch=0;gun.visible=true;
  cam.position.set(0,1.6,0);$('crouch-btn').classList.remove('active');$('inv-badge').hidden=true;
  Object.keys(others).forEach(function(k){others[k].score=0;});
  $('go').disabled=false;$('quit').hidden=false;$('room-badge').hidden=false;$('ov').hidden=true;
  state='play';updateLockHint();
}
function finishVote(){
  if(!isHost||mpPhase!=='vote')return;
  var players=[peer.id].concat(Object.keys(conns).filter(function(id){return conns[id]&&conns[id].open;}));
  var counts={};
  players.forEach(function(id){var choice=mpVotes[id]||curMap;counts[choice]=(counts[choice]||0)+1;});
  var max=0,winners=[];
  Object.keys(counts).forEach(function(id){if(counts[id]>max){max=counts[id];winners=[id];}else if(counts[id]===max)winners.push(id);});
  var chosen=winners.indexOf(mpVotes[peer.id])>=0?mpVotes[peer.id]:(winners.indexOf(curMap)>=0?curMap:winners[0]||'warehouse');
  broadcast({t:'roundstart',map:chosen});
  startMPRound(chosen);
}
function endMP(){
  if(!isHost||mpPhase!=='playing')return;
  showMPVote();
  mpVotes={};mpVotes[peer.id]=selMap;
  voteEndsAt=Date.now()+10000;
  broadcast({t:'lobby',seconds:10,map:curMap});
  if(voteTimer)clearTimeout(voteTimer);
  voteTimer=setTimeout(finishVote,10000);
}
function mpTick(dt){if(tl<=0){if(isHost)endMP();return;}if(isHost&&Object.keys(conns).length>0){mpTick._ts=(mpTick._ts||0)-dt;if(mpTick._ts<=0){mpTick._ts=1;broadcast({t:'tl',v:+tl.toFixed(1),map:curMap});}}if(dead){deadT-=dt;if(deadT<=0){respawn(true);toast('부활했어요! 2초간 무적 상태입니다');}}cam.position.y=dead?0.5:(feetY+eyeOffset);var isCrouchNow=crouching||!!(keys.KeyC||keys.ControlLeft||keys.ControlRight);pt-=dt;if(pt<=0&&peer&&peer.id){pt=.05;broadcast({t:'pos',id:peer.id,x:+cam.position.x.toFixed(2),h:+feetY.toFixed(2),z:+cam.position.z.toFixed(2),y:+yaw.toFixed(2),a:dead?0:1,c:isCrouchNow?1:0,inv:invT>0?1:0,s:score,n:myName});}var now=performance.now();var blink=(Math.floor(now/100)%2===0)?0.35:0.85;Object.keys(others).forEach(function(k){var o=others[k];if(now-o.lastSeen>10000){removePlayer(k);return;}var f=Math.min(1,dt*14);o.g.position.x+=(o.tx-o.g.position.x)*f;o.g.position.y+=(o.tyPos-o.g.position.y)*f;o.g.position.z+=(o.tz-o.g.position.z)*f;o.g.rotation.y=o.ty;var targetScaleY=o.crouch?0.65:1.0;o.g.scale.y+=(targetScaleY-o.g.scale.y)*Math.min(1,dt*14);if(o.inv){o.mat.opacity=blink;o.headMat.opacity=blink;o.mat.emissive.setHex(0x3b82f6);}else{o.mat.opacity=1;o.headMat.opacity=1;o.mat.emissive.setHex(0x000000);}});}
function leaveMP(){cleanupPeer();buildMap(selMap);mode='solo';state='idle';firing=false;dead=false;invT=0;feetY=0;velY=0;onGround=true;crouching=false;eyeOffset=1.6;$('crouch-btn').classList.remove('active');$('lock-hint').hidden=true;gun.visible=true;cam.position.set(0,1.6,0);$('quit').hidden=true;$('room-badge').hidden=true;$('inv-badge').hidden=true;$('ot').textContent='사격 아레나';$('op').textContent='다시 시작하려면 아래 버튼을 눌러 주세요.';$('go').textContent='혼자 하기';$('ov').hidden=false;unlockPointer();}
function end(){state='over';firing=false;$('lock-hint').hidden=true;unlockPointer();$('ot').textContent=hp<=0?'쓰러졌어요':'시간 종료';$('op').innerHTML='점수 <b>'+score+'</b>점<br>머리를 노리면 점수가 두 배예요.';$('go').textContent='다시 하기';$('ov').hidden=false;}
function start(){$('go').disabled=false;cleanupPeer();buildMap(selMap);mode='solo';dead=false;invT=0;feetY=0;velY=0;onGround=true;crouching=false;eyeOffset=1.6;$('crouch-btn').classList.remove('active');$('quit').hidden=true;$('room-badge').hidden=true;$('inv-badge').hidden=true;gun.visible=true;enemies.slice().forEach(kill);score=0;hp=100;tl=60;ammo=20;rl=0;cd=0;sp=0;yaw=0;pitch=0;cam.position.set(0,1.6,0);$('ov').hidden=true;state='play';beep(440,.08);updateLockHint();}
$('go').addEventListener('click',start);$('host-btn').addEventListener('click',createRoom);$('join-btn').addEventListener('click',joinRoom);$('join-code').addEventListener('keydown',function(e){if(e.key==='Enter')joinRoom();});$('quit').addEventListener('click',leaveMP);
$('room-badge').addEventListener('click',function(){if(!roomCode)return;if(navigator.clipboard&&navigator.clipboard.writeText){navigator.clipboard.writeText(roomCode).then(function(){toast('방 코드 ['+roomCode+'] 복사됨!');});}else toast('방 코드: '+roomCode);});
var mb=document.querySelectorAll('#mapseg button');Array.prototype.forEach.call(mb,function(b){b.addEventListener('click',function(){selMap=b.dataset.m;buildMap(selMap);Array.prototype.forEach.call(mb,function(x){x.setAttribute('aria-pressed',x===b?'true':'false');});if(mode==='mp'&&mpPhase==='vote'){if(isHost)mpVotes[peer.id]=selMap;else broadcast({t:'vote',map:selMap});$('mp-status').textContent='선택한 맵: '+mapLabel(selMap)+' · 10초 후 자동 시작';}});});
var sb=document.querySelectorAll('#seg button');Array.prototype.forEach.call(sb,function(b){b.addEventListener('click',function(){D=LV[b.dataset.d];Array.prototype.forEach.call(sb,function(x){x.setAttribute('aria-pressed',x===b?'true':'false');});});});
var lk={};var mouseDragging=false;var lastMouseX=0,lastMouseY=0;
cv.addEventListener('pointerdown',function(e){if(state!=='play')return;if(e.pointerType==='mouse'){if(e.button===0)firing=true;if(!isPointerLocked()){mouseDragging=true;lastMouseX=e.clientX;lastMouseY=e.clientY;}return;}lk[e.pointerId]=[e.clientX,e.clientY];cv.setPointerCapture(e.pointerId);});
cv.addEventListener('pointermove',function(e){if(state!=='play')return;if(e.pointerType!=='mouse'){var p=lk[e.pointerId];if(!p)return;yaw-=(e.clientX-p[0])*.008;pitch-=(e.clientY-p[1])*.008;p[0]=e.clientX;p[1]=e.clientY;return;}if(mouseDragging&&!isPointerLocked()){yaw-=(e.clientX-lastMouseX)*.004;pitch-=(e.clientY-lastMouseY)*.004;lastMouseX=e.clientX;lastMouseY=e.clientY;}});
function lend(e){delete lk[e.pointerId];if(e.pointerType==='mouse'){if(e.button===0)firing=false;mouseDragging=false;}}cv.addEventListener('pointerup',lend);cv.addEventListener('pointercancel',lend);
document.addEventListener('mousemove',function(e){if(state!=='play')return;if(isPointerLocked()){yaw-=e.movementX*.0022;pitch-=e.movementY*.0022;}});
document.addEventListener('mousedown',function(e){if(state!=='play'||e.button!==0)return;firing=true;});document.addEventListener('mouseup',function(e){if(e.button===0){firing=false;mouseDragging=false;}});
document.addEventListener('keydown',function(e){if(e.target&&e.target.tagName==='INPUT')return;keys[e.code]=true;if(e.code==='KeyV'){e.preventDefault();if(e.repeat)return;if(state==='play'){if(isPointerLocked())unlockPointer();else tryPointerLock();}return;}if(e.code==='KeyR'&&rl<=0&&ammo<20)rl=1.2;if(e.code==='Space'){if(state==='play'){e.preventDefault();doJump();}}if(e.code==='KeyC'||e.code==='ControlLeft'||e.code==='ControlRight'){if(state==='play')setCrouch(true);}});
document.addEventListener('keyup',function(e){keys[e.code]=false;if(e.code==='KeyC'||e.code==='ControlLeft'||e.code==='ControlRight')setCrouch(false);});
var jb=$('jump-btn');jb.addEventListener('pointerdown',function(e){e.preventDefault();doJump();});var cb=$('crouch-btn');cb.addEventListener('pointerdown',function(e){e.preventDefault();setCrouch(!crouching);});
var autoBtn=$('auto-btn');autoBtn.addEventListener('pointerdown',function(e){e.preventDefault();autoOn=!autoOn;autoBtn.textContent=autoOn?'오토 ON':'오토 OFF';autoBtn.classList.toggle('off',!autoOn);toast(autoOn?'오토 조준·발사 켜짐':'오토 꺼짐 · 직접 조준하세요');});
var fb=$('fire');var fp=null;fb.addEventListener('pointerdown',function(e){firing=true;fp=[e.clientX,e.clientY];fb.setPointerCapture(e.pointerId);});fb.addEventListener('pointermove',function(e){if(!fp||state!=='play')return;yaw-=(e.clientX-fp[0])*.008;pitch-=(e.clientY-fp[1])*.008;fp=[e.clientX,e.clientY];});['pointerup','pointercancel'].forEach(function(n){fb.addEventListener(n,function(){firing=false;fp=null;});});
var st=$('stick'),kn=$('knob'),sid=null;function sup(e){var r=st.getBoundingClientRect(),Rr=r.width/2,dx=e.clientX-(r.left+Rr),dy=e.clientY-(r.top+Rr),m=Math.hypot(dx,dy);if(m>Rr){dx*=Rr/m;dy*=Rr/m;}mv.x=dx/Rr;mv.y=-dy/Rr;kn.style.transform='translate('+dx+'px,'+dy+'px)';}st.addEventListener('pointerdown',function(e){sid=e.pointerId;st.setPointerCapture(sid);sup(e);});st.addEventListener('pointermove',function(e){if(e.pointerId===sid)sup(e);});function sen(e){if(e.pointerId===sid){sid=null;mv.x=mv.y=0;kn.style.transform='translate(0,0)';}}st.addEventListener('pointerup',sen);st.addEventListener('pointercancel',sen);
function resize(){var w=window.innerWidth,h=window.innerHeight;R.setSize(w,h,false);cam.aspect=w/h;cam.updateProjectionMatrix();gun.position.x=Math.min(.2,.767*.5*cam.aspect*.55);}window.addEventListener('resize',resize);resize();
var last=performance.now();function loop(now){var dt=Math.min(.05,(now-last)/1000);last=now;if(state==='play')update(dt);if(mpPhase==='vote'&&voteEndsAt){var remain=Math.max(0,Math.ceil((voteEndsAt-Date.now())/1000));$('mp-status').textContent='다음 대전 자동 시작까지 '+remain+'초 · 맵을 선택하세요';}$('sc').textContent='점수 '+score;var pCount=Object.keys(others).length+1;$('tm').textContent=mode==='mp'?(pCount+'명 · '+fmtT(tl)):Math.max(0,Math.ceil(tl));$('hp').textContent='HP '+Math.max(0,hp);$('ammo').textContent=dead?'쓰러짐 · 곧 다시 나타나요':(rl>0?'장전 중':ammo+' / 20');gr=Math.max(0,gr-dt*9);var mvg=Math.abs(mv.x)+Math.abs(mv.y)+((keys.KeyW||keys.KeyS||keys.KeyA||keys.KeyD)?1:0);gun.position.z=-.5+gr*.06;gun.rotation.x=gr*.06;gun.position.y=-.22+(mvg>0&&onGround&&state==='play'?Math.sin(now/110)*.008:0);R.render(scene,cam);requestAnimationFrame(loop);}requestAnimationFrame(loop);
})();
</script>
</body>

</html>
