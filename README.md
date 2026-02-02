# Samriddhi-Jii-Proposal-
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Samriddhi Jii ❤️</title>
<style>
body{
  margin:0;
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  background:linear-gradient(135deg,#ff9a9e,#fad0c4);
  font-family:sans-serif;
}
.card{
  background:white;
  padding:25px;
  border-radius:18px;
  text-align:center;
  width:90%;
  max-width:360px;
  box-shadow:0 15px 40px rgba(0,0,0,0.2);
}
h1{color:#ff4d6d;}
button{
  padding:12px 20px;
  border:none;
  border-radius:25px;
  background:#ff4d6d;
  color:white;
  font-size:16px;
}
</style>
</head>
<body>

<div class="card" id="box">
  <h1>Hey Samriddhi Jii 🌸</h1>
  <p>Tumse dil se kuch batana tha 💖</p>
  <button onclick="next()">Click karo babyy 🥰</button>
</div>

<script>
function next(){
  document.getElementById("box").innerHTML = `
    <h1>I Love You ❤️</h1>
    <p>
      Samriddhi Jii,<br>
      kya tum meri wifey banaogi?<br><br>
      — Tumhara Harshu 🥹
    </p>
  `;
}
</script>

</body>
</html>
