# game-website
Simple browser game
<!DOCTYPE html>
<html>
<head>
  <title>My Game Website</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      text-align: center;
      font-family: Arial, sans-serif;
      background: #111;
      color: #fff;
    }
    button {
      font-size: 22px;
      padding: 15px 30px;
      margin-top: 20px;
      border: none;
      border-radius: 10px;
      background: #00c853;
      color: white;
    }
  </style>
</head>
<body>

  <h1>Click Game 🎮</h1>
  <p>Score: <span id="score">0</span></p>
  <button onclick="play()">CLICK ME</button>

  <script>
    let score = 0;
    function play() {
      score++;
      document.getElementById("score").innerText = score;
    }
  </script>

</body>
</html>
