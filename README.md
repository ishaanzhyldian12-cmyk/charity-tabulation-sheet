# charity-tabulation-sheet
tabulation sheet
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pageant Tabulator</title>

<style>

body{
    font-family: Arial, sans-serif;
    background:#f4f4f4;
    margin:0;
    padding:20px;
}

.container{
    max-width:1400px;
    margin:auto;
    background:white;
    padding:20px;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,0.2);
}

h1{
    text-align:center;
    color:#d63384;
}

table{
    width:100%;
    border-collapse:collapse;
    margin-top:20px;
}

th, td{
    border:1px solid #ccc;
    padding:8px;
    text-align:center;
}

th{
    background:#d63384;
    color:white;
}

input[type="number"]{
    width:70px;
    padding:5px;
}

input[type="file"]{
    width:150px;
}

img{
    width:70px;
    height:70px;
    object-fit:cover;
    border-radius:50%;
    border:2px solid #d63384;
}

button{
    margin-top:20px;
    padding:12px 20px;
    background:#d63384;
    color:white;
    border:none;
    border-radius:5px;
    cursor:pointer;
    font-size:16px;
}

button:hover{
    background:#b0256d;
}

#winner{
    margin-top:20px;
    text-align:center;
    font-size:24px;
    font-weight:bold;
    color:green;
}

</style>
</head>

<body>

<div class="container">

<h1>👑 Pageant Tabulator System 👑</h1>

<table id="scoreTable">

<thead>
<tr>
    <th>Candidate #</th>
    <th>Photo</th>
    <th>Upload Photo</th>
    <th>Swimsuit (30%)</th>
    <th>Evening Gown (30%)</th>
    <th>Q&A (40%)</th>
    <th>Final Score</th>
</tr>
</thead>

<tbody id="tableBody">
</tbody>

</table>

<button onclick="computeScores()">Compute Scores</button>

<div id="winner"></div>

</div>

<script>

const tableBody = document.getElementById("tableBody");

for(let i = 1; i <= 20; i++){

    tableBody.innerHTML += `
    <tr>

        <td>${i}</td>

        <td>
            <img id="preview${i}" src="https://via.placeholder.com/70">
        </td>

        <td>
            <input type="file" accept="image/*"
            onchange="loadImage(event, ${i})">
        </td>

        <td>
            <input type="number" class="swimsuit" min="0" max="100">
        </td>

        <td>
            <input type="number" class="gown" min="0" max="100">
        </td>

        <td>
            <input type="number" class="qa" min="0" max="100">
        </td>

        <td class="total">0.00</td>

    </tr>
    `;
}

function loadImage(event, id){

    const image = document.getElementById("preview" + id);

    image.src = URL.createObjectURL(event.target.files[0]);
}

function computeScores(){

    const rows = document.querySelectorAll("#scoreTable tbody tr");

    let highest = 0;
    let winner = "";

    rows.forEach((row, index) => {

        let swimsuit =
            parseFloat(row.querySelector(".swimsuit").value) || 0;

        let gown =
            parseFloat(row.querySelector(".gown").value) || 0;

        let qa =
            parseFloat(row.querySelector(".qa").value) || 0;

        let total =
            (swimsuit * 0.30) +
            (gown * 0.30) +
            (qa * 0.40);

        row.querySelector(".total").innerHTML =
            total.toFixed(2);

        if(total > highest){

            highest = total;
            winner = "Candidate #" + (index + 1);
        }

    });

    document.getElementById("winner").innerHTML =
        "🏆 WINNER: " + winner +
        " | FINAL SCORE: " + highest.toFixed(2);

}

</script>
