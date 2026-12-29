# S.H.W-DOBAK

<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>S.H.W OX 퀴즈</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f1f4f9;
    color: #263449;
}

header {
    background: #263f70;
    color: white;
    text-align: center;
    padding: 25px;
}

header h1 {
    margin: 0;
}

.container {
    max-width: 700px;
    margin: 25px auto;
    padding: 20px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 15px;
    margin-bottom: 20px;
    box-shadow: 0 3px 12px #00000012;
}

.stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
    text-align: center;
}

.stat {
    background: #edf2fa;
    padding: 15px 5px;
    border-radius: 10px;
}

.stat strong {
    display: block;
    font-size: 22px;
    margin-top: 8px;
}

#question {
    font-size: 23px;
    font-weight: bold;
    text-align: center;
    min-height: 90px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.buttons {
    display: flex;
    gap: 15px;
    margin-top: 20px;
}

button {
    border: none;
    border-radius: 10px;
    padding: 14px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
}

.answer-btn {
    flex: 1;
    color: white;
    font-size: 28px;
    padding: 25px;
}

.o-btn {
    background: #3478db;
}

.x-btn {
    background: #e05252;
}

button:disabled {
    opacity: 0.45;
    cursor: not-allowed;
}

.main-btn {
    width: 100%;
    background: #263f70;
    color: white;
    margin-top: 12px;
}

.secondary-btn {
    background: #e7edf6;
    color: #263449;
}

.hidden {
    display: none !important;
}

#result {
    text-align: center;
    font-size: 17px;
    line-height: 1.7;
    margin-top: 20px;
    white-space: pre-line;
}

input, select, textarea {
    width: 100%;
    padding: 12px;
    margin: 8px 0 15px;
    border: 1px solid #ccd4e0;
    border-radius: 8px;
    font-size: 15px;
}

textarea {
    min-height: 80px;
    resize: vertical;
}

.problem-item {
    border: 1px solid #dce2ec;
    padding: 15px;
    border-radius: 10px;
    margin-top: 12px;
}

.problem-item button {
    margin: 5px 5px 0 0;
}

.small {
    color: #6c7789;
    font-size: 13px;
}

footer {
    text-align: center;
    color: #7b8493;
    padding: 25px;
}

@media(max-width: 500px) {
    .container {
        padding: 12px;
    }

    .card {
        padding: 18px;
    }

    .stat strong {
        font-size: 18px;
    }
}
</style>
</head>

<body>

<header>
    <h1>S.H.W OX 퀴즈</h1>
    <p>OX 퀴즈에 도전해 보세요!</p>
</header>

<div class="container">

    <!-- 게임 통계 -->
    <div class="card">
        <div class="stats">
            <div class="stat">
                게임머니
                <strong id="money">1,000G</strong>
            </div>
            <div class="stat">
                정답
                <strong id="correct">0</strong>
            </div>
            <div class="stat">
                정답률
                <strong id="accuracy">0%</strong>
            </div>
        </div>
    </div>

    <!-- 게임 화면 -->
    <div class="card">
        <p style="text-align:center;color:#6c7789;">
            QUESTION
        </p>

        <div id="question">
            게임을 시작하세요!
        </div>

        <div class="buttons">
            <button class="answer-btn o-btn"
                id="oBtn" onclick="answer(true)" disabled>
                O
            </button>

            <button class="answer-btn x-btn"
                id="xBtn" onclick="answer(false)" disabled>
                X
            </button>
        </div>

        <div id="result">
            시작 버튼을 눌러 퀴즈를 시작하세요.
        </div>

        <button class="main-btn" id="startBtn"
            onclick="startGame()">
            게임 시작
        </button>

        <button class="main-btn hidden" id="nextBtn"
            onclick="nextQuestion()">
            다음 문제
        </button>
    </div>

    <!-- 관리자 -->
    <div class="card">
        <h3>관리자 메뉴</h3>
        <p class="small">
            관리자 로그인 후 문제를 추가하거나 수정할 수 있습니다.
        </p>

        <button class="main-btn secondary-btn"
            onclick="showAdmin()">
            관리자 메뉴 열기
        </button>
    </div>

    <!-- 관리자 로그인 -->
    <div class="card hidden" id="adminLogin">
        <h3 id="loginTitle">관리자 비밀번호</h3>

        <input type="password" id="adminPassword"
            placeholder="비밀번호 입력">

        <button class="main-btn" onclick="loginAdmin()">
            확인
        </button>

        <button class="main-btn secondary-btn"
            onclick="closeAdmin()">
            닫기
        </button>
    </div>

    <!-- 관리자 페이지 -->
    <div class="card hidden" id="adminPanel">

        <h2>문제 관리</h2>

        <h3>문제 추가 / 수정</h3>

        <input type="hidden" id="editIndex" value="-1">

        <label>문제 내용</label>
        <textarea id="newQuestion"
            placeholder="문제를 입력하세요."></textarea>

        <label>정답</label>
        <select id="newAnswer">
            <option value="true">O</option>
            <option value="false">X</option>
        </select>

        <label>해설</label>
        <textarea id="newExplanation"
            placeholder="정답 해설을 입력하세요."></textarea>

        <button class="main-btn" onclick="saveQuestion()">
            문제 저장
        </button>

        <button class="main-btn secondary-btn"
            onclick="resetForm()">
            입력 초기화
        </button>

        <hr style="margin:25px 0;border:0;border-top:1px solid #ddd;">

        <h3>등록된 문제 목록</h3>
        <div id="problemList"></div>

        <hr style="margin:25px 0;border:0;border-top:1px solid #ddd;">

        <h3>관리자 비밀번호 변경</h3>

        <input type="password" id="oldPassword"
            placeholder="현재 비밀번호">

        <input type="password" id="newPassword"
            placeholder="새 비밀번호">

        <button class="main-btn" onclick="changePassword()">
            비밀번호 변경
        </button>

        <button class="main-btn secondary-btn"
            onclick="logoutAdmin()">
            관리자 로그아웃
        </button>
    </div>

