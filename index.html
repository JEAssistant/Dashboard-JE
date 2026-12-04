
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>JE Voice System</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#030914;color:#00eaff;
 font-family:Arial,sans-serif;text-align:center;
}
.dashboard{max-width:500px;margin:auto;padding:25px 18px}
h1{letter-spacing:5px;text-shadow:0 0 15px #00eaff}
.clock{font-size:26px;margin:20px}
.circle{
 width:220px;height:220px;border:2px solid #00eaff;
 border-radius:50%;margin:25px auto;
 display:flex;align-items:center;justify-content:center;
 box-shadow:0 0 25px #007dff,inset 0 0 25px #007dff;
}
.wave{display:flex;align-items:center;gap:5px;height:90px}
.wave span{
 width:5px;height:12px;background:#00eaff;
 border-radius:5px;box-shadow:0 0 10px #00eaff;
}
.wave.active span{animation:pulse .5s infinite alternate}
.wave.active span:nth-child(2n){animation-delay:.2s}
@keyframes pulse{to{height:65px}}
button{
 background:transparent;color:#00eaff;
 border:1px solid #00eaff;border-radius:25px;
 padding:13px 20px;margin:8px;font-size:14px;
}
#status{margin:20px}
#transcript{
 color:#b5f8ff;min-height:45px;
 overflow-wrap:anywhere;
}
</style>
</head>
<body>
<div class="dashboard">
<h1>J.E SYSTEM</h1>
<p>JARVIS EDITION</p>
<div class="clock" id="clock">00:00:00</div>

<div class="circle">
 <div class="wave" id="wave">
 <span></span><span></span><span></span><span></span>
 <span></span><span></span><span></span><span></span>
 <span></span><span></span><span></span><span></span>
 </div>
</div>

<p id="status">SYSTEM STANDBY</p>
<p id="transcript">JE siap menerima perintah suara.</p>

<button onclick="startJE()">AKTIFKAN JE</button>
<button onclick="stopJE()">MATIKAN</button>
<button onclick="testVoice()">UJI SUARA JE</button>
</div>

<script>
setInterval(()=>{
 document.getElementById("clock").textContent=
 new Date().toLocaleTimeString("id-ID");
},1000);

let stream=null,context=null,analyser=null;
let frame=null,recognition=null;

function speak(message){
 if(!("speechSynthesis" in window)){
  document.getElementById("status").textContent=
  "SUARA TIDAK DIDUKUNG";
  return;
 }
 speechSynthesis.cancel();
 const utterance=new SpeechSynthesisUtterance(message);
 utterance.lang="id-ID";
 utterance.rate=0.95;
 utterance.pitch=1;
 const voices=speechSynthesis.getVoices();
 const indo=voices.find(v=>v.lang.toLowerCase().startsWith("id"));
 if(indo) utterance.voice=indo;

 utterance.onstart=()=>{
  document.getElementById("status").textContent="JE SEDANG BERBICARA";
  document.getElementById("wave").classList.add("active");
 };
 utterance.onend=()=>{
  document.getElementById("wave").classList.remove("active");
  document.getElementById("status").textContent=
  stream?"JE SIAP MENDENGARKAN":"SYSTEM STANDBY";
 };
 speechSynthesis.speak(utterance);
}

function testVoice(){
 speak("Halo Tuan. Saya JE, Jarvis Edition. Sistem suara saya siap diuji.");
}

async function startJE(){
 try{
  const SR=window.SpeechRecognition||
           window.webkitSpeechRecognition;
  if(!SR){
   document.getElementById("status").textContent=
   "PENGENALAN SUARA TIDAK DIDUKUNG";
   return;
  }

  if(!stream){
   stream=await navigator.mediaDevices.getUserMedia({audio:true});
   context=new(window.AudioContext||window.webkitAudioContext)();
   if(context.state==="suspended") await context.resume();
   analyser=context.createAnalyser();
   analyser.fftSize=128;
   context.createMediaStreamSource(stream).connect(analyser);
   animate();
  }

  recognition=new SR();
  recognition.lang="id-ID";
  recognition.continuous=false;
  recognition.interimResults=false;

  recognition.onstart=()=>{
   document.getElementById("status").textContent=
   "JE SEDANG MENDENGARKAN";
  };

  recognition.onresult=(event)=>{
   const words=event.results[0][0].transcript;
   document.getElementById("transcript").textContent=
   "Tuan: "+words;
   speak("Saya mendengar, Tuan. Anda mengatakan: "+words);
  };

  recognition.onerror=(event)=>{
   document.getElementById("status").textContent=
   "GANGGUAN SUARA: "+event.error;
  };

  recognition.onend=()=>{
   if(stream && !speechSynthesis.speaking){
    document.getElementById("status").textContent=
    "JE SIAP MENDENGARKAN";
   }
  };

  recognition.start();
 }catch(error){
  document.getElementById("status").textContent=
  "MIKROFON GAGAL DIAKTIFKAN";
 }
}

function animate(){
 const data=new Uint8Array(analyser.frequencyBinCount);
 const bars=document.querySelectorAll(".wave span");
 function draw(){
  if(!analyser)return;
  analyser.getByteFrequencyData(data);
  bars.forEach((bar,i)=>{
   bar.style.height=(5+data[i]*0.35)+"px";
  });
  frame=requestAnimationFrame(draw);
 }
 draw();
}

function stopJE(){
 if(recognition){
  recognition.onend=null;
  recognition.stop();
  recognition=null;
 }
 if(speechSynthesis)speechSynthesis.cancel();
 if(frame)cancelAnimationFrame(frame);
 if(stream)stream.getTracks().forEach(t=>t.stop());
 if(context)context.close();

 stream=null;context=null;analyser=null;frame=null;
 document.getElementById("wave").classList.remove("active");
 document.querySelectorAll(".wave span").forEach(
  b=>b.style.height="12px"
 );
 document.getElementById("status").textContent="SYSTEM STANDBY";
}
</script>
</body>
</html>
