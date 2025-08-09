<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <title>Kuiz Adab</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 700px;
            margin: auto;
            background: #f7f7f7;
            padding: 20px;
        }
        h1 {
            text-align: center;
            color: #333;
        }
        .question {
            margin-bottom: 15px;
            padding: 10px;
            background: white;
            border-radius: 5px;
        }
        button {
            background: #4CAF50;
            color: white;
            padding: 10px;
            border: none;
            margin-top: 10px;
            cursor: pointer;
            border-radius: 5px;
        }
        button:hover {
            background: #45a049;
        }
        .result {
            margin-top: 20px;
            font-weight: bold;
        }
        .wrong {
            background: #ffe6e6;
            border-left: 5px solid red;
            padding: 10px;
            margin-top: 5px;
        }
        .correct-answer {
            color: green;
            font-weight: bold;
        }
    </style>
</head>
<body>

<h1>Kuiz Adab</h1>

<form id="quizForm">
    <div class="question">
        <p>1. Mengucapkan salam ketika berjumpa merupakan adab dalam kalangan:</p>
        <input type="radio" name="q1" value="a"> Individu<br>
        <input type="radio" name="q1" value="b"> Keluarga<br>
        <input type="radio" name="q1" value="c"> Masyarakat<br>
    </div>

    <div class="question">
        <p>2. Membantu ibu bapa di rumah adalah contoh adab dalam kalangan:</p>
        <input type="radio" name="q2" value="a"> Individu<br>
        <input type="radio" name="q2" value="b"> Keluarga<br>
        <input type="radio" name="q2" value="c"> Masyarakat<br>
    </div>

    <div class="question">
        <p>3. Tidak membuang sampah merata-rata di tempat awam adalah adab dalam kalangan:</p>
        <input type="radio" name="q3" value="a"> Individu<br>
        <input type="radio" name="q3" value="b"> Keluarga<br>
        <input type="radio" name="q3" value="c"> Masyarakat<br>
    </div>

    <div class="question">
        <p>4. Menggunakan kata-kata yang sopan ketika berbicara ialah adab dalam kalangan:</p>
        <input type="radio" name="q4" value="a"> Individu<br>
        <input type="radio" name="q4" value="b"> Keluarga<br>
        <input type="radio" name="q4" value="c"> Semua jawapan di atas<br>
    </div>

    <div class="question">
        <p>5. Memberi salam kepada jiran sebelum masuk ke rumah mereka ialah adab dalam kalangan:</p>
        <input type="radio" name="q5" value="a"> Individu<br>
        <input type="radio" name="q5" value="b"> Keluarga<br>
        <input type="radio" name="q5" value="c"> Masyarakat<br>
    </div>

    <button type="button" onclick="checkAnswers()">Semak Jawapan</button>
</form>

<div class="result" id="result"></div>

<script>
    function checkAnswers() {
        let score = 0;
        let total = 5;
        let feedback = "";

        let answers = {
            q1: "c",
            q2: "b",
            q3: "c",
            q4: "c",
            q5: "c"
        };

        for (let i = 1; i <= total; i++) {
            let q = document.querySelector(`input[name="q${i}"]:checked`);
            if (q && q.value === answers[`q${i}`]) {
                score++;
            } else {
                let correctText = document.querySelector(`input[name="q${i}"][value="${answers[`q${i}`]}"]`).nextSibling.textContent.trim();
                feedback += `
                    <div class="wrong">
                        <strong>Soalan ${i}:</strong> Jawapan anda salah.<br>
                        Jawapan betul: <span class="correct-answer">${correctText}</span>
                    </div>
                `;
            }
        }

        document.getElementById("result").innerHTML =
            `Markah: ${score} / ${total}` + feedback;
    }
</script>

</body>
</html>
