
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Persona | Personality Assessment</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap');

:root {
  --bg: #080e1b;
  --panel: #111c30;
  --panel2: #17243a;
  --blue: #73baff;
  --cyan: #5ee7e0;
  --text: #f3f7ff;
  --muted: #91a2bd;
  --border: rgba(255,255,255,.10);
}

* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  color: var(--text);
  background:
    radial-gradient(ellipse at 15% 10%, #183d62 0%, transparent 38%),
    radial-gradient(ellipse at 90% 85%, #17334c 0%, transparent 35%),
    var(--bg);
  font-family: 'DM Sans', sans-serif;
}

button, textarea, input { font: inherit; }

button { cursor: pointer; }

.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 23px 7%;
  border-bottom: 1px solid var(--border);
}

.brand {
  font-family: 'Manrope', sans-serif;
  font-size: 22px;
  font-weight: 800;
  letter-spacing: -1px;
}

.brand span { color: var(--blue); }

.nav-label {
  color: var(--muted);
  font-size: 13px;
  letter-spacing: 1px;
}

main {
  width: min(760px, 92%);
  margin: 55px auto;
}

.screen {
  display: none;
  animation: appear .4s ease;
}

.screen.active { display: block; }

@keyframes appear {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

.card {
  background: rgba(17,28,48,.88);
  border: 1px solid var(--border);
  border-radius: 25px;
  padding: clamp(24px, 5vw, 48px);
  box-shadow: 0 25px 80px #0005;
  backdrop-filter: blur(18px);
}

.eyebrow {
  color: var(--cyan);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
}

h1, h2, h3 {
  font-family: 'Manrope', sans-serif;
  letter-spacing: -1px;
}

h1 {
  font-size: clamp(36px, 6vw, 58px);
  line-height: 1.1;
  margin: 20px 0;
}

h2 {
  font-size: clamp(25px, 4vw, 35px);
  line-height: 1.25;
}

p {
  color: var(--muted);
  line-height: 1.8;
}

.highlight { color: var(--blue); }

.actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  margin-top: 30px;
}

.btn {
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 14px 22px;
  background: var(--panel2);
  color: white;
  font-weight: 700;
  transition: .2s;
}

.btn:hover { transform: translateY(-2px); }

