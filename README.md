<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Birthday Surprise</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

body{
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background: radial-gradient(circle, #12002f, #050010);
    overflow:hidden;
    position:relative;
    padding:20px;
}

body::before{
    content:" 💖 🌸 💕 🌸 💖 🌸 💕 💖 ";
    position:absolute;
    width:100%;
    height:100%;
    font-size:30px;
    opacity:0.25;
    animation: float 10s linear infinite;
}

@keyframes float{
    0%{transform: translateY(100%);}
    100%{transform: translateY(-100%);}
}

.card{
    width:360px;
    padding:40px 30px;
    text-align:center;
    border-radius:25px;
    background: rgba(255,255,255,0.08);
    backdrop-filter: blur(15px);
    box-shadow: 0 0 30px rgba(255,105,180,0.2);
    color:white;
    z-index:2;
}

.small-text{
    font-size:14px;
    color:#ffd6f0;
    margin-bottom:15px;
    line-height:1.6;
}

h1{
    font-size:38px;
    color:#ff9ecf;
    margin-bottom:10px;
}

h2{
    font-size:32px;
    color:#ffffff;
    margin-bottom:15px;
}

.sub{
    font-size:13px;
    color:#ddd;
    margin-bottom:30px;
    letter-spacing:1px;
}

button{
    border:none;
    padding:14px 35px;
    border-radius:30px;
    background: linear-gradient(to right, #ff4da6, #ff7eb3);
    color:white;
    font-weight:bold;
    cursor:pointer;
    font-size:14px;
    box-shadow: 0 0 20px rgba(255,105,180,0.4);
    transition:0.3s;
    margin-top:10px;
}

button:hover{
    transform:scale(1.05);
}

#lovePage,
#quizPage1,
#quizPage2,
#quizPage3,
#quizPage4,
#quizPage5{
    display:none;
    text-align:center;
    width:100%;
    z-index:2;
}

.love-text{
    font-size:26px;
    color:#ff66b2;
    margin-bottom:25px;
    text-shadow:0 0 15px #ff66b2;
}

.input-box{
    width:300px;
    padding:18px;
    border-radius:40px;
    border:2px solid #ffb6d9;
    background:rgba(255,255,255,0.1);
    color:white;
    font-size:22px;
    outline:none;
    margin-bottom:20px;
    text-align:center;
}

.question{
    font-size:20px;
    margin-bottom:25px;
    color:white;
}

.option-btn{
    display:block;
    width:230px;
    margin:12px auto;
    padding:14px;
    border:none;
    border-radius:30px;
    background:#ff4da6;
    color:white;
    font-size:16px;
    cursor:pointer;
}

.quiz-title{
    font-size:22px;
    color:#ff9ecf;
    margin-bottom:15px;
    text-shadow:0 0 10px #ff4da6;
}

#result,
#quizResult1,
#quizResult2,
#quizResult3,
#quizResult4,
#quizResult5{
    margin-top:25px;
    font-size:22px;
    color:#ffd6f0;
}
</style>
</head>

<body>

<div class="card" id="firstPage">

    <div class="small-text">
        "Aayiram pookkal malarnthalum…"<br>
        Un sirippuku eedu ellai 🌸
    </div>

    <h1>Happy Birthday</h1>

    <h2>Hubby ! 🤍</h2>

    <div class="sub">
        I LOVE YOU ♥
    </div>

    <button onclick="enterLove()">
        ENTER LOVE WORLD ✨
    </button>

</div>

<div id="lovePage">

    <div class="love-text">
        My husband will call me 😚
    </div>

    <input type="text"
    id="nameInput"
    class="input-box">

    <button onclick="checkName()">
        Unlock ❤️
    </button>

    <div id="result"></div>

    <button id="nextButton"
    onclick="goQuiz1()"
    style="display:none;">
        Next
    </button>

</div>

<div id="quizPage1">

    <div class="quiz-title">
        Happy Birthday Dear ❤️
    </div>

    <div class="question">
        1. Intha yearooda unta age enna?
    </div>

    <button class="option-btn"
    onclick="checkAge(23)">
        23
    </button>

    <button class="option-btn"
    onclick="checkAge(25)">
        25
    </button>

    <button class="option-btn"
    onclick="checkAge(24)">
        24
    </button>

    <button class="option-btn"
    onclick="checkAge(22)">
        22
    </button>

    <div id="quizResult1"></div>

    <button id="nextQuiz1"
    onclick="goQuiz2()"
    style="display:none;">
        Next
    </button>

</div>

<div id="quizPage2">

    <div class="quiz-title">
        Happy Birthday Dear ❤️
    </div>

    <div class="question">
        2. Naa unaku thantha First Gift?
    </div>

    <button class="option-btn"
    onclick="checkGift('tshirt')">
        T shirt
    </button>

    <button class="option-btn"
    onclick="checkGift('watch')">
        Watch
    </button>

    <button class="option-btn"
    onclick="checkGift('frame')">
        Frame
    </button>

    <button class="option-btn"
    onclick="checkGift('chocolate')">
        Chocolate
    </button>

    <div id="quizResult2"></div>

    <button id="nextQuiz2"
    onclick="goQuiz3()"
    style="display:none;">
        Next
    </button>

</div>

