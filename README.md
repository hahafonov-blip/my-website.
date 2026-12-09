# my-website.
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Тень Архива — Игра «Угадай слово»</title>
    <style>
        :root {
            --bg-dark: #0b0714;
            --card-bg: #160f29;
            --accent-purple: #9d4edd;
            --accent-glow: #c77dff;
            --text-main: #f3e8ff;
            --text-muted: #a688c7;
            --danger: #ff4d6d;
            --success: #00f5d4;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: radial-gradient(circle at top, #1f1235 0%, var(--bg-dark) 100%);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: var(--card-bg);
            border: 1px solid rgba(157, 78, 221, 0.3);
            box-shadow: 0 0 40px rgba(157, 78, 221, 0.2);
            border-radius: 16px;
            max-width: 600px;
            width: 100%;
            padding: 30px;
            text-align: center;
        }

        h1 {
            color: var(--accent-glow);
            text-shadow: 0 0 12px rgba(199, 125, 255, 0.5);
            font-size: 28px;
            margin-bottom: 10px;
            letter-spacing: 1px;
        }

        .level-badge {
            display: inline-block;
            background: rgba(157, 78, 221, 0.2);
            border: 1px solid var(--accent-purple);
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 13px;
            color: var(--accent-glow);
            margin-bottom: 20px;
        }

        .story-box {
            background: rgba(11, 7, 20, 0.6);
            border-left: 3px solid var(--accent-purple);
            padding: 15px;
            border-radius: 8px;
            font-size: 15px;
            line-height: 1.5;
            color: var(--text-muted);
            margin-bottom: 25px;
            text-align: left;
        }

        .hint {
            color: var(--accent-glow);
            font-style: italic;
            font-size: 14px;
            margin-bottom: 20px;
        }

        .word-display {
            display: flex;
            justify-content: center;
            gap: 10px;
            flex-wrap: wrap;
            margin-bottom: 25px;
        }

        .letter-slot {
            width: 42px;
            height: 50px;
            border-bottom: 3px solid var(--accent-purple);
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 26px;
            font-weight: bold;
            text-transform: uppercase;
            color: var(--text-main);
            text-shadow: 0 0 8px var(--accent-glow);
            transition: all 0.3s ease;
        }

        .stats {
            display: flex;
            justify-content: space-between;
            margin-bottom: 20px;
            font-size: 15px;
            color: var(--text-muted);
            padding: 0 10px;
        }

        .lives span {
            color: var(--danger);
            font-weight: bold;
        }

        .keyboard {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(38px, 1fr));
            gap: 8px;
            margin-bottom: 20px;
        }

        .key {
            background: rgba(157, 78, 221, 0.15);
            border: 1px solid rgba(157, 78, 221, 0.4);
            color: var(--text-main);
            padding: 10px 0;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.2s;
            text-transform: uppercase;
        }

        .key:hover:not(:disabled) {
            background: var(--accent-purple);
            box-shadow: 0 0 12px var(--accent-purple);
            transform: translateY(-2px);
        }

        .key:disabled {
            opacity: 0.3;
            cursor: not-allowed;
        }

        .key.correct {
            background: rgba(0, 245, 212, 0.2);
            border-color: var(--success);
            color: var(--success);
            opacity: 0.8;
        }

        .key.wrong {
            background: rgba(255, 77, 109, 0.2);
            border-color: var(--danger);
            color: var(--danger);
        }

        .message {
            font-size: 18px;
            font-weight: bold;
            margin-bottom: 15px;
            min-height: 24px;
        }

        .btn-action {
            background: linear-gradient(45deg, #7b2cbf, #9d4edd);
            color: white;
            border: none;
            padding: 12px 28px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            box-shadow: 0 0 15px rgba(157, 78, 221, 0.4);
            transition: 0.3s;
            display: none;
            margin: 0 auto;
        }

        .btn-action:hover {
            box-shadow: 0 0 25px var(--accent-glow);
            transform: scale(1.03);
        }
    </style>
</head>
<body>

<div class="container">
    <h1>ТЕНЬ АРХИВА</h1>
    <div class="level-badge" id="level-badge">Глава 1 из 3</div>

    <div class="story-box" id="story-text">
        Ты стоишь перед древним терминалом Забытой Цитадели. Чтобы открыть первые врата, нужно подобрать шифр, который хранители оставили в пыли веков...
    </div>

    <div class="hint" id="hint-text">Подсказка: То, что исчезает, стоит лишь зажечь свет.</div>

    <div class="stats">
        <div>Статус: <span id="status-text">Взлом системы...</span></div>
        <div class="lives">Энергия щита: <span id="lives-count">6</span></div>
    </div>

    <div class="word-display" id="word-display"></div>

    <div class="message" id="message"></div>

    <div class="keyboard" id="keyboard"></div>

    <button class="btn-action" id="next-btn" onclick="nextStage()">Продолжить путь</button>
</div>

<script>
    const levels = [
        {
            story: "Глава I: Врата Теней. Ты стоишь перед обсидиановым терминалом Забытой Цитадели. Система требует первый ключ доступа, чтобы снять блокировку.",
            hint: "Подсказка: Невидимый спутник, который следует за тобой только при свете.",
            word: "ТЕНЬ"
        },
        {
            story: "Глава II: Зал Шёпота. Врата открылись, впустив тебя в фиолетовый туман коридоров. Голограмма стража преграждает путь и задаёт новую загадку.",
            hint: "Подсказка: Кристалл или источник энергии, который никогда не гаснет в темноте.",
            word: "СВЕТОЧ"
        },
        {
            story: "Глава III: Сердце Архива. Ты добрался до главного ядра знаний. Последний барьер отделяет тебя от истины древних создателей.",
            hint: "Подсказка: Хранилище всех тайн, мыслей и закодированных данных прошлого.",
            word: "ХРОНИКА"
        }
    ];

    const alphabet = "АБВГДЕЁЖЗИЙКЛМНОПРСТУФХЦЧШЩЪЫЬЭЮЯ".split("");

    let currentLevel = 0;
    let secretWord = "";
    let guessedLetters = new Set();
    let lives = 6;
    let gameOver = false;

    const storyEl = document.getElementById("story-text");
    const hintEl = document.getElementById("hint-text");
    const levelBadgeEl = document.getElementById("level-badge");
    const wordDisplayEl = document.getElementById("word-display");
    const livesCountEl = document.getElementById("lives-count");
    const statusTextEl = document.getElementById("status-text");
    const keyboardEl = document.getElementById("keyboard");
    const messageEl = document.getElementById("message");
    const nextBtn = document.getElementById("next-btn");

    function initLevel() {
        const data = levels[currentLevel];
        secretWord = data.word;
        guessedLetters.clear();
        lives = 6;
        gameOver = false;

        levelBadgeEl.textContent = `Глава ${currentLevel + 1} из ${levels.length}`;
        storyEl.textContent = data.story;
        hintEl.textContent = data.hint;
        livesCountEl.textContent = lives;
        statusTextEl.textContent = "Взлом системы...";
        statusTextEl.style.color = "#a688c7";
        messageEl.textContent = "";
        nextBtn.style.display = "none";

        renderWord();
        renderKeyboard();
    }

    function renderWord() {
        wordDisplayEl.innerHTML = "";
        for (let letter of secretWord) {
            const slot = document.createElement("div");
            slot.className = "letter-slot";
            slot.textContent = guessedLetters.has(letter) ? letter : "";
            wordDisplayEl.appendChild(slot);
        }
    }

    function renderKeyboard() {
        keyboardEl.innerHTML = "";
        alphabet.forEach(letter => {
            const btn = document.createElement("button");
            btn.className = "key";
            btn.textContent = letter;
            btn.onclick = () => handleGuess(letter, btn);
            keyboardEl.appendChild(btn);
        });
    }

    function handleGuess(letter, btn) {
        if (gameOver || guessedLetters.has(letter)) return;

        guessedLetters.add(letter);
        btn.disabled = true;

        if (secretWord.includes(letter)) {
            btn.classList.add("correct");
            renderWord();
            checkWin();
        } else {
            btn.classList.add("wrong");
            lives--;
            livesCountEl.textContent = lives;
            checkLose();
        }
    }

    function checkWin() {
        const isWon = secretWord.split("").every(letter => guessedLetters.has(letter));
        if (isWon) {
            gameOver = true;
            statusTextEl.textContent = "Доступ разрешён";
            statusTextEl.style.color = "var(--success)";
 
