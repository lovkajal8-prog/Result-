<!DOCTYPE html>
<html>
<head>
<title>AP Intermediate Public Examination Results</title>
<style>
body{
font-family:Arial;
background:#f2f2f2;
text-align:center;
}

.box{
background:white;
width:350px;
margin:auto;
padding:20px;
margin-top:40px;
border-radius:8px;
box-shadow:0px 0px 10px gray;
}

table{
width:100%;
border-collapse:collapse;
margin-top:15px;
}

th,td{
border:1px solid #ccc;
padding:8px;
}

th{
background:#eee;
}

.fail{
color:red;
font-weight:bold;
}

button{
padding:8px 15px;
margin-top:10px;
}
</style>
</head>

<body>

<div class="box">

<h3>AP Intermediate Results 2026</h3>

<input type="text" id="ht" placeholder="Enter Hall Ticket Number">
<br>
<button onclick="check()">Get Result</button>

<div id="result"></div>

</div>

<script>

function check(){

var ht=document.getElementById("ht").value;

if(ht=="2602114800"){

document.getElementById("result").innerHTML=`

<h4>Name : Kalyanapu Rama</h4>
<p>Father : Appalanaidu</p>

<table>

<tr>
<th>Subject</th>
<th>Result</th>
</tr>

<tr>
<td>English</td>
<td class="fail">FAIL</td>
</tr>

<tr>
<td>Physics</td>
<td class="fail">FAIL</td>
</tr>

<tr>
<td>Mathematics</td>
<td class="fail">FAIL</td>
</tr>

</table>

<h3 class="fail">FINAL RESULT : FAILED</h3>

`;

}

else{

document.getElementById("result").innerHTML="<p style='color:red'>Invalid Hall Ticket Number</p>";

}

}

</script>

</body>
</html>