<div id="quizPage3">

    <div class="quiz-title">
        Happy Birthday Dear ❤️
    </div>

    <div class="question">
        3. Namma First meet?
    </div>

    <button class="option-btn"
    onclick="checkMeet('Navatkuli')">
        Navatkuli
    </button>

    <button class="option-btn"
    onclick="checkMeet('road')">
        Road
    </button>

    <button class="option-btn"
    onclick="checkMeet('school')">
        School
    </button>

    <button class="option-btn"
    onclick="checkMeet('house')">
        House
    </button>

    <div id="quizResult3"></div>

    <button id="nextQuiz3"
    style="display:none;">
        Next
    </button>

</div>

<div id="quizPage4">

    <div class="quiz-title">
        Happy Birthday Dear ❤️
    </div>

    <div class="question">
        4. Namma outing poonathulaiye ethu best moment?
    </div>

    <input id="outingInput"
    class="input-box"
    placeholder="Type answer...">

    <button onclick="checkOutingAnswer()">
        Submit
    </button>

    <div id="quizResult4"></div>

</div>

<div id="quizPage5">

    <div class="quiz-title">
        Happy Birthday Dear ❤️
    </div>

    <div class="question">
        5. Namma Love Story-ya one word-la sollu 😍
    </div>

    <input id="loveWordInput"
    class="input-box"
    placeholder="Type one word...">

    <button onclick="checkLoveWord()">
        Submit
    </button>

    <div id="quizResult5"></div>

</div>

<script>

function enterLove(){

    document.getElementById("firstPage")
    .style.display="none";

    document.getElementById("lovePage")
    .style.display="block";
}

function checkName(){

    let name=document.getElementById("nameInput")
    .value.trim().toLowerCase();

    let result=document.getElementById("result");

    let next=document.getElementById("nextButton");

    if(name==="beb"){

        result.innerHTML="💋";

        next.style.display="inline-block";

    }else{

        result.innerHTML="💔";
    }
}

function goQuiz1(){

    document.getElementById("lovePage")
    .style.display="none";

    document.getElementById("quizPage1")
    .style.display="block";
}

function checkAge(a){

    if(a===24){

        quizResult1.innerHTML=
        "Sekkiram Wedding pannu ❤️";

        nextQuiz1.style.display=
        "inline-block";

    }else{

        quizResult1.innerHTML=
        "Wrong 🤬";
    }
}

function goQuiz2(){

    quizPage1.style.display="none";

    quizPage2.style.display="block";
}

function checkGift(g){

    if(g==="frame"){

        quizResult2.innerHTML=
        "Marakkama Erukkuriye 💋";

        nextQuiz2.style.display=
        "inline-block";

    }else{

        quizResult2.innerHTML=
        "Wrong 🤬";
    }
}

function goQuiz3(){

    quizPage2.style.display="none";

    quizPage3.style.display="block";
}

function checkMeet(m){

    if(m==="Navatkuli"){

        quizResult3.innerHTML=
        "Good ❤️";

        nextQuiz3.style.display=
        "inline-block";

    }else{

        quizResult3.innerHTML=
        "Wrong 🤬";
    }
}

/* QUESTION 4 */
function checkOutingAnswer(){

    let ans=document.getElementById("outingInput")
    .value.trim().toLowerCase();

    let oldBtn=document.getElementById("outingNextBtn");

    if(oldBtn){
        oldBtn.remove();
    }

    if(ans==="casuarina beach"){

        quizResult4.innerHTML=
        "Well done 😍";

        playDoneSound();

        let btn=document.createElement("button");

        btn.innerText="Next";

        btn.id="outingNextBtn";

        btn.className="option-btn";

        btn.onclick=function(){

            document.getElementById("quizPage4")
            .style.display="none";

            document.getElementById("quizPage5")
            .style.display="block";
        };

        document.getElementById("quizPage4")
        .appendChild(btn);

    }else{

        quizResult4.innerHTML=
        "Sorry 😏 You have a Punishment<br>👀 10 Seconds Eye Contact";

        startEye();
    }
}

/* SOUND */
function playDoneSound(){

    let audioCtx =
    new (window.AudioContext ||
    window.webkitAudioContext)();

    let osc=
    audioCtx.createOscillator();

    let gain=
    audioCtx.createGain();

    osc.type="sine";

    osc.frequency.value=700;

    gain.gain.value=0.2;

    osc.connect(gain);

    gain.connect(audioCtx.destination);

    osc.start();

    setTimeout(()=>{

        osc.stop();

        audioCtx.close();

    },500);
}

/* TIMER */
function startEye(){

    let sec=10;

    let t=setInterval(()=>{

        quizResult4.innerHTML=
        `👀 ${sec}`;

        sec--;

        if(sec<0){

            clearInterval(t);

            quizResult4.innerHTML=
            "Done 😏 Wrong answer try again 😜";

            /* SOUND AFTER 10 SEC */
            playDoneSound();
        }

    },1000);
}

/* QUESTION 5 */
function checkLoveWord(){

    let val=document.getElementById("loveWordInput")
    .value.trim().toLowerCase();

    let res=document.getElementById("quizResult5");

    if(val==="forever" || val==="eternal"){

        res.innerHTML=
        "Aww 😍 Perfect ❤️";

    }else{

        res.innerHTML=
        "Try again 😏 One word only!";
    }
}

document.getElementById("nextQuiz3")
.addEventListener("click",()=>{

    quizPage3.style.display="none";

    quizPage4.style.display="block";
});

</script>

</body>
</html>
