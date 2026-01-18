# Suwdaad zoriulav 
<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<title>For You</title>

<style>
body{
  margin:0;
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  background:radial-gradient(circle at center,#ff5f8a,#6b001a);
  overflow:hidden;
  font-family:-apple-system;
}

/* gift box */
#gift{
  width:180px;
  height:130px;
  background:#c8002d;
  position:relative;
  cursor:pointer;
  border-radius:12px;
  box-shadow:0 25px 45px rgba(0,0,0,.45);
  animation:float 2.5s infinite ease-in-out;
}

#gift:before{
  content:"";
  position:absolute;
  width:34px;
  height:130px;
  background:#ffd1dc;
  left:73px;
}
#gift:after{
  content:"";
  position:absolute;
  width:180px;
  height:34px;
  background:#ffd1dc;
  top:48px;
}

/* lid */
#lid{
  width:200px;
  height:46px;
  background:#ff0033;
  position:absolute;
  top:-46px;
  left:-10px;
  border-radius:10px;
  transition:1s ease;
}

/* message */
#msg{
  position:absolute;
  display:none;
  color:white;
  font-size:42px;            /* ТОМ БОЛГОСОН */
  font-weight:800;
  text-align:center;
  line-height:1.25;
  text-shadow:0 0 25px rgba(255,255,255,.85);
  animation:pop 1s ease forwards;
}

/* floating words */
.word{
  position:fixed;
  font-size:26px;            /* ТОМ БОЛГОСОН */
  font-weight:600;
  color:white;
  text-shadow:0 0 15px rgba(255,255,255,.8);
  animation:fly 3.2s ease forwards;
  pointer-events:none;
}

/* hearts */
.heart{
  position:fixed;
  font-size:26px;            /* ТОМ БОЛГОСОН */
  animation:burst 2.8s ease forwards;
  pointer-events:none;
}

@keyframes float{
  0%,100%{transform:translateY(0)}
  50%{transform:translateY(-14px)}
}
@keyframes pop{
  from{opacity:0;transform:scale(.6)}
  to{opacity:1;transform:scale(1)}
}
@keyframes fly{
  from{opacity:1}
  to{transform:translateY(-160px);opacity:0}
}
@keyframes burst{
  to{
    transform:translate(
      calc(-140px + 280px * var(--x)),
      calc(-140px + 280px * var(--y))
    );
    opacity:0;
  }
}
</style>
</head>

<body>

<div id="gift">
  <div id="lid"></div>
</div>

<div id="msg">
  Suwdaa<br>
  би чамд хайртай ❤️
</div>

<script>
const words=[
  "Хайр","Чи минийх","Үүрд","Сэтгэл","Аз жаргал",
  "Only you","Love","Forever","❤️"
];

gift.onclick=()=>{
  lid.style.transform="rotateX(150deg) translateY(-70px)";
  gift.style.animation="none";
  gift.style.display="none";

  msg.style.display="block";

  for(let i=0;i<28;i++){
    setTimeout(makeHeart,i*50);
    setTimeout(makeWord,i*90);
  }
}

function makeHeart(){
  const h=document.createElement("div");
  h.className="heart";
  h.innerHTML="❤️";
  h.style.left=window.innerWidth/2+"px";
  h.style.top=window.innerHeight/2+"px";
  h.style.setProperty("--x",Math.random());
  h.style.setProperty("--y",Math.random());
  document.body.appendChild(h);
  setTimeout(()=>h.remove(),3000);
}

function makeWord(){
  const w=document.createElement("div");
  w.className="word";
  w.innerHTML=words[Math.floor(Math.random()*words.length)];
  w.style.left=window.innerWidth/2 + (Math.random()*200-100) + "px";
  w.style.top=window.innerHeight/2 + (Math.random()*120) + "px";
  document.body.appendChild(w);
  setTimeout(()=>w.remove(),3200);
}
</script>

</body>
</html>
