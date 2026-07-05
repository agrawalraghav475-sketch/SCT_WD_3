<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Circuit — Quiz Game</title>
<style>
  :root{
    --bg: #12121c;
    --panel: #1b1b2b;
    --panel-2: #232338;
    --teal: #2fd8c4;
    --coral: #ff4d5e;
    --gold: #f0b93d;
    --ink: #f3f2ee;
    --ink-dim: #9b9bb0;
    --line: #33334a;
  }
  *{ box-sizing:border-box; }
  html,body{ height:100%; }
  body{
    margin:0;
    background:
      radial-gradient(circle at 90% -10%, rgba(47,216,196,0.15), transparent 40%),
      radial-gradient(circle at -10% 110%, rgba(255,77,94,0.12), transparent 40%),
      var(--bg);
    color:var(--ink);
    font-family: 'Arial Narrow', 'Helvetica Neue', Arial, sans-serif;
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:24px;
  }
  .stage{
    width:100%;
    max-width:760px;
  }
  .brandbar{
    display:flex;
    align-items:baseline;
    justify-content:space-between;
    margin-bottom:18px;
    padding:0 4px;
  }
  .brandbar .mark{
    font-weight:900;
    letter-spacing:0.14em;
    font-size:13px;
    color:var(--ink-dim);
    text-transform:uppercase;
  }
  .brandbar .mark b{ color:var(--teal); }
  .progress-wrap{
    display:flex;
    gap:6px;
    margin-bottom:26px;
  }
  .progress-seg{
    flex:1;
    height:4px;
    border-radius:2px;
    background:var(--line);
    overflow:hidden;
  }
  .progress-seg i{
    display:block;
    height:100%;
    width:0%;
    background:var(--teal);
    transition:width .35s ease;
  }
  .progress-seg.done i{ width:100%; background:var(--gold); }
  .progress-seg.current i{ width:100%; }

  .card{
    background:linear-gradient(180deg, var(--panel), var(--panel-2));
    border:1px solid var(--line);
    border-radius:4px;
    padding:40px 38px 34px;
    position:relative;
    box-shadow: 0 30px 60px -25px rgba(0,0,0,0.6);
  }
  .card::before{
    content:"";
    position:absolute;
    top:0; left:0;
    width:46px; height:46px;
    border-top:2px solid var(--coral);
    border-left:2px solid var(--coral);
  }
  .card::after{
    content:"";
    position:absolute;
    bottom:0; right:0;
    width:46px; height:46px;
    border-bottom:2px solid var(--coral);
    border-right:2px solid var(--coral);
  }

  .qtype{
    display:inline-block;
    font-size:11px;
    letter-spacing:0.16em;
    text-transform:uppercase;
    font-weight:700;
    color:var(--bg);
    background:var(--teal);
    padding:5px 10px;
    margin-bottom:20px;
  }
  .qtype.multi{ background:var(--gold); }
  .qtype.fill{ background:var(--coral); color:var(--ink); }

  .qcount{
    color:var(--ink-dim);
    font-size:13px;
    letter-spacing:0.05em;
    margin-bottom:6px;
  }

  h1.question{
    font-size:30px;
    line-height:1.25;
    margin:0 0 28px;
    font-weight:800;
    letter-spacing:-0.01em;
  }

  .options{
    display:flex;
    flex-direction:column;
    gap:12px;
  }
  .opt{
    display:flex;
    align-items:center;
    gap:14px;
    padding:16px 18px;
    border:1px solid var(--line);
    background:rgba(255,255,255,0.02);
    border-radius:3px;
    cursor:pointer;
    transition: border-color .15s ease, background .15s ease, transform .1s ease;
    font-size:17px;
  }
  .opt:hover{ border-color:var(--teal); background:rgba(47,216,196,0.06); }
  .opt.selected{ border-color:var(--teal); background:rgba(47,216,196,0.12); }
  .opt .box{
    width:20px; height:20px;
    border:2px solid var(--ink-dim);
    flex:0 0 auto;
    display:flex; align-items:center; justify-content:center;
    color:var(--bg);
    font-size:12px;
    font-weight:900;
  }
  .opt.single .box{ border-radius:50%; }
  .opt.multi .box{ border-radius:3px; }
  .opt.selected .box{ background:var(--teal); border-color:var(--teal); }

  .opt.correct{ border-color:var(--teal); background:rgba(47,216,196,0.14); }
  .opt.correct .box{ background:var(--teal); border-color:var(--teal); }
  .opt.wrong{ border-color:var(--coral); background:rgba(255,77,94,0.12); }
  .opt.wrong .box{ background:var(--coral); border-color:var(--coral); }

  .fill-input{
    width:100%;
    background:rgba(255,255,255,0.03);
    border:1px solid var(--line);
    color:var(--ink);
    font-size:18px;
    padding:16px 18px;
    border-radius:3px;
    outline:none;
    font-family:inherit;
  }
  .fill-input:focus{ border-color:var(--teal); }
  .fill-input.correct{ border-color:var(--teal); background:rgba(47,216,196,0.1); }
  .fill-input.wrong{ border-color:var(--coral); background:rgba(255,77,94,0.1); }

  .feedback{
    margin-top:16px;
    font-size:14px;
    color:var(--ink-dim);
    min-height:20px;
  }
  .feedback.correct-text{ color:var(--teal); }
  .feedback.wrong-text{ color:var(--coral); }

  .footer-row{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-top:30px;
  }
  .hint{ font-size:13px; color:var(--ink-dim); }

  button.primary{
    background:var(--teal);
    color:var(--bg);
    border:none;
    font-weight:800;
    letter-spacing:0.06em;
    text-transform:uppercase;
    font-size:13px;
    padding:14px 28px;
    border-radius:2px;
    cursor:pointer;
    transition:transform .12s ease, background .15s ease;
  }
  button.primary:hover{ background:#3fe8d4; }
  button.primary:disabled{
    background:var(--line);
    color:var(--ink-dim);
    cursor:not-allowed;
  }
  button.primary:active:not(:disabled){ transform:scale(0.98); }

  /* Result screen */
  .result{
    text-align:center;
  }
  .result .score-big{
    font-size:84px;
    font-weight:900;
    line-height:1;
    margin:10px 0 4px;
    background:linear-gradient(90deg, var(--teal), var(--gold));
    -webkit-background-clip:text;
    background-clip:text;
    color:transparent;
  }
  .result .score-label{
    color:var(--ink-dim);
    letter-spacing:0.1em;
    text-transform:uppercase;
    font-size:12px;
    margin-bottom:30px;
  }
  .result .verdict{
    font-size:20px;
    font-weight:700;
    margin-bottom:30px;
  }
  .breakdown{
    text-align:left;
    display:flex;
    flex-direction:column;
    gap:10px;
    margin-bottom:30px;
  }
  .breakdown .row{
    display:flex;
    align-items:center;
    gap:12px;
    padding:10px 14px;
    border:1px solid var(--line);
    border-radius:3px;
    font-size:14px;
  }
  .breakdown .tag{
    width:22px; height:22px;
    border-radius:50%;
    flex:0 0 auto;
    display:flex; align-items:center; justify-content:center;
    font-size:12px; font-weight:900;
    color:var(--bg);
  }
  .breakdown .tag.ok{ background:var(--teal); }
  .breakdown .tag.no{ background:var(--coral); }
  .breakdown .qtext{ color:var(--ink-dim); flex:1; }

  @media (max-width:560px){
    .card{ padding:28px 22px; }
    h1.question{ font-size:23px; }
    .result .score-big{ font-size:60px; }
  }
</style>
</head>
<body>

<div class="stage">
  <div class="brandbar">
    <span class="mark">SKILL<b>CRAFT</b> · QUIZ</span>
    <span class="mark" id="scoreTicker">SCORE 0</span>
  </div>
  <div class="progress-wrap" id="progressWrap"></div>
  <div class="card" id="card"></div>
</div>

<script>
const QUESTIONS = [
  {
    type: "single",
    q: "Which HTML tag is used to link an external JavaScript file?",
    options: ["<js>", "<script>", "<link>", "<import>"],
    answer: 1
  },
  {
    type: "multi",
    q: "Which of the following are valid JavaScript data types? (select all that apply)",
    options: ["String", "Boolean", "Character", "Undefined"],
    answer: [0, 1, 3]
  },
  {
    type: "fill",
    q: "In CSS, the property used to change text color is ______.",
    answer: "color"
  },
  {
    type: "single",
    q: "What does 'CSS' stand for?",
    options: [
      "Creative Style Sheets",
      "Cascading Style Sheets",
      "Computer Style Sheets",
      "Colorful Style Sheets"
    ],
    answer: 1
  },
  {
    type: "multi",
    q: "Which of these are JavaScript array methods? (select all that apply)",
    options: ["map()", "filter()", "connect()", "reduce()"],
    answer: [0, 1, 3]
  },
  {
    type: "fill",
    q: "The equality operator that checks both value and type in JavaScript is ______.",
    answer: "==="
  }
];

let current = 0;
let score = 0;
let userAnswers = [];
let locked = false;
let selectedMulti = new Set();
let selectedSingle = null;

function escapeHtml(str){
  return String(str)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');
}

const card = document.getElementById('card');
const progressWrap = document.getElementById('progressWrap');
const scoreTicker = document.getElementById('scoreTicker');

function buildProgress(){
  progressWrap.innerHTML = '';
  QUESTIONS.forEach((_, i) => {
    const seg = document.createElement('div');
    seg.className = 'progress-seg';
    if (i < current) seg.classList.add('done');
    if (i === current) seg.classList.add('current');
    seg.innerHTML = '<i></i>';
    progressWrap.appendChild(seg);
  });
}

function typeLabel(t){
  if (t === 'single') return 'Single Select';
  if (t === 'multi') return 'Multi Select';
  return 'Fill in the Blank';
}

function renderQuestion(){
  locked = false;
  selectedMulti = new Set();
  selectedSingle = null;
  buildProgress();

  const item = QUESTIONS[current];
  let html = `
    <div class="qcount">Question ${current + 1} of ${QUESTIONS.length}</div>
    <span class="qtype ${item.type}">${typeLabel(item.type)}</span>
    <h1 class="question">${escapeHtml(item.q)}</h1>
  `;

  if (item.type === 'single' || item.type === 'multi') {
    html += '<div class="options" id="optionsWrap">';
    item.options.forEach((opt, i) => {
      html += `
        <div class="opt ${item.type}" data-idx="${i}">
          <div class="box"></div>
          <div class="label">${escapeHtml(opt)}</div>
        </div>`;
    });
    html += '</div>';
  } else {
    html += `<input type="text" class="fill-input" id="fillInput" placeholder="Type your answer..." autocomplete="off" />`;
  }

  html += `
    <div class="feedback" id="feedback"></div>
    <div class="footer-row">
      <span class="hint" id="hintText">${item.type === 'multi' ? 'Select all correct options.' : 'Choose one to continue.'}</span>
      <button class="primary" id="nextBtn" disabled>${current === QUESTIONS.length - 1 ? 'Finish' : 'Next'}</button>
    </div>
  `;

  card.innerHTML = html;
  attachHandlers();
}

function attachHandlers(){
  const item = QUESTIONS[current];
  const nextBtn = document.getElementById('nextBtn');

  if (item.type === 'single') {
    const opts = document.querySelectorAll('.opt');
    opts.forEach(o => {
      o.addEventListener('click', () => {
        if (locked) return;
        opts.forEach(x => x.classList.remove('selected'));
        o.classList.add('selected');
        selectedSingle = parseInt(o.dataset.idx);
        nextBtn.disabled = false;
      });
    });
  } else if (item.type === 'multi') {
    const opts = document.querySelectorAll('.opt');
    opts.forEach(o => {
      o.addEventListener('click', () => {
        if (locked) return;
        const idx = parseInt(o.dataset.idx);
        if (selectedMulti.has(idx)) {
          selectedMulti.delete(idx);
          o.classList.remove('selected');
        } else {
          selectedMulti.add(idx);
          o.classList.add('selected');
        }
        nextBtn.disabled = selectedMulti.size === 0;
      });
    });
  } else {
    const input = document.getElementById('fillInput');
    input.addEventListener('input', () => {
      nextBtn.disabled = input.value.trim().length === 0;
    });
    input.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' && !nextBtn.disabled) submitAnswer();
    });
  }

  nextBtn.addEventListener('click', submitAnswer);
}

