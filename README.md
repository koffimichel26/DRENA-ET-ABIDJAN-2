# DRENA-ET-ABIDJAN-2
Logiciel de gestion DRENA-ET Abj2
M.KOUAKOU Porné

<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DRENA Manager V2</title>

<!-- jsPDF pour export PDF -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<!-- Firebase -->
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js"></script>

<style>
body{font-family:Arial;margin:0;background:#f5f5f5;}
header{background:#FFC107;padding:15px;text-align:center;font-weight:bold;font-size:20px;color:#000;}
.container{padding:15px;}
.card{background:white;padding:15px;margin-bottom:15px;border-radius:10px;box-shadow:0 3px 8px rgba(0,0,0,0.1);}
h3{color:#FFC107;margin-top:0;}
input,select,textarea{width:100%;padding:8px;margin-bottom:10px;border-radius:6px;border:1px solid #ddd;}
button{width:100%;padding:10px;background:#FFC107;border:none;border-radius:6px;font-weight:bold;cursor:pointer;}
button:hover{background:#e0a800;}
table{width:100%;border-collapse:collapse;margin-bottom:10px;}
th, td{border:1px solid #ddd;padding:8px;text-align:center;}
th{background:#FFF3CD;}
.dashboard{display:flex;justify-content:space-between;background:#FFF3CD;padding:10px;border-radius:8px;margin-bottom:15px;font-weight:bold;}
.stat-box{background:#fff8e1;padding:8px;border-radius:6px;margin-bottom:5px;}
</style>
</head>
<body>

<header>DIRECTION RÉGIONALE ABIDJAN 2</header>

<div class="container">

<!-- Tableau de bord -->
<div class="dashboard">
<div>Ecoles : <span id="totalSchools">0</span></div>
<div>Responsables : <span id="totalResponsables">0</span></div>
<div>Visites : <span id="totalVisits">0</span></div>
<div>Élèves : <span id="totalStudents">0</span></div>
</div>

<!-- Ajouter un établissement -->
<div class="card">
<h3>🏫 Ajouter un établissement</h3>
<select id="schoolLevel">
  <option value="Préscolaire">Préscolaire</option>
  <option value="Primaire">Primaire</option>
  <option value="Collège">Collège</option>
  <option value="Lycée">Lycée</option>
</select>
<input type="text" id="schoolName" placeholder="Nom de l'établissement">
<input type="text" id="schoolManager" placeholder="Responsable : IEPP / Principal / Proviseur">
<input type="number" id="schoolStudents" placeholder="Nombre total d'élèves">
<input type="number" id="schoolGirls" placeholder="Nombre de filles">
<input type="number" id="schoolBoys" placeholder="Nombre de garçons">
<input type="number" id="schoolCandidates" placeholder="Nombre de candidats (CEPE/BEPC/BAC)">
<button onclick="addSchool()">Ajouter l'établissement</button>
</div>

<!-- Liste des établissements -->
<div class="card">
<h3>📋 Liste des établissements</h3>
<table id="schoolTable">
<thead>
<tr>
<th>Niveau</th>
<th>Établissement</th>
<th>Responsable</th>
<th>Total élèves</th>
<th>Filles</th>
<th>Garçons</th>
<th>Candidats</th>
<th>Visites</th>
</tr>
</thead>
<tbody></tbody>
</table>
</div>

<!-- Ajouter visite pédagogique -->
<div class="card">
<h3>📝 Nouvelle visite pédagogique</h3>
<select id="visitSchool"></select>
<textarea id="visitNote" placeholder="Observation et recommandations"></textarea>
<button onclick="saveVisit()">Enregistrer la visite</button>
</div>

<!-- Statistiques par niveau -->
<div class="card">
<h3>📊 Statistiques par niveau</h3>
<div id="stats"></div>
</div>

<!-- Export PDF -->
<div class="card">
<h3>📄 Exporter Rapport PDF</h3>
<button onclick="exportPDF()">Télécharger PDF</button>
</div>

</div>

<script type="module">

import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
import { getFirestore, collection, addDoc, getDocs } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js";

// 🔥 Remplace par ta config Firebase
const firebaseConfig = {
  apiKey: "TON_API_KEY",
  authDomain: "TON_AUTH_DOMAIN",
  projectId: "TON_PROJECT_ID",
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

// Données locales
let schools = [];
let visits = [];

// Charger les visites depuis Firebase
async function loadVisits(){
  const querySnapshot = await getDocs(collection(db, "visits"));
  querySnapshot.forEach((doc)=>{
    visits.push(doc.data());
    if(!schools.find(s=>s.name===doc.data().school)) schools.push({level:"",name:doc.data().school,manager:"",students:0,girls:0,boys:0,candidates:0,visitsCount:1});
  });
  updateUI();
}

// Mettre à jour tableau de bord et tableau établissements
function updateUI(){
  document.getElementById("totalSchools").innerText = schools.length;
  let totalResponsables = schools.length;
  document.getElementById("totalResponsables").innerText = totalResponsables;
  document.getElementById("totalVisits").innerText = visits.length;
  let totalStudents = schools.reduce((acc,s)=>acc + s.students,0);
  document.getElementById("totalStudents").innerText = totalStudents;

  // Sélecteur pour visites
  let visitSelect = document.getElementById("visitSchool");
  visitSelect.innerHTML="";
  schools.forEach(s=>{
    let option = document.createElement("option");
    option.value=s.name;
    option.textContent=`${s.level} - ${s.name}`;
    visitSelect.appendChild(option);
  });

  // Tableau établissements
  let tbody = document.querySelector("#schoolTable tbody");
  tbody.innerHTML="";
  schools.forEach(s=>{
    let visitCount = visits.filter(v=>v.school===s.name).length;
    let tr=document.createElement("tr");
    tr.innerHTML=`
      <td>${s.level}</td>
      <td>${s.name}</td>
      <td>${s.manager}</td>
      <td>${s.students}</td>
      <td>${s.girls}</td>
      <td>${s.boys}</td>
      <td>${s.candidates}</td>
      <td>${visitCount}</td>
    `;
    tbody.appendChild(tr);
  });

  // Statistiques
  let statsDiv = document.getElementById("stats");
  statsDiv.innerHTML="";
  let levels = ["Préscolaire","Primaire","Collège","Lycée"];
  levels.forEach(level=>{
    let count = schools.filter(s=>s.level===level).length;
    statsDiv.innerHTML += `<div class="stat-box">${level} : ${count} établissement(s)</div>`;
  });
}

// Ajouter établissement
window.addSchool = function(){
  let level=document.getElementById("schoolLevel").value;
  let name = document.getElementById("schoolName").value.trim();
  let manager = document.getElementById("schoolManager").value.trim();
  let students = parseInt(document.getElementById("schoolStudents").value)||0;
  let girls = parseInt(document.getElementById("schoolGirls").value)||0;
  let boys = parseInt(document.getElementById("schoolBoys").value)||0;
  let candidates = parseInt(document.getElementById("schoolCandidates").value)||0;
  if(name && manager){
    schools.push({level,name,manager,students,girls,boys,candidates});
    updateUI();
    document.getElementById("schoolName").value="";
    document.getElementById("schoolManager").value="";
    document.getElementById("schoolStudents").value="";
    document.getElementById("schoolGirls").value="";
    document.getElementById("schoolBoys").value="";
    document.getElementById("schoolCandidates").value="";
  }
}

// Ajouter visite
window.saveVisit = async function(){
  let school=document.getElementById("visitSchool").value;
  let note=document.getElementById("visitNote").value.trim();
  let date=new Date().toLocaleDateString();
  if(note){
    let visit={school,note,date};
    visits.push(visit);
    await addDoc(collection(db,"visits"),visit);
    document.getElementById("visitNote").value="";
    updateUI();
  }
}

// Export PDF
window.exportPDF = function(){
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF();
  let y=10;
  doc.setFontSize(16);
  doc.text("Gestion Éducation Régionale 2025-2026",10,y);
  y+=10;

  doc.setFontSize(12);
  schools.forEach(s=>{
    let visitCount = visits.filter(v=>v.school===s.name).length;
    doc.text(`${s.level} : ${s.name} - Responsable: ${s.manager} - Élèves: ${s.students} (F:${s.girls}, G:${s.boys}) - Candidats: ${s.candidates} - Visites: ${visitCount}`,10,y);
    y+=7;
  });

  y+=10;
  doc.text("Signé : Directeur Régional de l'Éducation Nationale (DRENA)",10,y);
  doc.save("Gestion_Education_Regionale_2025-2026.pdf");
}

loadVisits();

</script>
</body>
</html>
