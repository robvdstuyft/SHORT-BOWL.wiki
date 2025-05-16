Welcome to the SHORT-BOWL wiki!
<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Speelschema Generator</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .spelerslijst { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 20px; }
    .speler { width: 150px; }
    table { border-collapse: collapse; width: 100%; margin-top: 20px; }
    th, td { border: 1px solid #ccc; padding: 8px; text-align: left; }
    th { background-color: #f2f2f2; }
    .button { padding: 10px 20px; margin-top: 10px; cursor: pointer; }
  </style>
</head>
<body>
  <h1>Speelschema Generator (3 rondes, 4 matten)</h1>
  <p>Selecteer de aanwezige spelers:</p>
  <div class="spelerslijst" id="spelerslijst"></div>
  <button class="button" onclick="genereerSchema()">Genereer speelschema</button>
  <a id="download" class="button" style="display:none;" download="speelschema.csv">Download Excel (CSV)</a>
  <div id="output"></div>

  <script>
    const maxSpelers = 24;
    const spelers = Array.from({ length: maxSpelers }, (_, i) => `Speler ${i + 1}`);

    const lijstContainer = document.getElementById('spelerslijst');
    spelers.forEach((naam) => {
      const label = document.createElement('label');
      label.classList.add('speler');
      label.innerHTML = `<input type="checkbox" value="${naam}" checked> ${naam}`;
      lijstContainer.appendChild(label);
    });

    function shuffle(array) {
      for (let i = array.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [array[i], array[j]] = [array[j], array[i]];
      }
    }

    function verdeelTeams(spelers, mattenAantal) {
      const teamsPerRonde = [];
      for (let ronde = 1; ronde <= 3; ronde++) {
        shuffle(spelers);
        const rondeData = [];
        let index = 0;
        const spelersPerMat = Math.floor(spelers.length / (mattenAantal * 2));

        for (let mat = 1; mat <= mattenAantal; mat++) {
          const team1 = spelers.slice(index, index + spelersPerMat);
          index += spelersPerMat;
          const team2 = spelers.slice(index, index + spelersPerMat);
          index += spelersPerMat;

          if (team1.length >= 2 && team1.length <= 4 && team2.length >= 2 && team2.length <= 4) {
            rondeData.push({ ronde, mat, team1, team2 });
          }
        }
        teamsPerRonde.push(rondeData);
      }
      return teamsPerRonde;
    }

    function genereerSchema() {
      const checkboxes = document.querySelectorAll('#spelerslijst input[type=checkbox]:checked');
      const geselecteerdeSpelers = Array.from(checkboxes).map(cb => cb.value);
      const matten = 4;

      if (geselecteerdeSpelers.length < matten * 4) {
        document.getElementById('output').innerHTML = '<p style="color:red;">Niet genoeg spelers voor 4 matten (minimaal 16).</p>';
        return;
      }

      const schema = verdeelTeams(geselecteerdeSpelers, matten);
      let html = '';
      let csv = 'Ronde,Mat,Team 1,Team 2\n';

      schema.forEach((ronde, idx) => {
        html += `<h2>Ronde ${idx + 1}</h2>`;
        html += '<table><tr><th>Mat</th><th>Team 1</th><th>Team 2</th></tr>';
        ronde.forEach(wedstrijd => {
          html += `<tr><td>Mat ${wedstrijd.mat}</td><td>${wedstrijd.team1.join(', ')}</td><td>${wedstrijd.team2.join(', ')}</td></tr>`;
          csv += `${idx + 1},Mat ${wedstrijd.mat},"${wedstrijd.team1.join(' - ')}","${wedstrijd.team2.join(' - ')}"\n`;
        });
        html += '</table>';
      });

      document.getElementById('output').innerHTML = html;
      const blob = new Blob([csv], { type: 'text/csv' });
      const url = URL.createObjectURL(blob);
      const downloadLink = document.getElementById('download');
      downloadLink.href = url;
      downloadLink.style.display = 'inline-block';
    }
  </script>
</body>
</html>

