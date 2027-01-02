#nepal tournament ff
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Free Fire Tournament</title>

  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: Arial, sans-serif;
    }

    body {
      background: #090d18;
      color: white;
      min-height: 100vh;
    }

    header {
      text-align: center;
      padding: 30px 15px;
      background: linear-gradient(135deg, #171d35, #6b2509);
      border-bottom: 3px solid #ff6b00;
    }

    header h1 {
      color: #ff8a00;
      font-size: 30px;
      margin-bottom: 8px;
    }

    header p {
      color: #ddd;
    }

    nav {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 10px;
      padding: 15px;
      background: #111827;
    }

    button {
      border: none;
      padding: 12px 18px;
      border-radius: 7px;
      cursor: pointer;
      font-weight: bold;
      background: #ff7100;
      color: white;
    }

    button:hover {
      background: #e85d00;
    }

    .container {
      width: 94%;
      max-width: 900px;
      margin: 25px auto;
    }

    .panel {
      background: #151d30;
      border: 1px solid #34415b;
      border-radius: 12px;
      padding: 22px;
      margin-bottom: 25px;
      box-shadow: 0 5px 20px #0005;
    }

    h2 {
      color: #ff8a00;
      margin-bottom: 18px;
      text-align: center;
    }

    h3 {
      color: #ffd000;
      margin: 20px 0 12px;
    }

    label {
      display: block;
      margin: 12px 0 6px;
      color: #ffd36a;
      font-size: 14px;
    }

    input, select {
      width: 100%;
      padding: 12px;
      background: #0b1220;
      border: 1px solid #46536c;
      border-radius: 7px;
      color: white;
      outline: none;
    }

    input:focus, select:focus {
      border-color: #ff8500;
    }

    .player-box {
      background: #10192b;
      border: 1px solid #384763;
      padding: 15px;
      margin: 15px 0;
      border-radius: 9px;
    }

    .main-btn {
      width: 100%;
      margin-top: 20px;
      padding: 15px;
      font-size: 16px;
      background: linear-gradient(90deg, #ff4d00, #ff9900);
    }

    .hidden {
      display: none !important;
    }

    .message {
      padding: 12px;
      border-radius: 7px;
      margin-top: 15px;
      text-align: center;
      display: none;
      overflow-wrap: anywhere;
    }

    .success {
      display: block;
      background: #124a31;
      color: #8affbd;
    }

    .error {
      display: block;
      background: #571d25;
      color: #ffb3b3;
    }

    .stats {
      background: #102c50;
      padding: 20px;
      border-radius: 10px;
      text-align: center;
      margin-bottom: 20px;
    }

    .stats strong {
      display: block;
      color: #ffd000;
      font-size: 32px;
      margin-top: 8px;
    }

    .table-wrap {
      overflow-x: auto;
      width: 100%;
    }

    table {
      width: 100%;
      min-width: 700px;
      border-collapse: collapse;
      margin-top: 15px;
      background: #0751a0;
      color: #ffeb00;
    }

    th, td {
      border: 1px solid #78a9ff;
      padding: 12px;
      text-align: left;
      vertical-align: top;
    }

    th {
      background: #06346e;
    }

    td {
      overflow-wrap: anywhere;
    }

    .delete-btn {
      background: #c62828;
      padding: 8px 12px;
    }

    .logout-btn {
      background: #a52323;
    }

    footer {
      text-align: center;
      padding: 25px;
      color: #aaa;
      background: #111827;
      margin-top: 35px;
    }

    @media(max-width: 600px) {
      header h1 {
        font-size: 23px;
      }

      .panel {
        padding: 15px;
      }
    }
  </style>
</head>

<body>

<header>
  <h1>🔥 FREE FIRE TOURNAMENT 🔥</h1>
  <p>Register Your Squad • Join The Battle</p>
</header>

<nav>
  <button onclick="showSection('registerSection')">
    Team Registration
  </button>

  <button onclick="showSection('adminSection')">
    Admin Login
  </button>
</nav>

<div class="container">

  <!-- REGISTRATION SECTION -->

  <section id="registerSection" class="panel">
    <h2>🏆 TEAM REGISTRATION</h2>

    <form id="registerForm">

      <label>Team Name</label>
      <input type="text" id="teamName" required maxlength="60"
        placeholder="Enter Team Name">

      <h3>👥 Player Details (Exactly 4 Players)</h3>

      <div id="playersContainer"></div>

      <h3>📍 Team Information</h3>

      <label>Place / Address</label>
      <input type="text" id="place" required maxlength="150"
        placeholder="Enter your place">

      <label>Country</label>
      <select id="country" required>
        <option value="">Select Country</option>
        <option value="Nepal">Nepal</option>
        <option value="Bangladesh">Bangladesh</option>
        <option value="India">India</option>
      </select>

      <label>Team Gmail</label>
      <input type="email" id="gmail" required
        placeholder="example@gmail.com">

      <label>Payment Method</label>
      <select id="payment" required>
        <option value="">Select Payment Method</option>
        <option value="eSewa">eSewa</option>
        <option value="Khalti">Khalti</option>
        <option value="Banking">Banking</option>
        <option value="IME Pay">IME Pay</option>
      </select>

      <button class="main-btn" id="registerButton" type="submit">
        🔥 REGISTER TEAM
      </button>

      <div id="registerMessage" class="message"></div>

    </form>
  </section>


  <!-- ADMIN LOGIN SECTION -->

  <section id="adminSection" class="panel hidden">
    <h2>🔐 ADMIN LOGIN</h2>

    <form id="loginForm">

      <label>Admin Gmail</label>
      <input type="email" id="adminEmail" required
        placeholder="Enter Admin Gmail">

      <label>Password</label>
      <input type="password" id="adminPassword" required
        placeholder="Enter Supabase password">

      <button class="main-btn" id="loginButton" type="submit">
        LOGIN
      </button>

      <div id="loginMessage" class="message"></div>

    </form>
  </section>


  <!-- ADMIN DASHBOARD -->

  <section id="dashboardSection" class="hidden">

    <div class="panel">
      <h2>👑 ADMIN DASHBOARD</h2>

      <div class="stats">
        TOTAL REGISTERED TEAMS
        <strong id="totalTeams">0</strong>
      </div>

      <button onclick="loadTeams()">🔄 Refresh Teams</button>
      <button class="logout-btn" onclick="logout()">Logout</button>

      <div id="dashboardMessage" class="message"></div>
    </div>

    <div class="panel">
      <h2>📋 REGISTERED TEAMS</h2>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Team Name</th>
              <th>Players</th>
              <th>Place</th>
              <th>Country</th>
              <th>Gmail</th>
              <th>Payment</th>
              <th>Date</th>
              <th>Action</th>
            </tr>
          </thead>

          <tbody id="teamsTable">
            <tr>
              <td colspan="8">No teams loaded.</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

  </section>

</div>

<footer>
  <p>🔥 Free Fire Tournament Registration 🔥</p>
  <p>© 2027 All Rights Reserved</p>
</footer>


<script>
  // SUPABASE CONNECTION

  const SUPABASE_URL = "https://orednfypyznmvzbencda.supabase.co";

  const SUPABASE_KEY =
    "sb_publishable_Cv4gDmUuQlNDZ0n4a3f_wA_z8tJeNdE";

  const db = window.supabase.createClient(
    SUPABASE_URL,
    SUPABASE_KEY
  );


  // CREATE FOUR PLAYER FORMS

  const playersContainer =
    document.getElementById("playersContainer");

  for (let i = 1; i <= 4; i++) {
    const player = document.createElement("div");

    player.className = "player-box";

    player.innerHTML = `
      <h3>PLAYER ${i}</h3>

      <label>Player Name</label>
      <input type="text" class="playerName" required maxlength="60"
        placeholder="Player Name">

      <label>Game Name</label>
      <input type="text" class="gameName" required maxlength="60"
        placeholder="Free Fire Game Name">

      <label>Free Fire UID</label>
      <input type="text" class="playerUid" required
        maxlength="30" placeholder="Free Fire UID">

      <label>Phone Number (10 Digits)</label>
      <input type="tel" class="playerPhone" required
        inputmode="numeric" pattern="[0-9]{10}"
        maxlength="10" minlength="10"
        placeholder="Enter 10 digit phone number">
    `;

    playersContainer.appendChild(player);
  }


  // SHOW SECTIONS

  function showSection(sectionId) {
    document.getElementById("registerSection")
      .classList.add("hidden");

    document.getElementById("adminSection")
      .classList.add("hidden");

    document.getElementById("dashboardSection")
      .classList.add("hidden");

    document.getElementById(sectionId)
      .classList.remove("hidden");
  }


  // MESSAGE FUNCTION

  function showMessage(id, message, type) {
    const element = document.getElementById(id);

    element.textContent = message;
    element.className = "message " + type;
  }

  function clearMessage(id) {
    const element = document.getElementById(id);

    element.textContent = "";
    element.className = "message";
  }


  // SAFE HTML DISPLAY

  function escapeHTML(value) {
    return String(value ?? "").replace(/[&<>"']/g, char => ({
      "&": "&amp;",
      "<": "&lt;",
      ">": "&gt;",
      '"': "&quot;",
      "'": "&#39;"
    })[char]);
  }


  // TEAM REGISTRATION

  document.getElementById("registerForm")
    .addEventListener("submit", async function(event) {

    event.preventDefault();

    clearMessage("registerMessage");

    const button = document.getElementById("registerButton");

    button.disabled = true;
    button.textContent = "Registering...";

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


      const playerNames =
        document.querySelectorAll(".playerName");

      const gameNames =
        document.querySelectorAll(".gameName");

      const playerUids =
        document.querySelectorAll(".playerUid");

      const playerPhones =
        document.querySelectorAll(".playerPhone");


      const players = [];

      for (let i = 0; i < 4; i++) {

        const name = playerNames[i].value.trim();
        const gameName = gameNames[i].value.trim();
        const uid = playerUids[i].value.trim();
        const phone = playerPhones[i].value.trim();

        if (!/^[0-9]{10}$/.test(phone)) {
          throw new Error(
            "Player " + (i + 1) +
            " को Phone Number 10 अंकको हुनुपर्छ।"
          );
        }

        players.push({
          player_name: name,
          game_name: gameName,
          uid: uid,
          phone: phone
        });
      }


      const { error } = await db
        .from("teams")
        .insert([{
          team_name: teamName,
          players: players,
          place: place,
          country: country,
          gmail: gmail,
          payment: payment
        }]);


      if (error) throw error;


      showMessage(
        "registerMessage",
        "🎉 Team Registration Successful! तपाईंको Team दर्ता भयो।",
        "success"
      );

      document.getElementById("registerForm").reset();

    } catch (error) {

      console.error(error);

      showMessage(
        "registerMessage",
        "Registration Failed: " + error.message,
        "error"
      );

    } finally {

      button.disabled = false;
      button.textContent = "🔥 REGISTER TEAM";

    }

  });


  // ADMIN LOGIN

  document.getElementById("loginForm")
    .addEventListener("submit", async function(event) {

    event.preventDefault();

    clearMessage("loginMessage");

    const button = document.getElementById("loginButton");

    button.disabled = true;
    button.textContent = "Logging in...";

    try {

      const email =
        document.getElementById("adminEmail").value.trim();

      const password =
        document.getElementById("adminPassword").value;

      const { data, error } = await db.auth.signInWithPassword({
        email: email,
        password: password
      });

      if (error) throw error;


      // CHECK WHETHER THIS USER IS AN ADMIN

      const { data: admin, error: adminError } = await db
        .from("admins")
        .select("user_id")
        .eq("user_id", data.user.id)
        .maybeSingle();

      if (adminError) throw adminError;

      if (!admin) {
        await db.auth.signOut();
        throw new Error("तपाईं Admin हुनुहुन्न।");
      }


      showSection("dashboardSection");

      await loadTeams();

    } catch (error) {

      console.error(error);

      showMessage(
        "loginMessage",
        "Login Failed: " + error.message,
        "error"
      );

    } finally {

      button.disabled = false;
      button.textContent = "LOGIN";

    }

  });


  // LOAD TEAMS FROM SUPABASE

  async function loadTeams() {

    clearMessage("dashboardMessage");

    const table = document.getElementById("teamsTable");

    table.innerHTML =
      '<tr><td colspan="8">Loading teams...</td></tr>';

    try {

      const { data, error } = await db
        .from("teams")
        .select("*")
        .order("created_at", { ascending: false });

      if (error) throw error;

      const teams = data || [];

      document.getElementById("totalTeams").textContent =
        teams.length;


      if (teams.length === 0) {

        table.innerHTML =
          '<tr><td colspan="8">अहिलेसम्म कुनै Team दर्ता भएको छैन।</td></tr>';

        return;
      }


      table.innerHTML = teams.map(team => {

        const playerList = Array.isArray(team.players)
          ? team.players.map((player, index) => `
              <div style="margin-bottom:12px;">
                <b>Player ${index + 1}</b><br>
                Name: ${escapeHTML(player.player_name)}<br>
                Game: ${escapeHTML(player.game_name)}<br>
                UID: ${escapeHTML(player.uid)}<br>
                Phone: ${escapeHTML(player.phone)}
              </div>
            `).join("")
          : "No player data";

        const date = team.created_at
          ? new Date(team.created_at).toLocaleString()
          : "-";

        return `
          <tr>
            <td>${escapeHTML(team.team_name)}</td>
            <td>${playerList}</td>
            <td>${escapeHTML(team.place)}</td>
            <td>${escapeHTML(team.country)}</td>
            <td>${escapeHTML(team.gmail)}</td>
            <td>${escapeHTML(team.payment)}</td>
            <td>${escapeHTML(date)}</td>
            <td>
              <button class="delete-btn"
                onclick="deleteTeam('${escapeHTML(team.id)}')">
                DELETE
              </button>
            </td>
          </tr>
        `;

      }).join("");

    } catch (error) {

      console.error(error);

      table.innerHTML =
        '<tr><td colspan="8">Teams load गर्न सकिएन।</td></tr>';

      showMessage(
        "dashboardMessage",
        "Error: " + error.message,
        "error"
      );

    }

  }


  // DELETE TEAM

  async function deleteTeam(teamId) {

    if (!confirm("के तपाईं यो Team Delete गर्न चाहनुहुन्छ?")) {
      return;
    }

    try {

      const { error } = await db
        .from("teams")
        .delete()
        .eq("id", teamId);

      if (error) throw error;

      showMessage(
        "dashboardMessage",
        "Team Successfully Deleted!",
        "success"
      );

      await loadTeams();

    } catch (error) {

      console.error(error);

      showMessage(
        "dashboardMessage",
        "Delete Failed: " + error.message,
        "error"
      );

    }

  }


  // ADMIN LOGOUT

  async function logout() {

    const { error } = await db.auth.signOut();

    if (error) {
      alert("Logout Failed: " + error.message);
      return;
    }

    document.getElementById("loginForm").reset();

    showSection("registerSection");

    alert("Admin Logout Successful!");

  }


  // CHECK EXISTING ADMIN SESSION

  async function checkSession() {

    try {

      const { data } = await db.auth.getSession();

      if (!data.session) return;

      const user = data.session.user;

      const { data: admin, error } = await db
        .from("admins")
        .select("user_id")
        .eq("user_id", user.id)
        .maybeSingle();

      if (error) throw error;

      if (admin) {
        showSection("dashboardSection");
        await loadTeams();
      } else {
        await db.auth.signOut();
      }

    } catch (error) {

      console.error("Session check:", error);

    }

  }

  checkSession();

</script>

</body>
</html>
