
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Gogo the Carrot</title>
<meta name="claude:search" content="An interactive 3D carrot toy with a face. Poke, tickle, drag, throw, bite, water and dress up the carrot while its expression changes. Spin in circles to make it dizzy or drop it for bandages; playful virtual pet with sounds.">
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@600;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#bfe6d8;--ink:#17382f;--card:#fffdf4;color-scheme:light;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#16302b;--ink:#eafff5;--card:#23453d;color-scheme:dark}}
:root[data-theme=dark]{--bg:#16302b;--ink:#eafff5;--card:#23453d;color-scheme:dark}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--ink);font:600 16px 'Baloo 2',system-ui,sans-serif;display:flex;flex-direction:column;overflow:hidden;user-select:none;-webkit-user-select:none}
header{text-align:center;padding:8px}
h1{margin:0;font-size:28px;font-weight:800}
#say{margin:0 auto;background:var(--card);border-radius:20px;padding:6px 16px;display:inline-block}
#stage{flex:1;min-height:0;touch-action:none;cursor:grab}
canvas{display:block}
nav{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;padding:10px;max-width:520px;width:100%;margin:auto;box-sizing:border-box}
button{font:inherit;color:var(--ink);background:var(--card);border:2px solid var(--ink);border-radius:14px;padding:6px 2px;box-shadow:0 3px 0 var(--ink)}
button:active{transform:translateY(3px);box-shadow:none}
button:focus-visible{outline:3px solid #f5761a}

body{background:radial-gradient(130% 45% at 50% 103%,#6fbf5a 60%,transparent 61%),linear-gradient(#8fd3ff,#e6f8ff 75%,#c4ecaa)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]) body{background:radial-gradient(130% 45% at 50% 103%,#1f4d35 60%,transparent 61%),linear-gradient(#10163a,#35406e)}}
:root[data-theme=dark] body{background:radial-gradient(130% 45% at 50% 103%,#1f4d35 60%,transparent 61%),linear-gradient(#10163a,#35406e)}
h1{font-size:38px;line-height:1.1;color:#ff7a1a;text-shadow:0 3px 0 #17382f}
#say{position:relative;margin-top:6px;box-shadow:0 4px 14px #0003}
#say::after{content:"";position:absolute;left:50%;bottom:-7px;margin-left:-7px;border:7px solid transparent;border-bottom:0;border-top-color:var(--card)}
nav{gap:8px;margin-bottom:8px;padding:12px;background:color-mix(in srgb,var(--card) 70%,transparent);border-radius:26px;width:calc(100% - 16px)}
button{border:0;border-radius:18px;font-size:13px;line-height:1.2;box-shadow:0 4px 0 #0003;background:var(--card);padding:6px 0}
button i{display:block;font-style:normal;font-size:24px}
button[data-a=reset]{background:#ff7a1a;color:#fff;font-size:15px}

button{transition:transform .1s;background:linear-gradient(#fffdf4,var(--tint,#ffe3bd));color:#17382f}
button[data-a=water],button[data-a=spin]{--tint:#bfe6ff}button[data-a=dance],button[data-a=love],button[data-a=party]{--tint:#ffc8df}
button[data-a=sleep],button[data-a=boo],button[data-a=glass]{--tint:#dcd0ff}button[data-a=heal],button[data-a=size]{--tint:#cdf2bd}
button[data-a=reset]{background:linear-gradient(#ff9a3d,#f26a0a);color:#fff}
button.on{--tint:#ffd426;outline:3px solid #ff7a1a}
#say{font-size:17px;border:2px solid #17382f}
#stage.disco{animation:disco 1.6s linear infinite;background:radial-gradient(circle at 50% 50%,#ff5fa255,transparent 60%)}
@keyframes disco{to{filter:hue-rotate(360deg)}}
@media(prefers-reduced-motion:reduce){#stage.disco{animation:none}}

body,:root[data-theme] body{background:radial-gradient(130% 45% at 50% 103%,#a8dc8f 60%,transparent 61%),linear-gradient(#ffc4dd,#fff0f6 75%,#ffe0ec)}
:root[data-theme=dark] body{background:radial-gradient(130% 45% at 50% 103%,#3b5c46 60%,transparent 61%),linear-gradient(#3a1638,#7a3560)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]) body{background:radial-gradient(130% 45% at 50% 103%,#3b5c46 60%,transparent 61%),linear-gradient(#3a1638,#7a3560)}}
h1{color:#ff5c9a;text-shadow:0 3px 0 #fff}
#say{border-color:#ff5c9a}
button[data-a=reset]{background:linear-gradient(#ff85b3,#ff4f8f)}
</style>
</head>
<body>
<header><h1>Gogo the Carrot</h1><p id="say">Hi cutie! Gogo is all yours 💕</p></header>
<div id="stage" aria-label="3D carrot"></div>
<nav>
<button data-a="water"><i>💧</i>Water</button><button data-a="bite"><i>😬</i>Bite</button><button data-a="dance"><i>💃</i>Dance</button><button data-a="sleep"><i>😴</i>Sleep</button>
<button data-a="glass"><i>🕶️</i>Shades</button><button data-a="spin"><i>🌀</i>Spin</button><button data-a="size"><i>🎈</i>Size</button><button data-a="love"><i>💖</i>Love</button><button data-a="boo"><i>👻</i>Boo!</button><button data-a="party"><i>🥳</i>Party</button><button data-a="heal"><i>🩹</i>Heal</button><button data-a="reset" style="grid-column:span 4">✨ Reset</button>
</nav>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const box=document.getElementById('stage'),sayEl=document.getElementById('say');
const scene=new THREE.Scene(),cam=new THREE.PerspectiveCamera(40,1,.1,100);
const R=new THREE.WebGLRenderer({antialias:true,alpha:true});
R.setPixelRatio(Math.min(devicePixelRatio,2));box.appendChild(R.domElement);
function fit(){const w=box.clientWidth,h=box.clientHeight;R.setSize(w,h);cam.aspect=w/h;cam.position.z=Math.max(9,6/cam.aspect);cam.updateProjectionMatrix()}
new ResizeObserver(fit).observe(box);
scene.add(new THREE.HemisphereLight(0xffffff,0x6a7f55,.7));
const rim=new THREE.DirectionalLight(0xfff0c0,.6);rim.position.set(-4,2,-2);scene.add(rim);
const sun=new THREE.DirectionalLight(0xffffff,.55);sun.position.set(3,4,5);scene.add(sun);
const M=c=>new THREE.MeshStandardMaterial({color:c,roughness:.38});
const orange=M(0xf5761a),dark=M(0x20150f),white=M(0xffffff),green=M(0x3f9b3a),pink=M(0xff7d8a),blue=M(0x49b6ff);
const toy=new THREE.Group(),face=new THREE.Group();scene.add(toy);toy.add(face);
function add(geo,mat,x,y,z,p){const m=new THREE.Mesh(geo,mat);m.position.set(x,y,z);(p||toy).add(m);return m}
const ball=r=>new THREE.SphereGeometry(r,20,16);
const prof=[[-2.35,0],[-2.22,.13],[-1.7,.32],[-1,.56],[-.2,.79],[.5,.93],[1,.92],[1.35,.76],[1.52,.45],[1.58,0]];
const body=add(new THREE.BufferGeometry(),orange,0,0,0);
const cap=add(new THREE.CircleGeometry(1,32),M(0xffb35c),0,0,0);cap.rotation.x=Math.PI/2;
const creases=[[-.55,.72,.35],[-.95,.57,2.1],[-1.35,.43,.8],[-1.75,.3,1.9],[-.15,.8,2.6]].map(([y,rad,a])=>{const c=add(new THREE.TorusGeometry(rad,.022,8,24,.75),M(0xc9560c),0,y,0);c.rotation.set(Math.PI/2,0,a);return c});
let bites=0;
orange.vertexColors=true;
function shape(){
 let pts=prof;cap.visible=bites>0;
 if(bites){const y=[-1.5,-1,-.55][bites-1];let i=prof.findIndex(p=>p[0]>y),a=prof[i-1],b=prof[i];
  const r=a[1]+(b[1]-a[1])*(y-a[0])/(b[0]-a[0]);pts=[[y,r],...prof.slice(i)];cap.position.y=y;cap.scale.set(r,r,1)}
 body.geometry.dispose();
 const g=new THREE.LatheGeometry(new THREE.SplineCurve(pts.map(p=>new THREE.Vector2(p[1],p[0]))).getPoints(110).map(q=>new THREE.Vector2(Math.max(0,q.x),q.y)),64),P=g.attributes.position,C=[];
 for(let i=0;i<P.count;i++){const t=Math.min(1,.8+(P.getY(i)+2.3)*.08);C.push(1,t,t)}
 g.setAttribute('color',new THREE.Float32BufferAttribute(C,3));
 creases.forEach(c=>c.visible=false);body.scale.set(1.12,1,1.12);if(bites)cap.scale.multiplyScalar(1.12);body.geometry=g;
}
shape();
const leaves=new THREE.Group();leaves.position.y=1.45;toy.add(leaves);
const leaf=[green,M(0x5cbc45),M(0x2f7d38)];
[-.8,-.4,0,.4,.8].forEach((a,i)=>{const g=new THREE.Group();g.rotation.z=a;g.rotation.x=i%2?-.25:.1;leaves.add(g);const h=1.3-Math.abs(a)*.4,
 pts=Array.from({length:21},(_,j)=>new THREE.Vector2(Math.sin(Math.PI*Math.pow(j/20,.8))*.24+.02*(1-j/20),j/20*h));
 add(new THREE.LatheGeometry(pts,20),leaf[i%2],0,0,0,g).scale.z=.35});
const shade=new THREE.Mesh(new THREE.CircleGeometry(1.3,40),new THREE.MeshBasicMaterial({color:0x0a2010,transparent:true,opacity:.25,depthWrite:false}));
shade.scale.y=.2;shade.position.set(0,-3.15,0);scene.add(shade);
const eyes=[-1,1].map(s=>{const g=new THREE.Group();g.position.set(s*.33,.65,.9);face.add(g);
 add(ball(.23),white,0,0,0,g).scale.z=.6;const p=add(ball(.11),dark,0,0,.13,g);add(ball(.035),white,.03,.04,.1,p);return{g,p}});
eyes.forEach(o=>{o.g.scale.x=1.12;add(ball(.02),white,-.04,-.04,.1,o.p)});
[-1,1].forEach(s=>[0,1].forEach(i=>{0}));
const bowM=M(0xff4f8f),bow=new THREE.Group();bow.position.set(.62,1.42,.66);bow.rotation.z=-.3;toy.add(bow);
[-1,1].forEach(d=>{const c=add(new THREE.ConeGeometry(.22,.4,20),bowM,d*.22,0,0,bow);c.rotation.z=d*Math.PI/2;c.scale.z=.5});add(ball(.11),bowM,0,0,.03,bow);
const brows=[-1,1].map(s=>add(new THREE.BoxGeometry(.34,.07,.08),dark,s*.33,1,.99,face));
[-1,1].forEach(s=>add(ball(.11),pink,s*.6,.28,.69,face).scale.z=.3);
const mouth=add(new THREE.BufferGeometry(),dark,0,0,0,face),open=add(ball(.2),dark,0,.1,.82,face);
const glass=new THREE.Group();face.add(glass);
[-.33,.33].forEach(x=>add(new THREE.BoxGeometry(.52,.34,.08),dark,x,.65,1.12,glass));
add(new THREE.BoxGeometry(.2,.07,.06),dark,0,.72,1.12,glass);glass.visible=false;
const tears=[-1,1].map(s=>add(ball(.08),blue,s*.45,.4,.92,face));
/* mood: [mouth curve, open size, eye height, brow tilt, brow lift, line] */
const moods={idle:[.14,0,1,0,0,'Play with me, cutie? 🥺'],happy:[.28,0,1,-.15,.05,'Yay, that was fun!'],
laugh:[0,1,.2,-.2,.08,'Hahaha! Stop tickling!'],wow:[0,.8,1.3,0,.14,'Whoa!'],
angry:[-.2,0,.75,.5,-.05,'Stop it! Quit poking me!'],sad:[-.25,0,.85,-.4,0,'Ouch! You ate a piece of me…'],
dizzy:[0,.45,1,-.3,.05,'Everything is spinning…'],sleep:[.08,0,.08,0,-.03,'Zzz… zzz…'],
cool:[.2,0,1,.1,.05,'Looking cool, right?'],drink:[.3,.25,.2,-.1,.05,'Ahh, cold water!'],squish:[-.08,0,.15,.3,0,'I’m getting squished!']};
Object.assign(moods,{scared:[-.15,.7,1.35,-.45,.14,'Put me down! It’s too high!'],hurt:[-.28,0,.35,-.45,0,'Owww! That really hurt…'],love:[.32,0,.45,-.2,.08,'I love you sooo much! 💖']});
const aid=new THREE.Group();toy.add(aid);aid.visible=false;
const tan=M(0xf1c99a);
[[-.25,.82,.7],[-.25,.82,-.7],[1.2,.93,.5]].forEach(([y,z,a],i)=>{const g=new THREE.Group();g.position.set(i>1?.35:0,y,i>1?.88:z);g.rotation.z=a;aid.add(g);add(new THREE.BoxGeometry(.6,.17,.07),tan,0,0,0,g);add(new THREE.BoxGeometry(.18,.19,.09),white,0,0,0,g)});
const hat=add(new THREE.ConeGeometry(.45,1,24),M(0x8b5cf6),0,2.3,.3);hat.visible=false;
const stars=Array.from({length:4},()=>add(new THREE.OctahedronGeometry(.16),M(0xffd426),0,0,0));
const hearts=Array.from({length:8},()=>{const h=new THREE.Group();scene.add(h);add(ball(.11),pink,-.08,0,0,h);add(ball(.11),pink,.08,0,0,h);add(new THREE.ConeGeometry(.17,.22,16),pink,0,-.12,0,h).rotation.x=Math.PI;h.visible=false;return h});
let fall=null,ac;
const bits=Array.from({length:40},(_,i)=>{const b=add(new THREE.PlaneGeometry(.13,.2),new THREE.MeshBasicMaterial({color:[0xff4d6d,0xffd426,0x49b6ff,0x8b5cf6][i%4],side:2}),0,0,0,scene);b.visible=false;return b});
function beep(f,to,d=.2){try{ac=ac||new AudioContext();ac.resume();const o=ac.createOscillator(),g=ac.createGain(),t=ac.currentTime;o.frequency.setValueAtTime(f,t);o.frequency.exponentialRampToValueAtTime(to,t+d);g.gain.setValueAtTime(.12,t);g.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(g).connect(ac.destination);o.start();o.stop(t+d)}catch(e){}}
const sounds={happy:[400,800],laugh:[700,1100],wow:[300,700],angry:[200,90],sad:[400,150],dizzy:[600,200,.8],scared:[500,1200,.5],hurt:[250,60,.4],love:[600,900,.5]};
face.position.z=.11;aid.scale.set(1.1,1,1.1);bow.scale.setScalar(.85);bow.position.z=.74;
eyes.forEach(o=>{o.p.scale.setScalar(1.35)});
let song,nextHeart=1;
const danceBtn=document.querySelector('[data-a=dance]');
function stopSong(){if(song){song.disconnect();song=null}box.classList.remove('disco');danceBtn.classList.remove('on')}
function playSong(){stopSong();box.classList.add('disco');danceBtn.classList.add('on');dance=T+8;
 try{ac=ac||new AudioContext();ac.resume();song=ac.createGain();song.gain.value=.8;song.connect(ac.destination);
 const note=(m,at,d,type,vol)=>{const o=ac.createOscillator(),g=ac.createGain(),t=ac.currentTime+at;o.type=type;o.frequency.value=440*Math.pow(2,(m-69)/12);g.gain.setValueAtTime(vol,t);g.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(g).connect(song);o.start(t);o.stop(t+d)};
 const tune=[72,76,79,76,81,79,76,0,74,77,81,77,79,76,72,0],bass=[48,53,55,48];
 for(let i=0;i<32;i++){const t=i*.25;if(tune[i%16])note(tune[i%16],t,.22,'triangle',.16);
  if(i%2===0){note(bass[Math.floor(i/4)%4],t,.3,'sine',.25);note(30,t,.1,'sine',.35)}else note(108,t,.03,'square',.03)}}catch(e){}}
let mood='idle',until=0,T=0;
function feel(m,sec=1.8){
 if(m!==mood&&sounds[m])beep(...sounds[m]);
 if(m!==mood&&navigator.vibrate&&(m==='hurt'||m==='angry'||m==='scared'))navigator.vibrate(80);
 mood=m;until=sec?T+sec:Infinity;const c=moods[m];sayEl.textContent=c[5];
 mouth.geometry.dispose();
 const curve=new THREE.QuadraticBezierCurve3(new THREE.Vector3(-.3,.14,.89),new THREE.Vector3(0,.14-c[0]*1.2,1.04),new THREE.Vector3(.3,.14,.89));
 mouth.geometry=new THREE.TubeGeometry(curve,20,.035,8);mouth.visible=!c[1];open.visible=!!c[1];open.scale.set(c[1]*1.2,c[1],.45);
 brows.forEach((b,i)=>{b.visible=Math.abs(c[3])>.25;b.rotation.z=(i?1:-1)*c[3];b.position.y=1+c[4]});
}
const drops=Array.from({length:14},()=>{const d=add(ball(.07),blue,0,0,0,scene);d.visible=false;return d});
let spin=0,dance=0,squash=0,big=1,vel={x:0,y:0},drag=null,pokes=[],look={x:0,y:0},rot=0;
const ray=new THREE.Raycaster(),v=new THREE.Vector2();
function world(e){const r=box.getBoundingClientRect(),h=Math.tan(cam.fov*Math.PI/360)*cam.position.z;
 v.set((e.clientX-r.left)/r.width*2-1,1-(e.clientY-r.top)/r.height*2);return{x:v.x*h*cam.aspect,y:v.y*h}}
box.onpointerdown=e=>{box.setPointerCapture(e.pointerId);const w=world(e);ray.setFromCamera(v,cam);
 fall=null;drag={turn:0,ang:null,hit:ray.intersectObject(toy,true).length>0,x:w.x,y:w.y,sx:e.clientX,sy:e.clientY,px:e.clientX,dir:0,flips:0,moved:false,t:T,ox:toy.position.x-w.x,oy:toy.position.y-w.y};vel={x:0,y:0}};
box.onpointermove=e=>{const w=world(e);look={x:v.x,y:v.y};if(!drag)return;
 const dx=e.clientX-drag.px;if(Math.hypot(e.clientX-drag.sx,e.clientY-drag.sy)>8)drag.moved=true;
 const mx=w.x-drag.x,my=w.y-drag.y;
 if(Math.hypot(mx,my)>.04){const a=Math.atan2(my,mx);if(drag.ang!==null){const t=Math.atan2(Math.sin(a-drag.ang),Math.cos(a-drag.ang));if(Math.abs(t)<1.2)drag.turn+=t}drag.ang=a}
 if(Math.abs(dx)>3){const d=Math.sign(dx);if(drag.dir&&d!==drag.dir)drag.flips++;drag.dir=d}
 drag.px=e.clientX;
 if(!drag.hit){rot+=dx*.012}
 else if(drag.moved){toy.position.x=w.x+drag.ox;toy.position.y=w.y+drag.oy;vel={x:w.x-drag.x,y:w.y-drag.y};
  if(Math.abs(drag.turn)>9){feel('dizzy',3)}
  else if(toy.position.y>1.1){feel('scared',0)}
  else if(drag.flips>3){feel('laugh',1)}
  else if(mood!=='dizzy'&&mood!=='laugh'){feel('wow',0)}}
 drag.x=w.x;drag.y=w.y};
box.onpointerup=box.onpointercancel=()=>{if(!drag)return;
 if(drag.hit&&!drag.moved){if(mood==='squish')feel('happy');else{squash=1;pokes=pokes.filter(t=>T-t<3).concat(T);feel(pokes.length>3?'angry':pokes.length>1?'laugh':'wow')}}
 else if(drag.hit){if(toy.position.y>1.1){fall={v:0};feel('scared',0)}else if(Math.abs(drag.turn)>9||Math.hypot(vel.x,vel.y)>.25)feel('dizzy',3);else feel('happy')}
 drag=null};
document.querySelector('nav').onclick=e=>{const a=e.target.closest('button')?.dataset.a;if(!a)return;
 if(a==='love'){hearts.forEach((h,i)=>{h.visible=true;h.position.set(toy.position.x+(Math.random()-.5)*3,toy.position.y-1-i*.3,1)});feel('love',3)}
 if(a==='boo'){squash=1.5;vel.y=.25;feel('scared',2)}
 if(a==='party'){hat.visible=!hat.visible;if(hat.visible){bits.forEach(b=>{b.visible=true;b.position.set((Math.random()-.5)*5,3+Math.random()*3,Math.random())});playSong();feel('laugh',8)}else{stopSong();dance=0;feel('idle')}}
 if(a==='heal'){aid.visible=false;feel('happy');sayEl.textContent='All better, thank you!'}
 if(a==='water'){drops.forEach((d,i)=>{d.visible=true;d.position.set(toy.position.x+(Math.random()-.5)*1.6,toy.position.y+2.5+i*.25,.6)});feel('drink',2.5)}
 if(a==='bite'){if(bites<3){bites++;shape();squash=1;feel('sad',2.5)}else{feel('angry');sayEl.textContent='No more! Press “Reset”.'}}
 if(a==='dance'){playSong();feel('happy',8);sayEl.textContent='🎵 Let’s dance!'}
 if(a==='sleep'){stopSong();dance=0;feel('sleep',0)}
 if(a==='glass'){glass.visible=!glass.visible;feel(glass.visible?'cool':'idle')}
 if(a==='spin'){spin=Math.PI*8;feel('dizzy',3)}
 if(a==='size'){big=big===1?1.3:big>1?.65:1;feel(big>1?'cool':big<1?'sad':'happy');sayEl.textContent=big>1?'I’m huge now!':big<1?'Why am I so tiny?':'Normal size, thank you!'}
 if(a==='reset'){stopSong();fall=null;aid.visible=hat.visible=false;bites=0;shape();glass.visible=false;big=1;spin=dance=rot=0;vel={x:0,y:0};toy.position.set(0,0,0);feel('happy')}
};
feel('happy',2);
const clock=new THREE.Clock();
(function loop(){
 requestAnimationFrame(loop);const dt=Math.min(clock.getDelta(),.05),k=dt*60;T+=dt;
 if(T>until)feel('idle',0);
 if(drag&&drag.hit&&!drag.moved&&T-drag.t>.5&&mood!=='squish')feel('squish',0);
 if(fall){fall.v-=.015*k;toy.position.y+=fall.v*k;if(toy.position.y<=-.8){toy.position.y=-.8;fall=null;vel={x:0,y:0};squash=1.5;aid.visible=true;feel('hurt',3.5)}}
 else if(!drag&&mood!=='hurt'){vel.x-=toy.position.x*.012*k;vel.y-=toy.position.y*.012*k;const f=Math.pow(.93,k);vel.x*=f;vel.y*=f;toy.position.x+=vel.x*k;toy.position.y+=vel.y*k}
 squash*=Math.pow(.92,k);const sq=mood==='squish'?.3:Math.sin(T*22)*squash*.2;
 toy.scale.set(big*(1+sq),big*(1-sq),big*(1+sq));
 const s=Math.min(spin,dt*10);spin-=s;rot+=s;if(!spin&&!drag)rot+=(Math.round(rot/6.2832)*6.2832-rot)*.02*k;
 const d=T<dance;if(!d&&song)stopSong();toy.rotation.y=rot+(d?Math.sin(T*5)*.6:0);
 toy.rotation.z=d?Math.sin(T*8)*.3:mood==='dizzy'?Math.sin(T*6)*.18:mood==='sleep'?.3:-vel.x;
 stars.forEach((o,i)=>{o.visible=mood==='dizzy';const a=T*5+i*1.57;o.position.set(Math.cos(a),2.4+Math.sin(a)*.15,Math.sin(a));o.rotation.y=a});
 hearts.forEach(h=>{if(h.visible){h.position.y+=.04*k;if(h.position.y>4)h.visible=false}});
 leaves.rotation.z=Math.sin(T*(mood==='laugh'?18:2))*.08-vel.x;
 const blink=T%3.5<.12?.1:1;
 eyes.forEach((o,i)=>{o.g.scale.y=moods[mood][2]*blink;
  const z=mood==='dizzy';o.p.position.x=z?Math.cos(T*10+i*3)*.08:look.x*.07;o.p.position.y=z?Math.sin(T*10+i*3)*.08:look.y*.07});
 tears.forEach(t=>{t.visible=mood==='sad'||mood==='hurt';t.position.y=.45-(T%1)*.4});
 drops.forEach(p=>{if(p.visible){p.position.y-=.1*k;if(p.position.y<toy.position.y-2.5)p.visible=false}});
 const near=Math.max(.35,1-(toy.position.y+.8)*.2);shade.position.x=toy.position.x;shade.scale.set(near*big,.2*near*big,1);
 if(!drag&&!fall&&mood==='idle')toy.scale.y*=1+Math.sin(T*2.5)*.012;
 if(T>nextHeart){nextHeart=T+2.5;const h=hearts.find(h=>!h.visible);if(h){h.visible=true;h.position.set((Math.random()-.5)*4,-2.5,-1)}}
 bits.forEach((b,i)=>{if(b.visible){b.position.y-=.05*k;b.rotation.x+=.1*k;b.rotation.y+=.07*k;if(b.position.y<-3.4)b.visible=false}});
 R.render(scene,cam);
})();
</script>
</body>
</html>
