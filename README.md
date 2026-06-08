<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BacMaths — Outils interactifs</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Syne:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
  :root{--bg:#0d0d0f;--surface:#141416;--card:#1a1a1e;--border:rgba(255,255,255,0.07);--border-b:rgba(255,255,255,0.15);--accent:#6ee7b7;--accent2:#a78bfa;--accent3:#fb923c;--accent4:#38bdf8;--text:#f0f0f0;--muted:#888;--mono:'DM Mono',monospace;--sans:'Syne',sans-serif;}
  *{margin:0;padding:0;box-sizing:border-box;}
  body{background:var(--bg);color:var(--text);font-family:var(--sans);min-height:100vh;}
  nav{display:flex;align-items:center;gap:2rem;padding:1.2rem 2.5rem;border-bottom:1px solid var(--border);position:sticky;top:0;z-index:100;background:rgba(13,13,15,0.92);backdrop-filter:blur(12px);}
  .logo{font-size:1.1rem;font-weight:800;letter-spacing:-0.03em;}
  .logo span{color:var(--accent);}
  .nav-tabs{display:flex;gap:0.25rem;flex:1;overflow-x:auto;scrollbar-width:none;}
  .nav-tabs::-webkit-scrollbar{display:none;}
  .tab-btn{font-family:var(--mono);font-size:0.72rem;padding:0.4rem 0.9rem;border-radius:6px;border:1px solid transparent;background:transparent;color:var(--muted);cursor:pointer;white-space:nowrap;transition:all 0.2s;}
  .tab-btn:hover{color:var(--text);border-color:var(--border-b);}
  .tab-btn.active{background:var(--card);border-color:var(--border-b);color:var(--text);}
  .hero{padding:4rem 2.5rem 2rem;max-width:900px;}
  .hero h1{font-size:clamp(2rem,5vw,3.2rem);font-weight:800;line-height:1.1;letter-spacing:-0.04em;}
  .hero h1 em{font-style:normal;color:var(--accent);}
  .hero p{margin-top:0.75rem;color:var(--muted);font-family:var(--mono);font-size:0.8rem;}
  .section{display:none;padding:0 2.5rem 4rem;max-width:960px;animation:fadeIn 0.3s ease;}
  .section.active{display:block;}
  @keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
  .tool-card{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:1.75rem;margin-bottom:1.25rem;}
  .tool-title{font-size:0.7rem;font-family:var(--mono);color:var(--muted);text-transform:uppercase;letter-spacing:0.1em;margin-bottom:1.25rem;}
  .ctrl-row{display:flex;align-items:center;gap:1rem;margin-bottom:1rem;flex-wrap:wrap;}
  .ctrl-label{font-family:var(--mono);font-size:0.78rem;color:var(--muted);min-width:140px;}
  .ctrl-val{font-family:var(--mono);font-size:0.9rem;font-weight:500;color:var(--accent);min-width:50px;}
  input[type=range]{-webkit-appearance:none;flex:1;min-width:120px;height:3px;background:var(--border-b);border-radius:2px;outline:none;cursor:pointer;}
  input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;width:16px;height:16px;border-radius:50%;background:var(--accent);cursor:pointer;}
  input[type=number],select{background:var(--surface);border:1px solid var(--border-b);border-radius:8px;color:var(--text);font-family:var(--mono);font-size:0.82rem;padding:0.4rem 0.7rem;width:90px;outline:none;}
  select{width:auto;cursor:pointer;}
  .res-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:10px;margin-top:1.25rem;}
  .res-card{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:1rem;}
  .res-card .rl{font-size:0.65rem;font-family:var(--mono);color:var(--muted);text-transform:uppercase;letter-spacing:0.08em;margin-bottom:6px;}
  .res-card .rv{font-size:1.35rem;font-weight:700;letter-spacing:-0.02em;}
  .res-card .rs{font-size:0.68rem;font-family:var(--mono);color:var(--muted);margin-top:3px;}
  .rv.green{color:var(--accent);}
  .rv.purple{color:var(--accent2);}
  .rv.orange{color:var(--accent3);}
  .rv.blue{color:var(--accent4);}
  .formula-box{background:var(--surface);border:1px solid var(--border);border-left:3px solid var(--accent);border-radius:0 8px 8px 0;padding:0.75rem 1rem;font-family:var(--mono);font-size:0.78rem;color:var(--muted);margin-top:1rem;line-height:1.7;}
  .formula-box b{color:var(--text);font-weight:500;}
  .detail{margin-top:0.75rem;font-family:var(--mono);font-size:0.72rem;color:var(--muted);line-height:1.9;max-height:120px;overflow-y:auto;}
  .detail::-webkit-scrollbar{width:4px;}
  .detail::-webkit-scrollbar-thumb{background:var(--border-b);border-radius:2px;}
  .dtable{width:100%;border-collapse:collapse;font-family:var(--mono);font-size:0.78rem;margin-top:0.5rem;}
  .dtable th{color:var(--muted);font-weight:400;text-align:left;padding:0.5rem 0.75rem;border-bottom:1px solid var(--border);font-size:0.65rem;text-transform:uppercase;letter-spacing:0.08em;}
  .dtable td{padding:0.6rem 0.75rem;border-bottom:1px solid var(--border);}
  .dtable tr:last-child td{border-bottom:none;}
  .dtable.deriv td:first-child{color:var(--accent2);}
  .dtable.deriv td:nth-child(2){color:var(--accent);}
  .dtable.integ td:first-child{color:var(--accent3);}
  .dtable.integ td:nth-child(2){color:var(--accent4);}
  .chart-wrap{position:relative;width:100%;height:200px;margin-top:1.25rem;}
  .err{color:#f87171;font-family:var(--mono);font-size:0.72rem;margin-top:6px;min-height:16px;}
  footer{border-top:1px solid var(--border);padding:1.5rem 2.5rem;font-family:var(--mono);font-size:0.7rem;color:var(--muted);display:flex;justify-content:space-between;}
</style>
</head>
<body>

<nav>
  <div class="logo">bac<span>maths</span></div>
  <div class="nav-tabs">
    <button class="tab-btn active" onclick="showTab('binomiale',this)">Loi binomiale</button>
    <button class="tab-btn" onclick="showTab('derivees',this)">Dérivées</button>
    <button class="tab-btn" onclick="showTab('integrales',this)">Intégrales</button>
    <button class="tab-btn" onclick="showTab('bienayme',this)">Bienaymé-Tchebychev</button>
  </div>
</nav>

<div class="hero">
  <h1>Outils interactifs<br>pour le <em>bac maths</em></h1>
  <p>// terminale · probabilités · analyse · statistiques</p>
</div>

<!-- BINOMIALE -->
<div id="sec-binomiale" class="section active">
  <div class="tool-card">
    <div class="tool-title">01 — Paramètres de la loi B(n ; p)</div>
    <div class="ctrl-row"><span class="ctrl-label">n (répétitions)</span><input type="range" id="bn" min="1" max="100" value="20" oninput="updateBin()"><span class="ctrl-val" id="bn-v">20</span></div>
    <div class="ctrl-row"><span class="ctrl-label">p (probabilité)</span><input type="range" id="bp" min="1" max="99" value="40" oninput="updateBin()"><span class="ctrl-val" id="bp-v">0.40</span></div>
    <div class="res-grid">
      <div class="res-card"><div class="rl">Espérance E(X)</div><div class="rv green" id="b-esp">8.000</div><div class="rs">n × p</div></div>
      <div class="res-card"><div class="rl">Variance V(X)</div><div class="rv purple" id="b-var">4.800</div><div class="rs">n × p × (1−p)</div></div>
      <div class="res-card"><div class="rl">Écart-type σ</div><div class="rv orange" id="b-sigma">2.191</div><div class="rs">√V(X)</div></div>
      <div class="res-card"><div class="rl">Loi</div><div class="rv blue" style="font-size:1rem;" id="b-loi">B(20 ; 0.40)</div></div>
    </div>
  </div>
  <div class="tool-card">
    <div class="tool-title">02 — Calcul de probabilité</div>
    <div class="ctrl-row">
      <span class="ctrl-label">Type</span>
      <select id="btype" onchange="updateBinCalc()">
        <option value="eq">P(X = k)</option>
        <option value="le">P(X ≤ k)</option>
        <option value="ge">P(X ≥ k)</option>
        <option value="lt">P(X &lt; k)</option>
        <option value="gt">P(X &gt; k)</option>
        <option value="range">P(a ≤ X ≤ b)</option>
      </select>
    </div>
    <div id="brow-k" class="ctrl-row"><span class="ctrl-label">k</span><input type="number" id="bk" min="0" value="5" oninput="updateBinCalc()"></div>
    <div id="brow-ab" class="ctrl-row" style="display:none;"><span class="ctrl-label">a</span><input type="number" id="ba" min="0" value="3" oninput="updateBinCalc()"><span class="ctrl-label" style="min-width:20px;">b</span><input type="number" id="bb" min="0" value="7" oninput="updateBinCalc()"></div>
    <div class="err" id="b-err"></div>
    <div class="formula-box" id="b-formula">—</div>
    <div class="res-grid" style="margin-top:0.75rem;">
      <div class="res-card" style="grid-column:span 2;"><div class="rl">Résultat</div><div class="rv green" id="b-res">—</div><div class="rs" id="b-pct">—</div></div>
    </div>
    <div class="detail" id="b-detail"></div>
  </div>
  <div class="tool-card">
    <div class="tool-title">03 — Distribution P(X = k)</div>
    <div class="chart-wrap"><canvas id="bChart" role="img" aria-label="Distribution binomiale"></canvas></div>
  </div>
</div>

<!-- DERIVEES -->
<div id="sec-derivees" class="section">
  <div class="tool-card">
    <div class="tool-title">01 — Formulaire des dérivées</div>
    <table class="dtable deriv">
      <thead><tr><th>f(x)</th><th>f′(x)</th><th>Condition</th></tr></thead>
      <tbody>
        <tr><td>c</td><td>0</td><td>c constante</td></tr>
        <tr><td>xⁿ</td><td>n·xⁿ⁻¹</td><td>n ∈ ℤ</td></tr>
        <tr><td>√x</td><td>1 / (2√x)</td><td>x &gt; 0</td></tr>
        <tr><td>1/x</td><td>−1/x²</td><td>x ≠ 0</td></tr>
        <tr><td>eˣ</td><td>eˣ</td><td></td></tr>
        <tr><td>ln(x)</td><td>1/x</td><td>x &gt; 0</td></tr>
        <tr><td>u + v</td><td>u′ + v′</td><td></td></tr>
        <tr><td>u · v</td><td>u′v + uv′</td><td></td></tr>
        <tr><td>u / v</td><td>(u′v − uv′) / v²</td><td>v ≠ 0</td></tr>
        <tr><td>eᵘ</td><td>u′·eᵘ</td><td></td></tr>
        <tr><td>ln(u)</td><td>u′/u</td><td>u &gt; 0</td></tr>
        <tr><td>uⁿ</td><td>n·u′·uⁿ⁻¹</td><td></td></tr>
        <tr><td>√u</td><td>u′ / (2√u)</td><td>u &gt; 0</td></tr>
      </tbody>
    </table>
  </div>
  <div class="tool-card">
    <div class="tool-title">02 — Calcul interactif : f(x) = a·xⁿ + b·xᵐ + c</div>
    <div class="ctrl-row"><span class="ctrl-label">a</span><input type="range" id="da" min="-10" max="10" value="3" oninput="updateDeriv()"><span class="ctrl-val" id="da-v">3</span></div>
    <div class="ctrl-row"><span class="ctrl-label">n (exposant de a)</span><input type="range" id="dn" min="0" max="6" value="3" oninput="updateDeriv()"><span class="ctrl-val" id="dn-v">3</span></div>
    <div class="ctrl-row"><span class="ctrl-label">b</span><input type="range" id="db" min="-10" max="10" value="2" oninput="updateDeriv()"><span class="ctrl-val" id="db-v">2</span></div>
    <div class="ctrl-row"><span class="ctrl-label">m (exposant de b)</span><input type="range" id="dm" min="0" max="6" value="1" oninput="updateDeriv()"><span class="ctrl-val" id="dm-v">1</span></div>
    <div class="ctrl-row"><span class="ctrl-label">c (constante)</span><input type="range" id="dc" min="-10" max="10" value="0" oninput="updateDeriv()"><span class="ctrl-val" id="dc-v">0</span></div>
    <div class="formula-box" id="d-formula">f(x) = 3x³ + 2x</div>
    <div class="formula-box" style="border-left-color:var(--accent2);margin-top:0.5rem;" id="d-result">f′(x) = 9x² + 2</div>
    <div class="tool-title" style="margin-top:1.5rem;">Évaluation en x₀</div>
    <div class="ctrl-row"><span class="ctrl-label">x₀</span><input type="range" id="dx0" min="-10" max="10" value="1" oninput="updateDeriv()"><span class="ctrl-val" id="dx0-v">1</span></div>
    <div class="res-grid">
      <div class="res-card"><div class="rl">f(x₀)</div><div class="rv green" id="d-fx">5</div></div>
      <div class="res-card"><div class="rl">f′(x₀)</div><div class="rv purple" id="d-fpx">11</div></div>
    </div>
  </div>
</div>

<!-- INTEGRALES -->
<div id="sec-integrales" class="section">
  <div class="tool-card">
    <div class="tool-title">01 — Primitives usuelles</div>
    <table class="dtable integ">
      <thead><tr><th>f(x)</th><th>F(x) — primitive</th><th>Condition</th></tr></thead>
      <tbody>
        <tr><td>xⁿ (n≠−1)</td><td>xⁿ⁺¹ / (n+1)</td><td>n ≠ −1</td></tr>
        <tr><td>1/x</td><td>ln|x|</td><td>x ≠ 0</td></tr>
        <tr><td>eˣ</td><td>eˣ</td><td></td></tr>
        <tr><td>eᵃˣ</td><td>eᵃˣ / a</td><td>a ≠ 0</td></tr>
        <tr><td>√x</td><td>(2/3)·x^(3/2)</td><td>x ≥ 0</td></tr>
        <tr><td>1/√x</td><td>2√x</td><td>x &gt; 0</td></tr>
        <tr><td>u′·eᵘ</td><td>eᵘ</td><td></td></tr>
        <tr><td>u′/u</td><td>ln|u|</td><td>u ≠ 0</td></tr>
        <tr><td>u′·uⁿ</td><td>uⁿ⁺¹/(n+1)</td><td>n ≠ −1</td></tr>
        <tr><td>u′/√u</td><td>2√u</td><td>u &gt; 0</td></tr>
      </tbody>
    </table>
  </div>
  <div class="tool-card">
    <div class="tool-title">02 — Intégrale définie ∫ₐᵇ xⁿ dx</div>
    <div class="ctrl-row"><span class="ctrl-label">Exposant n</span><input type="range" id="in" min="-3" max="6" value="2" step="1" oninput="updateInt()"><span class="ctrl-val" id="in-v">2</span></div>
    <div class="ctrl-row"><span class="ctrl-label">Borne a</span><input type="range" id="ia" min="-5" max="5" value="0" step="0.5" oninput="updateInt()"><span class="ctrl-val" id="ia-v">0.0</span></div>
    <div class="ctrl-row"><span class="ctrl-label">Borne b</span><input type="range" id="ib" min="-5" max="5" value="3" step="0.5" oninput="updateInt()"><span class="ctrl-val" id="ib-v">3.0</span></div>
    <div class="err" id="i-err"></div>
    <div class="formula-box" id="i-formula">—</div>
    <div class="res-grid">
      <div class="res-card"><div class="rl">Résultat</div><div class="rv green" id="i-res">9.0000</div><div class="rs" id="i-sub">—</div></div>
      <div class="res-card"><div class="rl">Primitive F(x)</div><div class="rv blue" style="font-size:0.9rem;" id="i-prim">—</div></div>
    </div>
    <div class="chart-wrap" style="height:180px;"><canvas id="iChart" role="img" aria-label="Aire sous la courbe"></canvas></div>
  </div>
</div>

<!-- BIENAYME -->
<div id="sec-bienayme" class="section">
  <div class="tool-card">
    <div class="tool-title">01 — Énoncé de l'inégalité</div>
    <div class="formula-box" style="font-size:0.88rem;line-height:2.2;">
      <b>Pour tout ε &gt; 0 :</b><br>
      P( |X − E(X)| ≥ ε ) ≤ V(X) / ε²
    </div>
    <div style="margin-top:1rem;font-family:var(--mono);font-size:0.74rem;color:var(--muted);line-height:1.9;">
      → Borne supérieure sans connaître la loi de X<br>
      → Plus ε grand → borne plus petite<br>
      → V(X) petite → X concentré autour de E(X)<br>
      → Application : loi des grands nombres (Mₙ → E(X) quand n → ∞)
    </div>
  </div>
  <div class="tool-card">
    <div class="tool-title">02 — Calculateur interactif</div>
    <div class="ctrl-row"><span class="ctrl-label">E(X) — espérance</span><input type="range" id="btmu" min="0" max="20" value="10" step="0.5" oninput="updateBT()"><span class="ctrl-val" id="btmu-v">10.0</span></div>
    <div class="ctrl-row"><span class="ctrl-label">V(X) — variance</span><input type="range" id="btvar" min="0.1" max="20" value="4" step="0.1" oninput="updateBT()"><span class="ctrl-val" id="btvar-v">4.0</span></div>
    <div class="ctrl-row"><span class="ctrl-label">ε (écart)</span><input type="range" id="bteps" min="0.1" max="10" value="2" step="0.1" oninput="updateBT()"><span class="ctrl-val" id="bteps-v">2.0</span></div>
    <div class="formula-box" id="bt-formula">—</div>
    <div class="res-grid">
      <div class="res-card"><div class="rl">Borne sup.</div><div class="rv green" id="bt-res">—</div><div class="rs">V(X) / ε²</div></div>
      <div class="res-card"><div class="rl">Intervalle [μ−ε ; μ+ε]</div><div class="rv blue" style="font-size:0.88rem;" id="bt-interval">—</div></div>
    </div>
    <div class="tool-title" style="margin-top:1.5rem;">03 — Loi des grands nombres : Mₙ</div>
    <div class="ctrl-row"><span class="ctrl-label">n (taille échantillon)</span><input type="range" id="btn" min="1" max="1000" value="50" oninput="updateBTn()"><span class="ctrl-val" id="btn-v">50</span></div>
    <div class="res-grid">
      <div class="res-card"><div class="rl">V(Mₙ) = V(X)/n</div><div class="rv purple" id="bt-vmn">—</div></div>
      <div class="res-card"><div class="rl">P(|Mₙ−μ|≥ε) ≤</div><div class="rv orange" id="bt-bnd">—</div></div>
    </div>
  </div>
</div>

<footer>
  <span>bacmaths · outils interactifs terminale</span>
  <span>B(n;p) · dérivées · intégrales · Bienaymé-Tchebychev</span>
</footer>

<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<script>
function comb(n,k){if(k<0||k>n)return 0;if(k===0||k===n)return 1;k=Math.min(k,n-k);let c=1;for(let i=0;i<k;i++)c=c*(n-i)/(i+1);return c;}
function binom(n,p,k){if(k<0||k>n)return 0;return comb(n,k)*Math.pow(p,k)*Math.pow(1-p,n-k);}
function cumul(n,p,kMax){let s=0;for(let i=0;i<=Math.min(kMax,n);i++)s+=binom(n,p,i);return s;}
function showTab(id,btn){document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));document.getElementById('sec-'+id).classList.add('active');btn.classList.add('active');}