.btn.primary {
  background: linear-gradient(110deg, #69b9ff, #65e4db);
  color: #071426;
  border: none;
}

.btn:disabled {
  opacity: .5;
  cursor: not-allowed;
  transform: none;
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin-top: 35px;
}

.feature {
  background: #ffffff08;
  border: 1px solid var(--border);
  padding: 17px;
  border-radius: 14px;
}

.feature strong {
  display: block;
  font-size: 17px;
  margin-bottom: 6px;
}

.feature small { color: var(--muted); }

.progress-top {
  display: flex;
  justify-content: space-between;
  color: var(--muted);
  font-size: 13px;
  margin-bottom: 12px;
}

.progress {
  width: 100%;
  height: 5px;
  background: #26354b;
  border-radius: 20px;
  overflow: hidden;
  margin-bottom: 32px;
}

.progress-fill {
  width: 0;
  height: 100%;
  background: linear-gradient(90deg, var(--blue), var(--cyan));
  transition: width .3s;
}

.question-input {
  width: 100%;
  min-height: 130px;
  resize: vertical;
  color: white;
  background: #091425;
  border: 1px solid #344762;
  border-radius: 14px;
  padding: 18px;
  outline: none;
  font-size: 16px;
  line-height: 1.6;
}

.question-input:focus {
  border-color: var(--blue);
  box-shadow: 0 0 0 3px #73baff20;
}

.counter {
  text-align: right;
  color: var(--muted);
  font-size: 12px;
  margin-top: 8px;
}

.review-item {
  background: #0b1728;
  border: 1px solid var(--border);
  border-radius: 13px;
  padding: 17px;
  margin: 12px 0;
}

.review-item strong {
  color: var(--blue);
  font-size: 13px;
}

.review-item p {
  color: white;
  margin-bottom: 0;
  overflow-wrap: anywhere;
}

.notice {
  background: #73baff12;
  border: 1px solid #73baff35;
  padding: 15px;
  border-radius: 12px;
  color: #c5dcf5;
  font-size: 13px;
  line-height: 1.7;
}

.status {
  margin-top: 18px;
  color: var(--cyan);
  overflow-wrap: anywhere;
}

footer {
  text-align: center;
  padding: 15px;
  color: #73849e;
  font-size: 12px;
}

@media(max-width:600px) {
  main { margin: 30px auto; }
  .feature-grid { grid-template-columns: 1fr; }
  .nav { padding: 18px 5%; }
  .nav-label { font-size: 11px; }
}
</style>
</head>

<body>

<header class="nav">
  <div class="brand">persona<span>.</span></div>
  <div class="nav-label">PERSONALITY ASSESSMENT</div>
</header>

<main>

<!-- SCREEN 1: WELCOME -->
<section class="screen active" id="welcome">
 <div class="card">
  <div class="eyebrow">A journey of self-discovery</div>
  <h1>Discover the person <span class="highlight">behind the personality.</span></h1>
  <p>
   A thoughtfully designed personality interview to explore
   how you think, communicate, make decisions and see the world.
  </p>

  <div class="feature-grid">
   <div class="feature">
    <strong>05</strong>
    <small>Thoughtful questions</small>
   </div>
   <div class="feature">
    <strong>02 min</strong>
    <small>Estimated time</small>
   </div>
   <div class="feature">
    <strong>100%</strong>
    <small>Your own answers</small>
   </div>
  </div>

  <div class="actions">
   <button class="btn primary" onclick="go('intro')">
    Begin assessment →
   </button>
  </div>
 </div>
</section>

<!-- SCREEN 2: INTRODUCTION -->
<section class="screen" id="intro">
 <div class="card">
  <div class="eyebrow">Before we begin</div>
  <h2>There are no right or wrong answers.</h2>
  <p>
   This interview is designed to understand your personal
   perspective. Answer naturally rather than trying to give
   the answer you think someone expects.
  </p>
  <div class="notice">
   Your answers will be submitted to the website owner.
   Avoid including passwords, contact details or other
   sensitive personal information.
  </div>
  <div class="actions">
   <button class="btn" onclick="go('welcome')">Back</button>
   <button class="btn primary" onclick="start()">I understand →</button>
  </div>
 </div>
</section>

<!-- SCREEN 3: QUESTIONS -->
<section class="screen" id="assessment">
 <div class="card">
  <div class="progress-top">
   <span id="stepLabel">QUESTION 01 / 05</span>
   <span id="percentLabel">20%</span>
  </div>
  <div class="progress">
   <div class="progress-fill" id="progressFill"></div>
  </div>

  <div class="eyebrow" id="category">PERSONALITY</div>
  <h2 id="questionText"></h2>
  <p id="questionHint">Take your time. A short, honest answer is enough.</p>

  <textarea class="question-input" id="answer"
   maxlength="300"
   placeholder="Type your response here..."></textarea>
  <div class="counter"><span id="charCount">0</span> / 300 characters</div>

  <div class="actions">
   <button class="btn" onclick="backQuestion()">← Back</button>
   <button class="btn primary" id="nextButton" onclick="nextQuestion()">Continue →</button>
  </div>
 </div>
</section>

<!-- SCREEN 4: REVIEW -->
<section class="screen" id="review">
 <div class="card">
  <div class="eyebrow">Final review</div>
  <h2>Your perspective, your answers.</h2>
  <p>Review your responses before submitting the interview.</p>
  <div id="reviewList"></div>
  <div class="actions">
   <button class="btn" onclick="editAnswers()">Edit answers</button>
   <button class="btn primary" id="submitButton" onclick="submitInterview()">
    Submit interview →
   </button>
  </div>
  <div class="status" id="errorMessage" role="status"></div>
 </div>
</section>

<!-- SCREEN 5: SUBMITTING -->
<section class="screen" id="submitting">
 <div class="card" style="text-align:center">
  <div class="eyebrow">Processing</div>
  <h2>Submitting your responses...</h2>
  <p>Please wait while your answers are securely sent.</p>
  <p>Do not close this page yet.</p>
 </div>
</section>

<!-- SCREEN 6: SUCCESS -->
<section class="screen" id="success">
 <div class="card" style="text-align:center">
  <div class="eyebrow">Submission complete</div>
  <h1 class="highlight">Thank you.</h1>
  <h2>Your voice matters.</h2>
  <p>Your personality interview has been submitted successfully.</p>
 </div>
</section>

<!-- SCREEN 7: ERROR -->
<section class="screen" id="failure">
 <div class="card">
  <div class="eyebrow">Submission issue</div>
  <h2>We couldn't submit your interview.</h2>
  <p id="failureMessage">Please check your connection and try again.</p>
  <div class="actions">
   <button class="btn" onclick="go('review')">Return to review</button>
   <button class="btn primary" onclick="submitInterview()">Try again</button>
  </div>
 </div>
</section>

</main>

<footer>
  PERSONA · PERSONALITY INTERVIEW EXPERIENCE
</footer>

<script>

// =====================================
// SUPABASE CONFIGURATION
// Add your own project details here.
// =====================================

const SUPABASE_URL = "https://secmsbfgicaustvprdmf.supabase.co/rest/v1/";
const SUPABASE_KEY = "sb_publishable_e2giLp28zmZ-BNYB_uCg2w_yXDYyLHr";

let database = null;

if (window.supabase &&
    !SUPABASE_URL.includes("PASTE_") &&
    !SUPABASE_KEY.includes("PASTE_")) {
  database = window.supabase.createClient(
    SUPABASE_URL,
    SUPABASE_KEY
  );
}

// =====================================
// ASSESSMENT QUESTIONS
// =====================================

const questions = [
 {
  category: "SELF PERCEPTION",
  question: "How would your friends describe your personality in three words?"
 },
 {
  category: "ADAPTABILITY",
  question: "When an unexpected change happens, how do you usually respond?"
 },
 {
  category: "SOCIAL PREFERENCES",
  question: "Do you feel more comfortable in a group or in one-to-one conversations? Why?"
 },
 {
  category: "DECISION MAKING",
  question: "When you face an important decision, what influences your choice the most?"
 },
 {
  category: "PERSONAL VALUES",
  question: "What is one quality you admire most in another person, and why?"
 }
];

let current = 0;
let answers = ["", "", "", "", ""];

function go(screenId) {
 document.querySelectorAll(".screen").forEach(screen => {
  screen.classList.remove("active");
 });
 document.getElementById(screenId).classList.add("active");
 window.scrollTo({ top: 0, behavior: "smooth" });
}

function start() {
 current = 0;
 showQuestion();
 go("assessment");
}

function showQuestion() {
 const q = questions[current];

 document.getElementById("category").textContent = q.category;
 document.getElementById("questionText").textContent = q.question;
 document.getElementById("stepLabel").textContent =
  "QUESTION " + String(current + 1).padStart(2, "0") + " / 05";

 const percent = ((current + 1) / 5) * 100;

 document.getElementById("percentLabel").textContent = percent + "%";
 document.getElementById("progressFill").style.width = percent + "%";

 document.getElementById("answer").value = answers[current];
 document.getElementById("nextButton").textContent =
  current === 4 ? "Review answers →" : "Continue →";

 updateCounter();
}

function updateCounter() {
 const length = document.getElementById("answer").value.length;
 document.getElementById("charCount").textContent = length;
}

document.getElementById("answer").addEventListener("input", updateCounter);

function nextQuestion() {
 answers[current] = document.getElementById("answer").value.trim();

 if (!answers[current]) {
  alert("Please write your answer before continuing.");
  return;
 }

 if (current < 4) {
  current++;
  showQuestion();
 } else {
  showReview();
 }
}

function backQuestion() {
 answers[current] = document.getElementById("answer").value.trim();

 if (current === 0) {
  go("intro");
  return;
 }

 current--;
 showQuestion();
}

function showReview() {
 const list = document.getElementById("reviewList");
 list.replaceChildren();

 questions.forEach((q, index) => {
  const item = document.createElement("div");
  item.className = "review-item";

  const title = document.createElement("strong");
  title.textContent = "QUESTION " + (index + 1) + " · " + q.category;

  const question = document.createElement("p");
  question.textContent = q.question;

  const answer = document.createElement("p");
  answer.textContent = answers[index];

  item.append(title, question, answer);
  list.appendChild(item);
 });

 document.getElementById("errorMessage").textContent = "";
 go("review");
}

function editAnswers() {
 current = 0;
 showQuestion();
 go("assessment");
}

// =====================================
// DATABASE SUBMISSION
// =====================================

async function submitInterview() {
 const button = document.getElementById("submitButton");
 const error = document.getElementById("errorMessage");

 if (answers.some(a => !a.trim())) {
  error.textContent = "Please complete all 5 answers.";
  return;
 }

 if (!database) {
  error.textContent =
   "Database is not configured. Add your Supabase URL and key first.";
  return;
 }

 button.disabled = true;
 go("submitting");

 try {
  const { error: dbError } = await database
   .from("interview_responses")
   .insert([{ answers: answers }]);

  if (dbError) throw dbError;

  go("success");

 } catch (err) {
  console.error(err);
  document.getElementById("failureMessage").textContent =
   "The database returned an error: " + (err.message || "Unknown error");
  go("failure");

 } finally {
  button.disabled = false;
 }
}

</script>
</body>
</html>
09:22 03-12-2026
