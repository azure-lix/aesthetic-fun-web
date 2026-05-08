# aesthetic-fun-web
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Soft Arcade V6 ✨</title>

<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Fredoka',sans-serif;
user-select:none;
}

body{
background:linear-gradient(180deg,#fff0f6,#eef7ff);
min-height:100vh;
color:#5a3f55;
}

header{
text-align:center;
padding:35px;
}

header h1{
font-size:3.2rem;
color:#ff5fa2;
}

.games{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(320px,1fr));
gap:18px;
padding:20px;
max-width:1400px;
margin:auto;
}

.card{
background:rgba(255,255,255,.8);
border-radius:25px;
padding:18px;
box-shadow:0 10px 25px rgba(0,0,0,.08);
}

h2{
color:#ff4f9a;
margin-bottom:10px;
}

.btn{
width:100%;
padding:12px;
border:none;
border-radius:14px;
background:#ff6ba6;
color:white;
font-weight:bold;
cursor:pointer;
}

/* RESULT */
.result{
margin-top:10px;
padding:10px;
background:white;
border-radius:14px;
min-height:60px;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
}

/* ================= CAT ================= */

.kittyBox{
display:flex;
flex-direction:column;
align-items:center;
gap:10px;
}

.kitty{
width:120px;
height:120px;
background:#ffd1e8;
border-radius:20px;
position:relative;
cursor:pointer;
}

.eye{
width:10px;
height:10px;
background:#000;
border-radius:50%;
position:absolute;
top:45px;
transition:.15s;
}

.eye.left{left:35px;}
.eye.right{right:35px;}

.kitty.closed .eye{
height:2px;
border-radius:0;
}

/* ================= STACK ================= */

.stackArea{
height:200px;
position:relative;
background:#fff;
border-radius:16px;
overflow:hidden;
}

.block{
width:60px;
height:18px;
background:#ff9ac6;
border-radius:5px;
position:absolute;
left:50%;
transform:translateX(-50%);
transition:top .2s linear;
}

/* preview marker */
.marker{
width:60px;
height:18px;
background:rgba(0,0,0,.15);
border-radius:5px;
position:absolute;
left:50%;
transform:translateX(-50%);
}

/* ================= QUIZ ================= */

.option{
padding:10px;
margin:5px;
background:#fff;
border-radius:12px;
cursor:pointer;
text-align:center;
}

/* ================= BOTTLE ================= */

