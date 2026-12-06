<!DOCTYPE html>
<html lang="pt-BR"><head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Casa Nostra | BIB #20</title>
<style>
:root{color-scheme:dark;--bg:#050505;--pn:#101010;--ln:#2e2e2e;--r:#ececec;--r2:#5c5c5c;--tx:#fff;--mu:#9a9a9a;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--tx);font-family:"Arial Narrow","Roboto Condensed",Impact,system-ui,sans-serif;overflow-x:hidden}
body:before{content:"";position:fixed;inset:0;background:repeating-linear-gradient(115deg,transparent 0 38px,#ffffff09 38px 40px);pointer-events:none}
.top{position:relative;display:flex;justify-content:space-between;align-items:center;gap:10px;padding:14px 18px;border-bottom:1px solid var(--ln)}
.brand{font-size:18px;font-weight:900;letter-spacing:5px;text-transform:uppercase}
.brand i{display:inline-block;width:12px;height:12px;background:var(--r);margin-right:10px;transform:rotate(45deg)}
button,.dbtn{font:inherit;font-weight:800;text-transform:uppercase;letter-spacing:1.5px;cursor:pointer;border:0;color:#000;background:var(--r);padding:10px 16px;clip-path:polygon(10px 0,100% 0,calc(100% - 10px) 100%,0 100%);text-decoration:none;display:inline-block}
button:hover,.dbtn:hover{background:#9a9a9a;color:#000}
button.g{background:#1b1b1b;color:#fff}
button.g:hover{background:var(--r);color:#000}
.mini{padding:6px 11px;font-size:12px}
.hero{position:relative;padding:54px 18px 30px;max-width:1000px;margin:0 auto}
.hero small{color:var(--r);letter-spacing:6px;font-weight:800}
.hero h1{margin:6px 0 0;font-size:clamp(46px,14vw,130px);line-height:.88;text-transform:uppercase;font-weight:900}
.hero h1 em{font-style:normal;color:transparent;-webkit-text-stroke:2px var(--r)}
.hero p{max-width:460px;color:var(--mu);margin:14px 0 0;font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
.rec{position:relative;max-width:1000px;margin:0 auto;padding:10px 18px 60px}
.bx{background:var(--pn);border:1px solid var(--ln);border-left:4px solid var(--r);padding:16px;margin-bottom:14px}
.bx h3{margin:0 0 10px;text-transform:uppercase;letter-spacing:3px;font-size:15px;color:var(--r)}
.bx ul{margin:0;padding:0;list-style:none}
.bx li{padding:8px 0;border-bottom:1px solid var(--ln);font-size:16px}
.bx li:last-child{border:0}
.bx li:before{content:"\25B8 ";color:var(--r);font-weight:900}
.cta{text-align:center;margin:6px 0 20px}
.fg{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:10px}
.fg label,.dr label{display:block;font-size:11px;letter-spacing:2px;color:var(--mu);text-transform:uppercase;margin-bottom:4px}
.fg .w{grid-column:1/-1}
input,select,textarea{background:#000;border:1px solid var(--ln);color:#fff;padding:9px;font:inherit;width:100%;min-width:0}
textarea{min-height:76px;resize:vertical}
input:focus,select:focus,textarea:focus{outline:1px solid var(--r)}
.row{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.msg{color:var(--r);font-size:13px;min-height:18px;margin-top:8px;font-family:system-ui,sans-serif}
.msg.ok{color:#fff}
#fOut{margin-top:10px;min-height:150px;font:13px ui-monospace,Menlo,monospace}
.closed{text-align:center;padding:30px 16px}
.closed b{font-size:26px;text-transform:uppercase;color:var(--r);letter-spacing:3px}
.closed p{color:var(--mu);font-family:system-ui,sans-serif}
.prog{display:flex;gap:6px;margin-bottom:18px}
.ps{flex:1;border-top:4px solid var(--ln);padding-top:6px;color:var(--mu);font-size:11px;letter-spacing:2px;text-transform:uppercase;display:flex;gap:6px;align-items:center;min-width:0}
.ps b{width:20px;height:20px;border:1px solid var(--ln);display:inline-flex;align-items:center;justify-content:center;font-size:12px;flex:none}
.ps span{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.ps.a{border-color:var(--r);color:#fff}.ps.a b{background:var(--r);border-color:var(--r);color:#000}
.ps.d{border-color:var(--r2)}.ps.d b{background:var(--r2);border-color:var(--r2);color:#fff}
@media(max-width:520px){.ps span{display:none}}
.fh small{color:var(--r);letter-spacing:5px;font-weight:800;font-size:11px}
.fh h4{margin:2px 0 0;font-size:clamp(26px,7vw,40px);text-transform:uppercase;font-weight:900}
.fh p{color:var(--mu);margin:2px 0 14px;font-family:system-ui,sans-serif}
.qb{display:flex;gap:12px;background:#000;border:1px solid var(--ln);padding:12px;margin-bottom:10px;transition:border-color .2s}
.qb:focus-within{border-color:var(--r)}
.qb.err{border-color:var(--r);box-shadow:0 0 0 1px var(--r)}
.qn{font-size:32px;font-weight:900;color:var(--r2);min-width:42px}
.qc{flex:1;min-width:0}
.qc label{display:block;font-size:15px;color:#fff;letter-spacing:.3px;text-transform:none;margin-bottom:8px;font-family:system-ui,sans-serif;line-height:1.35}
.opts{display:flex;gap:8px;flex-wrap:wrap}
.chip{clip-path:none;background:#141414;border:1px solid var(--ln);padding:10px 14px;text-transform:none;letter-spacing:.3px;font-family:system-ui,sans-serif}
.chip:hover{background:#222;color:#fff}
.chip.on,.chip.on:hover{background:var(--r);border-color:var(--r);color:#000}
.seal{text-align:center}
.seal p{color:var(--mu);font-family:system-ui,sans-serif}
.stamp{display:inline-block;border:4px solid var(--r);color:var(--r);font-size:clamp(28px,8vw,44px);font-weight:900;text-transform:uppercase;letter-spacing:4px;padding:10px 22px;margin:8px 0 14px;transform:rotate(-6deg);animation:st .5s cubic-bezier(.2,1.6,.4,1)}
@keyframes st{from{transform:scale(2.4) rotate(-14deg);opacity:0}to{transform:rotate(-6deg);opacity:1}}
.seal .row{justify-content:center}
.modal{position:fixed;inset:0;background:#000d;display:none;align-items:center;justify-content:center;padding:20px;z-index:30}.modal.on{display:flex}
.box{background:var(--pn);border:1px solid var(--r);padding:22px;width:100%;max-width:330px}
.box h3{margin:0 0 12px;text-transform:uppercase;letter-spacing:3px;font-size:16px}
.sh{position:fixed;inset:0;background:#000a;opacity:0;pointer-events:none;transition:opacity .25s;z-index:14}
.sh.on{opacity:1;pointer-events:auto}
.dr{position:fixed;top:0;right:0;bottom:0;width:min(520px,100%);background:var(--pn);border-left:3px solid var(--r);padding:calc(18px + env(safe-area-inset-top,0px)) 16px 40px;overflow:auto;transform:translateX(100%);transition:transform .25s;z-index:15}
.dr.on{transform:none}
.dr h2{margin:0;text-transform:uppercase;letter-spacing:4px;color:var(--r);font-size:18px}
.dr .f{margin-top:14px}
.hid{display:none!important}
footer{position:relative;text-align:center;color:var(--mu);font-size:11px;letter-spacing:2px;padding:0 10px 26px}
</style>
</head>
<body>
<div class="top">
  <div class="brand"><i></i><span id="brand">Casa Nostra</span></div>
  <div><a class="dbtn hid" id="dTop" target="_blank" rel="noopener">Discord</a> <button class="g" id="btnDono">Dono</button></div>
</div>
<div class="msg" id="topMsg" style="text-align:center"></div>
<section class="hero">
  <small id="tag">RECRUTAMENTO</small>
  <h1 id="title">Casa<br><em>Nostra</em></h1>
  <p id="intro"></p>
</section>
<section class="rec" id="recrutamento">
  <div class="bx hid" id="reqBox"><h3>Requisitos</h3><ul id="reqList"></ul></div>
  <div class="cta"><a class="dbtn hid" id="dMid" target="_blank" rel="noopener">Entrar no nosso Discord</a></div>
  <div class="bx hid" id="closedBox"><div class="closed"><b>Recrutamento fechado</b><p>No momento não estamos aceitando candidaturas. Fique de olho no Discord.</p></div></div>
  <div class="bx" id="formBox">
    <h3>Dossiê de recrutamento</h3>
    <div id="wiz"></div>
  </div>
</section>
<footer>ENVIE A CANDIDATURA COPIADA PARA A LIDERANÇA NO DISCORD</footer>

<div class="sh" id="sh"></div>
<aside class="dr" id="painel">
  <div style="display:flex;justify-content:space-between;align-items:center"><h2>Painel do dono</h2><button class="g mini" id="btnFecha">Fechar</button></div>
  <div class="f"><label for="pNome">Nome da organização</label><input id="pNome"></div>
  <div class="f"><label for="pAberto">Recrutamento</label><select id="pAberto"><option value="1">Aberto</option><option value="0">Fechado</option></select></div>
  <div class="f"><label for="pIntro">Texto de apresentação</label><textarea id="pIntro"></textarea></div>
  <div class="f"><label for="pReqs">Requisitos (um por linha)</label><textarea id="pReqs" style="min-height:140px"></textarea></div>
  <div class="f"><label for="pDisc">Link do Discord</label><input id="pDisc" placeholder="https://discord.gg/..."></div>
  <div class="f"><label for="pSenha">Nova senha do painel (deixe vazio para manter)</label><input id="pSenha" type="password" autocomplete="new-password"></div>
  <div class="row"><button id="btnSalvar">Salvar e publicar</button></div>
  <div class="msg" id="pMsg"></div>
</aside>

<div class="modal" id="mSenha"><div class="box"><h3>Acesso do dono</h3><input id="sIn" type="password" placeholder="Senha" autocomplete="current-password"><div class="msg" id="sMsg"></div><div class="row"><button id="sOk" type="button">Entrar</button><button class="g" id="sNo" type="button">Cancelar</button></div></div></div>
<script type="application/json" id="cfg">{"nome":"Casa Nostra | BIB #20","aberto":true,"intro":"Quer fazer parte da família? Preencha a ficha abaixo e envie para a liderança.","reqs":[],"discord":"https://discord.gg/mbStxhnZC"}</script>
<script>
var BASE="<!DOCTYPE html>\n"+document.documentElement.outerHTML;
var C={};try{C=JSON.parse(document.getElementById("cfg").textContent)||{}}catch(e){}
function $(i){return document.getElementById(i)}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
function okLink(u){return typeof u==="string"&&/^https:\/\//.test(u)}
function render(){
  var nome=C.nome||"Casa Nostra | BIB #20",p=nome.split("|"),main=p[0].trim()||nome,tag=p.slice(1).join("|").trim();
  var w=main.split(/\s+/),last=w.pop();
  $("title").innerHTML=(w.length?esc(w.join(" "))+"<br>":"")+"<em>"+esc(last)+"</em>";
  $("brand").textContent=nome;document.title=nome;
  $("tag").textContent=(C.aberto?"RECRUTAMENTO ABERTO":"RECRUTAMENTO FECHADO")+(tag?" · "+tag:"");
  $("intro").textContent=C.intro||"";
  var rq=(C.reqs||[]);
  $("reqBox").classList.toggle("hid",!rq.length);
  $("reqList").innerHTML=rq.map(function(r){return "<li>"+esc(r)+"</li>"}).join("");
  ["dTop","dMid"].forEach(function(id){var a=$(id);if(okLink(C.discord)){a.href=C.discord;a.classList.remove("hid")}else a.classList.add("hid")});
  $("formBox").classList.toggle("hid",!C.aberto);
  $("closedBox").classList.toggle("hid",!!C.aberto);
}
var QS={
1:["Nick no jogo:","in"],
2:["Level no jogo:","num"],
3:["Idade real:","num"],
4:["Como você deseja ser chamado dentro da facção (vulgo / apelido)?","in"],
5:["Disponibilidade de horários (dias e turnos que joga):","ta"],
6:["Possui microfone funcional para usar em call durante ações e reuniões?","ch",["Sim, tenho microfone","Não tenho microfone"]],
7:["O que é RDM e VDM? Explique a diferença:","ta"],
8:["O que é Metagaming (MG) e Powergaming (PG)?","ta"],
9:["O que é Combat Logging (CL)?","ta"],
10:["O que você entende por Amor à Vida e como age se for rendido em desvantagem?","ta"],
11:["Por que você deseja entrar na {f} e o que pretende agregar ao grupo?","ta"],
12:["Já participou de outra facção antes? Se sim, qual foi e por que saiu?","ta"],
13:["Você se compromete a bater metas, comparecer nas ações e respeitar a hierarquia sem criar confusão?","ch",["Sim, me comprometo","Não me comprometo"],1],
14:["Você faz o juramento de ser 100% fiel à facção, nunca vazar informações internas, cargos, planos ou localizações — nem mesmo se um dia sair?","ch",["Sim, eu juro","Não faço o juramento"],1],
15:["Está ciente de que qualquer traição, quebra de regra ou desrespeito grave resultará em expulsão imediata e punição dentro do RP?","ch",["Sim, estou ciente","Não estou ciente"],1]
};
var FS=[
{n:"Identificação",d:"Quem é você dentro do jogo?",q:[1,2,3,4,5,6]},
{n:"Conhecimento",d:"Mostre que conhece as regras do RP.",q:[7,8,9,10]},
{n:"Sua história",d:"O que te trouxe até aqui?",q:[11,12,13]},
{n:"Juramento",d:"Sele a sua palavra.",q:[14,15]}
];
var A={},step=0;
function facNome(){return (C.nome||"Casa Nostra | BIB #20").split("|")[0].trim()}
function qtxt(id){return QS[id][0].replace("{f}",facNome())}
function wizRender(){
  var f=FS[step],h='<div class="prog">';
  FS.forEach(function(x,i){h+='<div class="ps'+(i<step?' d':i===step?' a':'')+'"><b>'+(i+1)+'</b><span>'+x.n+'</span></div>'});
  h+='</div><div class="fh"><small>FASE '+(step+1)+' DE '+FS.length+'</small><h4>'+f.n+'</h4><p>'+f.d+'</p></div>';
  f.q.forEach(function(id){
    var q=QS[id],v=A[id]==null?"":A[id];
    h+='<div class="qb" data-id="'+id+'"><div class="qn">'+String(id).padStart(2,"0")+'</div><div class="qc"><label>'+esc(qtxt(id))+'</label>';
    if(q[1]==="ta")h+='<textarea maxlength="350" data-a="'+id+'">'+esc(v)+'</textarea>';
    else if(q[1]==="ch")h+='<div class="opts">'+q[2].map(function(o,i){return '<button type="button" class="chip'+(String(v)===String(i)?' on':'')+'" data-c="'+id+'" data-i="'+i+'">'+esc(o)+'</button>'}).join("")+'</div>';
    else h+='<input maxlength="60" data-a="'+id+'"'+(q[1]==="num"?' type="number" min="0"':'')+' value="'+esc(v)+'">';
    h+='</div></div>';
  });
  h+='<div class="row">'+(step?'<button class="g" id="wBack" type="button">Voltar</button>':'')+'<button id="wNext" type="button">'+(step===FS.length-1?'Selar candidatura':'Próxima fase')+'</button></div><div class="msg" id="wMsg"></div>';
  $("wiz").innerHTML=h;
}
function copiar(t,m){
  var ok=function(){m.className="msg ok";m.textContent="Copiado! Cole no Discord e envie para a liderança."};
  var fb=function(){var ta=document.createElement("textarea");ta.value=t;document.body.appendChild(ta);ta.select();try{document.execCommand("copy");ok()}catch(e){m.className="msg";m.textContent="Não foi possível copiar. Selecione o texto abaixo."}ta.remove()};
  try{navigator.clipboard.writeText(t).then(ok,fb)}catch(e){fb()}
}
var PARTES=[];
function wizNext(){
  var f=FS[step],miss=[],bad=[];
  f.q.forEach(function(id){var v=A[id];if(v==null||String(v).trim()==="")miss.push(id);else if(QS[id][3]&&String(v)!=="0")bad.push(id)});
  document.querySelectorAll(".qb").forEach(function(b){var i=+b.dataset.id;b.classList.toggle("err",miss.indexOf(i)>-1||bad.indexOf(i)>-1)});
  var m=$("wMsg");
  if(miss.length){m.textContent="Responda todas as perguntas desta fase ("+miss.length+" faltando).";return}
  if(bad.length){m.textContent="Para entrar na "+facNome()+" é preciso aceitar esse compromisso.";return}
  if(step<FS.length-1){step++;wizRender();$("formBox").scrollIntoView({behavior:"smooth"});return}
  selar();
}
function selar(){
  var blocks=[];
  FS.forEach(function(f,i){
    var b=(i===0?"📜 CANDIDATURA — "+(C.nome||"CASA NOSTRA | BIB #20").toUpperCase()+"\n\n":"")+"━━ FASE "+(i+1)+" — "+f.n.toUpperCase()+" ━━";
    f.q.forEach(function(id){var q=QS[id],a=q[1]==="ch"?q[2][A[id]]:String(A[id]).trim();b+="\n"+id+". "+qtxt(id)+"\n➜ "+a});
    blocks.push(b);
  });
  PARTES=[];var cur="";
  blocks.forEach(function(b){if(cur&&(cur+"\n\n"+b).length>1900){PARTES.push(cur);cur=b}else cur=cur?cur+"\n\n"+b:b});
  PARTES.push(cur);
  var tudo=PARTES.join("\n\n");
  var h='<div class="seal"><div class="stamp">Candidatura<br>selada</div><p>'+(PARTES.length>1?'O Discord limita cada mensagem a 2000 caracteres. Copie e envie em '+PARTES.length+' partes, na ordem.':'Copie e cole no Discord, enviando para a liderança.')+'</p><textarea id="fOut" readonly></textarea><div class="row">';
  if(PARTES.length>1)PARTES.forEach(function(p,i){h+='<button type="button" data-p="'+i+'">Copiar parte '+(i+1)+'</button>'});
  else h+='<button type="button" data-p="0">Copiar de novo</button>';
  h+='<a class="dbtn hid" id="dSeal" target="_blank" rel="noopener">Abrir Discord</a><button class="g" type="button" id="wNova">Nova candidatura</button></div><div class="msg" id="wMsg"></div></div>';
  $("wiz").innerHTML=h;
  $("fOut").value=tudo;
  var a=$("dSeal");if(okLink(C.discord)){a.href=C.discord;a.classList.remove("hid")}
  if(PARTES.length===1)copiar(PARTES[0],$("wMsg"));else $("wMsg").textContent="";
}
$("wiz").oninput=function(e){var id=e.target.dataset.a;if(id)A[id]=e.target.value};
$("wiz").onclick=function(e){
  var c=e.target.closest("[data-c]");
  if(c){A[c.dataset.c]=c.dataset.i;c.parentNode.querySelectorAll(".chip").forEach(function(x){x.classList.remove("on")});c.classList.add("on");c.closest(".qb").classList.remove("err");return}
  var p=e.target.closest("[data-p]");
  if(p){copiar(PARTES[+p.dataset.p],$("wMsg"));return}
  if(e.target.closest("#wBack")){step--;wizRender();$("formBox").scrollIntoView({behavior:"smooth"});return}
  if(e.target.closest("#wNext")){wizNext();return}
  if(e.target.closest("#wNova")){A={};step=0;wizRender();$("formBox").scrollIntoView({behavior:"smooth"})}
};
wizRender();
var DSH="9c399b59e5d825dc097de9cb9ee230d015b251db43c4f5a066bebb13cc39f6fd";
function hashAtual(){return C.sh||DSH}
async function sha(x){var b=await crypto.subtle.digest("SHA-256",new TextEncoder().encode("casa-nostra:"+x));return Array.from(new Uint8Array(b)).map(function(n){return n.toString(16).padStart(2,"0")}).join("")}
function abrir(){
  $("pNome").value=C.nome||"";$("pAberto").value=C.aberto?"1":"0";$("pIntro").value=C.intro||"";
  $("pReqs").value=(C.reqs||[]).join("\n");$("pDisc").value=C.discord||"";$("pMsg").textContent="";
  $("painel").classList.add("on");$("sh").classList.add("on");
  
}
function fechar(){$("painel").classList.remove("on");$("sh").classList.remove("on");try{sessionStorage.removeItem("dono")}catch(e){}}
$("btnDono").onclick=function(){$("sIn").value="";$("sMsg").textContent="";$("mSenha").classList.add("on");$("sIn").focus()};
$("sNo").onclick=function(){$("mSenha").classList.remove("on")};
async function entrar(){
  var m=$("sMsg");
  try{var h=await sha($("sIn").value);
    if(h===hashAtual()){$("mSenha").classList.remove("on");try{sessionStorage.setItem("dono",h)}catch(e){}abrir()}
    else m.textContent="Senha incorreta."}
  catch(e){m.textContent="Não foi possível verificar a senha neste navegador."}
}
$("sOk").onclick=entrar;
$("sIn").onkeydown=function(e){if(e.key==="Enter")entrar()};
$("btnFecha").onclick=$("sh").onclick=fechar;
$("btnSalvar").onclick=async function(){
  var m=$("pMsg");m.className="msg";
  var disc=$("pDisc").value.trim();
  if(disc&&!okLink(disc)){m.textContent="O link do Discord deve começar com https://";return}
  var np=$("pSenha").value,sh=hashAtual();
  if(np){if(np.length<4){m.textContent="A senha precisa ter pelo menos 4 caracteres.";return}sh=await sha(np)}
  var nc={sh:sh,nome:$("pNome").value.trim()||"Casa Nostra | BIB #20",aberto:$("pAberto").value==="1",intro:$("pIntro").value.trim(),
    reqs:$("pReqs").value.split("\n").map(function(s){return s.trim()}).filter(Boolean),discord:disc};
  var art=null;try{art=await claude.use("artifact")}catch(e){}
  if(!art){m.textContent="Só é possível publicar abrindo a página pelo Claude, na conta da dona.";return}
  m.textContent="Publicando…";
  var js=JSON.stringify(nc).replace(/</g,"\\u003c");
  var html=BASE.replace(/(<script type="application\/json" id="cfg">)[\s\S]*?(<\/script>)/,function(x,a,b){return a+js+b});
  try{await art.publish(html)}catch(e){
    var c=e&&e.code;
    m.textContent=c==="conflict"?"A página mudou. Tente de novo.":(c==="not_writer"||c==="not_granted")?"Só a dona da página pode salvar alterações.":"Não foi possível publicar."
  }
};
render();
try{if(sessionStorage.getItem("dono")===hashAtual())abrir();else fechar()}catch(e){}
</script></body></html>