function submitAnswer(){
  const nextBtn = document.getElementById('nextBtn');
  const item = QUESTIONS[current];

  if (!locked) {
    // First click: lock in answer, show correctness, change button to "Continue"
    locked = true;
    let isCorrect = false;

    if (item.type === 'single') {
      const opts = document.querySelectorAll('.opt');
      isCorrect = selectedSingle === item.answer;
      opts.forEach((o, i) => {
        if (i === item.answer) o.classList.add('correct');
        else if (i === selectedSingle) o.classList.add('wrong');
      });
    } else if (item.type === 'multi') {
      const opts = document.querySelectorAll('.opt');
      const correctSet = new Set(item.answer);
      isCorrect = correctSet.size === selectedMulti.size &&
                  [...correctSet].every(v => selectedMulti.has(v));
      opts.forEach((o, i) => {
        if (correctSet.has(i)) o.classList.add('correct');
        else if (selectedMulti.has(i)) o.classList.add('wrong');
      });
    } else {
      const input = document.getElementById('fillInput');
      const given = input.value.trim().toLowerCase();
      isCorrect = given === item.answer.toLowerCase();
      input.classList.add(isCorrect ? 'correct' : 'wrong');
      input.disabled = true;
    }

    const feedback = document.getElementById('feedback');
    // feedback is set via textContent (not innerHTML), so no escaping needed here
    feedback.textContent = isCorrect ? 'Correct.' : `Not quite — correct answer: ${item.type === 'fill' ? item.answer : (item.type === 'single' ? item.options[item.answer] : item.answer.map(i => item.options[i]).join(', '))}`;
    feedback.classList.add(isCorrect ? 'correct-text' : 'wrong-text');

    if (isCorrect) score++;
    scoreTicker.textContent = `SCORE ${score}`;
    userAnswers.push({ q: item.q, correct: isCorrect });

    nextBtn.textContent = current === QUESTIONS.length - 1 ? 'See Results' : 'Next Question';
    document.getElementById('hintText').textContent = '';
    return;
  }

  // Second click: advance
  current++;
  if (current >= QUESTIONS.length) {
    renderResult();
  } else {
    renderQuestion();
  }
}

