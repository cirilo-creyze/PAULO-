[styles.xml](https://github.com/user-attachments/files/23943276/styles.xml)
[MainActivity.java](https://github.com/user-attachments/files/23943272/MainActivity.java)
[AndroidManifest.xml](https://github.com/user-attachments/files/23943265/AndroidManifest.xml)
[activity_main.xml](https://github.com/user-attachments/files/23943263/activity_main.xml)
[HaliSensi (1).html](https://github.com/user-attachments/files/23943245/HaliSensi.1.html)
[README.md.txt](https://github.com/user-attachments/files/23943240/README.md.txt)
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>New HaliSensi — Gerador de Sensibilidade Free Fire</title>
  <style>
    :root{
      --bg:#0b0710;
      --card:#0f0b16;
      --accent:#8b5cf6; /* purple */
      --accent-2:#6d28d9;
      --muted:#9aa0a6;
      color-scheme: dark;
      font-family: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;min-height:100vh;background:linear-gradient(180deg,#050309 0%, #0b0710 60%);color:#e6eef8}
    header{padding:28px 20px;text-align:center}
    h1{margin:0;font-size:28px;color:var(--accent)}
    .container{max-width:960px;margin:20px auto;padding:20px}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:14px;padding:18px;border:1px solid rgba(139,92,246,0.15);}
    .row{display:flex;gap:12px;align-items:center}
    .controls{display:flex;gap:12px;flex-wrap:wrap;margin-top:16px}
    input[type=text]{flex:1;padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:inherit}
    button{background:linear-gradient(90deg,var(--accent),var(--accent-2));border:none;color:white;padding:12px 16px;border-radius:10px;cursor:pointer;font-weight:600}
    .muted{color:var(--muted)}
    .two-col{display:grid;grid-template-columns:1fr 380px;gap:18px}
    @media(max-width:880px){.two-col{grid-template-columns:1fr}}
    .panel{border-radius:12px;padding:14px;background:rgba(255,255,255,0.02);border:1px solid rgba(255,255,255,0.02)}
    .ai-list{display:flex;flex-direction:column;gap:10px}
    .ai-item{display:flex;justify-content:space-between;align-items:center;padding:10px;border-radius:8px;background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);border:1px dashed rgba(255,255,255,0.02)}
    .progress{height:10px;background:rgba(255,255,255,0.04);border-radius:10px;overflow:hidden}
    .progress > i{display:block;height:100%;background:linear-gradient(90deg,var(--accent),var(--accent-2));width:0%}
    .sensi-row{display:flex;justify-content:space-between;align-items:center;padding:10px;border-radius:8px;background:rgba(0,0,0,0.18);margin-bottom:8px}
    .actions{display:flex;gap:8px;margin-top:12px}
    .btn-ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--accent);padding:10px 12px;border-radius:8px}
    footer{text-align:center;margin-top:20px;color:var(--muted)}
    .big-sensi{font-size:22px;font-weight:700;color:#fff}
  </style>
</head>
<body>
  <header>
    <h1>NEW HALISENSI</h1>
    <div class="panel" style="margin-top:14px"><div class="muted">Etapa 2 — Gerar Sensibilidade</div><div class="controls"><input id="modelInput" type="text" placeholder="Ex: Galaxy A15 4G" /><button id="startBtn">GERAR SENSI</button></div></div>
<p class="muted">Gerador de sensibilidade perfeito para Free Fire — 5 IAs de reconhecimento de smartphone</p>
  </header>

  <main class="container">
    <div class="card two-col">
      <div>
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div>
            <div class="muted">Tela inicial</div>
            <h2 style="margin:6px 0 0 0;color:white">Escolha como encontrar a sensibilidade</h2>
          </div>
          <div style="text-align:right">
            <div class="muted">Tema</div>
            <div style="font-weight:700;color:var(--accent)">Roxo • Preto</div>
          </div>
        </div>

        <div class="panel" style="margin-top:14px">
          <div class="muted" style="margin-bottom:6px">Etapa 1 — Pesquisar smartphone</div>

          

          <p class="muted" style="margin-top:8px">OBS: Free Fire tem 200 sensi — o gerador ajusta as sensi dentro dessa escala.</p>

          <div style="margin-top:12px;display:flex;gap:8px;flex-wrap:wrap">
            <button class="btn-ghost" id="copyBtn">📋 Copiar</button>
            <button class="btn-ghost" id="downloadBtn">💾 Baixar .txt</button>
            <button class="btn-ghost" id="resetBtn">🔁 Gerar nova sensi</button>
          </div>
        </div>

        <div style="margin-top:14px" class="panel">
          <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
            <div><strong>Sensi para:</strong> <span id="deviceName" style="color:var(--accent)">—</span></div>
            <div class="muted">Status: <span id="status">Aguardando</span></div>
          </div>

          <div id="sensiResults">
            <!-- Results populated by JS -->
          </div>
        </div>
      </div>

      <aside>
        <div class="panel">
          <h3 style="margin-top:0">5 IAs de Reconhecimento</h3>
          <p class="muted">Cada IA analisa características do smartphone (modelo, tamanho da tela, dpi) e sugere uma sensibilidade. O tempo mostra quanto cada IA demorou para "descobrir" o melhor sensi.</p>

          <div class="ai-list" id="aiList">
            <!-- AI items by JS -->
          </div>

          <div style="margin-top:12px;border-top:1px solid rgba(255,255,255,0.03);padding-top:12px">
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div class="muted">Sensi Geral</div>
              <div class="big-sensi" id="sensiGeneral">—</div>
            </div>
            <div class="muted" style="font-size:13px;margin-top:6px">Red Dot • 2X • 4X • AWM • Botão de Atirar</div>

            <div style="margin-top:10px">
              <div class="sensi-row"><div>Red Dot</div><div id="redDot">—</div></div>
              <div class="sensi-row"><div>2X</div><div id="twoX">—</div></div>
              <div class="sensi-row"><div>4X</div><div id="fourX">—</div></div>
              <div class="sensi-row"><div>AWM</div><div id="awm">—</div></div>
              <div class="sensi-row"><div>Botão de Atirar</div><div id="shootBtn">—</div></div>
            </div>
          </div>
        </div>
      </aside>
    </div>

    <footer>
      <small>Siga no Instagram: <strong>@new_halisensi</strong> • Imagens fornecidas como referência</small>
    </footer>
  </main>

  <script>
    // Simulated 5 AIs
    const AIs = [
      {id:'visionAI', name:'VisionAI'},
      {id:'specsAI', name:'SpecsAI'},
      {id:'sensorAI', name:'SensorAI'},
      {id:'modelAI', name:'ModelAI'},
      {id:'heuristicAI', name:'HeuristicAI'}
    ];

    const aiListEl = document.getElementById('aiList');
    const sensiResults = document.getElementById('sensiResults');
    const deviceNameEl = document.getElementById('deviceName');
    const statusEl = document.getElementById('status');
    const sensiGeneralEl = document.getElementById('sensiGeneral');
    const redDotEl = document.getElementById('redDot');
    const twoXEl = document.getElementById('twoX');
    const fourXEl = document.getElementById('fourX');
    const awmEl = document.getElementById('awm');
    const shootBtnEl = document.getElementById('shootBtn');

    const modelInput = document.getElementById('modelInput');
    const startBtn = document.getElementById('startBtn');
    const copyBtn = document.getElementById('copyBtn');
    const downloadBtn = document.getElementById('downloadBtn');
    const resetBtn = document.getElementById('resetBtn');

    let lastResult = null;

    function createAIElements(){
      aiListEl.innerHTML='';
      AIs.forEach(ai=>{
        const div = document.createElement('div');
        div.className='ai-item';
        div.id = ai.id;
        div.innerHTML = `<div style='font-weight:700'>${ai.name}</div><div style='text-align:right'><div class='muted' style='font-size:12px'>Tempo: <span class='ai-time'>—</span></div><div class='progress' style='margin-top:6px'><i style='width:0%'></i></div></div>`;
        aiListEl.appendChild(div);
      });
    }

    function simulateAI(model){
      // base seed from model string length + some char codes
      let seed = 0;
      for(let i=0;i<model.length;i++){seed += model.charCodeAt(i)}
      const results = [];
      AIs.forEach((ai, index)=>{
        // each AI takes between 1 and 5 seconds
        const time = 1000 + Math.abs((seed*13 + index*97) % 4000);
        // produce variations around a baseline derived from seed
        const baseline = Math.max(30, Math.min(180, (seed % 200) + (index*3) - (model.length%10)));
        const noise = ((seed>>index) % 9) - 4; // -4..4
        // suggestions for different scopes
        const suggestion = Math.round(baseline + noise + (index%2===0?5:-3));
        results.push({ai:ai.id,name:ai.name,time,suggestion});
      });
      return results;
    }

    function clamp(v){ return Math.max(0, Math.min(200, Math.round(v))); }

    function showProgress(aiResult){
      const el = document.getElementById(aiResult.ai);
      if(!el) return;
      el.querySelector('.ai-time').textContent = Math.round(aiResult.time/1000) + 's';
      const bar = el.querySelector('.progress > i');
      bar.style.width = '0%';
      const steps = 40;
      let step=0;
      const interval = aiResult.time/steps;
      const t = setInterval(()=>{
        step++;
        bar.style.width = Math.min(100, (step/steps*100)) + '%';
        if(step>=steps){ clearInterval(t); }
      }, interval);
    }

    function aggregateResults(aiResults, model){
      // Combine suggestions and produce values for different scopes
      const suggestions = aiResults.map(r=>r.suggestion);
      const avg = suggestions.reduce((a,b)=>a+b,0)/suggestions.length;
      // produce specific scopes by offsets
      const redDot = clamp(avg +  (model.length%5) - 4);
      const twoX = clamp(avg +  (model.length%7) - 2);
      const fourX = clamp(avg +  (model.length%11) + 6);
      const awm = clamp(Math.round(avg*0.08 + 15)); // smaller number typical for AWM in some players
      const shootBtnPerc = `${Math.max(10, (model.length*3)%70)}% | ${Math.max(20, ((model.length*5)%80))}%`;
      return {general:clamp(avg), redDot, twoX, fourX, awm, shootBtnPerc};
    }

    function renderSensi(res){
      sensiGeneralEl.textContent = res.general;
      redDotEl.textContent = res.redDot;
      twoXEl.textContent = res.twoX;
      fourXEl.textContent = res.fourX;
      awmEl.textContent = res.awm;
      shootBtnEl.textContent = res.shootBtnPerc;
    }

    createAIElements();

    startBtn.addEventListener('click', ()=>{
      const model = modelInput.value.trim() || 'Smartphone Desconhecido';
      deviceNameEl.textContent = model;
      statusEl.textContent = 'IAs analisando...';
      // Reset display
      sensiGeneralEl.textContent = '—';
      redDotEl.textContent = '—'; twoXEl.textContent='—'; fourXEl.textContent='—'; awmEl.textContent='—'; shootBtnEl.textContent='—';

      const aiResults = simulateAI(model);
      // show each AI progress
      aiResults.forEach(r=>{
        showProgress(r);
      });

      // Wait for the slowest AI
      const maxTime = Math.max(...aiResults.map(r=>r.time));
      setTimeout(()=>{
        // actually fill final suggestions (simulate slight randomness)
        const final = aiResults.map(r=>({...r, suggestion: r.suggestion + (Math.round(Math.random()*6)-3)}));
        const aggregated = aggregateResults(final, model);
        renderSensi(aggregated);
        statusEl.textContent = 'Pronto';
        lastResult = {device:model, timestamp:new Date().toISOString(), aggregated, byAI:final};
      }, maxTime + 400); // small buffer
    });

    copyBtn.addEventListener('click', ()=>{
      if(!lastResult){ alert('Nenhum resultado para copiar. Gere uma sensibilidade primeiro.'); return; }
      const t = `Device: ${lastResult.device}\nSensi Geral: ${lastResult.aggregated.general}\nRed Dot: ${lastResult.aggregated.redDot}\n2X: ${lastResult.aggregated.twoX}\n4X: ${lastResult.aggregated.fourX}\nAWM: ${lastResult.aggregated.awm}\nBotão de Atirar: ${lastResult.aggregated.shootBtnPerc}`;
      navigator.clipboard.writeText(t).then(()=>{alert('Copiado para a área de transferência!')}, ()=>{alert('Erro ao copiar.')});
    });

    downloadBtn.addEventListener('click', ()=>{
      if(!lastResult){ alert('Nenhum resultado para baixar. Gere uma sensibilidade primeiro.'); return; }
      const content = JSON.stringify(lastResult, null, 2);
      const blob = new Blob([content], {type:'text/plain'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = `${lastResult.device.replace(/\s+/g,'_')}_halisensi.txt`;
      document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
    });

    resetBtn.addEventListener('click', ()=>{
      modelInput.value=''; deviceNameEl.textContent='—'; statusEl.textContent='Aguardando'; lastResult=null;
      sensiGeneralEl.textContent='—'; redDotEl.textContent='—'; twoXEl.textContent='—'; fourXEl.textContent='—'; awmEl.textContent='—'; shootBtnEl.textContent='—';
      createAIElements();
    });

    // Optional: enter to start
    modelInput.addEventListener('keydown', (e)=>{ if(e.key==='Enter') startBtn.click(); });
  </script>
</body>
</html>
