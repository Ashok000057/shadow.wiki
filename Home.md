Welcome to the shadow wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Snake Game</title>
  <style>
    body {
      background: #111;
      color: #fff;
      font-family: Arial, sans-serif;
      text-align: center;
    }
    canvas {
      border: 2px solid #fff;
      background-color: #000;
      margin-top: 20px;
    }
    #menu {
      margin-top: 20px;
    }
    button {
      padding: 10px 20px;
      margin: 10px;
      font-size: 16px;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <h1>Snake Game</h1>
  <div id="menu">
    <button onclick="startGame(100)">Easy</button>
    <button onclick="startGame(70)">Moderate</button>
    <button onclick="startGame(40)">Hard</button>
  </div>

  <canvas id="game" width="400" height="400"></canvas>
  <h2 id="score">Score: 0</h2>

  <script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');
    const scoreDisplay = document.getElementById('score');

    const box = 20;
    const rows = canvas.width / box;
    let snake = [];
    let food;
    let direction;
    let score;
    let gameInterval;

    function startGame(speed) {
      snake = [{ x: 9 * box, y: 9 * box }];
      direction = null;
      score = 0;
      food = spawnFood();
      clearInterval(gameInterval);
      gameInterval = setInterval(gameLoop, speed);
      scoreDisplay.textContent = 'Score: 0';
    }

    function spawnFood() {
      let foodPos;
      do {
        foodPos = {
          x: Math.floor(Math.random() * rows) * box,
          y: Math.floor(Math.random() * rows) * box
        };
      } while (snake.some(segment => segment.x === foodPos.x && segment.y === foodPos.y));
      return foodPos;
    }

    document.addEventListener('keydown', e => {
      if (e.key === 'ArrowLeft' && direction !== 'RIGHT') direction = 'LEFT';
      else if (e.key === 'ArrowRight' && direction !== 'LEFT') direction = 'RIGHT';
      else if (e.key === 'ArrowUp' && direction !== 'DOWN') direction = 'UP';
      else if (e.key === 'ArrowDown' && direction !== 'UP') direction = 'DOWN';
    });

    function gameLoop() {
      const head = { ...snake[0] };

      if (direction === 'LEFT') head.x -= box;
      if (direction === 'RIGHT') head.x += box;
      if (direction === 'UP') head.y -= box;
      if (direction === 'DOWN') head.y += box;

      // Wall collision
      if (
        head.x < 0 || head.x >= canvas.width ||
        head.y < 0 || head.y >= canvas.height
      ) {
        alert('Game Over! Final Score: ' + score);
        clearInterval(gameInterval);
        return;
      }

      // Self collision
      if (snake.some(segment => segment.x === head.x && segment.y === head.y)) {
        alert('Game Over! Final Score: ' + score);
        clearInterval(gameInterval);
        return;
      }

      snake.unshift(head);

      // Eating food
      if (head.x === food.x && head.y === food.y) {
        score += 10;
        scoreDisplay.textContent = 'Score: ' + score;
        food = spawnFood();
      } else {
        snake.pop();
      }

      // Drawing
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Draw snake
      ctx.fillStyle = '#0f0';
      snake.forEach(segment => ctx.fillRect(segment.x, segment.y, box, box));

      // Draw food
      ctx.fillStyle = 'red';
      ctx.fillRect(food.x, food.y, box, box);
    }
  </script>
</body>
</html>
