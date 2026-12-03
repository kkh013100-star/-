
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>낱말의 기본형 알기 - 짝찾기 게임</title>
<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 25px 15px;
  font-family: "Malgun Gothic", sans-serif;
  background: #f1f5ff;
  color: #26334d;
  text-align: center;
}

h1 {
  color: #4257a8;
  font-size: 32px;
  margin-bottom: 10px;
}

.subtitle {
  font-size: 18px;
  margin-bottom: 22px;
}

.info {
  display: flex;
  justify-content: center;
  gap: 15px;
  flex-wrap: wrap;
  margin-bottom: 20px;
}

.info span {
  background: white;
  padding: 12px 22px;
  border-radius: 15px;
  font-size: 18px;
  font-weight: bold;
  box-shadow: 0 3px 8px #ccd5ed;
}

#game {
  display: grid;
  grid-template-columns: repeat(6, minmax(0, 1fr));
  gap: 12px;
  max-width: 850px;
  margin: 0 auto;
}

.card {
  height: 105px;
  border: none;
  border-radius: 17px;
  background: #7189db;
  color: white;
  font-size: 23px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 5px 0 #4d62b0;
  transition: transform 0.2s, background 0.2s;
}

.card:hover:not(:disabled) {
  transform: translateY(-3px);
}

.card.open {
  background: white;
  color: #354a91;
  border: 3px solid #7189db;
  box-shadow: 0 4px 0 #d1d9f5;
}

.card.matched {
  background: #b9edcf;
  color: #237344;
  border: 3px solid #65c58c;
  box-shadow: none;
  cursor: default;
}

.card:disabled {
  cursor: default;
}

#restart {
  margin: 28px 0;
  padding: 14px 32px;
  border: none;
  border-radius: 30px;
  background: #ffab52;
  color: white;
  font-size: 20px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 4px 0 #db8632;
}

#restart:hover {
  background: #f59b39;
}

#message {
  min-height: 65px;
  font-size: 23px;
  font-weight: bold;
  color: #e27b36;
  margin-top: 10px;
}

@media (max-width: 600px) {
  h1 { font-size: 25px; }
  #game {
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 9px;
  }
  .card {
    height: 85px;
    font-size: 19px;
  }
}
</style>
</head>

<body>

<h1>🌟 낱말의 기본형 알기 🌟</h1>
<div class="subtitle">
  카드를 뒤집어 기본형이 같은 낱말끼리 짝을 찾아보세요!
</div>

<div class="info">
  <span>찾은 쌍: <b id="pairs">0</b> / 15</span>
  <span>뒤집은 횟수: <b id="moves">0</b></span>
</div>

<div id="game"></div>

<button id="restart" onclick="startGame()">
  🔄 다시 시작하기
</button>

<div id="message"></div>

<script>
const words = [
  ["뛰고", "뛰다"],
  ["뛰는", "뛰다"],
  ["즐겁고", "즐겁다"],
  ["즐거우니", "즐겁다"],
  ["맛있는데", "맛있다"],
  ["맛있어서", "맛있다"],
  ["보면", "보다"],
  ["보고", "보다"],
  ["높아서", "높다"],
  ["높고", "높다"],
  ["씻는데", "씻다"],
  ["씻는", "씻다"],
  ["아름답고", "아름답다"],
  ["아름답게", "아름답다"],
  ["검고", "검다"],
  ["검은", "검다"],
  ["읽어서", "읽다"],
  ["읽고", "읽다"],
  ["자고", "자다"],
  ["자면", "자다"],
  ["막으니", "막다"],
  ["막아서", "막다"],
  ["짧으니", "짧다"],
  ["짧으면", "짧다"],
  ["잡고", "잡다"],
  ["잡아서", "잡다"],
  ["매고", "매다"],
  ["매서", "매다"],
  ["벗고", "벗다"],
  ["벗어", "벗다"]
];

let selected = [];
let matched = [];
let moves = 0;
let locked = false;

function startGame() {
  selected = [];
  matched = [];
  moves = 0;
  locked = false;

  document.getElementById("moves").textContent = 0;
  document.getElementById("pairs").textContent = 0;
  document.getElementById("message").textContent = "";

  const shuffled = [...words]
    .map((word, index) => ({
      word: word[0],
      base: word[1],
      id: index
    }))
    .sort(() => Math.random() - 0.5);

  const game = document.getElementById("game");
  game.innerHTML = "";

  shuffled.forEach(item => {
    const card = document.createElement("button");
    card.className = "card";
    card.textContent = "❓";
    card.dataset.id = item.id;
    card.dataset.base = item.base;
    card.dataset.word = item.word;
    card.setAttribute("aria-label", "뒤집을 카드");
    card.onclick = () => flipCard(card);
    game.appendChild(card);
  });
}

function flipCard(card) {
  if (
    locked ||
    card.classList.contains("open") ||
    card.classList.contains("matched")
  ) return;

  card.classList.add("open");
  card.textContent = card.dataset.word;
  selected.push(card);

  if (selected.length === 2) {
    moves++;
    document.getElementById("moves").textContent = moves;

    const [first, second] = selected;

    if (first.dataset.base === second.dataset.base) {
      first.classList.add("matched");
      second.classList.add("matched");
      first.disabled = true;
      second.disabled = true;

      matched.push(first, second);

      document.getElementById("pairs").textContent =
        matched.length / 2;

      selected = [];

      if (matched.length === 30) {
        document.getElementById("message").innerHTML =
          "🎉 축하합니다! 모든 짝을 찾았어요! 🎉<br>" +
          "정말 잘했어요!";
      } else {
        document.getElementById("message").textContent =
          "👏 정답이에요! 같은 기본형의 낱말입니다.";
      }

    } else {
      locked = true;
      document.getElementById("message").textContent =
        "아쉬워요! 기본형이 달라요. 다시 도전해 보세요!";

      setTimeout(() => {
        first.classList.remove("open");
        second.classList.remove("open");
        first.textContent = "❓";
        second.textContent = "❓";
        selected = [];
        locked = false;
      }, 1000);
    }
  }
}

startGame();
</script>

</body>
</html>
# -
