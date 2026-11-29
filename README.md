
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OUTSET-3.0</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');

:root {
  --bg:#11132c;
  --panel:rgba(38,42,86,.76);
  --panel2:rgba(51,55,111,.64);
  --text:#f7f5ff;
  --muted:#c0bde2;
  --border:rgba(184,166,255,.25);
  --accent:#b69aff;
  --accent2:#8b73ff;
  --shadow:0 10px 40px rgba(5,4,24,.22);
}
*{box-sizing:border-box}
body{
  margin:0;font-family:Inter,Arial,sans-serif;
  color:var(--text);background:var(--bg);
  min-height:100vh;transition:.3s;
}
body.light{
  --bg:#eceaff;--panel:rgba(255,255,255,.82);
  --panel2:rgba(221,215,255,.76);
  --text:#27234d;--muted:#6b6591;
  --border:rgba(114,87,194,.23);
  --accent:#7455d9;--accent2:#a083ff;
  --shadow:0 10px 35px rgba(67,42,132,.1);
}
button,input,textarea,select{font:inherit}
button{cursor:pointer}
.shell{display:flex;min-height:100vh}
.sidebar{
  width:230px;flex-shrink:0;padding:22px 15px;
  border-right:1px solid var(--border);
  background:rgba(17,19,48,.86);
  display:flex;flex-direction:column;position:sticky;top:0;height:100vh;
}
.light .sidebar{background:rgba(226,222,255,.95)}
.brand{display:flex;align-items:center;gap:10px;margin:8px 10px 28px;
  font-size:19px;font-weight:900;letter-spacing:1px}