function renderResult(){
  progressWrap.innerHTML = '';
  QUESTIONS.forEach(() => {
    const seg = document.createElement('div');
    seg.className = 'progress-seg done';
    seg.innerHTML = '<i></i>';
    progressWrap.appendChild(seg);
  });

  const pct = Math.round((score / QUESTIONS.length) * 100);
  let verdict = 'Keep practicing.';
  if (pct === 100) verdict = 'Flawless run.';
  else if (pct >= 75) verdict = 'Strong performance.';
  else if (pct >= 50) verdict = 'Solid effort.';

  let rows = '';
  userAnswers.forEach(a => {
    rows += `
      <div class="row">
        <div class="tag ${a.correct ? 'ok' : 'no'}">${a.correct ? '✓' : '✕'}</div>
        <div class="qtext">${escapeHtml(a.q)}</div>
      </div>`;
  });

  card.innerHTML = `
    <div class="result">
      <div class="qcount">FINAL RESULT</div>
      <div class="score-big">${score}/${QUESTIONS.length}</div>
      <div class="score-label">${pct}% correct</div>
      <div class="verdict">${verdict}</div>
      <div class="breakdown">${rows}</div>
      <button class="primary" id="restartBtn">Play Again</button>
    </div>
  `;

  document.getElementById('restartBtn').addEventListener('click', () => {
    current = 0;
    score = 0;
    userAnswers = [];
    scoreTicker.textContent = 'SCORE 0';
    renderQuestion();
  });
}

renderQuestion();
</script>
</body>
</html>
