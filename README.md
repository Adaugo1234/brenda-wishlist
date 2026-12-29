
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#641f35">
<title>Brenda's Wishlist ♡</title>
<meta name="description" content="A little wishlist, a little mystery, and a quiz to see how well you really know Brenda. ♡">
<meta property="og:type" content="website">
<meta property="og:title" content="Brenda's Wishlist ♡">
<meta property="og:description" content="Think you know Brenda? Prove it. Take the quiz and explore her wishlist.">
<meta property="og:image" content="https://images.unsplash.com/photo-1490750967868-88aa4486c946?auto=format&fit=crop&w=1200&h=630&q=85">
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Brenda's Wishlist ♡">
<meta name="twitter:description" content="Think you know Brenda? Prove it. ♡">
<style>
:root {
  --wine: #641f35;
  --rose: #b75d78;
  --pink: #f8e5e9;
  --cream: #fffaf4;
  --ink: #38252b;
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background: var(--cream);
  color: var(--ink);
  font-family: Georgia, 'Times New Roman', serif;
}
button { font: inherit; cursor: pointer; }
.hero {
  min-height: 340px;
  padding: 65px 22px 50px;
  text-align: center;
  color: white;
  background:
    linear-gradient(135deg, rgba(65,18,37,.92), rgba(145,61,85,.86)),
    url('https://images.unsplash.com/photo-1490750967868-88aa4486c946?auto=format&fit=crop&w=1200&q=85') center/cover;
}
.eyebrow {
  text-transform: uppercase;
  letter-spacing: 4px;
  font: 11px Arial, sans-serif;
}
h1 { font-size: clamp(38px, 9vw, 66px); font-weight: normal; margin: 22px 0 12px; }
.hero p { font-size: 17px; line-height: 1.7; max-width: 440px; margin: auto; }
nav { display: flex; justify-content: center; gap: 24px; padding: 17px 10px; border-bottom: 1px solid #ead8da; }
nav a { color: var(--wine); font: 12px Arial, sans-serif; text-decoration: none; }
main { width: min(720px, 100%); margin: auto; padding: 28px 18px 55px; }
section { margin: 22px 0 48px; scroll-margin-top: 20px; }
.kicker { color: var(--rose); text-transform: uppercase; letter-spacing: 3px; font: 10px Arial, sans-serif; }
h2 { color: var(--wine); font-size: 30px; font-weight: normal; margin: 10px 0; }
.intro { line-height: 1.8; color: #765c63; }
.wish-card, .quiz-card {
  background: white; border: 1px solid #ecd9de; border-radius: 18px;
  padding: 23px; box-shadow: 0 8px 25px #641f350a;
}
.wish-item { display: flex; align-items: center; gap: 16px; padding: 17px 0; border-bottom: 1px solid #f0e4e5; }
.wish-item:last-child { border-bottom: 0; }
.wish-icon { font-size: 27px; }
.wish-name { font-size: 18px; }
.wish-note { color: #9a7d84; font: 12px Arial, sans-serif; margin-top: 6px; }
.price { margin-left: auto; color: var(--wine); white-space: nowrap; font-size: 14px; }
.quiz-card { margin-top: 20px; }
.progress { display: flex; justify-content: space-between; color: #967680; font: 12px Arial, sans-serif; margin-bottom: 15px; }
.track { height: 5px; background: #f4e5e8; border-radius: 9px; overflow: hidden; margin-bottom: 26px; }
#progressBar { height: 100%; width: 0; background: var(--rose); transition: width .2s; }
#question { font-size: 23px; line-height: 1.5; margin: 0 0 20px; }
.answers { display: grid; gap: 11px; }
.answer {
  text-align: left; width: 100%; padding: 15px;
  border: 1px solid #ead8dd; border-radius: 12px;
  background: #fffdfb; color: var(--ink); line-height: 1.5;
}
.answer:hover { border-color: var(--rose); background: #fff5f7; }
.answer:disabled { cursor: default; opacity: .8; }
#feedback { min-height: 26px; font: 13px Arial, sans-serif; margin-top: 16px; line-height: 1.6; }
.primary {
  border: 0; border-radius: 30px; padding: 14px 24px;
  background: var(--wine); color: white; margin-top: 12px;
}
.primary:hover { background: #84344f; }
.hidden { display: none !important; }
.result { text-align: center; padding: 15px 0; }
.result .emoji { font-size: 43px; }
footer { text-align: center; padding: 30px 15px; background: var(--pink); color: var(--wine); line-height: 2; }
footer small { font: 10px Arial, sans-serif; letter-spacing: 2px; }
@media(max-width:420px) {
  nav { gap: 17px; }
  nav a { font-size: 11px; }
  .wish-card, .quiz-card { padding: 18px; }
  .price { font-size: 12px; }
}
</style>
</head>
<body>

<header class="hero">
  <div class="eyebrow">A little piece of me ♡</div>
  <h1>Brenda's Wishlist</h1>
  <p>Pretty little wishes, thoughtful surprises, and one tiny challenge for those who claim to know me.</p>
</header>

<nav>
  <a href="#wishlist">THE WISHLIST</a>
  <a href="#quiz">THE QUIZ</a>
  <a href="#about">A LITTLE NOTE</a>
</nav>

<main>
  <section id="wishlist">
    <div class="kicker">Things that would make me happy</div>
    <h2>Little things, big smiles.</h2>
    <p class="intro">It's not always about the price. It's the thought, the effort, and the person behind the surprise. ♡</p>

    <div class="wish-card">
      <div class="wish-item">
        <div class="wish-icon">🍦</div>
        <div>
          <div class="wish-name">Ice-cream</div>
          <div class="wish-note">A sweet little treat ♡</div>
        </div>
        <div class="price">₦...</div>
      </div>
      <div class="wish-item">
        <div class="wish-icon">💌</div>
        <div>
          <div class="wish-name">A thoughtful surprise</div>
          <div class="wish-note">Something chosen just for me.</div>
        </div>
        <div class="price">Priceless</div>
      </div>
    </div>
  </section>

  <section id="quiz">
    <div class="kicker">Let's see what you know</div>
    <h2>Do you really know Brenda?</h2>
    <p class="intro">Don't rush. Some options are deliberately sneaky. One wrong answer means you're starting all over again. No hints, no shortcuts. 👀</p>

    <div class="quiz-card">
      <div id="quizGame">
        <div class="progress">
          <span id="questionNumber">QUESTION 1 OF 8</span>
          <span id="scoreLabel">Perfect score required</span>
        </div>
        <div class="track"><div id="progressBar"></div></div>
        <h3 id="question"></h3>
        <div class="answers" id="answers"></div>
        <div id="feedback" aria-live="polite"></div>
      </div>

      <div id="quizResult" class="result hidden">
        <div class="emoji">👑💌</div>
        <h2>You know Brenda!</h2>
        <p class="intro">Eight out of eight. You paid attention, and it shows. You have officially passed the Brenda test. ♡</p>
        <button class="primary" onclick="restartQuiz()">Take it again</button>
      </div>

      <div id="quizFailed" class="result hidden">
        <div class="emoji">🙃</div>
        <h2>Not so fast!</h2>
        <p class="intro" id="failMessage">One little mistake. Back to the beginning!</p>
        <button class="primary" onclick="restartQuiz()">Start over</button>
      </div>
    </div>
  </section>

  <section id="about">
    <div class="kicker">Before you leave</div>
    <h2>A little reminder.</h2>
    <p class="intro">If you know me, you know that the smallest thoughtful gestures can mean so much. Thank you for being here and taking the time to learn a little more about me. ♡</p>
  </section>
</main>

<footer>
  <div>Made with love, just a little bit of mystery.</div>
  <small>BRENDA'S LITTLE CORNER ♡</small>
</footer>

<script>
const questions = [
  {
    q: "Let's start easy. Which city would Brenda choose for her dream-city aesthetic?",
    a: ["New York", "Paris", "Dubai", "London"],
    correct: 1
  },
  {
    q: "Which flower combination is especially Brenda-coded?",
    a: ["Sunflowers and daisies", "Lilies and roses", "Tulips and orchids", "Lavender and jasmine"],
    correct: 2
  },
  {
    q: "Which academic course is Brenda determined to pursue?",
    a: ["Pharmacy", "Radiography", "Law", "Computer Science"],
    correct: 1
  },
  {
    q: "Which colour pairing best fits the aesthetic Brenda has been exploring?",
    a: ["Neon green and orange", "Blue and silver", "Yellow and turquoise", "Burgundy and beige"],
    correct: 3
  },
  {
    q: "Choose the combination that sounds most like Brenda's style.",
    a: ["Old-money elegance with a feminine touch", "Sporty neon streetwear only", "Futuristic metallic everything", "A different random aesthetic every day"],
    correct: 0
  },
  {
    q: "For a movie night, which option is closest to Brenda's stated preference?",
    a: ["A long series with many seasons", "A Nigerian drama series", "An English standalone comedy", "A documentary marathon"],
    correct: 2
  },
  {
    q: "Which phone model did Brenda correct her device information to?",
    a: ["Redmi 13C", "iPhone 13", "Samsung Galaxy A14", "Nubia Focus Pro"],
    correct: 3
  },
  {
    q: "Final question. Which combination best describes Brenda's preferred vibe?",
    a: ["Parisian elegance, flowers and burgundy tones", "Loud neon colours and futuristic robots", "Desert landscapes and cowboy boots", "Ice-blue minimalism and snowflakes"],
    correct: 0
  }
];

let current = 0;
let locked = false;

function renderQuestion() {
  locked = false;
  document.getElementById("quizGame").classList.remove("hidden");
  document.getElementById("quizResult").classList.add("hidden");
  document.getElementById("quizFailed").classList.add("hidden");
  document.getElementById("questionNumber").textContent =
    `QUESTION ${current + 1} OF ${questions.length}`;
  document.getElementById("progressBar").style.width =
    `${(current / questions.length) * 100}%`;
  document.getElementById("question").textContent = questions[current].q;
  document.getElementById("feedback").textContent = "";

  const area = document.getElementById("answers");
  area.innerHTML = "";

  questions[current].a.forEach((answer, index) => {
    const btn = document.createElement("button");
    btn.className = "answer";
    btn.textContent = `${String.fromCharCode(65 + index)}. ${answer}`;
    btn.onclick = () => chooseAnswer(index);
    area.appendChild(btn);
  });
}

function chooseAnswer(index) {
  if (locked) return;
  locked = true;

  if (index !== questions[current].correct) {
    document.querySelectorAll(".answer").forEach(btn => btn.disabled = true);
    document.getElementById("feedback").textContent =
      "Oops! That isn't right. Your run is over. Try again from question one. ♡";
    document.getElementById("failMessage").textContent =
      `You reached question ${current + 1} of ${questions.length}, but one wrong answer ends the run. Ready for another attempt?`;
    setTimeout(() => {
      document.getElementById("quizGame").classList.add("hidden");
      document.getElementById("quizFailed").classList.remove("hidden");
    }, 700);
    return;
  }

  current++;

  if (current === questions.length) {
    document.getElementById("progressBar").style.width = "100%";
    document.getElementById("quizGame").classList.add("hidden");
    document.getElementById("quizResult").classList.remove("hidden");
  } else {
    renderQuestion();
  }
}

function restartQuiz() {
  current = 0;
  renderQuestion();
}

renderQuestion();
</script>
</body>
</html>
