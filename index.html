
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JE - Jarvis Edition</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;background:#030914;
 color:#00eaff;font-family:Arial,sans-serif;
 display:flex;justify-content:center;align-items:center;
}
.dashboard{
 width:100%;max-width:500px;padding:25px;text-align:center;
}
h1{font-size:32px;letter-spacing:5px;text-shadow:0 0 15px #00eaff}
.clock{font-size:25px;margin:20px}
.circle{
 width:210px;height:210px;border:2px solid #00eaff;
 border-radius:50%;margin:25px auto;
 display:flex;align-items:center;justify-content:center;
 box-shadow:0 0 25px #007dff,inset 0 0 25px #007dff;
}
.wave{display:flex;align-items:center;gap:5px;height:90px}
.wave span{
 width:5px;height:15px;background:#00eaff;border-radius:5px;
 box-shadow:0 0 10px #00eaff;
 animation:pulse .7s infinite alternate;
}
.wave span:nth-child(2n){animation-delay:.2s}
.wave span:nth-child(3n){animation-delay:.4s}
@keyframes pulse{to{height:65px}}
button{
 background:transparent;color:#00eaff;border:1px solid #00eaff;
 border-radius:25px;padding:13px 25px;margin:8px;
 font-size:15px;
}
button:active{background:#004b66}
#status{margin:20px;color:#8eefff}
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
<button onclick="startMic()">AKTIFKAN MIKROFON</button>
<button onclick="stopMic()">MATIKAN</button>
</div>
<script>
setInterval(()=>{
 document.getElementById('clock').textContent=
 new Date().toLocaleTimeString('id-ID');
},1000);

let audioContext,stream,source,analyser,frame;

async function startMic(){
 try{
  stream=await navigator.mediaDevices.getUserMedia({audio:true});
  audioContext=new(window.AudioContext||window.webkitAudioContext)();
  source=audioContext.createMediaStreamSource(stream);
  analyser=audioContext.createAnalyser();
  analyser.fftSize=128;
  source.connect(analyser);
  document.getElementById('status').textContent='MIKROFON AKTIF';
  animate();
 }catch(e){
  document.getElementById('status').textContent='AKSES MIKROFON GAGAL';
 }
}

function animate(){
 const data=new Uint8Array(analyser.frequencyBinCount);
 const bars=document.querySelectorAll('.wave span');
 function draw(){
  analyser.getByteFrequencyData(data);
  bars.forEach((bar,i)=>{
   bar.style.height=(5+data[i]*0.35)+'px';
  });
  frame=requestAnimationFrame(draw);
 }
 draw();
}

function stopMic(){
 if(frame)cancelAnimationFrame(frame);
 if(stream)stream.getTracks().forEach(t=>t.stop());
 if(audioContext)audioContext.close();
 document.getElementById('status').textContent='SYSTEM STANDBY';
 document.querySelectorAll('.wave span').forEach(b=>b.style.height='15px');
}
</script>
</body>
</html>
