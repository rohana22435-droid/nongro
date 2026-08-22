<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GEN Z CHECK 💿</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Kanit:wght@400;500;600;700;800&family=Press+Start+2P&display=swap" rel="stylesheet">

<style>
/* =====================================================
   RESET
===================================================== */
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html{
  scroll-behavior:smooth;
}

body{
  font-family:'Kanit',sans-serif;
  background:#fff4fb;
  color:#17121f;
  min-height:100vh;
  overflow-x:hidden;
}

button{
  font-family:inherit;
}

img{
  max-width:100%;
}

/* =====================================================
   BACKGROUND
===================================================== */
body::before{
  content:"";
  position:fixed;
  inset:0;
  z-index:-10;
  background:
    radial-gradient(circle at 10% 10%,#ff67ca 0,transparent 25%),
    radial-gradient(circle at 90% 20%,#63e9ff 0,transparent 25%),
    radial-gradient(circle at 50% 100%,#ffe66d 0,transparent 30%),
    #fff4fb;
}

.noise{
  position:fixed;
  inset:0;
  pointer-events:none;
  z-index:100;
  opacity:.06;
  background-image:
  url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.5'/%3E%3C/svg%3E");
}

/* =====================================================
   APP
===================================================== */
.app{
  min-height:100vh;
}

.screen{
  width:100%;
  max-width:1100px;
  min-height:100vh;
  margin:auto;
  padding:30px 20px;
  display:flex;
  flex-direction:column;
  justify-content:center;
}

/* =====================================================
   FLOATING STICKERS
===================================================== */
.sticker{
  position:fixed;
  z-index:2;
  border:3px solid #17121f;
  background:white;
  box-shadow:5px 5px 0 #17121f;
  padding:8px 14px;
  font-weight:800;
  pointer-events:none;
}

.sticker-a{
  top:10%;
  left:3%;
  font-size:28px;
  border-radius:50%;
  transform:rotate(-12deg);
  animation:floatA 3s ease-in-out infinite;
}

.sticker-b{
  top:18%;
  right:3%;
  background:#ff67ca;
  transform:rotate(12deg);
  animation:floatB 2.5s ease-in-out infinite;
}

.sticker-c{
  bottom:15%;
  left:5%;
  background:#ffe66d;
  border-radius:50%;
  font-size:25px;
  transform:rotate(10deg);
}

.sticker-d{
  bottom:10%;
  right:5%;
  background:#63e9ff;
  transform:rotate(-10deg);
  font-size:22px;
}

@keyframes floatA{
  0%,100%{ transform:rotate(-12deg) translateY(0); }
  50%{ transform:rotate(-7deg) translateY(-12px); }
}

@keyframes floatB{
  0%,100%{ transform:rotate(12deg) translateY(0); }
  50%{ transform:rotate(7deg) translateY(10px); }
}

/* =====================================================
   INTRO
===================================================== */
.intro{ text-align:center; }

.warning{
  display:inline-block;
  background:#17121f;
  color:#fff;
  padding:8px 15px;
  font-size:10px;
  font-weight:800;
  letter-spacing:1px;
  transform:rotate(-2deg);
  box-shadow:5px 5px 0 #ff67ca;
  margin-bottom:25px;
}

/* =====================================================
   MAIN TITLE
===================================================== */
.big-title{
  font-family:'Press Start 2P',monospace;
  font-size:clamp(38px,8vw,85px);
  line-height:1.1;
  transform:rotate(-3deg);
  text-shadow:7px 7px 0 #17121f;
  margin-bottom:20px;
}

.big-title span{
  color:#ff67ca;
  -webkit-text-stroke:2px #17121f;
  text-shadow:6px 6px 0 #63e9ff;
}

.subtitle{
  display:inline-block;
  background:#ffe66d;
  border:3px solid #17121f;
  padding:10px 18px;
  font-size:19px;
  font-weight:700;
  box-shadow:6px 6px 0 #17121f;
  transform:rotate(2deg);
  margin-bottom:30px;
}

.subtitle span{
  display:block;
  font-size:22px;
}

/* =====================================================
   HERO
===================================================== */
.hero{
  width:min(850px,95%);
  margin:0 auto 25px;
  background:#fff;
  border:4px solid #17121f;
  border-radius:30px;
  box-shadow:10px 10px 0 #17121f;
  padding:20px;
  display:flex;
  align-items:center;
  justify-content:center;
  gap:30px;
  transform:rotate(1deg);
}

.phone{
  width:190px;
  height:310px;
  background:#17121f;
  border:5px solid #17121f;
  border-radius:30px;
  padding:9px;
  flex-shrink:0;
  transform:rotate(-5deg);
}

.phone-notch{
  width:65px;
  height:9px;
  margin:0 auto 8px;
  background:#fff;
  border-radius:20px;
}

.tiktok-screen{
  height:220px;
  border-radius:18px;
  overflow:hidden;
  position:relative;
  display:flex;
  align-items:center;
  justify-content:center;
  text-align:center;
  color:#fff;
  background:linear-gradient(135deg, #ff4fc4, #755cff, #45dfff);
}

.tiktok-screen::before{
  content:"";
  position:absolute;
  width:120px;
  height:120px;
  border-radius:50%;
  background:#ffe66d;
  opacity:.8;
  top:-30px;
  right:-30px;
}

.pov{
  position:relative;
  z-index:2;
  font-size:17px;
  font-weight:800;
  text-shadow:3px 3px #17121f;
}

.pov strong{
  display:block;
  font-size:25px;
  line-height:1.2;
  margin-top:8px;
}

.fake-icons{
  position:absolute;
  z-index:3;
  right:8px;
  bottom:8px;
  font-size:20px;
  line-height:1.6;
}

.phone-text{
  color:white;
  font-size:11px;
  margin-top:7px;
}

.hero-text{ text-align:left; }
.hero-text .small{ font-size:15px; font-weight:700; }
.hero-text h2{ font-size:42px; line-height:1; margin:5px 0; }
.hero-text h2 span{ color:#ff67ca; }
.hero-text p{ font-size:18px; line-height:1.5; }

/* =====================================================
   START BUTTON
===================================================== */
.start-btn{
  border:4px solid #17121f;
  background:#63e9ff;
  color:#17121f;
  border-radius:18px;
  padding:14px 40px;
  cursor:pointer;
  box-shadow:7px 7px 0 #17121f;
  transform:rotate(-2deg);
  transition:.15s;
  margin:10px auto;
}

.start-btn strong{ display:block; font-size:27px; }
.start-btn small{ font-size:12px; font-weight:700; }

.start-btn:hover{
  transform:rotate(-2deg) translate(-4px,-4px);
  box-shadow:11px 11px 0 #17121f;
}

.start-btn:active{
  transform:translate(4px,4px);
  box-shadow:3px 3px 0 #17121f;
}

.disclaimer{
  font-size:11px;
  opacity:.55;
  margin-top:15px;
}

/* =====================================================
   HIDDEN
===================================================== */
.hidden{ display:none !important; }

/* =====================================================
   QUIZ HEADER
===================================================== */
.quiz-top{ width:100%; margin-bottom:20px; }

.quiz-info{
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:10px;
}

.q-number{ font-weight:800; }

.z-energy{
  background:#17121f;
  color:#fff;
  border-radius:30px;
  padding:7px 15px;
  font-size:13px;
}

.progress{
  height:13px;
  width:100%;
  background:#e1d9e5;
  border:2px solid #17121f;
  border-radius:20px;
  overflow:hidden;
}

.progress-bar{
  height:100%;
  width:0%;
  background:repeating-linear-gradient(45deg, #ff67ca 0, #ff67ca 10px, #ffe66d 10px, #ffe66d 20px);
  transition:.5s;
}

/* =====================================================
   CATEGORY
===================================================== */
.category{
  display:inline-block;
  background:#ffe66d;
  border:3px solid #17121f;
  padding:6px 15px;
  border-radius:20px;
  font-weight:800;
  transform:rotate(-2deg);
  margin-bottom:15px;
}

/* =====================================================
   QUESTION
===================================================== */
.question{
  font-size:clamp(28px,5vw,48px);
  line-height:1.2;
  font-weight:800;
  margin-bottom:8px;
}

.question-note{
  opacity:.65;
  margin-bottom:25px;
  font-size:15px;
}

/* =====================================================
   OPTIONS
===================================================== */
.options{
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:20px;
}

.option{
  background:#fff;
  border:3px solid #17121f;
  border-radius:25px;
  padding:12px;
  cursor:pointer;
  text-align:left;
  box-shadow:6px 6px 0 #17121f;
  transition:.18s;
  position:relative;
}

.option:hover{
  transform:translate(-4px,-4px) rotate(-1deg);
  box-shadow:10px 10px 0 #17121f;
}

.option.selected{
  background:#dfffff;
  transform:translate(3px,3px);
  box-shadow:2px 2px 0 #17121f;
}

.option.disabled{
  pointer-events:none;
  opacity:0.7;
}

.option img{
  width:100%;
  height:180px;
  object-fit:cover;
  border-radius:17px;
  display:block;
  margin-bottom:10px;
}

.option-title{ font-size:19px; font-weight:800; padding:3px 7px; }
.option-joke{ font-size:13px; opacity:.6; padding:2px 7px 5px; }

/* =====================================================
   REACTION
===================================================== */
.reaction{
  min-height:50px;
  display:flex;
  align-items:center;
  justify-content:center;
  text-align:center;
  font-weight:800;
  font-size:18px;
  margin-top:18px;
}

.next-wrap{ text-align:center; }

.next-btn{
  display:none;
  border:3px solid #17121f;
  background:#ff67ca;
  padding:12px 30px;
  border-radius:30px;
  font-size:17px;
  font-weight:800;
  cursor:pointer;
  box-shadow:5px 5px 0 #17121f;
}

.next-btn:hover{ transform:translate(-2px,-2px); }

/* =====================================================
   RESULT
===================================================== */
.result{ text-align:center; }

.result-kicker{
  font-family:'Press Start 2P',monospace;
  font-size:clamp(20px,5vw,35px);
  line-height:1.5;
  margin-bottom:20px;
}

.result-card{
  width:min(800px,95%);
  margin:auto;
  background:#fff;
  border:4px solid #17121f;
  border-radius:30px;
  box-shadow:10px 10px 0 #17121f;
  padding:25px;
}

.result-image{
  width:100%;
  height:300px;
  object-fit:cover;
  border-radius:20px;
  margin-bottom:20px;
}

.result-percent{
  font-family:'Press Start 2P',monospace;
  font-size:clamp(35px,8vw,65px);
  color:#ff67ca;
  -webkit-text-stroke:2px #17121f;
  text-shadow:5px 5px #63e9ff;
  margin:15px 0;
}

.result-type{ font-size:34px; font-weight:800; margin-bottom:10px; }
.result-description{ font-size:18px; line-height:1.7; opacity:.8; }

.tags{
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:8px;
  margin:20px 0;
}

.tag{
  border:2px solid #17121f;
  background:#f0eaff;
  padding:6px 13px;
  border-radius:30px;
  font-weight:700;
}

.restart{
  border:3px solid #17121f;
  background:#ffe66d;
  padding:13px 28px;
  border-radius:30px;
  font-size:18px;
  font-weight:800;
  cursor:pointer;
  box-shadow:5px 5px 0 #17121f;
}

.restart:hover{ transform:translate(-3px,-3px); }

/* =====================================================
   CONFETTI
===================================================== */
.confetti{
  position:fixed;
  width:12px;
  height:12px;
  top:-20px;
  z-index:999;
  animation:fall 3s linear forwards;
}

@keyframes fall{
  0%{ transform:translateY(0) rotate(0); }
  100%{ transform:translateY(110vh) rotate(720deg); }
}

/* =====================================================
   MOBILE
===================================================== */
@media(max-width:700px){
  .screen{ padding:25px 15px; }
  .sticker-a{ left:-5px; }
  .sticker-b{ right:-5px; }
  .sticker-c{ left:-5px; }
  .sticker-d{ right:-5px; }
  .warning{ font-size:8px; max-width:90%; }
  .big-title{ font-size:39px; }
  .subtitle{ font-size:14px; }
  .subtitle span{ font-size:17px; }
  .hero{ padding:15px; gap:15px; }
  .phone{ width:130px; height:220px; }
  .tiktok-screen{ height:150px; }
  .pov{ font-size:10px; }
  .pov strong{ font-size:14px; }
  .hero-text h2{ font-size:27px; }
  .hero-text p{ font-size:13px; }
  .options{ grid-template-columns:1fr; }
  .option img{ height:200px; }
  .question{ font-size:29px; }
  .result-image{ height:230px; }
}

@media(max-width:420px){
  .hero{ flex-direction:column; }
  .hero-text{ text-align:center; }
  .big-title{ font-size:32px; }
  .phone{ width:145px; }
}
</style>
</head>

<body>

<div class="noise"></div>

<div class="app">

<!-- FLOATING STICKERS -->
<div class="sticker sticker-a">👀</div>
<div class="sticker sticker-b">OMG</div>
<div class="sticker sticker-c">💅</div>
<div class="sticker sticker-d">555+</div>

<!-- INTRO -->
<section id="introScreen" class="screen intro">
  <div class="warning">⚠️ WARNING: YOUR DIGITAL PERSONALITY IS ABOUT TO BE EXPOSED</div>
  <h1 class="big-title">ARE YOU<br><span>GEN Z</span><br>ENOUGH? 💿</h1>
  <div class="subtitle">
    หรือจริง ๆ แล้ว...
    <span><b>คุณคือ GEN X ที่ปลอมตัวมา? 😭</b></span>
  </div>

  <div class="hero">
    <div class="phone">
      <div class="phone-notch"></div>
      <div class="tiktok-screen">
        <div class="pov">
          POV:
          <strong>คุณบอกว่า<br>จะเล่น TikTok<br>แค่ 5 นาที</strong>
        </div>
        <div class="fake-icons">❤️<br>💬<br>🔄</div>
      </div>
      <div class="phone-text">“อีกคลิปเดียวจริง ๆ”</div>
    </div>

    <div class="hero-text">
      <div class="small">YOUR LIFE IS GIVING...</div>
      <h2><span>GEN Z</span><br>ENERGY ✨</h2>
      <p>
        🍜 กินอะไร<br>
        🎧 ฟังเพลงอะไร<br>
        👕 แต่งตัวยังไง<br>
        📱 TikTok ขึ้นอะไร<br>
        👜 ขาดอะไรไม่ได้
      </p>
    </div>
  </div>

  <button class="start-btn" onclick="startQuiz()">
    <strong>กดดิ 👆</strong>
    <small>อยากรู้ไม่ใช่เหรอ?</small>
  </button>
  <div class="disclaimer">*แบบทดสอบนี้ไม่มีหลักวิทยาศาสตร์ แต่มีความจริงอยู่บ้าง 😂</div>
</section>

<!-- QUIZ -->
<section id="quizScreen" class="screen hidden">
  <div class="quiz-top">
    <div class="quiz-info">
      <div id="questionNumber" class="q-number">QUESTION 1/6</div>
      <div class="z-energy">GEN Z ENERGY: <span id="scoreText">0</span>%</div>
    </div>
    <div class="progress">
      <div id="progressBar" class="progress-bar"></div>
    </div>
  </div>

  <div id="category" class="category">🍜 FOOD</div>
  <h1 id="question" class="question"></h1>
  <p id="questionNote" class="question-note"></p>

  <div id="options" class="options"></div>
  <div id="reaction" class="reaction"></div>

  <div class="next-wrap">
    <button id="nextBtn" class="next-btn" onclick="nextQuestion()">ไปต่อดิ 👉</button>
  </div>
</section>

<!-- RESULT -->
<section id="resultScreen" class="screen result hidden">
  <div class="result-kicker">YOUR GEN Z<br>RESULT ✨</div>
  <div class="result-card">
    <img id="resultImage" class="result-image" src="" alt="Gen Z Result">
    <div id="percent" class="result-percent">0%</div>
    <div id="resultType" class="result-type">GEN Z</div>
    <p id="resultText" class="result-description"></p>
    <div id="tags" class="tags"></div>
    <button class="restart" onclick="restartQuiz()">🔄 เล่นใหม่</button>
  </div>
</section>

</div>

<script>
/* =====================================================
   AUDIO (Fixed Context Issue)
===================================================== */
let audioCtx;

function initAudio(){
  if(!audioCtx){
    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  }
  if (audioCtx.state === 'suspended') {
    audioCtx.resume();
  }
}

function sound(type){
  initAudio();
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();

  osc.connect(gain);
  gain.connect(audioCtx.destination);

  if(type === "click") osc.frequency.value = 650;
  if(type === "success") osc.frequency.value = 900;
  if(type === "pop") osc.frequency.value = 500;

  osc.type = "sine";

  gain.gain.setValueAtTime(0.0001, audioCtx.currentTime);
  gain.gain.exponentialRampToValueAtTime(.15, audioCtx.currentTime + .02);
  gain.gain.exponentialRampToValueAtTime(.0001, audioCtx.currentTime + .2);

  osc.start();
  osc.stop(audioCtx.currentTime + .22);
}

/* =====================================================
   QUESTIONS
===================================================== */
const questions = [
  {
    category:"🍜 FOOD",
    question:"ถ้าเพื่อนชวนไปกินข้าว คุณจะเลือกอะไร?",
    note:"เมนูอาหารบอกตัวตนได้มากกว่าที่คิดนะ 👀",
    options:[
      { text:"ชาบู / ปิ้งย่าง 🔥", joke:"เงินเดือนออกวันนี้ พรุ่งนี้หมด", score:20, image:"https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=900&q=80" },
      { text:"กะเพรา + ไข่ดาว 🍳", joke:"เมนูสิ้นคิด แต่คิดแล้วก็อร่อย", score:15, image:"https://images.unsplash.com/photo-1512058564366-18510be2db19?auto=format&fit=crop&w=900&q=80" },
      { text:"ข้าวแกง 🍛", joke:"เรียบง่าย แต่กินจริงจัง", score:8, image:"https://images.unsplash.com/photo-1601050690597-df0568f70950?auto=format&fit=crop&w=900&q=80" },
      { text:"อะไรก็ได้ที่เพื่อนเลือก 😭", joke:"ชีวิตนี้ตามน้ำอย่างเดียว", score:12, image:"https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=900&q=80" }
    ]
  },
  {
    category:"🎧 MUSIC",
    question:"ตอนเปิดเพลง คุณมักเปิดอะไร?",
    note:"ถ้าเปิดเพลงตอนอ่านหนังสือแล้วอ่านไม่รู้เรื่อง นั่นแหละ 😂",
    options:[
      { text:"T-Pop / K-Pop 💿", joke:"Dance challenge ต้องมา", score:20, image:"https://images.unsplash.com/photo-1493225457124-a3eb161ffa5f?auto=format&fit=crop&w=900&q=80" },
      { text:"เพลงสากล 🎶", joke:"ฟังภาษาอังกฤษ แต่ไม่รู้แปลว่าอะไร", score:18, image:"https://images.unsplash.com/photo-1524368535928-5b5e00ddc76b?auto=format&fit=crop&w=900&q=80" },
      { text:"เพลงยุคเก่า 📻", joke:"ตัวอยู่ปี 2026 แต่ใจอยู่ยุค 90", score:5, image:"https://images.unsplash.com/photo-1516280440614-37939bbacd81?auto=format&fit=crop&w=900&q=80" },
      { text:"เปิดอะไรก็ได้ 🎵", joke:"Spotify เป็นคนเลือกชีวิตให้", score:12, image:"https://images.unsplash.com/photo-1470229722913-7c0e2dbbafd3?auto=format&fit=crop&w=900&q=80" }
    ]
  },
  {
    category:"👕 FASHION",
    question:"ถ้าต้องออกไปข้างนอก คุณแต่งตัวประมาณไหน?",
    note:"ชุดอยู่บ้าน VS ชุดออกไปซื้อของหน้าปากซอย 👀",
    options:[
      { text:"Oversized + Sneakers 👟", joke:"เสื้อใหญ่ไว้ก่อน ค่อยว่ากัน", score:20, image:"https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&w=900&q=80" },
      { text:"Y2K / Vintage ✨", joke:"เกิดไม่ทัน แต่แต่งเหมือนทัน", score:20, image:"https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=900&q=80" },
      { text:"เสื้อยืด + กางเกงธรรมดา", joke:"สบายไว้ก่อน โลกจะไปไหนก็ไป", score:10, image:"https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=900&q=80" },
      { text:"แต่งตามอารมณ์วันนี้ 💅", joke:"วันนี้หวาน พรุ่งนี้ street", score:16, image:"https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=900&q=80" }
    ]
  },
  {
    category:"🎬 MOVIE",
    question:"ถ้าคืนนี้ว่าง คุณอยากดูอะไร?",
    note:"Netflix เปิดไว้ก่อน เดี๋ยวค่อยคิดว่าจะดูอะไร",
    options:[
      { text:"ซีรีส์ที่กำลังเป็นกระแส 🔥", joke:"ถ้าไม่ดู เดี๋ยวคุยกับเพื่อนไม่รู้เรื่อง", score:20, image:"https://images.unsplash.com/photo-1489599849927-2ee91cede3ba?auto=format&fit=crop&w=900&q=80" },
      { text:"Rom-Com 💕", joke:"ดูไปยิ้มไป แล้วก็โสดเหมือนเดิม", score:18, image:"https://images.unsplash.com/photo-1517841905240-472988babdf9?auto=format&fit=crop&w=900&q=80" },
      { text:"หนังเก่า ๆ 📺", joke:"หนังใหม่ไม่ดู ขอของเก่าก่อน", score:7, image:"https://images.unsplash.com/photo-1440404653325-ab127d49abc1?auto=format&fit=crop&w=900&q=80" },
      { text:"YouTube / TikTok 😂", joke:"หนัง 2 ชั่วโมงไม่ไหว แต่ TikTok 3 ชั่วโมงได้", score:20, image:"https://images.unsplash.com/photo-1611162617474-5b21e879e113?auto=format&fit=crop&w=900&q=80" }
    ]
  },
  {
    category:"📱 TIKTOK",
    question:"ช่วงนี้เปิด TikTok แล้วฟีดคุณเต็มไปด้วยอะไร?",
    note:"ข้อนี้เปิดโปงตัวตนได้แรงที่สุด 😭",
    options:[
      { text:"Dance Challenge 💃", joke:"ไม่ได้เต้น แต่ดูทุกคลิป", score:20, image:"https://images.unsplash.com/photo-1508700115892-45ecd05ae2ad?auto=format&fit=crop&w=900&q=80" },
      { text:"Food / รีวิวร้าน 🍜", joke:"ดูตอนตีหนึ่งแล้วหิว", score:18, image:"https://images.unsplash.com/photo-1498837167922-ddd27525d352?auto=format&fit=crop&w=900&q=80" },
      { text:"Study / Productivity 📚", joke:"เซฟไว้ 500 คลิป แต่ไม่เคยทำ", score:17, image:"https://images.unsplash.com/photo-1456324504439-367cee3b3c32?auto=format&fit=crop&w=900&q=80" },
      { text:"ข่าว / ความรู้ 🧠", joke:"อัลกอริทึมพยายามทำให้โต", score:8, image:"https://images.unsplash.com/photo-1504711434969-e33886168f5c?auto=format&fit=crop&w=900&q=80" }
    ]
  },
  {
    category:"👜 MUST HAVE",
    question:"ถ้าต้องออกจากบ้าน แล้วขาดสิ่งนี้ไม่ได้?",
    note:"ถ้าลืมไว้ที่บ้านจะกลับไปเอาไหม?",
    options:[
      { text:"โทรศัพท์ 📱", joke:"แบต 3% ก็ยังเล่น", score:20, image:"https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=900&q=80" },
      { text:"หูฟัง 🎧", joke:"โลกภายนอกไม่ต้องคุยกับฉัน", score:20, image:"https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=900&q=80" },
      { text:"กระเป๋าใบโปรด 👜", joke:"มีทุกอย่าง ยกเว้นของที่ต้องใช้", score:17, image:"https://images.unsplash.com/photo-1553062407-98eeb64c6a62?auto=format&fit=crop&w=900&q=80" },
      { text:"ขวดน้ำ 💧", joke:"สุขภาพต้องมาก่อน... แต่ชานมก็ด้วย", score:10, image:"https://images.unsplash.com/photo-1602143407151-7111542de6e8?auto=format&fit=crop&w=900&q=80" }
    ]
  }
];

/* =====================================================
   VARIABLES & APP LOGIC
===================================================== */
let currentQuestion = 0;
let totalScore = 0;
let selected = false;

function startQuiz(){
  sound("click");
  document.getElementById("introScreen").classList.add("hidden");
  document.getElementById("quizScreen").classList.remove("hidden");
  currentQuestion = 0;
  totalScore = 0;
  showQuestion();
}

function showQuestion(){
  selected = false;
  const q = questions[currentQuestion];

  document.getElementById("questionNumber").textContent = `QUESTION ${currentQuestion + 1}/${questions.length}`;
  document.getElementById("scoreText").textContent = totalScore;
  document.getElementById("progressBar").style.width = `${((currentQuestion) / questions.length) * 100}%`;
  document.getElementById("category").textContent = q.category;
  document.getElementById("question").textContent = q.question;
  document.getElementById("questionNote").textContent = q.note;
  document.getElementById("reaction").textContent = "";
  document.getElementById("nextBtn").style.display = "none";

  const optionsContainer = document.getElementById("options");
  optionsContainer.innerHTML = "";

  q.options.forEach(option => {
    const card = document.createElement("div");
    card.className = "option";
    card.innerHTML = `
      <img src="${option.image}" alt="${option.text}">
      <div class="option-title">${option.text}</div>
      <div class="option-joke">${option.joke}</div>
    `;

    card.onclick = () => selectOption(card, option);
    optionsContainer.appendChild(card);
  });
}

function selectOption(card, option){
  if(selected) return;
  selected = true;
  sound("pop");

  card.classList.add("selected");
  
  // Disable options so users can't click other options
  const allCards = document.querySelectorAll(".option");
  allCards.forEach(c => {
    if (c !== card) c.classList.add("disabled");
  });

  totalScore += option.score;
  document.getElementById("scoreText").textContent = totalScore;

  const reactions = [
    "โอเค... กลิ่น Gen Z เริ่มมาแล้ว 👀",
    "อันนี้เลือกเพราะอะไร 555 😂",
    "เดี๋ยวนะ... อัลกอริทึมรู้จักเธอดีเกินไปแล้ว",
    "เอาล่ะ ตัวตนเริ่มเปิดเผย...",
    "ชัดแล้วแหละว่าเป็นสายไหน 😭",
    "ไม่พูดเยอะ ข้อนี้ Gen Z มาก",
    "นี่แหละคำตอบของคนยุคนี้ 💅",
    "เลือกได้สมกับเป็นตัวเองมาก 😂"
  ];

  document.getElementById("reaction").textContent = reactions[Math.floor(Math.random() * reactions.length)];
  document.getElementById("nextBtn").style.display = "inline-block";
}

function nextQuestion(){
  sound("click");
  currentQuestion++;

  if(currentQuestion >= questions.length){
    showResult();
  } else {
    showQuestion();
  }
}

function showResult(){
  document.getElementById("quizScreen").classList.add("hidden");
  document.getElementById("resultScreen").classList.remove("hidden");

  let percentage = Math.round((totalScore / 120) * 100);
  percentage = Math.min(100, percentage);

  let type, text, image, tags;

  if(percentage >= 80){
    type = "GEN Z ตัวจริง 💿🔥";
    text = "ยินดีด้วย คุณคือ Gen Z แบบเต็มระบบ 😂 อัลกอริทึม TikTok น่าจะรู้จักคุณดีกว่าเพื่อนสนิทแล้ว ชีวิตเต็มไปด้วยเทรนด์ เพลง มีม ของกิน และคำว่า “เดี๋ยวค่อยทำ”";
    image = "https://images.unsplash.com/photo-1531058020387-3be344556be6?auto=format&fit=crop&w=1200&q=80";
    tags = ["Trend Hunter 🔥", "TikTok Native 📱", "Meme Energy 😂", "Main Character ✨"];
  } else if(percentage >= 60){
    type = "GEN Z แบบมีสติ 😎";
    text = "มีความ Gen Z สูงมาก แต่ยังมีสติหลงเหลืออยู่บ้าง คุณตามเทรนด์ แต่ไม่ได้ตามทุกอย่าง ชีวิตดูบาลานซ์มาก... หรือแค่คิดว่าบาลานซ์ก็ไม่รู้ 555";
    image = "https://images.unsplash.com/photo-1529156069898-49953e39b3ac?auto=format&fit=crop&w=1200&q=80";
    tags = ["Trend Aware 👀", "Chill Mode 😎", "Digital Life 📱", "Good Vibes ✨"];
  } else if(percentage >= 40){
    type = "GEN Y แอบ ๆ 👀";
    text = "คุณมีความ Gen Z อยู่ แต่ข้างในยังมีความผู้ใหญ่ซ่อนอยู่ คุณรู้จัก TikTok แต่บางทีก็คิดว่า “พอได้แล้ว กลับไปใช้ชีวิตจริงก่อน” 😂";
    image = "https://images.unsplash.com/photo-1517841905240-472988babdf9?auto=format&fit=crop&w=1200&q=80";
    tags = ["Half Gen Z", "Responsible 😂", "Old Soul", "Chill Person"];
  } else {
    type = "GEN X ENERGY 📻";
    text = "คุณอาจจะอยู่ในยุคใหม่ แต่หัวใจอยู่ในยุคที่ไม่ต้องรู้ทุกเทรนด์ก็ใช้ชีวิตได้อย่างสงบ 😂 TikTok มีไว้ดูเป็นครั้งคราว แล้วกลับไปกินข้าวบ้าน ๆ ดีกว่า";
    image = "https://images.unsplash.com/photo-1493225457124-a3eb161ffa5f?auto=format&fit=crop&w=1200&q=80";
    tags = ["Old Soul 📻", "Simple Life 🌱", "No Trend Needed", "Peaceful Energy"];
  }

  document.getElementById("percent").textContent = percentage + "%";
  document.getElementById("resultType").textContent = type;
  document.getElementById("resultText").textContent = text;
  document.getElementById("resultImage").src = image;
  document.getElementById("tags").innerHTML = tags.map(tag => `<span class="tag">${tag}</span>`).join("");

  sound("success");
  createConfetti();
}

function createConfetti(){
  for(let i = 0; i < 80; i++){
    const piece = document.createElement("div");
    piece.className = "confetti";
    piece.style.left = Math.random() * 100 + "vw";
    piece.style.background = ["#ff67ca", "#63e9ff", "#ffe66d", "#17121f", "#ffffff"][Math.floor(Math.random() * 5)];
    piece.style.animationDelay = Math.random() * 1.5 + "s";
    piece.style.transform = `rotate(${Math.random()*360}deg)`;
    document.body.appendChild(piece);

    setTimeout(() => { piece.remove(); }, 4500);
  }
}

function restartQuiz(){
  sound("click");
  currentQuestion = 0;
  totalScore = 0;
  document.getElementById("resultScreen").classList.add("hidden");
  document.getElementById("introScreen").classList.remove("hidden");
}
</script>

</body>
</html>
