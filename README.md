# my-website.
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Тайна фиолетовой башни</title>
    <style>
        body {
            background-color: #13091f;
            color: #e6d6ff;
            font-family: Arial, sans-serif;
            text-align: center;
            padding-top: 40px;
        }
        .box {
            background-color: #211136;
            border: 2px solid #8a2be2;
            border-radius: 12px;
            width: 450px;
            margin: 0 auto;
            padding: 25px;
            box-shadow: 0 0 20px #5a189a;
        }
        h2 {
            color: #c77dff;
            margin-top: 0;
        }
        .story {
            background-color: #170b26;
            padding: 12px;
            border-radius: 8px;
            font-size: 14px;
            color: #cbb2fe;
            margin-bottom: 15px;
        }
        .word {
            font-size: 32px;
            letter-spacing: 10px;
            font-weight: bold;
            margin: 20px 0;
            color: #ffffff;
        }
        input {
            padding: 8px;
            font-size: 18px;
            width: 40px;
            text-align: center;
            border-radius: 6px;
            border: 2px solid #9d4edd;
            background-color: #13091f;
            color: white;
            text-transform: uppercase;
        }
        button {
            padding: 9px 18px;
            font-size: 16px;
            background-color: #7b2cbf;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            margin-left: 8px;
        }
        button:hover {
            background-color: #9d4edd;
        }
        .info {
            margin-top: 15px;
            font-size: 15px;
        }
        #msg {
            margin-top: 15px;
            font-weight: bold;
            color: #ff758f;
            min-height: 20px;
        }
    </style>
</head>
<body>

<div class="box">
    <h2>Тайна Фиолетовой Башни</h2>
    
    <div class="story" id="story">
        Ты вошёл в старую башню мага. Чтобы открыть дверь на следующий этаж, нужно отгадать магическое слово!
    </div>

    <div id="hint" style="color: #e0aaff; font-style: italic;"></div>

    <div class="word" id="word-line">_ _ _ _</div>

    <div>
        <input type="text" id="letter-input" maxlength="1">
        <button onclick="checkLetter()">Проверить</button>
    </div>

    <div class="info">
        Осталось попыток: <b id="tries" style="color: #ff4d6d;">6</b>
    </div>

    <div id="msg"></div>
    <button id="next-btn" onclick="nextLevel()" style="display: none; margin: 15px auto 0;">Дальше</button>
</div>

<script>
    // Список слов, сюжета и подсказок
    var words = ["КРИСТАЛЛ", "ПОРТАЛ", "ЗВЕЗДА"];
    var stories = [
        "Этаж 1: Дверь заперта магическим замком. На стене видна древняя надпись.",
        "Этаж 2: Ты поднялся выше. В центре комнаты парит фиолетовый туман.",
        "Этаж 3: Вершина башни! Осталась последняя загадка хранителя."
    ];
    var hints = [
        "Подсказка: Светится в темноте и хранит магию.",
        "Подсказка: Дверь в другой мир.",
        "Подсказка: Ярко горит в ночном небе."
    ];

    var level = 0;
    var secret = "";
    var answer = [];
    var tries = 6;

    function startGame() {
        secret = words[level];
        answer = [];
        tries = 6;

        // Заполняем слово прочерками
        for (var i = 0; i < secret.length; i++) {
            answer.push("_");
        }

        document.getElementById("story").innerText = stories[level];
        document.getElementById("hint").innerText = hints[level];
        document.getElementById("tries").innerText = tries;
        document.getElementById("msg").innerText = "";
        document.getElementById("next-btn").style.display = "none";
        updateWord();
    }

    function updateWord() {
        document.getElementById("word-line").innerText = answer.join(" ");
    }

    function checkLetter() {
        var input = document.getElementById("letter-input");
        var letter = input.value.toUpperCase();
        input.value = ""; // очищаем поле ввода

        if (letter == "" || tries <= 0) {
            return;
        }

        var found = false;
        // Проверяем, есть ли буква в слове
        for (var i = 0; i < secret.length; i++) {
            if (secret[i] == letter) {
                answer[i] = letter;
                found = true;
            }
        }

        if (found == true) {
            document.getElementById("msg").style.color = "#80ffdb";
            document.getElementById("msg").innerText = "Верно! Есть такая буква.";
        } else {
            tries = tries - 1;
            document.getElementById("tries").innerText = tries;
            document.getElementById("msg").style.color = "#ff758f";
            document.getElementById("msg").innerText = "Нет такой буквы!";
        }

        updateWord();

        // Проверка на победу
        if (answer.join("") == secret) {
            document.getElementById("msg").style.color = "#80ffdb";
            document.getElementById("msg").innerText = "Отлично! Дверь открыта!";
            document.getElementById("next-btn").style.display = "block";
        }

        // Проверка на проигрыш
        if (tries == 0) {
            document.getElementById("msg").innerText = "Попытки кончились! Слово было: " + secret;
            document.getElementById("next-btn").innerText = "Заново";
            document.getElementById("next-btn").style.display = "block";
        }
    }

    function nextLevel() {
        if (tries > 0) {
            level = level + 1;
            if (level >= words.length) {
                level = 0; // если прошёл все этажи, начинаем сначала
            }
        }
        document.getElementById("next-btn").innerText = "Дальше";
        startGame();
    }

    // Запуск при открытии страницы
    startGame();
</script>

</body>
</html>

