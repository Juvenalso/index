<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Rega · Cacto e Suculenta</title>
<link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🌵</text></svg>">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light dark;--bg:#e9efe9;--card:#f7faf7;--tx:#16241b;--mut:#5d7164;--bd:#cfdcd2;--gr:#2e6b4a;--wa:#1f78b4;--bad:#b3392b;--on:#fff}
@media(prefers-color-scheme:dark){:root{--bg:#0f1712;--card:#17221b;--tx:#e6f0e8;--mut:#8da596;--bd:#2a3b2f;--gr:#6fc593;--wa:#6bb6e8;--bad:#ff8272;--on:#0f1712}}
*{box-sizing:border-box}
html{padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.5 "Bricolage Grotesque",system-ui,sans-serif}
main{max-width:920px;margin:0 auto;padding:20px 16px 48px;display:grid;gap:16px}
header{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
h1{font-size:1.5rem;margin:0;font-weight:800}
h2{font-size:1.05rem;margin:0 0 12px;font-weight:600}
.pill{display:inline-flex;align-items:center;gap:6px;font-size:.85rem;color:var(--mut);margin-right:12px}
.dot{width:9px;height:9px;border-radius:50%;background:var(--bad)}.dot.ok{background:var(--gr)}
.card{background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:18px}
.top{display:grid;grid-template-columns:150px 1fr;gap:20px;align-items:center}
.tube{position:relative;height:210px;width:76px;margin:auto;border:2px solid var(--bd);border-radius:12px;overflow:hidden;background:var(--bg)}
.fill{position:absolute;left:0;right:0;bottom:0;background:var(--wa);transition:height .6s;height:0}
.fill.on{background:var(--gr)}
.mark{position:absolute;left:-2px;right:-2px;border-top:2px dashed var(--bad);transition:bottom .3s}
.big{font-size:3.4rem;font-weight:800;line-height:1}
.mut{color:var(--mut);font-size:.9rem}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:end;margin-top:14px}
label{display:grid;gap:4px;font-size:.85rem;color:var(--mut)}
input[type=number],input[type=text],input[type=password]{font:inherit;color:var(--tx);background:var(--bg);border:1px solid var(--bd);border-radius:8px;padding:8px 10px;width:100%;min-width:0}
button{font:inherit;font-weight:600;border:0;border-radius:10px;padding:10px 16px;background:var(--gr);color:var(--on);cursor:pointer}
button.sec{background:transparent;color:var(--tx);border:1px solid var(--bd)}
button:disabled{opacity:.45;cursor:not-allowed}
:focus-visible{outline:3px solid var(--wa);outline-offset:2px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px}
.sw{display:flex;align-items:center;gap:10px;font-size:1rem;color:var(--tx)}
.sw input{width:22px;height:22px;accent-color:var(--gr)}
table{width:100%;border-collapse:collapse;font-size:.95rem}
th,td{text-align:left;padding:8px 6px;border-bottom:1px solid var(--bd)}
th{color:var(--mut);font-weight:600;font-size:.85rem}
.wrap{overflow-x:auto}
details summary{cursor:pointer;font-weight:600}
.msg{font-size:.85rem;color:var(--mut);margin-top:8px;min-height:1.2em}
@media(max-width:520px){.top{grid-template-columns:1fr}.big{font-size:2.8rem}}
</style>
</head>
<body>
<main>
<header>
  <h1>Rega do cacto e da suculenta</h1>
  <div><span class="pill"><span class="dot" id="dBroker"></span>Internet</span><span class="pill"><span class="dot" id="dEsp"></span>ESP32</span></div>
</header>

<section class="card top">
  <div class="tube" aria-hidden="true"><div class="fill" id="fill"></div><div class="mark" id="mark"></div></div>
  <div>
    <div class="mut">Umidade do solo</div>
    <div class="big" id="umid">--%</div>
    <div class="mut" id="sub">Aguardando o ESP32…</div>
    <div class="mut" id="ultima" style="margin-top:6px">Última rega: —</div>
    <div class="row">
      <label>Segundos<input type="number" id="seg" min="1" max="60" value="5" style="width:90px"></label>
      <button id="regar" disabled>Regar agora</button>
      <button id="parar" class="sec" disabled>Parar bomba</button>
    </div>
  </div>
</section>

<section class="card">
  <h2>Rega automática</h2>
  <label class="sw"><input type="checkbox" id="a"> Regar sozinho quando o solo estiver seco</label>
  <div class="grid" style="margin-top:14px">
    <label>Regar abaixo de (%)<input type="number" id="l" min="1" max="99"></label>
    <label>Duração da rega (s)<input type="number" id="d" min="1" max="60"></label>
    <label>Intervalo mínimo (min)<input type="number" id="i" min="1" max="1440"></label>
  </div>
  <details style="margin-top:14px"><summary>Calibração do sensor</summary>
    <p class="mut">Leitura bruta atual: <b id="raw">—</b>. Com o sensor no ar ou em solo seco, use como “seco”; com a ponta na água, use como “molhado”.</p>
    <div class="grid">
      <label>Valor seco<input type="number" id="s" min="0" max="4095"></label>
      <label>Valor molhado<input type="number" id="m" min="0" max="4095"></label>
    </div>
    <div class="row"><button class="sec" id="cs">Usar leitura como seco</button><button class="sec" id="cm">Usar leitura como molhado</button></div>
  </details>
  <div class="row"><button id="salvar" disabled>Salvar configuração</button></div>
  <div class="msg" id="msg"></div>
</section>

<section class="card">
  <h2>Histórico de acionamentos</h2>
  <div class="wrap"><table><thead><tr><th>Quando</th><th>Origem</th><th>Duração</th><th>Umidade antes</th></tr></thead>
  <tbody id="hist"><tr><td colspan="4" class="mut">Nenhum acionamento registrado ainda.</td></tr></tbody></table></div>
</section>

<section class="card">
  <details><summary>Conexão</summary>
    <p class="mut">O ESP32 e esta página conversam por um broker MQTT. O “código” abaixo funciona como senha: quem souber consegue acionar a bomba. Use o mesmo valor no firmware.</p>
    <div class="grid">
      <label>Broker (WebSocket seguro)<input type="text" id="cUrl"></label>
      <label>Código do dispositivo<input type="text" id="cP"></label>
      <label>Usuário (opcional)<input type="text" id="cU" autocomplete="off"></label>
      <label>Senha (opcional)<input type="password" id="cW" autocomplete="off"></label>
    </div>
    <div class="row"><button id="cOk">Salvar e reconectar</button></div>
  </details>
</section>
</main>

<script src="https://cdn.jsdelivr.net/npm/mqtt@5.10.1/dist/mqtt.min.js"></script>
<script>
const $ = id => document.getElementById(id);
let S = {url:'wss://broker.emqx.io:8084/mqtt', user:'', pass:'', p:'cacto-' + Math.random().toString(36).slice(2, 8)};
try { Object.assign(S, JSON.parse(localStorage.getItem('rega') || '{}')); localStorage.setItem('rega', JSON.stringify(S)); } catch (e) {}
let cli, espOn = false, brokerOn = false, rawAtual = null, estado = null, sujo = false;

function atualizaBotoes() {
  const ok = brokerOn && espOn;
  $('regar').disabled = $('parar').disabled = $('salvar').disabled = !ok;
  $('dBroker').classList.toggle('ok', brokerOn);
  $('dEsp').classList.toggle('ok', espOn);
}
function conectar() {
  if (cli) cli.end(true);
  const o = {reconnectPeriod: 3000, clientId: 'web-' + Math.random().toString(16).slice(2, 10)};
  if (S.user) { o.username = S.user; o.password = S.pass; }
  cli = mqtt.connect(S.url, o);
  cli.on('connect', () => { brokerOn = true; atualizaBotoes(); ['umidade', 'estado', 'online', 'historico'].forEach(t => cli.subscribe(S.p + '/' + t)); });
  cli.on('close', () => { brokerOn = false; espOn = false; atualizaBotoes(); });
  cli.on('message', (t, m) => {
    const k = t.slice(S.p.length + 1), s = m.toString();
    try {
      if (k === 'online') { espOn = s === '1'; atualizaBotoes(); }
      else if (k === 'umidade') mostraUmidade(JSON.parse(s));
      else if (k === 'estado') mostraEstado(JSON.parse(s));
      else if (k === 'historico') mostraHistorico(JSON.parse(s));
    } catch (e) { console.error(e); }
  });
}
function mostraUmidade(d) {
  rawAtual = d.r;
  $('umid').textContent = d.u + '%';
  $('raw').textContent = d.r;
  $('fill').style.height = d.u + '%';
}
function mostraEstado(e) {
  estado = e;
  $('fill').classList.toggle('on', e.b);
  $('sub').textContent = e.b ? 'Bomba ligada agora' : (e.a ? 'Automático ligado' : 'Automático desligado');
  $('mark').style.bottom = e.l + '%';
  if (!sujo) { $('a').checked = e.a; $('l').value = e.l; $('d').value = e.d; $('i').value = e.i; $('s').value = e.s; $('m').value = e.m; }
}
function quando(t) {
  if (!t) return 'sem hora';
  return new Date(t * 1000).toLocaleString('pt-BR', {day: '2-digit', month: '2-digit', hour: '2-digit', minute: '2-digit'});
}
function mostraHistorico(h) {
  if (!h.length) return;
  h = h.slice().reverse();
  const u = h[0];
  $('ultima').textContent = 'Última rega: ' + quando(u.t) + ' (' + (u.m === 'a' ? 'automática' : 'manual') + ')';
  $('hist').innerHTML = h.map(e => '<tr><td>' + quando(e.t) + '</td><td>' + (e.m === 'a' ? 'Automática' : 'Manual') + '</td><td>' + e.d + ' s</td><td>' + e.u + '%</td></tr>').join('');
}
function pub(t, v) { if (cli) cli.publish(S.p + '/cmd/' + t, String(v)); }

$('regar').onclick = () => pub('regar', Math.min(60, Math.max(1, +$('seg').value || 5)));
$('parar').onclick = () => pub('regar', 0);
$('salvar').onclick = () => {
  pub('config', JSON.stringify({a: $('a').checked, l: +$('l').value, d: +$('d').value, i: +$('i').value, s: +$('s').value, m: +$('m').value}));
  sujo = false; $('msg').textContent = 'Configuração enviada.';
};
$('cs').onclick = () => { if (rawAtual != null) { $('s').value = rawAtual; sujo = true; } };
$('cm').onclick = () => { if (rawAtual != null) { $('m').value = rawAtual; sujo = true; } };
['a', 'l', 'd', 'i', 's', 'm'].forEach(id => $(id).addEventListener('input', () => { sujo = true; $('msg').textContent = 'Alterações ainda não salvas.'; }));

$('cUrl').value = S.url; $('cP').value = S.p; $('cU').value = S.user; $('cW').value = S.pass;
$('cOk').onclick = () => {
  S = {url: $('cUrl').value.trim(), p: $('cP').value.trim(), user: $('cU').value, pass: $('cW').value};
  try { localStorage.setItem('rega', JSON.stringify(S)); } catch (e) {}
  espOn = false; atualizaBotoes(); conectar();
};
conectar();
</script>
</body>
</html>