var bChartInst=null;
function updateBin(){
  var n=parseInt(document.getElementById('bn').value);
  var p=parseInt(document.getElementById('bp').value)/100;
  document.getElementById('bn-v').textContent=n;
  document.getElementById('bp-v').textContent=p.toFixed(2);
  document.getElementById('b-esp').textContent=(n*p).toFixed(3);
  document.getElementById('b-var').textContent=(n*p*(1-p)).toFixed(3);
  document.getElementById('b-sigma').textContent=Math.sqrt(n*p*(1-p)).toFixed(3);
  document.getElementById('b-loi').textContent='B('+n+' ; '+p.toFixed(2)+')';
  updateBinCalc();
  var labels=[],data=[],esp=n*p;
  for(var k=0;k<=n;k++){labels.push(k);data.push(parseFloat(binom(n,p,k).toFixed(6)));}
  var colors=data.map(function(_,k){return Math.abs(k-esp)<1?'#6ee7b7':'rgba(110,231,183,0.3)';});
  var ctx=document.getElementById('bChart').getContext('2d');
  if(bChartInst)bChartInst.destroy();
  bChartInst=new Chart(ctx,{type:'bar',data:{labels:labels,datasets:[{data:data,backgroundColor:colors,borderWidth:0,borderRadius:2}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{ticks:{color:'#888',font:{family:'DM Mono',size:10},maxTicksLimit:20},grid:{color:'rgba(255,255,255,0.04)'}},y:{ticks:{color:'#888',font:{family:'DM Mono',size:10}},grid:{color:'rgba(255,255,255,0.04)'}}}}});
}
function updateBinCalc(){
  var n=parseInt(document.getElementById('bn').value);
  var p=parseInt(document.getElementById('bp').value)/100;
  var type=document.getElementById('btype').value;
  var errEl=document.getElementById('b-err');
  errEl.textContent='';
  document.getElementById('brow-k').style.display=(type==='range')?'none':'flex';
  document.getElementById('brow-ab').style.display=(type==='range')?'flex':'none';
  var result,formulaText,detailLines=[];
  if(type==='range'){
    var a=parseInt(document.getElementById('ba').value)||0;
    var b=parseInt(document.getElementById('bb').value)||0;
    if(a>b){errEl.textContent='a doit être ≤ b';return;}
    if(b>n){errEl.textContent='b doit être ≤ n';return;}
    result=0;
    for(var i=a;i<=b;i++){var v=binom(n,p,i);result+=v;detailLines.push('P(X='+i+') = '+v.toFixed(6));}
    formulaText='P('+a+' ≤ X ≤ '+b+') = Σ P(X=k) pour k de '+a+' à '+b;
  } else {
    var k=parseInt(document.getElementById('bk').value)||0;
    if(k>n){errEl.textContent='k doit être ≤ n';return;}
    if(type==='eq'){result=binom(n,p,k);formulaText='P(X='+k+') = C('+n+','+k+') × '+p.toFixed(2)+'^'+k+' × '+((1-p).toFixed(2))+'^'+(n-k);detailLines.push('C('+n+','+k+') = '+Math.round(comb(n,k)));detailLines.push(p.toFixed(2)+'^'+k+' = '+Math.pow(p,k).toFixed(6));detailLines.push(((1-p).toFixed(2))+'^'+(n-k)+' = '+Math.pow(1-p,n-k).toFixed(6));}
    else if(type==='le'){result=cumul(n,p,k);formulaText='P(X ≤ '+k+') = Σ P(X=i) pour i de 0 à '+k;for(var i=0;i<=k;i++)detailLines.push('P(X='+i+') = '+binom(n,p,i).toFixed(6));}
    else if(type==='ge'){result=1-cumul(n,p,k-1);formulaText='P(X ≥ '+k+') = 1 − P(X ≤ '+(k-1)+')';detailLines.push('P(X ≤ '+(k-1)+') = '+cumul(n,p,k-1).toFixed(6));}
    else if(type==='lt'){result=cumul(n,p,k-1);formulaText='P(X < '+k+') = P(X ≤ '+(k-1)+')';for(var i=0;i<=k-1;i++)detailLines.push('P(X='+i+') = '+binom(n,p,i).toFixed(6));}
    else{result=1-cumul(n,p,k);formulaText='P(X > '+k+') = 1 − P(X ≤ '+k+')';detailLines.push('P(X ≤ '+k+') = '+cumul(n,p,k).toFixed(6));}
  }
  document.getElementById('b-formula').textContent=formulaText;
  document.getElementById('b-res').textContent=result.toFixed(6);
  document.getElementById('b-pct').textContent=(result*100).toFixed(2)+'%';
  document.getElementById('b-detail').innerHTML=detailLines.join('<br>');
}

