# ELCARIM-
A brain-training game designed for mental development and relaxation
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>15 Puzzle</title>
<style>
  body {
    font-family: Arial, sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100vh;
    background: #f0f0f0;
  }
  #game {
    display: grid;
    grid-template-columns: repeat(4, 80px);
    grid-template-rows: repeat(4, 80px);
    gap: 5px;
  }
  .tile {
    width: 80px;
    height: 80px;
    background: #4CAF50;
    color: white;
    font-size: 24px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    border-radius: 8px;
    user-select: none;
  }
  .empty {
    background: #ccc;
    cursor: default;
  }
  #shuffleBtn {
    margin-top: 20px;
    padding: 10px 20px;
    font-size: 16px;
  }
</style>
</head>
<body>

<h1>15 Puzzle</h1>
<div id="game"></div>
<button id="shuffleBtn">Перемешать</button>

<script>
  const game = document.getElementById('game');
  let tiles = [];

  // Создаём плитки
  function createTiles() {
    tiles = [];
    for (let i = 1; i <= 15; i++) {
      tiles.push(i);
    }
    tiles.push(null); // пустая плитка
  }

  // Отображаем плитки
  function drawTiles() {
    game.innerHTML = '';
    tiles.forEach((num, index) => {
      const tile = document.createElement('div');
      tile.classList.add('tile');
      if (num === null) {
        tile.classList.add('empty');
      } else {
        tile.textContent = num;
        tile.onclick = () => moveTile(index);
      }
      game.appendChild(tile);
    });
  }

  // Проверяем, можно ли переместить плитку
  function moveTile(index) {
    const emptyIndex = tiles.indexOf(null);
    const rowEmpty = Math.floor(emptyIndex / 4);
    const colEmpty = emptyIndex % 4;
    const rowTile = Math.floor(index / 4);
    const colTile = index % 4;

    const isAdjacent = (Math.abs(rowEmpty - rowTile) + Math.abs(colEmpty - colTile)) === 1;
    if (isAdjacent) {
      [tiles[emptyIndex], tiles[index]] = [tiles[index], tiles[emptyIndex]];
      drawTiles();
      checkWin();
    }
  }

  // Перемешивание плиток
  function shuffleTiles() {
    do {
      for (let i = tiles.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [tiles[i], tiles[j]] = [tiles[j], tiles[i]];
      }
    } while (!isSolvable(tiles));
    drawTiles();
  }

  // Проверка, можно ли решить
  function isSolvable(arr) {
    let invCount = 0;
    const array = arr.filter(n => n !== null);
    for (let i = 0; i < array.length; i++) {
      for (let j = i + 1; j < array.length; j++) {
        if (array[i] > array[j]) invCount++;
      }
    }
    const emptyRow = Math.floor(arr.indexOf(null) / 4) + 1;
    return (invCount + emptyRow) % 2 === 0;
  }

  // Проверка победы
  function checkWin() {
    for (let i = 0; i < 15; i++) {
      if (tiles[i] !== i + 1) return;
    }
    alert('Поздравляю! Вы собрали 15 Puzzle!');
  }

  // Инициализация игры
  createTiles();
  drawTiles();

  document.getElementById('shuffleBtn').onclick = shuffleTiles;
</script>

</body>
</html>
