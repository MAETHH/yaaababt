<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FINAL BOSS UI</title>

<style>
:root{
  --accent:#00f5ff;
  --bg:#0f0f0f;
  --text:#ffffff;
}

*{margin:0;padding:0;box-sizing:border-box;font-family:Segoe UI,sans-serif}

body{
  background:var(--bg);
  color:var(--text);
  overflow-x:hidden;
  scroll-behavior:smooth;
  transition:0.4s ease;
}

/* Animated Gradient Mesh */
body::before{
  content:"";
  position:fixed;
  width:200%;
  height:200%;
  background:radial-gradient(circle at 30% 30%,var(--accent),transparent 40%),
             radial-gradient(circle at 70% 70%,#ff00ff,transparent 40%);
  animation:moveBg 15s infinite alternate linear;
  z-index:-2;
  opacity:.2;
}
@keyframes moveBg{
  0%{transform:translate(-10%,-10%)}
  100%{transform:translate(-20%,-20%)}
}

/* Scroll Bar */
.progress{
  position:fixed;
  top:0;
  left:0;
  height:4px;
  background:var(--accent);
  width:0%;
  z-index:9999;
}

/* Navbar */
nav{
  position:fixed;
  width:100%;
  padding:20px 10%;
  display:flex;
  justify-content:space-between;
  backdrop-filter:blur(20px);
  background:rgba(255,255,255,0.05);
  z-index:1000;
}

/* Hero */
.hero{
  height:100vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
}
.hero h1{font-size:3rem;margin-bottom:20px}

/* Buttons */
.btn{
  padding:15px 40px;
  border:none;
  border-radius:50px;
  background:var(--accent);
  cursor:pointer;
  position:relative;
  overflow:hidden;
  transition:.2s;
}
.btn:hover{transform:scale(1.05)}

/* Ripple */
.btn span{
  position:absolute;
  background:white;
  border-radius:50%;
  transform:scale(0);
  animation:ripple .6s linear;
}
@keyframes ripple{
  to{transform:scale(4);opacity:0}
}

/* Cards */
.cards{
  display:flex;
  justify-content:center;
  gap:40px;
  padding:100px 10%;
  flex-wrap:wrap;
}
.card{
  width:250px;
  height:200px;
  display:flex;
  justify-content:center;
  align-items:center;
  background:rgba(255,255,255,0.08);
  backdrop-filter:blur(15px);
  border-radius:20px;
  transition:.3s;
  transform-style:preserve-3d;
}

/* Cursor */
.cursor,.trail{
  position:fixed;
  border-radius:50%;
  pointer-events:none;
  transform:translate(-50%,-50%);
}
.cursor{
  width:12px;
  height:12px;
  background:var(--accent);
  z-index:10000;
}
.trail{
  width:40px;
  height:40px;
  border:2px solid var(--accent);
  transition:.15s;
}

/* Control Panel */
.panel{
  position:fixed;
  right:20px;
  bottom:20px;
  padding:20px;
  background:rgba(255,255,255,0.1);
  backdrop-filter:blur(20px);
  border-radius:20px;
}
.panel input{width:100%}

/* Light Mode */
body.light{
  --bg:#f5f5f5;
  --text:#111;
}
</style>
</head>
<body>

<div class="progress"></div>
<div class="cursor"></div>
<div class="trail"></div>

<nav>
  <div>FINALBOSS</div>
  <div>Insane UI</div>
</nav>

<section class="hero">
  <h1 id="typing"></h1>
  <button class="btn magnetic">ENTER</button>
</section>

<section class="cards">
  <div class="card tilt">3D Effects</div>
  <div class="card tilt">Particles</div>
  <div class="card tilt">Customization</div>
</section>

<div class="panel">
  <h4>Customize</h4>
  <input type="color" id="colorPick" value="#00f5ff">
  <button onclick="document.body.classList.toggle('light')">Toggle Theme</button>
</div>

<canvas id="particles"></canvas>

<script>
/* Scroll Progress */
window.addEventListener("scroll",()=>{
  let h=document.documentElement;
  let sc=(h.scrollTop/(h.scrollHeight-h.clientHeight))*100;
  document.querySelector(".progress").style.width=sc+"%";
});

/* Typing */
let text="Welcome To The Final Boss UI.";
let i=0;
function type(){
  if(i<text.length){
    document.getElementById("typing").innerHTML+=text.charAt(i);
    i++;
    setTimeout(type,70);
  }
}
type();

/* Accent Picker */
document.getElementById("colorPick").oninput=e=>{
  document.documentElement.style.setProperty("--accent",e.target.value);
};

/* Cursor */
let cursor=document.querySelector(".cursor");
let trail=document.querySelector(".trail");
document.addEventListener("mousemove",e=>{
  cursor.style.left=e.clientX+"px";
  cursor.style.top=e.clientY+"px";
  trail.style.left=e.clientX+"px";
  trail.style.top=e.clientY+"px";
});

/* Magnetic */
let btn=document.querySelector(".magnetic");
btn.addEventListener("mousemove",e=>{
  let r=btn.getBoundingClientRect();
  let x=e.clientX-r.left-r.width/2;
  let y=e.clientY-r.top-r.height/2;
  btn.style.transform=`translate(${x*.2}px,${y*.2}px)`;
});
btn.addEventListener("mouseleave",()=>btn.style.transform="translate(0,0)");

/* Ripple */
btn.addEventListener("click",function(e){
  let circle=document.createElement("span");
  let d=Math.max(this.clientWidth,this.clientHeight);
  circle.style.width=circle.style.height=d+"px";
  circle.style.left=e.clientX-this.offsetLeft-d/2+"px";
  circle.style.top=e.clientY-this.offsetTop-d/2+"px";
  this.appendChild(circle);
  setTimeout(()=>circle.remove(),600);
});

/* Tilt Cards */
document.querySelectorAll(".tilt").forEach(card=>{
  card.addEventListener("mousemove",e=>{
    let r=card.getBoundingClientRect();
    let x=e.clientX-r.left;
    let y=e.clientY-r.top;
    let rx=-(y-r.height/2)/10;
    let ry=(x-r.width/2)/10;
    card.style.transform=`rotateX(${rx}deg) rotateY(${ry}deg)`;
  });
  card.addEventListener("mouseleave",()=>card.style.transform="rotateX(0) rotateY(0)");
});

/* Particle System */
const canvas=document.getElementById("particles");
const ctx=canvas.getContext("2d");
canvas.style.position="fixed";
canvas.style.top=0;
canvas.style.left=0;
canvas.style.zIndex=-1;
resize();
window.onresize=resize;
function resize(){
  canvas.width=innerWidth;
  canvas.height=innerHeight;
}
let particles=[];
for(let i=0;i<80;i++){
  particles.push({
    x:Math.random()*canvas.width,
    y:Math.random()*canvas.height,
    vx:(Math.random()-0.5)*1,
    vy:(Math.random()-0.5)*1
  });
}
function animate(){
  ctx.clearRect(0,0,canvas.width,canvas.height);
  particles.forEach(p=>{
    p.x+=p.vx;
    p.y+=p.vy;
    if(p.x<0||p.x>canvas.width)p.vx*=-1;
    if(p.y<0||p.y>canvas.height)p.vy*=-1;
    ctx.fillStyle=getComputedStyle(document.documentElement).getPropertyValue("--accent");
    ctx.beginPath();
    ctx.arc(p.x,p.y,2,0,Math.PI*2);
    ctx.fill();
  });
  requestAnimationFrame(animate);
}
animate();
</script>

</body>
</html>
