# nepalff-for

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Free Fire Tournament Registration</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 20px;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg,#080b12,#253b55);
    color: white;
}

.container {
    max-width: 850px;
    margin: 25px auto;
    padding: 30px;
    background: #172333;
    border: 2px solid orange;
    border-radius: 18px;
    box-shadow: 0 8px 30px #0008;
}

.header {
    text-align: center;
    margin-bottom: 30px;
}

.logo { font-size: 55px; }

h1 {
    color: orange;
    font-size: 30px;
}

h2 {
    text-align: center;
    color: orange;
    margin: 25px 0;
}

.form-group {
    margin-bottom: 20px;
}

label {
    display: block;
    font-size: 17px;
    font-weight: bold;
    margin-bottom: 9px;
}

input, select {
    width: 100%;
    height: 58px;
    padding: 12px;
    background: #26374d;
    color: white;
    border: 2px solid #53647a;
    border-radius: 9px;
    font-size: 16px;
}

input:focus, select:focus {
    border-color: orange;
    outline: none;
}

select option {
    background: #26374d;
}

button {
    width: 100%;
    height: 60px;
    margin-top: 12px;
    background: linear-gradient(90deg,#ff9417,#ffc247);
    color: black;
    font-size: 19px;
    font-weight: bold;
    border: none;
    border-radius: 9px;
    cursor: pointer;
}

button:hover {
    filter: brightness(1.15);
}

#message {
    text-align: center;
    color: lightgreen;
    font-weight: bold;
}

.admin {
    margin-top: 40px;
    border-top: 1px solid #53647a;
    padding-top: 25px;
}

#records {
    display: none;
}

.table-box {
    overflow-x: auto;
    margin-top: 20px;
}

table {
    width: 100%;
    min-width: 950px;
    border-collapse: collapse;
    background: white;
    color: black;
}

th, td {
    border: 1px solid #bbb;
    padding: 12px;
    text-align: left;
}

th {
    background: orange;
}

.delete-btn {
    width: auto;
    height: auto;
    padding: 10px 14px;
    margin: 0;
    background: #e32636;
    color: white;
    font-size: 14px;
}

.footer {
    text-align: center;
    color: #aaa;
    margin-top: 30px;
}

@media(max-width:500px) {
    .container {
        padding: 18px;
    }

    h1 {
        font-size: 23px;
    }
}
</style>
</head>

<body>

<div class="container">

<div class="header">
    <div class="logo">🔥</div>
    <h1>FREE FIRE TOURNAMENT</h1>
    <p>Official Player Registration Portal</p>
</div>

<h2>🎮 PLAYER REGISTRATION</h2>

<form id="playerForm">

<div class="form-group">
<label for="name">👤 Player Name</label>
<input id="name" type="text"
placeholder="Enter Player Name" required>
</div>

<div class="form-group">
<label for="uid">🎮 Free Fire UID</label>
<input id="uid" type="text"
placeholder="Enter Free Fire UID" required>
</div>

<div class="form-group">
<label for="place">📍 Place / Address</label>
<input id="place" type="text"
placeholder="Enter Your Place" required>
</div>

<div class="form-group">
<label for="country">🌍 Select Country</label>
<select id="country" required>
<option value="">Choose Country</option>
<option value="Nepal">🇳🇵 Nepal</option>
<option value="Bangladesh">🇧🇩 Bangladesh</option>
<option value="India">🇮🇳 India</option>
</select>
</div>

<div class="form-group">
<label for="phone">📱 Phone Number</label>
<input id="phone" type="tel"
placeholder="Enter Phone Number" required>
</div>

<div class="form-group">
<label for="gmail">📧 Gmail Account</label>
<input id="gmail" type="email"
placeholder="Enter Gmail Account" required>
</div>

<div class="form-group">
<label for="payment">💳 Payment Method</label>
<select id="payment" required>
<option value="">Choose Payment Method</option>
<option value="eSewa">eSewa</option>
<option value="Khalti">Khalti</option>
<option value="Banking">Banking</option>
<option value="IME Pay">IME Pay</option>
</select>
</div>

