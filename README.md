#tournament of nepal

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Free Fire Tournament</title>

<style>
*{box-sizing:border-box}

body{
  margin:0;
  font-family:Arial,sans-serif;
  background:#101010;
  color:white;
}

header{
  text-align:center;
  padding:25px 12px;
  background:linear-gradient(135deg,#ff6a00,#b52b00);
}

header h1{margin:0;font-size:27px}

.container{
  width:95%;
  max-width:1000px;
  margin:25px auto;
}

.card{
  background:#1d1d1d;
  padding:22px;
  margin-bottom:20px;
  border-radius:12px;
  border:1px solid #383838;
}

h2{color:#ff7518}

label{
  display:block;
  margin:13px 0 6px;
  font-weight:bold;
}

input,select{
  width:100%;
  padding:12px;
  border-radius:7px;
  border:1px solid #555;
  background:#292929;
  color:white;
  font-size:15px;
}

.player{
  padding:15px;
  margin:15px 0;
  border:1px solid #444;
  border-radius:9px;
  background:#252525;
}

.player h3{color:#ff9a42}

button{
  width:100%;
  padding:13px;
  border:0;
  border-radius:7px;
  background:#ff6a00;
  color:white;
  font-weight:bold;
  font-size:16px;
  cursor:pointer;
  margin-top:15px;
}

button:disabled{opacity:.6}

.secondary{background:#555}
.danger{background:#b3261e}

.message{
  padding:12px;
  margin-top:12px;
  border-radius:7px;
  display:none;
  overflow-wrap:anywhere;
}

.success{background:#14532d}
.error{background:#7f1d1d}

#adminPanel{display:none}

/* REGISTERED TEAMS BLUE AND YELLOW TABLE */

.table-wrap{
  width:100%;
  overflow-x:auto;
  border-radius:10px;
}

#teamTableDisplay{
  width:100%;
  min-width:750px;
  border-collapse:collapse;
  background:#064b91;
}

#teamTableDisplay th{
  background:#002b5c;
  color:#ffeb3b;
  border:1px solid #4c9aff;
  padding:13px;
  text-align:left;
}

#teamTableDisplay td{
  background:#07509b;
  color:#ffeb3b;
  border:1px solid #4c9aff;
  padding:12px;
  white-space:pre-line;
  vertical-align:top;
}

#teamTableDisplay tr:hover td{
  background:#0b65b8;
}

#teamTableDisplay button{
  width:auto;
  min-width:75px;
  margin:0;
  background:#c62828;
}

footer{
  text-align:center;
  color:#aaa;
  padding:20px;
}

@media(max-width:600px){
  .card{padding:15px}
  header h1{font-size:22px}
}
</style>
</head>

<body>

<header>
  <h1>🔥 FREE FIRE TOURNAMENT 🔥</h1>
  <p>Team Registration Form</p>
</header>

<div class="container">

<section class="card">
<h2>📝 Team Registration</h2>

<form id="registrationForm">

<label>Team Name</label>
<input id="teamName" required>

<div id="players"></div>

<label>Place / Address</label>
<input id="place" required>

<label>Country</label>
<select id="country" required>
<option value="">Select Country</option>
<option>Nepal</option>
<option>Bangladesh</option>
<option>India</option>
</select>

<label>Team Gmail</label>
<input id="gmail" type="email"
pattern="[a-zA-Z0-9._%+-]+@gmail\.com$"
required placeholder="example@gmail.com">

<label>Payment Method</label>
<select id="payment" required>
<option value="">Select Payment Method</option>
<option>eSewa</option>
<option>Khalti</option>
<option>Banking</option>
<option>IME Pay</option>
</select>

<button id="registerBtn" type="submit">
REGISTER TEAM
</button>

<div id="formMessage" class="message"></div>

</form>
</section>


<section class="card" id="loginCard">
<h2>🔐 Admin Login</h2>

<form id="adminLoginForm">

<label>Admin Gmail</label>
<input id="adminEmail" type="email" required>

<label>Admin Password</label>
<input id="adminPassword" type="password" required>

<button id="loginBtn" type="submit">
ADMIN LOGIN
</button>

<div id="loginMessage" class="message"></div>

</form>
</section>


<section class="card" id="adminPanel">

<h2>👑 Admin Dashboard</h2>

<p>Total Registered Teams:
<strong id="totalTeams">0</strong></p>

<button id="logoutBtn" class="secondary" type="button">
LOGOUT
</button>

<h2>Registered Teams</h2>

<div class="table-wrap">
<table id="teamTableDisplay">

<thead>
<tr>
<th>Team Name</th>
<th>Players</th>
<th>Place</th>
<th>Country</th>
<th>Gmail</th>
<th>Payment</th>
<th>Action</th>
</tr>
</thead>

<tbody id="teamTable">
<tr><td colspan="7">No teams loaded.</td></tr>
</tbody>

</table>
</div>

</section>
</div>

<footer>Free Fire Tournament Registration</footer>


<script type="module">

import {initializeApp}
from "https://www.gstatic.com/firebasejs/11.6.0/firebase-app.js";

import {
getFirestore,collection,addDoc,onSnapshot,
query,orderBy,deleteDoc,doc,serverTimestamp
} from "https://www.gstatic.com/firebasejs/11.6.0/firebase-firestore.js";

import {
getAuth,signInWithEmailAndPassword,
onAuthStateChanged,signOut
} from "https://www.gstatic.com/firebasejs/11.6.0/firebase-auth.js";


const firebaseConfig = {
  apiKey: "AIzaSyCrfwA64GTcWDLs_5SkLy7f-7XZ1R2G5Tg",
  authDomain: "free-fire-tournament-b1655.firebaseapp.com",
  databaseURL: "https://free-fire-tournament-b1655-default-rtdb.firebaseio.com",
  projectId: "free-fire-tournament-b1655",
  storageBucket: "free-fire-tournament-b1655.firebasestorage.app",
  messagingSenderId: "294244689508",
  appId: "1:294244689508:web:66cd5df56c9604b3932171",
  measurementId: "G-G0E23D7PSD"
};

const app=initializeApp(firebaseConfig);
const db=getFirestore(app);
const auth=getAuth(app);


function showMessage(id,message,success){
const el=document.getElementById(id);
el.textContent=message;
el.className="message "+(success?"success":"error");
el.style.display="block";
}


/* FOUR PLAYERS */

const playersDiv=document.getElementById("players");

for(let i=1;i<=4;i++){

const div=document.createElement("div");
div.className="player";

div.innerHTML=`
<h3>Player ${i}</h3>

<label>Player Name</label>
<input id="playerName${i}" required>

<label>Game Name</label>
<input id="gameName${i}" required>

<label>Free Fire UID</label>
<input id="uid${i}" required>

<label>Phone Number (10 digits)</label>
<input id="phone${i}" type="tel"
pattern="[0-9]{10}" maxlength="10"
inputmode="numeric" required>
`;

playersDiv.appendChild(div);
}


/* REGISTRATION */

document.getElementById("registrationForm")
.addEventListener("submit",async(e)=>{

e.preventDefault();

const btn=document.getElementById("registerBtn");
btn.disabled=true;
btn.textContent="REGISTERING...";

try{

const players=[];

for(let i=1;i<=4;i++){

const name=document.getElementById(`playerName${i}`).value.trim();
const gameName=document.getElementById(`gameName${i}`).value.trim();
const uid=document.getElementById(`uid${i}`).value.trim();
const phone=document.getElementById(`phone${i}`).value.trim();

if(!name||!gameName||!uid||!/^[0-9]{10}$/.test(phone)){
throw new Error("Player "+i+": Please check all details and phone number.");
}

players.push({name,gameName,uid,phone});
}

const data={
teamName:document.getElementById("teamName").value.trim(),
players,
place:document.getElementById("place").value.trim(),
country:document.getElementById("country").value,
gmail:document.getElementById("gmail").value.trim(),
payment:document.getElementById("payment").value,
createdAt:serverTimestamp()
};

await addDoc(collection(db,"teams"),data);

showMessage("formMessage","Registration successful!",true);
document.getElementById("registrationForm").reset();

}catch(error){

console.error(error);
showMessage("formMessage",error.code?error.code+": "+error.message:error.message,false);

}finally{

btn.disabled=false;
btn.textContent="REGISTER TEAM";

}

});


/* ADMIN LOGIN */

document.getElementById("adminLoginForm")
.addEventListener("submit",async(e)=>{

e.preventDefault();

const btn=document.getElementById("loginBtn");
btn.disabled=true;
btn.textContent="LOGGING IN...";

try{

await signInWithEmailAndPassword(
auth,
document.getElementById("adminEmail").value.trim(),
document.getElementById("adminPassword").value
);

showMessage("loginMessage","Login successful!",true);

}catch(error){

console.error(error);
showMessage("loginMessage",error.code+": "+error.message,false);

}finally{

btn.disabled=false;
btn.textContent="ADMIN LOGIN";

}

});


/* ADMIN TEAM RECORDS */

let unsubscribeTeams=null;

function loadTeams(){

if(unsubscribeTeams)unsubscribeTeams();

const q=query(
collection(db,"teams"),
orderBy("createdAt","desc")
);

unsubscribeTeams=onSnapshot(q,(snapshot)=>{

document.getElementById("totalTeams").textContent=snapshot.size;

const table=document.getElementById("teamTable");
table.innerHTML="";

if(snapshot.empty){
table.innerHTML='<tr><td colspan="7">No teams registered yet.</td></tr>';
return;
}

snapshot.forEach((teamDoc)=>{

const team=teamDoc.data();
const row=document.createElement("tr");

function cell(value){
const td=document.createElement("td");
td.textContent=value||"";
return td;
}

const teamCell=cell(team.teamName);

const playersCell=cell((team.players||[]).map((p,i)=>
`${i+1}. ${p.name} | ${p.gameName} | UID: ${p.uid} | Phone: ${p.phone}`
).join("\n"));

const placeCell=cell(team.place);
const countryCell=cell(team.country);
const gmailCell=cell(team.gmail);
const paymentCell=cell(team.payment);

const actionCell=document.createElement("td");
const del=document.createElement("button");

del.textContent="DELETE";

del.onclick=async()=>{

if(!confirm("Delete this team?"))return;

try{
await deleteDoc(doc(db,"teams",teamDoc.id));
}catch(error){
alert("Delete failed: "+error.message);
}

};

actionCell.appendChild(del);

row.append(
teamCell,playersCell,placeCell,
countryCell,gmailCell,paymentCell,actionCell
);

table.appendChild(row);

});

},(error)=>{

console.error(error);
document.getElementById("teamTable").innerHTML=
`<tr><td colspan="7">Database error: ${error.message}</td></tr>`;

});

}


/* LOGIN STATUS */

onAuthStateChanged(auth,(user)=>{

const panel=document.getElementById("adminPanel");
const login=document.getElementById("loginCard");

if(user){

login.style.display="none";
panel.style.display="block";
loadTeams();

}else{

login.style.display="block";
panel.style.display="none";

if(unsubscribeTeams){
unsubscribeTeams();
unsubscribeTeams=null;
}

}

});


/* LOGOUT */

document.getElementById("logoutBtn")
.addEventListener("click",()=>signOut(auth));

</script>
</body>
</html>
