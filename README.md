# 113HUB-TRAINING-
<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>113 Fitness Training Generator</title>

<style>
body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: #0b0b0b;
  color: #ffffff;
}

.container {
  max-width: 520px;
  margin: auto;
  padding: 20px;
}

h1 {
  text-align: center;
  color: #00ffd0;
  margin-bottom: 5px;
}

.subtitle {
  text-align: center;
  font-size: 13px;
  opacity: 0.8;
  margin-bottom: 25px;
}

.section {
  margin-bottom: 20px;
}

.section h3 {
  margin-bottom: 10px;
  color: #00ffd0;
}

select, button {
  width: 100%;
  padding: 12px;
  background: #111;
  color: #fff;
  border: 1px solid #00ffd0;
  border-radius: 6px;
  font-size: 16px;
}

.checkbox-group label {
  display: block;
  margin-bottom: 8px;
}

button {
  margin-top: 20px;
  background: #00ffd0;
  color: #000;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  opacity: 0.9;
}

.result {
  margin-top: 25px;
  padding: 15px;
  background: #111;
  border: 1px solid #00ffd0;
  border-radius: 6px;
}
</style>
</head>

<body>
<div class="container">
  <h1>113 Fitness</h1>
  <div class="subtitle">Training Generator</div>

  <div class="section">
    <h3>Режим тренування</h3>
    <select id="mode">
      <option>AMRAP</option>
      <option>AFAP</option>
      <option>EMOM</option>
      <option>TABATA</option>
    </select>
  </div>

  <div class="section">
    <h3>Обладнання</h3>
    <div class="checkbox-group">
      <label><input type="checkbox" value="Kettlebell"> Giri / Kettlebell</label>
      <label><input type="checkbox" value="Macebell"> Macebell</label>
      <label><input type="checkbox" value="Bodyweight"> Власна вага</label>
    </div>
  </div>

  <div class="section">
    <h3>Групи мʼязів</h3>
    <div class="checkbox-group">
      <label><input type="checkbox" value="Legs"> Ноги</label>
      <label><input type="checkbox" value="Glutes"> Сідниці</label>
      <label><input type="checkbox" value="Back"> Спина</label>
      <label><input type="checkbox" value="Chest"> Груди</label>
      <label><input type="checkbox" value="Shoulders"> Плечі</label>
      <label><input type="checkbox" value="Core"> Кор</label>
      <label><input type="checkbox" value="Full Body"> Full Body</label>
    </div>
  </div>

  <button onclick="generateWorkout()">Згенерувати тренування</button>

  <div id="result" class="result" style="display:none;"></div>
</div>

<script>
const exercises = [
  {name:"Kettlebell Swing", type:"Kettlebell"},
  {name:"Goblet Squat", type:"Kettlebell"},
  {name:"Mace 360", type:"Macebell"},
  {name:"Mace Squat Press", type:"Macebell"},
  {name:"Push-ups", type:"Bodyweight"},
  {name:"Air Squats", type:"Bodyweight"},
  {name:"Plank Hold", type:"Bodyweight"},
  {name:"Burpees", type:"Bodyweight"}
];

function generateWorkout() {
  const mode = document.getElementById("mode").value;
  const equipment = Array.from(document.querySelectorAll("input[type=checkbox]:checked"))
    .map(cb => cb.value);

  if (equipment.length === 0) {
    alert("Оберіть хоча б одне обладнання");
    return;
  }

  const filtered = exercises.filter(ex => equipment.includes(ex.type));
  const selected = filtered.sort(() => 0.5 - Math.random()).slice(0, 4);

  let format = "";
  if (mode === "AMRAP") format = "12 хвилин — максимум раундів";
  if (mode === "AFAP") format = "5 раундів — на час";
  if (mode === "EMOM") format = "10 хв — кожну хвилину";
  if (mode === "TABATA") format = "20/10 × 8 раундів";

  let output = `<strong>${mode}</strong><br>${format}<br><br>`;
  selected.forEach(ex => {
    output += `• ${ex.name}<br>`;
  });

  const result = document.getElementById("result");
  result.innerHTML = output;
  result.style.display = "block";
}
</script>

</body>
</html>