function updateDeriv(){
  var a=parseInt(document.getElementById('da').value);
  var n=parseInt(document.getElementById('dn').value);
  var b=parseInt(document.getElementById('db').value);
  var m=parseInt(document.getElementById('dm').value);
  var c=parseInt(document.getElementById('dc').value);
  var x0=parseInt(document.getElementById('dx0').value);
  document.getElementById('da-v').textContent=a;
  document.getElementById('dn-v').textContent=n;
  document.getElementById('db-v').textContent=b;
  document.getElementById('dm-v').textContent=m;
  document.getElementById('dc-v').textContent=c;
  document.getElementById('dx0-v').textContent=x0;
  function term(coef,exp){if(coef===0)return '';if(exp===0)return (coef>0?'+':'')+coef;if(exp===1)return (coef>0?'+':'')+(coef===1?'':coef===(-1)?'-':coef)+'x';return (coef>0?'+':'')+(coef===1?'':coef===(-1)?'-':coef)+'x^'+exp;}
  var fStr='f(x) = ';
  var raw=term(a,n)+term(b,m)+term(c,0);
  fStr+=raw.replace(/^\+/,'')||'0';
  var an=a*n,nm1=n-1,bm=b*m,mm1=m-1;
  var fpraw=term(an,nm1)+term(bm,mm1);
  var fpStr="f'(x) = "+(fpraw.replace(/^\+/,'')||'0');
  document.getElementById('d-formula').textContent=fStr;
  document.getElementById('d-result').textContent=fpStr;
  var fx=a*Math.pow(x0,n)+b*Math.pow(x0,m)+c;
  var fpx=(n===0?0:a*n*Math.pow(x0,n-1))+(m===0?0:b*m*Math.pow(x0,m-1));
  document.getElementById('d-fx').textContent=fx.toFixed(3);
  document.getElementById('d-fpx').textContent=fpx.toFixed(3);
}

