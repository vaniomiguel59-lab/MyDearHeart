
<!doctype html>
<html lang="pt">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#ffffff">
<title>MyDearHeart — Uma página para o teu amor</title>
<meta name="description" content="Cria em minutos uma página surpresa com fotografias, uma carta e a vossa música.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,600;1,9..144,600&family=Inter:wght@400;500;700;800&display=swap" rel="stylesheet">
<style>
:root{--wine:#2e0f1c;--pink:#f43f68;--soft:#fcf0f3;--muted:#8f7a84;--line:#efe8eb;--serif:Fraunces,Georgia,serif;color-scheme:light}
*{box-sizing:border-box}body{margin:0;background:#fff;color:var(--wine);font-family:Inter,system-ui,-apple-system,"Segoe UI",sans-serif}
button,input,textarea{font:inherit;color:inherit}button{cursor:pointer}
.top{position:sticky;top:0;z-index:5;background:#fff;border-bottom:1px solid var(--line);height:64px;display:flex;align-items:center;justify-content:space-between;padding:0 max(18px,calc((100% - 900px)/2))}
.brand{font-weight:800;font-size:22px;letter-spacing:-.8px;text-decoration:none;color:var(--wine)}.brand span{color:var(--pink)}
.mine{border:1px solid var(--line);background:#fff;border-radius:999px;padding:9px 14px;color:#6f6470;display:flex;gap:8px;align-items:center}
.badge{background:var(--pink);color:#fff;border-radius:50%;min-width:22px;height:22px;font-size:12px;display:grid;place-items:center}
.wrap{max-width:720px;margin:auto;padding:22px 20px 40px}
.progress{height:6px;background:#f3eef0;border-radius:9px;overflow:hidden;margin-bottom:32px}.bar{height:100%;width:20%;background:var(--pink);transition:width .3s}
.label{text-align:center;color:#7c8394;font-weight:600;margin-bottom:26px}
h1{font-family:var(--serif);font-weight:600;text-align:center;font-size:clamp(34px,8vw,52px);line-height:1.08;letter-spacing:-1px;margin:0 0 14px}h1 em{color:var(--pink)}
.sub{text-align:center;color:var(--muted);font-size:18px;line-height:1.55;margin:0 auto 32px;max-width:540px}
.panel{border:1px solid var(--line);border-radius:26px;padding:10px 26px}
.choice{display:flex;align-items:center;gap:18px;padding:20px 0;border-bottom:1px solid var(--line);cursor:pointer}
.choice:last-child{border:0}.ico{width:54px;height:54px;flex:none;border-radius:16px;background:var(--soft);display:grid;place-items:center;font-size:26px}
.choice h3{font:600 23px var(--serif);margin:0 0 6px}.choice p{margin:0;color:var(--muted);line-height:1.45}.choice div:nth-child(2){flex:1}
.radio{width:26px;height:26px;flex:none;border:2px solid #e2dde0;border-radius:50%}
.choice.on{background:var(--soft);border-radius:20px;margin:6px -14px;padding:20px 14px;border:0}.choice.on .ico{background:transparent}.choice.on .radio{border:8px solid var(--pink)}
.field{margin:26px 0}.field label{display:block;font-weight:700;font-size:17px;margin-bottom:6px}.opt{font-weight:400;color:#b3a2aa;font-size:14px;margin-left:6px}
.field input,.field textarea{width:100%;border:0;border-bottom:2px solid var(--line);padding:12px 2px;outline:none;background:transparent;border-radius:0}
.field input:focus,.field textarea:focus{border-color:var(--pink)}.field textarea{min-height:140px;resize:vertical;line-height:1.5}
.hint{font-size:14px;color:var(--muted);margin-top:8px;line-height:1.45}
.notice{background:#fff4f6;border-radius:16px;padding:14px 16px;color:#7a5c69;font-size:14px;line-height:1.55;margin-top:18px}
.actions{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-top:32px}
.btn{border:0;border-radius:999px;padding:16px 26px;font-weight:700;font-size:17px;text-decoration:none;text-align:center}
.primary{background:var(--pink);color:#fff;min-width:170px;box-shadow:0 10px 24px #f43f6833}.secondary{background:#f4f0f2;color:#6f6470}
.btn:focus-visible,.choice:focus-visible{outline:3px solid #f43f6866;outline-offset:3px}
.drop{border:2px dashed #e1dbdf;background:#fafafa;border-radius:24px;text-align:center;padding:34px 16px;cursor:pointer}.drop.over{border-color:var(--pink);background:var(--soft)}
.drop b{display:block;font-size:21px;margin:8px 0}.drop span{color:var(--muted)}
.thumbs{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-top:16px}.thumbs div{position:relative}.thumbs img{width:100%;aspect-ratio:1;object-fit:cover;border-radius:12px;display:block}
.thumbs button{position:absolute;top:4px;right:4px;width:24px;height:24px;border:0;border-radius:50%;background:#000a;color:#fff;font-size:14px;line-height:1}
.count{text-align:center;color:var(--muted);margin:16px 0}
.frame{width:100%;height:680px;border:0;border-radius:32px;box-shadow:0 20px 50px #2e0f1c26;background:#1d0a12}
.done{text-align:center}.done .big{font-size:54px}.done .actions{flex-direction:column;align-items:stretch;max-width:360px;margin:26px auto 0}
.hidden{display:none!important}
.toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%);background:var(--wine);color:#fff;padding:12px 18px;border-radius:12px;font-size:15px;z-index:20;max-width:90vw}
.modal{position:fixed;inset:0;background:#2e0f1c66;display:grid;place-items:center;z-index:10;padding:18px}
.sheet{background:#fff;border-radius:24px;padding:22px;width:min(440px,100%);max-height:80vh;overflow:auto}.sheet h2{font:600 26px var(--serif);margin:0 0 12px;display:flex;justify-content:space-between}
.sheet h2 button{border:0;background:none;font-size:26px;color:var(--muted)}.row{padding:12px 0;border-bottom:1px solid var(--line)}.row small{color:var(--muted)}
footer{text-align:center;color:#9b8c93;font-size:14px;padding:20px 0 30px}
@media(max-width:560px){.panel{padding:6px 18px}.frame{height:600px}.btn{padding:15px 20px}.primary{min-width:150px}}
@media(prefers-reduced-motion:reduce){*{transition:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<header class="top"><a class="brand" href="./">MyDearHeart<span>.</span></a><button class="mine" onclick="showMine()">As minhas páginas <span class="badge" id="mineCount">0</span></button></header>

<!-- Formulário de registo lido pelo Netlify (Netlify Forms). Não é visível. -->
<form name="registos" data-netlify="true" netlify-honeypot="bot-field" hidden>
<input name="ocasiao"><input name="remetente"><input name="destinatario"><input name="whatsapp"><input name="email"><input name="data_registo"><input name="bot-field">
</form>

<main class="wrap">
<div class="progress" id="progWrap"><div class="bar" id="bar"></div></div>
<div class="label" id="label"></div>

<section class="step" id="s1">
<h1>Qual é a <em>ocasião?</em></h1>
<p class="sub">Cria uma página especial para alguém que é importante para ti — e envia-lha.</p>
<div class="panel" id="occ">
<div class="choice on" tabindex="0" data-v="Só porque sim"><div class="ico">💌</div><div><h3>Só porque sim</h3><p>Sem motivo nenhum. Às vezes é o melhor motivo.</p></div><span class="radio"></span></div>
<div class="choice" tabindex="0" data-v="Aniversário"><div class="ico">🎂</div><div><h3>Aniversário</h3><p>Uma surpresa que se abre aos poucos, no dia dela ou dele.</p></div><span class="radio"></span></div>
<div class="choice" tabindex="0" data-v="Estamos longe"><div class="ico">✈️</div><div><h3>Estamos longe</h3><p>Conta o tempo juntos e o que falta para o reencontro.</p></div><span class="radio"></span></div>
<div class="choice" tabindex="0" data-v="Pedir desculpa"><div class="ico">🌹</div><div><h3>Pedir desculpa</h3><p>Quando dizer desculpa não chega.</p></div><span class="radio"></span></div>
</div>
<div class="actions"><span></span><button class="btn primary" onclick="go(2)">Avançar ›</button></div>
</section>

<section class="step hidden" id="s2">
<h1>Os teus <em>dados</em></h1>
<p class="sub">Preenche os campos para personalizar a tua página.</p>
<div class="panel">
<div class="field"><label for="sender">O teu nome</label><input id="sender" placeholder="Ex.: Vânio" autocomplete="given-name"></div>
<div class="field"><label for="recipient">O nome de quem queres surpreender</label><input id="recipient" placeholder="Ex.: Margarida"></div>
<div class="field"><label for="whatsapp">O teu WhatsApp<span class="opt">opcional</span></label><input id="whatsapp" type="tel" placeholder="+244 9XX XXX XXX"><div class="hint">Aparece um botão para te responderem.</div></div>
<div class="field"><label for="email">O teu e-mail<span class="opt">opcional</span></label><input id="email" type="email" placeholder="teuemail@exemplo.com"><div class="hint">Não é mostrado na página.</div></div>
</div>
<div class="actions"><button class="btn secondary" onclick="go(1)">‹ Anterior</button><button class="btn primary" onclick="go(3)">Avançar ›</button></div>
</section>

<section class="step hidden" id="s3">
<h1>A vossa <em>história</em></h1>
<p class="sub">Adiciona uma data, uma mensagem e uma música especial.</p>
<div class="panel">
<div class="field"><label for="start">Quando começou a vossa história<span class="opt">opcional</span></label><input id="start" type="date"><div class="hint">Mostramos um contador do tempo juntos.</div></div>
<div class="field"><label for="meet">Data do reencontro<span class="opt">opcional</span></label><input id="meet" type="date"><div class="hint">Mostramos uma contagem decrescente.</div></div>
<div class="field"><label for="message">A tua mensagem</label><textarea id="message" placeholder="Escreve algo que só vocês os dois entendem..."></textarea><div class="hint">Se deixares em branco, escrevemos uma mensagem bonita por ti.</div></div>
<div class="field"><label for="song">A vossa música<span class="opt">opcional</span></label><input id="song" placeholder="Nome da música e artista"></div>
<div class="field"><label for="songurl">Link da música<span class="opt">opcional</span></label><input id="songurl" type="url" placeholder="https://youtube.com/..."><div class="hint">Links do YouTube ou Spotify tocam na própria página.</div></div>
</div>
<div class="actions"><button class="btn secondary" onclick="go(2)">‹ Anterior</button><button class="btn primary" onclick="go(4)">Avançar ›</button></div>
</section>

<section class="step hidden" id="s4">
<h1>Quase <em>lá!</em></h1>
<p class="sub">Escolhe as memórias mais especiais tuas e da pessoa amada. Entre 2 e 16 fotos.</p>
<label class="drop" id="drop"><div style="font-size:42px">📷</div><b>Toca para escolher</b><span>ou arrasta as fotografias para aqui · até 16</span><input id="photos" type="file" accept="image/*" multiple hidden></label>
<div class="thumbs" id="thumbs"></div>
<p class="count" id="count">Ainda não escolheste fotografias.</p>
<div class="notice">Dica: escolhe fotografias que contem a vossa história. A primeira aparece em destaque na página.</div>
<div class="actions"><button class="btn secondary" onclick="go(3)">‹ Anterior</button><button class="btn primary" onclick="go(5)">Ver página ♥</button></div>
</section>

<section class="step hidden" id="s5">
<h1>Feita com <em>carinho.</em></h1>
<p class="sub">É exatamente isto que vai ver. Toca no envelope para abrir.</p>
<iframe class="frame" id="frame" title="Pré-visualização da página"></iframe>
<div class="actions"><button class="btn secondary" onclick="go(4)">‹ Editar</button><button class="btn primary" onclick="create()">Criar página ♥</button></div>
</section>

<section class="step hidden done" id="s6">
<div class="big">💌</div>
<h1>A tua página está <em>pronta!</em></h1>
<p class="sub" id="doneText"></p>
<div class="actions">
<button class="btn primary" id="shareBtn" onclick="share()">Enviar…</button>
<button class="btn secondary" onclick="download()">Descarregar de novo</button>
<button class="btn secondary" onclick="location.reload()">Criar outra página</button>
</div>
</section>
</main>
<footer>Feito com ♥ — MyDearHeart</footer>

<script>
const $=id=>document.getElementById(id);
const LABELS=['A ocasião','Os teus dados','A história','As fotos','A vossa página'];
let occ='Só porque sim',photos=[],lastHTML='',lastName='';

/* Ocasião */
document.querySelectorAll('.choice').forEach(el=>{
 const pick=()=>{document.querySelectorAll('.choice').forEach(x=>x.classList.remove('on'));el.classList.add('on');occ=el.dataset.v};
 el.onclick=pick;el.onkeydown=e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();pick()}};
});

/* Navegação */
function toast(t){const d=document.createElement('div');d.className='toast';d.textContent=t;document.body.appendChild(d);setTimeout(()=>d.remove(),3000)}
function go(n){
 if(n>=3&&!$('sender').value.trim()){toast('Escreve o teu nome para continuar.');showStep(2);$('sender').focus();return}
 if(n>=3&&!$('recipient').value.trim()){toast('Escreve o nome de quem queres surpreender.');showStep(2);$('recipient').focus();return}
 if(n===5&&(photos.length<2)){toast('Escolhe pelo menos 2 fotografias.');return}
 if(n===5)$('frame').srcdoc=pageHTML(data());
 showStep(n);
}
function showStep(n){
 document.querySelectorAll('.step').forEach((s,i)=>s.classList.toggle('hidden',i!==n-1));
 const inFlow=n<=5;$('progWrap').classList.toggle('hidden',!inFlow);$('label').classList.toggle('hidden',!inFlow);
 if(inFlow){$('bar').style.width=(n*20)+'%';$('label').textContent=`Passo ${n} de 5 · ${LABELS[n-1]}`}
 scrollTo({top:0,behavior:'smooth'});
}

/* Fotografias: reduzidas para a página não ficar pesada */
function shrink(f){return new Promise((ok,no)=>{const img=new Image(),u=URL.createObjectURL(f);
 img.onload=()=>{const s=Math.min(1,1200/Math.max(img.width,img.height)),c=document.createElement('canvas');c.width=Math.round(img.width*s);c.height=Math.round(img.height*s);c.getContext('2d').drawImage(img,0,0,c.width,c.height);URL.revokeObjectURL(u);ok(c.toDataURL('image/jpeg',.82))};
 img.onerror=no;img.src=u})}
async function addFiles(list){
 for(const f of [...list]){if(!f.type.startsWith('image/'))continue;if(photos.length>=16){toast('O máximo são 16 fotografias.');break}
  try{photos.push(await shrink(f))}catch(e){toast('Não foi possível ler uma das fotografias.')}}
 renderThumbs();
}
function renderThumbs(){
 $('thumbs').innerHTML=photos.map((p,i)=>`<div><img src="${p}" alt="Fotografia ${i+1}"><button aria-label="Remover" onclick="photos.splice(${i},1);renderThumbs()">×</button></div>`).join('');
 $('count').textContent=photos.length?`${photos.length} de 16 fotografias escolhidas.`:'Ainda não escolheste fotografias.';
}
$('photos').onchange=e=>{addFiles(e.target.files);e.target.value=''};
const drop=$('drop');
['dragenter','dragover'].forEach(t=>drop.addEventListener(t,e=>{e.preventDefault();drop.classList.add('over')}));
['dragleave','drop'].forEach(t=>drop.addEventListener(t,e=>{e.preventDefault();drop.classList.remove('over')}));
drop.addEventListener('drop',e=>addFiles(e.dataTransfer.files));

/* Página surpresa */
const esc=s=>String(s||'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const KICK={'Só porque sim':'Só porque sim','Aniversário':'Feliz aniversário','Estamos longe':'Mesmo de longe','Pedir desculpa':'Um pedido de desculpa'};
const DEF={'Só porque sim':'Não há motivo especial para esta página. Só queria que soubesses que fazes os meus dias melhores, e que penso em ti mais vezes do que imaginas.',
'Aniversário':'Hoje o dia é teu. Obrigado por cada sorriso, cada conversa e cada momento ao teu lado. Que este novo ano te traga tudo o que mereces — e eu quero estar lá para ver.',
'Estamos longe':'A distância é grande, mas o que sinto por ti é maior. Conto os dias até te voltar a abraçar.',
'Pedir desculpa':'Sei que errei e que as palavras nem sempre chegam. Mas quero que saibas que me importo contigo e que estou disposto a fazer melhor. Desculpa.'};
function data(){return{occ,sender:$('sender').value.trim(),recipient:$('recipient').value.trim(),whatsapp:$('whatsapp').value.trim(),email:$('email').value.trim(),start:$('start').value,meet:$('meet').value,message:$('message').value.trim(),song:$('song').value.trim(),songurl:$('songurl').value.trim(),photos}}
function embed(u){
 let m=u.match(/(?:youtu\.be\/|[?&]v=|shorts\/|embed\/)([\w-]{11})/);
 if(m)return `<iframe class="player" src="https://www.youtube-nocookie.com/embed/${m[1]}" allow="autoplay; encrypted-media" allowfullscreen></iframe>`;
 m=u.match(/open\.spotify\.com\/(?:intl-[\w-]+\/)?(track|album|playlist)\/(\w+)/);
 if(m)return `<iframe class="spot" src="https://open.spotify.com/embed/${m[1]}/${m[2]}" allow="encrypted-media"></iframe>`;
 return /^https?:\/\//.test(u)?`<a class="btn" href="${esc(u)}" target="_blank" rel="noopener">Ouvir a nossa música</a>`:'';
}
function pageHTML(d){
 const phone=d.whatsapp.replace(/\D/g,'');
 const gallery=d.photos.map((p,i)=>`<img src="${p}" alt="Uma memória especial"${i===0?' class="first"':''}>`).join('');
 const S='script';
 return `<!doctype html><html lang="pt"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Para ${esc(d.recipient)} ♥</title>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,600;1,9..144,600&family=Inter:wght@400;700&display=swap" rel="stylesheet"><style>
*{box-sizing:border-box}body{margin:0;background:#1d0a12;color:#fff;font-family:Inter,system-ui,sans-serif;color-scheme:dark}
.cover{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:40px 22px;background:radial-gradient(circle at 50% 0,#561a33,#1d0a12 72%);transition:opacity .6s}
.kick{letter-spacing:.3em;text-transform:uppercase;font-size:12px;color:#f3b6c6}
.env{position:relative;width:min(300px,76vw);aspect-ratio:3/2;margin:28px 0;border:0;border-radius:18px;background:linear-gradient(#ffdbe4,#f7c3d0);box-shadow:0 26px 60px #0009;cursor:pointer;padding:0;overflow:hidden}
.flap{position:absolute;left:0;right:0;top:0;height:58%;background:#f9cdd8;clip-path:polygon(0 0,100% 0,50% 100%);transform-origin:top;transition:transform .6s}
.seal{position:absolute;left:50%;top:58%;transform:translate(-50%,-50%);width:66px;height:66px;border-radius:50%;background:#f43f68;box-shadow:0 6px 0 #c92c52;display:grid;place-items:center;color:#fff;font-size:28px}
.open .flap{transform:scaleY(-1)}
h1{font:600 clamp(36px,9vw,58px)/1.1 Fraunces,Georgia,serif;margin:6px 0 10px}h1 em{color:#f27a98}
.tap{margin-top:26px;border:1px solid #ffffff33;background:#ffffff12;color:#fff;border-radius:999px;padding:14px 26px;font:700 16px Inter,sans-serif;cursor:pointer}
.content{display:none;max-width:720px;margin:auto;padding:40px 20px 70px;text-align:center}.shown .content{display:block}.shown .cover{display:none}
.stats{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;margin:26px 0}.stat{background:#ffffff10;border:1px solid #ffffff1f;border-radius:18px;padding:16px 20px;min-width:150px}.stat b{display:block;font:600 34px Fraunces,Georgia,serif;color:#f27a98}.stat span{font-size:14px;color:#e8c9d3}
.gallery{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:26px 0}.gallery img{width:100%;height:clamp(150px,34vw,280px);object-fit:cover;border-radius:16px}.gallery .first{grid-column:1/-1;height:clamp(220px,55vw,420px)}
.letter{white-space:pre-wrap;text-align:left;background:#fff8fa;color:#2e0f1c;border-radius:22px;padding:28px;line-height:1.85;font:400 19px/1.8 Fraunces,Georgia,serif}
.song{margin:30px 0}.player{width:100%;aspect-ratio:16/9;border:0;border-radius:16px;margin-top:12px}.spot{width:100%;height:152px;border:0;border-radius:16px;margin-top:12px}
.btn{display:inline-block;background:#f43f68;color:#fff;text-decoration:none;padding:15px 24px;border-radius:999px;font-weight:700;margin-top:10px}
.foot{color:#c7a8b3;font-size:14px;margin-top:40px}
</style></head><body>
<section class="cover"><div class="kick">${esc(KICK[d.occ])}</div>
<button class="env" id="env" aria-label="Abrir o envelope"><span class="flap"></span><span class="seal">♥</span></button>
<h1>Para <em>${esc(d.recipient)}</em></h1><p>Tenho uma coisa importante para te dizer</p><button class="tap" id="tap">Toca para abrir ❤️</button></section>
<main class="content"><h1>Para <em>${esc(d.recipient)}</em></h1><p style="color:#e8c9d3">De ${esc(d.sender)}, com carinho.</p>
<div class="stats" id="stats"></div><div class="gallery">${gallery}</div>
<div class="letter">${esc(d.message||DEF[d.occ])}</div>
${d.song||d.songurl?`<div class="song">${d.song?`<p>🎵 A nossa música: <b>${esc(d.song)}</b></p>`:''}${d.songurl?embed(d.songurl):''}</div>`:''}
${phone?`<a class="btn" href="https://wa.me/${phone}" target="_blank" rel="noopener">Responder no WhatsApp</a>`:''}
<p class="foot">Feito com ♥ por ${esc(d.sender)}</p></main>
<${S}>
const start=${JSON.stringify(d.start)},meet=${JSON.stringify(d.meet)},day=864e5,now=new Date();now.setHours(12,0,0,0);
let h='';
if(start){const n=Math.floor((now-new Date(start+'T12:00:00'))/day);if(n>=0)h+='<div class="stat"><b>'+n+'</b><span>dias juntos</span></div>'}
if(meet){const n=Math.ceil((new Date(meet+'T12:00:00')-now)/day);if(n>=0)h+='<div class="stat"><b>'+n+'</b><span>'+(n===0?'é hoje o reencontro!':'dias para o reencontro')+'</span></div>'}
document.getElementById('stats').innerHTML=h;
function openIt(){document.getElementById('env').classList.add('open');setTimeout(()=>{document.body.classList.add('shown');scrollTo(0,0)},650)}
document.getElementById('env').onclick=openIt;document.getElementById('tap').onclick=openIt;
</${S}></body></html>`;
}

/* Criar página, registar e guardar na lista */
let lastReg='';
function register(d){
 const key=[d.occ,d.sender,d.recipient,d.whatsapp,d.email].join('|');if(key===lastReg)return;lastReg=key;
 const body=new URLSearchParams({'form-name':'registos',ocasiao:d.occ,remetente:d.sender,destinatario:d.recipient,whatsapp:d.whatsapp,email:d.email,data_registo:new Date().toLocaleString('pt-PT')});
 fetch('/',{method:'POST',headers:{'Content-Type':'application/x-www-form-urlencoded'},body:body.toString()}).catch(()=>{});
}
function mine(){try{return JSON.parse(localStorage.getItem('mdh-paginas')||'[]')}catch(e){return[]}}
function updateMine(){$('mineCount').textContent=mine().length}
function create(){
 const d=data();lastHTML=pageHTML(d);
 lastName='para-'+(d.recipient.normalize('NFD').replace(/[\u0300-\u036f]/g,'').replace(/[^\w]+/g,'-').toLowerCase()||'ti')+'.html';
 register(d);download();
 try{const l=mine();l.unshift({para:d.recipient,ocasiao:d.occ,data:new Date().toLocaleDateString('pt-PT')});localStorage.setItem('mdh-paginas',JSON.stringify(l.slice(0,30)))}catch(e){}
 updateMine();
 $('doneText').textContent=`Descarregámos o ficheiro «${lastName}». Envia-o a ${d.recipient} — abre em qualquer telemóvel ou computador.`;
 if(!navigator.canShare)$('shareBtn').classList.add('hidden');
 showStep(6);
}
function file(){return new File([lastHTML],lastName,{type:'text/html'})}
function download(){const u=URL.createObjectURL(new Blob([lastHTML],{type:'text/html;charset=utf-8'})),a=document.createElement('a');a.href=u;a.download=lastName;document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(u),1000)}
async function share(){const f=file();if(navigator.canShare&&navigator.canShare({files:[f]})){try{await navigator.share({files:[f],title:'Uma surpresa para ti ♥'})}catch(e){}}else toast('Este navegador não permite partilhar ficheiros. Usa «Descarregar de novo».')}
function showMine(){
 const l=mine(),m=document.createElement('div');m.className='modal';
 m.innerHTML=`<div class="sheet"><h2>As minhas páginas <button aria-label="Fechar">×</button></h2>${l.length?l.map(p=>`<div class="row"><b>Para ${esc(p.para)}</b><br><small>${esc(p.ocasiao)} · ${esc(p.data)}</small></div>`).join(''):'<p class="hint">Ainda não criaste nenhuma página neste navegador.</p>'}</div>`;
 m.onclick=e=>{if(e.target===m||e.target.tagName==='BUTTON')m.remove()};document.body.appendChild(m);
}
updateMine();showStep(1);
</script>
</body>
</html>