<button type="submit">
🔥 REGISTER NOW
</button>

</form>

<p id="message"></p>

<div class="admin">

<h2>🔐 ADMIN PANEL</h2>

<div class="form-group">
<label for="password">Admin Password</label>
<input id="password" type="password"
placeholder="Enter Admin Password">
</div>

<button onclick="showRecords()">
VIEW ALL PLAYER RECORDS
</button>

<div id="records">

<h2>📋 ALL PLAYER RECORDS</h2>

<div class="table-box">

<table>

<thead>
<tr>
<th>No.</th>
<th>Name</th>
<th>UID</th>
<th>Place</th>
<th>Country</th>
<th>Phone</th>
<th>Gmail</th>
<th>Payment</th>
<th>Action</th>
</tr>
</thead>

<tbody id="playerTable"></tbody>

</table>

</div>

<p id="total"></p>

</div>
</div>

<div class="footer">
FREE FIRE ESPORTS TOURNAMENT 🔥
</div>

</div>

<script>

const ADMIN_PASSWORD = "9708";

function getPlayers() {
    try {
        const data = JSON.parse(
            localStorage.getItem("ffPlayers") || "[]"
        );

        return Array.isArray(data) ? data : [];

    } catch {
        return [];
    }
}

// PLAYER REGISTRATION

document.getElementById("playerForm")
.addEventListener("submit", function(e) {

    e.preventDefault();

    const player = {
        name: document.getElementById("name").value.trim(),
        uid: document.getElementById("uid").value.trim(),
        place: document.getElementById("place").value.trim(),
        country: document.getElementById("country").value,
        phone: document.getElementById("phone").value.trim(),
        gmail: document.getElementById("gmail").value.trim(),
        payment: document.getElementById("payment").value
    };

    const players = getPlayers();

    players.push(player);

    try {
        localStorage.setItem(
            "ffPlayers",
            JSON.stringify(players)
        );

        document.getElementById("message").textContent =
            "✅ Registration Successful!";

        this.reset();

        if (
            document.getElementById("records").style.display
            === "block"
        ) {
            displayPlayers();
        }

    } catch (error) {

        document.getElementById("message").textContent =
            "Storage error! Please check browser storage.";

    }

});

// ADMIN LOGIN

function showRecords() {

    const password =
        document.getElementById("password").value;

    if(password !== ADMIN_PASSWORD) {

        alert("❌ Wrong Admin Password!");

        return;
    }

    document.getElementById("records").style.display =
        "block";

    displayPlayers();
}

// DISPLAY PLAYER RECORDS

function displayPlayers() {

    const players = getPlayers();

    const table =
        document.getElementById("playerTable");

    table.replaceChildren();

    players.forEach((player,index) => {

        const row = document.createElement("tr");

        [
            index + 1,
            player.name,
            player.uid,
            player.place,
            player.country || "",
            player.phone,
            player.gmail,
            player.payment || ""
        ].forEach(value => {

            const cell = document.createElement("td");

            cell.textContent = value;

            row.appendChild(cell);

        });

        // DELETE BUTTON

        const actionCell = document.createElement("td");

        const deleteBtn =
            document.createElement("button");

        deleteBtn.textContent = "🗑 DELETE";

        deleteBtn.className = "delete-btn";

        deleteBtn.onclick = function() {

            if (
                !confirm(
                    "Are you sure you want to delete this player?"
                )
            ) {
                return;
            }

            const updatedPlayers = getPlayers();

            updatedPlayers.splice(index,1);

            localStorage.setItem(
                "ffPlayers",
                JSON.stringify(updatedPlayers)
            );

            displayPlayers();

        };

        actionCell.appendChild(deleteBtn);

        row.appendChild(actionCell);

        table.appendChild(row);

    });

    document.getElementById("total").textContent =
        "Total Registered Players: " + players.length;

}

</script>

</body>
</html>
