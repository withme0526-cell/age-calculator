# age-calculator
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>矯齡計算器</title>

<style>
  body {
    font-family: -apple-system, BlinkMacSystemFont, sans-serif;
    background: transparent;
    padding: 10px;
  }

  .card {
    border-radius: 16px;
    padding: 15px;
    background: #f8f8f8;
  }

  h3 {
    margin-bottom: 10px;
  }

  input {
    padding: 8px;
    border-radius: 10px;
    border: 1px solid #ddd;
    width: 100%;
    margin-bottom: 10px;
  }

  .result {
    margin-top: 10px;
    font-size: 16px;
    font-weight: bold;
  }
</style>
</head>

<body>

<div class="card">
  <h3>👶 矯齡計算器</h3>

  出生日期：
  <input type="date" id="birth">

  早產週數：
  <input type="number" id="preterm" placeholder="例如 32">

  <div class="result" id="output"></div>
</div>

<script>
document.getElementById("birth").addEventListener("input", calculate);
document.getElementById("preterm").addEventListener("input", calculate);

function calculate() {
  const birthInput = document.getElementById("birth").value;
  if (!birthInput) return;

  const birth = new Date(birthInput);
  const preterm = parseInt(document.getElementById("preterm").value || 40);
  const today = new Date();

  const diffDays = (today - birth) / (1000 * 60 * 60 * 24);

  const correctionDays = (40 - preterm) * 7;
  const correctedBirth = new Date(birth);
  correctedBirth.setDate(correctedBirth.getDate() + correctionDays);

  const correctedDays = (today - correctedBirth) / (1000 * 60 * 60 * 24);

  function formatAge(days) {
    const y = Math.floor(days / 365);
    const m = Math.floor((days % 365) / 30);
    return y + "y" + m + "m";
  }

  const actual = formatAge(diffDays);
  const corrected = formatAge(correctedDays);

  document.getElementById("output").innerHTML =
    "實際 " + actual + " ｜ 矯齡 " + corrected;
}
</script>

</body>
</html>
