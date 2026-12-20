# Mesa<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#0b0b10">
<title>Mesa</title>
<meta name="claude:search" content="Mesa é um player de música para celular com visual escuro de mesa de som. Toca arquivos do aparelho e tem preamp, equalizador paramétrico de 10 bandas com faders e knobs, compressor, limiter e volume master. Parecido com apps de mixer e equalizador.">
<style>
:root{--bg:#0b0b10;--card:#14141c;--ln:#23232f;--tx:#e8e8f0;--ac:#b388ff;--ac2:#7c4dff;--g:#22d33a;--st:#86868c;--ink:#26262a;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;background:var(--bg);color:var(--tx);font-family:system-ui,sans-serif;padding:12px}
h1{font-size:20px;margin:4px 0 10px;letter-spacing:3px;color:var(--ac)}
h2{font-size:14px;margin:0 0 10px;font-weight:600;color:var(--tx)}
.card{background:var(--card);border:1px solid var(--ln);border-radius:14px;padding:12px;margin-bottom:12px}
button,label.btn{background:var(--ac2);color:#fff;border:0;border-radius:10px;padding:10px 14px;font-size:14px;display:inline-block;font-family:inherit}
button.sec{background:var(--ln)}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
#title{font-size:15px;margin:10px 0 6px;min-height:20px}
input[type=range].hz{width:100%;accent-color:var(--g);margin:6px 0}
ul{list-style:none;padding:0;margin:8px 0 0;max-height:300px;overflow:auto}
li{padding:8px;border-bottom:1px solid var(--ln);font-size:13px}
li.on{color:var(--ac)}
.blk{background:var(--st);border-radius:22px;padding:14px;margin-bottom:12px;color:#111}
.blk h2{color:#111;display:flex;justify-content:space-between;align-items:center}
.kr{display:flex;flex-wrap:wrap;gap:14px 12px;justify-content:center}
.kw{display:flex;flex-direction:column;align-items:center;gap:6px}
.dial{width:62px;height:62px;border-radius:50%;background:#fff;border:3px solid var(--ink);position:relative;touch-action:none}
.dial i{position:absolute;inset:0}
.dial i::after{content:"";position:absolute;left:50%;top:7px;width:5px;height:11px;margin-left:-2.5px;background:#666;border-radius:3px}
.pill{background:#fff;color:#111;border-radius:10px;padding:3px 8px;font-size:11px;text-align:center;min-width:56px;line-height:1.3}
.pill b{display:block;font-size:12px}
.tg{background:var(--ink);color:#fff;padding:5px 12px;font-size:12px;border-radius:14px}
.tg.on{background:var(--g);color:#06220c}
#bands{display:flex;gap:10px;overflow-x:auto;padding-bottom:8px}
.strip{flex:0 0 156px;background:var(--st);border-radius:22px;padding:10px;display:flex;gap:6px;height:340px}
.sl{display:flex;flex-direction:column;align-items:center;justify-content:space-between;width:56px}
.sr{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:space-between}
.pill.ty{border:0;font-weight:700;width:100%}
.fd{--p:50%;-webkit-appearance:none;appearance:none;background:transparent;writing-mode:vertical-lr;direction:rtl;height:215px;width:44px;margin:0}
.fd::-webkit-slider-runnable-track{width:4px;border-radius:2px;background:linear-gradient(to top,var(--g) var(--p),#555 var(--p))}
.fd::-moz-range-track{width:4px;border-radius:2px;background:linear-gradient(to top,var(--g) var(--p),#555 var(--p))}
.fd::-webkit-slider-thumb{-webkit-appearance:none;width:36px;height:56px;border-radius:18px;background:#fff;border:3px solid var(--ink);margin-left:-16px}
.fd::-moz-range-thumb{width:30px;height:50px;border-radius:18px;background:#fff;border:3px solid var(--ink)}
.tabs{display:flex;gap:6px;margin-bottom:12px;position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:var(--bg);padding:4px 0}
.tabs button{flex:1;background:var(--ln);padding:10px 4px}
.tabs button.on{background:var(--ac2)}
.hd{display:flex;justify-content:space-between;align-items:center}
#lock{padding:8px 12px;font-size:13px}
#lock.on{background:#c62828}
.tab{display:none}
.tab.on{display:block}
body.locked .strip,body.locked .blk{pointer-events:none;opacity:.55}
body.locked #reset{pointer-events:none;opacity:.5}
.pill span{cursor:pointer;display:block}
.ed{width:52px;font-size:12px;text-align:center;border:2px solid var(--ac2);border-radius:6px;padding:2px;background:#fff;color:#111}
.pill.ty{padding:4px;display:flex;justify-content:center}
.pill.ty svg{width:44px;height:24px;stroke:#111;fill:none;stroke-width:2.4;stroke-linecap:round}
.ov{position:fixed;inset:0;background:rgba(0,0,0,.6);display:none;align-items:flex-end;z-index:20}
.ov.on{display:flex}
.sheet{background:var(--card);width:100%;border-radius:18px 18px 0 0;padding:8px 16px calc(16px + env(safe-area-inset-bottom,0px));max-height:80%;overflow:auto}
.opt{display:flex;align-items:center;gap:16px;padding:12px 4px;border-bottom:1px solid var(--ln);width:100%;background:none;color:var(--tx);text-align:left;border-radius:0;font-weight:600}
.opt svg{width:44px;height:24px;stroke:var(--tx);fill:none;stroke-width:2.4;stroke-linecap:round}
.srch{width:100%;margin-top:10px;padding:10px;border-radius:10px;border:1px solid var(--ln);background:var(--bg);color:var(--tx);font-size:14px}
.chips{display:flex;gap:8px;overflow-x:auto;margin-bottom:10px;padding-bottom:4px}
.chips button{background:var(--ln);white-space:nowrap;padding:8px 14px;font-size:13px}
li small{display:block;color:#8a8a99;font-size:11px}
body.locked .chips{pointer-events:none;opacity:.5}
.uc{display:flex;flex:none;border-radius:10px;overflow:hidden;border:1px solid var(--ac2)}
.uc button{border-radius:0;white-space:nowrap;padding:8px 12px;font-size:13px;background:var(--ln)}
.uc button.sec{padding:8px 10px;color:#ff8a80}
.nt{font-size:12px;color:#ffb74d;margin-top:8px}
.act{background:var(--ac2)!important}
#mini{display:none;position:fixed;left:0;right:0;bottom:0;z-index:6;align-items:center;gap:8px;background:var(--card);border-top:1px solid var(--ln);padding:8px 12px calc(8px + env(safe-area-inset-bottom,0px))}
#mini span{flex:1;font-size:13px;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}
body[data-tab=te] #mini,body[data-tab=td] #mini{display:flex}
body[data-tab=te],body[data-tab=td]{padding-bottom:84px}
.spec{width:100%;height:64px;display:block;background:var(--bg);border-radius:10px;margin:8px 0}
body.locked .dj{pointer-events:auto;opacity:1}
#lps{font-size:12px;background:#fff;color:#111;border-radius:10px;padding:4px 10px}
.mtr{height:12px;background:#555;border-radius:6px;overflow:hidden;position:relative}
.mtr i{position:absolute;left:0;top:0;bottom:0;width:0;background:var(--g)}
.mrow{display:grid;grid-template-columns:92px 1fr 62px;gap:8px;align-items:center;font-size:12px;margin:8px 0}
#clip{background:var(--ink);color:#fff;border-radius:8px;padding:2px 8px;font-size:11px}
#clip.on{background:#e53935}
.curva{width:100%;height:120px;display:block;background:var(--bg);border-radius:10px;margin:8px 0}
li{display:flex;align-items:center;gap:8px}
.lt{flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.lt small{overflow:hidden;text-overflow:ellipsis}
.lb{display:flex;gap:4px;flex:none}
.lb button{padding:6px 9px;background:var(--ln);font-size:13px;border-radius:8px}
</style>
</head>
<body>
<div class="hd"><h1>MESA</h1><button class="sec" id="lock">Travar mesa</button></div>
<div class="tabs"><button class="on" data-t="tp">Player</button><button data-t="te">Equalizador</button><button data-t="td">Dinâmica</button></div>
<div class="tab on" id="tp">

<div class="card">
<div class="row">
<button id="folder">Escolher pasta</button>
<label class="btn">Músicas<input id="files" type="file" accept="audio/*" multiple hidden></label>
<input id="dir" type="file" webkitdirectory multiple hidden>
<button class="sec" id="prev">&#9198;</button>
<button id="play">&#9654;</button>
<button class="sec" id="next">&#9197;</button>
<button class="sec" id="shuf">Aleatório</button>
<button class="sec" id="rep">Repetir</button>
</div>
<div id="title">Nenhuma música</div>
<input id="seek" class="hz" type="range" min="0" max="100" value="0" step="0.1" aria-label="Posição">
<div class="row"><span>Volume</span><span id="vv">80%</span></div>
<input id="vol" class="hz" type="range" min="0" max="1" value="0.8" step="0.01" aria-label="Volume">
<input id="q" class="srch" type="search" placeholder="Buscar na biblioteca">
<ul id="list"></ul>
</div>

</div>
<div class="tab" id="td">
<div class="blk"><h2>Preamp</h2><div class="kr" id="pre"></div></div>

<div class="blk"><h2>Compressor <button class="tg" id="cOn">OFF</button></h2><div class="kr" id="comp"></div></div>

<div class="blk"><h2>Limiter <button class="tg on" id="lOn">ON</button></h2><div class="kr" id="lim"></div></div>
</div>

<div class="card">
<h2>Equalizador de 10 bandas <button class="sec" id="reset" style="float:right;padding:6px 10px;font-size:12px">Zerar EQ</button></h2>
<div id="bands"></div>
</div>

<div id="mini"><button class="sec" id="mp">&#9198;</button><span id="mt">Nenhuma música</span><button id="mpl">&#9654;</button><button class="sec" id="mn">&#9197;</button></div>
<audio id="audio"></audio>

<script>
const A=document.getElementById('audio');
const TY=['lowpass','highpass','bandpass','peaking','lowshelf','highshelf','bandpass'];
const TN=['Passagem baixa','Passagem alta','Passagem de banda','Pico de banda','Teto baixo','Teto alto','Passa-banda (APO)'];
const IC=['M2 6H16C27 6 31 12 42 20','M2 20C13 12 17 6 28 6H42','M2 20C10 20 13 5 22 5S34 20 42 20','M2 20C14 20 18 4 22 4S30 20 42 20','M2 6H14C21 6 22 18 30 18H42','M2 18H14C22 18 23 6 30 6H42','M2 20C10 20 13 5 22 5S34 20 42 20'];
const svg=k=>`<svg viewBox="0 0 44 24"><path d="${IC[k]}"/></svg>`;
const F=[31,62,125,250,500,1000,2000,4000,8000,16000];
const T=[4,3,3,3,3,3,3,3,3,5];
const S={pre:0,cOn:false,thr:-24,ratio:4,atk:10,rel:250,knee:30,mk:0,lOn:true,lthr:-1,vol:0.8};
const db=x=>Math.pow(10,x/20);
const fmt=(v,d=1)=>v.toFixed(d).replace('.',',');
let ctx,pre,comp,mk,lim,mas,an,wet,byp,hp,fx,nv,fl=[];

function init(){
 if(ctx)return;
 ctx=new (window.AudioContext||window.webkitAudioContext)();
 const s=ctx.createMediaElementSource(A);
 pre=ctx.createGain();nv=ctx.createGain();s.connect(nv);nv.connect(pre);
 let n=pre;
 F.forEach((f,i)=>{
  const b=ctx.createBiquadFilter();
  b.type=TY[T[i]];b.frequency.value=f;b.Q.value=1;b.gain.value=0;
  n.connect(b);n=b;fl.push(b);
 });
 comp=ctx.createDynamicsCompressor();mk=ctx.createGain();
 lim=ctx.createDynamicsCompressor();mas=ctx.createGain();
 lim.knee.value=0;lim.attack.value=0.001;lim.release.value=0.1;
 hp=ctx.createBiquadFilter();hp.type='highpass';hp.Q.value=0.707;n.connect(hp);hp.connect(comp);comp.connect(mk);mk.connect(lim);wet=ctx.createGain();byp=ctx.createGain();lim.connect(wet);wet.connect(mas);s.connect(byp);byp.connect(mas);an=ctx.createAnalyser();an.fftSize=256;an.smoothingTimeConstant=0.8;fx=ctx.createGain();mas.connect(fx);fx.connect(an);an.connect(ctx.destination);
 ap();
}
function ap(){
 if(!ctx)return;
 pre.gain.value=db(S.pre);
 comp.threshold.value=S.cOn?S.thr:0;
 comp.ratio.value=S.cOn?S.ratio:1;
 comp.attack.value=S.atk/1000;
 comp.release.value=S.rel/1000;
 comp.knee.value=S.knee;
 mk.gain.value=db(S.cOn?S.mk:0);
 lim.threshold.value=S.lOn?S.lthr:0;
 lim.ratio.value=S.lOn?20:1;
 hp.frequency.value=S.hOn?S.hpf:1;mas.gain.value=S.vol;ab();aplicarNV(pl[cur]);
}

function knob(name,min,max,def,f,cb,log){
 const w=document.createElement('div');w.className='kw';
 w.innerHTML='<div class="dial"><i></i></div><div class="pill"><b>'+name+'</b><span></span></div>';
 const dial=w.firstChild,ic=dial.firstChild,sp=w.querySelector('span');
 const to=v=>log?Math.log(v/min)/Math.log(max/min):(v-min)/(max-min);
 const from=t=>log?min*Math.pow(max/min,t):min+t*(max-min);
 let t=to(def),y0=null,t0=0;
 const set=(nt,fire)=>{
  t=Math.min(1,Math.max(0,nt));
  const v=from(t);
  ic.style.transform='rotate('+(-135+270*t)+'deg)';
  sp.textContent=f(v);
  if(fire)cb(v);
 };
 dial.addEventListener('pointerdown',e=>{dial.setPointerCapture(e.pointerId);y0=e.clientY;t0=t;});
 dial.addEventListener('pointermove',e=>{if(y0!==null)set(t0+(y0-e.clientY)/160,true);});
 const up=()=>{y0=null};
 dial.addEventListener('pointerup',up);dial.addEventListener('pointercancel',up);
 dial.addEventListener('dblclick',()=>set(to(def),true));
 sp.onclick=()=>ed(sp,min,max,v=>set(to(v),true));
 set(t,false);
 w.setV=v=>set(to(v),true);w.getV=()=>from(t);
 return w;
}
const K=(id,name,min,max,key,f,log)=>document.getElementById(id).append(
 knob(name,min,max,S[key],f,v=>{S[key]=v;init();ap();},log));
const dB=v=>fmt(v)+' dB',ms=v=>Math.round(v)+' ms';

K('pre','Ganho',-12,12,'pre',dB);
K('comp','Limiar',-60,0,'thr',dB);
K('comp','Razão',1,20,'ratio',v=>fmt(v)+':1');
K('comp','Ataque',1,200,'atk',ms,true);
K('comp','Soltura',10,1000,'rel',ms,true);
K('comp','Joelho',0,40,'knee',dB);
K('comp','Makeup',0,12,'mk',dB);
K('lim','Teto',-20,0,'lthr',dB);

function tog(id,key){
 const b=document.getElementById(id);
 b.onclick=()=>{S[key]=!S[key];b.textContent=S[key]?'ON':'OFF';b.classList.toggle('on',S[key]);init();ap();};
}
tog('cOn','cOn');tog('lOn','lOn');

const FD=[];
F.forEach((f,i)=>{
 const d=document.createElement('div');d.className='strip';
 d.innerHTML='<div class="sl"><input class="fd" type="range" min="-18" max="18" step="0.1" value="0" aria-label="Ganho banda '+(i+1)+'"><div class="pill"><b>Ganho</b><span>0,0</span></div></div><div class="sr"><button class="pill ty">'+svg(T[i])+'</button></div>';
 const sr=d.querySelector('.sr'),fd=d.querySelector('.fd'),gv=d.querySelector('.sl span'),ty=d.querySelector('.ty');
 FD.push([fd,gv]);
 const paint=()=>{fd.style.setProperty('--p',((+fd.value+18)/36*100)+'%');gv.textContent=fmt(+fd.value);};
 paint();
 fd.oninput=()=>{init();fl[i].gain.value=+fd.value;paint();};
 gv.onclick=()=>ed(gv,-18,18,v=>{fd.value=Math.round(v*10)/10;fd.oninput();});
 ty.onclick=()=>pick(i,ty);
 sr.append(
  knob('Q',0.1,18,1,v=>fmt(v,2),v=>{init();fl[i].Q.value=v;},true),
  knob('Freq',20,20000,f,v=>Math.round(v),v=>{init();fl[i].frequency.value=v;},true)
 );
 sr.insertBefore(ty,sr.firstChild);
 document.getElementById('bands').appendChild(d);
});
document.getElementById('reset').onclick=()=>{
 FD.forEach(([fd,gv],i)=>{fd.value=0;fd.style.setProperty('--p','50%');gv.textContent='0,0';if(ctx)fl[i].gain.value=0;});
};

let pl=[],cur=-1;
const ul=document.getElementById('list'),pb=document.getElementById('play');
function lista(){
 ul.innerHTML='';
 const nz=s=>s.normalize('NFD').replace(/[\u0300-\u036f]/g,'').toLowerCase().replace(/[_.\-]+/g,' ');const qs=nz(document.getElementById('q').value||'').split(/\s+/).filter(Boolean);
 const VS=visiveis();
 VS.forEach((f,vi)=>{
  const i=pl.indexOf(f),m=META.get(kf(f))||{},rel=relp(f);
  if(qs.length){const r=nz(rel+' '+(m.title||'')+' '+(m.artist||'')+' '+(m.album||''));if(!qs.every(x=>r.includes(x)))return;}
  const li=document.createElement('li');if(i===cur)li.className='on';
  const tx=document.createElement('div');tx.className='lt';tx.textContent=m.title||f.name;
  const d=rel.includes('/')?rel.slice(0,rel.lastIndexOf('/')):'';
  const sub=[m.artist,m.album,m.dur?mmss(m.dur):'',m.bpm?m.bpm+' BPM':'',d].filter(Boolean).join(' · ');
  if(sub){const sm=document.createElement('small');sm.textContent=sub;tx.appendChild(sm);}
  li.appendChild(tx);
  const bs=document.createElement('div');bs.className='lb';
  [[FAV.has(kf(f))?'♥':'♡','Favoritar',()=>fav(f)],['⏭','Tocar a seguir',()=>fila(f,true)],['+','Adicionar à fila',()=>fila(f,false)],['⋯','Mais opções',()=>mais(f)]].forEach(([t,a,fn])=>{
   const b=document.createElement('button');b.textContent=t;b.setAttribute('aria-label',a);b.onclick=e=>{e.stopPropagation();fn();};bs.appendChild(b);
  });
  li.appendChild(bs);li.onclick=()=>{tocar(i);if(vista!=='Tudo'){Q.length=0;Q.push(...VS.slice(vi+1));qui();}};ul.appendChild(li);
 });
}
function tocar(i){
 if(!pl.length)return;
 init();ctx.resume();
 if(cur>=0&&pl[cur]&&!back){H.push(pl[cur]);if(H.length>50)H.shift();}cur=(i+pl.length)%pl.length;
 A.src=URL.createObjectURL(pl[cur]);A.play();
 document.getElementById('title').textContent=pl[cur].name;faixaInfo(pl[cur].name);capa(pl[cur]);
 pb.innerHTML='&#9208;';lista();
}
document.getElementById('files').onchange=e=>{carregar([...pl,...e.target.files]);e.target.value='';};
pb.onclick=()=>{
 if(!pl.length)return;
 init();ctx.resume();
 if(cur<0){tocar(0);return;}if(A.paused){A.play();pb.innerHTML='&#9208;';}else{A.pause();pb.innerHTML='&#9654;';}
};
document.getElementById('next').onclick=()=>prox(false);
document.getElementById('prev').onclick=()=>ant();
A.onended=()=>prox(true);
const seek=document.getElementById('seek');
A.ontimeupdate=()=>{if(A.duration)seek.value=A.currentTime/A.duration*100;};
seek.oninput=()=>{if(A.duration)A.currentTime=seek.value/100*A.duration;};
const vol=document.getElementById('vol');
vol.oninput=()=>{S.vol=+vol.value;document.getElementById('vv').textContent=Math.round(S.vol*100)+'%';init();ap();};
function ed(sp,min,max,apply){
 if(sp.firstChild&&sp.firstChild.tagName==='INPUT')return;
 const old=sp.textContent,inp=document.createElement('input');
 inp.className='ed';inp.type='text';inp.inputMode='decimal';inp.placeholder=old;
 sp.textContent='';sp.appendChild(inp);inp.focus();
 let done=false;
 const fin=()=>{if(done)return;done=true;const v=parseFloat(inp.value.replace(',','.'));if(isNaN(v))sp.textContent=old;else apply(Math.min(max,Math.max(min,v)));};
 inp.onkeydown=e=>{if(e.key==='Enter')inp.blur();if(e.key==='Escape'){done=true;sp.textContent=old;}};
 inp.onblur=fin;
}
const ov=document.createElement('div');ov.className='ov';ov.innerHTML='<div class="sheet"></div>';document.body.appendChild(ov);
function pick(i,btn){
 ov.firstChild.innerHTML=TN.map((n,k)=>'<button class=opt data-k='+k+'>'+svg(k)+n+'</button>').join('');
 ov.classList.add('on');
 ov.onclick=e=>{const b=e.target.closest('.opt');if(b){T[i]=+b.dataset.k;btn.innerHTML=svg(T[i]);init();fl[i].type=TY[T[i]];}ov.classList.remove('on');};
}
const eq=document.getElementById('bands').parentElement;eq.id='te';eq.classList.add('tab');
document.querySelectorAll('.tabs button').forEach(b=>b.onclick=()=>{
 document.querySelectorAll('.tabs button').forEach(x=>x.classList.toggle('on',x===b));
 document.querySelectorAll('.tab').forEach(t=>t.classList.toggle('on',t.id===b.dataset.t));
 document.body.dataset.tab=b.dataset.t;
});
const lk=document.getElementById('lock');
lk.onclick=()=>{const l=document.body.classList.toggle('locked');lk.textContent=l?'Mesa travada':'Travar mesa';lk.classList.toggle('on',l);};
const AUD=/\.(mp3|m4a|aac|flac|wav|ogg|opus|wma|amr)$/i;
const isAud=f=>f.type.startsWith('audio/')||AUD.test(f.name);
const relp=f=>f.rel||f.webkitRelativePath||f.name;
function carregar(files){
 const now=cur>=0?pl[cur]:null,seen=new Set();
 pl=files.filter(isAud).filter(f=>{const k=relp(f)+f.size;if(seen.has(k))return false;seen.add(k);return true;}).sort(cmp);
 cur=now?pl.indexOf(now):-1;lista();persistir();metas();
 document.getElementById('q').placeholder=pl.length+' músicas. Buscar na biblioteca';
 if(!now)document.getElementById('title').textContent=pl.length?'Biblioteca pronta: toque numa música':'Nenhuma música encontrada. Use o botão Músicas e selecione várias faixas';
}
async function varrer(dir,pre,out){
 for await(const [n,h] of dir.entries()){
  if(h.kind==='file'){const f=await h.getFile();f.rel=pre+n;out.push(f);}
  else await varrer(h,pre+n+'/',out);
 }
}
document.getElementById('folder').onclick=async()=>{
 if(window.showDirectoryPicker){
  try{const d=await window.showDirectoryPicker({mode:'read'});const out=[];await varrer(d,'',out);carregar([...pl,...out]);}
  catch(e){if(e.name!=='AbortError')document.getElementById('dir').click();}
 }else document.getElementById('dir').click();
};
document.getElementById('dir').onchange=e=>{carregar([...pl,...e.target.files]);e.target.value='';};
document.getElementById('q').oninput=lista;
const PR={'Zerado':[0,0,0,0,0,0,0,0,0,0],'Grave pesado':[3,5,4,2,0,0,0,0,0,0],'Funk':[4,5,3,-1,-2,0,1,2,2,1],'Techno':[3,4,2,0,-2,-1,1,2,3,2],'Deep house':[3,4,2,1,-1,-1,0,1,1,1],'Vocal':[-3,-2,-1,0,2,3,3,1,0,-1],'Brilho':[0,0,0,0,0,1,2,3,4,3],'Loudness':[2,3,1,0,-1,0,0,1,3,2]};
const PF={'Plana':[0,0,0,0,0,0,0,0,0,0],'Curva em V':[-3,-3,-2,0,1,2,2,0,-2,-3],'Grave fraco':[-6,-3,2,2,0,0,0,0,0,0],'Abafada':[0,0,0,0,0,1,2,3,4,4],'Brilhante':[0,0,0,0,0,0,-1,-2,-3,-3]};
const DT=[4,3,3,3,3,3,3,3,3,5];
let curPr=null,prof='Plana';
try{const sv=localStorage.getItem('mesa.prof');if(sv&&PF[sv])prof=sv;}catch(e){}
const pnote=document.createElement('div');pnote.className='nt';pnote.style.color='#8a8a99';
function autoPre(){
 init();
 const N=120,fr=new Float32Array(N).map((_,i)=>20*Math.pow(1000,i/(N-1))),sum=new Float32Array(N),m=new Float32Array(N),ph=new Float32Array(N);
 fl.forEach(f=>{f.getFrequencyResponse(fr,m,ph);for(let i=0;i<N;i++){const d=20*Math.log10(m[i]);if(isFinite(d))sum[i]+=d;}});
 const pk=Math.max(0,Math.max(...sum)),v=-Math.min(12,Math.ceil(pk*2)/2);
 dyk[0].setV(v);
 return v;
}
function usarPr(){
 if(!curPr)return;
 const off=curPr==='Zerado'?PF['Plana']:PF[prof];
 const g=PR[curPr].map((x,i)=>Math.max(-18,Math.min(18,x+off[i])));
 aplicar({g,q:Array(10).fill(1),f:F,t:[...DT]});
 const v=autoPre();
 pnote.textContent=v<0?'Caixa: '+prof+'. Preamp ajustado para '+fmt(v)+' dB, pra não distorcer.':'Caixa: '+prof+'. Sem ajuste de preamp.';
}
const ch=document.createElement('div');ch.className='chips';
Object.keys(PR).forEach(n=>{
 const b=document.createElement('button');b.textContent=n;
 b.onclick=()=>{curPr=n;usarPr();ch.querySelectorAll('button').forEach(x=>{x.style.background=x===b?'var(--ac2)':'';});};
 ch.appendChild(b);
});
const bd=document.getElementById('bands');bd.parentElement.insertBefore(ch,bd);
const strips=[...document.querySelectorAll('.strip')];
let UP={},canStore=true;
try{UP=JSON.parse(localStorage.getItem('mesa.presets')||'{}');localStorage.setItem('mesa.t','1');localStorage.removeItem('mesa.t');}catch(e){canStore=false;}
const persist=()=>{try{localStorage.setItem('mesa.presets',JSON.stringify(UP));}catch(e){canStore=false;}};
const DK=['pre','thr','ratio','atk','rel','knee','mk','lthr'];
const dyk=[...document.querySelectorAll('#pre .kw,#comp .kw,#lim .kw')];
function aplicarD(d){
 DK.forEach((k,i)=>{if(d[k]!==undefined)dyk[i].setV(d[k]);});
 ['cOn','lOn'].forEach(k=>{if(d[k]===undefined)return;S[k]=d[k];const b=document.getElementById(k);b.textContent=S[k]?'ON':'OFF';b.classList.toggle('on',S[k]);});
 init();ap();
}
function capt(){return{g:FD.map(x=>+x[0].value),q:strips.map(s=>+s.querySelectorAll('.kw')[0].getV().toFixed(2)),f:strips.map(s=>Math.round(s.querySelectorAll('.kw')[1].getV())),t:[...T],d:Object.fromEntries([...DK,'cOn','lOn'].map(k=>[k,S[k]]))};}
function aplicar(p){
 if(p.d)aplicarD(p.d);
 p.g.forEach((g,i)=>{
  const s=strips[i],fd=FD[i][0],ks=s.querySelectorAll('.kw');
  fd.value=g;fd.oninput();ks[0].setV(p.q[i]);ks[1].setV(p.f[i]);
  T[i]=p.t[i];s.querySelector('.ty').innerHTML=svg(p.t[i]);init();fl[i].type=TY[p.t[i]];
 });
}
function sheet(html,close){const sh=ov.firstChild;sh.innerHTML=html;ov.classList.add('on');ov.onclick=e=>{if(e.target===ov)ov.classList.remove('on');};return sh;}
function salvarUI(){
 const sh=sheet('<h2>Salvar preset</h2><div class="nt" style="color:var(--tx);margin:0 0 8px">Guarda o equalizador, o preamp, o compressor e o limiter.</div><input id="pn" class="srch" placeholder="Nome do preset" maxlength="24"><div class="row" style="margin-top:12px"><button id="ps">Salvar</button><button class="sec" id="pc">Cancelar</button></div>'+(canStore?'':'<div class="nt">Este navegador não guarda dados: o preset some quando você fechar a página.</div>'));
 const pn=sh.querySelector('#pn'),ps=sh.querySelector('#ps');
 pn.oninput=()=>{ps.textContent=UP[pn.value.trim()]?'Substituir':'Salvar';};
 sh.querySelector('#pc').onclick=()=>ov.classList.remove('on');
 ps.onclick=()=>{const n=pn.value.trim();if(!n)return;UP[n]=capt();persist();renderU();ov.classList.remove('on');};
 pn.focus();
}
function apagarUI(n){
 const sh=sheet('<h2></h2><div class="row" style="margin-top:12px"><button id="pa" style="background:#c62828">Apagar</button><button class="sec" id="pc">Cancelar</button></div>');
 sh.firstChild.textContent='Apagar o preset “'+n+'”?';
 sh.querySelector('#pc').onclick=()=>ov.classList.remove('on');
 sh.querySelector('#pa').onclick=()=>{delete UP[n];persist();renderU();ov.classList.remove('on');};
}
const uch=document.createElement('div');uch.className='chips';
function renderU(){
 uch.innerHTML='';
 const add=document.createElement('button');add.textContent='+ Salvar atual';add.style.background='var(--g)';add.style.color='#06220c';add.onclick=salvarUI;uch.appendChild(add);const bkp=document.createElement('button');bkp.textContent='Backup';bkp.onclick=backupUI;uch.appendChild(bkp);
 Object.keys(UP).forEach(n=>{
  const g=document.createElement('span');g.className='uc';
  const b=document.createElement('button');b.textContent=n;b.onclick=()=>aplicar(UP[n]);
  const x=document.createElement('button');x.textContent='×';x.className='sec';x.setAttribute('aria-label','Apagar '+n);x.onclick=()=>apagarUI(n);
  g.append(b,x);uch.appendChild(g);
 });
}
renderU();bd.parentElement.insertBefore(uch,bd);
let shuf=false,rep=0;
const RL=['Repetir','Repetir tudo','Repetir 1'];
function prox(auto){
 if(!pl.length)return;
 if(auto&&rep===2){tocar(cur);return;}
 if(Q.length){let f=Q.shift();while(f&&!pl.includes(f))f=Q.shift();qui();if(f){tocar(pl.indexOf(f));return;}}
 if(shuf){let n=Math.floor(Math.random()*pl.length);if(pl.length>1&&n===cur)n=(n+1)%pl.length;tocar(n);return;}
 if(auto&&rep===0&&cur>=pl.length-1){pb.innerHTML='&#9654;';return;}
 tocar(cur+1);
}
const sb=document.getElementById('shuf'),rb=document.getElementById('rep');
sb.onclick=()=>{shuf=!shuf;sb.classList.toggle('act',shuf);};
rb.onclick=()=>{rep=(rep+1)%3;rb.textContent=RL[rep];rb.classList.toggle('act',rep>0);};
function faixaInfo(n){
 document.getElementById('mt').textContent=n;
 if(window.novaFaixa)window.novaFaixa();
 if('mediaSession' in navigator&&window.MediaMetadata)navigator.mediaSession.metadata=new MediaMetadata({title:n.replace(/\.[^.]+$/,''),artist:'Mesa'});
}
if('mediaSession' in navigator){
 const M=navigator.mediaSession,h=(a,f)=>{try{M.setActionHandler(a,f);}catch(e){}};
 h('play',()=>{init();ctx.resume();A.play();});
 h('pause',()=>A.pause());
 h('previoustrack',()=>ant());
 h('nexttrack',()=>prox(false));
 h('seekto',e=>{A.currentTime=e.seekTime;});
}
const mpl=document.getElementById('mpl');
A.addEventListener('play',()=>{pb.innerHTML='&#9208;';mpl.innerHTML='&#9208;';});
A.addEventListener('pause',()=>{pb.innerHTML='&#9654;';mpl.innerHTML='&#9654;';});
mpl.onclick=()=>pb.click();
document.getElementById('mp').onclick=()=>ant();
document.getElementById('mn').onclick=()=>prox(false);
const D=new Uint8Array(128);
function mkSpec(card,before){const c=document.createElement('canvas');c.className='spec';card.insertBefore(c,before);}
mkSpec(document.getElementById('tp').firstElementChild,document.getElementById('seek'));
mkSpec(eq,eq.querySelector('.chips'));
function draw(){
 requestAnimationFrame(draw);
 medir();
 if(!an||A.paused)return;
 an.getByteFrequencyData(D);
 document.querySelectorAll('.spec').forEach(c=>{
  if(!c.offsetParent)return;
  const w=c.clientWidth,h=c.clientHeight;
  if(c.width!==w)c.width=w;
  if(c.height!==h)c.height=h;
  const x=c.getContext('2d'),N=32,bw=w/N;
  x.clearRect(0,0,w,h);
  for(let i=0;i<N;i++){
   const v=D[Math.floor(Math.pow(i/N,1.8)*D.length*0.8)]/255;
   x.fillStyle='hsl('+(275-v*70)+',90%,'+(48+v*14)+'%)';
   x.fillRect(i*bw+1,h-v*h,bw-2,Math.max(2,v*h));
  }
 });
}
draw();
const dj=document.createElement('div');dj.className='blk dj';
dj.innerHTML='<h2>DJ <button class="tg on" id="pit">Tom: mantido</button></h2><div class="kr" id="djk"></div><div class="kr" style="margin-top:14px"><button class="tg" id="la">Marcar A</button><button class="tg" id="lb">Marcar B</button><button class="tg" id="lo">Loop</button><button class="tg" id="lc">Limpar</button><span id="lps"></span></div>';
document.getElementById('tp').appendChild(dj);
document.getElementById('djk').append(knob('Velocidade',0.5,1.5,1,v=>fmt(v,2)+'x',v=>{A.defaultPlaybackRate=A.playbackRate=v;bpmShow();}));
const pit=document.getElementById('pit');
pit.onclick=()=>{const k=!A.preservesPitch;A.preservesPitch=k;A.mozPreservesPitch=k;A.webkitPreservesPitch=k;pit.textContent=k?'Tom: mantido':'Tom: muda';pit.classList.toggle('on',k);};
let LA=null,LB=null,lp=false;
const mmss=t=>Math.floor(t/60)+':'+String(Math.floor(t%60)).padStart(2,'0');
function lpui(){
 document.getElementById('lps').textContent='A '+(LA===null?'--':mmss(LA))+'  B '+(LB===null?'--':mmss(LB));
 document.getElementById('lo').classList.toggle('on',lp);
}
window.novaFaixa=()=>{LA=LB=null;lp=false;lpui();};
document.getElementById('la').onclick=()=>{LA=A.currentTime;if(LB!==null&&LB<=LA)LB=null;lpui();};
document.getElementById('lb').onclick=()=>{if(LA!==null&&A.currentTime>LA){LB=A.currentTime;lpui();}};
document.getElementById('lo').onclick=()=>{if(LA!==null&&LB!==null){lp=!lp;lpui();}};
document.getElementById('lc').onclick=()=>{LA=LB=null;lp=false;lpui();};
setInterval(()=>{if(lp&&LB!==null&&A.currentTime>=LB)A.currentTime=LA;},50);
lpui();
const kf=f=>relp(f)+'|'+f.size;
const saved=new Set();
let idb=null;
const cap=document.createElement('div');cap.className='nt';cap.style.color='#8a8a99';
document.getElementById('list').after(cap);
const dbq=r=>new Promise((res,rej)=>{r.onsuccess=()=>res(r.result);r.onerror=()=>rej(r.error);});
const dbs=m=>idb.transaction('lib',m).objectStore('lib');
const fmtB=u=>u>1e9?(u/1e9).toFixed(1)+' GB':Math.round(u/1e6)+' MB';
async function libInfo(msg){
 let t=msg||pl.length+' músicas na biblioteca'+(falhas?' · '+falhas+' não guardadas':'');
 if(!msg&&idb){try{const e=await navigator.storage.estimate();t+=' · '+fmtB(e.usage)+' guardados no Mesa';}catch(_){}}
 cap.textContent=t;
}
async function persistir(){
 if(!idb)return;
 let usado=pl.filter(f=>saved.has(kf(f))).reduce((a,f)=>a+f.size,0);
 const novos=pl.filter(f=>{const k=kf(f);if(saved.has(k)||skip.has(k))return false;if(LIM>0&&usado+f.size>LIM*1e6){skip.add(k);falhas++;return false;}usado+=f.size;return true;});
 if(!novos.length)return;
 novos.forEach(f=>saved.add(kf(f)));
 libInfo('Guardando '+novos.length+' músicas…');
 try{
  const s=dbs('readwrite');
  novos.forEach(f=>s.put({k:kf(f),name:f.name,rel:f.rel||f.webkitRelativePath||'',type:f.type,blob:f}));
  await new Promise((res,rej)=>{s.transaction.oncomplete=res;s.transaction.onerror=s.transaction.onabort=()=>rej(s.transaction.error);});
  libInfo();
 }catch(e){novos.forEach(f=>saved.delete(kf(f)));falhas+=novos.length;libInfo('Não deu pra guardar: faltou espaço ou o navegador bloqueou. A lista vale só até fechar.');}
}
(async()=>{
 try{
  idb=await new Promise((res,rej)=>{const r=indexedDB.open('mesa',2);r.onupgradeneeded=()=>{const d=r.result;if(!d.objectStoreNames.contains('lib'))d.createObjectStore('lib',{keyPath:'k'});if(!d.objectStoreNames.contains('meta'))d.createObjectStore('meta',{keyPath:'k'});};r.onsuccess=()=>res(r.result);r.onerror=()=>rej(r.error);});
  const all=await dbq(dbs('readonly').getAll());
  try{(await dbq(dbm('readonly').getAll())).forEach(r=>META.set(r.k,r));}catch(e){}
  if(all.length)carregar(all.map(r=>{const f=new File([r.blob],r.name,{type:r.type});if(r.rel)f.rel=r.rel;saved.add(kf(f));return f;}));
  restaurar();try{navigator.storage.persist();}catch(_){}
  libInfo();
 }catch(e){idb=null;libInfo('Este navegador não guarda a biblioteca: ela some ao fechar.');}
})();
const clr=document.createElement('button');clr.className='sec';clr.textContent='Limpar biblioteca';clr.style.cssText='margin-top:8px;padding:6px 10px;font-size:12px';
cap.after(clr);
clr.onclick=()=>{
 const sh=sheet('<h2>Limpar biblioteca?</h2><div class="nt" style="color:var(--tx)">Apaga só a cópia guardada no Mesa. As músicas do seu celular continuam lá.</div><div class="row" style="margin-top:12px"><button id="lx" style="background:#c62828">Limpar</button><button class="sec" id="lc2">Cancelar</button></div>');
 sh.querySelector('#lc2').onclick=()=>ov.classList.remove('on');
 sh.querySelector('#lx').onclick=async()=>{
  try{if(idb){await dbq(dbs('readwrite').clear());await dbq(dbm('readwrite').clear());}}catch(e){}META.clear();Q.length=0;H.length=0;qui();
  saved.clear();A.pause();pl=[];cur=-1;lista();
  document.getElementById('title').textContent='Nenhuma música';document.getElementById('mt').textContent='Nenhuma música';
  document.getElementById('q').placeholder='Buscar na biblioteca';libInfo();ov.classList.remove('on');
 };
};
libInfo();
const pfc=document.createElement('div');pfc.className='chips';
const lab=document.createElement('span');lab.textContent='Sua caixa:';lab.style.cssText='align-self:center;font-size:13px;white-space:nowrap';pfc.appendChild(lab);
Object.keys(PF).forEach(n=>{
 const b=document.createElement('button');b.textContent=n;if(n===prof)b.style.background='var(--ac2)';
 b.onclick=()=>{prof=n;try{localStorage.setItem('mesa.prof',n);}catch(e){}pfc.querySelectorAll('button').forEach(x=>{x.style.background=x===b?'var(--ac2)':'';});usarPr();};
 pfc.appendChild(b);
});
ch.before(pfc);uch.after(pnote);
function ab(){if(!wet)return;const bp=!!S.byp;wet.gain.value=bp?0:1;byp.gain.value=bp?(S.lv===false?1:db(S.pre)):0;}
const abb=document.createElement('button');abb.className='sec';abb.style.cssText='padding:8px 12px;font-size:13px';abb.textContent='A/B: Processado';
abb.onclick=()=>{S.byp=!S.byp;abb.textContent=S.byp?'A/B: Original':'A/B: Processado';abb.classList.toggle('act',!!S.byp);init();ap();};
const hbx=document.createElement('div');hbx.className='row';lk.replaceWith(hbx);hbx.append(abb,lk);

S.hpf=25;S.hOn=true;
const hb2=document.createElement('div');hb2.className='blk';
hb2.innerHTML='<h2>Filtro de subgrave <button class="tg on" id="hOn">ON</button></h2><div class="kr" id="hpk"></div>';
document.getElementById('td').append(hb2);
K('hpk','Corte',10,120,'hpf',v=>Math.round(v)+' Hz',true);
tog('hOn','hOn');

const mb=document.createElement('div');mb.className='blk dj';
mb.innerHTML='<h2>Medidores <span id="clip">CLIP</span></h2>'+[['mc','Compressor'],['ml','Limiter'],['mp','Pico saída'],['mr','RMS saída']].map(([id,n])=>'<div class="mrow"><b>'+n+'</b><div class="mtr"><i id="'+id+'"></i></div><span id="'+id+'v">--</span></div>').join('');
document.getElementById('td').prepend(mb);
const TD=new Float32Array(256);let pkh=-90,clipT=0;
const nr=x=>typeof x==='number'?x:((x&&x.value)||0);
function medir(){
 if(!an||!document.getElementById('td').classList.contains('on'))return;
 let gc=0,gl=0,pk=-90,rms=-90;
 if(!A.paused){
  gc=nr(comp.reduction);gl=nr(lim.reduction);an.getFloatTimeDomainData(TD);
  let m=0,q=0;for(let i=0;i<TD.length;i++){const a=Math.abs(TD[i]);if(a>m)m=a;q+=TD[i]*TD[i];}
  pk=m>0?20*Math.log10(m):-90;rms=q>0?10*Math.log10(q/TD.length):-90;
 }
 pkh=Math.max(pk,pkh-0.8);
 if(pk>=-0.1)clipT=Date.now()+1500;
 const set=(id,w,txt,col)=>{const e=document.getElementById(id);e.style.width=Math.max(0,Math.min(100,w))+'%';e.style.background=col;document.getElementById(id+'v').textContent=txt;};
 set('mc',-gc/24*100,fmt(gc)+' dB','#ffb300');
 set('ml',-gl/24*100,fmt(gl)+' dB','#ffb300');
 set('mp',(pkh+60)/60*100,pkh>-90?fmt(pkh)+' dB':'--',pkh>-3?'#e53935':'#22d33a');
 set('mr',(rms+60)/60*100,rms>-90?fmt(rms)+' dB':'--','#22d33a');
 document.getElementById('clip').classList.toggle('on',Date.now()<clipT);
}

const cv=document.createElement('canvas');cv.className='curva';
eq.querySelector('.spec').after(cv);
function curva(){
 if(!cv.offsetParent)return;
 const w=cv.clientWidth,h=cv.clientHeight;
 if(cv.width!==w)cv.width=w;
 if(cv.height!==h)cv.height=h;
 const x=cv.getContext('2d');x.clearRect(0,0,w,h);
 const R=18,Y=v=>h/2-v/R*(h/2-8),X=f=>Math.log(f/20)/Math.log(1000)*w;
 x.strokeStyle='#2c2c3a';x.lineWidth=1;x.fillStyle='#8a8a99';x.font='10px system-ui';
 [-12,-6,0,6,12].forEach(v=>{x.beginPath();x.moveTo(0,Y(v));x.lineTo(w,Y(v));x.stroke();x.fillText(v+' dB',2,Y(v)-2);});
 [100,1000,10000].forEach(f=>{x.beginPath();x.moveTo(X(f),0);x.lineTo(X(f),h);x.stroke();x.fillText(f>=1000?(f/1000)+'k':f,X(f)+2,h-3);});
 if(!ctx||!fl.length)return;
 const N=Math.max(60,Math.floor(w/3)),fr=new Float32Array(N).map((_,i)=>20*Math.pow(1000,i/(N-1))),sum=new Float32Array(N),m=new Float32Array(N),ph=new Float32Array(N);
 fl.forEach(f=>{f.getFrequencyResponse(fr,m,ph);for(let i=0;i<N;i++){const d=20*Math.log10(m[i]);if(isFinite(d))sum[i]+=d;}});
 const line=(off,col,dash)=>{x.beginPath();x.setLineDash(dash?[5,4]:[]);x.strokeStyle=col;x.lineWidth=2;for(let i=0;i<N;i++){const px=i/(N-1)*w,py=Y(Math.max(-R,Math.min(R,sum[i]+off)));if(i)x.lineTo(px,py);else x.moveTo(px,py);}x.stroke();x.setLineDash([]);};
 line(0,'#b388ff',false);line(S.pre,'#22d33a',true);
 x.fillStyle='#e8e8f0';x.textAlign='right';
 x.fillText('pico +'+fmt(Math.max(0,Math.max(...sum)))+' dB | com preamp '+fmt(Math.max(0,Math.max(...sum))+S.pre)+' dB',w-4,12);
 x.textAlign='left';
}
setInterval(curva,200);

const rs=document.getElementById('reset'),rs0=rs.onclick;let bk=null,rt;
rs.onclick=()=>{
 if(bk){bk.forEach((g,i)=>{FD[i][0].value=g;FD[i][0].oninput();});bk=null;rs.textContent='Zerar EQ';clearTimeout(rt);return;}
 bk=FD.map(x=>+x[0].value);rs0();rs.textContent='Desfazer';
 rt=setTimeout(()=>{bk=null;rs.textContent='Zerar EQ';},6000);
};

function backupUI(){
 const sh=sheet('<h2>Backup dos presets</h2><textarea id="bj" class="srch" rows="6" style="font-size:11px"></textarea><div class="row" style="margin-top:10px"><button id="bc">Copiar</button><button class="sec" id="bi">Importar</button><button class="sec" id="bx">Fechar</button></div><div class="nt" id="bm"></div>');
 const ta=sh.querySelector('#bj'),msg=sh.querySelector('#bm');
 ta.value=JSON.stringify({mesa:1,presets:UP});
 sh.querySelector('#bc').onclick=()=>{ta.select();let ok=false;try{ok=document.execCommand('copy');}catch(e){}msg.textContent=ok?'Copiado.':'Segure no texto, selecione tudo e copie.';};
 sh.querySelector('#bi').onclick=()=>{
  try{
   const o=JSON.parse(ta.value),P=o.presets||o;let n=0;
   Object.keys(P).forEach(k=>{
    const p=P[k],okA=['g','q','f','t'].every(z=>p&&Array.isArray(p[z])&&p[z].length===10&&p[z].every(Number.isFinite));
    if(!okA)return;
    const c={g:p.g,q:p.q,f:p.f,t:p.t.map(v=>Math.max(0,Math.min(TY.length-1,Math.round(v))))};
    if(p.d&&typeof p.d==='object'){c.d={};[...DK,'cOn','lOn'].forEach(z=>{if(typeof p.d[z]==='number'||typeof p.d[z]==='boolean')c.d[z]=p.d[z];});}
    UP[k.slice(0,24)]=c;n++;
   });
   persist();renderU();msg.textContent=n+' presets importados.';
  }catch(e){msg.textContent='Texto inválido.';}
 };
 sh.querySelector('#bx').onclick=()=>ov.classList.remove('on');
}
var back=false,falhas=0,LIM=0;
try{LIM=parseInt(localStorage.getItem('mesa.lim'))||0;}catch(e){}
const Q=[],H=[],META=new Map(),skip=new Set();
const dbm=m=>idb.transaction('meta',m).objectStore('meta');
const ttl=f=>((META.get(kf(f))||{}).title||f.name.replace(/\.[^.]+$/,''));
function dec(b,enc){
 try{
  const lab=enc===0?'iso-8859-1':enc===3?'utf-8':enc===2?'utf-16be':(b[0]===0xFE&&b[1]===0xFF?'utf-16be':'utf-16le');
  return new TextDecoder(lab).decode(b).replace(/\0+$/,'').trim();
 }catch(e){return '';}
}
async function lerTags(f){
 const o={};
 try{
  const b=new Uint8Array(await f.slice(0,2097152).arrayBuffer());
  if(b[0]===0x66&&b[1]===0x4C&&b[2]===0x61&&b[3]===0x43)return tagsFLAC(b);
  if(String.fromCharCode(b[4],b[5],b[6],b[7])==='ftyp')return await tagsM4A(f);
  if(b[0]!==0x49||b[1]!==0x44||b[2]!==0x33)return o;
  const v=b[3],ss=(x,i)=>((x[i]&127)<<21)|((x[i+1]&127)<<14)|((x[i+2]&127)<<7)|(x[i+3]&127);
  let p=10;const end=Math.min(b.length,10+ss(b,6));
  while(p+10<=end){
   const id=String.fromCharCode(b[p],b[p+1],b[p+2],b[p+3]);
   if(!/^[A-Z0-9]{4}$/.test(id))break;
   const sz=v===4?ss(b,p+4):(b[p+4]*16777216+b[p+5]*65536+b[p+6]*256+b[p+7]);
   if(p+10+sz>b.length)break;
   const d=b.subarray(p+10,p+10+sz);p+=10+sz;
   if(!sz)continue;
   if(id==='TIT2'||id==='TPE1'||id==='TALB'){const t=dec(d.subarray(1),d[0]);if(t)o[id==='TIT2'?'title':id==='TPE1'?'artist':'album']=t;}
   else if(id==='APIC'&&!o.cover){
    const enc=d[0];let i=1;while(i<d.length&&d[i]!==0)i++;
    const mime=new TextDecoder('iso-8859-1').decode(d.subarray(1,i));i+=2;
    if(enc===1||enc===2){while(i+1<d.length&&!(d[i]===0&&d[i+1]===0))i+=2;i+=2;}else{while(i<d.length&&d[i]!==0)i++;i++;}
    if(i<d.length)o.cover=new Blob([d.subarray(i)],{type:mime.includes('/')?mime:'image/jpeg'});
   }
  }
 }catch(e){}
 return o;
}
function durOf(f){
 return new Promise(res=>{
  const a=new Audio(),u=URL.createObjectURL(f);
  const done=x=>{try{URL.revokeObjectURL(u);}catch(e){}res(x);};
  a.preload='metadata';a.onloadedmetadata=()=>done(isFinite(a.duration)?a.duration:0);a.onerror=()=>done(0);
  setTimeout(()=>done(0),4000);a.src=u;
 });
}
let metasRun=false;
async function metas(){
 if(metasRun)return;metasRun=true;
 let n=0;
 for(;;){
  const f=pl.find(x=>{const m=META.get(kf(x));return !m||m.v!==3||(ANA&&!m.an);});if(!f)break;
  let r;
  try{
   const old=META.get(kf(f)),ok=old&&old.v===3;
   const t=ok?{title:old.title,artist:old.artist,album:old.album,cover:old.cover}:await lerTags(f),d=ok?old.dur:await durOf(f);
   r=Object.assign({k:kf(f),dur:d,v:3,an:0},t);
   if(ANA){Object.assign(r,await analisar(f));r.an=1;}
  }catch(e){r={k:kf(f),dur:0,v:3,an:ANA?1:0};}
  META.set(r.k,r);
  if(idb){try{dbm('readwrite').put(r);}catch(e){}}
  if(pl[cur]===f)capa(f);
  if(++n%8===0)lista();
 }
 metasRun=false;if(n){if(ord==='Pasta')lista();else reord();}
}
var ord='Pasta';try{ord=localStorage.getItem('mesa.ord')||'Pasta';}catch(e){}
function cmp(a,b){
 const ma=META.get(kf(a))||{},mb=META.get(kf(b))||{};
 const c=(x,y)=>String(x).localeCompare(String(y),'pt',{numeric:true,sensitivity:'base'});
 if(ord==='Nome')return c(ttl(a),ttl(b));
 if(ord==='Duração')return (ma.dur||0)-(mb.dur||0)||c(relp(a),relp(b));
 if(ord==='Artista'){if(!ma.artist!==!mb.artist)return ma.artist?-1:1;return c(ma.artist||'',mb.artist||'')||c(ttl(a),ttl(b));}
 return c(relp(a),relp(b));
}
function reord(){const now=cur>=0?pl[cur]:null;pl.sort(cmp);cur=now?pl.indexOf(now):-1;lista();}
const sc=document.createElement('div');sc.className='row';sc.style.margin='8px 0';
sc.innerHTML='<span style="font-size:13px">Ordenar:</span>';
['Pasta','Nome','Artista','Duração'].forEach(n=>{
 const b=document.createElement('button');b.className='sec';b.style.cssText='padding:6px 10px;font-size:12px';b.textContent=n;if(n===ord)b.classList.add('act');
 b.onclick=()=>{ord=n;try{localStorage.setItem('mesa.ord',n);}catch(e){}sc.querySelectorAll('button').forEach(x=>x.classList.toggle('act',x===b));reord();};
 sc.appendChild(b);
});
document.getElementById('q').before(sc);
const qr=document.createElement('div');qr.className='row';qr.style.margin='6px 0';
qr.innerHTML='<span id="qs" style="font-size:13px;flex:1"></span><button class="sec" id="qc" style="padding:6px 10px;font-size:12px">Limpar fila</button>';
sc.after(qr);
function qui(){
 document.getElementById('qs').textContent=Q.length?'Fila: '+Q.length+' · a seguir: '+ttl(Q[0]):'Fila vazia';
 document.getElementById('qc').style.display=Q.length?'':'none';
}
document.getElementById('qc').onclick=()=>{Q.length=0;qui();};
function fila(f,primeiro){const i=Q.indexOf(f);if(i>=0)Q.splice(i,1);if(primeiro)Q.unshift(f);else Q.push(f);qui();}
qui();
function ant(){
 if(A.currentTime>3){A.currentTime=0;return;}
 let f=H.pop();while(f&&!pl.includes(f))f=H.pop();
 if(f){back=true;tocar(pl.indexOf(f));back=false;}else tocar(cur-1);
}
async function remover(f){
 const k=kf(f),now=cur>=0?pl[cur]:null;
 pl=pl.filter(x=>x!==f);cur=now&&now!==f?pl.indexOf(now):-1;
 [Q,H].forEach(a=>{for(let i=a.length-1;i>=0;i--)if(a[i]===f)a.splice(i,1);});
 saved.delete(k);META.delete(k);skip.delete(k);
 if(idb){try{dbs('readwrite').delete(k);dbm('readwrite').delete(k);}catch(e){}}
 lista();qui();libInfo();
}
const cov=document.createElement('img');cov.id='cov';cov.alt='Capa';
cov.style.cssText='display:none;width:100%;max-width:220px;aspect-ratio:1;object-fit:cover;border-radius:12px;margin:10px auto 0';
document.getElementById('title').before(cov);
let capaU=null;
function capa(f){
 const m=META.get(kf(f))||{},tt=m.title||f.name.replace(/\.[^.]+$/,''),full=m.artist?tt+' — '+m.artist:tt;
 if(capaU){URL.revokeObjectURL(capaU);capaU=null;}
 document.getElementById('title').textContent=full;document.getElementById('mt').textContent=full;
 if(m.cover){capaU=URL.createObjectURL(m.cover);cov.src=capaU;cov.style.display='block';}else cov.style.display='none';
 if('mediaSession' in navigator&&window.MediaMetadata)navigator.mediaSession.metadata=new MediaMetadata({title:tt,artist:m.artist||'Mesa',album:m.album||'',artwork:capaU?[{src:capaU}]:[]});
 aplicarNV(f);bpmShow();
}
function espacoUI(){
 const sh=sheet('<h2>Espaço da biblioteca</h2><div class="nt" id="ei" style="color:var(--tx)"></div><div class="nt" style="color:var(--tx);margin-top:10px">Limite em MB (0 = sem limite)</div><input id="el" class="srch" inputmode="numeric" placeholder="0"><div class="row" style="margin-top:12px"><button id="es">Salvar limite</button><button class="sec" id="ex">Fechar</button></div>');
 const el=sh.querySelector('#el');el.value=LIM||'';
 sh.querySelector('#ei').textContent=pl.length+' músicas · não guardadas: '+falhas;
 try{navigator.storage.estimate().then(e=>{sh.querySelector('#ei').textContent=pl.length+' músicas · usando '+fmtB(e.usage)+' de cerca de '+fmtB(e.quota)+' · não guardadas: '+falhas;});}catch(e){}
 sh.querySelector('#es').onclick=()=>{LIM=Math.max(0,parseInt(el.value)||0);try{localStorage.setItem('mesa.lim',String(LIM));}catch(e){}ov.classList.remove('on');libInfo();};
 sh.querySelector('#ex').onclick=()=>ov.classList.remove('on');
}
const esb=document.createElement('button');esb.className='sec';esb.textContent='Espaço e limite';esb.style.cssText='margin:8px 0 0 8px;padding:6px 10px;font-size:12px';
esb.onclick=espacoUI;clr.after(esb);
function salvarEstado(){
 try{if(!pl.length||cur<0)return;localStorage.setItem('mesa.estado',JSON.stringify({k:kf(pl[cur]),p:A.currentTime||0,q:Q.map(kf)}));}catch(e){}
}
setInterval(()=>{if(!A.paused)salvarEstado();},3000);
A.addEventListener('pause',salvarEstado);
document.addEventListener('visibilitychange',()=>{if(document.hidden)salvarEstado();});
function restaurar(){
 let st=null;try{st=JSON.parse(localStorage.getItem('mesa.estado')||'null');}catch(e){}
 if(!st||cur>=0)return;
 const f=pl.find(x=>kf(x)===st.k);if(!f)return;
 cur=pl.indexOf(f);A.src=URL.createObjectURL(f);
 A.addEventListener('loadedmetadata',()=>{try{A.currentTime=st.p||0;}catch(e){}},{once:true});
 capa(f);
 (st.q||[]).forEach(k=>{const g=pl.find(x=>kf(x)===k);if(g)Q.push(g);});
 qui();lista();
}

let FAV=new Set(),PLS={};
try{const o=JSON.parse(localStorage.getItem('mesa.pls')||'{}');FAV=new Set(o.fav||[]);PLS=o.pls||{};}catch(e){}
const salvarPls=()=>{try{localStorage.setItem('mesa.pls',JSON.stringify({fav:[...FAV],pls:PLS}));}catch(e){}};
var vista='Tudo';
function visiveis(){
 if(vista==='Tudo')return pl;
 const ks=vista==='Favoritas'?[...FAV]:(PLS[vista]||[]),by=new Map(pl.map(f=>[kf(f),f]));
 return ks.map(k=>by.get(k)).filter(Boolean);
}
function fav(f){const k=kf(f);if(FAV.has(k))FAV.delete(k);else FAV.add(k);salvarPls();lista();}
function mais(f){
 const sh=sheet('<h2></h2><div id="mo"></div>');sh.firstChild.textContent=ttl(f);
 const mo=sh.querySelector('#mo');
 const add=(t,fn)=>{const b=document.createElement('button');b.className='opt';b.textContent=t;b.onclick=()=>{ov.classList.remove('on');fn();};mo.appendChild(b);};
 Object.keys(PLS).forEach(n=>add('Adicionar à playlist: '+n,()=>{if(!PLS[n].includes(kf(f)))PLS[n].push(kf(f));salvarPls();}));
 add('Nova playlist com esta música',()=>novaPl(f));
 if(PLS[vista])add('Tirar desta playlist',()=>{PLS[vista]=PLS[vista].filter(k=>k!==kf(f));salvarPls();lista();});
 add('Remover da biblioteca',()=>remover(f));
}
function novaPl(f){
 const sh=sheet('<h2>Nova playlist</h2><input id="pn2" class="srch" placeholder="Nome" maxlength="24"><div class="row" style="margin-top:12px"><button id="pk">Criar</button><button class="sec" id="pc3">Cancelar</button></div>');
 sh.querySelector('#pc3').onclick=()=>ov.classList.remove('on');
 sh.querySelector('#pk').onclick=()=>{
  const n=sh.querySelector('#pn2').value.trim();if(!n||n==='Tudo'||n==='Favoritas')return;
  if(!PLS[n])PLS[n]=[];if(f&&!PLS[n].includes(kf(f)))PLS[n].push(kf(f));
  salvarPls();ov.classList.remove('on');vista=n;vchips();lista();
 };
 sh.querySelector('#pn2').focus();
}
const vr=document.createElement('div');vr.className='chips';
function vchips(){
 vr.innerHTML='';
 const mk=(t,fn,on)=>{const b=document.createElement('button');b.textContent=t;if(on)b.style.background='var(--ac2)';b.onclick=fn;vr.appendChild(b);};
 mk('Tudo',()=>{vista='Tudo';vchips();lista();},vista==='Tudo');
 mk('♥ Favoritas',()=>{vista='Favoritas';vchips();lista();},vista==='Favoritas');
 Object.keys(PLS).forEach(n=>mk(n,()=>{vista=n;vchips();lista();},vista===n));
 mk('+ Playlist',()=>novaPl(null),false);
 if(PLS[vista])mk('Apagar playlist',()=>{
  const sh=sheet('<h2></h2><div class="row" style="margin-top:12px"><button id="px" style="background:#c62828">Apagar</button><button class="sec" id="pc4">Cancelar</button></div>');
  sh.firstChild.textContent='Apagar a playlist “'+vista+'”?';
  sh.querySelector('#pc4').onclick=()=>ov.classList.remove('on');
  sh.querySelector('#px').onclick=()=>{delete PLS[vista];salvarPls();vista='Tudo';vchips();lista();ov.classList.remove('on');};
 },false);
}
sc.before(vr);vchips();

var cfS=0,slEnd=0;
dj.insertAdjacentHTML('beforeend','<div class="kr" style="margin-top:14px"><button class="tg" id="cfb">Fade: off</button><button class="tg" id="slb">Timer: off</button><button class="tg" id="tpb">Tap BPM</button><span id="bpmo" style="background:#fff;color:#111;border-radius:10px;padding:4px 10px;font-size:12px">-- BPM</span></div>');
const cfb=document.getElementById('cfb'),slb=document.getElementById('slb'),tpb=document.getElementById('tpb');
cfb.onclick=()=>{const o=[0,3,6,10];cfS=o[(o.indexOf(cfS)+1)%o.length];cfb.textContent=cfS?'Fade: '+cfS+' s':'Fade: off';cfb.classList.toggle('on',cfS>0);};
slb.onclick=()=>{const o=[0,15,30,60];const m=o[(o.indexOf(slEnd?slb.dataset.m|0:0)+1)%o.length];slb.dataset.m=m;slEnd=m?Date.now()+m*60000:0;slb.textContent=m?'Timer '+m+' min':'Timer: off';slb.classList.toggle('on',m>0);};
function fadeTick(){
 let v=1;
 if(cfS>0&&A.duration&&isFinite(A.duration)){
  const r=A.duration-A.currentTime;
  if(r<cfS)v=Math.min(v,Math.max(0,r/cfS));
  if(A.currentTime<cfS)v=Math.min(v,Math.max(0.05,A.currentTime/cfS));
 }
 if(slEnd){
  const r=(slEnd-Date.now())/1000;
  if(r<=0){slEnd=0;A.pause();slb.dataset.m=0;slb.textContent='Timer: off';slb.classList.remove('on');}
  else{if(r<10)v=Math.min(v,r/10);slb.textContent='Timer '+mmss(r);}
 }
 if(fx&&Math.abs(fx.gain.value-v)>0.005)fx.gain.value=v;
}
setInterval(fadeTick,100);
let taps=[];
tpb.onclick=()=>{
 const t=Date.now();
 if(taps.length&&t-taps[taps.length-1]>2000)taps=[];
 taps.push(t);if(taps.length>8)taps.shift();
 if(taps.length>1){const b=60000/((taps[taps.length-1]-taps[0])/(taps.length-1));document.getElementById('bpmo').textContent='Tap: '+Math.round(b)+' BPM';}
};
var ANA=true;try{ANA=localStorage.getItem('mesa.ana')!=='0';}catch(e){}
function estBpm(ch,sr){
 const hop=Math.round(sr*0.01),tot=Math.floor(ch.length/hop),N=Math.min(tot,6000);
 if(N<600)return 0;
 const st=Math.floor((tot-N)/2),e=new Float32Array(N),d=new Float32Array(N);
 for(let i=0;i<N;i++){let q=0;const o=(st+i)*hop;for(let j=0;j<hop;j++){const a=ch[o+j];q+=a*a;}e[i]=Math.sqrt(q/hop);}
 let mean=0;for(let i=1;i<N;i++){const x=e[i]-e[i-1];d[i]=x>0?x:0;mean+=d[i];}
 mean/=N;for(let i=0;i<N;i++)d[i]-=mean;
 const ac=l=>{let q=0;for(let i=l;i<N;i++)q+=d[i]*d[i-l];return q/(N-l);};
 const sc=l=>ac(l)+0.5*ac(2*l);
 let best=-1e9,bl=0;for(let l=33;l<=86;l++){const v=sc(l);if(v>best){best=v;bl=l;}}
 if(!bl||best<=0)return 0;
 const a=sc(bl-1),b=sc(bl),c=sc(bl+1),den=a-2*b+c,lag=den?bl+0.5*(a-c)/den:bl;
 return Math.round(6000/lag);
}
async function analisar(f){
 const o={};
 if(f.size>12e6)return o;
 try{
  const OC=window.OfflineAudioContext||window.webkitOfflineAudioContext;
  const buf=await new OC(1,1,44100).decodeAudioData(await f.arrayBuffer());
  const ch=buf.getChannelData(0),n=ch.length;
  let q=0,pk=0;
  for(let i=0;i<n;i++){const a=ch[i];q+=a*a;const b=a<0?-a:a;if(b>pk)pk=b;}
  if(buf.numberOfChannels>1){const c1=buf.getChannelData(1);for(let i=0;i<n;i++){const b=Math.abs(c1[i]);if(b>pk)pk=b;}}
  o.rms=q>0?10*Math.log10(q/n):-90;o.peak=pk>0?20*Math.log10(pk):-90;
  const bp=estBpm(ch,buf.sampleRate);if(bp)o.bpm=bp;
 }catch(e){}
 return o;
}
let nvdb=0;
function aplicarNV(f){
 let g=0;const m=f?META.get(kf(f)):null;
 if(ANA&&m&&typeof m.rms==='number'&&m.rms>-80){g=Math.max(-12,Math.min(12,-18-m.rms));if(typeof m.peak==='number')g=Math.min(g,-1-m.peak);}
 nvdb=g;
 if(nv){if(nv.gain.setTargetAtTime&&ctx)nv.gain.setTargetAtTime(db(g),ctx.currentTime,0.3);else nv.gain.value=db(g);}
 const e=document.getElementById('nvi');if(e)e.textContent=ANA&&g?'Ajuste desta música: '+(g>0?'+':'')+fmt(g)+' dB':'';
}
function bpmShow(){
 const bo=document.getElementById('bpmo');if(!bo)return;
 const m=pl[cur]?META.get(kf(pl[cur])):null;
 bo.textContent=m&&m.bpm?'~'+Math.round(m.bpm*(A.playbackRate||1))+' BPM':'-- BPM';
}
function tagsFLAC(b){
 const o={},dv=new DataView(b.buffer,b.byteOffset,b.length),td=new TextDecoder();
 let p=4,last=false;
 while(!last&&p+4<=b.length){
  const h=b[p];last=!!(h&128);const t=h&127,len=(b[p+1]<<16)|(b[p+2]<<8)|b[p+3];p+=4;
  if(p+len>b.length)break;
  if(t===4){
   let q=p;q+=4+dv.getUint32(q,true);const n=dv.getUint32(q,true);q+=4;
   for(let i=0;i<n&&q+4<=p+len;i++){
    const l=dv.getUint32(q,true);q+=4;const sv=td.decode(b.subarray(q,q+l));q+=l;
    const e=sv.indexOf('=');if(e<0)continue;
    const k=sv.slice(0,e).toUpperCase(),v=sv.slice(e+1);
    if(k==='TITLE')o.title=v;else if(k==='ARTIST'&&!o.artist)o.artist=v;else if(k==='ALBUM')o.album=v;
   }
  }else if(t===6&&!o.cover){
   let q=p+4;const ml=dv.getUint32(q);q+=4;const mime=td.decode(b.subarray(q,q+ml));q+=ml;
   const dl=dv.getUint32(q);q+=4+dl+16;const n=dv.getUint32(q);q+=4;
   if(q+n<=p+len)o.cover=new Blob([b.subarray(q,q+n)],{type:mime||'image/jpeg'});
  }
  p+=len;
 }
 return o;
}
function boxes(b,s,e,cb){let p=s;while(p+8<=e){const sz=b[p]*16777216+(b[p+1]<<16)+(b[p+2]<<8)+b[p+3],t=String.fromCharCode(b[p+4],b[p+5],b[p+6],b[p+7]);if(sz<8)break;cb(t,p+8,Math.min(p+sz,e));p+=sz;}}
function ilstTags(b,o){
 const td=new TextDecoder();
 boxes(b,0,b.length,(t,s,e)=>{if(t!=='udta')return;
  boxes(b,s,e,(t2,s2,e2)=>{if(t2!=='meta')return;
   boxes(b,s2+4,e2,(t3,s3,e3)=>{if(t3!=='ilst')return;
    boxes(b,s3,e3,(k,s4,e4)=>{
     boxes(b,s4,e4,(t5,s5,e5)=>{
      if(t5!=='data')return;
      const d=b.subarray(s5+8,e5);
      if(k==='\xa9nam')o.title=td.decode(d);
      else if(k==='\xa9ART')o.artist=td.decode(d);
      else if(k==='\xa9alb')o.album=td.decode(d);
      else if(k==='covr'&&!o.cover)o.cover=new Blob([d],{type:d[0]===0x89?'image/png':'image/jpeg'});
     });});});});});
}
async function tagsM4A(f){
 const o={};
 try{
  let p=0;
  while(p+8<=f.size){
   const h=new DataView(await f.slice(p,p+16).arrayBuffer());
   let sz=h.getUint32(0),hs=8;const t=String.fromCharCode(h.getUint8(4),h.getUint8(5),h.getUint8(6),h.getUint8(7));
   if(sz===1){sz=Number(h.getBigUint64(8));hs=16;}else if(sz===0)sz=f.size-p;
   if(sz<8)break;
   if(t==='moov'){if(sz<=16e6)ilstTags(new Uint8Array(await f.slice(p+hs,p+sz).arrayBuffer()),o);break;}
   p+=sz;
  }
 }catch(e){}
 return o;
}
const nb=document.createElement('div');nb.className='blk';
nb.innerHTML='<h2>Nivelar volume e BPM <button class="tg on" id="anb">ON</button></h2><div id="nvi" style="font-size:12px"></div><div style="font-size:12px;margin-top:6px">Analisa cada música em segundo plano para igualar o volume entre elas e estimar o BPM. Desligue se o celular esquentar.</div>';
document.getElementById('td').append(nb);
const anb=document.getElementById('anb');
anb.textContent=ANA?'ON':'OFF';anb.classList.toggle('on',ANA);
anb.onclick=()=>{ANA=!ANA;try{localStorage.setItem('mesa.ana',ANA?'1':'0');}catch(e){}anb.textContent=ANA?'ON':'OFF';anb.classList.toggle('on',ANA);aplicarNV(pl[cur]);if(ANA)metas();};
</script>
</body>
</html>
