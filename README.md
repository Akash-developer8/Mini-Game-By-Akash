<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simple Pong</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <div class="game-container">
    <h1>Simple Pong</h1>

    <div class="scoreboard">
      <div class="player-score">Player: <span id="playerScore">0</span></div>
      <div class="computer-score">Computer: <span id="computerScore">0</span></div>
    </div>

    <canvas id="gameCanvas" width="800" height="500"></canvas>

    <div class="controls">
      Controls: Move paddle with mouse or use Arrow Up / Arrow Down keys.
    </div>

    <div class="footer">
      <button id="restartBtn">Restart</button>
      <label><input type="checkbox" id="slowMotion"> Slow motion (for testing)</label>
    </div>
  </div>

  <script src="script.js"></script>
</body>
</html>