</div>

<footer>
    S.H.W OX QUIZ
</footer>

<script>

// ============================
// 기본 데이터
// ============================

let questions = JSON.parse(
    localStorage.getItem("shw_questions")
) || [
    {
        q: "S.H.W OX 퀴즈에 오신 것을 환영합니다.",
        a: true,
        e: "기본 안내 문제입니다. 관리자 메뉴에서 문제를 추가하세요."
    }
];

let money = Number(
    localStorage.getItem("shw_money") ?? 1000
);

let total = Number(
    localStorage.getItem("shw_total") ?? 0
);

let correct = Number(
    localStorage.getItem("shw_correct") ?? 0
);

let adminPassword = localStorage.getItem("shw_admin_password");

let current = null;
let answered = false;
let usedQuestions = [];

// ============================
// 데이터 저장
// ============================

function saveGame() {
    localStorage.setItem("shw_questions",
        JSON.stringify(questions));

    localStorage.setItem("shw_money", money);
    localStorage.setItem("shw_total", total);
    localStorage.setItem("shw_correct", correct);
    updateStats();
}

function updateStats() {
    document.getElementById("money").textContent =
        money.toLocaleString() + "G";

    document.getElementById("correct").textContent =
        correct;

    let accuracy = total === 0
        ? 0
        : Math.round(correct / total * 100);

    document.getElementById("accuracy").textContent =
        accuracy + "%";
}

// ============================
// 게임 진행
// ============================

function startGame() {
    if (questions.length === 0) {
        alert("등록된 문제가 없습니다.");
        return;
    }

    usedQuestions = [];

    document.getElementById("startBtn")
        .classList.add("hidden");

    nextQuestion();
}

function nextQuestion() {
    if (questions.length === 0) return;

    // 모든 문제를 풀면 다시 섞어서 출제
    if (usedQuestions.length >= questions.length) {
        usedQuestions = [];
    }

    let available = questions
        .map((q, i) => i)
        .filter(i => !usedQuestions.includes(i));

    let randomIndex = available[
        Math.floor(Math.random() * available.length)
    ];

    usedQuestions.push(randomIndex);

    current = questions[randomIndex];
    answered = false;

    document.getElementById("question").textContent =
        current.q;

    document.getElementById("result").textContent = "";

    document.getElementById("oBtn").disabled = false;
    document.getElementById("xBtn").disabled = false;

    document.getElementById("nextBtn")
        .classList.add("hidden");
}

function answer(choice) {
    if (answered || !current) return;

    answered = true;
    total++;

    document.getElementById("oBtn").disabled = true;
    document.getElementById("xBtn").disabled = true;

    if (choice === current.a) {
        correct++;
        money += 200;

        document.getElementById("result").textContent =
            "🎉 정답! 보상 +200G\n" + current.e;

    } else {
        document.getElementById("result").textContent =
            "❌ 오답! 보상 0G\n정답은 " +
            (current.a ? "O" : "X") +
            "입니다.\n" + current.e;
    }

    document.getElementById("nextBtn")
        .classList.remove("hidden");

    saveGame();
}

// ============================
// 관리자 기능
// ============================