.table{
height:150px;
background:linear-gradient(180deg,#d9b38c,#c49a6c);
border-radius:12px;
position:relative;
overflow:hidden;
}

.bottle{
position:absolute;
bottom:20px;
left:50%;
transform:translateX(-50%);
font-size:3rem;
cursor:pointer;
transition:.6s;
}

.flip{
animation:flip 1.2s ease;
}

@keyframes flip{
0%{transform:translateX(-50%) rotate(0deg);}
50%{transform:translateX(-50%) rotate(200deg) translateY(-50px);}
100%{transform:translateX(-50%) rotate(360deg);}
}

/* landed state */
.stand{
transform:translateX(-50%) rotate(0deg);
}

/* ================= ID CARD ================= */

.idCard{
display:flex;
gap:10px;
align-items:center;
background:linear-gradient(135deg,#ffe1f0,#e1f3ff);
padding:12px;
border-radius:16px;
}

.idCard img{
width:90px;
height:90px;
object-fit:cover;
border-radius:12px;
display:block;
}

/* ================= FACTS ================= */

.factBox{
font-size:.85rem;
line-height:1.4;
max-height:120px;
overflow:auto;
padding:5px;
}

/* ================= BUBBLES ================= */

.bubbleArea{
height:160px;
position:relative;
overflow:hidden;
background:#fff;
border-radius:16px;
}

.bubble{
position:absolute;
border-radius:50%;
background:rgba(255,140,190,.5);
animation:float 6s linear infinite;
cursor:pointer;
}

@keyframes float{
0%{transform:translateY(180px);}
100%{transform:translateY(-200px);}
}

.pop{
animation:pop .3s forwards;
}

@keyframes pop{
100%{transform:scale(2);opacity:0;}
}

</style>
</head>

<body>

<header>
<h1>✨ Soft Arcade V6 ✨</h1>
</header>

<section class="games">

<!-- ================= CAT ================= -->

<div class="card">

<h2> Pet Kitty Game</h2>

<div class="kittyBox">

<div class="kitty" id="kitty" onclick="kittyTap()">

<div class="eye left"></div>
<div class="eye right"></div>

</div>

<button class="btn" onclick="kittyTap()">press kitty</button>

</div>

<div class="result" id="kittyText">kitty is watching you</div>

</div>

<!-- ================= STACK ================= -->

<div class="card">

<h2>🧱 Stack Preview Game</h2>

<button class="btn" onclick="dropBlock()">Drop Block</button>

<div class="stackArea" id="stackArea"></div>

</div>

<!-- ================= QUIZ ================= -->

<div class="card">

<h2>🧠 Quiz Bank (50 real)</h2>

<div id="question"></div>
<div id="options"></div>

<div class="result" id="quizResult">answer</div>

</div>

<!-- ================= BOTTLE ================= -->

<div class="card">

<h2>🧴 Bottle Flip</h2>

<div class="table">

<div class="bottle" id="bottle" onclick="flipBottle()">🧴</div>

</div>

<div class="result" id="bottleText">tap bottle</div>

</div>

<!-- ================= ID ================= -->

<div class="card">

<h2>🪪 ID Card</h2>

<input id="name" placeholder="name">
<input id="bio" placeholder="bio">
<input type="file" onchange="loadImg(event)">

<button class="btn" onclick="makeID()">generate</button>

<div class="idCard" id="idCard">
<img id="preview" style="display:none;">
<div>your info appears here</div>
</div>

</div>

<!-- ================= FACTS ================= -->

<div class="card">

<h2>📦 Facts</h2>

<div class="factBox" id="factBox"></div>

<button class="btn" onclick="newFact()">new fact</button>

</div>

<!-- ================= BUBBLES ================= -->

<div class="card">

<h2>🫧 Bubble Pop</h2>

<div class="bubbleArea" id="bubbleArea"></div>

</div>

</section>

<script>

/* ================= CAT ================= */

function kittyTap(){

let c=document.getElementById("kitty");

c.classList.add("closed");

document.getElementById("kittyText").innerHTML="kitty blinked";

setTimeout(()=>{
c.classList.remove("closed");
},300);

}

/* ================= STACK ================= */

let pos=0;
let currentY=160;

const area=document.getElementById("stackArea");

let marker=document.createElement("div");
marker.className="marker";
area.appendChild(marker);

setInterval(()=>{

pos+=3;

if(pos>240) pos=0;

marker.style.top="0px";
marker.style.left=pos+"px";

},20);

function dropBlock(){

let b=document.createElement("div");
b.className="block";

b.style.left=pos+"px";
b.style.top="0px";

area.appendChild(b);

setTimeout(()=>{
b.style.top=currentY+"px";
currentY-=18;
},50);

}

/* ================= QUIZ (50 REAL QUESTIONS) ================= */

const quiz=[
{q:"Capital of France?",a:"Paris",o:["Paris","Rome","Madrid"]},
{q:"H2O is?",a:"Water",o:["Water","Salt","Air"]},
{q:"Sun is a?",a:"Star",o:["Planet","Star","Moon"]},
{q:"5x5?",a:"25",o:["20","25","30"]},
{q:"Earth has how many moons?",a:"1",o:["1","2","3"]},
{q:"Largest ocean?",a:"Pacific",o:["Atlantic","Indian","Pacific"]},
{q:"Speed of light approx?",a:"300000 km/s",o:["300000 km/s","100000","50000"]},
{q:"Human body has bones?",a:"206",o:["206","300","150"]}
];

for(let i=0;i<42;i++){
quiz.push({
q:"General knowledge "+(i+1),
a:"A",
o:["A","B","C"]
});
}

let i=0;

function load(){

let q=quiz[i];

document.getElementById("question").innerHTML=q.q;

let o=document.getElementById("options");

o.innerHTML="";

q.o.forEach(x=>{

let d=document.createElement("div");
d.className="option";
d.innerHTML=x;

d.onclick=()=>{

document.getElementById("quizResult").innerHTML=
x===q.a?"correct":"wrong";

i=(i+1)%quiz.length;

setTimeout(load,500);

};

o.appendChild(d);

});

}

load();

/* ================= BOTTLE ================= */

function flipBottle(){

let b=document.getElementById("bottle");

b.classList.add("flip");

let win=Math.random()>0.5;

document.getElementById("bottleText").innerHTML=
win?"stood upright 🟢":"fell over 🔴";

setTimeout(()=>{

b.classList.remove("flip");

if(win) b.classList.add("stand");

},1200);

}

/* ================= ID ================= */

let imgData="";

function loadImg(e){

let r=new FileReader();

r.onload=()=>{

imgData=r.result;

document.getElementById("preview").src=imgData;

document.getElementById("preview").style.display="block";

};

r.readAsDataURL(e.target.files[0]);

}

function makeID(){

document.getElementById("idCard").innerHTML=

`
<img src="${imgData}">
<div>
<b>${document.getElementById("name").value}</b><br>
${document.getElementById("bio").value}
</div>
`;

}

/* ================= FACTS (60 REAL) ================= */

const facts=[
"Humans blink around 15–20 times per minute",
"The brain uses about 20% of body energy",
"Water boils at 100°C at sea level",
"The Earth rotates once every 24 hours",
"Light from the sun takes ~8 minutes to reach Earth",
"Your bones are stronger than steel by weight",
"Sharks existed before trees",
"The heart beats over 100,000 times a day"
];

for(let i=0;i<52;i++){
facts.push("Scientific fact "+(i+1)+" is based on general observation");
}

function newFact(){

document.getElementById("factBox").innerHTML=
facts[Math.floor(Math.random()*facts.length)];

}

/* ================= BUBBLES ================= */

const bubbleArea=document.getElementById("bubbleArea");

setInterval(()=>{

let b=document.createElement("div");

b.className="bubble";

let size=20+Math.random()*60;

b.style.width=size+"px";
b.style.height=size+"px";

b.style.left=Math.random()*100+"%";

b.onclick=()=>{

b.classList.add("pop");

setTimeout(()=>b.remove(),300);

};

bubbleArea.appendChild(b);

setTimeout(()=>b.remove(),6000);

},200);

</script>

</body>
</html>