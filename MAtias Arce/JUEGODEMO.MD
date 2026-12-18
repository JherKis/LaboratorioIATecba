<!DOCTYPE html>
<html lang="es"><head><meta charset="utf-8"><title>Niebla de Ceniza</title>
<meta name="claude:search" content="Juego de terror psicológico en primera persona hecho con Phaser 3. Exploras un pueblo cubierto de niebla, con casa y consultorio, inventario con cuadrícula, linterna, enemigos y guardado. Parecido a un survival horror clásico al estilo Silent Hill o Wolfenstein.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#0c0d0e;--pn:#17191b;--ln:#363a3d;--tx:#ece5d8;--mu:#a09b8e;--am:#e0a03a;--rd:#b8433a;color-scheme:dark}
*{box-sizing:border-box}html,body{margin:0;height:100%;background:#050606;color:var(--tx);font:15px Georgia,serif;overflow:hidden;user-select:none}
#g{position:fixed;inset:0}#g canvas{display:block}
.u{position:fixed;pointer-events:none;z-index:2}
#hl{left:max(16px,env(safe-area-inset-left));bottom:max(16px,env(safe-area-inset-bottom));width:min(220px,40vw)}
#hr{right:max(16px,env(safe-area-inset-right));bottom:max(16px,env(safe-area-inset-bottom));text-align:right}
.bar{height:6px;background:#1b1d1f;margin:5px 0;border:1px solid #2a2d2f}.bar i{display:block;height:100%;width:100%}
#qk{left:50%;bottom:max(14px,env(safe-area-inset-bottom));transform:translateX(-50%);display:flex;gap:5px}
.q{width:42px;height:42px;border:1px solid var(--ln);background:#101214cc;position:relative;color:var(--mu)}
.q b{position:absolute;left:3px;top:1px;font-size:10px;font-weight:400}.q svg{width:100%;height:100%;padding:7px}
#pr{left:50%;top:62%;transform:translateX(-50%);color:var(--am);text-shadow:0 1px 4px #000;text-align:center}
#nt{right:max(16px,env(safe-area-inset-right));top:16px;width:min(300px,60vw);text-align:right;color:var(--tx);text-shadow:0 1px 4px #000}
#nt div{background:#0c0d0ecc;border-right:2px solid var(--am);padding:6px 10px;margin-bottom:5px;font-size:14px}
#ob{left:16px;top:14px;color:var(--mu);font-size:13px;max-width:44vw;text-shadow:0 1px 3px #000}
#ch{left:50%;top:50%;width:4px;height:4px;margin:-2px;border-radius:50%;background:#ece5d8aa}
#hu{inset:0;background:radial-gradient(transparent 40%,#8a1010);opacity:0;transition:opacity .3s}
.ov{position:fixed;inset:0;z-index:5;display:flex;align-items:center;justify-content:center;background:#050606c0;padding:12px;overflow:auto}
.ov.m{background:linear-gradient(90deg,#050606ee 25%,#05060655)}.hide{display:none!important}
.box{background:var(--pn);border:1px solid var(--ln);padding:22px 26px;max-width:100%}
h1{font-size:clamp(34px,7vw,64px);margin:0 0 4px;font-weight:400;letter-spacing:.02em}h2{font-weight:400;margin:0 0 14px;font-size:22px}
.mn{display:flex;flex-direction:column;gap:8px;align-items:flex-start;margin-top:26px}
button{font:inherit;color:var(--tx);background:none;border:1px solid var(--ln);padding:8px 18px;cursor:pointer;min-width:170px;text-align:left;transition:.15s}
button:hover:not(:disabled),button:focus-visible{border-color:var(--am);color:var(--am);outline:0}button:disabled{opacity:.35;cursor:default}
label{display:grid;grid-template-columns:150px 1fr;gap:10px;align-items:center;margin:9px 0;color:var(--mu)}input[type=range]{accent-color:var(--am)}
.sub{color:var(--mu);max-width:44ch;line-height:1.5}
#inv .box{width:min(1000px,100%)}.cols{display:flex;gap:16px;flex-wrap:wrap}
.pnl{border:1px solid var(--ln);padding:12px;background:#111314}.pnl h3{margin:0 0 8px;font-size:14px;font-weight:400;color:var(--mu)}
#grid{display:grid;grid-template-columns:repeat(4,72px);gap:6px}
.s{width:72px;height:72px;border:1px solid var(--ln);background:#0e1011;position:relative;color:var(--tx);transition:.12s}
.s.o{background:#1a1d1f;border-color:#4a4f52;cursor:grab}.s.sel{border-color:var(--am);box-shadow:0 0 0 1px var(--am) inset}.s.dim{opacity:.25}.s.ov2{background:#2a2418}
.s svg{width:100%;height:100%;padding:12px}.s em{position:absolute;right:4px;bottom:2px;font-size:12px;font-style:normal}.s u{position:absolute;left:4px;top:4px;width:6px;height:6px;border-radius:50%}
svg{fill:none;stroke:currentColor;stroke-width:1.6;stroke-linecap:round;stroke-linejoin:round}
.c-equipo{color:#cfc6b2}.c-consumibles{color:#8fc19a}.c-llaves{color:var(--am)}.c-documentos{color:#9db7d1}
.tb{display:flex;gap:4px;flex-wrap:wrap;margin:10px 0}.tb button{min-width:0;padding:4px 10px;font-size:13px}.tb .on{border-color:var(--am);color:var(--am)}
#sd{width:250px;min-height:260px;line-height:1.45}#sd p{color:var(--mu);margin:8px 0;font-size:14px}#sd .ac{display:flex;gap:6px;flex-wrap:wrap}#sd button{min-width:0;padding:6px 12px}
#eq{width:210px}#eq .q{width:56px;height:56px;display:inline-block;margin:0 4px 4px 0;pointer-events:auto}
@media(max-width:800px){#sd,#eq{width:100%}#grid{grid-template-columns:repeat(4,64px)}.s{width:64px;height:64px}}
</style></head><body>
<div id="g"></div>
<div id="hud" class="hide">
<div class="u" id="ob"></div><div class="u" id="ch"></div><div class="u" id="hu"></div>
<div class="u" id="hl"><div style="color:var(--mu);font-size:12px">Salud</div><div class="bar"><i id="bh" style="background:var(--rd)"></i></div><div style="color:var(--mu);font-size:12px">Resistencia</div><div class="bar"><i id="bs" style="background:#cfc6b2"></i></div></div>
<div class="u" id="hr"><div id="wp"></div><div style="color:var(--mu);font-size:12px;margin-top:6px">Linterna <span id="bt"></span></div></div>
<div class="u" id="qk"></div><div class="u" id="pr"></div><div class="u" id="nt"></div></div>

<div id="mm" class="ov m"><div class="box" style="background:none;border:0"><h1>Niebla de Ceniza</h1><div class="sub">Elena busca a su hermano Mateo en un pueblo que la niebla dejó vacío.</div>
<div class="mn"><button id="bn">Nueva partida</button><button id="bc">Continuar</button><button id="bo">Opciones</button><button id="bk">Controles</button></div></div></div>

<div id="op" class="ov hide"><div class="box"><h2>Opciones</h2>
<label>Sensibilidad<input id="o_s" type="range" min="1" max="10" value="5"></label>
<label>Brillo<input id="o_b" type="range" min="6" max="20" value="11"></label>
<label>Campo de visión<input id="o_f" type="range" min="55" max="95" value="70"></label>
<label>Calidad gráfica<select id="o_q" style="background:#0e1011;color:var(--tx);border:1px solid var(--ln);padding:5px"><option value="0">Baja</option><option value="1" selected>Media</option><option value="2">Alta</option></select></label>
<label>Volumen general<input id="o_v" type="range" min="0" max="100" value="70"></label>
<label>Efectos<input id="o_e" type="range" min="0" max="100" value="80"></label>
<label>Ambiente<input id="o_a" type="range" min="0" max="100" value="60"></label>
<label>Balanceo de cámara<input id="o_h" type="checkbox" checked></label><label>Retícula<input id="o_r" type="checkbox" checked></label>
<button id="ob2" style="margin-top:10px">Volver</button></div></div>

<div id="ct" class="ov hide"><div class="box"><h2>Controles</h2><p class="sub">W A S D moverse · Mayús correr · C agacharse · Espacio saltar<br>Ratón mirar (o flechas; clic derecho + arrastrar si el cursor no se captura)<br>Clic izquierdo atacar · R recargar · F linterna<br>E interactuar · Tab o I inventario · 1 a 5 accesos rápidos · Esc pausa</p><button id="ct2">Volver</button></div></div>

<div id="ps" class="ov hide"><div class="box"><h2>Pausa</h2><div class="mn" style="margin:0"><button id="p1">Reanudar</button><button id="p2">Opciones</button><button id="p3">Controles</button><button id="p4">Salir al menú</button></div></div></div>
<div id="go" class="ov hide"><div class="box"><h2 id="gt">Fin de la partida</h2><p class="sub" id="gx"></p><div class="mn" style="margin-top:10px"><button id="g1">Cargar último guardado</button><button id="g2">Menú principal</button></div></div></div>

<div id="inv" class="ov hide"><div class="box"><h2>Inventario <span id="cap" style="font-size:14px;color:var(--mu)"></span></h2>
<div class="cols"><div id="eq" class="pnl"><h3>Equipo</h3><div id="eqs"></div><h3 style="margin-top:10px">Accesos rápidos (arrastra aquí)</h3><div id="qs"></div><p class="sub" style="font-size:13px" id="ls"></p></div>
<div><div class="tb" id="tb" style="margin-top:0"></div><div id="grid"></div></div>
<div id="sd" class="pnl"></div></div></div></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/phaser/3.80.1/phaser.min.js"></script>
<script>
const $=i=>document.getElementById(i),hs=(x,y)=>{const n=Math.sin(x*12.9898+y*78.233)*43758.5453;return n-Math.floor(n)};
if(!window.Phaser){document.body.innerHTML='<div class="ov"><div class="box"><h2>No se pudo cargar Phaser 3</h2><p class="sub">Revisa tu conexión y recarga la página.</p></div></div>'}
// ===== Datos =====
const SVG={palanca:'<path d="M4 20L17 7M17 7c2-3 5-2 4 1M17 7l-1-3"/>',pistola:'<path d="M3 8h16v4h-8l-1 6H6l1-6H3z"/>',municion:'<rect x="5" y="9" width="3" height="10" rx="1"/><rect x="10.5" y="9" width="3" height="10" rx="1"/><rect x="16" y="9" width="3" height="10" rx="1"/><path d="M5 9l1.5-3L8 9M10.5 9l1.5-3 1.5 3M16 9l1.5-3L19 9"/>',pilas:'<rect x="6" y="8" width="12" height="12" rx="1.5"/><path d="M10 5h4v3h-4zM9 14h6M12 11v6"/>',botiquin:'<rect x="3" y="7" width="18" height="13" rx="2"/><path d="M12 10v7M8.5 13.5h7M9 7V5h6v2"/>',llave:'<circle cx="8" cy="12" r="4"/><path d="M12 12h9M18 12v4M21 12v3"/>',doc:'<path d="M6 3h9l4 4v14H6zM15 3v4h4M9 12h7M9 16h7"/>'};
const ITM={
palanca:{n:'Palanca',c:'equipo',s:1,i:'palanca',p:'Daño 14 · Cuerpo a cuerpo · Fuerza tablones',d:'Hierro frío y pesado. Sirve para golpear y para arrancar tablones clavados.'},
pistola:{n:'Pistola',c:'equipo',s:1,i:'pistola',p:'Daño 20 · Cargador de 6 · Hace ruido',d:'Una pistola reglamentaria del consultorio. Cada disparo se oye muy lejos.'},
municion:{n:'Munición 9 mm',c:'consumibles',s:24,i:'municion',p:'Se carga con R',d:'Balas sueltas envueltas en un trapo.'},
pilas:{n:'Pilas',c:'consumibles',s:4,i:'pilas',p:'Recarga 50% de la linterna',d:'Pilas alcalinas. Todavía tienen carga.'},
botiquin:{n:'Botiquín',c:'consumibles',s:2,i:'botiquin',p:'Restaura 40 de salud',d:'Vendas, alcohol y gasas limpias.'},
llavec:{n:'Llave del consultorio',c:'llaves',s:1,i:'llave',p:'Objeto de misión',d:'Llave pequeña con una cruz roja grabada.'},
llavev:{n:'Llave de la verja',c:'llaves',s:1,i:'llave',p:'Objeto de misión',d:'Llave larga, oxidada. Abre la salida del pueblo.'},
diario:{n:'Diario de Mateo',c:'documentos',s:1,i:'doc',p:'Documento',d:'«La niebla llegó con la sirena. Dejé la llave del consultorio en el cajón del dormitorio. Bajo la cama hay una palanca: la dejé por si hacía falta. No cruces la calle cuando oigas pasos lentos.»'},
parte:{n:'Parte médico',c:'documentos',s:1,i:'doc',p:'Documento',d:'«Archivo clausurado y tapiado con tablones. La llave de la verja se guardó dentro, con el expediente 047. No hables de eso en voz alta.»'},
expediente:{n:'Expediente 047',c:'documentos',s:1,i:'doc',p:'Documento',d:'«Paciente: Mateo Voss. Alta: nunca. Observación: pidió quedarse a vigilar la niebla. Escribió: Elena, si lees esto, no vuelvas por mí. Sal.»'}};
const CATS=['todo','equipo','consumibles','llaves','documentos'],CAP=12;
const ico=id=>`<svg viewBox="0 0 24 24">${SVG[ITM[id].i]}</svg>`;
// ===== Mapa =====
const ROWS=[];const R=(s,n)=>s.repeat(n);
ROWS[0]=R('#',14)+'cc'+R('#',18);ROWS[1]=R('#',14)+'..'+R('#',18);
ROWS[2]='##'+R('w',10)+'##..'+R('#',18);
for(let y=3;y<=6;y++)ROWS[y]='##w,,,,'+(y==5?'D':'w')+',,,w##..'+R('#',18);
ROWS[7]='##wwwDwwwwww##..'+R('#',18);
ROWS[8]='#'+R('.',32)+'#';ROWS[9]=ROWS[10]='#'+R('.',32)+'G';ROWS[11]=ROWS[8];
ROWS[12]=R('#',18)+'hhhhLhhhhhhhhhh#';
for(let y=13;y<=17;y++)ROWS[y]=R('#',18)+'h:::::'+(y==15?'D':'h')+'::::'+(y==15?'B':'h')+'::h#';
ROWS[18]=R('#',18)+R('h',15)+'#';ROWS[19]=R('#',34);
const MAP=ROWS.map(r=>r.split(''));[[12,9],[12,10],[26,10],[26,11]].forEach(([x,y])=>MAP[y][x]='9');
const WALL={'#':1,w:2,h:3,c:8,'9':9},DT={D:4,L:5,B:6,G:7};
const ind=MAP.map((r,y)=>r.map((_,x)=>(x>=2&&x<=11&&y>=2&&y<=7)||(x>=18&&x<=32&&y>=12&&y<=18)));
const IND=(x,y)=>!!(ind[y|0]&&ind[y|0][x|0]);
const DR0=[[5,7,'D'],[7,5,'D'],[24,15,'D'],[21,12,'L'],[29,15,'B'],[33,9,'G'],[33,10,'G']];
const LT0=[[8,8.6,.9,0,0],[17,11.4,.9,0,1],[27,8.6,.9,0,2],[14.5,2.6,.8,0,0],[6,6.3,.8,1,0],[22.6,13.6,.8,1,0],[26.5,15,.6,1,3]];
const ITL0=[['pilas',2,3.5,3.5],['diario',1,5.5,5.8],['llavec',1,9.5,3.5],['palanca',1,8.5,6.4],['botiquin',1,9.6,5.8],['pilas',1,20.5,9.8],['parte',1,20.5,14.5],['pilas',1,22.5,16.5],['pistola',1,26.5,13.8],['municion',8,27.5,16.5],['botiquin',1,26,16.6],['llavev',1,30.5,14.4],['expediente',1,31,16.6]];
// ===== Estado =====
let G,DR,ITL,EN,LT,mode='menu',O={s:5,b:11,f:70,q:1,v:.7,e:.8,a:.6,h:true,r:true},hasSave=false;
try{hasSave=!!localStorage.getItem('nc_save')}catch(e){}
function newGame(){G={x:5.5,y:9.2,a:-Math.PI/2,hp:100,st:100,bat:100,mag:0,inv:Array(CAP).fill(null),eq:null,quick:[null,null,null,null,null],fogB:0,fd:.2,on:true,noise:0,t:0,fin:0,msg:0};
DR={};DR0.forEach(([x,y,k])=>DR[x+','+y]={k,o:0,t:0});ITL=ITL0.map(([id,q,x,y])=>({id,q,x,y}));
EN=[{x:26,y:9.5,hp:40,s:'patrol',wp:[[26,9.5],[20,8.5],[27,10.5]],wi:0,k:0,f:3,tm:0,cd:0,sp:1.15,path:[],pt:0},{x:27.5,y:15.2,hp:30,s:'idle',wp:[],wi:0,k:1,f:3,tm:0,cd:0,sp:1.9,path:[],pt:0}];
LT=LT0.map(([x,y,p,i,f])=>({x,y,p,ind:!!i,fl:f,b:p}));vel={x:0,y:0};pz=0;vz=0;bob=0;cdn=0;note('Entra a la casa y busca una pista de Mateo.',1)}
let vel,pz,vz,bob,cdn,rainO=0;
const objective=()=>!G.inv.concat([G.eq]).some(i=>i&&(i.id=='llavec'||i==='llavec'))&&!G.flagK?'Busca la llave del consultorio':G.flagC?(has('llavev')?'Sal por la verja del este':'Encuentra la llave de la verja'):'Abre el consultorio (cruz roja, al sur)';
// ===== Inventario (lógica) =====
const cnt=id=>G.inv.reduce((a,s)=>a+(s&&s.id==id?s.q:0),0)+(G.eq==id?1:0),has=id=>cnt(id)>0;
function add(id,q){const m=ITM[id].s;for(const s of G.inv)if(s&&s.id==id&&s.q<m&&q>0){const t=Math.min(m-s.q,q);s.q+=t;q-=t}
for(let i=0;i<CAP&&q>0;i++)if(!G.inv[i]){const t=Math.min(m,q);G.inv[i]={id,q:t};q-=t}return q}
function rem(id,q){for(let i=CAP-1;i>=0&&q>0;i--){const s=G.inv[i];if(s&&s.id==id){const t=Math.min(s.q,q);s.q-=t;q-=t;if(!s.q)G.inv[i]=null}}}
function equip(i){const s=G.inv[i];if(!s||ITM[s.id].c!='equipo')return;const old=G.eq;G.eq=s.id;G.inv[i]=old?{id:old,q:1}:null;if(G.eq=='pistola'&&G.mag==null)G.mag=0;sfx('click');note('Equipado: '+ITM[s.id].n)}
function unequip(i){if(!G.eq)return;if(i==null)i=G.inv.indexOf(null);if(i<0||G.inv[i])return note('Inventario lleno');G.inv[i]={id:G.eq,q:1};G.eq=null}
function useId(id){const it=ITM[id];if(!has(id))return note('No tienes ese objeto');
if(id=='pilas'){if(G.bat>=100)return note('La linterna está llena');G.bat=Math.min(100,G.bat+50);rem(id,1);note('Pilas cambiadas');sfx('click')}
else if(id=='botiquin'){if(G.hp>=100)return note('Salud completa');G.hp=Math.min(100,G.hp+40);rem(id,1);note('Te vendas las heridas');sfx('click')}
else if(id=='municion')reload();
else if(it.c=='equipo'){if(G.eq==id){unequip();note('Guardas: '+it.n)}else equip(G.inv.findIndex(s=>s&&s.id==id))}
else note(it.d,1)}
function reload(){if(G.eq!='pistola')return note('Equipa la pistola');if(G.mag>=6)return note('Cargador lleno');const n=Math.min(6-G.mag,cnt('municion'));if(!n)return note('Sin munición');rem('municion',n);G.mag+=n;cdn=1;sfx('click');note('Recargada')}
function drop(i){const s=G.inv[i];if(!s)return;if(ITM[s.id].c=='llaves')return note('No puedes descartar objetos de misión');s.q--;if(!s.q)G.inv[i]=null;note('Descartas '+ITM[s.id].n)}
function mv(src,dst){const [a,ai]=src.split(':'),[b,bi]=dst.split(':'),i=+ai,j=+bi;
if(a=='g'&&b=='g'&&i!=j){const A=G.inv[i],B=G.inv[j];if(A&&B&&A.id==B.id&&ITM[A.id].s>1){const t=Math.min(ITM[A.id].s-B.q,A.q);B.q+=t;A.q-=t;if(!A.q)G.inv[i]=null}else{G.inv[i]=B;G.inv[j]=A}}
else if(a=='g'&&b=='e')equip(i);else if(a=='e'&&b=='g'){if(G.inv[j])note('Elige un espacio vacío');else unequip(j)}
else if(b=='q'){const id=a=='g'?G.inv[i]&&G.inv[i].id:G.eq;if(id)G.quick[j]=id}
sel=-1;ui()}
// ===== UI inventario =====
let sel=-1,flt='todo';
function ui(){const g=$('grid');g.innerHTML='';G.inv.forEach((s,i)=>{const d=document.createElement('div');d.className='s'+(s?' o c-'+ITM[s.id].c:'')+(i==sel?' sel':'')+(s&&flt!='todo'&&ITM[s.id].c!=flt?' dim':'');d.dataset.d='g:'+i;
if(s){d.draggable=true;d.innerHTML=ico(s.id)+(s.q>1?`<em>${s.q}</em>`:'');d.title=ITM[s.id].n}d.onclick=()=>{sel=i;ui()};g.appendChild(d)});
$('cap').textContent=`${G.inv.filter(Boolean).length}/${CAP} espacios`;
$('tb').innerHTML=CATS.map(c=>`<button class="${c==flt?'on':''}" data-f="${c}">${c[0].toUpperCase()+c.slice(1)}</button>`).join('');
$('eqs').innerHTML=`<div class="q s ${G.eq?'o c-equipo':''}" data-d="e:0" ${G.eq?'draggable="true"':''}>${G.eq?ico(G.eq):''}</div><div class="sub" style="font-size:13px">${G.eq?ITM[G.eq].n+(G.eq=='pistola'?` · ${G.mag}/6`:''):'Sin arma equipada'}</div>`;
$('qs').innerHTML=G.quick.map((id,k)=>`<div class="q s ${id&&has(id)?'o c-'+ITM[id].c:''}" data-d="q:${k}" data-k="${k}"><b>${k+1}</b>${id?ico(id):''}</div>`).join('');
$('ls').textContent=`Linterna: ${Math.round(G.bat)}%. Clic derecho en un acceso para vaciarlo.`;
const s=G.inv[sel],sd=$('sd');if(!s){sd.innerHTML='<h3>Detalle</h3><p>Selecciona un objeto. Arrástralo para moverlo, apilarlo, equiparlo o asignarlo a un acceso rápido.</p>'}else{const it=ITM[s.id];
sd.innerHTML=`<h2 style="font-size:19px;margin:0">${it.n}${s.q>1?' ×'+s.q:''}</h2><p>${it.c[0].toUpperCase()+it.c.slice(1)} · ${it.p}</p><p style="color:var(--tx)">${it.d}</p><div class="ac">${it.c=='equipo'?'<button data-a="eq">Equipar</button>':''}${it.c=='consumibles'?'<button data-a="use">Usar</button>':''}${it.c=='llaves'?'':'<button data-a="drop">Descartar</button>'}</div>`}
hud()}
function hud(){$('wp').innerHTML=G.eq?`${ITM[G.eq].n}${G.eq=='pistola'?` <b style="color:var(--am)">${G.mag}</b> / ${cnt('municion')}`:''}`:'<span style="color:var(--mu)">Sin arma</span>';
$('qk').innerHTML=G.quick.map((id,k)=>`<div class="q ${id&&has(id)?'c-'+ITM[id].c:''}"><b>${k+1}</b>${id&&has(id)?ico(id):''}</div>`).join('')}
document.addEventListener('click',e=>{const f=e.target.dataset&&e.target.dataset.f,a=e.target.dataset&&e.target.dataset.a;if(f){flt=f;ui()}
if(a&&sel>=0){const s=G.inv[sel];if(a=='eq')equip(sel);if(a=='use')useId(s.id);if(a=='drop')drop(sel);ui()}});
document.addEventListener('contextmenu',e=>{e.preventDefault();const q=e.target.closest&&e.target.closest('[data-k]');if(q&&mode=='inv'){G.quick[+q.dataset.k]=null;ui()}});
let dsrc=null;document.addEventListener('dragstart',e=>{const d=e.target.closest&&e.target.closest('[data-d]');if(d){dsrc=d.dataset.d;e.dataTransfer.setData('text','x');e.dataTransfer.effectAllowed='move'}});
document.addEventListener('dragover',e=>{if(e.target.closest&&e.target.closest('[data-d]'))e.preventDefault()});
document.addEventListener('drop',e=>{const d=e.target.closest&&e.target.closest('[data-d]');if(d&&dsrc){e.preventDefault();mv(dsrc,d.dataset.d);dsrc=null}});
// ===== Texturas =====
const TX={};function mk(k,f){const a=new Uint8ClampedArray(12288);for(let y=0;y<64;y++)for(let x=0;x<64;x++){const c=f(x,y),i=(y*64+x)*3,n=(hs(x,y)-.5)*26,s=hs(x,0)*hs(x>>2,7)*(y/64)*38;a[i]=c[0]+n-s;a[i+1]=c[1]+n-s;a[i+2]=c[2]+n-s*.8}TX[k]=a}
const brick=(x,y)=>{const r=y>>3,o=(r&1)*8;return(y&7)==0||((x+o)&15)==0?[58,56,53]:[118+hs((x+o)>>4,r)*30,66,54]};
mk(1,brick);mk(2,(x,y)=>(x&7)==0?[25,18,12]:[84+hs(x>>3,1)*20+Math.sin(y*.4+(x>>3))*6,58,38]);
mk(3,(x,y)=>y>40?((x&15)==0||(y&15)==8?[38,54,48]:[70,100,88]):[150,158,140]);
mk(4,(x,y)=>x<3||x>60||y<2?[30,20,14]:(x%28<3||y%30<3)?[60,40,26]:(x>48&&x<53&&y>32&&y<37)?[200,170,90]:[98,66,40]);
mk(5,(x,y)=>x<3||x>60?[40,44,46]:(x>44&&x<56&&y>28&&y<40)?[190,140,50]:[90,98,100]);
mk(6,(x,y)=>(y+x)%16<2?[14,10,8]:[100,72,46]);mk(7,(x,y)=>(y>26&&y<31)||x%8<4?[112,62,30]:[6,6,6]);
mk(8,(x,y)=>{const d=Math.hypot(x-32,y-30);return d<18?(d>16||(Math.abs(x-32)<2&&y<30&&y>16)||(Math.abs(y-30)<2&&x>32&&x<46)?[30,28,26]:[200,190,160]):brick(x,y)});
mk(9,(x,y)=>y>14&&y<28?[20,26,30]:[122,70,38]);
mk(10,(x,y)=>(x&15)==0||(y&15)==0?[18,18,20]:[58,60,62]);mk(11,(x,y)=>(y&15)==0?[26,18,12]:[80,56,36]);
mk(12,(x,y)=>((x>>5)+(y>>5))&1?[120,130,118]:[50,70,62]);mk(13,()=>[50,44,38]);
function spr(f){const c=document.createElement('canvas');c.width=c.height=64;const g=c.getContext('2d');f(g);return g.getImageData(0,0,64,64).data}
const SP={lamp:spr(g=>{g.fillStyle='#3a3d3e';g.fillRect(30,10,4,54);g.fillRect(24,6,16,6);g.fillStyle='#fff2c4';g.beginPath();g.arc(32,14,6,0,7);g.fill()}),
item:spr(g=>{g.fillStyle='#6b5a3c';g.fillRect(14,38,36,22);g.fillStyle='#3d3322';g.fillRect(14,44,36,4);g.fillStyle='#ffe3a0';g.fillRect(30,30,5,5)}),
e:[0,1].map(f=>spr(g=>{g.fillStyle=g.strokeStyle='#08090a';g.lineWidth=4;g.beginPath();g.ellipse(32,9,6,8,0,0,7);g.fill();g.beginPath();g.moveTo(24,17);g.lineTo(40,17);g.lineTo(37,44);g.lineTo(27,44);g.fill();
[[24,20,12+f*4,54],[40,20,52-f*4,54],[29,44,27+f*6,63],[35,44,37-f*6,63]].forEach(a=>{g.beginPath();g.moveTo(a[0],a[1]);g.lineTo(a[2],a[3]);g.stroke()});g.fillStyle='#f4f4e4';g.fillRect(29,8,2,2);g.fillRect(34,8,2,2)}))};
// ===== Render =====
const Q=[{w:214,h:120,r:30,g:0},{w:320,h:180,r:70,g:9},{w:427,h:240,r:110,g:12}];
let W,H,sc,img,ctx,tex,im,D,zb,qk=-1,FL=0,LR=0,LG=0,LB=0,dens=.2,amb=[.3,.24],FRc=[44,48,50],cam={x:0,y:0,a:0,h:.5},tm=0;
function setQ(i){if(!sc)return;const q=Q[i];W=q.w;H=q.h;const k='v'+i;if(!sc.textures.exists(k))sc.textures.createCanvas(k,W,H);tex=sc.textures.get(k);ctx=tex.getContext();img.setTexture(k).setDisplaySize(960,540);im=ctx.createImageData(W,H);D=im.data;zb=new Float32Array(W);qk=i}
function lampT(wx,wy,ci){LR=LG=LB=0;for(const l of LT)if(l.ind==ci){const ex=wx-l.x,ey=wy-l.y,k=l.p/(1+(ex*ex+ey*ey)*.7);LR+=k;LG+=k*.68;LB+=k*.34}}
function sp(o,r,g,b,d,x,y,ci,em,pu){const nx=x/W*2-1,ny=y/H*2-1;let L=amb[ci?1:0];if(FL){const q=1-(nx*nx*.7+ny*ny*1.5)/.45;if(q>0)L+=q*q*FL*1.7/(1+d*d*.07)}
const v=(1-(nx*nx+ny*ny)*.3)*O.b/11,lm=pu?2.4:1;let Rr=r*(L+LR*lm)*v,Gg=g*(L+LG*lm)*v,Bb=b*(L+LB*lm)*v;if(em){Rr=r;Gg=g;Bb=b}
const f=1-Math.exp(-d*dens),ff=1-f,n=(Math.random()-.5)*Q[qk].g;D[o]=Rr*ff+FRc[0]*f+n;D[o+1]=Gg*ff+FRc[1]*f+n;D[o+2]=Bb*ff+FRc[2]*f+n;D[o+3]=255}
function render(){const cx=cam.x,cy=cam.y,dx=Math.cos(cam.a),dy=Math.sin(cam.a),pl=Math.tan(O.f*Math.PI/360),px=-dy*pl,py=dx*pl,Fo=W/(2*pl),h=cam.h,ci0=IND(cx,cy),hy=H/2;
FL=G.on&&G.bat>0&&mode!='menu'?(G.bat<12&&Math.random()<.25?.3:1):0;
LT.forEach((l,i)=>{l.p=l.b*(l.fl&&hs(Math.floor(tm*(8+l.fl*3)),i)>.9-l.fl*.04?.25:1)});
for(let y=0;y<H;y++){const p=y-hy+.5,fl=p>0,rd=(fl?h:1-h)*Fo/Math.abs(p);
for(let x=0;x<W;x++){const c=2*x/W-1,wx=cx+rd*(dx+px*c),wy=cy+rd*(dy+py*c),tx=wx|0,ty=wy|0,ch=MAP[ty]&&MAP[ty][tx],ci=IND(wx,wy),o=(y*W+x)*4;
if(fl){const t=TX[ch==','?11:ch==':'?12:ch=='D'?11:10],pu=ch=='.'&&hs(tx,ty)>.82,i=(((wy*64)&63)*64+((wx*64)&63))*3;lampT(wx,wy,ci);
if(pu){const rp=Math.sin(wx*30+tm*2)*6;sp(o,26+rp,34+rp,46+rp,rd,x,y,ci,0,1)}else sp(o,t[i],t[i+1],t[i+2],rd,x,y,ci)}
else if(ci){const t=TX[13],i=(((wy*64)&63)*64+((wx*64)&63))*3;lampT(wx,wy,1);sp(o,t[i],t[i+1],t[i+2],rd,x,y,1)}
else{D[o]=FRc[0]*1.1;D[o+1]=FRc[1]*1.1;D[o+2]=FRc[2]*1.1;D[o+3]=255}}}
for(let x=0;x<W;x++){const c=2*x/W-1,rx=dx+px*c,ry=dy+py*c,ddx=Math.abs(1/rx),ddy=Math.abs(1/ry);let mx=cx|0,my=cy|0,sx,sy,sdx,sdy,side=0,dd=0,pI=ci0,tk=0,u=0;
if(rx<0){sx=-1;sdx=(cx-mx)*ddx}else{sx=1;sdx=(mx+1-cx)*ddx}if(ry<0){sy=-1;sdy=(cy-my)*ddy}else{sy=1;sdy=(my+1-cy)*ddy}
for(let n=0;n<40;n++){pI=IND(mx,my);if(sdx<sdy){sdx+=ddx;mx+=sx;side=0}else{sdy+=ddy;my+=sy;side=1}
dd=side?sdy-ddy:sdx-ddx;const ch=MAP[my]&&MAP[my][mx];if(ch===undefined){tk=1;break}u=side?cx+dd*rx:cy+dd*ry;u-=Math.floor(u);if((side==0&&rx>0)||(side==1&&ry<0))u=1-u;
const d=DR[mx+','+my];if(d){if(u<d.o)continue;tk=DT[d.k];u-=d.o;break}if(WALL[ch]){tk=WALL[ch];break}}
dd=Math.max(dd,.05);zb[x]=dd;const lh=Fo/dd,top=hy+(h-1)*lh,bot=hy+h*lh,t=TX[tk],tx=(u*64)&63,wx=cx+dd*rx,wy=cy+dd*ry;lampT(wx,wy,pI);
for(let y=Math.max(0,top|0);y<Math.min(H,bot|0);y++){const i=((((y-top)/lh*64)&63)*64+tx)*3,k=side?.8:1;sp((y*W+x)*4,t[i]*k,t[i+1]*k,t[i+2]*k,dd,x,y,pI)}}
// sprites
const S=[];LT.forEach(l=>S.push({x:l.x,y:l.y,t:SP.lamp,z0:0,z1:1.7,w:.7,em:1,l}));ITL.forEach(i=>S.push({x:i.x,y:i.y,t:SP.item,z0:0,z1:.35,w:.4}));
EN.forEach(e=>{if(e.hp>0)S.push({x:e.x,y:e.y,t:SP.e[(tm*4|0)&1&&e.s!='idle'?1:0],z0:0,z1:e.k?.65:1.3,w:e.k?.9:.6,sw:1})});
const iv=1/(px*dy-dx*py);S.forEach(s=>{const a=s.x-cx,b=s.y-cy;s.tX=iv*(dy*a-dx*b);s.tY=iv*(-py*a+px*b)});S.sort((a,b)=>b.tY-a.tY);
for(const s of S){if(s.tY<.2)continue;const scr=W/2*(1+s.tX/s.tY),top=hy+(h-s.z1)*Fo/s.tY,bot=hy+(h-s.z0)*Fo/s.tY,sw=s.w*Fo/s.tY,x0=scr-sw/2,ci=IND(s.x,s.y);lampT(s.x,s.y,ci);
for(let x=Math.max(0,x0|0);x<Math.min(W,x0+sw);x++){if(s.tY>=zb[x])continue;let u=((x-x0)/sw*64)|0;if(s.sw)u=Math.max(0,Math.min(63,u+Math.sin(tm*3+s.x)*1.5|0));
for(let y=Math.max(0,top|0);y<Math.min(H,bot|0);y++){const v=((y-top)/(bot-top)*64)|0,i=(v*64+u)*4;if(s.t[i+3]<128)continue;sp((y*W+x)*4,s.t[i],s.t[i+1],s.t[i+2],s.tY,x,y,ci,s.t[i]>235&&s.t[i+1]>200)}}}
ctx.putImageData(im,0,0);
if(!ci0||rainO>.1){ctx.strokeStyle='rgba(175,190,205,.28)';ctx.beginPath();const n=Q[qk].r*(ci0?.2:1);for(let i=0;i<n;i++){const x=Math.random()*W,y=Math.random()*H;ctx.moveTo(x,y);ctx.lineTo(x-1,y+5)}ctx.stroke()}
tex.refresh()}
// ===== Física / IA =====
const solid=(x,y)=>{const c=MAP[y|0]&&MAP[y|0][x|0];if(c===undefined)return true;const d=DR[(x|0)+','+(y|0)];return d?d.o<.85:!!WALL[c]};
const hit=(x,y,r)=>solid(x-r,y-r)||solid(x+r,y-r)||solid(x-r,y+r)||solid(x+r,y+r);
function los(a,b,c,d){const n=Math.hypot(c-a,d-b)/.2;for(let i=1;i<n;i++)if(solid(a+(c-a)*i/n,b+(d-b)*i/n))return false;return true}
function bfs(sx,sy,tx,ty){sx|=0;sy|=0;tx|=0;ty|=0;const q=[[sx,sy]],pv={},k=(x,y)=>x+','+y;pv[k(sx,sy)]=null;
while(q.length){const [x,y]=q.shift();if(x==tx&&y==ty){const p=[];let c=k(x,y),cur=[x,y];while(pv[c]){p.unshift(cur);cur=pv[c];c=k(cur[0],cur[1])}p.unshift(cur);return p}
for(const [a,b] of [[1,0],[-1,0],[0,1],[0,-1]]){const nx=x+a,ny=y+b,kk=k(nx,ny);if(kk in pv||!MAP[ny]||MAP[ny][nx]===undefined)continue;const d=DR[kk];if(d?(d.k!='D'&&d.o<.5):WALL[MAP[ny][nx]])continue;pv[kk]=[x,y];q.push([nx,ny])}}return[]}
function note(t,long){const d=document.createElement('div');d.textContent=t;$('nt').appendChild(d);setTimeout(()=>d.remove(),long?9000:2600);if($('nt').children.length>4)$('nt').firstChild.remove()}
function enemy(e,dt){const px=G.x,py=G.y,d=Math.hypot(px-e.x,py-e.y),ang=Math.atan2(py-e.y,px-e.x),fd=Math.abs(Math.atan2(Math.sin(ang-e.f),Math.cos(ang-e.f)));
const see=d<(IND(e.x,e.y)?9:7)&&(fd<1||e.s=='chase')&&los(e.x,e.y,px,py),hear=G.noise>0&&d<G.noise;e.tm-=dt;e.cd-=dt;e.pt-=dt;
if(see){e.s='chase';e.lx=px;e.ly=py;e.lost=0}else if(e.s=='chase'){e.lost=(e.lost||0)+dt;if(e.lost>3){e.s='search';e.tm=4}}
else if((e.s=='idle'||e.s=='patrol')&&hear){e.s='alert';e.tm=1.2;e.lx=px;e.ly=py}
else if(e.s=='alert'&&e.tm<=0){e.s='search';e.tm=5}
else if(e.s=='search'&&e.tm<=0)e.s=e.wp.length?'patrol':'idle';
let tx=null,ty=0,sp=e.sp*(e.s=='chase'?1.25:e.s=='search'?.9:.6);
if(e.s=='patrol'){const w=e.wp[e.wi];if(Math.hypot(w[0]-e.x,w[1]-e.y)<.5)e.wi=(e.wi+1)%e.wp.length;tx=w[0];ty=w[1]}
else if(e.s=='chase'){tx=px;ty=py}else if(e.s=='search'&&e.lx!=null){if(Math.hypot(e.lx-e.x,e.ly-e.y)>.6){tx=e.lx;ty=e.ly}}
else if(e.s=='alert')e.f+=Math.atan2(Math.sin(ang-e.f),Math.cos(ang-e.f))*dt*4;
if(tx!=null){if(e.pt<=0){e.path=bfs(e.x,e.y,tx,ty);e.pt=.4}const n=e.path[1]||e.path[0];let gx=tx,gy=ty;if(n){gx=n[0]+.5;gy=n[1]+.5;const dr=DR[n[0]+','+n[1]];if(dr&&dr.o<.9){dr.t=1;sp=0}}
if(e.s=='chase'&&d<1.4&&los(e.x,e.y,px,py)){gx=px;gy=py}const a=Math.atan2(gy-e.y,gx-e.x);e.f+=Math.atan2(Math.sin(a-e.f),Math.cos(a-e.f))*Math.min(1,dt*6);
const mx=Math.cos(e.f)*sp*dt,my=Math.sin(e.f)*sp*dt;if(!hit(e.x+mx,e.y,.2))e.x+=mx;if(!hit(e.x,e.y+my,.2))e.y+=my}
if(d<.9&&e.cd<=0&&mode=='play'){e.cd=1.1;G.hp-=12;$('hu').style.opacity=1;setTimeout(()=>$('hu').style.opacity=0,250);sfx('hit')}}
// ===== Audio =====
let AC,mg,sg,ag,rf,nb;
function audio(){if(AC)return;try{AC=new AudioContext();mg=AC.createGain();sg=AC.createGain();ag=AC.createGain();sg.connect(mg);ag.connect(mg);mg.connect(AC.destination);
nb=AC.createBuffer(1,AC.sampleRate*2,AC.sampleRate);const d=nb.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;
const ns=(f,t,g)=>{const s=AC.createBufferSource();s.buffer=nb;s.loop=true;const fl=AC.createBiquadFilter();fl.type=t;fl.frequency.value=f;const gg=AC.createGain();gg.gain.value=g;s.connect(fl);fl.connect(gg);gg.connect(ag);s.start();return fl};
rf=ns(5000,'lowpass',.35);const w=ns(300,'lowpass',.5);const lf=AC.createOscillator();lf.frequency.value=.12;const lg=AC.createGain();lg.gain.value=150;lf.connect(lg);lg.connect(w.frequency);lf.start();vols()}catch(e){}}
function vols(){if(!AC)return;mg.gain.value=O.v;sg.gain.value=O.e;ag.gain.value=O.a*.5}
function sfx(k,pan,vol){if(!AC)return;const t=AC.currentTime,s=AC.createBufferSource();s.buffer=nb;const f=AC.createBiquadFilter(),g=AC.createGain(),p=AC.createStereoPanner?AC.createStereoPanner():null;
const P={step:[500,.12,.07],door:[160,.4,.3],shot:[1800,.25,.5],hit:[300,.3,.4],click:[2500,.05,.1],creak:[700,1.5,.04],growl:[120,1.2,.2]}[k];f.type='lowpass';f.frequency.value=P[0];
g.gain.setValueAtTime(P[2]*(vol==null?1:vol),t);g.gain.exponentialRampToValueAtTime(.001,t+P[1]);s.connect(f);f.connect(g);if(p){p.pan.value=pan||0;g.connect(p);p.connect(sg)}else g.connect(sg);s.start(t,Math.random());s.stop(t+P[1])}
// ===== Entrada y bucle =====
let K,mdown=0,lastStep=0,nextCreak=10;
const lock=()=>{try{const r=$('g').requestPointerLock();r&&r.catch&&r.catch(()=>{})}catch(e){}};
document.addEventListener('mousemove',e=>{if(mode=='play'&&(document.pointerLockElement||e.buttons&2))G.a+=e.movementX*.0007*O.s});
document.addEventListener('pointerlockchange',()=>{if(!document.pointerLockElement&&mode=='play')setMode('pause')});
document.addEventListener('mousedown',e=>{if(mode=='play'&&e.button==0){if(!document.pointerLockElement)lock();attack()}});
function setMode(m){mode=m;['mm','op','ct','ps','go','inv'].forEach(i=>$(i).classList.add('hide'));$('hud').classList.toggle('hide',!(m=='play'||m=='inv'||m=='pause'));
const mp={menu:'mm',pause:'ps',over:'go',inv:'inv',win:'go'};if(mp[m])$(mp[m]).classList.remove('hide');if(m!='play'&&document.pointerLockElement)document.exitPointerLock();if(m=='inv')ui();if(m=='play'){hud();lock()}}
let backTo='mm';const show=(i,b)=>{['mm','op','ct','ps'].forEach(x=>$(x).classList.add('hide'));$(i).classList.remove('hide');backTo=b};
$('bn').onclick=()=>{audio();newGame();setMode('play')};$('bc').onclick=()=>{audio();if(load())setMode('play')};$('bo').onclick=()=>show('op','mm');$('bk').onclick=()=>show('ct','mm');
$('ob2').onclick=()=>show(backTo,'mm');$('ct2').onclick=()=>show(backTo,'mm');$('p1').onclick=()=>setMode('play');$('p2').onclick=()=>show('op','ps');$('p3').onclick=()=>show('ct','ps');$('p4').onclick=()=>setMode('menu');
$('g1').onclick=()=>{if(load())setMode('play');else{newGame();setMode('play')}};$('g2').onclick=()=>setMode('menu');
const ro=(i,k,f)=>$(i).oninput=e=>{O[k]=f(e.target);vols();if(k=='q')setQ(O.q)};
ro('o_s','s',e=>+e.value);ro('o_b','b',e=>+e.value);ro('o_f','f',e=>+e.value);ro('o_q','q',e=>+e.value);ro('o_v','v',e=>e.value/100);ro('o_e','e',e=>e.value/100);ro('o_a','a',e=>e.value/100);ro('o_h','h',e=>e.checked);ro('o_r','r',e=>e.checked);
function save(){try{localStorage.setItem('nc_save',JSON.stringify({G,DR,EN,it:ITL.map(i=>i.q),got:ITL.map(i=>i.got?1:0)}));hasSave=true;note('Partida guardada')}catch(e){note('No se pudo guardar')}}
function load(){try{const s=JSON.parse(localStorage.getItem('nc_save'));if(!s)return false;newGame();G=s.G;DR=s.DR;EN=s.EN;ITL.forEach((i,k)=>{i.q=s.it[k];i.got=s.got[k]});note('Partida cargada');return true}catch(e){return false}}
function attack(){if(cdn>0)return;if(!G.eq)return note('Sin arma equipada');const gun=G.eq=='pistola';if(gun&&G.mag<=0){cdn=.4;sfx('click');return note('Cargador vacío (R)')}
cdn=gun?.45:.75;if(gun){G.mag--;G.noise=14;sfx('shot');cam.k=1}else{G.noise=5;sfx('door',0,.5)}
let best=null,bd=9;for(const e of EN){if(e.hp<=0)continue;const dx=e.x-G.x,dy=e.y-G.y,d=Math.hypot(dx,dy),da=Math.abs(Math.atan2(Math.sin(Math.atan2(dy,dx)-G.a),Math.cos(Math.atan2(dy,dx)-G.a)));
if(d<(gun?12:1.7)&&da<.35/Math.max(1,d*.5)+.08&&d<bd&&los(G.x,G.y,e.x,e.y)){best=e;bd=d}}
if(best){best.hp-=gun?20:14;best.s='chase';best.lost=0;if(best.hp<=0)note('La sombra se disuelve en la niebla')}hud()}
function interact(){const fx=Math.cos(G.a),fy=Math.sin(G.a);for(const dd of[.7,1.2,1.6]){const k=((G.x+fx*dd)|0)+','+((G.y+fy*dd)|0),d=DR[k];if(d)return{d,k}}
let b=null,bd=1.5;ITL.concat(LT.filter(l=>!l.fl||l.ind)).forEach(o=>{if(o.got)return;const dx=o.x-G.x,dy=o.y-G.y,dist=Math.hypot(dx,dy);if(dist<bd&&(dx*fx+dy*fy)/dist>.75&&!(o.fl!=null&&o.p==null)){b=o;bd=dist}});return b&&{o:b}}
function act(){const t=interact();if(!t)return;if(t.d){const d=t.d;if(d.k=='D'){if(d.t&&((G.x|0)+','+(G.y|0))==t.k)return note('Sal del marco antes de cerrar');d.t=d.t?0:1;sfx('door')}
else if(d.k=='L'){if(has('llavec')){d.k='D';d.t=1;G.flagC=1;sfx('door');note('Abres el consultorio')}else note('Cerrada con llave')}
else if(d.k=='B'){if(has('palanca')){d.k='D';d.t=1;sfx('door');note('Arrancas los tablones')}else note('Tablones clavados. Necesitas una palanca.')}
else if(d.k=='G'){if(has('llavev')){G.fin=1}else note('La verja está cerrada con llave')}return}
const o=t.o;if(o.id){const left=add(o.id,o.q);if(left<o.q){note('Recoges: '+ITM[o.id].n+(o.q-left>1?' ×'+(o.q-left):''));sfx('click');if(o.id=='llavev'){G.fogB=.1;EN.forEach(e=>{if(e.hp>0&&e.k==0){e.s='alert';e.tm=2;e.lx=G.x;e.ly=G.y}});note('La niebla se espesa. Algo se mueve afuera.',1)}}o.q=left;if(!left)o.got=1;if(left)note('Inventario lleno');hud()}else save()}
function update(time,delta){const dt=Math.min(delta/1000,.05);tm+=dt;
if(mode=='menu'){cam.x=15;cam.y=9.5;cam.a=tm*.08-1;cam.h=.5;G=G||(newGame(),G);if(!LT)newGame();FL=0;render();return}
if(mode!='play'){return}
G.t+=dt;cdn-=dt;G.noise=Math.max(0,G.noise-dt*8);const k=K;
let ix=(k.D.isDown?1:0)-(k.A.isDown?1:0),iy=(k.W.isDown?1:0)-(k.S.isDown?1:0);G.a+=((k.RIGHT.isDown?1:0)-(k.LEFT.isDown?1:0))*dt*2.2;
const crouch=k.C.isDown||k.CTRL.isDown,mv=ix||iy,run=k.SHIFT.isDown&&mv&&!crouch&&G.st>0&&!G.tired;
if(G.st<=0)G.tired=1;if(G.st>25)G.tired=0;G.st=Math.max(0,Math.min(100,G.st+(run?-22:G.st<100?14:0)*dt));
const sp=(crouch?1.1:run?3.6:2.2),l=Math.hypot(ix,iy)||1,fx=Math.cos(G.a),fy=Math.sin(G.a);
const tx=(fx*iy-fy*ix)/l*sp,ty=(fy*iy+fx*ix)/l*sp,ac=Math.min(1,dt*(mv?9:12));vel.x+=(tx-vel.x)*ac;vel.y+=(ty-vel.y)*ac;
if(!hit(G.x+vel.x*dt,G.y,.22))G.x+=vel.x*dt;if(!hit(G.x,G.y+vel.y*dt,.22))G.y+=vel.y*dt;
if(k.SPACE.isDown&&pz==0){vz=2.6}if(pz>0||vz>0){vz-=9*dt;pz=Math.max(0,pz+vz*dt);if(pz==0)vz=0}
const spd=Math.hypot(vel.x,vel.y);bob+=spd*dt*2.4;if(spd>.5&&pz==0){G.noise=Math.max(G.noise,crouch?2:run?8:4);if(Math.sin(bob)<-.97&&time-lastStep>250){lastStep=time;sfx('step',0,crouch?.4:1)}}
cam.x=G.x;cam.y=G.y;cam.a=G.a;cam.h=.5+pz-(crouch?.2:0)+(O.h?Math.sin(bob)*.012*Math.min(1,spd/2):0);
// niebla y zona
const ci=IND(G.x,G.y),tg=ci?.075:(G.x>11&&G.x<16&&G.y<7.5?.15:.21)+G.fogB;G.fd+=(tg-G.fd)*dt*.8;dens=G.fd;rainO+=((ci?0:1)-rainO)*dt*2;
const mix=ci?1:0;FRc=[mix?20:44,mix?20:48,mix?22:50];if(AC)rf.frequency.value=ci?500:5000;
if(G.bat>0&&G.on)G.bat=Math.max(0,G.bat-dt*.55);
EN.forEach(e=>{if(e.hp>0){enemy(e,dt);const d=Math.hypot(e.x-G.x,e.y-G.y);if(e.s=='chase'&&d<9&&(tm|0)!=e.gt){e.gt=tm|0;if(!(tm%3<1))sfx('growl',Math.max(-1,Math.min(1,Math.sin(Math.atan2(e.y-G.y,e.x-G.x)-G.a))),Math.max(0,1-d/9))}}});
for(const d of Object.values(DR)){const p=d.o;d.o+=Math.sign(d.t-d.o)*Math.min(Math.abs(d.t-d.o),dt*2)}
if(AC&&time>nextCreak*1000){nextCreak=time/1000+12+Math.random()*14;sfx('creak',Math.random()*2-1)}
// interfaz
const t=interact();let pr='';if(t){if(t.d){const d=t.d;pr=d.k=='D'?(d.t?'E: cerrar puerta':'E: abrir puerta'):d.k=='G'?'E: abrir la verja':d.k=='B'?'E: arrancar tablones':'E: abrir con llave'}else pr=t.o.id?'E: recoger '+ITM[t.o.id].n:'E: guardar partida'}$('pr').textContent=pr;
$('bh').style.width=G.hp+'%';$('bs').style.width=G.st+'%';$('bt').textContent=G.on?Math.round(G.bat)+'%':'apagada';$('ch').style.display=O.r?'block':'none';$('ob').textContent=objective();
if(G.hp<=0){$('gt').textContent='Fin de la partida';$('gx').textContent='La niebla se cierra sobre Elena.';$('g1').classList.remove('hide');setMode('over');return}
if(G.fin){$('gt').textContent='Elena sale del pueblo';$('gx').textContent='La verja cede. Atrás, la niebla guarda el nombre de Mateo. Fin del primer acto.';$('g1').classList.add('hide');setMode('win');return}
render()}
window.addEventListener('keydown',e=>{if(!K)return;const c=e.code;
if(mode=='play'){if(c=='Tab'||c=='KeyI'){e.preventDefault();setMode('inv')}else if(c=='Escape')setMode('pause');else if(c=='KeyE')act();else if(c=='KeyR')reload();else if(c=='KeyF')G.on=!G.on;else if(/^Digit[1-5]$/.test(c)){const id=G.quick[+c[5]-1];id?useId(id):note('Acceso rápido vacío');hud()}}
else if(mode=='inv'&&(c=='Escape'||c=='Tab'||c=='KeyI')){e.preventDefault();setMode('play')}else if(mode=='pause'&&c=='Escape')setMode('play')});
window.addEventListener('keyup',e=>{});
if(window.Phaser){new Phaser.Game({type:Phaser.CANVAS,parent:'g',width:960,height:540,pixelArt:true,backgroundColor:'#050606',scale:{mode:Phaser.Scale.FIT,autoCenter:Phaser.Scale.CENTER_BOTH},
scene:{create(){sc=this;img=this.add.image(0,0,'__DEFAULT').setOrigin(0);newGame();setQ(O.q);$('bc').disabled=!hasSave;
K=this.input.keyboard.addKeys('W,A,S,D,SHIFT,C,CTRL,SPACE,LEFT,RIGHT',false);this.input.keyboard.addCapture('TAB,SPACE,LEFT,RIGHT')},update}})}
</script></body></html>