.logo{width:40px;height:40px;border-radius:14px;
  display:grid;place-items:center;background:linear-gradient(135deg,#a98aff,#586dff);
  box-shadow:0 0 20px #8964ff66;font-size:21px}
.brand small{font-size:10px;color:var(--accent);display:block;letter-spacing:3px}
.nav{display:flex;flex-direction:column;gap:6px}
.nav button{
  border:1px solid transparent;background:transparent;color:var(--muted);
  padding:12px;border-radius:13px;text-align:left;display:flex;gap:12px;align-items:center;
}
.nav button:hover,.nav button.active{
  background:linear-gradient(100deg,#7651d755,#b28aff24);
  border-color:var(--border);color:var(--text);
}
.nav button.active{box-shadow:inset 0 0 15px #9b72ff19}
.nav .ico{width:23px;text-align:center;font-size:18px}
.nav-divider{border-top:1px solid var(--border);margin:14px 5px}
.sidebar-bottom{margin-top:auto}
.pro{
  padding:16px;border:1px solid var(--border);border-radius:17px;
  background:linear-gradient(135deg,#6550c94a,#aa84ff22);margin-top:18px;
}
.pro h4{margin:0 0 8px}.pro p{font-size:12px;color:var(--muted);line-height:1.5}
.main{flex:1;min-width:0;padding:24px 30px 50px}
.topbar{display:flex;align-items:center;gap:12px;margin-bottom:26px}
.search-wrap{flex:1;position:relative}
.search{
  width:100%;border:1px solid var(--border);border-radius:30px;
  padding:13px 18px;background:var(--panel);color:var(--text);outline:none;
}
.search:focus{border-color:var(--accent)}
.top-actions{display:flex;gap:9px}
.iconbtn{width:42px;height:42px;border:1px solid var(--border);
  border-radius:50%;background:var(--panel);color:var(--text)}
.iconbtn:hover{background:var(--panel2)}
.hero{
  border:1px solid var(--border);border-radius:25px;padding:34px;
  margin-bottom:23px;min-height:230px;position:relative;overflow:hidden;
  background:linear-gradient(110deg,#272d70,#51449d 55%,#8875d9);
  box-shadow:var(--shadow);
}
.hero:after{
  content:"";position:absolute;right:-80px;top:-160px;width:430px;height:430px;
  border-radius:50%;border:2px solid #cbb8ff6e;
  box-shadow:0 0 0 30px #cbb8ff12,0 0 0 70px #cbb8ff0b,0 0 60px #cbb8ff55;
}
.hero-content{position:relative;z-index:1;max-width:620px}
.hero-label{font-size:12px;letter-spacing:3px;color:#d8ceff}
.hero h1{font-size:clamp(30px,4vw,52px);margin:12px 0;font-weight:900;letter-spacing:-2px}
.hero h1 span{color:#d4baff}
.hero p{color:#e0dcff;line-height:1.7}
.btn{
  border:0;border-radius:25px;padding:11px 18px;
  background:linear-gradient(100deg,#c29aff,#89a5ff);
  color:#201547;font-weight:700;
}
.btn:hover{filter:brightness(1.1);transform:translateY(-1px)}
.btn.secondary{background:var(--panel2);color:var(--text);border:1px solid var(--border)}
.btn.small{padding:8px 13px;font-size:13px}
.section{margin:23px 0}
.section-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:13px}
.section-head h2{font-size:18px;margin:0}
.section-head p{font-size:12px;color:var(--muted)}
.card{
  background:var(--panel);border:1px solid var(--border);border-radius:19px;
  padding:18px;box-shadow:var(--shadow);backdrop-filter:blur(14px);
}
.tool-grid{display:grid;grid-template-columns:repeat(8,minmax(90px,1fr));gap:12px}
.tool{
  padding:15px 9px;text-align:center;border:1px solid var(--border);
  border-radius:17px;background:var(--panel2);color:var(--text);
  transition:.2s;cursor:pointer;
}
.tool:hover{transform:translateY(-4px);border-color:var(--accent);box-shadow:0 6px 22px #8b73ff33}
.tool .emoji{font-size:27px;margin-bottom:10px}
.tool .name{font-size:12px;font-weight:600}
.dashboard-grid{display:grid;grid-template-columns:1fr 1.2fr 1fr;gap:15px}
.progress-ring{width:120px;height:120px;border-radius:50%;
  background:conic-gradient(#a990ff 78%,#42466f 0);
  display:grid;place-items:center;margin:10px auto}
.progress-inner{width:94px;height:94px;border-radius:50%;background:var(--bg);
  display:grid;place-items:center;text-align:center}
.progress-inner strong{font-size:23px}
.progress-inner span{font-size:10px;color:var(--muted)}
.checklist{list-style:none;padding:0;margin:0}
.checklist li{padding:8px 0;font-size:13px;display:flex;gap:9px;align-items:center}
.checklist input{accent-color:var(--accent)}
.schedule-row{display:flex;gap:10px;padding:10px 0;border-bottom:1px solid var(--border);font-size:12px}
.schedule-row:last-child{border:0}
.schedule-row time{color:var(--accent);min-width:65px}
.quote{font-size:19px;line-height:1.6;color:var(--text)}
.bottom-grid{display:grid;grid-template-columns:1.3fr 1fr 1fr;gap:15px}
.recent{display:flex;gap:10px;flex-wrap:wrap}
.recent button{border:1px solid var(--border);background:var(--panel2);border-radius:12px;padding:12px;color:var(--text)}
.page{display:none}.page.active{display:block}
.page-title{margin:0 0 8px;font-size:28px}
.subtitle{color:var(--muted);margin:0 0 20px}
.toolpage{max-width:950px}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.field{
  width:100%;padding:12px;border:1px solid var(--border);border-radius:12px;
  background:var(--panel2);color:var(--text);outline:none;margin:7px 0;
}
textarea.field{min-height:130px;resize:vertical}
.list-item{display:flex;gap:10px;align-items:center;padding:12px 0;border-bottom:1px solid var(--border}
);
.list-item:last-child{border:0}
.list-item .delete{margin-left:auto;border:0;background:transparent;color:#ff8ca6}
.timer-display{font-size:70px;font-weight:800;text-align:center;margin:20px}
.calculator{max-width:350px}
.calc-display{font-size:28px;text-align:right;padding:18px;min-height:60px}
.calc-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.calc-grid button{padding:16px;border:1px solid var(--border);border-radius:12px;background:var(--panel2);color:var(--text)}
.calc-grid button:hover{border-color:var(--accent)}
.swatches{display:flex;gap:10px;flex-wrap:wrap;margin:14px 0}
.swatch{width:110px;height:100px;border-radius:13px;border:1px solid var(--border);overflow:hidden}
.swatch-color{height:65px}.swatch small{display:block;padding:6px;color:var(--text)}
pre{white-space:pre-wrap;word-break:break-word}
.codearea{font-family:monospace;min-height:150px}
.preview{width:100%;height:280px;background:white;border-radius:12px;border:1px solid var(--border}
);
.footer{text-align:center;color:var(--muted);font-size:11px;padding:25px}
@media(max-width:1150px){
  .tool-grid{grid-template-columns:repeat(4,1fr)}
  .dashboard-grid{grid-template-columns:1fr 1fr}
  .bottom-grid{grid-template-columns:1fr 1fr}
}
@media(max-width:750px){
  .sidebar{width:65px;padding:12px 6px}
  .brand{margin:8px auto 22px}.brand-text,.nav .label,.pro,.sidebar-bottom .label{display:none}
  .nav button{justify-content:center;padding:12px 4px}
  .nav .ico{font-size:20px}
  .main{padding:16px}
  .hero{padding:23px}
  .dashboard-grid,.bottom-grid{grid-template-columns:1fr}
  .tool-grid{grid-template-columns:repeat(2,1fr)}
  .hero:after{opacity:.5}
}
</style>
</head>
<body>
<div class="shell">
<aside class="sidebar">
  <div class="brand"><div class="logo">🪐</div><div class="brand-text">OUTSET<small>3.0</small></div></div>
  <nav class="nav" id="nav">
    <button class="active" data-page="home"><span class="ico">⌂</span><span class="label">Home</span></button>
    <button data-page="focus"><span class="ico">⏱</span><span class="label">Focus</span></button>
    <button data-page="learn"><span class="ico">📚</span><span class="label">Learn</span></button>
    <button data-page="code"><span class="ico">⌘</span><span class="label">Code</span></button>
    <button data-page="studio"><span class="ico">🎨</span><span class="label">Studio</span></button>
    <button data-page="finance"><span class="ico">💳</span><span class="label">Finance</span></button>
    <button data-page="life"><span class="ico">♥</span><span class="label">Life</span></button>
    <button data-page="utilities"><span class="ico">🔧</span><span class="label">Utilities</span></button>
    <button data-page="assistant"><span class="ico">✦</span><span class="label">AI Assistant</span></button>
    <div class="nav-divider"></div>
    <button data-page="settings"><span class="ico">⚙</span><span class="label">Settings</span></button>
  </nav>
  <div class="sidebar-bottom">
    <div class="pro"><h4>✨ Outset Space</h4><p>Your ideas. Your tools. Your next step.</p></div>
  </div>
</aside>

<main class="main">
<header class="topbar">
  <div class="search-wrap"><input class="search" id="search" placeholder="⌕  Search Outset tools...  (Ctrl + K"></div>
  <div class="top-actions">
    <button class="iconbtn" id="theme" title="Toggle theme">☀</button>
    <button class="iconbtn" title="Outset">✦</button>
  </div>
</header>

<!-- HOME -->
<section class="page active" id="home">
  <div class="hero">
    <div class="hero-content">
      <div class="hero-label">YOUR PERSONAL DIGITAL UNIVERSE</div>
      <h1>Welcome to<br><span>OUTSET-3.0</span></h1>
      <p>Dream. Plan. Create. Achieve.<br>Your all-in-one space for productivity, learning, creativity and more.</p>
      <button class="btn" onclick="showPage('utilities')">Explore All Tools →</button>
    </div>
  </div>

  <div class="section card">
    <div class="section-head"><h2>✨ Quick Launch</h2><button class="btn secondary small" onclick="showPage('utilities')">View all →</button></div>
    <div class="tool-grid">
      <div class="tool" onclick="showPage('focus')"><div class="emoji">⚡</div><div class="name">Focus Timer</div></div>
      <div class="tool" onclick="showPage('learn')"><div class="emoji">📚</div><div class="name">Notes</div></div>
      <div class="tool" onclick="showPage('code')"><div class="emoji">💻</div><div class="name">Code Playground</div></div>
      <div class="tool" onclick="showPage('studio')"><div class="emoji">🎨</div><div class="name">Design Studio</div></div>
      <div class="tool" onclick="showPage('utilities')"><div class="emoji">🧮</div><div class="name">Calculator</div></div>
      <div class="tool" onclick="showPage('finance')"><div class="emoji">📊</div><div class="name">Expense Tracker</div></div>
      <div class="tool" onclick="showPage('life')"><div class="emoji">🌱</div><div class="name">Habit Tracker</div></div>
      <div class="tool" onclick="showPage('assistant')"><div class="emoji">✨</div><div class="name">AI Assistant</div></div>
    </div>
  </div>

  <div class="dashboard-grid section">
    <div class="card">
      <div class="section-head"><h2>📈 Your Progress</h2></div>
      <div class="progress-ring"><div class="progress-inner"><div><strong id="progressNum">0%</strong><br><span>Tasks complete</span></div></div></div>
      <p style="text-align:center;color:var(--muted);font-size:12px">Keep taking small steps!</p>
      <ul class="checklist" id="homeTasks"></ul>
    </div>
    <div class="card">
      <div class="section-head"><h2>🗓️ Today's Planner</h2><button class="btn secondary small" onclick="showPage('life')">Open planner</button></div>
      <div id="homeSchedule"></div>
      <button class="btn small" onclick="showPage('life')">Add an event +</button>
    </div>
    <div class="card">
      <div class="section-head"><h2>✦ Inspiration</h2></div>
      <p class="quote">“Small steps lead to big changes.”</p>
      <p style="color:var(--muted);font-size:12px">Build something today that your future self will thank you for.</p>
    </div>
  </div>

  <div class="bottom-grid section">
    <div class="card">
      <div class="section-head"><h2>🕘 Recently Used</h2></div>
      <div class="recent">
        <button onclick="showPage('learn')">📚 Notes</button>
        <button onclick="showPage('code')">💻 Code</button>
        <button onclick="showPage('finance')">💳 Finance</button>
        <button onclick="showPage('studio')">🎨 Studio</button>
        <button onclick="showPage('focus')">⚡ Focus</button>
      </div>
    </div>
    <div class="card"><h2>💡 Fun Fact</h2><p>A group of flamingos is called a flamboyance!</p></div>
    <div class="card"><h2>🪐 Explore Outset</h2><p>Discover tools, ideas, and possibilities.</p><button class="btn small" onclick="showPage('utilities')">Explore →</button></div>
  </div>
</section>

<!-- FOCUS -->
<section class="page toolpage" id="focus">
  <h1 class="page-title">⚡ Focus Timer</h1><p class="subtitle">Make time for what matters.</p>
  <div class="card" style="max-width:500px">
    <div class="timer-display" id="timerDisplay">25:00</div>
    <div class="row" style="justify-content:center">
      <button class="btn" id="timerStart">Start</button>
      <button class="btn secondary" id="timerReset">Reset</button>
    </div>
    <p style="text-align:center;color:var(--muted)">Pomodoro: 25 minutes focus · 5 minutes rest</p>
    <div class="row" style="justify-content:center;margin-top:15px">
      <button class="btn secondary small" onclick="setTimer(25)">25 min</button>
      <button class="btn secondary small" onclick="setTimer(5)">5 min</button>
      <button class="btn secondary small" onclick="setTimer(15)">15 min</button>
    </div>
  </div>
</section>

<!-- LEARN / NOTES -->
<section class="page toolpage" id="learn">
  <h1 class="page-title">📚 Outset Learn</h1><p class="subtitle">Capture ideas, notes and knowledge.</p>
  <div class="card">
    <input class="field" id="noteTitle" placeholder="Note title">
    <textarea class="field" id="noteText" placeholder="Write your notes here..."></textarea>
    <div class="row"><button class="btn" onclick="saveNote()">Save Note</button><button class="btn secondary" onclick="clearNote()">Clear</button></div>
  </div>
  <div class="section card"><h2>Your Saved Notes</h2><div id="notesList"></div></div>
</section>

<!-- CODE -->
<section class="page toolpage" id="code">
  <h1 class="page-title">💻 Code Playground</h1><p class="subtitle">Experiment with HTML, CSS and JavaScript.</p>
  <div class="card">
    <label>HTML</label><textarea class="field codearea" id="htmlCode"><<span></span>h1>Hello Outset!<</span>/h1>
<p>My first playground.</p></textarea>
    <label>CSS</label><textarea class="field codearea" id="cssCode">body { font-family: Arial; padding: 20px; color: #6650bd; }
h1 { color: #895cff; }</textarea>
    <label>JavaScript</label><textarea class="field codearea" id="jsCode">console.log("Hello Outset!");</textarea>
    <button class="btn" onclick="runCode()">▶ Run Code</button>
  </div>
  <div class="section card"><h2>Live Preview</h2><iframe class="preview" id="preview" sandbox="allow-scripts"></iframe></div>
</section>

<!-- STUDIO -->
<section class="page toolpage" id="studio">
  <h1 class="page-title">🎨 Design Studio</h1><p class="subtitle">Create colour combinations for your next design.</p>
  <div class="card">
    <button class="btn" onclick="generatePalette()">Generate Palette</button>
    <div class="swatches" id="swatches"></div>
  </div>
</section>

<!-- FINANCE -->
<section class="page toolpage" id="finance">
  <h1 class="page-title">💳 Expense Tracker</h1><p class="subtitle">Track your spending locally in this browser.</p>
  <div class="card">
    <input class="field" id="expenseName" placeholder="Expense name">
    <input class="field" id="expenseAmount" type="number" min="0" placeholder="Amount (₹)">
    <div class="row"><button class="btn" onclick="addExpense()">Add Expense</button></div>
    <h2>Total: ₹<span id="expenseTotal">0</span></h2>
    <div id="expenseList"></div>
  </div>
</section>

<!-- LIFE -->
<section class="page toolpage" id="life">
  <h1 class="page-title">🌱 Outset Life</h1><p class="subtitle">Habits, tasks and simple planning.</p>
  <div class="card">
    <h2>Tasks</h2>
    <div class="row"><input class="field" id="taskInput" placeholder="Add a task..." style="flex:1"><button class="btn" onclick="addTask()">Add</button></div>
    <div id="taskList"></div>
  </div>
  <div class="section card">
    <h2>Habits</h2>
    <div class="row"><input class="field" id="habitInput" placeholder="Add a habit..." style="flex:1"><button class="btn" onclick="addHabit()">Add</button></div>
    <div id="habitList"></div>
  </div>
  <div class="section card">
    <h2>Planner</h2>
    <div class="row"><input class="field" id="eventName" placeholder="Event" style="flex:1"><input class="field" id="eventTime" type="datetime-local"><button class="btn" onclick="addEvent()">Add event</button></div>
    <div id="eventList"></div>
  </div>
</section>

<!-- UTILITIES -->
<section class="page toolpage" id="utilities">
  <h1 class="page-title">🔧 Outset Utilities</h1><p class="subtitle">Everyday tools, all in one place.</p>
  <div class="card calculator">
    <h2>🧮 Calculator</h2><div class="card calc-display" id="calcDisplay">0</div>
    <div class="calc-grid" id="calcGrid"></div>
  </div>
  <div class="section card">
    <h2>🔤 Text Utilities</h2>
    <textarea class="field" id="textUtility" placeholder="Enter or paste text..."></textarea>
    <div class="row">
      <button class="btn small" onclick="transformText('upper')">UPPERCASE</button>
      <button class="btn small" onclick="transformText('lower')">lowercase</button>
      <button class="btn small" onclick="transformText('title')">Title Case</button>
      <button class="btn small" onclick="transformText('trim')">Remove extra spaces</button>
      <button class="btn secondary small" onclick="copyText()">Copy</button>
    </div>
    <p id="textCount" style="color:var(--muted)">0 words · 0 characters</p>
  </div>
  <div class="section card">
    <h2>🔄 Quick Converter</h2>
    <div class="row">
      <input class="field" type="number" id="convertInput" placeholder="Enter value" style="flex:1">
      <select class="field" id="convertType" style="flex:1">
        <option value="km">Kilometres → Miles</option>
        <option value="mi">Miles → Kilometres</option>
        <option value="kg">Kilograms → Pounds</option>
        <option value="lb">Pounds → Kilograms</option>
        <option value="c">Celsius → Fahrenheit</option>
        <option value="f">Fahrenheit → Celsius</option>
      </select>
      <button class="btn" onclick="convert()">Convert</button>
    </div>
    <h3 id="convertResult"></h3>
  </div>
  <div class="section card">
    <h2>🔐 Password Generator</h2>
    <div class="row"><input class="field" id="passLength" type="number" min="8" max="64" value="16" style="max-width:120px"><button class="btn" onclick="makePassword()">Generate</button><button class="btn secondary" onclick="copyPassword()">Copy</button></div>
    <input class="field" id="passwordResult" readonly placeholder="Generated password appears here">
  </div>
</section>

<!-- ASSISTANT -->
<section class="page toolpage" id="assistant">
  <h1 class="page-title">✨ Outset Intelligence</h1><p class="subtitle">Your smart tool space.</p>
  <div class="card">
    <h2>Idea Generator</h2>
    <p>Choose a category to generate a random idea.</p>
    <select class="field" id="ideaCategory">
      <option value="project">Project ideas</option><option value="business">Business ideas</option>
      <option value="creative">Creative ideas</option><option value="study">Study challenges</option>
    </select>
    <button class="btn" onclick="generateIdea()">Generate idea</button>
    <div class="card section" id="ideaResult">Your next idea will appear here.</div>
    <p style="color:var(--muted);font-size:12px">This is an offline idea generator, not connected to a live AI service.</p>
  </div>
</section>

<!-- SETTINGS -->
<section class="page toolpage" id="settings">
  <h1 class="page-title">⚙ Settings</h1><p class="subtitle">Customize your Outset workspace.</p>
  <div class="card">
    <h2>Appearance</h2><button class="btn" onclick="toggleTheme()">Toggle Light / Dark Mode</button>
    <p>Theme choice is saved in this browser.</p>
    <h2>Data</h2><p>Your notes, tasks, habits and expenses are saved locally in this browser.</p>
    <button class="btn secondary" onclick="exportData()">Export Outset Data</button>
    <button class="btn secondary" onclick="clearAllData()">Clear saved data</button>
  </div>
</section>

<footer class="footer">OUTSET-3.0 · Dream. Plan. Create. Achieve.</footer>
</main>
</div>

<script>
const $ = id => document.getElementById(id);
const get = (key, fallback=[]) => {try{return JSON.parse(localStorage.getItem("outset_"+key)) ?? fallback}catch{return fallback}};
const put = (key,value) => localStorage.setItem("outset_"+key,JSON.stringify(value));

/* NAVIGATION */
function showPage(page){
  document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
  $(page)?.classList.add("active");
  document.querySelectorAll("#nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===page));
  window.scrollTo({top:0,behavior:"smooth"});
}
$("nav")?.addEventListener("click",e=>{});
$("nav");
document.querySelectorAll("#nav button").forEach(b=>b.onclick=()=>showPage(b.dataset.page));

/* THEME */
if(get("theme","dark")==="light")document.body.classList.add("light");
function toggleTheme(){document.body.classList.toggle("light");put("theme",document.body.classList.contains("light")?"light":"dark")}
$("theme").onclick=toggleTheme;

/* SEARCH */
const searchable=["home","focus","learn","code","studio","finance","life","utilities","assistant","settings"];
$("search").addEventListener("input",e=>{
  const v=e.target.value.toLowerCase().trim();
  if(!v)return;
  const map={home:["home","dashboard"],focus:["focus","timer","pomodoro"],learn:["learn","notes","flashcards","study"],code:["code","html","javascript","css","playground"],studio:["studio","design","color","palette"],finance:["finance","expense","budget"],life:["life","habit","task","planner","schedule"],utilities:["utilities","calculator","convert","text","password"],assistant:["assistant","idea","ai"],settings:["settings","theme","data"]};
  const found=searchable.find(p=>map[p].some(w=>v.includes(w)));
  if(found)showPage(found);
});
document.addEventListener("keydown",e=>{
  if((e.ctrlKey||e.metaKey)&&e.key.toLowerCase()==="k"){e.preventDefault();$("search").focus()}
  if(e.key==="Escape"){$("search").value="";$("search").blur()}
});

/* TIMER */
let timerSeconds=1500,timerRemaining=1500,timerInterval=null;
function displayTimer(){ $("timerDisplay").textContent=String(Math.floor(timerRemaining/60)).padStart(2,"0")+":"+String(timerRemaining%60).padStart(2,"0")}
function setTimer(min){timerSeconds=min*60;timerRemaining=timerSeconds;clearInterval(timerInterval);timerInterval=null;$("timerStart").textContent="Start";displayTimer()}
$("timerStart").onclick=()=>{
 if(timerInterval){clearInterval(timerInterval);timerInterval=null;$("timerStart").textContent="Resume";return}
 $("timerStart").textContent="Pause";
 timerInterval=setInterval(()=>{timerRemaining--;displayTimer();if(timerRemaining<=0){clearInterval(timerInterval);timerInterval=null;$("timerStart").textContent="Start";alert("Timer complete! Nice work.");}},1000);
};
$("timerReset").onclick=()=>setTimer(timerSeconds/60);

/* NOTES */
function saveNote(){
 const title=$("noteTitle").value.trim(),text=$("noteText").value.trim();
 if(!title&&!text)return alert("Write a note first.");
 let notes=get("notes");notes.unshift({title:title||"Untitled",text,created:new Date().toLocaleString()});put("notes",notes);
 clearNote();renderNotes();
}
function clearNote(){$("noteTitle").value="";$("noteText").value=""}
function renderNotes(){
 $("notesList").innerHTML="";
 get("notes").forEach((n,i)=>{
  const d=document.createElement("div");d.className="list-item";
  d.innerHTML="<div><strong></strong><p style='white-space:pre-wrap;color:var(--muted)'></p><small>"+n.created+"</small></div><button class='delete'>Delete</button>";
  d.querySelector("strong").textContent=n.title;d.querySelector("p").textContent=n.text;
  d.querySelector("button").onclick=()=>{let a=get("notes");a.splice(i,1);put("notes",a);renderNotes()};
  $("notesList").append(d);
 });
}

/* TASKS */
function addTask(){
 const t=$("taskInput").value.trim();if(!t)return;
 const a=get("tasks");a.push({text:t,done:false});put("tasks",a);$("taskInput").value="";renderTasks();
}
function renderTasks(){
 const tasks=get("tasks");$("taskList").innerHTML="";$("homeTasks").innerHTML="";
 tasks.forEach((t,i)=>{
  const row=document.createElement("div");row.className="list-item";
  row.innerHTML="<input type='checkbox'><span></span><button class='delete'>×</button>";
  row.querySelector("input").checked=t.done;row.querySelector("span").textContent=t.text;
  if(t.done)row.querySelector("span").style.textDecoration="line-through";
  row.querySelector("input").onchange=e=>{let a=get("tasks");a[i].done=e.target.checked;put("tasks",a);renderTasks()};
  row.querySelector("button").onclick=()=>{let a=get("tasks");a.splice(i,1);put("tasks",a);renderTasks()};
  $("taskList").append(row);
  if(i<4){const li=document.createElement("li");li.innerHTML="<input type='checkbox'> <span></span>";
   li.querySelector("input").checked=t.done;li.querySelector("span").textContent=t.text;
   li.querySelector("input").onchange=e=>{let a=get("tasks");a[i].done=e.target.checked;put("tasks",a);renderTasks()};
   $("homeTasks").append(li);
  }
 });
 const done=tasks.filter(t=>t.done).length,percent=tasks.length?Math.round(done/tasks.length*100):0;
 $("progressNum").textContent=percent+"%";
 document.querySelector(".progress-ring").style.background=`conic-gradient(#a990ff ${percent}%,#42466f 0)`;
}
$("taskInput").addEventListener("keydown",e=>{if(e.key==="Enter")addTask()});

/* HABITS */
function addHabit(){const v=$("habitInput").value.trim();if(!v)return;const a=get("habits");a.push({text:v,done:false});put("habits",a);$("habitInput").value="";renderHabits()}
function renderHabits(){
 $("habitList").innerHTML="";
 get("habits").forEach((h,i)=>{
  const row=document.createElement("div");row.className="list-item";
  row.innerHTML="<input type='checkbox'><span></span><button class='delete'>×</button>";
  row.querySelector("input").checked=h.done;row.querySelector("span").textContent=h.text;
  row.querySelector("input").onchange=e=>{let a=get("habits");a[i].done=e.target.checked;put("habits",a);renderHabits()};
  row.querySelector("button").onclick=()=>{let a=get("habits");a.splice(i,1);put("habits",a);renderHabits()};
  $("habitList").append(row);
 });
}

/* EVENTS / PLANNER */
function addEvent(){
 const name=$("eventName").value.trim(),time=$("eventTime").value;if(!name||!time)return alert("Enter an event and time.");
 const a=get("events");a.push({name,time});a.sort((x,y)=>x.time.localeCompare(y.time));put("events",a);$("eventName").value="";renderEvents();
}
function renderEvents(){
 $("eventList").innerHTML="";$("homeSchedule").innerHTML="";
 get("events").forEach((e,i)=>{
  const row=document.createElement("div");row.className="list-item";
  row.innerHTML="<span></span><small></small><button class='delete'>×</button>";
  row.querySelector("span").textContent=e.name;row.querySelector("small").textContent=new Date(e.time).toLocaleString();
  row.querySelector("button").onclick=()=>{let a=get("events");a.splice(i,1);put("events",a);renderEvents()};
  $("eventList").append(row);
  const home=document.createElement("div");home.className="schedule-row";
  const time=document.createElement("time");time.textContent=new Date(e.time).toLocaleTimeString([], {hour:"2-digit",minute:"2-digit"});
  const span=document.createElement("span");span.textContent=e.name;home.append(time,span);$("homeSchedule").append(home);
 });
}

/* EXPENSES */
function addExpense(){
 const name=$("expenseName").value.trim(),amount=Number($("expenseAmount").value);
 if(!name||amount<=0)return alert("Enter a name and a valid amount.");
 const a=get("expenses");a.push({name,amount});put("expenses",a);$("expenseName").value="";$("expenseAmount").value="";renderExpenses();
}
function renderExpenses(){
 $("expenseList").innerHTML="";let total=0;
 get("expenses").forEach((e,i)=>{total+=e.amount;const row=document.createElement("div");row.className="list-item";
 row.innerHTML="<span></span><strong></strong><button class='delete'>×</button>";
 row.querySelector("span").textContent=e.name;row.querySelector("strong").textContent="₹"+e.amount.toFixed(2);
 row.querySelector("button").onclick=()=>{let a=get("expenses");a.splice(i,1);put("expenses",a);renderExpenses()};
 $("expenseList").append(row)});
 $("expenseTotal").textContent=total.toFixed(2);
}

/* CALCULATOR */
let calcValue="";
const keys=["C","⌫","÷","×","7","8","9","−","4","5","6","+","1","2","3","=","0",".","%"];
function renderCalc(){
 const g=$("calcGrid");g.innerHTML="";
 keys.forEach(k=>{const b=document.createElement("button");b.textContent=k;b.onclick=()=>calcPress(k);g.append(b)});
}
function calcPress(k){
 if(k==="C")calcValue="";
 else if(k==="⌫")calcValue=calcValue.slice(0,-1);
 else if(k==="="){
  try{
   let expression=calcValue.replace(/×/g,"*").replace(/÷/g,"/").replace(/−/g,"-");
   if(!/^[0-9+\-*/%.() ]+$/.test(expression))throw Error();
   calcValue=String(Function('"use strict";return ('+expression+')')());
   if(!Number.isFinite(Number(calcValue)))throw Error();
  }catch{calcValue="Error"}
 }else calcValue+=""+k;
 $("calcDisplay").textContent=calcValue||"0";
}

/* TEXT TOOLS */
function transformText(type){
 let v=$("textUtility").value;
 if(type==="upper")v=v.toUpperCase();
 if(type==="lower")v=v.toLowerCase();
 if(type==="title")v=v.toLowerCase().replace(/\b\w/g,c=>c.toUpperCase());
 if(type==="trim")v=v.replace(/\s+/g," ").trim();
 $("textUtility").value=v;updateTextCount();
}
function updateTextCount(){let v=$("textUtility").value;$("textCount").textContent=v.trim().split(/\s+/).filter(Boolean).length+" words · "+v.length+" characters"}
$("textUtility").addEventListener("input",updateTextCount);
async function copyText(){try{await navigator.clipboard.writeText($("textUtility").value);alert("Copied!")}catch{alert("Clipboard unavailable.")}}

/* CONVERTER */
function convert(){
 const n=Number($("convertInput").value),t=$("convertType").value;if($("convertInput").value==="")return;
 let v,u;
 if(t==="km"){v=n*.621371;u=" miles"}if(t==="mi"){v=n/0.621371;u=" km"}
 if(t==="kg"){v=n*2.20462;u=" lb"}if(t==="lb"){v=n/2.20462;u=" kg"}
 if(t==="c"){v=n*9/5+32;u=" °F"}if(t==="f"){v=(n-32)*5/9;u=" °C"}
 $("convertResult").textContent=v.toFixed(3)+u;
}

/* PASSWORD */
function makePassword(){
 const len=Math.min(64,Math.max(8,Number($("passLength").value)||16));
 const chars="ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz23456789!@#$%&*";
 let out="";
 for(let i=0;i<len;i++)out+=chars[Math.floor(Math.random()*chars.length)];
 $("passwordResult").value=out;
}
async function copyPassword(){try{await navigator.clipboard.writeText($("passwordResult").value);alert("Copied!")}catch{alert("Clipboard unavailable")}}

/* COLOR PALETTE */
function generatePalette(){
 $("swatches").innerHTML="";
 for(let i=0;i<5;i++){
  const hue=Math.floor(Math.random()*360),sat=60+Math.floor(Math.random()*25),light=45+Math.floor(Math.random()*20);
  const color=`hsl(${hue} ${sat}% ${light}%)`;
  const box=document.createElement("div");box.className="swatch";
  box.innerHTML="<div class='swatch-color'></div><small></small>";
  box.querySelector(".swatch-color").style.background=color;
  box.querySelector("small").textContent=color;
  box.onclick=async()=>{try{await navigator.clipboard.writeText(color);alert(color+" copied")}catch{}};
  $("swatches").append(box);
 }
}

/* CODE PREVIEW */
function runCode(){
 const html=$("htmlCode").value,css=$("cssCode").value,js=$("jsCode").value;
 $("preview").srcdoc=`<!DOCTYPE html><html><head><style>${css}</style></head><body>${html}<script>${js.replace(/<\/script/gi,"<\\/script")}<\/script></body></html>`;
}

/* IDEAS */
const ideas={
 project:["Build a personal portfolio website.","Create a simple quiz app.","Design a digital timetable.","Make a weather dashboard concept.","Create a mini game using JavaScript."],
 business:["Create a website for a local tutor.","Build a digital menu for a local shop.","Design a simple appointment page.","Create a social media post pack for a local business."],
 creative:["Invent a new planet and its ecosystem.","Design a brand with three colours.","Write a short mystery story.","Create a futuristic city concept."],
 study:["Revise one topic and teach it in 5 minutes.","Create 10 flashcards from today's lesson.","Solve 5 challenging questions.","Make a one-page summary of a chapter."]
};
function generateIdea(){const a=ideas[$("ideaCategory").value];$("ideaResult").textContent=a[Math.floor(Math.random()*a.length)]}

/* EXPORT & RESET */
function exportData(){
 const data={notes:get("notes"),tasks:get("tasks"),habits:get("habits"),events:get("events"),expenses:get("expenses")};
 const blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});
 const url=URL.createObjectURL(blob),a=document.createElement("a");
 a.href=url;a.download="outset-3.0-backup.json";a.click();URL.revokeObjectURL(url);
}
function clearAllData(){
 if(!confirm("Delete all saved Outset data from this browser?"))return;
 ["notes","tasks","habits","events","expenses"].forEach(k=>localStorage.removeItem("outset_"+k));
 renderNotes();renderTasks();renderHabits();renderEvents();renderExpenses();
}
function exportData(){const data={notes:get("notes"),tasks:get("tasks"),habits:get("habits"),events:get("events"),expenses:get("expenses")};const blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});const url=URL.createObjectURL(blob);const a=document.createElement("a");a.href=url;a.download="outset-3.0-backup.json";a.click();URL.revokeObjectURL(url)}

/* START */
renderNotes();renderTasks();renderHabits();renderEvents();renderExpenses();renderCalc();
</script>
</body>
</html>
<h1>Hello Outset!</h1>
<p>My first playground.</p>
.list-item {
  display: flex;
  gap: 10px;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid var(--border);
}
.list-item:last-child {
  border: 0;
}
