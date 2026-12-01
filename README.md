# penalty-challenge
// Variables used by Scriptable.

// icon-color: green; icon-glyph: trophy;

const web = new WebView();

const html = `

<!DOCTYPE html>

<html lang="ru">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">

<style>

*{box-sizing:border-box}

body{margin:0;background:radial-gradient(ellipse at top,#28563a,#07140d 75%);color:white;font-family:-apple-system,Arial;min-height:100vh}

.screen{display:none;min-height:100vh;padding:19px 15px 35px}

.screen.active{display:block}

h1{text-align:center;font-size:25px;margin:12px 0}

.sub{text-align:center;color:#a6c5ae;font-size:10px;letter-spacing:2px}

.logo{text-align:center;font-size:66px;margin-top:24px}

.card{background:#ffffff0d;border:1px solid #ffffff20;border-radius:17px;padding:15px;margin:12px 0}

.btn{width:100%;padding:15px;border:0;border-radius:13px;background:linear-gradient(130deg,#c7ff75,#5ce68b);color:#102014;font-weight:900;font-size:14px;margin-top:10px}

.secondary{background:#203b2a;color:white;border:1px solid #49634f}

.small{font-size:12px;color:#a9c0af;line-height:1.5}

.center{text-align:center}

.label{font-size:11px;letter-spacing:2px;color:#a6c5ae;margin:15px 0 8px}

input,select{width:100%;padding:13px;border-radius:11px;background:#142a1d;color:white;border:1px solid #49634f;font-size:15px}

.tabs{display:flex;gap:6px;overflow-x:auto;padding:5px 0 12px}

.tab{flex-shrink:0;border:1px solid #49634f;background:#142b1e;color:white;border-radius:10px;padding:10px;font-size:10px;font-weight:bold}

.tab.active{background:#c7ff75;color:#102014}

.bracketScroll{overflow-x:auto;padding-bottom:12px}

.bracket{display:grid;grid-template-columns:repeat(4,minmax(150px,1fr));gap:10px;min-width:640px}

.stage{display:flex;flex-direction:column;justify-content:space-around;gap:10px}

.stageTitle{text-align:center;font-size:10px;color:#c7ff75;font-weight:bold}

.pair{background:#142b1e;border:1px solid #385b40;border-radius:10px;padding:8px}

.teamLine{display:flex;justify-content:space-between;align-items:center;padding:6px 3px;border-bottom:1px solid #ffffff10;font-size:11px;gap:5px}

.teamLine:last-of-type{border:0}

.teamLine.winner{color:#c7ff75;font-weight:900}

.teamLine.mine{color:#8edcff;font-weight:900}

.teamName{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}

.pairInfo{text-align:center;color:#88a58e;font-size:9px;margin-top:5px}

.stadium{height:300px;position:relative;overflow:hidden;border-radius:17px;border:2px solid #719477;margin-top:14px;background:linear-gradient(#101b35 0%,#263d55 33%,#174b2b 34%,#24703b 65%,#164a2b 100%)}

.lights{position:absolute;top:0;left:0;right:0;height:35px;background:linear-gradient(90deg,#ffffff00,#ffffff70,#ffffff00);filter:blur(8px)}

.crowd{position:absolute;top:35px;left:0;right:0;height:36px;background:repeating-linear-gradient(90deg,#26394a 0 5px,#9cbd91 5px 7px,#314d54 7px 12px);opacity:.9}

.banner{position:absolute;top:72px;width:100%;text-align:center;font-size:10px;letter-spacing:3px;color:#d9ffad;font-weight:900}

.field{position:absolute;top:95px;left:5%;right:5%;bottom:0;border:2px solid #ffffff80;border-bottom:0;border-radius:50% 50% 0 0}

.goal{position:absolute;top:108px;left:50%;transform:translateX(-50%);width:205px;height:95px;border:5px solid white;border-bottom:0;background:repeating-linear-gradient(90deg,transparent 0 18px,#ffffff40 19px 20px),repeating-linear-gradient(0deg,transparent 0 17px,#ffffff40 18px 19px)}

.keeper{position:absolute;top:155px;left:50%;transform:translateX(-50%);font-size:49px;transition:left .35s ease}

.ball{position:absolute;bottom:22px;left:50%;transform:translateX(-50%);font-size:30px;transition:all .55s ease}

.ball.left{left:28%;top:145px;bottom:auto}

.ball.center{left:50%;top:130px;bottom:auto}

.ball.right{left:72%;top:145px;bottom:auto}

.directions{display:grid;grid-template-columns:repeat(3,1fr);gap:7px;margin-top:10px}

.directions button,.styles button{padding:13px 3px;border-radius:11px;border:1px solid #54725a;background:#193623;color:white;font-weight:bold;font-size:12px}

.styles{display:grid;grid-template-columns:repeat(3,1fr);gap:7px;margin-top:9px}

.styles button.active{background:#c7ff75;color:#102014}

.result{display:none;text-align:center;padding:13px;background:#203d2a;border:1px solid #72956e;border-radius:14px;margin-top:12px}

.result.show{display:block}

.scoreline{display:flex;align-items:center;justify-content:space-between;gap:5px}

.score{font-size:32px;font-weight:900;letter-spacing:3px}

.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}

.stat{background:#ffffff10;border-radius:12px;padding:12px 4px;text-align:center}

.stat b{display:block;font-size:21px}

.stat span{font-size:9px;color:#a8c3ad}

.bar{height:9px;background:#ffffff20;border-radius:20px;overflow:hidden;margin:10px 0}

.bar div{height:100%;background:#c7ff75;width:50%;transition:width .2s}

.overlay{position:fixed;inset:0;background:#000d;z-index:5;display:none;align-items:center;justify-content:center;padding:20px}

.overlay.show{display:flex}

.modal{background:#142b1e;border:1px solid #709078;border-radius:20px;padding:22px;width:100%;max-width:350px;text-align:center}

.confetti{font-size:30px;animation:fall 1.5s infinite alternate}

@keyframes fall{from{transform:translateY(-3px) rotate(-8deg)}to{transform:translateY(7px) rotate(8deg)}}

</style>

</head>

<body>

<section id="home" class="screen active">

 <div class="logo">⚽</div>

 <h1>PENALTY CHALLENGE</h1>

 <div class="sub">THE NEXT LEVEL • VERSION 6.0</div>

 <div class="card center" style="margin-top:30px">

  <div style="font-size:22px;font-weight:900">WELCOME TO THE STADIUM</div>

  <p class="small">Твоя футбольная история начинается здесь.</p>

 </div>

 <button class="btn" onclick="show('friendly')">⚽ БЫСТРАЯ ИГРА</button>

 <button class="btn secondary" onclick="openTournament()">🏆 ПЛЕЙ-ОФФ ЛЧ</button>

 <button class="btn secondary" onclick="show('career');renderCareer()">👤 МОЯ КАРЬЕРА</button>

 <button class="btn secondary" onclick="show('profile')">⚙️ ПРОФИЛЬ ИГРОКА</button>

</section>

<section id="friendly" class="screen">

 <h1>БЫСТРАЯ ИГРА</h1>

 <div class="sub">ВЫБЕРИ КОМАНДЫ</div>

 <div class="card">

  <div class="label">ТВОЯ КОМАНДА</div><select id="teamA"></select>

  <div class="label">СОПЕРНИК</div><select id="teamB"></select>

  <div class="label">СЛОЖНОСТЬ</div>

  <select id="difficulty">

   <option value="easy">Лёгкая</option>

   <option value="normal" selected>Средняя</option>

   <option value="hard">Сложная</option>

   <option value="legend">Легенда</option>

  </select>

 </div>

 <button class="btn" onclick="startFriendly()">НАЧАТЬ МАТЧ</button>

 <button class="btn secondary" onclick="show('home')">НАЗАД</button>

</section>

<section id="profile" class="screen">

 <h1>МОЙ ФУТБОЛИСТ</h1>

 <div class="sub">СОЗДАЙ СВОЕГО ИГРОКА</div>

 <div class="card">

  <div class="center" style="font-size:55px">🧑‍ футболист</div>

  <div class="label">ИМЯ ИГРОКА</div>

  <input id="playerName" maxlength="20" placeholder="Например, Руслан">

  <div class="label">НОМЕР НА ФУТБОЛКЕ</div>

  <select id="playerNumber"></select>

  <div class="label">ПОЗИЦИЯ</div>

  <select id="playerPosition">

   <option>Нападающий</option>

   <option>Полузащитник</option>

   <option>Защитник</option>

   <option>Вратарь</option>

  </select>

  <div class="label">ЛЮБИМЫЙ КЛУБ</div>

  <select id="playerClub"></select>

 </div>

 <button class="btn" onclick="saveProfile()">СОХРАНИТЬ ПРОФИЛЬ</button>

 <button class="btn secondary" onclick="show('home')">НАЗАД</button>

</section>

<section id="tournament" class="screen">

 <h1>🏆 ПЛЕЙ-ОФФ ЛЧ</h1>

 <div class="sub">KNOCKOUT TOURNAMENT</div>

 <div class="card center">

  <div style="font-size:30px">🏟️</div>

  <b id="tournamentStatus">ВЫБЕРИ СВОЮ КОМАНДУ</b>

  <p class="small">16 команд • 4 стадии • один победитель</p>

 </div>

 <div class="label">ТВОЯ КОМАНДА</div>

 <select id="uclTeam"></select>

 <button class="btn" onclick="startTournament()">НАЧАТЬ НОВЫЙ ТУРНИР</button>

 <button class="btn secondary" id="resumeBtn" style="display:none" onclick="resumeTournament()">ПРОДОЛЖИТЬ ТУРНИР</button>

 <div id="viewArea" style="display:none">

  <div class="label">ПРОСМОТР СЕТКИ</div>

  <div class="tabs" id="stageTabs"></div>

  <div class="bracketScroll"><div class="bracket" id="bracket"></div></div>

  <div class="small center" id="bracketHint">Полная сетка турнира.</div>

 </div>

 <button class="btn secondary" onclick="show('home')">ГЛАВНОЕ МЕНЮ</button>

</section>

<section id="game" class="screen">

 <div class="scoreline">

  <b id="gameA" style="font-size:11px">TEAM A</b>

  <div class="center">

   <div class="score"><span id="scoreA">0</span>:<span id="scoreB">0</span></div>

   <div class="small" id="roundText">ПЕНАЛЬТИ</div>

  </div>

  <b id="gameB" style="font-size:11px">TEAM B</b>

 </div>

 <div class="stadium">

  <div class="lights"></div><div class="crowd"></div>

  <div class="banner" id="stadiumBanner">WELCOME TO THE STADIUM</div>

  <div class="field"></div><div class="goal"></div>

  <div class="keeper" id="keeper">🧤</div>

  <div class="ball" id="ball">⚽</div>

 </div>

 <div class="card center">

  <div class="small" id="turnText">ТВОЙ УДАР</div>

  <b id="actionTitle">ВЫБЕРИ НАПРАВЛЕНИЕ</b>

  <p class="small" id="hint">Подготовься к удару!</p>

  <div class="label">ТОЧНОСТЬ УДАРА</div>

  <div class="bar"><div id="accuracyBar"></div></div>

  <div class="small" id="accuracyText">100%</div>

 </div>

 <div class="label">ТИП УДАРА</div>

 <div class="styles" id="styles">

  <button class="active" onclick="setStyle('normal',this)">ОБЫЧНЫЙ</button>

  <button onclick="setStyle('power',this)">💥 СИЛЬНЫЙ</button>

  <button onclick="setStyle('curve',this)">🌀 КРУЧЁНЫЙ</button>

 </div>

 <div class="directions" id="directions">

  <button onclick="playerAction('left')">↖ ЛЕВО</button>

  <button onclick="playerAction('center')">↑ ЦЕНТР</button>

  <button onclick="playerAction('right')">↗ ПРАВО</button>

 </div>

 <div class="result" id="result"></div>

 <button class="btn" id="nextBtn" style="display:none" onclick="nextKick()">ПРОДОЛЖИТЬ</button>

 <button class="btn secondary" onclick="leaveGame()">ВЫЙТИ</button>

</section>

<section id="finished" class="screen center">

 <div class="confetti" id="finishIcon">🏆</div>

 <h1 id="finishTitle">ПОБЕДА!</h1>

 <div class="sub">МАТЧ ЗАВЕРШЁН</div>

 <div class="card">

  <div class="score"><span id="finalA">0</span>:<span id="finalB">0</span></div>

  <div id="finalNames" class="small"></div>

  <p id="finalMessage"></p>

 </div>

 <button class="btn" id="finishNext" onclick="finishContinue()">ПРОДОЛЖИТЬ</button>

 <button class="btn secondary" onclick="show('home')">ГЛАВНОЕ МЕНЮ</button>

</section>

<section id="career" class="screen">

 <h1>МОЯ КАРЬЕРА</h1>

 <div class="sub">ТВОИ ДОСТИЖЕНИЯ</div>

 <div class="card center">

  <div style="font-size:55px">👤</div>

  <b id="careerName">ФУТБОЛИСТ</b>

  <div class="score" id="careerRating">60</div>

  <div class="small">ОБЩИЙ РЕЙТИНГ</div>

  <div class="bar"><div id="ratingBar"></div></div>

  <div class="small" id="careerDetails">Нападающий • №12</div>

 </div>

 <div class="stats">

  <div class="stat"><b id="cWins">0</b><span>ПОБЕДЫ</span></div>

  <div class="stat"><b id="cLoss">0</b><span>ПОРАЖЕНИЯ</span></div>

  <div class="stat"><b id="cMatches">0</b><span>МАТЧИ</span></div>

 </div>

 <div class="stats" style="margin-top:9px">

  <div class="stat"><b id="cGoals">0</b><span>ГОЛЫ</span></div>

  <div class="stat"><b id="cSaves">0</b><span>СЕЙВЫ</span></div>

  <div class="stat"><b id="cUCL">0</b><span>КУБКИ</span></div>

 </div>

 <div class="card">

  <b>🎖️ ДОСТИЖЕНИЯ</b>

  <p class="small" id="achievements"></p>

 </div>

 <button class="btn secondary" onclick="show('home')">НАЗАД</button>

</section>

<div class="overlay" id="notice">

 <div class="modal">

  <div style="font-size:50px" id="noticeIcon">🏆</div>

  <h2 id="noticeTitle">ПОБЕДА!</h2>

  <p class="small" id="noticeText"></p>

  <button class="btn" onclick="closeNotice()">ПОСМОТРЕТЬ СЕТКУ</button>

 </div>

</div>

<script>

const $=id=>document.getElementById(id);

const teams=[

"Реал Мадрид","Барселона","Интер","Милан","ПСЖ",

"Манчестер Сити","Манчестер Юнайтед","Ливерпуль",

"Арсенал","Челси","Бавария","Ювентус",

"Атлетико Мадрид","Боруссия Дортмунд","Наполи","Аякс",

"Бенфика","Порту","Рома","Тоттенхэм",

"Ньюкасл","Байер Леверкузен","Астон Вилла","Спартак Москва"

];

const roundNames=["1/8 ФИНАЛА","1/4 ФИНАЛА","ПОЛУФИНАЛ","ФИНАЛ"];

let stats={wins:0,loss:0,matches:0,goals:0,saves:0,ucl:0};

let profile={name:"Футболист",number:12,position:"Нападающий",club:"Барселона"};

let tournamentSave=null;

try{

 stats=Object.assign(stats,JSON.parse(localStorage.getItem("pc6stats")||"{}"));

 profile=Object.assign(profile,JSON.parse(localStorage.getItem("pc6profile")||"{}"));

 tournamentSave=JSON.parse(localStorage.getItem("pc6tournament")||"null");

}catch(e){}

function saveAll(){

 try{

  localStorage.setItem("pc6stats",JSON.stringify(stats));

  localStorage.setItem("pc6profile",JSON.stringify(profile));

 }catch(e){}

}

function show(id){

 document.querySelectorAll(".screen").forEach(s=>s.classList.remove("active"));

 $(id).classList.add("active");

}

function fillTeams(){

 ["teamA","teamB","uclTeam","playerClub"].forEach(id=>{

  teams.forEach(t=>{

   let o=document.createElement("option");

   o.value=t;o.textContent=t;$(id).appendChild(o);

  });

 });

 for(let i=1;i<=99;i++){

  let o=document.createElement("option");

  o.value=i;o.textContent=i;

  $("playerNumber").appendChild(o);

 }

 $("teamA").value="Реал Мадрид";

 $("teamB").value="Барселона";

 $("playerNumber").value=profile.number;

 $("playerName").value=profile.name;

 $("playerPosition").value=profile.position;

 $("playerClub").value=profile.club;

}

fillTeams();

function saveProfile(){

 profile={

  name:$("playerName").value.trim()||"Футболист",

  number:Number($("playerNumber").value),

  position:$("playerPosition").value,

  club:$("playerClub").value

 };

 saveAll();

 alert("Профиль сохранён!");

 show("career");

 renderCareer();

}

let userTeam="",currentOpponent="",currentRound=0;

let bracketRounds=[],selectedStage=-1;

let matchType="friendly",matchA="",matchB="";

let scoreA=0,scoreB=0,kick=0,side="A";

let waiting=false,suddenDeath=false,lastUserWon=false;

let shotStyle="normal",accuracy=100,accuracyTimer=null;

function shuffle(arr){

 let a=arr.slice();

 for(let i=a.length-1;i>0;i--){

  let j=Math.floor(Math.random()*(i+1));

  [a[i],a[j]]=[a[j],a[i]];

 }

 return a;

}

function openTournament(){

 show("tournament");

 $("viewArea").style.display=bracketRounds.length?"block":"none";

 $("resumeBtn").style.display=tournamentSave?"block":"none";

 if(tournamentSave){

  $("tournamentStatus").textContent="ЕСТЬ СОХРАНЁННЫЙ ТУРНИР";

 }

}

function persistTournament(){

 tournamentSave={

  userTeam:userTeam,

  currentRound:currentRound,

  bracketRounds:bracketRounds,

  selectedStage:selectedStage,

  active:true

 };

 try{localStorage.setItem("pc6tournament",JSON.stringify(tournamentSave))}catch(e){}

 $("resumeBtn").style.display="block";

}

function clearTournamentSave(){

 tournamentSave=null;

 try{localStorage.removeItem("pc6tournament")}catch(e){}

 $("resumeBtn").style.display="none";

}

function startTournament(){

 userTeam=$("uclTeam").value;

 let pool=shuffle(teams.filter(t=>t!==userTeam)).slice(0,15);

 pool.push(userTeam);

 let participants=shuffle(pool);

 bracketRounds=[];

 currentRound=0;

 selectedStage=-1;

 let first=[];

 for(let i=0;i<16;i+=2){

  first.push({

   a:participants[i],b:participants[i+1],

   user:participants[i]===userTeam||participants[i+1]===userTeam,

   winner:null,scoreA:null,scoreB:null

  });

 }

 bracketRounds.push(first);

 $("tournamentStatus").textContent="ТВОЯ КОМАНДА: "+userTeam;

 $("viewArea").style.display="block";

 renderTabs();

 renderBracket();

 persistTournament();

 beginUserMatch();

}

function resumeTournament(){

 if(!tournamentSave)return;

 userTeam=tournamentSave.userTeam;

 currentRound=tournamentSave.currentRound;

 bracketRounds=tournamentSave.bracketRounds;

 selectedStage=tournamentSave.selectedStage||-1;

 $("uclTeam").value=userTeam;

 $("tournamentStatus").textContent="ТВОЯ КОМАНДА: "+userTeam;

 $("viewArea").style.display="block";

 renderTabs();

 renderBracket();

 beginUserMatch();

}

function renderTabs(){

 const tabs=$("stageTabs");

 tabs.innerHTML="";

 let all=document.createElement("button");

 all.className="tab"+(selectedStage===-1?" active":"");

 all.textContent="ВСЯ СЕТКА";

 all.onclick=()=>{selectedStage=-1;renderTabs();renderBracket()};

 tabs.appendChild(all);

 roundNames.forEach((name,index)=>{

  let b=document.createElement("button");

  b.className="tab"+(selectedStage===index?" active":"");

  b.textContent=name;

  b.onclick=()=>{selectedStage=index;renderTabs();renderBracket()};

  tabs.appendChild(b);

 });

}

function makePair(m){

 let p=document.createElement("div");

 p.className="pair";

 [m.a,m.b].forEach((team,index)=>{

  let line=document.createElement("div");

  line.className="teamLine";

  if(m.winner===team)line.classList.add("winner");

  if(team===userTeam)line.classList.add("mine");

  let name=document.createElement("span");

  name.className="teamName";

  name.textContent=team;

  let score=document.createElement("span");

  score.textContent=(index===0?m.scoreA:m.scoreB)===null?"—":(index===0?m.scoreA:m.scoreB);

  line.append(name,score);

  p.appendChild(line);

 });

 let info=document.createElement("div");

 info.className="pairInfo";

 info.textContent=m.winner?(m.user?"ТВОЙ МАТЧ":"ЗАВЕРШЁН"):"ОЖИДАЕТСЯ";

 p.appendChild(info);

 return p;

}

function renderBracket(){

 const root=$("bracket");

 root.innerHTML="";

 let indexes=selectedStage===-1?[0,1,2,3]:[selectedStage];

 indexes.forEach(index=>{

  let stage=document.createElement("div");

  stage.className="stage";

  let title=document.createElement("div");

  title.className="stageTitle";

  title.textContent=roundNames[index];

  stage.appendChild(title);

  let matches=bracketRounds[index]||[];

  if(!matches.length){

   let empty=document.createElement("div");

   empty.className="pair center small";

   empty.textContent="Матчи ещё не определены";

   stage.appendChild(empty);

  }else{

   matches.forEach(m=>stage.appendChild(makePair(m)));

  }

  root.appendChild(stage);

 });

 $("bracketHint").textContent=selectedStage===-1?

 "Полная сетка турнира. Листай по горизонтали.":

 "Просмотр стадии: "+roundNames[selectedStage];

}

function beginUserMatch(){

 let m=bracketRounds[currentRound].find(x=>x.a===userTeam||x.b===userTeam);

 if(!m)return;

 currentOpponent=m.a===userTeam?m.b:m.a;

 matchA=userTeam;

 matchB=currentOpponent;

 matchType="ucl";

 persistTournament();

 startShootout();

}

function startFriendly(){

 matchA=$("teamA").value;

 matchB=$("teamB").value;

 if(matchA===matchB){alert("Выбери разные команды!");return}

 matchType="friendly";

 startShootout();

}

function startShootout(){

 scoreA=0;scoreB=0;kick=0;side="A";

 waiting=false;suddenDeath=false;

 $("gameA").textContent=matchA;

 $("gameB").textContent=matchB;

 $("scoreA").textContent=0;

 $("scoreB").textContent=0;

 $("roundText").textContent=matchType==="ucl"?roundNames[currentRound]:"ТОВАРИЩЕСКАЯ ИГРА";

 $("stadiumBanner").textContent=matchType==="ucl"?"UEFA CHAMPIONS LEAGUE":"PENALTY CHALLENGE";

 $("result").classList.remove("show");

 $("nextBtn").style.display="none";

 $("styles").style.display="grid";

 $("directions").style.display="grid";

 show("game");

 beginKick();

}

function setStyle(style,button){

 shotStyle=style;

 document.querySelectorAll(".styles button").forEach(b=>b.classList.remove("active"));

 button.classList.add("active");

}

function beginKick(){

 waiting=false;

 $("ball").className="ball";

 $("keeper").style.left="50%";

 $("result").classList.remove("show");

 $("nextBtn").style.display="none";

 $("directions").style.display="grid";

 $("accuracyBar").style.width="50%";

 accuracy=50;

 if(accuracyTimer)clearInterval(accuracyTimer);

 accuracyTimer=setInterval(()=>{

  accuracy+=Math.random()<.5?5:-5;

  if(accuracy>100)accuracy=100;

  if(accuracy<5)accuracy=5;

  $("accuracyBar").style.width=accuracy+"%";

  $("accuracyText").textContent=accuracy+"%";

 },110);

 if(side==="A"){

  $("turnText").textContent="ТВОЯ КОМАНДА БЬЁТ";

  $("actionTitle").textContent="ВЫБЕРИ НАПРАВЛЕНИЕ";

  $("hint").textContent=matchA+" — твой удар";

  $("styles").style.display="grid";

 }else{

  $("turnText").textContent="СОПЕРНИК БЬЁТ";

  $("actionTitle").textContent="ВЫБЕРИ СТОРОНУ ПРЫЖКА";

  $("hint").textContent="Попробуй отразить удар!";

  $("styles").style.display="none";

 }

}

function randomDir(){

 return ["left","center","right"][Math.floor(Math.random()*3)];

}

function playerAction(dir){

 if(waiting)return;

 if(accuracyTimer)clearInterval(accuracyTimer);

 let shot,save;

 if(side==="A"){

  shot=dir;

  save=randomDir();

 }else{

  shot=randomDir();

  save=dir;

 }

 resolveKick(shot,save);

}

function resolveKick(shot,save){

 waiting=true;

 $("directions").style.display="none";

 $("keeper").style.transition="none";

 $("keeper").style.left="50%";

 void $("keeper").offsetWidth;

 $("keeper").style.transition="left .38s ease";

 $("keeper").style.left=save==="left"?"25%":save==="right"?"75%":"50%";

 $("ball").className="ball "+shot;

 let difficulty=$("difficulty")?.value||"normal";

 let chance={easy:.28,normal:.48,hard:.66,legend:.80}[difficulty];

 let styleBonus=shotStyle==="power"?.08:shotStyle==="curve"?.05:0;

 let precision=side==="A"?accuracy:75;

 setTimeout(()=>{

  let stylePenalty=shotStyle==="power"?.13:shotStyle==="curve"?.07:0;

  let goal=shot!==save||Math.random()>(chance+styleBonus-stylePenalty+(100-precision)/180);

  if(goal){

   if(side==="A"){scoreA++;stats.goals++}

   else scoreB++;

  }else if(side==="B"){

   stats.saves++;

  }

  $("scoreA").textContent=scoreA;

  $("scoreB").textContent=scoreB;

  $("result").classList.add("show");

  $("result").innerHTML="<b style='font-size:23px'>"+(goal?"⚽ ГОЛ!":"🧤 СЕЙВ!")+"</b><p class='small'>"+(goal?"Мяч в сетке!":"Удар отражён!")+"</p>";

  $("nextBtn").style.display="block";

  $("directions").style.display="none";

 },650);

}

function nextKick(){

 if(!$("result").classList.contains("show"))return;

 $("result").classList.remove("show");

 $("nextBtn").style.display="none";

 if(side==="A")side="B";

 else{

  side="A";

  kick++;

  if(kick>=5){

   if(scoreA!==scoreB){finishShootout();return}

   suddenDeath=true;

  }

  if(suddenDeath&&kick>5&&scoreA!==scoreB){finishShootout();return}

 }

 if(suddenDeath)$("roundText").textContent="СЕРИЯ ДО ПЕРВОЙ ОШИБКИ";

 beginKick();

}

function simulateComputerMatch(m){

 let a=Math.floor(Math.random()*6);

 let b=Math.floor(Math.random()*6);

 if(a===b){if(Math.random()<.5)a++;else b++}

 m.scoreA=a;m.scoreB=b;

 m.winner=a>b?m.a:m.b;

}

function finishShootout(){

 let winner=scoreA>scoreB?matchA:matchB;

 lastUserWon=winner===userTeam;

 stats.matches++;

 if(lastUserWon)stats.wins++;else stats.loss++;

 saveAll();

 $("finishTitle").textContent=lastUserWon?"ПОБЕДА!":"ПОРАЖЕНИЕ";

 $("finishIcon").textContent=lastUserWon?"🏆":"⚽";

 $("finalA").textContent=scoreA;

 $("finalB").textContent=scoreB;

 $("finalNames").textContent=matchA+" — "+matchB;

 $("finalMessage").textContent=winner+" проходит дальше!";

 $("finishNext").textContent=matchType==="ucl"?(lastUserWon?"СЛЕДУЮЩАЯ СТАДИЯ":"ЗАВЕРШИТЬ ТУРНИР"):"В МЕНЮ";

 show("finished");

}

function finishContinue(){

 if(matchType!=="ucl"){show("home");return}

 let matches=bracketRounds[currentRound];

 let mine=matches.find(m=>m.a===userTeam||m.b===userTeam);

 mine.scoreA=scoreA;

 mine.scoreB=scoreB;

 if(!lastUserWon){

  mine.winner=matchB;

  renderBracket();

  endTournament(false);

  return;

 }

 mine.winner=userTeam;

 matches.forEach(m=>{if(!m.user)simulateComputerMatch(m)});

 renderBracket();

 persistTournament();

 if(currentRound===3){endTournament(true);return}

 let winners=matches.map(m=>m.winner);

 let shuffled=shuffle(winners);

 let next=[];

 for(let i=0;i<shuffled.length;i+=2){

  next.push({

   a:shuffled[i],b:shuffled[i+1],

   user:shuffled[i]===userTeam||shuffled[i+1]===userTeam,

   winner:null,scoreA:null,scoreB:null

  });

 }

 currentRound++;

 bracketRounds.push(next);

 selectedStage=currentRound;

 renderTabs();

 renderBracket();

 persistTournament();

 beginUserMatch();

}

function endTournament(champion){

 if(champion){

  stats.ucl++;

  saveAll();

  clearTournamentSave();

  $("noticeIcon").textContent="🏆";

  $("noticeTitle").textContent="ТЫ ЧЕМПИОН!";

  $("noticeText").textContent=userTeam+" выиграл турнир! Ты прошёл все четыре стадии!";

 }else{

  clearTournamentSave();

  $("noticeIcon").textContent="⚽";

  $("noticeTitle").textContent="ТУРНИР ЗАВЕРШЁН";

  $("noticeText").textContent="Путь "+userTeam+" в турнире закончился. Посмотри итоговую сетку или начни новый турнир.";

 }

 $("notice").classList.add("show");

}

function closeNotice(){

 $("notice").classList.remove("show");

 show("tournament");

 selectedStage=-1;

 renderTabs();

 renderBracket();

}

function leaveGame(){

 if(matchType==="ucl"){

  if(confirm("Выйти из турнира? Прогресс завершённых стадий сохранится.")){

   if(accuracyTimer)clearInterval(accuracyTimer);

   persistTournament();

   show("home");

  }

 }else{

  if(accuracyTimer)clearInterval(accuracyTimer);

  show("home");

 }

}

function renderCareer(){

 let rating=Math.min(99,60+stats.wins*2+stats.goals+stats.saves+stats.ucl*5);

 $("careerName").textContent=profile.name;

 $("careerRating").textContent=rating;

 $("ratingBar").style.width=rating+"%";

 $("careerDetails").textContent=profile.position+" • №"+profile.number+" • "+profile.club;

 $("cWins").textContent=stats.wins;

 $("cLoss").textContent=stats.loss;

 $("cMatches").textContent=stats.matches;

 $("cGoals").textContent=stats.goals;

 $("cSaves").textContent=stats.saves;

 $("cUCL").textContent=stats.ucl;

 let achievements=[];

 if(stats.matches>=1)achievements.push("⚽ Первый матч");

 if(stats.wins>=5)achievements.push("🥇 Пять побед");

 if(stats.goals>=10)achievements.push("🎯 Десять голов");

 if(stats.saves>=5)achievements.push("🧤 Стена ворот");

 if(stats.ucl>=1)achievements.push("🏆 Победитель турнира");

 $("achievements").textContent=achievements.length?achievements.join(" • "):"Пока нет наград. Начни играть!";

}

</script>

</body>

</html>

`;

await web.loadHTML(html);

await web.present();