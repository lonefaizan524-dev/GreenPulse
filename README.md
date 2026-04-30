<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GreenPulse</title>
<link rel="stylesheet" href="style.css">
</head>

<body>
<div class="container">
    <h1>🌱 GreenPulse</h1>
    <h3>Login</h3>

    <input type="text" id="username" placeholder="Enter your name">
    <button onclick="login()">Enter</button>
</div>

<script>
function login() {
    let user = document.getElementById("username").value;
    if(user.trim() !== "") {
        localStorage.setItem("user", user);
        window.location.href = "dashboard.html";
    } else {
        alert("Please enter your name");
    }
}
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GreenPulse Dashboard</title>
<link rel="stylesheet" href="style.css">
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>

<body>

<div class="container">
    <h2>Welcome, <span id="user"></span> 👋</h2>

    <input type="number" id="distance" placeholder="Distance Travelled (km)">
    
    <select id="transport">
        <option value="car">Car</option>
        <option value="bus">Bus</option>
        <option value="bike">Bike</option>
        <option value="walk">Walk</option>
    </select>

    <input type="number" id="electricity" placeholder="Electricity Used (units)">

    <select id="food">
        <option value="veg">Vegetarian</option>
        <option value="nonveg">Non-Vegetarian</option>
    </select>

    <button onclick="calculate()">Calculate</button>

    <h3 id="result"></h3>
    <p id="suggestion"></p>

    <canvas id="chart"></canvas>
</div>

<script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    background: linear-gradient(to right, #d4fc79, #96e6a1);
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

.container {
    background: white;
    padding: 25px;
    border-radius: 15px;
    width: 90%;
    max-width: 400px;
    box-shadow: 0 5px 15px rgba(0,0,0,0.2);
    text-align: center;
}

h1, h2 {
    color: #2e7d32;
}

input, select {
    width: 100%;
    padding: 10px;
    margin-top: 10px;
    border-radius: 8px;
    border: 1px solid #ccc;
}

button {
    width: 100%;
    margin-top: 15px;
    padding: 12px;
    background: #2e7d32;
    color: white;
    border: none;
    border-radius: 10px;
    cursor: pointer;
}

button:hover {
    background: #1b5e20;
}

#result {
    margin-top: 15px;
}

#suggestion {
    margin-top: 10px;
    font-weight: bold;
}
window.onload = function() {

    let user = localStorage.getItem("user");
    if(!user){
        window.location.href = "index.html";
    }

    document.getElementById("user").innerText = user;

    // Get location (optional feature)
    if(navigator.geolocation){
        navigator.geolocation.getCurrentPosition(pos => {
            console.log("Latitude:", pos.coords.latitude);
            console.log("Longitude:", pos.coords.longitude);
        });
    }
};

function calculate() {

    let d = parseFloat(document.getElementById("distance").value) || 0;
    let t = document.getElementById("transport").value;
    let e = parseFloat(document.getElementById("electricity").value) || 0;
    let f = document.getElementById("food").value;

    let factors = {
        car: 0.21,
        bus: 0.05,
        bike: 0.1,
        walk: 0
    };

    let transport = d * factors[t];
    let electricity = e * 0.82;
    let food = (f === "veg") ? 2 : 7;

    let total = transport + electricity + food;

    document.getElementById("result").innerText =
        "Total CO₂ Emission: " + total.toFixed(2) + " kg";

    // Smart suggestions
    let suggestion = "";

    if(total > 12){
        suggestion = "⚠️ High footprint! Reduce car usage and save electricity.";
    }
    else if(transport > electricity && transport > food){
        suggestion = "🚗 Try public transport or carpooling.";
    }
    else if(electricity > transport){
        suggestion = "💡 Switch to LED and reduce electricity usage.";
    }
    else{
        suggestion = "🥗 Try more plant-based meals.";
    }

    document.getElementById("suggestion").innerText = suggestion;

    drawChart(transport, electricity, food);
}

function drawChart(t, e, f) {

    let ctx = document.getElementById("chart").getContext("2d");

    new Chart(ctx, {
        type: 'pie',
        data: {
            labels: ["Transport", "Electricity", "Food"],
            datasets: [{
                data: [t, e, f]
            }]
        }
    });
}
