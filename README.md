# Online-Quiz
# Online Quiz System  A simple web-based quiz application developed using HTML, CSS, and JavaScript.  ## Features - Multiple-choice questions - Score calculation - Interactive user interface - Restart functionality  ## Technologies Used - HTML - CSS - JavaScript  

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Online Quiz System</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="quiz-container">
    <h1>Online Quiz System</h1>

    <div id="quiz">
        <h2 id="question">Question Text</h2>

        <div class="option">
            <input type="radio" name="answer" id="a" class="answer">
            <label for="a" id="a_text"></label>
        </div>

        <div class="option">
            <input type="radio" name="answer" id="b" class="answer">
            <label for="b" id="b_text"></label>
        </div>

        <div class="option">
            <input type="radio" name="answer" id="c" class="answer">
            <label for="c" id="c_text"></label>
        </div>

        <div class="option">
            <input type="radio" name="answer" id="d" class="answer">
            <label for="d" id="d_text"></label>
        </div>

        <button id="submit">Next</button>
    </div>
</div>

<script src="script.js"></script>

</body>
</html>

body{
    font-family: Arial, sans-serif;
    background:#f4f4f4;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.quiz-container{
    background:white;
    width:500px;
    padding:30px;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,0.2);
}

h1{
    text-align:center;
    color:#333;
}

.option{
    margin:15px 0;
}

button{
    width:100%;
    padding:12px;
    background:#007bff;
    color:white;
    border:none;
    border-radius:5px;
    cursor:pointer;
    font-size:16px;
}

button:hover{
    background:#0056b3;
}

const quizData = [
{
    question: "Which language is used for web pages?",
    a: "HTML",
    b: "Python",
    c: "Java",
    d: "C++",
    correct: "a"
},
{
    question: "Which CSS property changes text color?",
    a: "font-size",
    b: "background",
    c: "color",
    d: "margin",
    correct: "c"
},
{
    question: "Which company developed Java?",
    a: "Microsoft",
    b: "Sun Microsystems",
    c: "Google",
    d: "Apple",
    correct: "b"
},
{
    question: "What does JS stand for?",
    a: "Java Style",
    b: "Java Source",
    c: "JavaScript",
    d: "Just Script",
    correct: "c"
},
{
    question: "Which symbol is used for comments in JavaScript?",
    a: "#",
    b: "//",
    c: "/*",
    d: "--",
    correct: "b"
}
];

const questionEl = document.getElementById("question");
const a_text = document.getElementById("a_text");
const b_text = document.getElementById("b_text");
const c_text = document.getElementById("c_text");
const d_text = document.getElementById("d_text");

const answerEls = document.querySelectorAll(".answer");
const submitBtn = document.getElementById("submit");

let currentQuiz = 0;
let score = 0;

loadQuiz();

function loadQuiz() {
    deselectAnswers();

    const currentData = quizData[currentQuiz];

    questionEl.innerText = currentData.question;
    a_text.innerText = currentData.a;
    b_text.innerText = currentData.b;
    c_text.innerText = currentData.c;
    d_text.innerText = currentData.d;
}

function deselectAnswers() {
    answerEls.forEach(answer => answer.checked = false);
}

function getSelected() {
    let answer;

    answerEls.forEach(answerEl => {
        if(answerEl.checked){
            answer = answerEl.id;
        }
    });

    return answer;
}

submitBtn.addEventListener("click", () => {
    const answer = getSelected();

    if(answer){
        if(answer === quizData[currentQuiz].correct){
            score++;
        }

        currentQuiz++;

        if(currentQuiz < quizData.length){
            loadQuiz();
        } else {
            document.getElementById("quiz").innerHTML = `
                <h2>Your Score: ${score}/${quizData.length}</h2>
                <button onclick="location.reload()">Restart Quiz</button>
            `;
        }
    }
});