var iChartInst=null;
function updateInt(){
  var n=parseInt(document.getElementById('in').value);
  var a=parseFloat(document.getElementById('ia').value);
  var b=parseFloat(document.getElementById('ib').value);
  document.getElementById('in-v').textContent=n;
  document.getElementById('ia-v').textContent=a.toFixed(1);
  document.getElementById('ib-v').textContent=b.toFixed(1);
  var errEl=document.getElementById('i-err');
  errEl.textContent='';
  if(n===-1&&(a<=0||b<=0)){errEl.textContent='Pour n=−1, bornes doivent être > 0';return;}
  var result,primStr,formulaStr;
  if(n===-1){result=Math.log(Math.abs(b))-Math.log(Math.abs(a));primStr='ln|x|';formulaStr='∫ xˉ¹ dx = [ln|x|] de '+a.toFixed(1)+' à '+b.toFixed(1);}
  else{result=(Math.pow(b,n+1)-Math.pow(a,n+1))/(n+1);var p=n+1;primStr='x^'+p+' / '+p;formulaStr='∫ x^'+n+' dx = [x^'+p+'/'+p+'] de '+a.toFixed(1)+' à '+b.toFixed(1)+'  =  '+result.toFixed(4);}
  document.getElementById('i-formula').textContent=formulaStr;
  document.getElementById('i-res').textContent=isFinite(result)?result.toFixed(4):'∞';
  document.getElementById('i-sub').textContent='de '+a.toFixed(1)+' à '+b.toFixed(1);
  document.getElementById('i-prim').textContent='F(x) = '+primStr;
  var lo=Math.min(a,b)-1,hi=Math.max(a,b)+1,steps=80,step=(hi-lo)/steps;
  var labels=[],data=[],bgColors=[];
  for(var i=0;i<=steps;i++){var x=lo+i*step;labels.push(x.toFixed(2));var y=(n===-1)?(x===0?NaN:1/x):Math.pow(x,n);data.push(isNaN(y)||!isFinite(y)?null:parseFloat(y.toFixed(4)));bgColors.push((x>=Math.min(a,b)&&x<=Math.max(a,b))?'rgba(110,231,183,0.35)':'rgba(110,231,183,0.05)');}
  var ctx=document.getElementById('iChart').getContext('2d');
  if(iChartInst)iChartInst.destroy();
  iChartInst=new Chart(ctx,{type:'line',data:{labels:labels,datasets:[{data:data,borderColor:'#6ee7b7',borderWidth:1.5,pointRadius:0,fill:true,backgroundColor:bgColors,tension:0.3,spanGaps:false}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{ticks:{color:'#888',font:{family:'DM Mono',size:9},maxTicksLimit:8},grid:{color:'rgba(255,255,255,0.04)'}},y:{ticks:{color:'#888',font:{family:'DM Mono',size:9}},grid:{color:'rgba(255,255,255,0.04)'}}}}});
}

