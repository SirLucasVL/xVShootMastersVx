[ShootmastersClaude.html](https://github.com/user-attachments/files/36156964/ShootmastersClaude.html)
<!DOCTYPE html>
<html lang="nl"><head><meta charset="utf-8">
<title>Shootmasters</title>
<meta name="claude:search" content="Shootmasters is een online 1v1 first-person shooter in de browser: wacht in een 3D-lobby, duel tegen bots of tegen andere spelers in een arena met kratten en bouw muren en ramps. Kies wapens (geweer, shotgun, sniper, revolver) en moeilijkheid; wie als eerste 5 rondes wint. Lijkt op Roblox Rivals-duels.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--pn:rgba(8,12,28,.84);--fg:#eaf6ff;--ac:#00d9ff;--bg:#05070f;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--pn:rgba(14,18,25,.85);--fg:#f2f5f9;--bg:#0b0e13}}
:root[data-theme="dark"]{--pn:rgba(14,18,25,.85);--fg:#f2f5f9;--bg:#0b0e13}
html,body{height:100%;margin:0;overflow:hidden;background:var(--bg);color:var(--fg);font-family:system-ui,-apple-system,"Segoe UI",sans-serif;user-select:none}
canvas{position:fixed;inset:0;width:100%;height:100%;display:block}
.p{background:var(--pn);border-radius:10px;padding:8px 14px;border:1px solid rgba(0,217,255,.45);box-shadow:0 0 14px rgba(0,217,255,.2)}
#top{position:fixed;top:calc(10px + env(safe-area-inset-top,0px));left:50%;transform:translateX(-50%);text-align:center;min-width:200px}
#sc{font-size:22px;font-weight:700}
.bar{height:8px;background:rgba(128,128,128,.35);border-radius:4px;overflow:hidden;margin:4px 0}
.bar i{display:block;height:100%;width:100%;background:var(--ac)}
#hb{background:#2fbf71}
#cross{position:fixed;left:50%;top:50%;width:14px;height:14px;margin:-7px;border:2px solid #fff;border-radius:50%;box-shadow:0 0 3px #000;pointer-events:none}
#cross.h{border-color:#ff3b30;transform:scale(1.5)}#cross.hd{border-color:#ffd60a;transform:scale(1.8)}
#msg{position:fixed;top:28%;width:100%;text-align:center;font-size:64px;font-weight:800;color:#fff;text-shadow:0 2px 8px #000;pointer-events:none}
#bl{position:fixed;left:14px;bottom:calc(14px + env(safe-area-inset-bottom,0px));width:200px}
#br{position:fixed;right:14px;bottom:calc(14px + env(safe-area-inset-bottom,0px));text-align:right}
#am{font-size:28px;display:block}
#vg{position:fixed;inset:0;pointer-events:none;box-shadow:inset 0 0 120px 30px rgba(255,0,0,.7);opacity:0;transition:opacity .25s}
#menu{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,.45)}
#menu .p{max-width:380px;text-align:center;padding:22px}
h1{margin:0 0 6px;font-size:26px}
button{font:inherit;border:2px solid var(--ac);background:transparent;color:var(--fg);border-radius:8px;padding:8px 12px;margin:3px;cursor:pointer}
button.on,#go,#sgo{background:var(--ac);color:#001018}
#go{font-size:18px;padding:10px 26px;margin-top:12px}
small{opacity:.8;line-height:1.5;display:block}
#lv{position:fixed;right:14px;top:calc(14px + env(safe-area-inset-top,0px));display:none;z-index:5;background:var(--ac);color:#001018;font-weight:700}
#eb{background:#ff3b5c}#sm{position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);display:none;z-index:7;text-align:center;min-width:300px}#sm .mc{border-width:2px}
#ssh{position:fixed;inset:6% 8%;display:none;overflow:auto;z-index:6}#ssh .it{display:flex;gap:10px;align-items:center;padding:6px 4px;border-bottom:1px solid rgba(128,128,128,.3)}#ssh .it b{min-width:170px}#ssh .it small{flex:1;margin:0}#ssh button:disabled{opacity:.4;cursor:default}.chip{display:inline-block;width:18px;height:18px;border-radius:50%;margin-right:4px;border:1px solid #fff4;vertical-align:middle}
#un{position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);display:none;z-index:9;text-align:center;min-width:300px}#un input{font:inherit;padding:8px 10px;border-radius:8px;border:2px solid var(--ac);background:rgba(0,0,0,.4);color:var(--fg);width:80%;margin:8px 0}
#shop{position:fixed;inset:6% 8%;display:none;overflow:auto;z-index:6}#shop .it{display:flex;gap:10px;align-items:center;padding:6px 4px;border-bottom:1px solid rgba(128,128,128,.3)}#shop .it b{min-width:150px}#shop .it small{flex:1;margin:0}#shop button:disabled{opacity:.4;cursor:default}
</style></head><body>
<canvas id="c"></canvas>
<div id="top" class="p"><div id="sc">0 – 0</div><div class="bar"><i id="eb"></i></div><small id="rd"></small></div>
<div id="cross"></div><div id="msg"></div><div id="vg"></div>
<div id="bl" class="p"><div class="bar"><i id="hb"></i></div><b id="hp">100</b> HP</div>
<div id="br" class="p"><small id="wn"></small><b id="am"></b></div>
<div id="un" class="p"><b style="font-size:22px">Kies je gebruikersnaam</b><small>Zo zien andere spelers je in de lobby en in duels.</small><input id="ui" maxlength="14" placeholder="Naam (2-14 tekens)" autocomplete="off"><br><button id="uok">Verder</button><small id="uer"></small></div>
<div id="ssh" class="p"><div style="display:flex;justify-content:space-between;align-items:center;gap:10px"><b style="font-size:22px">🎨 Skin shop</b><b id="ssg"></b><button id="ssx">Sluiten (Esc)</button></div><div id="ssl"></div></div>
<div id="sm" class="p"><b style="font-size:22px">Kies je match</b><small>Map</small><div id="mp"></div><small>Moeilijkheid</small><div id="dfm"><button data-d="0">Makkelijk</button><button data-d="1">Normaal</button><button data-d="2">Moeilijk</button></div><button id="sgo">Start</button><button id="scn">Annuleren</button></div>
<div id="shop" class="p"><div style="display:flex;justify-content:space-between;align-items:center;gap:10px"><b style="font-size:22px">🛍️ Wapenwinkel</b><b id="sg"></b><button id="sx">Sluiten (Esc)</button></div><div id="sl"></div></div>
<button id="lv">Verlaten (L)</button>
<div id="lb" class="p" style="position:fixed;left:14px;top:calc(14px + env(safe-area-inset-top,0px));display:none;max-width:290px"><b style="font-size:20px">🏠 Shootmasters</b><small id="on">Verbinden…</small><small id="gl"></small><small id="nm"></small><button id="chn" style="padding:2px 8px;margin:2px 0">Naam wijzigen</button><small>Paarse portal = online duel · cyaan portal = tegen de bot (je kiest dan map en moeilijkheid) · kraampje = wapenwinkel.<br>WASD lopen · muis kijken (klik om de muis vast te zetten)</small><small style="margin-top:6px">In het spel: linkermuisknop schieten · R herladen · 1–4 wapens · Tab bouwen (1 schuin, 2 muur, 3 vloer) · L terug naar de lobby · G = bouwstukken om je heen slopen · Esc = muis vrij · P = 3e persoon · E = kopen in de shop</small></div>
<div id="menu"><div class="p"><h1>Duel Arena</h1>
<small>1v1 tegen een bot. Wie als eerste 5 rondes wint.</small>
<div id="df"><button data-d="0">Makkelijk</button><button data-d="1" class="on">Normaal</button><button data-d="2">Moeilijk</button></div>
<button id="go">Start</button>
<small style="margin-top:12px">WASD lopen · spatie springen · muis richten<br>linkermuisknop schieten · rechts zoomen (sniper) · R herladen<br>1 Geweer · 2 Shotgun · 3 Sniper · 4 Revolver<br>Tab = bouwmodus: 1 schuine muur · 2 muur · 3 vloer (klik = plaatsen)<br>Werkt pointer lock niet? Houd dan de muisknop ingedrukt om te kijken.</small></div></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const T=THREE,$=id=>document.getElementById(id),OB=[];
const sc=new T.Scene();sc.background=tex(x=>{const g=x.createLinearGradient(0,0,0,256);g.addColorStop(0,'#2f6fb5');g.addColorStop(1,'#cfe3f5');x.fillStyle=g;x.fillRect(0,0,256,256)});sc.fog=new T.Fog(0xbcd4ea,35,100);
const cam=new T.PerspectiveCamera(75,1,.1,200);cam.rotation.order='YXZ';sc.add(cam);
const R=new T.WebGLRenderer({canvas:$('c'),antialias:true});R.setPixelRatio(Math.min(devicePixelRatio,2));R.shadowMap.enabled=true;R.shadowMap.type=T.PCFSoftShadowMap;R.toneMapping=T.ACESFilmicToneMapping;R.toneMappingExposure=1.15;
function rs(){R.setSize(innerWidth,innerHeight,false);cam.aspect=innerWidth/innerHeight;cam.updateProjectionMatrix()}addEventListener('resize',rs);rs();
const hl=new T.HemisphereLight(0xdfeaff,0x556677,.55);sc.add(hl);
const dl=new T.DirectionalLight(0xfff1dc,1.1);dl.position.set(22,38,14);dl.castShadow=true;dl.shadow.mapSize.set(2048,2048);const sh=dl.shadow.camera;sh.left=sh.bottom=-38;sh.right=sh.top=38;sh.near=5;sh.far=100;dl.shadow.bias=-.0006;sc.add(dl);
function tex(f){const k=document.createElement('canvas');k.width=k.height=512;const c=k.getContext('2d');c.scale(2,2);f(c);const t=new T.CanvasTexture(k);t.anisotropy=8;return t}
function spk(x,n,a){for(let i=0;i<n;i++){x.fillStyle='rgba(0,0,0,'+Math.random()*a+')';x.fillRect(Math.random()*256,Math.random()*256,1+Math.random()*2,1+Math.random()*2)}}
const ft=tex(x=>{x.fillStyle='#6f7f95';x.fillRect(0,0,256,256);for(let i=0;i<40;i++){x.fillStyle='rgba('+(Math.random()<.5?'255,255,255':'0,0,0')+','+Math.random()*.05+')';x.beginPath();x.arc(Math.random()*256,Math.random()*256,10+Math.random()*30,0,7);x.fill()}spk(x,1500,.14);x.strokeStyle='rgba(20,30,45,.55)';x.lineWidth=4;x.strokeRect(0,0,256,256);x.strokeStyle='rgba(255,255,255,.1)';x.lineWidth=2;x.strokeRect(6,6,244,244)});
ft.wrapS=ft.wrapT=T.RepeatWrapping;ft.repeat.set(15,15);
const fl=new T.Mesh(new T.PlaneGeometry(60,60),new T.MeshStandardMaterial({map:ft,bumpMap:ft,bumpScale:1.2,roughness:.8}));fl.rotation.x=-Math.PI/2;fl.receiveShadow=true;sc.add(fl);
[[0,24,0x00e5ff],[0,-24,0xff3bd9]].forEach(s=>{const m=new T.Mesh(new T.RingGeometry(1,1.3,32),new T.MeshBasicMaterial({color:s[2],side:T.DoubleSide}));m.rotation.x=-Math.PI/2;m.position.set(s[0],.02,s[1]);sc.add(m)});
const ct=tex(x=>{x.fillStyle='#fff';x.fillRect(0,0,256,256);x.strokeStyle='rgba(60,40,20,.7)';x.lineWidth=14;x.strokeRect(7,7,242,242);x.lineWidth=8;x.beginPath();x.moveTo(10,10);x.lineTo(246,246);x.moveTo(246,10);x.lineTo(10,246);x.stroke();for(let i=0;i<70;i++){x.strokeStyle='rgba(50,30,10,'+Math.random()*.22+')';x.lineWidth=1+Math.random()*2;const y=Math.random()*256;x.beginPath();x.moveTo(14,y);x.lineTo(242,y+(Math.random()-.5)*8);x.stroke()}[[18,18],[238,18],[18,238],[238,238],[128,128]].forEach(p=>{x.fillStyle='#3a3f46';x.beginPath();x.arc(p[0],p[1],5,0,7);x.fill();x.fillStyle='rgba(255,255,255,.4)';x.beginPath();x.arc(p[0]-1.5,p[1]-1.5,1.8,0,7);x.fill()});spk(x,700,.12)});
const ARG=new T.Group();sc.add(ARG);const ARO=[];
function box(x,z,w,d,h,c,t,nc){const m=new T.Mesh(new T.BoxGeometry(w,h,d),new T.MeshStandardMaterial({color:c,roughness:.7,map:t?ct:null,bumpMap:t?ct:null,bumpScale:1.5}));m.castShadow=m.receiveShadow=true;m.position.set(x,h/2,z);if(nc!=null)m.add(new T.LineSegments(new T.EdgesGeometry(m.geometry),new T.LineBasicMaterial({color:nc})));ARG.add(m);const b=[x-w/2,0,z-d/2,x+w/2,h,z+d/2];OB.push(b);ARO.push(b)}
box(0,-30.5,62,1,5,0x3a4658);box(0,30.5,62,1,5,0x3a4658);box(-30.5,0,1,62,5,0x3a4658);box(30.5,0,1,62,5,0x3a4658);
[[0,0,4,4],[-10,-8,3,6],[10,8,3,6],[-10,10,6,3],[10,-10,6,3],[0,-18,8,2],[0,18,8,2],[-20,0,2,8],[20,0,2,8],[-18,-18,4,4],[18,18,4,4],[18,-18,4,4],[-18,18,4,4]].forEach((c,i)=>box(c[0],c[1],c[2],c[3],2.5,i%2?0xb98a52:0xa4743f,1));
// bot model
const bm=new T.Group(),rm=new T.MeshLambertMaterial({color:0xd94a3d});
const bb=new T.Mesh(new T.BoxGeometry(.7,1.1,.4),rm);bb.position.y=.85;
const bh=new T.Mesh(new T.SphereGeometry(.22,12,12),new T.MeshLambertMaterial({color:0xf0c8a0}));bh.position.y=1.6;
const bl=new T.Mesh(new T.BoxGeometry(.5,.6,.3),new T.MeshLambertMaterial({color:0x333a48}));bl.position.y=.3;
const bg=new T.Mesh(new T.BoxGeometry(.1,.1,.5),new T.MeshLambertMaterial({color:0x111}));bg.position.set(.35,1.1,.3);
const vis=new T.Mesh(new T.BoxGeometry(.3,.09,.1),new T.MeshBasicMaterial({color:0x00e5ff}));vis.position.set(0,1.62,.2);
const hel=new T.Mesh(new T.SphereGeometry(.26,14,14,0,Math.PI*2,0,Math.PI/1.7),new T.MeshStandardMaterial({color:0x22272f,metalness:.5,roughness:.4}));hel.position.y=1.62;
const la=new T.Mesh(new T.BoxGeometry(.18,.7,.18),rm);la.position.set(-.45,.9,0);
const ra=new T.Mesh(new T.BoxGeometry(.18,.7,.18),rm);ra.position.set(.42,1.05,.15);ra.rotation.x=-1.3;
const vm=new T.MeshStandardMaterial({color:0x2d3a2a,roughness:.8}),dm=new T.MeshStandardMaterial({color:0x1b1f26,roughness:.6,metalness:.3}),sm=new T.MeshLambertMaterial({color:0xf0c8a0});
function lg(x){const g=new T.Group();g.position.set(x,.68,0);const a=new T.Mesh(new T.BoxGeometry(.23,.68,.25),vm);a.position.y=-.34;const k=new T.Mesh(new T.BoxGeometry(.25,.14,.28),dm);k.position.set(0,-.4,.02);const b=new T.Mesh(new T.BoxGeometry(.26,.16,.38),dm);b.position.set(0,-.62,.06);g.add(a,k,b);return g}
const LL=lg(-.16),RL=lg(.16);
const vest=new T.Mesh(new T.BoxGeometry(.78,.72,.48),vm);vest.position.y=1.0;
const belt=new T.Mesh(new T.BoxGeometry(.74,.1,.44),dm);belt.position.y=.68;
const pack=new T.Mesh(new T.BoxGeometry(.5,.55,.22),dm);pack.position.set(0,1.05,-.34);
const sh1=new T.Mesh(new T.BoxGeometry(.24,.12,.3),dm);sh1.position.set(-.46,1.36,0);const sh2=sh1.clone();sh2.position.x=.46;
const gl1=new T.Mesh(new T.BoxGeometry(.2,.2,.2),dm);gl1.position.set(-.45,.52,0);
const rf=new T.Mesh(new T.BoxGeometry(.07,.11,.6),dm);rf.position.set(.34,1.05,.38);const rb2=new T.Mesh(new T.CylinderGeometry(.015,.015,.3,8),dm);rb2.rotation.x=Math.PI/2;rb2.position.set(.34,1.07,.78);
const neck=new T.Mesh(new T.CylinderGeometry(.09,.1,.12,8),sm);neck.position.y=1.42;
bm.add(bb,bh,bg,vis,hel,la,ra,LL,RL,vest,belt,pack,sh1,sh2,gl1,rf,rb2,neck);bm.traverse(o=>{if(o.isMesh)o.castShadow=true});sc.add(bm);
// eigen wapen
const gun=new T.Group(),gm=new T.MeshStandardMaterial({color:0x2b313b,metalness:.6,roughness:.4});
const g1=new T.Mesh(new T.BoxGeometry(.08,.11,.46),gm),g2=new T.Mesh(new T.CylinderGeometry(.018,.018,.3,8),gm),g3=new T.Mesh(new T.BoxGeometry(.06,.14,.07),new T.MeshStandardMaterial({color:0x8a5a2b}));
g2.rotation.x=Math.PI/2;g2.position.z=-.36;g3.position.set(0,-.1,.1);
const mf=new T.Mesh(new T.SphereGeometry(.07,8,8),new T.MeshBasicMaterial({color:0xbff8ff,transparent:true,opacity:0}));mf.position.z=-.55;
const GM=[0,1,2,3,4,5,6,7].map(()=>{const g=new T.Group();gun.add(g);return g});
const BX=(w,h,d)=>new T.BoxGeometry(w,h,d),CY=(r,l)=>new T.CylinderGeometry(r,r,l,12);
function part(g,geo,mat,x,y,z,rx){const m=new T.Mesh(geo,mat);m.position.set(x,y,z);if(rx)m.rotation.x=rx;g.add(m);return m}
function skin(base,f,mt,rg){const t=tex(x=>{x.fillStyle=base;x.fillRect(0,0,256,256);f(x)});return new T.MeshStandardMaterial({map:t,bumpMap:t,bumpScale:1.5,metalness:mt,roughness:rg})}
const dk=new T.MeshStandardMaterial({color:0x1b1f26,metalness:.4,roughness:.4}),steel=new T.MeshStandardMaterial({color:0xb4bcc6,metalness:.55,roughness:.3});const vl=new T.PointLight(0xffffff,.7,4);vl.position.set(.3,.2,-.1);cam.add(vl);
// texturepacks: camo, hout, carbon, goud
const sk0=skin('#5b6b45',x=>{const c=['#7d8a58','#3d4a2c','#8a7650','#2a3320'];for(let i=0;i<110;i++){x.fillStyle=c[i%4];x.beginPath();x.ellipse(Math.random()*256,Math.random()*256,8+Math.random()*26,5+Math.random()*14,Math.random()*3,0,7);x.fill()}spk(x,500,.18);x.strokeStyle='rgba(0,0,0,.35)';x.lineWidth=3;x.strokeRect(0,0,256,256)},.2,.65);
const sk1=skin('#8a5427',x=>{for(let i=0;i<120;i++){const y=Math.random()*256,l=Math.random()<.5;x.strokeStyle=l?'rgba(255,200,130,'+Math.random()*.12+')':'rgba(45,22,6,'+(.1+Math.random()*.3)+')';x.lineWidth=.6+Math.random()*2.2;x.beginPath();x.moveTo(0,y);x.bezierCurveTo(70,y+(Math.random()-.5)*30,170,y+(Math.random()-.5)*30,256,y+(Math.random()-.5)*20);x.stroke()}for(let k=0;k<2;k++){const kx=40+Math.random()*170,ky=30+Math.random()*190;for(let r=2;r<14;r+=3){x.strokeStyle='rgba(40,18,4,.45)';x.lineWidth=1.2;x.beginPath();x.ellipse(kx,ky,r*1.8,r,0,0,7);x.stroke()}}spk(x,300,.15);x.fillStyle='rgba(0,0,0,.25)';x.fillRect(0,0,256,5);x.fillRect(0,251,256,5)},.05,.55);
const sk2=skin('#0e1014',x=>{for(let j=0;j<64;j++)for(let i=0;i<64;i++){const t=(i+j)%4;x.fillStyle=t<2?'#262c37':'#13161c';x.fillRect(i*4,j*4,4,4);if(t==0){x.fillStyle='rgba(120,140,170,.18)';x.fillRect(i*4,j*4,4,1.5)}}x.fillStyle='#00b4ff';x.fillRect(0,118,256,4);x.fillStyle='rgba(0,180,255,.25)';x.fillRect(0,112,256,16)},.35,.3);
const sk3=skin('#d4a62a',x=>{const g=x.createLinearGradient(0,0,256,256);g.addColorStop(0,'#fff3b0');g.addColorStop(.35,'#d9a521');g.addColorStop(.6,'#b27a12');g.addColorStop(1,'#f8de7a');x.fillStyle=g;x.fillRect(0,0,256,256);x.strokeStyle='rgba(95,55,0,.55)';x.lineWidth=1.6;for(let a=0;a<6;a++){const cx=(a%3)*100+30,cy=(a>>1)*90+30;for(let r=4;r<40;r+=5){x.beginPath();x.arc(cx,cy,r,a,a+4.5);x.stroke()}}x.lineWidth=5;x.strokeStyle='rgba(110,65,0,.6)';x.strokeRect(4,4,248,248);x.strokeStyle='rgba(255,255,255,.35)';x.lineWidth=.8;for(let i=0;i<40;i++){const px=Math.random()*256,py=Math.random()*256;x.beginPath();x.moveTo(px,py);x.lineTo(px+Math.random()*30-15,py+Math.random()*30-15);x.stroke()}},.55,.3);
// 1 geweer (camo)
part(GM[0],BX(.08,.11,.5),sk0,0,0,0);part(GM[0],CY(.018,.3),dk,0,.01,-.38,Math.PI/2);part(GM[0],BX(.05,.16,.07),dk,0,-.13,.04);part(GM[0],BX(.06,.1,.18),sk0,0,-.01,.3);part(GM[0],BX(.03,.04,.1),dk,0,.08,-.05);
// 2 shotgun (hout + staal)
part(GM[1],BX(.07,.1,.3),sk1,0,-.03,.22);part(GM[1],BX(.08,.1,.22),steel,0,0,-.02);part(GM[1],CY(.028,.55),steel,0,.02,-.4,Math.PI/2);part(GM[1],BX(.09,.07,.2),sk1,0,-.05,-.3);part(GM[1],CY(.02,.4),steel,0,-.045,-.33,Math.PI/2);
// 3 sniper (carbon + scope)
part(GM[2],BX(.07,.1,.55),sk2,0,0,0);part(GM[2],CY(.016,.55),dk,0,.01,-.5,Math.PI/2);part(GM[2],CY(.03,.24),dk,0,.1,-.05,Math.PI/2);part(GM[2],CY(.026,.01),new T.MeshBasicMaterial({color:0x00c8ff}),0,.1,-.175,Math.PI/2);part(GM[2],BX(.06,.12,.22),sk2,0,-.02,.36);
// 4 revolver (goud)
part(GM[3],BX(.06,.1,.2),sk3,0,0,.05);part(GM[3],CY(.02,.3),sk3,0,.02,-.2,Math.PI/2);part(GM[3],CY(.04,.09),sk3,0,.01,-.04,Math.PI/2);part(GM[3],BX(.05,.14,.07),sk1,0,-.11,.16).rotation.x=.3;
const skA=skin('#dfe6ee',x=>{const c=['#aebbd0','#8696b0','#f4f7fb','#6f819e'];for(let i=0;i<100;i++){x.fillStyle=c[i%4];x.beginPath();x.ellipse(Math.random()*256,Math.random()*256,6+Math.random()*22,4+Math.random()*12,Math.random()*3,0,7);x.fill()}spk(x,300,.1)},.2,.6);
const skB=skin('#1a0d0d',x=>{for(let j=0;j<18;j++)for(let i=0;i<17;i++){x.fillStyle=(i+j)%2?'#7a1414':'#2a1010';x.beginPath();x.arc(i*16+(j%2?8:0),j*14,9,0,7);x.fill()}x.fillStyle='rgba(255,90,60,.25)';x.fillRect(0,0,256,8)},.5,.4);
const skC=skin('#f2c200',x=>{x.fillStyle='#16181c';for(let i=-8;i<24;i++){x.beginPath();x.moveTo(i*24,0);x.lineTo(i*24+12,0);x.lineTo(i*24+268,256);x.lineTo(i*24+256,256);x.fill()}spk(x,400,.15)},.35,.5);
// nieuwe wapens: SMG, Burst, Marksman, Minigun
part(GM[4],BX(.07,.1,.34),sk2,0,0,0);part(GM[4],CY(.024,.22),dk,0,.01,-.26,Math.PI/2);part(GM[4],BX(.04,.19,.06),dk,0,-.14,.03);part(GM[4],BX(.05,.09,.05),dk,0,-.09,.14);part(GM[4],BX(.03,.03,.12),dk,0,.07,-.02);
part(GM[5],BX(.08,.12,.46),skA,0,0,0);part(GM[5],CY(.017,.34),steel,0,.01,-.4,Math.PI/2);part(GM[5],BX(.05,.14,.09),dk,0,-.13,.05,.2);part(GM[5],BX(.07,.1,.2),skA,0,-.01,.32);part(GM[5],BX(.04,.045,.14),dk,0,.09,-.05);part(GM[5],BX(.045,.1,.05),dk,0,-.1,.17);
part(GM[6],BX(.07,.1,.52),skB,0,0,0);part(GM[6],CY(.016,.5),dk,0,.01,-.5,Math.PI/2);part(GM[6],CY(.026,.2),dk,0,.1,-.08,Math.PI/2);part(GM[6],BX(.06,.12,.22),skB,0,-.02,.36);part(GM[6],BX(.045,.12,.06),dk,0,-.11,.02);part(GM[6],BX(.012,.1,.012),dk,-.04,-.1,-.62);part(GM[6],BX(.012,.1,.012),dk,.04,-.1,-.62);
part(GM[7],CY(.07,.28),skC,0,0,.05,Math.PI/2);for(let k=0;k<6;k++){const a=k/6*Math.PI*2;part(GM[7],CY(.014,.5),steel,Math.cos(a)*.04,Math.sin(a)*.04,-.35,Math.PI/2)}part(GM[7],CY(.055,.04),dk,0,0,-.6,Math.PI/2);part(GM[7],BX(.1,.1,.2),skC,0,-.1,.2);part(GM[7],BX(.05,.14,.06),dk,0,-.13,.04);
// extra details op de oude wapens
part(GM[0],BX(.04,.015,.4),dk,0,.065,-.05);part(GM[0],BX(.01,.05,.01),dk,0,.06,-.5);part(GM[0],CY(.024,.06),dk,0,.01,-.54,Math.PI/2);part(GM[0],BX(.05,.1,.05),dk,0,-.1,.12);part(GM[0],BX(.09,.1,.2),sk0,0,0,-.2);part(GM[0],BX(.082,.03,.08),steel,0,.03,.02);
part(GM[1],BX(.012,.02,.012),steel,0,.05,-.66);part(GM[1],BX(.04,.01,.06),dk,0,-.06,.02);part(GM[1],BX(.012,.045,.04),dk,0,-.075,.03);
part(GM[2],BX(.02,.1,.02),dk,-.045,-.08,-.55,.4);part(GM[2],BX(.02,.1,.02),dk,.045,-.08,-.55,-.4);part(GM[2],CY(.022,.06),steel,0,.01,-.78,Math.PI/2);part(GM[2],BX(.025,.03,.06),steel,.055,.03,.05);part(GM[2],CY(.034,.02),dk,0,.1,-.14,Math.PI/2);part(GM[2],CY(.034,.02),dk,0,.1,.04,Math.PI/2);
part(GM[3],BX(.01,.03,.012),steel,0,.06,.1);part(GM[3],BX(.02,.04,.03),dk,0,.065,.17);part(GM[3],BX(.03,.01,.07),steel,0,-.04,.08);for(let k=0;k<6;k++){const a=k/6*6.283;part(GM[3],CY(.007,.095),dk,Math.cos(a)*.032,.01+Math.sin(a)*.032,-.04,Math.PI/2)}
GM.forEach((g,i)=>g.visible=i==0);
gun.add(mf);gun.position.set(.25,-.22,-.55);cam.add(gun);
// bouwen (Tab): 1 schuine muur, 2 muur, 3 vloer
let build=false,bt=1,bcd=0;const BP=[],BK=new Set();
const PM=[null,0x2aa8ff,0x4a6bff,0x00c8d6].map(c=>c&&new T.MeshStandardMaterial({color:c,emissive:c,emissiveIntensity:.35,map:ct,bumpMap:ct,bumpScale:1.5,roughness:.4,metalness:.3}));
const GHM=new T.MeshBasicMaterial({color:0x4cf08a,transparent:true,opacity:.4,depthWrite:false});
function mkp(t,real){const g=new T.Group(),mt=real?PM[t]:GHM;let m;
if(t==1){m=new T.Mesh(new T.BoxGeometry(4,.3,5),mt);m.position.y=1.5;m.rotation.x=-Math.atan(.75)}
else if(t==2){m=new T.Mesh(new T.BoxGeometry(4,3,.3),mt);m.position.y=1.5}
else{m=new T.Mesh(new T.BoxGeometry(4,.3,4),mt);m.position.y=2.85}
if(real)m.castShadow=m.receiveShadow=true;g.add(m);return g}
const GH=[null,1,2,3].map(t=>{if(!t)return null;const g=mkp(t,false);g.visible=false;sc.add(g);return g});
function gh(p){let h=0;for(const b of OB)if(b[4]<=p.y+.65&&b[4]>h&&b[1]<p.y+1&&p.x>b[0]-.3&&p.x<b[3]+.3&&p.z>b[2]-.3&&p.z<b[5]+.3)h=b[4];return h}
function tgt(){const fx=-Math.sin(P.yaw),fz=-Math.cos(P.yaw),ax=Math.abs(fx)>Math.abs(fz),sx=ax?Math.sign(fx):0,sz=ax?0:Math.sign(fz),k=Math.floor((P.y+.35)/3),d=bt==2?2:4;
return{x:Math.round(P.x/4)*4+sx*d,z:Math.round(P.z/4)*4+sz*d,k,sx,sz,ax}}
function pkey(o){return bt==2?[2,o.x,o.z,o.k,o.ax].join():bt==3?[3,o.x,o.z,o.k].join():[1,o.x,o.z,o.k,o.sx,o.sz].join()}
function setpos(g,t,o){g.position.set(o.x,o.k*3,o.z);g.rotation.y=t==1?Math.atan2(o.sx,o.sz):t==2?(o.ax?Math.PI/2:0):0}
function pboxes(t,o){const{x,z,k,sx,sz,ax}=o,y0=k*3,b=[];
if(t==2){const w=ax?.15:2,d=ax?2:.15;b.push([x-w,y0,z-d,x+w,y0+3,z+d])}
else if(t==3)b.push([x-2,y0+2.7,z-2,x+2,y0+3,z+2]);
else for(let i=0;i<12;i++){const a0=-2+i/3,a1=a0+1/3,h=y0+3*(i+.5)/12+.19,u0=sx?x+sx*a0:x-2,u1=sx?x+sx*a1:x+2,v0=sz?z+sz*a0:z-2,v1=sz?z+sz*a1:z+2;b.push([Math.min(u0,u1),y0,Math.min(v0,v1),Math.max(u0,u1),h,Math.max(v0,v1)])}
return b}
function place(ov){const o=ov||tgt();if(Math.abs(o.x)>30||Math.abs(o.z)>30)return;const key=pkey(o);if(BK.has(key))return;BK.add(key);const g=mkp(bt,true);setpos(g,bt,o);sc.add(g);const bx=pboxes(bt,o);bx.forEach(b=>OB.push(b));const tok=[bt,o.x,o.z,o.k,o.sx,o.sz,o.ax?1:0].join('|');BP.push({g,bx,key,tok,rem:!!ov});if(!ov){snd(260,.06,.05);if(ON){MYB.push(tok);if(MYB.length>40)MYB.shift()}}if(BP.length>90)rmp(BP.shift())}
function placeRemote(d){const s=bt;bt=d.t;place(d);bt=s}
function killP(p){const i=BP.indexOf(p);if(i>=0)BP.splice(i,1);rmp(p);const j=MYB.indexOf(p.tok);if(j>=0)MYB.splice(j,1)}
function brk(){cam.getWorldDirection(fw);const o=[cam.position.x,cam.position.y,cam.position.z],d=[fw.x,fw.y,fw.z];let best=null,bd=8;for(const p of BP){if(ON&&p.rem)continue;for(const b of p.bx){const t=rb(o,d,b);if(t<bd){bd=t;best=p}}}if(best){killP(best);snd(150,.12,.07)}}
function brkNear(){let c=0;for(const p of BP.slice()){if(ON&&p.rem)continue;if(p.bx.some(b=>Math.hypot((b[0]+b[3])/2-P.x,(b[2]+b[5])/2-P.z)<6)){killP(p);c++}}if(c)snd(150,.15,.07)}
function rmp(p){sc.remove(p.g);p.bx.forEach(b=>{const i=OB.indexOf(b);if(i>=0)OB.splice(i,1)});BK.delete(p.key)}
function clearB(){BP.forEach(rmp);BP.length=0;BK.clear();for(let i=1;i<4;i++)GH[i].visible=false;build=false}
function bupd(dt){for(let i=1;i<4;i++)GH[i].visible=false;if(!build)return;const o=tgt(),bad=Math.abs(o.x)>30||Math.abs(o.z)>30||BK.has(pkey(o)),g=GH[bt];g.visible=true;setpos(g,bt,o);GHM.color.set(bad?0xff4d4d:0x4cf08a);bcd-=dt;if(mL&&bcd<=0){bcd=.12;place()}else if(mR&&bcd<=0){bcd=.15;brk()}}
// lobby (staat ver van de arena)
const LX=300,LB=new T.Group();LB.position.set(LX,0,0);sc.add(LB);
function lab(t,w){const k=document.createElement('canvas');k.width=256;k.height=64;const c=k.getContext('2d');c.fillStyle='rgba(10,14,20,.7)';c.fillRect(0,0,256,64);c.fillStyle='#fff';c.font='bold 34px system-ui,sans-serif';c.textAlign='center';c.fillText(t,128,44);const s=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(k)}));s.scale.set(w,w/4,1);return s}
const lf=new T.Mesh(new T.CylinderGeometry(14,14,.4,64),new T.MeshStandardMaterial({color:0x2a3342,roughness:.55,metalness:.3}));lf.position.y=-.2;LB.add(lf);
function nr(r,c){const m=new T.Mesh(new T.TorusGeometry(r,.1,8,80),new T.MeshBasicMaterial({color:c}));m.rotation.x=Math.PI/2;m.position.y=.02;LB.add(m)}nr(13.8,0x00e5ff);nr(9.5,0x335577);
for(let i=0;i<10;i++){const a=i/10*Math.PI*2,p=new T.Mesh(new T.BoxGeometry(.8,5,.8),new T.MeshStandardMaterial({color:0x1d2430}));p.position.set(Math.cos(a)*14.5,2.5,Math.sin(a)*14.5);LB.add(p);const t=new T.Mesh(new T.BoxGeometry(.9,.2,.9),new T.MeshBasicMaterial({color:i%2?0x00e5ff:0xff5a4d}));t.position.set(p.position.x,5.1,p.position.z);LB.add(t)}
const pt=new T.Mesh(new T.TorusGeometry(2.2,.25,12,48),new T.MeshBasicMaterial({color:0xff8a3d}));pt.position.set(0,2.6,-10);LB.add(pt);
const pd=new T.Mesh(new T.CircleGeometry(2,40),new T.MeshBasicMaterial({color:0xffb36b,transparent:true,opacity:.55,side:T.DoubleSide}));pd.position.set(0,2.6,-10);LB.add(pd);
const pl=lab('VS BOT ▶',4);pl.position.set(0,5.6,-10);LB.add(pl);
const pb=new T.Mesh(new T.CylinderGeometry(2.6,2.8,.15,40),new T.MeshStandardMaterial({color:0x3a2a1c,emissive:0xff8a3d,emissiveIntensity:.5}));pb.position.set(0,.07,-10);LB.add(pb);
const l1=new T.PointLight(0xff8a3d,1.4,22);l1.position.set(0,3,-8);LB.add(l1);const l2=new T.PointLight(0x9db8ff,.8,45);l2.position.set(0,9,0);LB.add(l2);
const LW=[],LN=['Geweer','Shotgun','Sniper','Revolver'];
[[-9,-2],[-9,4],[9,-2],[9,4]].forEach((p,i)=>{const b=new T.Mesh(new T.CylinderGeometry(1.1,1.3,.9,24),new T.MeshStandardMaterial({color:0x252d3a,metalness:.4,roughness:.5}));b.position.set(p[0],.45,p[1]);LB.add(b);const w=GM[i].clone();w.visible=true;w.scale.setScalar(2.6);w.position.set(p[0],1.9,p[1]);LB.add(w);LW.push(w);const l=lab(LN[i],2.6);l.position.set(p[0],3.6,p[1]);LB.add(l);const r=new T.Mesh(new T.TorusGeometry(1.2,.05,6,32),new T.MeshBasicMaterial({color:[0x7ccf5a,0xd29a5a,0x4ab8ff,0xffd24a][i]}));r.rotation.x=Math.PI/2;r.position.set(p[0],.92,p[1]);LB.add(r)});
const LP=[[-4,2,0x4cd964,'Makkelijk'],[0,2,0xffd60a,'Normaal'],[4,2,0xff453a,'Moeilijk']].map(p=>{const m=new T.Mesh(new T.CylinderGeometry(1.3,1.3,.12,32),new T.MeshStandardMaterial({color:p[2],emissive:p[2],emissiveIntensity:.2}));m.position.set(p[0],.06,p[1]);LB.add(m);const l=lab(p[3],2.6);l.position.set(p[0],2.2,p[1]);LB.add(l);return{m,x:p[0],z:p[1]}});
const ld=bm.clone();ld.position.set(0,0,-5);LB.add(ld);const lbl=lab('Jouw tegenstander',3);lbl.position.set(0,2.6,-5);LB.add(lbl);
function selD(i){dI=i;D=DF[i];LP.forEach((p,j)=>{p.m.material.emissiveIntensity=j==i?1.2:.15;p.m.scale.y=j==i?2:1})}
function toLobby(){st='lobby';setTheme(LT);SM=false;$('sm').style.display='none';ON=false;OPP=null;Q=false;curW=null;MYB.length=0;if(NET)NET.presence({q:null,want:null}).catch(()=>{});clearB();P.x=LX;P.z=9;P.y=0;P.vy=0;P.yaw=0;P.pitch=0;mL=0;mR=0;msg('');$('lb').style.display='block';$('lv').style.display='none';['top','bl','br','cross'].forEach(i=>$(i).style.display='none');selD(dI);gun.visible=false}
function lupd(dt){if(SO)return;const f=(K.KeyW?1:0)-(K.KeyS?1:0),r=(K.KeyD?1:0)-(K.KeyA?1:0),vx=-Math.sin(P.yaw)*f+Math.cos(P.yaw)*r,vz=-Math.cos(P.yaw)*f-Math.sin(P.yaw)*r,l=Math.hypot(vx,vz)||1,s=6*dt*(f||r?1:0);
let nx=P.x-LX+vx/l*s,nz=P.z+vz/l*s;const d=Math.hypot(nx,nz);if(d>13){nx*=13/d;nz*=13/d}P.x=nx+LX;P.z=nz;P.y=0;
cam.rotation.set(P.pitch,P.yaw,0,'YXZ');cam.getWorldDirection(fw);if(tp)cam.position.set(P.x-fw.x*3.2,1.9-fw.y*3.2,P.z-fw.z*3.2);else cam.position.set(P.x,1.7,P.z);pm.visible=tp;pm.position.set(P.x,0,P.z);pm.rotation.y=P.yaw+Math.PI;fov=75;cam.fov=75;cam.updateProjectionMatrix();gun.visible=false;
const n=performance.now()/1000;LW.forEach((w,i)=>w.rotation.y=n*1.2+i);SHW.forEach((w,i)=>w.rotation.y=n*1.2+i);stallAnim(n);pd.rotation.z=n;pt.rotation.z=-n*.5;
LP.forEach((p,i)=>{if(Math.hypot(nx-p.x,nz-p.z)<1.3&&dI!=i)selD(i)});
let hh=Math.hypot(nx-9,nz+8)<3.6?'E = wapenwinkel openen':'';SH.forEach((p,k)=>{if(Math.hypot(nx-p[0],nz-p[1])<1.8){const i=4+k;hh=OWN[i]?'✅ '+SN[k]+' is van jou':'E = koop '+SN[k]+' ('+PR[i]+' gold)'}});$('gl').textContent='🪙 '+GOLD+' gold'+(hh?' · '+hh:'');
if(Math.hypot(nx,nz+10)<2){ON=false;SIDE=1;newGame()}else if(Math.hypot(nx+9,nz+8)<2&&!Q&&performance.now()>qT)joinQ()}
// online via room-capability: alles loopt via presence (positie, hp, schade, schoten, bouwstukken)
let ON=false,SIDE=1,OPP=null,NET=null,MY=null,Q=false,curW=null,qT=0,DD=0,lastDD=0,lastSh=null,shN=0,sendT=0,oppGone=0,lastRn=-1;const MYB=[],seenB=new Set(),RA={};
$('lv').onclick=()=>toLobby();try{claude.use('room').then(r=>{if(!r){$('on').textContent='Online niet beschikbaar (alleen tegen bots)';return}NET=r}).catch(()=>{})}catch(e){}
const op=new T.Mesh(new T.TorusGeometry(2.2,.25,12,48),new T.MeshBasicMaterial({color:0x3aa0ff}));op.position.set(-9,2.6,-8);LB.add(op);
const od=new T.Mesh(new T.CircleGeometry(2,40),new T.MeshBasicMaterial({color:0x7cc4ff,transparent:true,opacity:.55,side:T.DoubleSide}));od.position.copy(op.position);LB.add(od);
const ol=lab('ONLINE ▶',4);ol.position.set(-9,5.6,-8);LB.add(ol);const bnr=lab('SHOOTMASTERS',9);bnr.position.set(0,8.5,-10);LB.add(bnr);
function joinQ(){if(!NET){$('on').textContent='Online niet beschikbaar (alleen tegen bots)';return}Q=true;NET.presence({q:1}).catch(()=>{});toObby()}
function cancelQ(){if(!Q)return;Q=false;curW=null;qT=performance.now()+3000;if(NET)NET.presence({q:null,want:null}).catch(()=>{});if(st=='obby')toLobby()}
function startOnline(w){ON=true;OPP=w;SIDE=MY<w?1:-1;Q=false;curW=null;lastSh=null;oppGone=0;NET.presence({q:null,want:null}).catch(()=>{});newGame()}
function netShot(o,d){shN++;if(NET)NET.presence({sh:{n:shN,o:[+o[0].toFixed(1),+o[1].toFixed(1),+o[2].toFixed(1)],d:[+d.x.toFixed(2),+d.y.toFixed(2),+d.z.toFixed(2)]}}).catch(()=>{})}
function netTick(dt){if(!NET)return;const ps_=NET.peers(),me=ps_.find(p=>p.sameTab);if(!me)return;MY=me.peer;
if(rn!==lastRn){lastRn=rn;seenB.clear();MYB.length=0;lastSh=null}
sendT-=dt;if(sendT<=0){sendT=.04;NET.presence({x:+P.x.toFixed(2),y:+P.y.toFixed(2),z:+P.z.toFixed(2),yaw:+P.yaw.toFixed(2),s:ON?'m':st=='obby'?'o':'l',hp:Math.max(0,Math.ceil(P.hp)),rn,dd:DD,bl:MYB.join(','),nm:UN,sk:SKN}).catch(()=>{})}
if(st=='lobby'||st=='obby'){const seen=new Set();let n=0;
for(const p of ps_){const d=p.presence;if(d.s!='l'&&d.s!='o')continue;n++;if(p.sameTab||typeof d.x!='number')continue;seen.add(p.peer);let a=RA[p.peer];if(!a){a=new T.Group();buildChar(a,SKINS[d.sk||0],d.nm||'Speler');a.userData.sk=d.sk||0;sc.add(a);RA[p.peer]=a}else if(a.userData.sk!==(d.sk||0)){buildChar(a,SKINS[d.sk||0],d.nm||'Speler');a.userData.sk=d.sk||0}a.position.set(d.x,0,d.z);a.rotation.y=(d.yaw||0)+Math.PI}
for(const k in RA)if(!seen.has(k)){sc.remove(RA[k]);delete RA[k]}
$('on').textContent=Q?'🔎 Zoeken naar tegenstander… (X = annuleren)':'🌐 '+n+' speler'+(n==1?'':'s')+' in de lobby · paarse portal = online duel';
if(Q){const c=ps_.filter(p=>p.presence.q==1).map(p=>p.peer).sort(),i=c.indexOf(MY);let w=null;if(i>=0){const j=i%2?i-1:i+1;if(c[j])w=c[j]}if(w!==curW){curW=w;NET.presence({want:w}).catch(()=>{})}const pp=w&&ps_.find(p=>p.peer==w);if(pp&&pp.presence.want===MY)startOnline(w)}}
else if(ON){const o=ps_.find(p=>p.peer==OPP);
if(!o||o.presence.s!='m'){oppGone+=dt;if(oppGone>3&&st!='over'){ON=false;st='over';msg('Tegenstander weg');setTimeout(toLobby,1800)}}
else{oppGone=0;const d=o.presence,same=d.rn===rn;B.hp=same&&typeof d.hp=='number'?d.hp:100;
if(same&&typeof d.x=='number'){const k=Math.min(1,dt*18);B.x+=(d.x-B.x)*k;B.z+=(d.z-B.z)*k;B.y+=(d.y-B.y)*k;B.yaw=(d.yaw||0)+Math.PI;if(bm.userData.sk!==(d.sk||0)+'o'){buildChar(bm,SKINS[d.sk||0],d.nm||'Tegenstander');bm.userData.sk=(d.sk||0)+'o'}bm.position.set(B.x,B.y,B.z);bm.rotation.y=B.yaw;
if(typeof d.dd=='number'){if(d.dd>lastDD&&st=='play'){P.hp-=d.dd-lastDD;hurt()}lastDD=d.dd}
if(d.sh&&d.sh.o&&d.sh.d){if(lastSh===null)lastSh=d.sh.n;else if(d.sh.n!==lastSh){lastSh=d.sh.n;tr(d.sh.o,d.sh.d,45);snd(240,.06,.03)}}
if(st=='play'&&typeof d.bl=='string'){const cur=d.bl.split(',');for(const tk of cur){if(!tk||seenB.has(tk))continue;seenB.add(tk);const a=tk.split('|').map(Number);placeRemote({t:a[0],x:a[1],z:a[2],k:a[3],sx:a[4],sz:a[5],ax:!!a[6]})}for(const tk of [...seenB])if(!cur.includes(tk)){const p=BP.find(q=>q.tok==tk&&q.rem);if(p)killP(p);seenB.delete(tk)}}}}}}
// gold, shop, derde persoon, obby
let GOLD=0,tp=false;const OWN=Array.from({length:50},(_,i)=>i<4?1:0),INV=[0,1,2,3],PR=[],SN=['SMG','Burst','Marksman','Minigun'],SH=[];let SO=false,UN='',SKN=0;const SKO=Array.from({length:12},(_,i)=>i<1?1:0);
try{const s=JSON.parse(localStorage.getItem('shootmasters')||'{}');if(typeof s.g=='number')GOLD=s.g;if(Array.isArray(s.o))s.o.forEach((v,i)=>{if(i<50&&v)OWN[i]=1});if(Array.isArray(s.v))s.v.forEach(i=>{if(OWN[i]&&!INV.includes(i))INV.push(i)});OWN.forEach((v,i)=>{if(v&&!INV.includes(i))INV.push(i)});if(typeof s.u=='string')UN=s.u;if(typeof s.k=='number'&&s.k>=0&&s.k<12)SKN=s.k;if(Array.isArray(s.sk))s.sk.forEach((v,i)=>{if(i<12&&v)SKO[i]=1});if(!SKO[SKN])SKN=0}catch(e){}
function saveG(){try{localStorage.setItem('shootmasters',JSON.stringify({g:GOLD,o:OWN,v:INV,u:UN,k:SKN,sk:SKO}))}catch(e){}}
function addGold(n){GOLD+=n;saveG()}
const SHW=SH.map((p,k)=>{const i=4+k,b=new T.Mesh(new T.CylinderGeometry(1,1.2,.8,24),new T.MeshStandardMaterial({color:0x3a2d12,metalness:.5,roughness:.4,emissive:0xffb300,emissiveIntensity:.15}));b.position.set(p[0],.4,p[1]);LB.add(b);const w=GM[i].clone();w.visible=true;w.scale.setScalar(2.2);w.position.set(p[0],1.7,p[1]);LB.add(w);const l=lab(SN[k]+' · '+PR[i]+' gold',3.4);l.position.set(p[0],3.2,p[1]);LB.add(l);return w});
const shb=lab('SHOP',6);shb.position.set(0,5.5,11.5);LB.add(shb);
function shopBuy(){if(st!='lobby')return;const x=P.x-LX,z=P.z;SH.forEach((p,k)=>{const i=4+k;if(Math.hypot(x-p[0],z-p[1])<1.8){if(OWN[i])return;if(GOLD<PR[i]){msg('Te weinig gold');setTimeout(()=>msg(''),1200);return}GOLD-=PR[i];OWN[i]=1;saveG();snd(900,.15,.07);msg('Gekocht: '+SN[k]+'!');setTimeout(()=>msg(''),1500)}})}
const pm=bm.clone();pm.rotation.set(0,0,0);pm.visible=false;pm.traverse(o=>{if(o.isMesh){o.material=o.material.clone();if(o.material.color.getHex()==0xd94a3d)o.material.color.set(0x3a7bd5)}});sc.add(pm);
let lbx=0,lbz=0,ph=0;function botAnim(dt){const v=Math.hypot(B.x-lbx,B.z-lbz)/Math.max(dt,.001);lbx=B.x;lbz=B.z;const a=Math.min(1,v/3);ph+=v*dt*1.7;LL.rotation.x=Math.sin(ph)*.7*a;RL.rotation.x=-LL.rotation.x}
const OBX=-300,OBY=20,OBL=700,CPS=[{x:OBX,y:OBY+.3,z:0}];let FIN=null,obT=0,obCP=0;
(function(){let x=OBX,y=OBY,z=0,pd=8;const lv=new T.Mesh(new T.PlaneGeometry(900,1100),new T.MeshBasicMaterial({color:0x7b2cff}));lv.rotation.x=-Math.PI/2;lv.position.set(OBX,1,-OBL/2);sc.add(lv);
function pf(px,py,pz,w,d,c){const m=new T.Mesh(new T.BoxGeometry(w,.6,d),new T.MeshStandardMaterial({color:c,roughness:.6}));m.position.set(px,py-.3,pz);sc.add(m);OB.push([px-w/2,py-.6,pz-d/2,px+w/2,py,pz+d/2])}
pf(x,y,z,8,8,0x3ad06a);
for(let i=1;-z<OBL;i++){const df=Math.min(1,i/60),gap=1.6+df+Math.random()*.6,cp=i%12==0,bm_=!cp&&i%7==3;let w=3.2-df*1.4,d=w;if(cp){w=d=7}else if(bm_){w=1.1;d=5+Math.random()*3}
z-=pd/2+gap+d/2;x=Math.max(OBX-6,Math.min(OBX+6,x+(Math.random()-.5)*2.4));y=Math.min(OBY+25,Math.max(OBY,y+[0,0,0,.4,-.4,.6][Math.floor(Math.random()*6)]));
pf(x,y,z,w,d,cp?0xffd24a:new T.Color().setHSL((i*.037)%1,.7,.55).getHex());if(cp)CPS.push({x,y:y+.3,z});pd=d}
z-=pd/2+3;pf(x,y,z,10,10,0xffc300);FIN={x,y:y+.3,z};const f=lab('FINISH',6);f.position.set(x,y+4,z);sc.add(f)})();
function toObby(){st='obby';setTheme(LT);obCP=0;const c=CPS[0];P.x=c.x;P.z=c.z;P.y=c.y;P.vy=0;P.yaw=0;P.pitch=0;mL=0;mR=0;$('lb').style.display='block';$('lv').style.display='block'}
function oupd(dt){const f=(K.KeyW?1:0)-(K.KeyS?1:0),r=(K.KeyD?1:0)-(K.KeyA?1:0),vx=-Math.sin(P.yaw)*f+Math.cos(P.yaw)*r,vz=-Math.cos(P.yaw)*f-Math.sin(P.yaw)*r,l=Math.hypot(vx,vz)||1,s=6.5*dt*(f||r?1:0);
mv(P,vx/l*s,vz/l*s,.4);const g0=gh(P);if(K.Space&&P.y<=g0+.02)P.vy=8.5;P.vy-=25*dt;P.y+=P.vy*dt;const gz=gh(P);if(P.y<=gz&&P.vy<=0){P.y=gz;P.vy=0}
if(P.y<12){const c=CPS[obCP];P.x=c.x;P.z=c.z;P.y=c.y;P.vy=0}
CPS.forEach((c,i)=>{if(i>obCP&&Math.hypot(P.x-c.x,P.z-c.z)<3.8&&P.y>c.y-1)obCP=i});
if(FIN&&Math.hypot(P.x-FIN.x,P.z-FIN.z)<5&&P.y>FIN.y-1.2&&performance.now()>obT){obT=performance.now()+4000;addGold(2);msg('Finish! +2 gold');setTimeout(()=>msg(''),1500);obCP=0;const c=CPS[0];P.x=c.x;P.z=c.z;P.y=c.y;P.vy=0}
cam.rotation.set(P.pitch,P.yaw,0,'YXZ');cam.getWorldDirection(fw);if(tp)cam.position.set(P.x-fw.x*3.2,P.y+1.9-fw.y*3.2,P.z-fw.z*3.2);else cam.position.set(P.x,P.y+1.7,P.z);
pm.visible=tp;pm.position.set(P.x,P.y,P.z);pm.rotation.y=P.yaw+Math.PI;fov=75;cam.fov=75;cam.updateProjectionMatrix();gun.visible=false;
$('gl').textContent='🏁 Obby '+Math.max(0,Math.min(100,Math.round(-P.z/OBL*100)))+'% · 🪙 '+GOLD+' · X = stoppen'}
// kraampje met verkoper + wapenwinkel
shb.visible=false;
function lab2(t,w){const k=document.createElement('canvas');k.width=512;k.height=96;const c=k.getContext('2d');c.fillStyle='rgba(255,250,230,.95)';c.fillRect(0,0,512,96);c.fillStyle='#222';c.font='bold 52px system-ui,sans-serif';c.textAlign='center';c.fillText(t,256,66);const s=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(k)}));s.scale.set(w,w*96/512,1);return s}
const SL=new T.Group();SL.position.set(9,0,-8);LB.add(SL);
const wd=new T.MeshStandardMaterial({color:0x8a5a2b,roughness:.7}),aw=new T.MeshStandardMaterial({map:tex(x=>{for(let i=0;i<8;i++){x.fillStyle=i%2?'#fff':'#d9382c';x.fillRect(i*32,0,32,256)}}),roughness:.8});
const cn=new T.Mesh(new T.BoxGeometry(4,1.1,1.3),wd);cn.position.set(0,.55,.2);SL.add(cn);
const bk=new T.Mesh(new T.BoxGeometry(4.4,3.2,.2),new T.MeshStandardMaterial({color:0x2a2018}));bk.position.set(0,1.6,-2);SL.add(bk);
const awn=new T.Mesh(new T.BoxGeometry(4.8,.15,3),aw);awn.position.set(0,3.3,-.2);awn.rotation.x=.18;SL.add(awn);
[-2.2,2.2].forEach(x=>{const p=new T.Mesh(new T.CylinderGeometry(.08,.08,3.3,8),wd);p.position.set(x,1.65,1.1);SL.add(p)});
const npc=bm.clone();npc.rotation.set(0,0,0);npc.position.set(0,0,-.9);npc.traverse(o=>{if(o.isMesh){o.material=o.material.clone();if(o.material.color.getHex()==0xd94a3d)o.material.color.set(0xd4a62a)}});SL.add(npc);
[0,1,2,3,4,5,6,7].forEach((id,k)=>{const w=GM[id].clone();w.visible=true;w.scale.setScalar(1.3);w.rotation.y=Math.PI/2;w.position.set(-1.8+k*.5,1.8+(k%2)*.7,-1.85);SL.add(w)});
const sgn=lab2('WAPENWINKEL',4.6);sgn.position.set(0,4.3,.2);SL.add(sgn);const npcB=lab2('Buy here weapons!',4.4);npcB.position.set(0,3,-.9);SL.add(npcB);
function stallAnim(n){npcB.position.y=3+Math.sin(n*3)*.1;npc.rotation.y=Math.sin(n*.8)*.35}
function renderShop(){$('sg').textContent='🪙 '+GOLD.toLocaleString('nl-NL')+' gold';$('sl').innerHTML=W.map((w,i)=>i<4?'':'<div class="it"><b>'+w.n+'</b><small>'+(w.cls||'')+' · schade '+((w.dmg*w.n_)|0)+' · mag '+w.mag+'</small><span>'+(OWN[i]?'✅':PR[i].toLocaleString('nl-NL')+' 🪙')+'</span><button data-i="'+i+'"'+(OWN[i]||GOLD<PR[i]?' disabled':'')+'>'+(OWN[i]?'Gekocht':'Koop')+'</button></div>').join('')}
$('sl').onclick=e=>{const i=+e.target.dataset.i;if(!(i>=0)||OWN[i]||GOLD<PR[i])return;GOLD-=PR[i];OWN[i]=1;INV.push(i);saveG();snd(900,.15,.07);renderShop()};
function openShop(){SO=true;$('shop').style.display='block';renderShop();try{document.exitPointerLock()}catch(e){}}
function closeShop(){SO=false;$('shop').style.display='none'}
$('sx').onclick=closeShop;
function shopE(){if(st!='lobby')return;if(SO){closeShop();return}if(Math.hypot(P.x-LX-9,P.z+8)<3.6)openShop()}
addEventListener('wheel',e=>{if(st!='play'||build)return;const k=INV.indexOf(wi),n=INV.length;wi=INV[(k+(e.deltaY>0?1:n-1))%n];rel=0;cd=.25});
// neon lobby, maps, startmenu
LB.children.forEach(o=>{if(o!==SL)o.visible=false});
let SM=false,MI=0,DI=1,ARC=-1;
const LT={sky:['#02030a','#0a1f4d'],fog:0x060c24,fn:45,ff:150,hemi:[0x6fa8ff,0x0b1230],hi:.9,sun:0x6f8fff,si:.35};
const MAPS=[
{n:'Neon City',sky:['#02030a','#12306e'],fog:0x070d26,floor:0x3b5bdb,fe:0x0a1a4a,wall:0x131c3a,neon:0x00e5ff,crate:[0x1b2b5c,0x3a1b66],hemi:[0x7aa8ff,0x0b1230],hi:.8,sun:0x8aa8ff,si:.5,lay:[[0,0,4,4,2.5],[-10,-8,3,6,2.5],[10,8,3,6,2.5],[-10,10,6,3,2.5],[10,-10,6,3,2.5],[0,-18,8,2,2.5],[0,18,8,2,2.5],[-20,0,2,8,2.5],[20,0,2,8,2.5],[-18,-18,4,4,2.5],[18,18,4,4,2.5],[18,-18,4,4,2.5],[-18,18,4,4,2.5]]},
{n:'Toxic Lab',sky:['#031208','#0e4a2c'],fog:0x04160c,floor:0x2f7a5a,fe:0x052a18,wall:0x0c2a1c,neon:0x39ff88,crate:[0x10382a,0x1a2e44],hemi:[0x7affc0,0x051a10],hi:.8,sun:0x9affd0,si:.5,lay:[[0,0,6,6,2],[-12,0,4,4,2.5],[12,0,4,4,2.5],[0,-12,3,3,3],[0,12,3,3,3],[-20,-12,5,3,2],[20,12,5,3,2],[-20,12,3,5,2],[20,-12,3,5,2],[-6,-20,3,3,2.5],[6,20,3,3,2.5],[6,-20,3,3,2.5],[-6,20,3,3,2.5]]},
{n:'IJsfort',sky:['#5f9fd8','#eaf6ff'],fog:0xdceaf5,floor:0xdff3ff,fe:0,wall:0x8fb0c8,neon:0x4de1ff,crate:[0xe6f6ff,0x9ccfe8],hemi:[0xeaf6ff,0x8fb0c8],hi:.8,sun:0xffffff,si:1,lay:[[-8,-6,16,1,3],[8,6,16,1,3],[-14,10,1,10,3],[14,-10,1,10,3],[0,0,3,3,2.5],[-22,-20,6,2,2.5],[22,20,6,2,2.5],[0,-22,10,1.5,2.5],[0,22,10,1.5,2.5],[-24,4,2,6,2.5],[24,-4,2,6,2.5]]},
{n:'Synthwave',sky:['#12002e','#6a1b9a'],fog:0x1a0638,floor:0x6a3bd6,fe:0x1a0838,wall:0x241046,neon:0xff3bd9,crate:[0x2a1456,0x0f2a5c],hemi:[0xc79aff,0x140a30],hi:.8,sun:0xb08aff,si:.5,lay:[[-8,-8,3,3,4],[8,-8,3,3,4],[-8,8,3,3,4],[8,8,3,3,4],[0,0,5,5,2],[-18,0,3,3,3],[18,0,3,3,3],[0,-16,3,3,3],[0,16,3,3,3],[-16,-20,6,2,2.5],[16,20,6,2,2.5],[16,-20,6,2,2.5],[-16,20,6,2,2.5]]}];
function setTheme(th){if(sc.background&&sc.background.dispose)sc.background.dispose();sc.background=tex(x=>{const g=x.createLinearGradient(0,0,0,256);g.addColorStop(0,th.sky[0]);g.addColorStop(1,th.sky[1]);x.fillStyle=g;x.fillRect(0,0,256,256)});sc.fog.color.set(th.fog);sc.fog.near=th.fn||35;sc.fog.far=th.ff||110;hl.color.set(th.hemi[0]);hl.groundColor.set(th.hemi[1]);hl.intensity=th.hi;dl.color.set(th.sun);dl.intensity=th.si}
function buildMap(i){const M=MAPS[i];ARO.forEach(b=>{const k=OB.indexOf(b);if(k>=0)OB.splice(k,1)});ARO.length=0;while(ARG.children.length)ARG.remove(ARG.children[0]);setTheme(M);fl.material.color.set(M.floor);fl.material.emissive.set(M.fe);fl.material.emissiveIntensity=.8;
[[0,-30.5,62,1],[0,30.5,62,1],[-30.5,0,1,62],[30.5,0,1,62]].forEach(w=>box(w[0],w[1],w[2],w[3],5,M.wall,0,M.neon));M.lay.forEach((c,k)=>box(c[0],c[1],c[2],c[3],c[4],M.crate[k%2],1,M.neon));ARC=i}
function mapFor(){const a=[MY,OPP].sort().join('');let h=0;for(const ch of a)h=(h*31+ch.charCodeAt(0))>>>0;return h%MAPS.length}
function renderSM(){$('mp').innerHTML=MAPS.map((m,i)=>'<button class="mc'+(i==MI?' on':'')+'" data-m="'+i+'" style="border-color:#'+m.neon.toString(16).padStart(6,'0')+'">'+m.n+'</button>').join('');document.querySelectorAll('#dfm button').forEach(b=>b.classList.toggle('on',+b.dataset.d==DI))}
function openSM(){SM=true;$('sm').style.display='block';try{document.exitPointerLock()}catch(e){}renderSM()}
$('sm').onclick=e=>{const t=e.target;if(t.dataset.m!=null){MI=+t.dataset.m;renderSM()}else if(t.dataset.d!=null){DI=+t.dataset.d;renderSM()}else if(t.id=='sgo'){SM=false;$('sm').style.display='none';D=DF[DI];dI=DI;ON=false;SIDE=1;newGame()}else if(t.id=='scn'){SM=false;$('sm').style.display='none';P.z=Math.min(P.z+3,12)}};
const NL=new T.Group();LB.add(NL);
const gt=tex(x=>{x.fillStyle='#050a1a';x.fillRect(0,0,256,256);x.strokeStyle='rgba(0,217,255,.75)';x.lineWidth=2;for(let i=0;i<=256;i+=32){x.beginPath();x.moveTo(i,0);x.lineTo(i,256);x.moveTo(0,i);x.lineTo(256,i);x.stroke()}x.strokeStyle='rgba(180,76,255,.35)';x.lineWidth=1;for(let i=16;i<256;i+=32){x.beginPath();x.moveTo(i,0);x.lineTo(i,256);x.stroke()}});gt.wrapS=gt.wrapT=T.RepeatWrapping;gt.repeat.set(3,3);
const nf=new T.Mesh(new T.CylinderGeometry(15,15,.4,64),new T.MeshStandardMaterial({map:gt,emissiveMap:gt,emissive:0x2a7fff,emissiveIntensity:.9,roughness:.3,metalness:.6}));nf.position.y=-.2;NL.add(nf);
function ring(r,c,t){const m=new T.Mesh(new T.TorusGeometry(r,t,8,90),new T.MeshBasicMaterial({color:c}));m.rotation.x=Math.PI/2;m.position.y=.03;NL.add(m)}ring(14.8,0x00e5ff,.14);ring(11,0xb44cff,.07);ring(4,0x00e5ff,.07);
for(let i=0;i<12;i++){const a=i/12*Math.PI*2,c=i%2?0xb44cff:0x00e5ff,x=Math.cos(a)*16,z=Math.sin(a)*16,p=new T.Mesh(new T.BoxGeometry(.9,7,.9),new T.MeshStandardMaterial({color:0x0b1226,metalness:.6,roughness:.4}));p.position.set(x,3.5,z);NL.add(p);const s=new T.Mesh(new T.BoxGeometry(.18,6.4,.18),new T.MeshBasicMaterial({color:c}));s.position.set(x*.97,3.5,z*.97);NL.add(s);if(i%6==0){const L=new T.PointLight(c,.6,12);L.position.set(x*.9,5,z*.9);NL.add(L)}}
const wt=tex(x=>{x.fillStyle='#070b18';x.fillRect(0,0,256,256);for(let i=0;i<120;i++){x.fillStyle=['#00e5ff','#b44cff','#ffe27a','#3a7bff'][i%4];x.globalAlpha=.4+Math.random()*.6;x.fillRect(Math.floor(Math.random()*16)*16+3,Math.floor(Math.random()*16)*16+3,8,10)}x.globalAlpha=1});
for(let i=0;i<28;i++){const a=i/28*Math.PI*2+Math.random()*.1,r=34+Math.random()*14,h=10+Math.random()*28,w=4+Math.random()*5,b=new T.Mesh(new T.BoxGeometry(w,h,w),new T.MeshStandardMaterial({color:0x0c1228,map:wt,emissiveMap:wt,emissive:0xffffff,emissiveIntensity:.8}));b.position.set(Math.cos(a)*r,h/2-1,Math.sin(a)*r);NL.add(b)}
function neon(t,w,col){const k=document.createElement('canvas');k.width=1024;k.height=192;const c=k.getContext('2d');c.font='bold 120px system-ui,sans-serif';c.textAlign='center';c.shadowColor=col;c.shadowBlur=40;c.fillStyle=col;c.fillText(t,512,140);c.shadowBlur=14;c.fillStyle='#fff';c.fillText(t,512,140);const s=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(k),transparent:true}));s.scale.set(w,w*192/1024,1);return s}
const ban=neon('SHOOTMASTERS',16,'#00e5ff');ban.position.set(0,10,-13);NL.add(ban);
const PD=[];function portal(x,z,c,t){const m=new T.MeshBasicMaterial({color:c}),g=new T.Group();g.position.set(x,0,z);NL.add(g);
[[-2,2.5,.35,5,.35],[2,2.5,.35,5,.35],[0,5.15,4.7,.35,.35]].forEach(a=>{const b=new T.Mesh(new T.BoxGeometry(a[2],a[3],a[4]),m);b.position.set(a[0],a[1],0);g.add(b)});
const d=new T.Mesh(new T.CircleGeometry(2.1,40),new T.MeshBasicMaterial({color:c,transparent:true,opacity:.35,side:T.DoubleSide,blending:T.AdditiveBlending,depthWrite:false}));d.position.y=2.6;g.add(d);PD.push(d);
const r=new T.Mesh(new T.RingGeometry(1.6,2.3,40),new T.MeshBasicMaterial({color:c,side:T.DoubleSide}));r.rotation.x=-Math.PI/2;r.position.y=.04;g.add(r);
const s=neon(t,6,'#'+c.toString(16).padStart(6,'0'));s.position.set(0,6.4,0);g.add(s);const L=new T.PointLight(c,1.2,14);L.position.set(0,3,1);g.add(L)}
portal(-5.5,-11,0xb44cff,'ONLINE');portal(5.5,-11,0x00e5ff,'VS BOT');
const LW2=[];[[-11,-4],[-12.2,0],[-11,4],[-8.5,7.6]].forEach((p,i)=>{const b=new T.Mesh(new T.CylinderGeometry(1,1.2,.9,24),new T.MeshStandardMaterial({color:0x0b1226,metalness:.6,roughness:.4}));b.position.set(p[0],.45,p[1]);NL.add(b);const w=GM[i].clone();w.visible=true;w.scale.setScalar(2.4);w.position.set(p[0],1.9,p[1]);NL.add(w);LW2.push(w);const r=new T.Mesh(new T.TorusGeometry(1.15,.06,8,40),new T.MeshBasicMaterial({color:[0x00e5ff,0xb44cff,0x3a7bff,0x00ffa6][i]}));r.rotation.x=Math.PI/2;r.position.set(p[0],.92,p[1]);NL.add(r);const l=lab(LN[i],2.6);l.position.set(p[0],3.6,p[1]);NL.add(l)});
SL.position.set(11,0,2);SL.rotation.y=-Math.PI/2;aw.map=tex(x=>{for(let i=0;i<8;i++){x.fillStyle=i%2?'#0b1226':'#00b7ff';x.fillRect(i*32,0,32,256)}});aw.needsUpdate=true;npc.traverse(o=>{if(o.isMesh&&o.material.color.getHex()==0xd4a62a)o.material.color.set(0x19c3ff)});
function shopE(){if(st!='lobby')return;if(SO){closeShop();return}if(Math.hypot(P.x-LX-11,P.z-2)<4.4)openShop()}
function lupd(dt){if(SO||SM||UO)return;const f=(K.KeyW?1:0)-(K.KeyS?1:0),r=(K.KeyD?1:0)-(K.KeyA?1:0),vx=-Math.sin(P.yaw)*f+Math.cos(P.yaw)*r,vz=-Math.cos(P.yaw)*f-Math.sin(P.yaw)*r,l=Math.hypot(vx,vz)||1,s=6*dt*(f||r?1:0);
let nx=P.x-LX+vx/l*s,nz=P.z+vz/l*s;const d=Math.hypot(nx,nz);if(d>14){nx*=14/d;nz*=14/d}P.x=nx+LX;P.z=nz;P.y=0;
cam.rotation.set(P.pitch,P.yaw,0,'YXZ');cam.getWorldDirection(fw);if(tp)cam.position.set(P.x-fw.x*3.2,1.9-fw.y*3.2,P.z-fw.z*3.2);else cam.position.set(P.x,1.7,P.z);pm.visible=tp;pm.position.set(P.x,0,P.z);pm.rotation.y=P.yaw+Math.PI;fov=75;cam.fov=75;cam.updateProjectionMatrix();gun.visible=false;
const n=performance.now()/1000;LW2.forEach((w,i)=>w.rotation.y=n*1.2+i);PD.forEach((p,i)=>{p.scale.setScalar(1+Math.sin(n*3+i)*.05);p.material.opacity=.3+Math.sin(n*2+i)*.1});stallAnim(n);
const hh=Math.hypot(nx-11,nz-2)<4.2?'E = wapenwinkel openen':Math.hypot(nx-10.5,nz+6.5)<4.2?'E = skin shop openen':'';$('gl').textContent='🪙 '+GOLD.toLocaleString('nl-NL')+' gold'+(hh?' · '+hh:'');
if(Math.hypot(nx-5.5,nz+11)<2)openSM();else if(Math.hypot(nx+5.5,nz+11)<2&&!Q&&performance.now()>qT)joinQ()}
function glow(g,c){const m=new T.MeshBasicMaterial({color:c});[[0,1.12,.25,.8,.05,.02],[0,.92,.25,.8,.05,.02],[-.46,1.4,0,.26,.04,.32],[.46,1.4,0,.26,.04,.32],[0,1.5,-.2,.06,.3,.06]].forEach(a=>{const b=new T.Mesh(new T.BoxGeometry(a[3],a[4],a[5]),m);b.position.set(a[0],a[1],a[2]);g.add(b)})}
glow(pm,0x00e5ff);glow(bm,0xff3b5c);
// skins, gebruikersnaam, schonere spelers
let UO=false;const h6=c=>c.toString(16).padStart(6,'0');
const SKINS=[
{n:'Neon Blauw',body:0x1f3f8a,suit:0x14203a,helm:0x1b2540,acc:0x00e5ff,skin:0xf0c8a0},
{n:'Magenta Storm',body:0x5a1b70,suit:0x261030,helm:0x2a1238,acc:0xff3bd9,skin:0xe8b898},
{n:'Toxic Groen',body:0x14503a,suit:0x0c2a1e,helm:0x0f3a2a,acc:0x39ff88,skin:0xd8b894},
{n:'Zilver Ridder',body:0x9aa7b8,suit:0x5a6678,helm:0xc8d2e0,acc:0xffffff,skin:0xf0c8a0},
{n:'Zwarte Ops',body:0x1a1c22,suit:0x0e0f13,helm:0x15171c,acc:0xff2d55,skin:0xc89c7a},
{n:'IJskoning',body:0xcfe9ff,suit:0x7fa8c8,helm:0xe8f6ff,acc:0x4de1ff,skin:0xf6d8c0},
{n:'Violet Phantom',body:0x3a1b66,suit:0x1c0e36,helm:0x2a1450,acc:0xb44cff,skin:0xd8b8e8},
{n:'Goud Elite',body:0xb8902a,suit:0x6a5216,helm:0xe0b84a,acc:0xfff0a0,skin:0xf0c8a0},
{n:'Rood Commando',body:0x7a1620,suit:0x3a0a10,helm:0x4a0e16,acc:0xff4d4d,skin:0xd8a888},
{n:'Hologram',body:0x103848,suit:0x082230,helm:0x0c2a38,acc:0x7ffcff,skin:0xc8f0f8},
{n:'Diamant',body:0x7fe9ff,suit:0x3a9ac0,helm:0xc8f6ff,acc:0xffffff,skin:0xf6e0d0},
{n:'Legendarisch',body:0x1a1030,suit:0x0c0818,helm:0x241448,acc:0xffd84a,skin:0xf0c8a0}];
const SP=[0,25,50,100,150,250,400,800,1500,3000,6000,12000],BOTSK={body:0x8a1c3c,suit:0x2a1018,helm:0x24141a,acc:0xff3b5c,skin:0xd8b090};
function buildChar(g,s,name){while(g.children.length)g.remove(g.children[0]);
const M=(c)=>new T.MeshStandardMaterial({color:c,roughness:.55,metalness:.25}),b=M(s.body),u=M(s.suit),h=M(s.helm),d=M(0x151922),a=new T.MeshBasicMaterial({color:s.acc}),k=new T.MeshStandardMaterial({color:s.skin,roughness:.8});
const add=(geo,m,x,y,z,p)=>{const o=new T.Mesh(geo,m);o.position.set(x,y,z);o.castShadow=true;(p||g).add(o);return o};
function leg(x){const p=new T.Group();p.position.set(x,.78,0);g.add(p);add(BX(.24,.46,.26),u,0,-.23,0,p);add(BX(.26,.34,.28),b,0,-.6,.01,p);add(BX(.28,.14,.4),d,0,-.7,.07,p);add(BX(.27,.03,.3),a,0,-.5,.02,p);return p}
g.userData.L=leg(-.17);g.userData.R=leg(.17);
add(BX(.5,.18,.34),u,0,.85,0);add(BX(.62,.62,.38),b,0,1.22,0);add(BX(.5,.05,.4),a,0,1.08,.01);add(BX(.5,.05,.4),a,0,1.34,.01);add(BX(.34,.28,.06),d,0,1.24,.2);
add(CY(.1,.1),k,0,1.58,0);add(new T.SphereGeometry(.2,16,14),k,0,1.72,0);add(new T.SphereGeometry(.23,16,12,0,6.283,0,1.75),h,0,1.74,0);add(BX(.3,.07,.08),a,0,1.72,.19);
add(BX(.2,.34,.12),d,0,1.25,-.26);add(BX(.05,.22,.04),a,0,1.3,-.33);
[-1,1].forEach(q=>add(BX(.22,.1,.3),h,q*.4,1.5,0));
add(BX(.17,.5,.17),b,-.4,1.2,0);add(BX(.15,.12,.15),d,-.4,.92,0);
add(BX(.17,.5,.17),b,.36,1.3,.22).rotation.x=-1.25;add(BX(.15,.12,.15),d,.34,1.2,.45);
add(BX(.07,.1,.5),d,.34,1.2,.52);add(CY(.015,.3),d,.34,1.22,.9).rotation.x=Math.PI/2;add(BX(.075,.02,.3),a,.34,1.26,.52);
if(name){const t=lab2(name,2.4);t.position.y=2.3;g.add(t)}return g}
function botAnim(dt){const v=Math.hypot(B.x-lbx,B.z-lbz)/Math.max(dt,.001);lbx=B.x;lbz=B.z;const a=Math.min(1,v/3),L=bm.userData.L,R=bm.userData.R;ph+=v*dt*1.7;if(L&&R){L.rotation.x=Math.sin(ph)*.7*a;R.rotation.x=-L.rotation.x}}
buildChar(bm,BOTSK,'BOT');bm.userData.sk='bot';buildChar(pm,SKINS[SKN]);buildChar(npc,SKINS[7]);
function showName(){$('nm').textContent='👤 '+(UN||'?')}showName();
function openUN(){UO=true;$('un').style.display='block';$('ui').value=UN;try{document.exitPointerLock()}catch(e){}setTimeout(()=>$('ui').focus(),50)}
$('uok').onclick=()=>{const v=$('ui').value.trim();if(!/^[\p{L}\p{N} _.\-]{2,14}$/u.test(v)){$('uer').textContent='2-14 tekens: letters, cijfers, spatie, _ . -';return}UN=v;saveG();UO=false;$('un').style.display='none';$('uer').textContent='';showName()};
$('ui').onkeydown=e=>{if(e.key=='Enter')$('uok').click()};$('chn').onclick=openUN;
function renderSkins(){$('ssg').textContent='🪙 '+GOLD.toLocaleString('nl-NL')+' gold';$('ssl').innerHTML=SKINS.map((s,i)=>'<div class="it"><b><span class="chip" style="background:#'+h6(s.body)+'"></span><span class="chip" style="background:#'+h6(s.acc)+'"></span>'+s.n+'</b><small>'+(SKO[i]?'Van jou':'')+'</small><span>'+(SKO[i]?(SKN==i?'✅ aan':''):SP[i].toLocaleString('nl-NL')+' 🪙')+'</span><button data-i="'+i+'"'+((SKO[i]&&SKN==i)||(!SKO[i]&&GOLD<SP[i])?' disabled':'')+'>'+(SKO[i]?'Kies':'Koop')+'</button></div>').join('')}
$('ssl').onclick=e=>{const i=+e.target.dataset.i;if(!(i>=0))return;if(!SKO[i]){if(GOLD<SP[i])return;GOLD-=SP[i];SKO[i]=1;snd(900,.15,.07)}SKN=i;saveG();buildChar(pm,SKINS[SKN]);renderSkins()};
function openSkins(){SO=true;$('ssh').style.display='block';renderSkins();try{document.exitPointerLock()}catch(e){}}
function closeShop(){SO=false;$('shop').style.display='none';$('ssh').style.display='none'}$('ssx').onclick=closeShop;
function shopE(){if(st!='lobby')return;if(SO){closeShop();return}const x=P.x-LX,z=P.z;if(Math.hypot(x-11,z-2)<4.4)openShop();else if(Math.hypot(x-10.5,z+6.5)<4.4)openSkins()}
// skin kraampje + etalagepoppen
const S2=new T.Group();S2.position.set(10.5,0,-6.5);S2.rotation.y=-Math.PI/2;LB.add(S2);
const c2=new T.Mesh(new T.BoxGeometry(4,1.1,1.3),new T.MeshStandardMaterial({color:0x0b1226,metalness:.5,roughness:.4}));c2.position.set(0,.55,.2);S2.add(c2);
const c3=new T.Mesh(new T.BoxGeometry(4,.06,1.3),new T.MeshBasicMaterial({color:0xff3bd9}));c3.position.set(0,1.12,.2);S2.add(c3);
const bk2=new T.Mesh(new T.BoxGeometry(4.4,3.2,.2),new T.MeshStandardMaterial({color:0x140a30}));bk2.position.set(0,1.6,-2);S2.add(bk2);
const aw2=new T.Mesh(new T.BoxGeometry(4.8,.15,3),new T.MeshStandardMaterial({map:tex(x=>{for(let i=0;i<8;i++){x.fillStyle=i%2?'#140a30':'#ff3bd9';x.fillRect(i*32,0,32,256)}}),roughness:.8}));aw2.position.set(0,3.3,-.2);aw2.rotation.x=.18;S2.add(aw2);
[-2.2,2.2].forEach(x=>{const p=new T.Mesh(new T.CylinderGeometry(.08,.08,3.3,8),new T.MeshBasicMaterial({color:0xff3bd9}));p.position.set(x,1.65,1.1);S2.add(p)});
const n2=new T.Group();n2.position.set(0,0,-.9);buildChar(n2,SKINS[1]);S2.add(n2);
const sg2=lab2('SKIN SHOP',4.2);sg2.position.set(0,4.3,.2);S2.add(sg2);const nb2=lab2('Nieuwe skins hier!',4.2);nb2.position.set(0,3,-.9);S2.add(nb2);
[2,5,6].forEach((id,k)=>{const m=new T.Group();buildChar(m,SKINS[id]);m.position.set(7.4,.25,-9-k*0+(-4.5+k*2.4));m.rotation.y=-Math.PI/2;LB.add(m);const pl=new T.Mesh(new T.CylinderGeometry(.6,.7,.25,20),new T.MeshBasicMaterial({color:SKINS[id].acc}));pl.position.set(7.4,.12,-9+(-4.5+k*2.4));LB.add(pl)});
// hartjes
const hs=new T.Shape();hs.moveTo(.25,.25);hs.bezierCurveTo(.25,.25,.2,0,0,0);hs.bezierCurveTo(-.3,0,-.3,.35,-.3,.35);hs.bezierCurveTo(-.3,.55,-.15,.77,.25,.95);hs.bezierCurveTo(.6,.77,.8,.55,.8,.35);hs.bezierCurveTo(.8,.35,.8,0,.5,0);hs.bezierCurveTo(.35,0,.25,.25,.25,.25);
const hg=new T.ExtrudeGeometry(hs,{depth:.25,bevelEnabled:true,bevelSize:.05,bevelThickness:.05,bevelSegments:3});hg.center();hg.rotateZ(Math.PI);hg.scale(.7,.7,.7);
const hm=new T.MeshStandardMaterial({color:0x2ee66b,emissive:0x17b552,emissiveIntensity:.9,roughness:.3});
const H=[[-14,0],[14,0],[0,-10],[0,10]].map(p=>{const g=new T.Group(),m=new T.Mesh(hg,hm);m.castShadow=true;m.position.y=1;const r=new T.Mesh(new T.RingGeometry(.55,.75,32),new T.MeshBasicMaterial({color:0x2ee66b,transparent:true,opacity:.7,side:T.DoubleSide}));r.rotation.x=-Math.PI/2;r.position.y=.03;const L=new T.PointLight(0x2ee66b,.9,7);L.position.y=1;g.add(m,r,L);g.position.set(p[0],0,p[1]);sc.add(g);return{g,m,x:p[0],z:p[1],t:0}});
function hearts(dt){const n=performance.now()/1000;for(const h of H){if(h.t>0){h.t-=dt;h.g.visible=false;continue}h.g.visible=true;h.m.rotation.y=n*2;h.m.position.y=1+Math.sin(n*3)*.15;
if(P.hp<100&&Math.hypot(P.x-h.x,P.z-h.z)<1.2){P.hp=Math.min(100,P.hp+35);h.t=15;snd(700,.12,.06);snd(1050,.2,.05);heal()}
else if(!ON&&B.hp<100&&Math.hypot(B.x-h.x,B.z-h.z)<1.2){B.hp=Math.min(100,B.hp+35);h.t=15}}}
// wapens
const W=[{n:'Geweer',dmg:14,rate:.1,sp:.02,n_:1,mag:30,rl:1.6,auto:1,range:90,snd:520},
{n:'Shotgun',dmg:11,rate:.85,sp:.07,n_:8,mag:6,rl:2,auto:0,range:28,snd:200},
{n:'Sniper',dmg:90,rate:1.3,sp:.004,n_:1,mag:5,rl:2.2,auto:0,range:200,snd:140},
{n:'Revolver',dmg:45,rate:.5,sp:.012,n_:1,mag:6,rl:1.8,auto:0,range:90,snd:300},{n:'SMG',dmg:9,rate:.06,sp:.035,n_:1,mag:35,rl:1.4,auto:1,range:60,snd:700},{n:'Burst',dmg:20,rate:.13,sp:.014,n_:1,mag:24,rl:1.6,auto:0,range:100,snd:420},{n:'Marksman',dmg:38,rate:.35,sp:.006,n_:1,mag:12,rl:2,auto:0,range:160,snd:180},{n:'Minigun',dmg:8,rate:.045,sp:.05,n_:1,mag:120,rl:3.2,auto:1,range:70,snd:160}];
// 50 wapens: 42 extra, procedureel gebouwd met modellen
(function(){
const CL=[['Pistol',16,.22,.015,1,15,1.2,0,60,420],['SMG',9,.06,.035,1,35,1.4,1,60,700],['AR',14,.1,.02,1,30,1.6,1,90,520],['Shotgun',10,.8,.07,7,6,2,0,28,200],['DMR',36,.35,.006,1,12,2,0,160,180],['Sniper',85,1.2,.003,1,5,2.4,0,200,140],['LMG',12,.08,.04,1,100,3.4,1,80,300],['Burst',19,.14,.014,1,24,1.6,0,100,420]];
const NM='Rookie Scout Patrol Viper Falcon Raven Cobra Mamba Hornet Wasp Lynx Puma Jaguar Panther Wolf Bear Orca Shark Kraken Titan Atlas Orion Nova Comet Pulsar Quasar Vortex Cyclone Tempest Blizzard Inferno Magma Onyx Obsidian Phantom Spectre Reaper Warden Sentinel Paladin Valkyrie Dragon'.split(' '),SKS=[sk0,sk1,sk2,sk3,skA,skB,skC],LN={Pistol:.22,SMG:.34,AR:.5,Shotgun:.5,DMR:.5,Sniper:.56,LMG:.52,Burst:.46};
function mkg(c,m,t,i){const g=new T.Group(),len=LN[c],bl=len*.8;
part(g,BX(.07,c=='Pistol'?.12:.1,len),m,0,0,0);part(g,CY(c=='LMG'?.026:c=='Shotgun'?.03:.017,bl),dk,0,.01,-len/2-bl/2+.05,Math.PI/2);
if(c=='Pistol'){part(g,BX(.05,.14,.06),m,0,-.11,.09,.2)}else{part(g,BX(.06,.1,.18),m,0,-.01,len/2+.1);part(g,BX(.045,.1,.05),dk,0,-.1,.1);
if(c=='SMG'||c=='Burst'||c=='AR')part(g,BX(.04,.17,.06),dk,0,-.13,-.03);
if(c=='LMG'){part(g,BX(.1,.1,.14),dk,0,-.12,-.02);part(g,BX(.012,.1,.012),dk,-.04,-.1,-len/2-bl);part(g,BX(.012,.1,.012),dk,.04,-.1,-len/2-bl)}
if(c=='Shotgun')part(g,BX(.09,.07,.2),m,0,-.05,-len/2-.05);
if(c=='DMR'||c=='Sniper')part(g,CY(c=='Sniper'?.032:.025,.2),dk,0,.1,-.05,Math.PI/2);
if(c=='AR'||c=='Burst'||c=='SMG')part(g,BX(.03,.03,.12),dk,0,.07,-.02)}
if(t>.5)part(g,BX(.074,.01,len*.6),new T.MeshBasicMaterial({color:new T.Color().setHSL((i*.07)%1,.9,.55)}),0,.035,0);
g.visible=false;gun.add(g);GM.push(g);return -len/2-bl-.05}
for(let i=8;i<49;i++){const k=CL[(i-8)%8],t=(i-8)/41,m=1+t*.9,f=1-t*.25;W.push({n:NM[i-8]+' '+k[0],cls:k[0],dmg:+(k[1]*m).toFixed(1),rate:+(k[2]*f).toFixed(3),sp:k[3],n_:k[4],mag:k[5],rl:k[6],auto:k[7],range:k[8],snd:k[9],mz:mkg(k[0],SKS[i%7],t,i),kk:k[0]=='Shotgun'||k[0]=='Sniper'?.15:k[0]=='Pistol'?.06:.05})}
const mg=new T.Group();part(mg,BX(.12,.14,.5),skC,0,0,0);part(mg,CY(.04,.55),dk,0,.02,-.5,Math.PI/2);part(mg,CY(.085,.16),steel,0,-.15,0,Math.PI/2);part(mg,BX(.09,.1,.24),skC,0,-.01,.38);part(mg,BX(.014,.14,.014),dk,-.06,-.12,-.7);part(mg,BX(.014,.14,.014),dk,.06,-.12,-.7);part(mg,BX(.16,.02,.5),new T.MeshBasicMaterial({color:0xffd24a}),0,.075,0);mg.visible=false;gun.add(mg);GM.push(mg);
W.push({n:'Machine Gun',cls:'MG',dmg:20,rate:.04,sp:.03,n_:1,mag:200,rl:4,auto:1,range:110,snd:150,mz:-.85,kk:.05});
const MZ=[-.58,-.72,-.8,-.4,-.4,-.62,-.78,-.68],KK=[.05,.16,.14,.12,.03,.07,.1,.02],CS=['AR','Shotgun','Sniper','Pistol','SMG','Burst','DMR','Minigun'];
W.forEach((w,i)=>{if(i<8){w.mz=MZ[i];w.kk=KK[i];w.cls=CS[i]}PR[i]=i<4?0:+(10*Math.pow(200000,(i-4)/45)).toPrecision(2)});
})();
const DF=[{sp:.09,int:.4,dmg:7,react:.6,speed:3.5},{sp:.05,int:.26,dmg:8,react:.4,speed:4.5},{sp:.03,int:.17,dmg:10,react:.22,speed:5.5}];
let D=DF[1],dI=1;
// wiskunde
const ov=(p,r,b)=>p.y+.6<b[4]&&p.y+1.8>b[1]&&p.x>b[0]-r&&p.x<b[3]+r&&p.z>b[2]-r&&p.z<b[5]+r;
function mv(p,dx,dz,r){p.x+=dx;for(const b of OB)if(ov(p,r,b))p.x=dx>0?b[0]-r:b[3]+r;p.z+=dz;for(const b of OB)if(ov(p,r,b))p.z=dz>0?b[2]-r:b[5]+r}
function rb(o,d,b){let t0=0,t1=1e9;for(let i=0;i<3;i++){const oi=o[i],di=d[i];if(Math.abs(di)<1e-9){if(oi<b[i]||oi>b[i+3])return 1e9}else{let a=(b[i]-oi)/di,c=(b[i+3]-oi)/di;if(a>c){const t=a;a=c;c=t}t0=Math.max(t0,a);t1=Math.min(t1,c);if(t0>t1)return 1e9}}return t0}
const trs=[];
function tr(o,d,t,vo){const g=new T.BufferGeometry().setFromPoints([new T.Vector3(o[0],o[1]-(vo||0),o[2]),new T.Vector3(o[0]+d[0]*t,o[1]+d[1]*t,o[2]+d[2]*t)]);const l=new T.Line(g,new T.LineBasicMaterial({color:0x7ff6ff}));sc.add(l);trs.push([l,.06])}
function fire(o,dir,w,sp,tb,vo){let tot=0,hit=0,head=0;
for(let i=0;i<w.n_;i++){const d=new T.Vector3(dir.x+(Math.random()-.5)*sp*2,dir.y+(Math.random()-.5)*sp*2,dir.z+(Math.random()-.5)*sp*2).normalize(),da=[d.x,d.y,d.z];
let to=1e9;for(const b of OB)to=Math.min(to,rb(o,da,b));const tt=rb(o,da,tb),rg=Math.min(to,w.range);
if(tt<rg){hit=1;const hd=o[1]+da[1]*tt>tb[1]+1.45;if(hd)head=1;tot+=w.dmg*(hd?2:1);tr(o,da,tt,vo)}else tr(o,da,Math.min(rg,60),vo)}
return{hit,head,tot}}
let ac;function snd(f,d,v){try{ac=ac||new AudioContext();const o=ac.createOscillator(),g=ac.createGain();o.type='square';o.frequency.value=f;g.gain.setValueAtTime(v,ac.currentTime);g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+d)}catch(e){}}
// spel
const P={x:0,y:0,z:24,vy:0,hp:100,yaw:0,pitch:0},B={x:0,y:0,z:-24,hp:100,t:0,sd:1,cd:1,react:.4};
let cnt=0,st='lobby',ps=0,bs=0,rn=0,tm=0,wi=0,ammo=[],cd=0,rel=0,kick=0,trig=0,mL=0,mR=0,fov=75;const K={};
function msg(t){$('msg').textContent=t}
function startRound(){rn++;P.x=0;P.z=24*SIDE;P.y=0;P.vy=0;P.hp=100;P.yaw=SIDE>0?0:Math.PI;P.pitch=0;B.x=0;B.z=-24*SIDE;B.y=0;B.hp=100;DD=0;lastDD=0;B.cd=1;B.react=D.react;bm.visible=true;bm.rotation.x=0;ammo=W.map(w=>w.mag);rel=0;cd=.3;st='count';cnt=3;mL=0;mR=0;trig=0;H.forEach(h=>h.t=0);clearB();bm.position.set(B.x,0,B.z);bm.rotation.y=0;cam.position.set(P.x,1.7,P.z);cam.rotation.set(0,0,0,'YXZ');msg('3');snd(500,.15,.06)}
function end(win){st='between';tm=2.2;win?ps++:bs++;msg(win?'Ronde gewonnen!':'Ronde verloren');if(!win)bm.visible=true;else bm.rotation.x=-1.4;
if(ps>=5||bs>=5){st='over';const won=ps>=5,gg=won?(ON?100:5):1;addGold(gg);msg((won?'Jij wint de duel! 🏆':ON?'Je verliest':'De bot wint')+' +'+gg+' gold');setTimeout(toLobby,1800)}}
function newGame(){buildMap(ON?mapFor():MI);if(!ON&&bm.userData.sk!=='bot'){buildChar(bm,BOTSK,'BOT');bm.userData.sk='bot'}ps=bs=rn=0;$('lb').style.display='none';$('lv').style.display='block';['top','bl','br','cross'].forEach(i=>$(i).style.display='');startRound();try{$('c').requestPointerLock()}catch(e){}}
$('go').onclick=newGame;
document.querySelectorAll('#df button').forEach(b=>b.onclick=()=>{document.querySelectorAll('#df button').forEach(x=>x.classList.remove('on'));b.classList.add('on');D=DF[+b.dataset.d]});
const cv=$('c');
addEventListener('mousedown',e=>{if(e.target.tagName=='BUTTON'||e.target.tagName=='INPUT'||SO||SM||UO)return;if(st!='play'&&st!='lobby'&&st!='obby')return;if(document.pointerLockElement!==cv){try{cv.requestPointerLock()}catch(_){}}if(e.button==0){mL=1;trig=1}if(e.button==2)mR=1});
addEventListener('mouseup',e=>{if(e.button==0)mL=0;if(e.button==2)mR=0});
addEventListener('contextmenu',e=>e.preventDefault());
addEventListener('mousemove',e=>{if(st!='play'&&st!='lobby'&&st!='obby')return;if(document.pointerLockElement===cv||mL||mR){const s=fov<60?.0009:.0022;P.yaw-=e.movementX*s;P.pitch=Math.max(-1.5,Math.min(1.5,P.pitch-e.movementY*s))}});
addEventListener('keydown',e=>{if(e.target&&e.target.tagName=='INPUT')return;if(e.code=='Tab')e.preventDefault();K[e.code]=1;if(e.code=='KeyX'||(e.code=='KeyL'&&st=='obby'))cancelQ();if(e.code=='KeyP')tp=!tp;if(e.code=='KeyE')shopE();if(e.code=='Escape'&&SO)closeShop();if(st!='play')return;if(e.code=='KeyL'){toLobby();return}if(e.code=='KeyG'){brkNear();return}if(e.code=='Tab'){if(!e.repeat){build=!build;mL=0;trig=0}return}if(e.code>='Digit1'&&e.code<='Digit8'){if(build){if(e.code<='Digit3')bt=+e.code.slice(5)}else{const n=INV[+e.code.slice(5)-1];if(n!=null){wi=n;rel=0;cd=.25}}}if(e.code=='KeyR'&&!build)reload();if(e.code=='Space')e.preventDefault()});
addEventListener('keyup',e=>K[e.code]=0);
function reload(){if(rel<=0&&ammo[wi]<W[wi].mag)rel=W[wi].rl}
function flash(c){const x=$('cross');x.className=c;setTimeout(()=>x.className='',110)}
function hurt(){const v=$('vg');v.style.opacity=1;setTimeout(()=>v.style.opacity=0,200)}
function heal(){const v=$('vg');v.style.boxShadow='inset 0 0 120px 30px rgba(40,220,100,.6)';v.style.opacity=1;setTimeout(()=>{v.style.opacity=0;setTimeout(()=>v.style.boxShadow='',260)},250)}
const fw=new T.Vector3();
function update(dt){
// speler
hearts(dt);bupd(dt);const sp=(mR&&wi==2?3:6.5)*dt,f=(K.KeyW?1:0)-(K.KeyS?1:0),r=(K.KeyD?1:0)-(K.KeyA?1:0);
let vx=-Math.sin(P.yaw)*f+Math.cos(P.yaw)*r,vz=-Math.cos(P.yaw)*f-Math.sin(P.yaw)*r;const l=Math.hypot(vx,vz)||1;
mv(P,vx/l*sp*(f||r?1:0),vz/l*sp*(f||r?1:0),.4);
const g0=gh(P);if(K.Space&&P.y<=g0+.02)P.vy=8.5;P.vy-=25*dt;P.y+=P.vy*dt;const gz=gh(P);if(P.y<=gz&&P.vy<=0){P.y=gz;P.vy=0}
cam.rotation.set(P.pitch+kick*.4,P.yaw,0,'YXZ');
if(tp){cam.getWorldDirection(fw);const oo=[P.x,P.y+1.7,P.z],dd_=[-fw.x,-fw.y,-fw.z];let t=3.2;for(const b of OB)t=Math.min(t,rb(oo,dd_,b)-.3);t=Math.max(.4,t);cam.position.set(P.x-fw.x*t,P.y+1.9-fw.y*t,P.z-fw.z*t)}else cam.position.set(P.x,P.y+1.7,P.z);
pm.visible=tp;pm.position.set(P.x,P.y,P.z);pm.rotation.y=P.yaw+Math.PI;
fov+=((mR&&wi==2&&!build?28:75)-fov)*Math.min(1,dt*14);cam.fov=fov;cam.updateProjectionMatrix();gun.visible=!tp&&!build&&!(mR&&wi==2);GM.forEach((g,i)=>g.visible=i==wi);mf.position.z=W[wi].mz;
// schieten
cd-=dt;kick=Math.max(0,kick-dt*.9);gun.position.z=-.55+kick;mf.material.opacity=Math.max(0,mf.material.opacity-dt*20);
const w=W[wi];
if(rel>0){rel-=dt;if(rel<=0)ammo[wi]=w.mag}
else if(!build&&mL&&cd<=0&&(w.auto||trig)){trig=0;if(ammo[wi]>0){ammo[wi]--;cd=w.rate;kick=W[wi].kk;mf.material.opacity=1;snd(w.snd,.09,.06);cam.getWorldDirection(fw);
const ft=[P.x,P.y+1.7,P.z],q=fire(ft,fw,w,w.sp*(mR&&wi==2?0:1),[B.x-.35,B.y,B.z-.35,B.x+.35,B.y+1.8,B.z+.35],.15);
if(ON)netShot(ft,fw);if(q.hit){if(ON)DD+=q.tot;else B.hp-=q.tot;flash(q.head?'hd':'h');snd(900,.05,.05)}if(ammo[wi]==0)reload()}else reload()}
// bot
const dx=P.x-B.x,dz=P.z-B.z,dist=Math.hypot(dx,dz)||1,nx=dx/dist,nz=dz/dist;if(ON){bm.rotation.y=B.yaw;bm.position.set(B.x,B.y,B.z)}else{bm.rotation.y=Math.atan2(dx,dz);bm.position.set(B.x,B.y,B.z);
B.t-=dt;if(B.t<=0){B.sd=Math.random()<.5?-1:1;B.t=.5+Math.random()*1.2}
const o=[B.x,B.y+1.5,B.z],td=[dx/dist,(P.y+1.3-B.y-1.5)/dist,dz/dist];let blk=0;for(const b of OB)if(rb(o,td,b)<dist){blk=1;break}
const fwd=blk?1:dist>16?1:dist<7?-1:0,s=D.speed*dt;
mv(B,(nx*fwd*.8-nz*B.sd*(blk?.6:1))*s,(nz*fwd*.8+nx*B.sd*(blk?.6:1))*s,.4);B.y=gh(B);
if(!blk){B.react-=dt;B.cd-=dt;if(B.react<=0&&B.cd<=0){B.cd=D.int*(.8+Math.random()*.5);snd(260,.08,.035);
const q=fire(o,{x:td[0],y:td[1],z:td[2]},{n_:1,dmg:D.dmg,range:80},D.sp,[P.x-.35,P.y,P.z-.35,P.x+.35,P.y+1.8,P.z+.35],0);if(q.hit){P.hp-=q.tot;hurt()}}}else B.react=D.react;
}if(B.hp<=0)end(1);else if(P.hp<=0)end(0)}
function hud(){hud0();if(build){$('am').textContent=['','Schuine muur','Muur','Vloer'][bt];$('wn').innerHTML='<b>🔨 BOUWEN</b> (Tab = terug · rechtsklik = slopen)<br>'+['1 Schuin','2 Muur','3 Vloer'].map((s,i)=>i+1==bt?'<b>'+s+'</b>':s).join(' · ')}}function hud0(){$('sc').textContent=ps+' – '+bs;$('rd').textContent='Ronde '+rn+' · eerst tot 5 · '+(MAPS[ARC]?MAPS[ARC].n:'');$('eb').style.width=Math.max(0,B.hp)+'%';$('hb').style.width=Math.max(0,P.hp)+'%';$('hp').textContent=Math.max(0,Math.ceil(P.hp));
$('am').textContent=rel>0?'Herladen…':ammo[wi]+' / '+W[wi].mag;$('wn').innerHTML='🪙 '+GOLD+'<br>'+INV.slice(0,9).map((id,k)=>id==wi?'<b>'+(k+1)+' '+W[id].n+'</b>':(k+1)+' '+W[id].n).join(' · ')+(INV.indexOf(wi)>8?' · <b>'+W[wi].n+'</b>':'')+'<br>(scrollwiel = wapen wisselen)'}
toLobby();if(!UN)openUN();let last=performance.now();
(function loop(now){requestAnimationFrame(loop);const dt=Math.min(.05,(now-last)/1000);last=now;
if(st=='play')update(dt);else if(st=='count'){cnt-=dt;if(cnt<=0){st='play';msg('GO!');snd(900,.3,.07);setTimeout(()=>{if(st=='play')msg('')},700)}else{const n=String(Math.ceil(cnt));if($('msg').textContent!=n){msg(n);snd(500,.15,.06)}}}else if(st=='between'){tm-=dt;if(tm<=0)startRound()}
else if(st=='lobby')lupd(dt);else if(st=='obby')oupd(dt);else if(st=='menu'){cam.position.set(0,6,0);cam.rotation.set(-.2,now/4000,0,'YXZ')}
for(let i=trs.length-1;i>=0;i--){trs[i][1]-=dt;if(trs[i][1]<=0){sc.remove(trs[i][0]);trs[i][0].geometry.dispose();trs.splice(i,1)}}
netTick(dt);botAnim(dt);if(ammo.length)hud();R.render(sc,cam)})(last);
</script></body></html>
