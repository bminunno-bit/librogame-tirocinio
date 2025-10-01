# librogame-tirocinio
<!doctype html>
<html lang="it">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Emozioni in Tirocinio — Librogame Interattivo</title>
<style>
  :root{--bg:#f7f7fb;--card:#fff;--muted:#666;--accent:#6b8cff;}
  body{font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial; background:linear-gradient(180deg,#eef2ff, #f7f7fb); margin:0;padding:24px; color:#222;}
  .wrap{max-width:900px;margin:0 auto;background:var(--card);border-radius:12px;padding:28px;box-shadow:0 8px 30px rgba(40,40,90,0.08);}
  h1{margin:0 0 6px;font-size:22px;}
  p.lead{margin:4px 0 18px;color:var(--muted);}
  #text{white-space:pre-wrap;font-size:16px;line-height:1.5;margin-bottom:18px;}
  .choices{display:flex;flex-direction:column;gap:10px;margin-bottom:16px;}
  button.choice{background:#fff;border:2px solid #e6e9ff;padding:12px 14px;border-radius:10px;text-align:left;cursor:pointer;font-size:15px;transition:transform .12s ease, box-shadow .12s;}
  button.choice:hover{transform:translateY(-3px);box-shadow:0 8px 18px rgba(80,90,170,0.06);}
  .meta{display:flex;gap:12px;align-items:center;flex-wrap:wrap;margin-bottom:12px;}
  .btn{background:transparent;border:none;color:var(--accent);cursor:pointer;font-weight:600;padding:6px 8px;border-radius:8px;}
  .small{font-size:13px;color:var(--muted);}
  .history{background:#fbfcff;border:1px dashed #e6e9ff;padding:10px;border-radius:8px;font-size:14px;max-height:160px;overflow:auto;}
  footer{margin-top:18px;color:var(--muted);font-size:13px;}
  .center{display:flex;gap:8px;align-items:center;}
  .topbar{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;}
  .restart{background:#fff;border:1px solid #ffdede;padding:8px 10px;border-radius:9px;color:#c04b4b;font-weight:600;}
  @media (min-width:720px){ .choices{flex-direction:column;} }
</style>
</head>
<body>
<div class="wrap" role="application" aria-label="Librogame Emozioni in Tirocinio">
  <div class="topbar">
    <div>
      <h1>Emozioni in Tirocinio</h1>
      <div class="small">Il Librogame Universitario — Interattivo</div>
    </div>
    <div class="center">
      <button id="restart" class="restart" title="Ricominicia da capo">🔄 Reinizia</button>
    </div>
  </div>
 
  <p class="lead">Segui la storia e scegli le opzioni per scoprire diversi finali. Non esiste percorso “giusto”.</p>
 
  <div id="text" aria-live="polite"></div>
 
  <div class="choices" id="choices" role="list"></div>
 
  <div class="meta">
    <div class="small">Nodo: <span id="nodeId"></span></div>
    <div class="small">Passi: <span id="steps">0</span></div>
    <div style="flex:1"></div>
    <button id="undo" class="btn small">↩️ Annulla ultima</button>
    <button id="toggleHistory" class="btn small">🕘 Mostra cronologia</button>
  </div>
 
  <div id="historyPanel" class="history" hidden></div>
 
  <footer>
    Puoi salvare questa pagina (File → Salva con nome) per riaprirla offline. Creato automaticamente dal tuo assistente.
  </footer>
</div>
 
<script>
// Dati della storia
const NODES = {
  "start": {
    "text": "Sei al quarto anno di Scienze della Formazione Primaria. Hai appena ricevuto il calendario del tirocinio, le consegne del diario e quell’email piena di sigle incomprensibili. Ti svegli presto, emozionatissimo. Zaino pronto: quaderno, penna, badge… e un pacco di biscotti infilato di nascosto per sopravvivere alla ricreazione. Arrivi a scuola: la tutor ti accoglie con un sorriso rassicurante. Cosa fai?",
    "choices": [
      {"text":"Ti butti subito nell’azione e proponi di aiutare con l’appello. ","to":"2A"},
      {"text":"Preferisci osservare in silenzio, sperando di non sbagliare. ","to":"2B"}
    ]
  },
  "2A": {
    "text":"La tutor ti coinvolge subito. I bambini ti guardano incuriositi. Durante la ricreazione, uno ti prende per mano: “Maestra, giochi con me?”",
    "choices":[
      {"text":"Accetti con entusiasmo. ","to":"3A"},
      {"text":"Ti senti sopraffatto: e se non so giocare bene? ","to":"3B"}
    ]
  },
  "2B": {
    "text":"Osservi per ore. Prendi appunti. La tutor si gira verso di te: “Allora, hai domande?”",
    "choices":[
      {"text":"Chiedi chiarimenti sulle consegne del diario. ","to":"3C"},
      {"text":"Proponi di progettare un’attività per domani. ","to":"3A"}
    ]
  },
  "3A": {
    "text":"Hai deciso di progettare un’attività sull’autunno: foglie secche, colori caldi, poesia. La tutor: “Bene, ma ricorda: deve avere obiettivi didattici precisi.”",
    "choices":[
      {"text":"Ti blocchi. ","to":"4A"},
      {"text":"Ti confronti con i compagni di corso. ","to":"4B"}
    ]
  },
  "3B": {
    "text":"Hai mille dubbi e la tutor ti chiede di presentare la tua attività davanti al team docenti. Il cuore ti batte forte.",
    "choices":[
      {"text":"Rifiuti: “Non mi sento pronto.” ","to":"4A"},
      {"text":"Accetti con coraggio. ","to":"4D"}
    ]
  },
  "3C": {
    "text":"Il diario di bordo ti tormenta: dopo ore la tutor commenta: “Manca il collegamento con Vygotskij.”",
    "choices":[
      {"text":"Ti arrabbi. ","to":"4C"},
      {"text":"Cerchi un esempio concreto da inserire. ","to":"4B"}
    ]
  },
  "4A": {
    "text":"Ti svegli alle 3 di notte pensando alla progettazione. Hai vissuto il tirocinio con ansia, ma almeno hai imparato a darle un nome.",
    "choices":[
      {"text":"Eviti di parlarne con la tutor. ","to":"end_anxiety"},
      {"text":"Affronti la paura e chiedi supporto. ","to":"4D"}
    ]
  },
  "4B": {
    "text":"Hai superato gli ostacoli. I bambini ti abbracciano. La tutor ti dice: “Brava, hai fatto un ottimo lavoro.”",
    "choices":[
      {"text":"Scrivi una riflessione finale piena di entusiasmo. ","to":"end_joy"},
      {"text":"Hai ancora dubbi sulla valutazione finale. ","to":"4D"}
    ]
  },
  "4C": {
    "text":"Ti senti frustrato: schede, appunti, diario… ma un bambino ti dice: “Mi piace quando ci sei tu.”",
    "choices":[
      {"text":"Rifletti sul senso profondo del tuo ruolo. ","to":"4B"},
      {"text":"Ignori il commento: sei troppo stanco. ","to":"end_anger"}
    ]
  },
  "4D": {
    "text":"È il giorno del colloquio triangolare: tutor, docente universitario e tu. Domanda: “Cosa hai imparato?”",
    "choices":[
      {"text":"Racconti delle emozioni vissute e delle scelte fatte. ","to":"end_fear_success"},
      {"text":"Ti blocchi. ","to":"end_fear_block"}
    ]
  },
  // Finali
  "end_anxiety": {"text":"Fine: Hai vissuto il tirocinio con ansia, ma almeno hai imparato a darle un nome.","choices":[]},
  "end_joy": {"text":"Fine: Hai vissuto il tirocinio con gioia e consapevolezza.","choices":[]},
  "end_anger": {"text":"Fine: Hai vissuto il tirocinio con rabbia, ma hai scoperto cosa ti manda fuori dai gangheri.","choices":[]},
  "end_fear_success": {"text":"Fine: Hai affrontato la paura e ne sei uscito più forte.","choices":[]},
  "end_fear_block": {"text":"Fine: Hai vissuto il tirocinio con paura, ma hai scoperto che ogni emozione fa parte del viaggio.","choices":[]}
};
 
let state = { node: 'start', steps: 0, history: [] };
 
const textEl = document.getElementById('text');
const choicesEl = document.getElementById('choices');
const nodeIdEl = document.getElementById('nodeId');
const stepsEl = document.getElementById('steps');
const historyPanel = document.getElementById('historyPanel');
 
function render() {
  const node = NODES[state.node];
  textEl.textContent = node.text;
  nodeIdEl.textContent = state.node;
  stepsEl.textContent = state.steps;
  choicesEl.innerHTML = '';
  if (!node.choices || node.choices.length === 0) {
    const b = document.createElement('button');
    b.className = 'choice';
    b.textContent = '🔚 Fine — Torna all\'inizio';
    b.onclick = () => goTo('start', true);
    choicesEl.appendChild(b);
    return;
  }
  node.choices.forEach((c) => {
    const btn = document.createElement('button');
    btn.className = 'choice';
    btn.textContent = c.text;
    btn.setAttribute('role','listitem');
    btn.onclick = () => {
      state.history.push({from: state.node, choice: c.text, to: c.to});
      goTo(c.to);
    };
    choicesEl.appendChild(btn);
  });
  updateHistoryPanel();
}
 
function goTo(nodeId, reset=false) {
  if (reset) {
    state = {node:'start', steps:0, history:[]};
    render();
    return;
  }
  state.node = nodeId;
  state.steps = state.steps + 1;
  render();
  if ((NODES[state.node].choices||[]).length === 0) {
    flash('Hai raggiunto un finale.');
  }
}
 
function updateHistoryPanel() {
  if (state.history.length === 0) {
    historyPanel.textContent = '(nessuna scelta ancora fatta)';
    return;
  }
  historyPanel.innerHTML = state.history.map((h,i)=>`<div><strong>${i+1}.</strong> Nodo <em>${h.from}</em> → <em>${h.to}</em> — "<span>${escapeHtml(h.choice)}</span>"</div>`).join('');
}
 
function escapeHtml(s){ return s.replaceAll('&','&amp;').replaceAll('<','&lt;').replaceAll('>','&gt;'); }
 
document.getElementById('restart').onclick = ()=> goTo('start', true);
document.getElementById('undo').onclick = ()=> {
  if (state.history.length === 0) return flash('Nessuna mossa da annullare.');
  const last = state.history.pop();
  state.node = last.from;
  state.steps = Math.max(0, state.steps-1);
  render();
};
document.getElementById('toggleHistory').onclick = ()=> {
  historyPanel.hidden = !historyPanel.hidden;
};
function flash(msg){
  const el = document.createElement('div');
  el.textContent = msg;
  el.style.position='fixed';el.style.right='18px';el.style.bottom='18px';el.style.background='#111';el.style.color='#fff';el.style.padding='10px 14px';el.style.borderRadius='10px';el.style.opacity='0.96';
  document.body.appendChild(el);
  setTimeout(()=>el.remove(),1800);
}
 
render();
</script>
</body>
</html>