function showAdmin() {
    document.getElementById("adminLogin")
        .classList.remove("hidden");

    document.getElementById("adminPassword").value = "";

    if (!adminPassword) {
        document.getElementById("loginTitle").textContent =
            "관리자 비밀번호 최초 설정";

    } else {
        document.getElementById("loginTitle").textContent =
            "관리자 로그인";
    }
}

function closeAdmin() {
    document.getElementById("adminLogin")
        .classList.add("hidden");
}

function loginAdmin() {
    let input = document.getElementById("adminPassword").value;

    if (!input) {
        alert("비밀번호를 입력하세요.");
        return;
    }

    if (!adminPassword) {
        adminPassword = input;

        localStorage.setItem(
            "shw_admin_password",
            adminPassword
        );

        alert("관리자 비밀번호가 설정되었습니다.");

    } else if (input !== adminPassword) {
        alert("비밀번호가 틀렸습니다.");
        return;
    }

    closeAdmin();

    document.getElementById("adminPanel")
        .classList.remove("hidden");

    renderProblems();
}

// ============================
// 문제 추가 및 수정
// ============================

function saveQuestion() {
    let q = document.getElementById("newQuestion")
        .value.trim();

    let a = document.getElementById("newAnswer")
        .value === "true";

    let e = document.getElementById("newExplanation")
        .value.trim();

    let editIndex = Number(
        document.getElementById("editIndex").value
    );

    if (!q) {
        alert("문제 내용을 입력하세요.");
        return;
    }

    let newItem = {
        q: q,
        a: a,
        e: e || "해설이 없습니다."
    };

    if (editIndex === -1) {
        questions.push(newItem);
        alert("문제가 추가되었습니다.");

    } else {
        questions[editIndex] = newItem;
        alert("문제가 수정되었습니다.");
    }

    saveGame();
    resetForm();
    renderProblems();
}

function resetForm() {
    document.getElementById("editIndex").value = -1;
    document.getElementById("newQuestion").value = "";
    document.getElementById("newAnswer").value = "true";
    document.getElementById("newExplanation").value = "";
}

function editQuestion(index) {
    let q = questions[index];

    document.getElementById("editIndex").value = index;
    document.getElementById("newQuestion").value = q.q;
    document.getElementById("newAnswer").value =
        String(q.a);

    document.getElementById("newExplanation").value = q.e;

    window.scrollTo({
        top: document.getElementById("adminPanel").offsetTop,
        behavior: "smooth"
    });
}

function deleteQuestion(index) {
    if (!confirm("이 문제를 삭제하시겠습니까?")) return;

    questions.splice(index, 1);

    usedQuestions = [];

    saveGame();
    renderProblems();
}

// ============================
// 문제 목록 표시
// ============================

function renderProblems() {
    let list = document.getElementById("problemList");

    list.innerHTML = "";

    if (questions.length === 0) {
        list.textContent = "등록된 문제가 없습니다.";
        return;
    }

    questions.forEach((q, i) => {
        let item = document.createElement("div");
        item.className = "problem-item";

        let title = document.createElement("strong");
        title.textContent = (i + 1) + ". " + q.q;

        let answerText = document.createElement("p");
        answerText.textContent =
            "정답: " + (q.a ? "O" : "X");

        let editButton = document.createElement("button");
        editButton.textContent = "수정";
        editButton.className = "secondary-btn";
        editButton.onclick = () => editQuestion(i);

        let deleteButton = document.createElement("button");
        deleteButton.textContent = "삭제";
        deleteButton.style.background = "#f7dddd";
        deleteButton.onclick = () => deleteQuestion(i);

        item.appendChild(title);
        item.appendChild(answerText);
        item.appendChild(editButton);
        item.appendChild(deleteButton);

        list.appendChild(item);
    });
}

// ============================
// 비밀번호 변경
// ============================

function changePassword() {
    let oldPass = document.getElementById("oldPassword").value;
    let newPass = document.getElementById("newPassword").value;

    if (oldPass !== adminPassword) {
        alert("현재 비밀번호가 틀렸습니다.");
        return;
    }

    if (!newPass) {
        alert("새 비밀번호를 입력하세요.");
        return;
    }

    adminPassword = newPass;

    localStorage.setItem(
        "shw_admin_password",
        adminPassword
    );

    document.getElementById("oldPassword").value = "";
    document.getElementById("newPassword").value = "";

    alert("비밀번호가 변경되었습니다.");
}

function logoutAdmin() {
    document.getElementById("adminPanel")
        .classList.add("hidden");

    alert("관리자 로그아웃 완료");
}

// ============================
// 처음 실행
// ============================

updateStats();

</script>

</body>
</html>
