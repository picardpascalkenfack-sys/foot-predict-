<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Stats & Pronos — V3 Pro</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: #0b1120;
      color: #f8fafc;
      margin: 0;
      padding: 16px;
    }
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
      border-bottom: 1px solid #1e293b;
      padding-bottom: 12px;
    }
    h1 { font-size: 18px; margin: 0; color: #38bdf8; }
    select {
      background: #1e293b;
      color: #fff;
      border: 1px solid #334155;
      padding: 8px;
      border-radius: 6px;
      font-size: 13px;
    }
    .card {
      background: #1e293b;
      border-radius: 10px;
      padding: 14px;
      margin-bottom: 12px;
      border: 1px solid #334155;
    }
    .ligue { font-size: 11px; color: #94a3b8; text-transform: uppercase; letter-spacing: 0.5px; }
    .equipes { font-size: 16px; font-weight: bold; margin: 6px 0 10px 0; }
    .stats-grid {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr;
      gap: 8px;
      background: #0f172a;
      padding: 10px;
      border-radius: 8px;
      text-align: center;
      font-size: 13px;
    }
    .label { font-size: 10px; color: #64748b; display: block; margin-bottom: 4px; }
    .prono-box {
      background: #16a34a;
      color: #fff;
      font-weight: bold;
      padding: 4px 8px;
      border-radius: 4px;
      display: inline-block;
    }
    .score-box { font-weight: bold; color: #38bdf8; }
  </style>
</head>
<body>

  <header>
    <h1>⚽ FootStats AI</h1>
    <select id="filtre-ligue" onchange="afficherMatchs()">
      <option value="TOUTES">Toutes les ligues</option>
      <option value="UCL">Ligue des Champions</option>
      <option value="PL">Premier League</option>
      <option value="LIGA">La Liga</option>
    </select>
  </header>

  <div id="conteneur-matchs"></div>

  <script>
    // Base de données (moyenne de buts marqués et encaissés par match)
    const matchs = [
      { ligue: "UCL", dom: "Real Madrid", ext: "Benfica", butsMarquesDom: 2.3, butsEncaissesDom: 0.9, butsMarquesExt: 1.5, butsEncaissesExt: 1.3 },
      { ligue: "PL", dom: "Arsenal", ext: "Chelsea", butsMarquesDom: 2.1, butsEncaissesDom: 0.8, butsMarquesExt: 1.7, butsEncaissesExt: 1.2 },
      { ligue: "LIGA", dom: "FC Barcelone", ext: "Atletico Madrid", butsMarquesDom: 2.4, butsEncaissesDom: 1.0, butsMarquesExt: 1.6, butsEncaissesExt: 0.9 }
    ];

    function calculerPrediction(m) {
      // Calcul des buts attendus (Expected Goals simplifiés)
      const butsAttendusDom = ((m.butsMarquesDom + m.butsEncaissesExt) / 2) * 1.1; // +10% avantage terrain
      const butsAttendusExt = (m.butsMarquesExt + m.butsEncaissesDom) / 2;

      const scoreDom = Math.round(butsAttendusDom);
      const scoreExt = Math.round(butsAttendusExt);

      // Calcul des probabilités 1 / X / 2
      const diff = butsAttendusDom - butsAttendusExt;
      let p1 = Math.min(80, Math.max(15, Math.round(45 + diff * 22)));
      let p2 = Math.min(75, Math.max(10, Math.round(30 - diff * 20)));
      let pX = 100 - (p1 + p2);
      if (pX < 10) { pX = 12; p1 -= 2; }

      // Déterminer le signe recommandé
      let conseil = "X";
      if (p1 > p2 && p1 > pX) conseil = "1";
      else if (p2 > p1 && p2 > pX) conseil = "2";

      return { p1, pX, p2, score: `${scoreDom} - ${scoreExt}`, conseil };
    }

    function afficherMatchs() {
      const filtre = document.getElementById("filtre-ligue").value;
      const conteneur = document.getElementById("conteneur-matchs");
      conteneur.innerHTML = "";

      matchs
        .filter(m => filtre === "TOUTES" || m.ligue === filtre)
        .forEach(m => {
          const pred = calculerPrediction(m);
          conteneur.innerHTML += `
            <div class="card">
              <div class="ligue">${m.ligue}</div>
              <div class="equipes">${m.dom} vs ${m.ext}</div>
              <div class="stats-grid">
                <div>
                  <span class="label">PROBAS (1 / X / 2)</span>
                  ${pred.p1}% / ${pred.pX}% / ${pred.p2}%
                </div>
                <div>
                  <span class="label">PRONO</span>
                  <span class="prono-box">${pred.conseil}</span>
                </div>
                <div>
                  <span class="label">SCORE</span>
                  <span class="score-box">${pred.score}</span>
                </div>
              </div>
            </div>
          `;
        });
    }

    afficherMatchs();
  </script>
</body>
</html>