function updateBT(){
  var mu=parseFloat(document.getElementById('btmu').value);
  var variance=parseFloat(document.getElementById('btvar').value);
  var eps=parseFloat(document.getElementById('bteps').value);
  document.getElementById('btmu-v').textContent=mu.toFixed(1);
  document.getElementById('btvar-v').textContent=variance.toFixed(1);
  document.getElementById('bteps-v').textContent=eps.toFixed(1);
  var bound=variance/(eps*eps);
  var clamped=Math.min(bound,1);
  document.getElementById('bt-formula').textContent='P( |X − '+mu.toFixed(1)+'| ≥ '+eps.toFixed(1)+' ) ≤ '+variance.toFixed(1)+' / '+eps.toFixed(1)+'² = '+bound.toFixed(4);
  document.getElementById('bt-res').textContent=clamped.toFixed(4)+(bound>1?' (≥1, trivial)':'');
  document.getElementById('bt-interval').textContent='[ '+(mu-eps).toFixed(2)+' ; '+(mu+eps).toFixed(2)+' ]';
  updateBTn();
}
function updateBTn(){
  var variance=parseFloat(document.getElementById('btvar').value);
  var eps=parseFloat(document.getElementById('bteps').value);
  var n=parseInt(document.getElementById('btn').value);
  document.getElementById('btn-v').textContent=n;
  document.getElementById('bt-vmn').textContent=(variance/n).toFixed(5);
  document.getElementById('bt-bnd').textContent=Math.min(1,variance/(n*eps*eps)).toFixed(5);
}

updateBin();
updateDeriv();
updateInt();
updateBT();
</script>
</body>
</html>
