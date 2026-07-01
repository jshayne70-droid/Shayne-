<!DOCTYPE html>
<html>
<head>
<title>Smart Allowance Budget Planner</title>

<style>
body{
    font-family:Arial,sans-serif;
    background:#eef7f0;
    margin:40px;
}

.container{
    max-width:700px;
    margin:auto;
    background:white;
    padding:20px;
    border-radius:10px;
    box-shadow:0 0 10px gray;
}

h1,h2{
    color:#2E8B57;
}

table{
    width:100%;
    border-collapse:collapse;
}

th,td{
    border:1px solid #ccc;
    padding:10px;
    text-align:center;
}

th{
    background:#90EE90;
}

.tip{
    background:#f4fff4;
    padding:10px;
    margin:10px 0;
    border-left:5px solid green;
}

input{
    width:200px;
    padding:8px;
    font-size:16px;
}

button{
    padding:10px 20px;
    background:green;
    color:white;
    border:none;
    cursor:pointer;
    margin-top:10px;
    font-size:16px;
}

button:hover{
    background:darkgreen;
}

#results{
    margin-top:20px;
    font-weight:bold;
}
</style>

<script>
function calculateBudget(){

let allowance = parseFloat(document.getElementById("allowance").value);

if(isNaN(allowance) || allowance<=0){
    alert("Please enter a valid allowance.");
    return;
}

let needs = allowance * 0.50;
let savings = allowance * 0.30;
let wants = allowance * 0.20;

document.getElementById("results").innerHTML =
"<h3>Your Suggested Budget</h3>" +
"<p>Needs: $" + needs.toFixed(2) + "</p>" +
"<p>Savings: $" + savings.toFixed(2) + "</p>" +
"<p>Entertainment/Wants: $" + wants.toFixed(2) + "</p>";

}
</script>

</head>

<body>

<div class="container">

<h1>Smart Allowance Budget Planner</h1>

<p>Managing your allowance wisely helps you save money and avoid overspending.</p>

<h2>Budget Calculator</h2>

<p>Enter your monthly allowance:</p>

<input type="number" id="allowance" placeholder="Enter amount">

<br><br>

<button onclick="calculateBudget()">Calculate Budget</button>

<div id="results"></div>

<h2>Budgeting Tips</h2>

<div class="tip">✔ Save money before spending it.</div>
<div class="tip">✔ Track all your expenses.</div>
<div class="tip">✔ Separate needs from wants.</div>
<div class="tip">✔ Keep an emergency fund.</div>
<div class="tip">✔ Review your budget every month.</div>

</div>

</body>
</html>
