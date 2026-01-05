<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Game Optimizer Pro - UI Enhanced</title>

<style>
:root{
    --neon:#00ff66;
    --neon-soft:rgba(0,255,102,.4);
    --bg:#000;
}
*{box-sizing:border-box;font-family:'Courier New',monospace}
body{
    margin:0;
    background:radial-gradient(circle at top,#001a0a,#000);
    color:var(--neon);
}

/* HEADER */
.header{text-align:center;padding:30px;border-bottom:1px solid var(--neon)}
.hacker-text{
    font-size:2.6em;
    background:linear-gradient(90deg,#00ff88,#00cc55);
    -webkit-background-clip:text;
    -webkit-text-fill-color:transparent;
    animation:glitch 3s infinite;
}
@keyframes glitch{
    0%,100%{transform:translate(0)}
    25%{transform:translate(2px,-2px)}
    50%{transform:translate(-2px,2px)}
    75%{transform:translate(2px,2px)}
}

/* LAYOUT */
.container{max-width:1200px;margin:auto;padding:20px}
.optimization-section{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:20px;
}

/* CARD */
.option-card{
    background:linear-gradient(135deg,rgba(0,255,100,.08),rgba(0,0,0,.7));
    border:1px solid var(--neon-soft);
    border-radius:12px;
    padding:20px;
    position:relative;
    overflow:hidden;
    box-shadow:0 0 20px rgba(0,255,100,.15);
    transition:.4s;
}
.option-card:hover{
    transform:translateY(-8px) scale(1.02);
    box-shadow:0 0 35px var(--neon);
}
.option-card::before{
    content:"";
    position:absolute;
    inset:0;
    background:linear-gradient(120deg,transparent,rgba(0,255,100,.2),transparent);
    opacity:0;
    transition:.5s;
}
.option-card:hover::before{opacity:1}

/* BUTTON */
.button{
    width:100%;
    margin-top:10px;
    padding:12px;
    border:none;
    color:#000;
    font-weight:bold;
    background:linear-gradient(90deg,#00cc55,#00ff88);
    border-radius:8px;
    cursor:pointer;
    letter-spacing:1px;
    box-shadow:0 0 15px var(--neon-soft);
    position:relative;
    overflow:hidden;
}
.button:hover{box-shadow:0 0 30px var(--neon)}
.button:active{transform:scale(.96)}
.button::after{
    content:"";
    position:absolute;
    inset:0;
    background:radial-gradient(circle,rgba(255,255,255,.6),transparent 60%);
    opacity:0;
    transform:scale(0);
}
.button:active::after{
    opacity:1;
    transform:scale(2);
    transition:.4s;
}

/* SLIDER */
.slider{
    width:100%;
    height:10px;
    background:linear-gradient(90deg,#003300,var(--neon));
    border-radius:5px;
    outline:none;
    -webkit-appearance:none;
}
.slider::-webkit-slider-thumb{
    -webkit-appearance:none;
    width:22px;height:22px;
    border-radius:50%;
    background:#fff;
    box-shadow:0 0 15px var(--neon);
}

/* TOGGLE */
.toggle-switch{position:relative;width:60px;height:30px;margin:10px 0}
.toggle-switch input{display:none}
.toggle-slider{
    position:absolute;inset:0;
    background:#012a12;
    border-radius:30px;
    transition:.4s;
}
.toggle-slider:before{
    content:"";
    position:absolute;
    width:22px;height:22px;
    left:4px;top:4px;
    background:#0f0;
    border-radius:50%;
    transition:.4s;
}
input:checked + .toggle-slider{
    background:linear-gradient(90deg,#00aa55,#00ff88);
}
input:checked + .toggle-slider:before{transform:translateX(30px)}

/* TERMINAL */
.terminal{
    margin-top:30px;
    padding:20px;
    background:radial-gradient(circle at top,#001a0a,#000);
    border:1px solid var(--neon);
    height:220px;
    overflow:auto;
    border-radius:10px;
    box-shadow:inset 0 0 20px rgba(0,255,100,.2);
}
.terminal-line{
    margin-bottom:6px;
    text-shadow:0 0 6px var(--neon);
    animation:type .4s ease;
}
@keyframes type{
    from{opacity:0;transform:translateX(-5px)}
    to{opacity:1}
}

/* EFFECT */
.scan-line{
    position:fixed;
    width:100%;
    height:2px;
    background:linear-gradient(to right,transparent,var(--neon),transparent);
    animation:scan 3s linear infinite;
    z-index:999;
}
@keyframes scan{from{top:0}to{top:100%}}

</style>
</head>

<body>
<div class="scan-line"></div>

<div class="container">
<div class="header">
<h1 class="hacker-text">⚡ GAME OPTIMIZER PRO ⚡</h1>
<p>Hacker Edition – UI Enhanced</p>
</div>

<div class="optimization-section">

<div class="option-card">
<h3>🎮 GIẢM ĐỒ HỌA</h3>
<input type="range" class="slider" value="20">
<button class="button">ÁP DỤNG</button>
</div>

<div class="option-card">
<h3>⚡ ĐỘ NHẠY</h3>
<div class="toggle-switch">
<input type="checkbox" id="t1"><span class="toggle-slider"></span>
</div>
<button class="button">KÍCH HOẠT</button>
</div>

<div class="option-card">
<h3>🎯 SMART AIM</h3>
<div class="toggle-switch">
<input type="checkbox" id="t2"><span class="toggle-slider"></span>
</div>
<button class="button">CALIBRATE</button>
</div>

<div class="option-card">
<h3>🚀 SYSTEM BOOST</h3>
<input type="range" class="slider" value="75">
<button class="button">BOOST</button>
</div>

</div>

<div class="terminal">
<div class="terminal-line">&gt; System initialized</div>
<div class="terminal-line">&gt; UI enhanced loaded</div>
<div class="terminal-line">&gt; Ready</div>
</div>

</div>

<script>
document.querySelectorAll('.button').forEach(btn=>{
    btn.addEventListener('click',()=>{
        btn.classList.add('pulse');
        setTimeout(()=>btn.classList.remove('pulse'),300);
    });
});
</script>

</body>
</html>
