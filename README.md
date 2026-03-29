<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>⚽ Arbitre Foot</title>

<style>
body {
  font-family: Arial;
  background: linear-gradient(to bottom, #cceeff, #66ccff);
  padding: 15px;
}

h1, h2 {
  text-align: center;
}

.player {
  background: white;
  padding: 12px;
  margin: 10px;
  border-radius: 12px;
  cursor: pointer;
}

.red {
  color: red;
  font-weight: bold;
}

button {
  margin: 5px;
  padding: 10px;
  border-radius: 8px;
  border: none;
}

#addBtn, #winnerBtn {
  position: fixed;
  bottom: 20px;
  width: 60px;
  height: 60px;
  border-radius: 50%;
  font-size: 25px;
  color: white;
}

#addBtn { right: 20px; background: #007BFF; }
#winnerBtn { right: 90px; background: gold; color: black; }

.modal {
  display: none;
  position: fixed;
  top: 20%;
  left: 50%;
  transform: translateX(-50%);
  background: white;
  padding: 20px;
  border-radius: 15px;
  width: 300px;
}
</style>

</head>
<body>

<h1>⚽ Arbitre Manager</h1>

<h2>🏆 Classement</h2>
<div id="classement"></div>

<h2>👥 Joueurs</h2>
<div id="players"></div>

<button id="addBtn">+</button>
<button id="winnerBtn">🏆</button>

<!-- MODAL JOUEUR -->
<div id="modal" class="modal">
  <h3 id="name"></h3>

  <button onclick="addGoal()">⚽ But</button>
  <button onclick="addGood()">👍 Bon</button>
  <button onclick="addWarn()">⚠️</button>
  <button onclick="addYellow()">🟨</button>
  <button onclick="addRed()">🟥</button>

  <hr>

  <h4>Historique</h4>
  <div id="history"></div>

  <button onclick="closeModal()">Fermer</button>
</div>

<!-- AJOUT -->
<div id="addModal" class="modal">
  <input id="newName" placeholder="Nom joueur">
  <button onclick="addPlayer()">Ajouter</button>
</div>

<!-- GAGNANTS -->
<div id="winnerModal" class="modal">
  <h3>🏆 Gagnants</h3>

  <input id="winnerText" placeholder="Nom gagnant">
  <button onclick="addWinner()">Ajouter</button>

  <div id="winnerList"></div>

  <button onclick="closeWinner()">Fermer</button>
</div>

<script>

// JOUEURS
let players = JSON.parse(localStorage.getItem("players") || "[]");
let winners = JSON.parse(localStorage.getItem("winners") || "[]");

if (players.length === 0) {
  ["Rani","Sadine","Irvensse","Adama","Amias","Souleymane","Isaac","Awess","Moise"].forEach(n=>{
    players.push({name:n, score:0, w:0, y:0, r:0, hist:[]});
  });
}

let current = null;

// SAVE
function save(){
  localStorage.setItem("players", JSON.stringify(players));
  localStorage.setItem("winners", JSON.stringify(winners));
  render();
}

// RENDER
function render(){
  let list = document.getElementById("players");
  list.innerHTML = "";

  players.forEach((p,i)=>{
    let d = document.createElement("div");
    d.className = "player";
    if(p.r>0) d.classList.add("red");

    d.innerHTML = `
      ${p.name}
      <br>${p.score} pts
      <br>⚠️${p.w} 🟨${p.y} 🟥${p.r}
    `;

    d.onclick = ()=>openPlayer(i);
    list.appendChild(d);
  });

  renderRank();
}

// CLASSEMENT
function renderRank(){
  let sorted = [...players].sort((a,b)=>b.score-a.score);
  let div = document.getElementById("classement");
  div.innerHTML = "";

  sorted.forEach((p,i)=>{
    div.innerHTML += `${i+1}. ${p.name} (${p.score})<br>`;
  });
}

// OUVRIR
function openPlayer(i){
  current = i;
  let p = players[i];

  document.getElementById("name").innerText = p.name;
  showHistory();
  document.getElementById("modal").style.display="block";
}

// HISTO
function showHistory(){
  let p = players[current];
  let h = document.getElementById("history");
  h.innerHTML = "";

  p.hist.forEach(x=>{
    h.innerHTML += "• "+x+"<br>";
  });
}

// ACTIONS
function log(txt){
  players[current].hist.push(new Date().toLocaleTimeString()+" "+txt);
}

function addGoal(){
  let p = players[current];
  p.score+=3; log("⚽ +3"); save();
}

function addGood(){
  let p = players[current];
  p.score+=1; log("👍 +1"); save();
}

function addWarn(){
  let p = players[current];
  p.w++; p.score-=1; log("⚠️ -1"); save();
}

function addYellow(){
  let p = players[current];
  p.y++; p.score-=2; log("🟨 -2"); save();
}

function addRed(){
  let p = players[current];
  p.r++; p.score-=5; log("🟥 -5"); save();
}

// CLOSE
function closeModal(){
  document.getElementById("modal").style.display="none";
}

// ADD PLAYER
document.getElementById("addBtn").onclick = ()=>{
  document.getElementById("addModal").style.display="block";
};

function addPlayer(){
  let name = document.getElementById("newName").value;
  if(!name) return;

  players.push({name, score:0, w:0, y:0, r:0, hist:[]});
  document.getElementById("addModal").style.display="none";
  save();
}

// GAGNANTS
document.getElementById("winnerBtn").onclick = ()=>{
  document.getElementById("winnerModal").style.display="block";
  showWinners();
};

function addWinner(){
  let txt = document.getElementById("winnerText").value;
  if(!txt) return;

  winners.push(new Date().toLocaleDateString()+" "+txt);
  document.getElementById("winnerText").value="";
  save();
  showWinners();
}

function showWinners(){
  let d = document.getElementById("winnerList");
  d.innerHTML="";
  winners.forEach(w=> d.innerHTML+="🏆 "+w+"<br>");
}

function closeWinner(){
  document.getElementById("winnerModal").style.display="none";
}

render();

</script>

</body>
</html>
