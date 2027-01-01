#ff tournamnet

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Free Fire Tournament Registration</title>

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
header p{margin:8px 0 0}
.container{width:95%;max-width:850px;margin:25px auto}
.card{
  background:#1d1d1d;
  padding:22px;
  margin-bottom:20px;
  border-radius:12px;
  border:1px solid #383838;
}
h2{color:#ff7518;margin-top:0}
label{display:block;margin:13px 0 6px;font-weight:bold}
input,select{
  width:100%;
  padding:12px;
  border-radius:7px;
  border:1px solid #555;
  background:#292929;
  color:white;
  font-size:15px;
}
input:focus,select:focus{outline:2px solid #ff7518}
.player{
  padding:15px;
  margin:15px 0;
  border:1px solid #444;
  border-radius:9px;
  background:#252525;
}
.player h3{color:#ff9a42;margin:0 0 10px}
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
button:hover{background:#e65c00}
button:disabled{opacity:.6;cursor:not-allowed}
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
.table-wrap{overflow-x:auto}
table{
  width:100%;
  border-collapse:collapse;
  min-width:700px;
}
th,td{
  padding:10px;
  border:1px solid #444;
  text-align:left;
  font-size:13px;
  white-space:pre-line;
}
th{background:#333;color:#ff9a42}
footer{text-align:center;color:#aaa;padding:20px}
</style>
</head>

<body>

<header>
  <h1>🔥 FREE FIRE TOURNAMENT 🔥</h1>
  <p>Team Registration Form</p>
</header>

<div class="container">

  <!-- REGISTRATION FORM -->
  <section class="card">
    <h2>📝 Team Registration</h2>

    <form id="registrationForm">

      <label>Team Name</label>
      <input id="teamName" type="text" required placeholder="Enter Team Name">

      <div id="players"></div>

      <label>Place / Address</label>
      <input id="place" type="text" required placeholder="Enter your place">

      <label>Country</label>
      <select id="country" required>
        <option value="">Select Country</option>
        <option value="Nepal">Nepal</option>
        <option value="Bangladesh">Bangladesh</option>
        <option value="India">India</option>
      </select>

      <label>Team Gmail</label>
      <input
        id="gmail"
        type="email"
        required
        pattern="[a-zA-Z0-9._%+-]+@gmail\.com$"
        placeholder="example@gmail.com"
      >

      <label>Payment Method</label>
      <select id="payment" required>
        <option value="">Select Payment Method</option>
        <option value="eSewa">eSewa</option>
        <option value="Khalti">Khalti</option>
        <option value="Banking">Banking</option>
        <option value="IME Pay">IME Pay</option>
      </select>

      <button id="registerBtn" type="submit">REGISTER TEAM</button>
      <div id="formMessage" class="message"></div>

    </form>
  </section>


  <!-- ADMIN LOGIN -->
  <section class="card" id="loginCard">
    <h2>🔐 Admin Login</h2>

    <form id="adminLoginForm">

      <label>Admin Gmail</label>
      <input
        id="adminEmail"
        type="email"
        required
        placeholder="Enter Admin Gmail"
      >

      <label>Admin Password</label>
      <input
        id="adminPassword"
        type="password"
        required
        placeholder="Enter Admin Password"
      >

      <button id="loginBtn" type="submit">ADMIN LOGIN</button>
      <div id="loginMessage" class="message"></div>

    </form>
  </section>


  <!-- ADMIN DASHBOARD -->
  <section class="card" id="adminPanel">

    <h2>👑 Admin Dashboard</h2>

    <p>
      Total Registered Teams:
      <strong id="totalTeams">0</strong>
    </p>

    <button id="logoutBtn" class="secondary" type="button">
      LOGOUT
    </button>

    <h2 style="margin-top:25px">Registered Teams</h2>

    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th>Team</th>
            <th>Players</th>
            <th>Place</th>
            <th>Country</th>
            <th>Gmail</th>
            <th>Payment</th>
            <th>Action</th>
          </tr>
        </thead>

        <tbody id="teamTable">
          <tr>
            <td colspan="7">No teams loaded.</td>
          </tr>
        </tbody>
      </table>
    </div>

  </section>

</div>

<footer>
  Free Fire Tournament Registration
</footer>


<script type="module">

/* =====================================
   FIREBASE IMPORTS
===================================== */

import { initializeApp } from
"https://www.gstatic.com/firebasejs/11.6.0/firebase-app.js";

import {
  getFirestore,
  collection,
  addDoc,
  onSnapshot,
  query,
  orderBy,
  deleteDoc,
  doc,
  serverTimestamp
} from
"https://www.gstatic.com/firebasejs/11.6.0/firebase-firestore.js";

import {
  getAuth,
  signInWithEmailAndPassword,
  onAuthStateChanged,
  signOut
} from
"https://www.gstatic.com/firebasejs/11.6.0/firebase-auth.js";


/* =====================================
   YOUR FIREBASE CONFIG
===================================== */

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


/* =====================================
   CONNECT FIREBASE
===================================== */

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
const auth = getAuth(app);


/* =====================================
   MESSAGE FUNCTION
===================================== */

function showMessage(id, message, success) {
  const element = document.getElementById(id);

  element.textContent = message;
  element.className =
    "message " + (success ? "success" : "error");

  element.style.display = "block";
}


/* =====================================
   CREATE FOUR PLAYER FORMS
===================================== */

const playersDiv = document.getElementById("players");

for (let i = 1; i <= 4; i++) {

  const player = document.createElement("div");
  player.className = "player";

  player.innerHTML = `
    <h3>Player ${i}</h3>

    <label>Player Name</label>
    <input type="text" id="playerName${i}" required
      placeholder="Player ${i} Name">

    <label>Game Name</label>
    <input type="text" id="gameName${i}" required
      placeholder="Free Fire Game Name">

    <label>Free Fire UID</label>
    <input type="text" id="uid${i}" required
      inputmode="numeric" placeholder="Free Fire UID">

    <label>Phone Number (10 digits)</label>
    <input type="tel" id="phone${i}" required
      pattern="[0-9]{10}" maxlength="10"
      inputmode="numeric" placeholder="10 digit phone number">
  `;

  playersDiv.appendChild(player);
}


/* =====================================
   TEAM REGISTRATION
===================================== */

const registrationForm =
document.getElementById("registrationForm");

registrationForm.addEventListener("submit", async (event) => {

  event.preventDefault();

  const btn = document.getElementById("registerBtn");

  btn.disabled = true;
  btn.textContent = "REGISTERING...";

  try {

    const teamName =
      document.getElementById("teamName").value.trim();

    const place =
      document.getElementById("place").value.trim();

    const country =
      document.getElementById("country").value;

    const gmail =
      document.getElementById("gmail").value.trim();

    const payment =
      document.getElementById("payment").value;

    const players = [];

    for (let i = 1; i <= 4; i++) {

      const name =
        document.getElementById(`playerName${i}`).value.trim();

      const gameName =
        document.getElementById(`gameName${i}`).value.trim();

      const uid =
        document.getElementById(`uid${i}`).value.trim();

      const phone =
        document.getElementById(`phone${i}`).value.trim();

      if (!name || !gameName || !uid ||
          !/^[0-9]{10}$/.test(phone)) {

        throw new Error(
          `Player ${i}: Fill all details and enter a valid 10 digit phone number.`
        );
      }

      players.push({
        name,
        gameName,
        uid,
        phone
      });
    }

    await addDoc(collection(db, "teams"), {

      teamName,
      players,
      place,
      country,
      gmail,
      payment,
      createdAt: serverTimestamp()

    });

    showMessage(
      "formMessage",
      "Registration successful! Your team has been registered.",
      true
    );

    registrationForm.reset();

  } catch (error) {

    console.error("Registration error:", error);

    showMessage(
      "formMessage",
      error.code
        ? error.code + ": " + error.message
        : error.message,
      false
    );

  } finally {

    btn.disabled = false;
    btn.textContent = "REGISTER TEAM";

  }

});


/* =====================================
   ADMIN LOGIN - ERROR FIX
===================================== */

document.getElementById("adminLoginForm")
.addEventListener("submit", async (event) => {

  event.preventDefault();

  const email =
    document.getElementById("adminEmail").value.trim();

  const password =
    document.getElementById("adminPassword").value;

  const btn = document.getElementById("loginBtn");

  btn.disabled = true;
  btn.textContent = "LOGGING IN...";

  try {

    await signInWithEmailAndPassword(
      auth,
      email,
      password
    );

    showMessage(
      "loginMessage",
      "Login successful! Welcome Admin.",
      true
    );

  } catch (error) {

    console.error(
      "Firebase Login Error:",
      error.code,
      error.message
    );

    let message = "Login failed.";

    switch (error.code) {

      case "auth/invalid-credential":
        message = "Gmail or Password मिलेन। Firebase Users मा जाँच गर्नुहोस्।";
        break;

      case "auth/user-not-found":
        message = "यो Gmail Firebase Authentication मा छैन।";
        break;

      case "auth/wrong-password":
        message = "Password गलत छ।";
        break;

      case "auth/invalid-email":
        message = "Gmail ठेगाना गलत छ।";
        break;

      case "auth/operation-not-allowed":
        message = "Firebase मा Email/Password Enable गर्नुहोस्।";
        break;

      case "auth/too-many-requests":
        message = "धेरै पटक प्रयास भयो। केही समयपछि फेरि प्रयास गर्नुहोस्।";
        break;

      case "auth/network-request-failed":
        message = "Internet connection जाँच गर्नुहोस्।";
        break;

      default:
        message = error.code + ": " + error.message;
    }

    showMessage("loginMessage", message, false);

  } finally {

    btn.disabled = false;
    btn.textContent = "ADMIN LOGIN";

  }

});


/* =====================================
   ADMIN DASHBOARD
===================================== */

let unsubscribeTeams = null;

function loadTeams() {

  if (unsubscribeTeams) {
    unsubscribeTeams();
  }

  const teamsQuery = query(
    collection(db, "teams"),
    orderBy("createdAt", "desc")
  );

  unsubscribeTeams = onSnapshot(
    teamsQuery,

    (snapshot) => {

      document.getElementById("totalTeams").textContent =
        snapshot.size;

      const table = document.getElementById("teamTable");

      table.innerHTML = "";

      if (snapshot.empty) {

        table.innerHTML =
          '<tr><td colspan="7">No teams registered yet.</td></tr>';

        return;
      }

      snapshot.forEach((teamDoc) => {

        const team = teamDoc.data();
        const row = document.createElement("tr");

        const teamCell = document.createElement("td");
        teamCell.textContent = team.teamName || "";

        const playersCell = document.createElement("td");

        playersCell.textContent = (team.players || [])
          .map((p, index) =>
            `${index + 1}. ${p.name || ""} | ${p.gameName || ""} | UID: ${p.uid || ""} | Phone: ${p.phone || ""}`
          )
          .join("\n");

        const placeCell = document.createElement("td");
        placeCell.textContent = team.place || "";

        const countryCell = document.createElement("td");
        countryCell.textContent = team.country || "";

        const gmailCell = document.createElement("td");
        gmailCell.textContent = team.gmail || "";

        const paymentCell = document.createElement("td");
        paymentCell.textContent = team.payment || "";

        const actionCell = document.createElement("td");

        const deleteButton = document.createElement("button");

        deleteButton.textContent = "DELETE";
        deleteButton.className = "danger";
        deleteButton.style.margin = "0";

        deleteButton.addEventListener("click", async () => {

          if (!confirm("Are you sure you want to delete this team?")) {
            return;
          }

          try {

            await deleteDoc(
              doc(db, "teams", teamDoc.id)
            );

          } catch (error) {

            alert("Delete failed: " + error.message);

          }

        });

        actionCell.appendChild(deleteButton);

        row.append(
          teamCell,
          playersCell,
          placeCell,
          countryCell,
          gmailCell,
          paymentCell,
          actionCell
        );

        table.appendChild(row);

      });

    },

    (error) => {

      console.error("Firestore error:", error);

      document.getElementById("teamTable").innerHTML =
        `<tr><td colspan="7">${error.code || error.message}</td></tr>`;

    }
  );

}


/* =====================================
   CHECK ADMIN LOGIN STATUS
===================================== */

onAuthStateChanged(auth, (user) => {

  const adminPanel =
    document.getElementById("adminPanel");

  const loginCard =
    document.getElementById("loginCard");

  if (user) {

    loginCard.style.display = "none";
    adminPanel.style.display = "block";

    loadTeams();

  } else {

    loginCard.style.display = "block";
    adminPanel.style.display = "none";

    if (unsubscribeTeams) {
      unsubscribeTeams();
      unsubscribeTeams = null;
    }

  }

});


/* =====================================
   ADMIN LOGOUT
===================================== */

document.getElementById("logoutBtn")
.addEventListener("click", async () => {

  try {

    await signOut(auth);

  } catch (error) {

    alert("Logout failed: " + error.message);

  }

});

</script>

</body>
</html>
