# Ece-study-hub
Learning pathways for ECE students
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>ECE Study Hub</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;700;800&family=IBM+Plex+Mono&display=swap">
<style>
:root{--bg:#f7f8ff;--sf:#fff;--tx:#14163a;--mu:#5a5f86;--bd:#e1e4f7;--g:#0b8fb0;--r:#d63384;--b:#2f63ff;--v:#7c4dff;--ac:#5b4bff;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}

html{scroll-padding-top:calc(env(safe-area-inset-top,0px) + 60px)}
body{margin:0;background:radial-gradient(900px 520px at 100% -10%,#e9e6ff,transparent),radial-gradient(700px 520px at -10% 30%,#e3efff,transparent),var(--bg);color:var(--tx);font:16px/1.65 "Plus Jakarta Sans",system-ui,sans-serif}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:10;background:rgba(255,255,255,.78);backdrop-filter:blur(14px)}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:11;background:rgba(255,255,255,.78);backdrop-filter:blur(14px);border-bottom:1px solid var(--bd)}
nav{max-width:980px;margin:0 auto;padding:0 16px;height:52px;display:flex;align-items:center;gap:22px;overflow-x:auto}
nav a{color:var(--tx);text-decoration:none;white-space:nowrap;font-weight:500}
nav a:hover{color:var(--ac)}
nav b{white-space:nowrap;margin-right:auto}
main{max-width:980px;margin:0 auto;padding:0 16px 64px}
section{padding-top:56px}
.hero{margin-top:24px;padding:40px 32px;display:grid;grid-template-columns:1.4fr 1fr;gap:20px;align-items:center;border:1px solid var(--bd);border-radius:28px;background:linear-gradient(160deg,#fff,#f4f3ff);position:relative;overflow:hidden;isolation:isolate;box-shadow:0 24px 60px -28px rgba(91,75,255,.45)}
@media(max-width:720px){.hero{grid-template-columns:1fr;padding:22px 18px}}
h1{font-size:clamp(2.1rem,5.8vw,3.5rem);line-height:1.1;margin:0 0 12px;letter-spacing:-.025em;padding-bottom:.08em;background:linear-gradient(100deg,#2f63ff,#7c4dff,#d63384,#2f63ff);background-size:300% 100%;-webkit-background-clip:text;background-clip:text;color:transparent;-webkit-text-fill-color:transparent;animation:flow 9s ease-in-out infinite;filter:url(#liq)}
h2{font-size:1.75rem;margin:0 0 6px;letter-spacing:-.015em;background:linear-gradient(90deg,var(--b),var(--v),var(--b));background-size:200% 100%;-webkit-background-clip:text;background-clip:text;color:transparent;-webkit-text-fill-color:transparent;animation:flow 10s ease-in-out infinite}
h3{margin:0 0 4px;font-size:1.05rem}
h4{margin:14px 0 2px;font-size:.95rem;color:var(--ac)}
.lead{color:var(--mu);max-width:62ch;margin:0 0 18px}
:focus-visible{outline:2px solid var(--ac);outline-offset:2px}
#die svg{width:100%;max-width:300px;display:block;margin:auto}
#flow{display:flex;flex-wrap:wrap;gap:6px}
#flow button{font:inherit;font-weight:500;padding:8px 14px;border:1px solid var(--bd);border-bottom:4px solid var(--c);background:var(--sf);color:var(--tx);border-radius:10px;cursor:pointer}
#flow button[aria-selected=true]{background:var(--c);color:var(--bg);border-color:var(--c)}
#fp,.ph,details,.grp,.cc{background:var(--sf);border:1px solid var(--bd);border-left:6px solid var(--c);border-radius:16px;box-shadow:0 10px 30px -16px rgba(91,75,255,.28)}
#fp{padding:12px 16px;margin-top:10px;min-height:7.5rem}
#fp p{margin:4px 0}
details{margin:10px 0;position:relative}
summary{cursor:pointer;padding:13px 14px;font-weight:700;display:flex;justify-content:space-between;gap:8px;align-items:center}
details>div{padding:0 18px 34px}
.guide::after{content:"@theadityakryadav";position:absolute;right:16px;bottom:8px;opacity:.25;font-weight:700;pointer-events:none}
.mk{font-size:.72rem;font-weight:500;color:var(--ac);border:1px solid var(--ac);border-radius:99px;padding:0 10px;white-space:nowrap}
ul{margin:4px 0;padding-left:1.2em}
li{margin:4px 0}
pre{background:var(--bg);border:1px solid var(--bd);padding:10px;overflow-x:auto;font:13px/1.5 "IBM Plex Mono",ui-monospace,monospace;border-radius:8px}
.fig{background:var(--bg);border:1px solid var(--bd);border-radius:10px;padding:10px;margin:10px 0}
.fig svg{width:100%;max-width:420px;display:block}
.yt{display:inline-block;margin:4px 8px 0 0;padding:6px 14px;border-radius:99px;background:var(--c);color:var(--bg);text-decoration:none;font-weight:700}
.ph{padding:12px 16px;margin:10px 0}
.ph p{margin:0 0 6px;color:var(--mu)}
.ph label{display:flex;gap:10px;padding:3px 0;cursor:pointer}
progress{width:100%;height:10px;accent-color:var(--g)}
.cc{padding:12px 16px;margin:12px 0;--c:var(--ac)}
.bar{display:grid;grid-template-columns:120px 1fr 48px;gap:10px;align-items:center;margin:6px 0}
.bar i{height:14px;background:var(--c);border-radius:7px;display:block}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(270px,1fr));gap:12px}
.grp{padding:12px 16px}
.grp ul{list-style:none;padding:0;margin:6px 0 0}
.grp li{margin:9px 0}
a{color:var(--ac)}
small{color:var(--mu)}
.tw{overflow-x:auto}
table{width:100%;min-width:600px;border-collapse:collapse;background:var(--sf)}
th,td{text-align:left;padding:10px 12px;border-bottom:1px solid var(--bd);vertical-align:top}
td:first-child{border-left:6px solid var(--c);font-weight:700}
footer{margin-top:48px;color:var(--mu);font-size:.9rem}
button.yt{border:0;font:inherit;font-weight:700;cursor:pointer;white-space:nowrap}
dialog{border:1px solid var(--bd);border-radius:16px;background:var(--sf);color:var(--tx);padding:20px;width:min(380px,92vw)}
dialog::backdrop{background:#0008}
input.t{width:100%;box-sizing:border-box;font:inherit;padding:9px 12px;margin:6px 0;border-radius:10px;border:1px solid var(--bd);background:var(--bg);color:var(--tx)}
.tabs{display:flex;gap:6px;margin-bottom:8px}
.nw{display:grid;grid-template-columns:72px 1fr;gap:12px;align-items:start}
.nw svg{width:72px;height:72px}
.fr{display:flex;flex-wrap:wrap;gap:12px;margin-bottom:12px}
.fr .fig{flex:1 1 240px;margin:0}
@keyframes flow{0%,100%{background-position:0 50%}50%{background-position:100% 50%}}
@keyframes morph{0%,100%{border-radius:46% 54% 60% 40%/50% 40% 60% 50%;transform:translate(0,0) rotate(0)}33%{border-radius:60% 40% 38% 62%/42% 58% 42% 58%;transform:translate(-24px,18px) rotate(40deg)}66%{border-radius:38% 62% 52% 48%/58% 44% 56% 42%;transform:translate(16px,-14px) rotate(-30deg)}}
.hero::before,.hero::after{content:"";position:absolute;z-index:-1;filter:blur(26px);animation:morph 14s ease-in-out infinite}
.hero::before{width:300px;height:300px;right:-60px;top:-80px;background:linear-gradient(135deg,var(--b),var(--v));opacity:.5}
.hero::after{width:240px;height:240px;left:-50px;bottom:-90px;background:linear-gradient(135deg,var(--g),var(--r));animation-delay:-6s;opacity:.3}
.mk{-webkit-text-fill-color:var(--ac)}
.ph,.grp,details,.yt{transition:transform .3s,box-shadow .3s}
.ph:hover,.grp:hover,details:hover{transform:translateY(-3px);box-shadow:0 18px 40px -16px rgba(91,75,255,.45)}
.yt:hover{transform:translateY(-2px);box-shadow:0 10px 22px -10px var(--c)}
@media(prefers-reduced-motion:reduce){*,::before,::after{animation:none!important;transition:none!important}h1{filter:none}}
[hidden]{display:none!important}
nav a.on{color:var(--ac);border-bottom:2px solid var(--ac)}
#die svg{animation:fl 7s ease-in-out infinite}
@keyframes fl{50%{transform:translateY(-10px) rotate(2deg)}}
.rv{opacity:0;transform:translateY(18px);transition:opacity .6s,transform .6s,box-shadow .3s}
.rv.in{opacity:1;transform:none}
.rv.in:hover{transform:translateY(-3px)}
.lv{padding:14px 18px;margin:12px 0;background:var(--sf);border:1px solid var(--bd);border-left:6px solid var(--c);border-radius:16px;box-shadow:0 10px 30px -16px rgba(91,75,255,.28)}
.lv label{display:flex;gap:10px;padding:3px 0;cursor:pointer}
.lv.cur{box-shadow:0 0 0 2px var(--ac),0 14px 40px -12px rgba(91,75,255,.55);animation:pulse 2.4s ease-in-out infinite}
.lv.done{opacity:.7}
.nx{display:none;font-style:normal;font-size:.72rem;background:var(--ac);color:#fff;border-radius:99px;padding:1px 10px;-webkit-text-fill-color:#fff}
.lv.cur .nx{display:inline-block}
@keyframes pulse{50%{box-shadow:0 0 0 5px color-mix(in srgb,var(--ac) 25%,transparent),0 14px 40px -12px rgba(91,75,255,.55)}}
.b2{height:12px;background:var(--bd);border-radius:9px;overflow:hidden}
.b2 i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--b),var(--v),var(--r),var(--b));background-size:200% 100%;animation:flow 4s linear infinite;transition:width .8s cubic-bezier(.2,.8,.2,1)}
.cf{position:fixed;width:9px;height:9px;border-radius:50%;pointer-events:none;z-index:50;animation:pop 1.1s ease-out forwards}
@keyframes pop{to{transform:translate(var(--dx),var(--dy)) scale(.3);opacity:0}}
#rw{display:inline-block;color:var(--ac);transition:opacity .4s,filter .4s}
#rw.o{opacity:0;filter:blur(6px)}
.chip{display:inline-block;margin:3px 6px 3px 0;padding:3px 12px;border:1px solid var(--bd);border-radius:99px;background:var(--sf);font-size:.9rem}
fieldset.qq{border:0;border-top:1px solid var(--bd);margin:8px 0;padding:8px 0}
legend{font-weight:700;padding:0}
.fb{display:block;color:var(--mu)}
body::after{content:"";position:fixed;inset:-20%;z-index:-1;pointer-events:none;background:radial-gradient(40% 40% at 20% 20%,rgba(47,99,255,.16),transparent),radial-gradient(40% 40% at 80% 30%,rgba(124,77,255,.16),transparent),radial-gradient(40% 40% at 50% 90%,rgba(214,51,132,.1),transparent);animation:aur 22s ease-in-out infinite alternate}
@keyframes aur{to{transform:translate(4%,3%) rotate(6deg) scale(1.08)}}
.yt{background-image:linear-gradient(110deg,transparent 30%,rgba(255,255,255,.35) 50%,transparent 70%);background-size:250% 100%;animation:sh 5s linear infinite}
@keyframes sh{to{background-position:-150% 0}}
.co label{display:flex;gap:8px;padding:3px 0}
#cv svg{width:100%;height:auto;border:1px solid var(--bd);border-radius:10px;margin:8px 0}

/* ECE Study Hub expansion */
:root{scroll-behavior:smooth}
.kicker{font-size:.76rem;letter-spacing:.12em;text-transform:uppercase;color:var(--ac);font-weight:800}
.module-head{display:flex;gap:14px;align-items:flex-start;justify-content:space-between;flex-wrap:wrap}
.module-head p{max-width:68ch}
.feature{padding:16px;background:var(--sf);border:1px solid var(--bd);border-radius:16px}
.feature h3{margin-bottom:6px}
.callout{padding:14px 16px;border-radius:14px;background:#f0efff;border:1px solid #d8d3ff;color:#29245f}
.dark-note{font-size:.86rem;color:var(--mu)}
.tag{display:inline-block;padding:3px 9px;border-radius:99px;background:#eeedff;color:#4035a9;font-size:.78rem;font-weight:700;margin:2px}
.action{border:0;border-radius:10px;padding:10px 14px;background:var(--ac);color:white;font:inherit;font-weight:700;cursor:pointer}
.action.secondary{background:#ecebff;color:#332a9c}
.action:focus-visible{outline:3px solid #17104f;outline-offset:3px}
textarea.tool-input,input.tool-input,select.tool-input{font:inherit;width:100%;box-sizing:border-box;padding:10px 12px;border:1px solid var(--bd);border-radius:10px;background:var(--bg);color:var(--tx);margin:5px 0 10px}
.tool-output{white-space:pre-wrap;background:var(--bg);border:1px solid var(--bd);border-radius:10px;padding:12px;min-height:44px;overflow-wrap:anywhere}
.progress-label{display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap}
.module-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(245px,1fr));gap:12px}
.checklist label{display:flex;gap:9px;align-items:flex-start;margin:7px 0}
.flashcard{min-height:130px;display:grid;place-items:center;text-align:center;padding:20px;border:1px solid var(--bd);border-radius:16px;background:linear-gradient(140deg,#fff,#f0efff);font-size:1.15rem;font-weight:700}
@media(max-width:650px){nav{gap:14px}nav b{margin-right:8px}.bar{grid-template-columns:95px 1fr 42px}.hero{margin-top:12px}}

/* Launchpad additions */
nav{position:relative}nav a,.bnav a{position:relative;z-index:1;transition:color .25s}
nav a:hover:not(.on){background:color-mix(in srgb,var(--ac) 12%,transparent)}
nav a.on{background:none!important;color:#fff!important;border:0!important}
.liq{position:absolute;left:0;top:0;width:0;height:0;border-radius:12px;z-index:0;pointer-events:none;background:linear-gradient(135deg,#38a8ff,#5b4bff 55%,#a855f7);box-shadow:inset 0 1px 1px rgba(255,255,255,.55),inset 0 -6px 12px rgba(0,0,0,.18),0 10px 24px -8px rgba(91,75,255,.8);transition:left .55s cubic-bezier(.34,1.45,.5,1),top .55s cubic-bezier(.34,1.45,.5,1),width .55s cubic-bezier(.34,1.45,.5,1),height .55s cubic-bezier(.34,1.45,.5,1),opacity .2s}
.liq::before{content:'';position:absolute;left:8px;right:8px;top:1px;height:42%;border-radius:12px;background:linear-gradient(rgba(255,255,255,.4),rgba(255,255,255,0))}
.liq.mv{animation:liqm .55s ease}@keyframes liqm{40%{transform:scale(1.04,.94)}70%{transform:scale(.98,1.04)}}
nav .brand:focus-visible{outline:2px solid var(--ac);border-radius:10px}
@media(min-width:900px){header{backdrop-filter:blur(20px) saturate(1.5);background:color-mix(in srgb,var(--sf) 72%,transparent)}html:not([data-theme=light]) header{background:rgba(13,20,40,.72)}}
@media(max-width:899px){.bnav{backdrop-filter:blur(18px) saturate(1.5);background:color-mix(in srgb,var(--sf) 76%,transparent)}.bnav .liq{border-radius:14px;background:color-mix(in srgb,var(--ac) 20%,transparent);box-shadow:inset 0 0 0 1px color-mix(in srgb,var(--ac) 45%,transparent),inset 0 1px 1px rgba(255,255,255,.35)}.bnav .liq::before{display:none}}
nav a svg{width:16px;height:16px;vertical-align:-2px;margin-right:6px}nav a i{font-style:normal;margin-right:4px}nav .ng{display:none}
@media(min-width:900px){nav .ng{display:block;margin:14px 10px 4px;font-size:.68rem;letter-spacing:.12em;text-transform:uppercase;color:var(--mu);font-weight:800}nav a i{display:inline-block;width:24px;margin:0}nav a svg{width:18px;height:18px;vertical-align:-3px}}
.bnav{display:none}
@media(max-width:899px){.bnav{display:flex;position:fixed;left:0;right:0;bottom:0;z-index:55;background:var(--sf);border-top:1px solid var(--bd);padding:6px 4px calc(6px + env(safe-area-inset-bottom,0px))}.bnav a{flex:1;display:flex;flex-direction:column;align-items:center;gap:2px;text-decoration:none;color:var(--mu);font-size:.7rem;font-weight:700;min-height:48px;justify-content:center}.bnav a.on{color:var(--ac)}.bnav svg,.bnav i{width:24px;height:24px;font-style:normal;font-size:1.25rem;line-height:24px;text-align:center}body{padding-bottom:72px}#wmk b{bottom:70px;right:auto;left:10px}}
.pfh{display:flex;gap:18px;flex-wrap:wrap;align-items:center;padding:18px;background:var(--sf);border:1px solid var(--bd);border-radius:18px}
.pfa{width:96px;height:96px;border-radius:50%;background:linear-gradient(135deg,#2f63ff,#d63384);display:grid;place-items:center;color:#fff;font-size:2.2rem;font-weight:800;overflow:hidden;flex:none;border:3px solid var(--bd);-webkit-text-fill-color:#fff}.pfa img{width:100%;height:100%;object-fit:cover}
.pfi{flex:1 1 240px;min-width:0}.pfi h3{font-size:1.25rem;margin:0}.pfst{display:flex;gap:20px;margin:8px 0}.pfst b{display:block;font-size:1.1rem}
.pfg{display:grid;grid-template-columns:repeat(3,1fr);gap:4px;margin-top:12px}@media(min-width:700px){.pfg{gap:8px}}
.pft{position:relative;aspect-ratio:1;border-radius:10px;overflow:hidden;background:linear-gradient(135deg,#2f63ff,#7c4dff);color:#fff;border:0;cursor:pointer;padding:0;font:inherit;-webkit-text-fill-color:#fff}.pft img{width:100%;height:100%;object-fit:cover}.pft span{position:absolute;left:0;right:0;bottom:0;padding:6px 8px;font-size:.75rem;font-weight:700;background:linear-gradient(transparent,#000a);text-align:left}
.pfc{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:12px;margin-top:12px}.pfd{background:var(--sf);border:1px solid var(--bd);border-radius:14px;overflow:hidden}.pfd img{width:100%;height:140px;object-fit:cover;display:block}.pfd>div{padding:10px 12px}.pfd .pfu{background:none;border:0;color:var(--ac);font:inherit;font-weight:700;padding:0;cursor:pointer}
.pfs{margin-top:14px;padding:14px;background:var(--sf);border:1px solid var(--bd);border-radius:14px}
#pf-dlg{width:min(560px,94vw);max-height:90vh;overflow:auto}}
.kchips{display:flex;gap:8px;flex-wrap:wrap;margin:10px 0}.kchips button{font:inherit;font-weight:700;border:2px solid var(--bd);background:var(--sf);color:var(--tx);border-radius:99px;padding:8px 14px;cursor:pointer;min-height:40px}.kchips button[aria-pressed=true]{background:var(--ac);border-color:var(--ac);color:#fff}
.kbox{background:var(--sf);border:1px solid var(--bd);border-radius:16px;padding:12px;height:min(52vh,420px);overflow-y:auto;margin:10px 0}
.kb{max-width:88%;padding:10px 14px;border-radius:14px;margin:8px 0;white-space:pre-wrap;overflow-wrap:anywhere}.kb.me{margin-left:auto;background:var(--ac);color:#fff}.kb.ai{background:var(--bg);border:1px solid var(--bd)}.kb small{display:block;opacity:.7}
.kb .nm{font-weight:800;font-size:.8rem}.kb .ac{display:flex;gap:6px;margin-top:6px}.kb .ac button{font:inherit;font-size:.78rem;border:1px solid var(--bd);background:transparent;color:inherit;border-radius:8px;padding:4px 10px;cursor:pointer;min-height:32px}
.kst{display:flex;gap:8px;flex-wrap:wrap;margin:6px 0}.kst button{font:inherit;border:1px dashed var(--bd);background:var(--sf);color:var(--tx);border-radius:10px;padding:8px 12px;cursor:pointer;text-align:left;min-height:40px}
html:not([data-theme=light]){--bg:#0b1020;--sf:#131a2e;--tx:#e8ecf8;--mu:#9aa6c6;--bd:#242d49;--ac:#6aa8ff;color-scheme:dark}
html:not([data-theme=light]) body{background:var(--bg)}
html:not([data-theme=light]) body::before{background:rgba(11,16,32,.85)}
html:not([data-theme=light]) header{background:#0d1428}
html:not([data-theme=light]) :is(.hero,.flashcard){background:linear-gradient(160deg,#131a2e,#1a2140)}
html:not([data-theme=light]) .callout{background:#18213f;border-color:#2a3560;color:#dfe6ff}
html:not([data-theme=light]) .tag{background:#1d2750;color:#bcd0ff}
html:not([data-theme=light]) .action{background:#3b82f6;color:#fff}
html:not([data-theme=light]) .action.secondary{background:#1d2750;color:#cfe0ff}
nav b.brand{display:flex;gap:8px;align-items:center;line-height:1.2}nav b.brand svg{width:30px;height:30px;flex:none}nav b.brand small{display:block;font-weight:600;font-size:.68rem;color:var(--mu)}
@media(min-width:900px){header{position:fixed;left:0;top:0;bottom:0;width:236px;border-right:1px solid var(--bd);border-bottom:0;backdrop-filter:none}body::before{display:none}nav{flex-direction:column;align-items:stretch;gap:2px;height:100%;max-width:none;padding:14px 10px;overflow-y:auto;overflow-x:hidden;box-sizing:border-box}nav b{margin:0 0 12px;padding:4px 8px}nav a{padding:10px 12px;border-radius:9px;border-bottom:0!important}nav a.on{background:color-mix(in srgb,var(--ac) 18%,transparent)}nav #jp{margin-top:auto;align-self:flex-start}nav #au,nav #th{width:100%;justify-content:center}main{margin-left:236px;max-width:1120px;padding:0 28px 64px}footer{margin-left:236px}}
.dsh h2{font-size:1.9rem}
.dst{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px;margin:14px 0}
.dsc{background:var(--sf);border:1px solid var(--bd);border-radius:14px;padding:14px}.dsc small{display:block}.dsc b{display:block;font-size:1.8rem;line-height:1.25}.dsc em{font-style:normal;font-size:.8rem;color:#22c55e}
.dgrid{display:grid;grid-template-columns:minmax(0,2fr) minmax(0,1fr);gap:16px}@media(max-width:899px){.dgrid{grid-template-columns:1fr}}
.dhd{display:flex;justify-content:space-between;align-items:center;margin:8px 0}.dhd h3{margin:0}.dl2{padding:8px 14px;border:1px solid var(--bd);border-radius:10px;text-decoration:none;font-weight:700;background:var(--sf)}
.dc3{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
.dcc{background:var(--sf);border:1px solid var(--bd);border-radius:14px;overflow:hidden}.dart{height:84px;display:grid;place-items:center;font-size:2.2rem;background:linear-gradient(135deg,var(--pc),#0b1020)}.dcc .bd{padding:12px}.dcc h4{margin:6px 0 2px;color:var(--tx)}
.dbar{height:8px;background:var(--bd);border-radius:9px;overflow:hidden;margin:6px 0 10px}.dbar i{display:block;height:100%;background:var(--pc)}
.dbtn{display:block;width:100%;padding:10px;border:0;border-radius:10px;background:#3b82f6;color:#fff;font:inherit;font-weight:700;cursor:pointer;min-height:44px}
.dcard{background:var(--sf);border:1px solid var(--bd);border-radius:14px;padding:16px;margin:12px 0}.dcard h3{margin:0 0 8px}
.dch{display:flex;align-items:flex-end;gap:8px;height:150px;margin-top:10px}.dch div{flex:1;text-align:center;font-size:.75rem;color:var(--mu);display:flex;flex-direction:column;justify-content:flex-end;height:100%}.dch i{display:block;background:linear-gradient(#38bdf8,#6366f1);border-radius:6px 6px 0 0;min-height:2px}
.dsg{padding:10px;margin:8px 0;border:1px solid var(--bd);border-radius:10px}
.trk{width:100%;min-width:0}.trk td,.trk th{padding:8px}
.st{display:inline-block;border-radius:99px;padding:2px 10px;color:#fff;font-size:.75rem;font-weight:800}
#wmk{position:fixed;inset:0;z-index:40;pointer-events:none}#wmk svg{display:none}
#wmk b{position:absolute;right:14px;bottom:10px;font-size:.8rem;color:var(--mu);background:var(--sf);padding:3px 10px;border-radius:99px;border:1px solid var(--bd)}
.fw{margin-top:12px;padding-top:10px;border-top:1px dashed var(--bd);display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.fw a{padding:8px 12px;border-radius:10px;text-decoration:none;font-weight:700;font-size:.9rem;min-height:20px}
.fw .fa{background:var(--ac);color:#fff}.fw .fb{border:2px solid var(--ac);color:var(--ac)}
.fw small{flex:1 1 100%}
.fban{margin:12px 0;padding:14px 16px;border-radius:16px;background:linear-gradient(135deg,#2f63ff1a,#7c4dff26);border:1px solid var(--bd)}
.fban a{display:inline-block;margin:4px 6px 0 0;padding:6px 12px;border-radius:99px;background:var(--sf);border:1px solid var(--bd);text-decoration:none;font-weight:700}
.yt{background-color:var(--c,var(--ac))!important;color:#fff!important;min-height:40px;display:inline-flex;align-items:center}
.pw{margin-top:28px}.pw .chips{display:flex;gap:8px;flex-wrap:wrap;margin:10px 0}
.pw .chips a{padding:8px 14px;border-radius:99px;background:var(--sf);border:1px solid var(--bd);text-decoration:none;color:var(--tx);font-weight:700;min-height:20px}
.ptabs{display:flex;gap:8px;overflow-x:auto;padding:4px 2px 10px;scroll-snap-type:x proximity}
.ptabs button{flex:0 0 auto;scroll-snap-align:start;font:inherit;font-weight:700;border:2px solid var(--bd);background:var(--sf);color:var(--tx);border-radius:14px;padding:10px 14px;cursor:pointer;min-height:44px}
.ptabs button[aria-selected=true]{background:var(--pc);border-color:var(--pc);color:#fff;box-shadow:0 10px 24px -10px var(--pc)}
.phead{border-radius:20px;padding:18px;color:#fff;background:linear-gradient(135deg,var(--pc),#1b1650);margin-bottom:12px}
.phead h3{color:#fff;font-size:1.3rem;margin:0}.phead p{margin:4px 0 10px;color:#ffffffd9}
.phead .b2{background:#ffffff40}
.stp{position:relative;margin:0 0 14px 26px;padding:14px 16px;background:var(--sf);border:1px solid var(--bd);border-radius:16px;box-shadow:0 10px 26px -18px var(--pc)}
.stp::before{content:attr(data-n);position:absolute;left:-26px;top:14px;width:30px;height:30px;border-radius:50%;background:var(--pc);color:#fff;display:grid;place-items:center;font-weight:800;font-size:.85rem}
.stp::after{content:"";position:absolute;left:-12px;top:44px;bottom:-16px;width:2px;background:var(--bd)}
.stp:last-child::after{display:none}
.stp.ok{border-color:var(--pc)}.stp.ok::before{content:"✓"}
.stp h4{margin:0;color:var(--tx);font-size:1.02rem}
.lvl{display:inline-block;font-size:.72rem;font-weight:800;border-radius:99px;padding:2px 10px;margin-left:6px;color:#fff}
.stp .row{display:flex;gap:8px;flex-wrap:wrap;margin:10px 0 6px}
.stp .row a{padding:9px 14px;border-radius:12px;text-decoration:none;font-weight:700;min-height:20px}
.stp .res{background:var(--pc);color:#fff}.stp .vid{background:#fff0;border:2px solid var(--pc);color:var(--pc)}
.stp label{display:flex;gap:10px;align-items:flex-start;padding:6px 0;cursor:pointer;color:var(--mu);font-size:.92rem}
.stp input{width:22px;height:22px;flex:none}
a,button,summary,label,.action,.yt{touch-action:manipulation;-webkit-tap-highlight-color:rgba(91,75,255,.15)}
button:active,.action:active,.yt:active,.lk:active{transform:scale(.96)}
.lp{margin-top:28px}.lp h2{margin-bottom:4px}
.mot{display:grid;grid-template-columns:96px 1fr;gap:16px;align-items:center;padding:18px;border-radius:20px;background:linear-gradient(135deg,#2f63ff,#7c4dff);color:#fff}
.mot svg{width:96px;height:96px}.mot q{font-size:1.15rem;font-weight:700;display:block}.mot small{color:#e6e3ff}
.stat{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:10px;margin:12px 0}
.stat div{background:var(--sf);border:1px solid var(--bd);border-radius:14px;padding:12px;text-align:center}
.stat b{display:block;font-size:1.6rem;color:var(--ac)}
.lk{display:block;padding:10px 12px;margin:6px 0;border:1px solid var(--bd);border-radius:12px;background:var(--sf);color:var(--tx);text-decoration:none;min-height:44px;box-sizing:border-box}
.lk:hover{border-color:var(--ac)}.lk small{display:block}
.pick{display:flex;gap:10px;flex-wrap:wrap;align-items:center}.pick select{max-width:260px}
.err{color:var(--r);font-size:.9rem;min-height:1.2em}
.fld{display:block;margin:8px 0;font-weight:700}
@media(max-width:560px){.mot{grid-template-columns:1fr}.mot svg{margin:auto}}
#sp{position:fixed;inset:0;z-index:100;background:radial-gradient(circle at 50% 40%,#2b2f8f,#0b1020);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;color:#cdd6ff;transition:opacity .7s;cursor:pointer}
#sp .dr{fill:none;stroke:#8fb0ff;stroke-width:3;stroke-linecap:round;stroke-dasharray:260;stroke-dashoffset:260;animation:dr 1.8s ease forwards}
@keyframes dr{to{stroke-dashoffset:0}}
@keyframes rise{from{opacity:0;transform:translateY(12px)}}
#sp h2{background:none;-webkit-text-fill-color:#fff;color:#fff;animation:rise 1s .8s both;margin:8px 0 0}
#sp p{animation:rise 1s 1.2s both;margin:0}
dialog{max-height:88vh;overflow:auto}
dialog p.fi{animation:rise .6s both;animation-delay:calc(var(--i)*.12s)}
.sres{display:block;width:100%;text-align:left;font:inherit;background:var(--sf);border:1px solid var(--bd);border-radius:10px;padding:8px 12px;margin:6px 0;cursor:pointer;color:var(--tx)}
.hit{outline:3px solid var(--ac);border-radius:8px}
.chip[data-tool]{cursor:pointer;border-color:var(--ac);transition:transform .2s}
.chip[data-tool]:hover{transform:translateY(-2px);background:var(--bg)}
.fl{animation:fl 6s ease-in-out infinite}
.ol{display:flex;flex-wrap:wrap;gap:6px;margin:8px 0}
#sfab{position:fixed;right:16px;bottom:calc(16px + env(safe-area-inset-bottom,0px));z-index:61;width:56px;height:56px;min-height:56px;padding:0;border-radius:50%;display:grid;place-items:center;margin:0;box-shadow:0 12px 28px -8px rgba(91,75,255,.65)}
main{padding-bottom:100px!important}
@media(prefers-reduced-motion:reduce){#sp{display:none}}
@media(max-width:640px){nav a,.yt,.chip{min-height:40px}main{padding-left:12px;padding-right:12px}dialog{width:94vw}}
</style></head><body><svg width="0" height="0" style="position:absolute" aria-hidden="true"><filter id="liq"><feTurbulence type="fractalNoise" baseFrequency="0.008 0.02" numOctaves="2" seed="3"><animate attributeName="baseFrequency" dur="12s" values="0.008 0.02;0.012 0.03;0.008 0.02" repeatCount="indefinite"/></feTurbulence><feDisplacementMap in="SourceGraphic" scale="7"/></filter></svg>
<header><nav><b class='brand'><svg viewBox='0 0 32 32' aria-hidden='true'><defs><linearGradient id='brg' x1='0' y1='0' x2='1' y2='1'><stop offset='0' stop-color='#38bdf8'/><stop offset='.55' stop-color='#4f6bff'/><stop offset='1' stop-color='#9b5cff'/></linearGradient></defs><rect width='32' height='32' rx='9' fill='url(#brg)'/><rect x='9' y='9' width='14' height='14' rx='3' fill='none' stroke='#fff' stroke-width='1.8'/><path d='M12 17h2l1.5-4 2 8 1.5-4H21' stroke='#fff' stroke-width='1.8' fill='none' stroke-linecap='round' stroke-linejoin='round'/><path d='M13 5v4M19 5v4M13 23v4M19 23v4M5 13h4M5 19h4M23 13h4M23 19h4' stroke='#fff' stroke-width='1.6' stroke-linecap='round' opacity='.85'/><path d='M0 6C3 1 22 0 32 6v5C20 8 9 9 0 12z' fill='#fff' opacity='.2'/></svg><span>ECE Study Hub<small>@theadityakryadav</small></span></b><span class='ng'>Main</span><a href="#dash"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><rect x='3' y='3' width='7' height='9' rx='1.5'/><rect x='14' y='3' width='7' height='5' rx='1.5'/><rect x='14' y='12' width='7' height='9' rx='1.5'/><rect x='3' y='16' width='7' height='5' rx='1.5'/></svg>Dashboard</a><a href="#home"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M3 11l9-8 9 8'/><path d='M5 10v10h5v-6h4v6h5V10'/></svg>Home</a><a href="#learn"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M2 9l10-5 10 5-10 5z'/><path d='M6 11v5c0 1.5 3 3 6 3s6-1.5 6-3v-5'/></svg>Learn paths</a><span class='ng'>Academy</span><a href="#ece-academy"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M4 4h10a4 4 0 0 1 4 4v12H8a4 4 0 0 1-4-4z'/><path d='M4 16a4 4 0 0 1 4-4h10'/></svg>ECE Academy</a><a href="#ai-data"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M3 3v18h18'/><path d='M7 15l4-4 3 3 5-6'/></svg>AI &amp; Data</a><a href="#virtual-labs"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M9 3h6M10 3v6l-5 9a2 2 0 0 0 2 3h10a2 2 0 0 0 2-3l-5-9V3'/><path d='M7.5 15h9'/></svg>Virtual labs</a><a href="#project-studio"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M14.7 6.3a4 4 0 0 0-5 5L3 18l3 3 6.7-6.7a4 4 0 0 0 5-5l-2.5 2.5-2.4-.6-.6-2.4z'/></svg>Project studio</a><a href="#vlsi"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><rect x='5' y='5' width='14' height='14' rx='2'/><rect x='9' y='9' width='6' height='6'/><path d='M9 1v3M15 1v3M9 20v3M15 20v3M1 9h3M1 15h3M20 9h3M20 15h3'/></svg>VLSI</a><a href="#embedded"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><rect x='3' y='4' width='18' height='16' rx='2'/><path d='M7 9l3 3-3 3M12 15h5'/></svg>Embedded</a><a href="#iot"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M2 9a15 15 0 0 1 20 0M5 12.5a10 10 0 0 1 14 0M8.5 16a5 5 0 0 1 7 0'/><circle cx='12' cy='19' r='1'/></svg>IoT</a><a href="#design"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M12 2l10 5-10 5L2 7z'/><path d='M2 12l10 5 10-5M2 17l10 5 10-5'/></svg>Design</a><a href="#projects"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M5 15c-1 1-2 4-2 6 2 0 5-1 6-2'/><path d='M14 4c4 0 6 2 6 6-3 5-7 8-10 9l-5-5c1-3 4-7 9-10z'/><circle cx='15' cy='9' r='1.5'/></svg>Projects</a><span class='ng'>Career &amp; research</span><a href="#career-centre"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><rect x='3' y='7' width='18' height='13' rx='2'/><path d='M9 7V5a2 2 0 0 1 2-2h2a2 2 0 0 1 2 2v2M3 13h18'/></svg>Career</a><a href="#industry"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M3 21V9l6 4V9l6 4V5h6v16z'/><path d='M3 21h18'/></svg>Industry</a><a href="#research"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M6 2h8l5 5v15H6z'/><path d='M14 2v5h5M9 13h6M9 17h6'/></svg>Research</a><span class='ng'>Connect</span><a href="#community"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M21 12a8 8 0 0 1-11.6 7.1L4 20l1-4.6A8 8 0 1 1 21 12z'/></svg>Community</a><a href="#profile"><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><circle cx='12' cy='8' r='4'/><path d='M4 21a8 8 0 0 1 16 0'/></svg>Profile</a><button id='th' class='yt' style='--c:var(--mu);margin:6px 0'>Light mode</button><span id="jp" class="mk"></span><button id="au" class="yt" style="--c:var(--ac);margin:0">Sign in</button></nav></header>
<main>
<section id="top" class="hero"><div>
<h1>From first circuit to professional engineer</h1>
<p class="lead">Free, in-depth learning paths for <b id="rw">VLSI</b>, with four levels from beginner to professional, projects, research and study-abroad guidance.</p>
<p class="callout"><b>Learning platform prototype:</b> Progress is saved locally in this browser. AI tutoring, cloud sync, verified certificates and secure student accounts require a connected backend and are not provided by this static file.</p><p><small>Free for every learner. Pick a path below: four levels each, a final test, and a certificate when you finish.</small></p></div>
<div id="die"></div></section>
<section id="flow" style="padding-top:28px"><h2>How a chip gets made</h2>
<p class="lead">Pick a stage to see who works on it and with which tools. Colors mark the track: cyan foundations, pink RTL design, blue verification, violet timing and physical design.</p>
<div id="flow-tabs" role="tablist" aria-label="Chip design flow"></div><div id="fp" aria-live="polite"></div></section>

<section id="basics"><h2>Study guides</h2>
<p class="lead">Read the idea, go deeper, do the practice, then watch the videos. Video buttons open YouTube searches for the topic.</p>
<div id="gd"></div></section>

<section id="roadmap"><h2>12-month roadmap</h2>
<p class="lead">Sized for 2–3 hours a day from a beginner start. Tick tasks as you finish them; progress is saved in this browser.</p>
<p><progress id="pg" value="0"></progress><small id="pt"></small></p>
<div class="cc"><h3>Months spent per track</h3><div id="ch"></div><small>Out of 12 months. Verification and RTL get the most time because those are the roles you are targeting.</small></div>
<div id="rm"></div></section>

<section id="resources"><h2>Learning resources <span class="mk">@theadityakryadav</span></h2>
<p class="lead">Free and open-source first. Links open other sites.</p>
<div class="grid" id="res"></div></section>

<section id="news"><h2>Chip industry news</h2>
<p class="lead">Snapshot compiled on December 3, 2026. The daily sources below publish new stories every day.</p>
<div class="fr"><div class="fig" id="wf"></div><div class="fig"><svg viewBox="0 0 240 130" role="img" aria-label="Simplified NMOS transistor cross-section"><rect y="70" width="240" height="60" fill="var(--b)" opacity=".3"/><rect x="25" y="58" width="55" height="24" rx="3" fill="var(--g)"/><rect x="160" y="58" width="55" height="24" rx="3" fill="var(--g)"/><rect x="80" y="62" width="80" height="6" fill="var(--mu)"/><rect x="80" y="40" width="80" height="22" rx="3" fill="var(--v)"/><g font-size="11" fill="var(--tx)"><text x="30" y="52">Source</text><text x="176" y="52">Drain</text><text x="108" y="34">Gate</text><text x="80" y="108">p-type substrate</text></g></svg><small>A simplified NMOS transistor. The gate voltage controls current between source and drain.</small></div></div>
<div class="grid" id="nw"></div>
<div class="cc"><h3>Updated daily</h3><p style="margin:4px 0"><small>These sites publish every day. Open them for the latest.</small></p><div id="ds"></div></div></section>
<section id="careers"><h2>Roles, projects and interviews</h2>
<p class="lead">Companies hiring this skill set include AMD, NVIDIA, Intel, Qualcomm, Texas Instruments, Arm, Samsung, MediaTek, Synopsys and Cadence.</p>
<div class="tw"><table><tr><th>Role</th><th>What you do</th><th>Learn first</th></tr>
<tr style="--c:var(--r)"><td>RTL design</td><td>Write the Verilog or SystemVerilog that becomes the chip.</td><td>FSMs, timing, CDC, pipelining</td></tr>
<tr style="--c:var(--b)"><td>Design verification</td><td>Build testbenches and UVM environments, find bugs, close coverage.</td><td>SystemVerilog, UVM, assertions</td></tr>
<tr style="--c:var(--v)"><td>Physical design</td><td>Netlist to layout: floorplan, place, clock tree, route, close timing.</td><td>STA, CMOS, Tcl, OpenROAD</td></tr>
<tr style="--c:var(--g)"><td>DFT</td><td>Add scan and test logic so made chips can be tested.</td><td>Fault models, ATPG basics</td></tr></table></div>
<div class="grid" style="margin-top:12px">
<div class="grp" style="--c:var(--r)"><h3>Portfolio projects</h3><ul><li>ALU and register file</li><li>UART with a self-checking testbench</li><li>Sync and async FIFO</li><li>APB or AXI-lite slave with UVM testbench</li><li>5-stage RISC-V core</li><li>One design taken to layout with OpenROAD</li></ul></div>
<div class="grp" style="--c:var(--b)"><h3>Topics interviewers ask</h3><ul><li>Blocking vs non-blocking assignments</li><li>Latch inference and how to avoid it</li><li>Setup and hold violations, and fixes</li><li>CDC and synchronizers, FIFO depth</li><li>FSM styles, SV constraints, coverage</li><li>UVM phases and the factory</li></ul></div></div></section>

<section id="ece-academy" data-v="ece-academy">
  <div class="module-head"><div><span class="kicker">The complete core curriculum</span><h2>ECE Academy: first year to advanced</h2>
  <p class="lead">A broad Electrical and Electronics Engineering foundation. Follow the prerequisite order, then choose a specialization. The existing VLSI, Embedded, IoT and Design tracks remain available below.</p></div><span class="tag">Core + specialization</span></div>
  <div class="callout"><b>How to study each topic:</b> learn the concept → derive or work through an example → solve problems → simulate or measure → explain it in your own words → record mistakes. Do not treat a checked box as proof of mastery.</div>
  <div class="module-grid" style="margin-top:12px">
    <article class="feature"><h3>01 · Mathematics & physics</h3><p>Algebra, trigonometry, calculus, differential equations, complex numbers, vectors, matrices, probability, statistics, mechanics, electricity, magnetism, waves and semiconductor physics.</p><small>Prerequisite for: circuits, signals, communications, control, devices and ML.</small></article>
    <article class="feature"><h3>02 · Electrical foundations</h3><p>Voltage, current, power, energy, KCL, KVL, resistive networks, source transformations, Thevenin/Norton, AC phasors, impedance, resonance, three-phase basics and measurements.</p><small>Practice: solve DC/AC networks and validate them in a circuit simulator.</small></article>
    <article class="feature"><h3>03 · Electronic devices</h3><p>PN junctions, diodes, rectifiers, BJT, MOSFET, biasing, small-signal models, amplifiers, frequency response, feedback, op-amps, oscillators and power devices.</p><small>Practice: calculate bias points and compare hand analysis with simulation.</small></article>
    <article class="feature"><h3>04 · Digital electronics</h3><p>Number systems, Boolean algebra, K-maps, logic gates, combinational circuits, sequential logic, registers, counters, FSMs, memories, ADC/DAC and timing.</p><small>Practice: design, simulate and test a controller and datapath.</small></article>
    <article class="feature"><h3>05 · Signals & systems</h3><p>Continuous/discrete signals, LTI systems, convolution, Fourier series, Fourier transform, Laplace transform, Z-transform, sampling, aliasing and system properties.</p><small>Practice: calculate and plot system responses using Python.</small></article>
    <article class="feature"><h3>06 · Network theory</h3><p>Transient response, first/second-order circuits, two-port networks, network functions, poles and zeros, filters, graph theory and frequency-domain analysis.</p><small>Practice: derive transfer functions and verify Bode plots.</small></article>
    <article class="feature"><h3>07 · Communication systems</h3><p>AM/FM, sampling, PCM, digital modulation, noise, probability of error, information theory, coding, multiplexing, wireless basics and link budgets.</p><small>Practice: simulate modulation, noise and BER curves.</small></article>
    <article class="feature"><h3>08 · Electromagnetics & RF</h3><p>Vector calculus, Maxwell equations, wave propagation, transmission lines, Smith chart, antennas, radiation, waveguides, microwave components and RF measurements.</p><small>Practice: solve transmission-line and antenna problems.</small></article>
    <article class="feature"><h3>09 · Control systems</h3><p>Modelling, transfer functions, block diagrams, stability, Routh-Hurwitz, root locus, Bode/Nyquist plots, PID control and state-space methods.</p><small>Practice: tune a controller and compare time-domain response.</small></article>
    <article class="feature"><h3>10 · Microprocessors & architecture</h3><p>Instruction sets, assembly concepts, memory, buses, interrupts, timers, peripherals, CPU datapaths, pipelining, caches, RISC-V and computer architecture.</p><small>Practice: write small assembly exercises and build a peripheral interface.</small></article>
    <article class="feature"><h3>11 · DSP & embedded</h3><p>Discrete-time processing, FIR/IIR filters, FFT, fixed-point arithmetic, microcontrollers, GPIO, UART, SPI, I²C, timers, ADC, RTOS and debugging.</p><small>Practice: acquire sensor data, filter it and document latency.</small></article>
    <article class="feature"><h3>12 · Power & energy systems</h3><p>Transformers, machines, power converters, rectifiers, inverters, drives, power systems, protection, renewable energy, batteries and power management.</p><small>Practice: model a converter and analyse efficiency and ripple.</small></article>
  </div>
  <h3 style="margin-top:18px">A sensible learning order</h3>
  <div class="tw"><table><tr><th>Stage</th><th>Focus</th><th>Evidence of learning</th></tr>
  <tr><td>Year 1 foundations</td><td>Mathematics, physics, programming, basic electrical, circuit analysis and digital logic</td><td>Worked problem sets, C/Python exercises and first simulations</td></tr>
  <tr><td>Year 2 core</td><td>Devices, analog, signals, network theory, microprocessors and probability</td><td>Measured circuits, signal plots and microcontroller mini-project</td></tr>
  <tr><td>Year 3 systems</td><td>Communication, control, DSP, EM/RF, power electronics and architecture</td><td>Integrated system project with test results</td></tr>
  <tr><td>Year 4 specialization</td><td>VLSI, embedded/IoT, robotics, AI hardware, RF or power</td><td>Capstone, technical report, reproducible repository and demo</td></tr></table></div>
</section>

<section id="ai-data" data-v="ai-data">
  <span class="kicker">Interdisciplinary track</span><h2>AI, Machine Learning & Data Science for ECE</h2>
  <p class="lead">Connect electronics and computing: use data to understand physical systems, then deploy intelligent models close to the device.</p>
  <div class="module-grid">
    <article class="feature"><h3>1 · Programming foundations</h3><p>Python syntax, functions, data structures, files, debugging, Git, notebooks and command line. Keep learning C for embedded and systems work.</p></article>
    <article class="feature"><h3>2 · Mathematics for ML</h3><p>Linear algebra, vectors, matrices, derivatives, gradients, probability, distributions, expectation, variance and statistical inference.</p></article>
    <article class="feature"><h3>3 · Data analysis</h3><p>NumPy, Pandas, SQL, data cleaning, exploratory analysis, visualization, Excel and Power BI. Learn to explain the meaning and limitations of a chart.</p></article>
    <article class="feature"><h3>4 · Machine learning</h3><p>Regression, classification, clustering, feature engineering, train/validation/test splits, cross-validation, metrics, overfitting and model interpretation.</p></article>
    <article class="feature"><h3>5 · Deep learning</h3><p>Neural networks, backpropagation, optimizers, CNNs, sequence models, transformers, computer vision and natural-language processing.</p></article>
    <article class="feature"><h3>6 · ECE + AI applications</h3><p>Predictive maintenance, sensor anomaly detection, fault classification, smart energy forecasting, audio/signal classification, computer vision and robotics.</p></article>
    <article class="feature"><h3>7 · TinyML & Edge AI</h3><p>Quantization, pruning, latency, memory and energy constraints, model deployment on microcontrollers and edge devices, hardware/software co-design.</p></article>
    <article class="feature"><h3>8 · Responsible engineering</h3><p>Data privacy, bias, leakage, robustness, safety, reproducibility, dataset documentation and monitoring after deployment.</p></article>
  </div>
  <div class="callout" style="margin-top:12px"><b>Portfolio rule:</b> every ML project must state the problem, dataset source and license, baseline, split strategy, metrics, error analysis, limitations and reproducible instructions. A high accuracy number without this context is not convincing.</div>
</section>

<section id="virtual-labs" data-v="virtual-labs">
  <span class="kicker">Practice beyond reading</span><h2>Virtual engineering labs</h2>
  <p class="lead">Use simulations before hardware is available. These are external tools; check current access, device support and licensing on their official sites.</p>
  <div class="module-grid">
    <article class="feature"><h3>Circuit simulation</h3><p>Explore resistors, diodes, transistors, op-amps, filters and transient response.</p><a class="yt" href="https://falstad.com/circuit/" target="_blank" rel="noopener">Open Falstad</a></article>
    <article class="feature"><h3>Microcontroller & IoT</h3><p>Prototype Arduino/ESP-style circuits, sensors and embedded code in a browser.</p><a class="yt" href="https://wokwi.com/" target="_blank" rel="noopener">Open Wokwi</a></article>
    <article class="feature"><h3>Electronics design automation</h3><p>Create schematic and PCB layouts; learn footprints, routing, design rules and fabrication outputs.</p><a class="yt" href="https://www.kicad.org/" target="_blank" rel="noopener">Open KiCad</a></article>
    <article class="feature"><h3>Digital logic & HDL</h3><p>Write Verilog/SystemVerilog, simulate testbenches and inspect waveforms.</p><a class="yt" href="https://www.edaplayground.com/" target="_blank" rel="noopener">Open EDA Playground</a> <a class="yt" href="https://hdlbits.01xz.net/" target="_blank" rel="noopener">HDLBits</a></article>
    <article class="feature"><h3>Python data experiments</h3><p>Analyse sensor datasets, plot signals and test simple ML models.</p><a class="yt" href="https://colab.research.google.com/" target="_blank" rel="noopener">Google Colab</a></article>
    <article class="feature"><h3>Control & signal experiments</h3><p>Use Python libraries or MATLAB/Octave-compatible workflows to model filters, controllers and dynamic systems.</p><a class="yt" href="https://www.gnu.org/software/octave/" target="_blank" rel="noopener">GNU Octave</a></article>
  </div>
  <h3 style="margin-top:18px">Lab report template</h3>
  <div class="feature"><ol><li><b>Objective:</b> what are you trying to demonstrate?</li><li><b>Theory:</b> equations, assumptions and expected behaviour.</li><li><b>Setup:</b> tool version, circuit/parameters and input conditions.</li><li><b>Results:</b> plots, waveforms, measurements and units.</li><li><b>Analysis:</b> compare expected and observed results; explain differences.</li><li><b>Conclusion:</b> what did you learn and what would you test next?</li></ol></div>
</section>

<section id="project-studio" data-v="project-studio">
  <span class="kicker">Build proof of skill</span><h2>Project Studio</h2>
  <p class="lead">Choose projects that grow from small, testable builds into integrated engineering systems. Each project should have a public README, source files, diagrams, test evidence and a clear limitations section.</p>
  <div class="tw"><table><tr><th>Level</th><th>Project ideas</th><th>What to demonstrate</th></tr>
  <tr><td>Starter</td><td>Ohm's law calculator; resistor network solver; LED/diode simulation; C-based student record tool</td><td>Correct calculations, clean code, test cases and explanation</td></tr>
  <tr><td>Core ECE</td><td>Op-amp signal conditioner; digital stopwatch; temperature logger; audio filter</td><td>Circuit design, component choices, measured or simulated response</td></tr>
  <tr><td>Embedded/IoT</td><td>ESP32 sensor monitor; MQTT telemetry; smart energy meter prototype</td><td>Reliable acquisition, protocol, power use, error handling and security</td></tr>
  <tr><td>VLSI</td><td>ALU; UART; synchronous FIFO; RISC-V subset; RTL-to-layout flow</td><td>Specification, self-checking testbench, waveforms, timing and area results</td></tr>
  <tr><td>AI/ML</td><td>Sensor fault classifier; predictive maintenance; energy demand forecasting; TinyML keyword spotting</td><td>Baseline, data leakage prevention, suitable metrics, error analysis and deployment constraints</td></tr>
  <tr><td>Advanced</td><td>Edge-AI condition monitoring node combining sensors, embedded firmware and ML inference</td><td>End-to-end architecture, latency, power, reliability, reproducibility and demo</td></tr></table></div>
  <div class="module-grid" style="margin-top:12px">
    <div class="feature"><h3>Project quality checklist</h3><div class="checklist" id="project-checks">
      <label><input type="checkbox"> Problem statement and measurable success criteria</label>
      <label><input type="checkbox"> Prerequisites, block diagram and design decisions</label>
      <label><input type="checkbox"> Reproducible code, circuit files or simulation setup</label>
      <label><input type="checkbox"> Test plan, test cases and recorded results</label>
      <label><input type="checkbox"> Failure analysis, limitations and future work</label>
      <label><input type="checkbox"> README, photos/waveforms and short demo</label>
      <label><input type="checkbox"> GitHub repository and portfolio write-up</label>
    </div></div>
    <div class="feature"><h3>Project specification builder</h3><label for="proj-topic">Project idea</label><input id="proj-topic" class="tool-input" placeholder="e.g. ESP32 temperature monitor">
      <label for="proj-level">Current level</label><select id="proj-level" class="tool-input"><option>Beginner</option><option>Intermediate</option><option>Advanced</option></select>
      <button class="action" id="make-spec">Create project brief</button><div class="tool-output" id="spec-output" aria-live="polite">Your project brief will appear here.</div>
    </div>
  </div>
</section>

<section id="career-centre" data-v="career-centre">
  <span class="kicker">Turn learning into opportunities</span><h2>Internship, research & career centre</h2>
  <div class="module-grid">
    <article class="feature"><h3>Internship preparation</h3><ul><li>Build two focused projects rather than collecting certificates.</li><li>Maintain a one-page resume with evidence and measurable outcomes.</li><li>Practise fundamentals, debugging and explaining design choices.</li><li>Track applications, deadlines, eligibility and follow-ups.</li></ul><a class="yt" href="https://internship.aicte-india.org/" target="_blank" rel="noopener">AICTE Internship Portal</a> <a class="yt" href="https://internshala.com/" target="_blank" rel="noopener">Internshala</a></article>
    <article class="feature"><h3>Research readiness</h3><ul><li>Choose a narrow question and read survey papers first.</li><li>Keep a paper log: problem, method, dataset, results and limitations.</li><li>Reproduce a baseline before proposing improvements.</li><li>Write to faculty with a specific research fit and evidence of preparation.</li></ul><a class="yt" href="https://scholar.google.com/" target="_blank" rel="noopener">Google Scholar</a> <a class="yt" href="https://arxiv.org/" target="_blank" rel="noopener">arXiv</a></article>
    <article class="feature"><h3>Interview preparation</h3><ul><li>Explain fundamentals without memorised scripts.</li><li>Solve problems aloud and check units and assumptions.</li><li>Practise coding, circuit reasoning and project deep-dives.</li><li>Prepare concise stories about bugs, trade-offs and teamwork.</li></ul><a class="yt" href="https://www.geeksforgeeks.org/" target="_blank" rel="noopener">Practice fundamentals</a></article>
    <article class="feature"><h3>Exams & GATE</h3><ul><li>Map the official syllabus to your university courses.</li><li>Study concepts before timed problem sets.</li><li>Keep an error notebook and revisit mistakes with spaced repetition.</li><li>Use official notifications for dates, eligibility and exam rules.</li></ul><a class="yt" href="https://gate2026.iitr.ac.in/" target="_blank" rel="noopener">GATE official site (2026)</a> <a class="yt" href="https://gate2027.iitg.ac.in/" target="_blank" rel="noopener">Check GATE 2027 site</a></article>
  </div>
  <h3 style="margin-top:18px">Research paper reading template</h3>
  <div class="feature"><p><b>Question:</b> What problem does the paper solve?</p><p><b>Prior work:</b> What was already known, and what gap remains?</p><p><b>Method:</b> What is the core idea and what assumptions does it make?</p><p><b>Evidence:</b> What baselines, datasets, measurements and metrics are used?</p><p><b>Limitations:</b> What does the paper not prove?</p><p><b>Reproduction:</b> What would you need to reproduce one result?</p></div>
</section>

<section id="study-tools" data-v="study-tools">
  <span class="kicker">A practical daily learning loop</span><h2>Study planner & revision tools</h2>
  <p class="lead">A small consistent session is more useful than an ambitious plan that is hard to repeat. Choose one task, practise actively and record what remains confusing.</p>
  <div class="module-grid">
    <div class="feature"><h3>Today's study session</h3><label for="study-mins">Available minutes</label><select id="study-mins" class="tool-input"><option value="30">30 minutes</option><option value="45">45 minutes</option><option value="60" selected>60 minutes</option><option value="90">90 minutes</option></select><button class="action" id="build-session">Build my session</button> <button class="action secondary" id="complete-session">Mark session complete</button><div id="session-output" class="tool-output">A realistic session plan will appear here.</div></div>
    <div class="feature"><h3>Active-recall flashcards</h3><div class="flashcard" id="flashcard">What does KCL state?</div><p><button class="action secondary" id="flip-card">Reveal answer</button> <button class="action secondary" id="next-card">Next card</button></p><small id="flashcard-count">Card 1</small></div>
    <div class="feature"><h3>Explain a concept to your AI tutor</h3><p>Generate a prompt you can paste into an AI assistant. This page does not send your data to an AI service or contain a built-in AI model.</p><label for="tutor-topic">Topic or doubt</label><input id="tutor-topic" class="tool-input" placeholder="e.g. Thevenin theorem">
      <label for="tutor-level">My level</label><select id="tutor-level" class="tool-input"><option>Absolute beginner</option><option>First-year B.Tech ECE</option><option>Intermediate</option><option>Advanced</option></select>
      <button class="action" id="make-tutor">Generate tutor prompt</button><div id="tutor-output" class="tool-output">Your tutor prompt will appear here.</div><button class="action secondary" id="copy-tutor">Copy prompt</button>
    </div>
  </div>
  <div class="callout" style="margin-top:12px"><b>Revision method:</b> revisit a new concept after roughly 1 day, 3 days, 7 days and 14 days. Treat this as a starting schedule; adjust based on recall difficulty and exam requirements.</div>
</section>


<!-- Optional AI assistant section intentionally omitted. -->

<section id='community' data-v='community'>
<p class='kicker'>Learn together</p><h2>Community</h2>
<p class='lead'>A place for ECE learners to ask questions, discuss projects and share research ideas.</p>
<div class='callout' role='status'><b>Temporarily offline:</b> Community posting and shared discussions are disabled in this version because the previous hosted runtime is no longer connected. They can be restored later with a properly secured backend, accounts, permissions and moderation. Do not submit personal or private information here.</div>
</section>

<section id='profile' data-v='profile'>
<p class='kicker'>Show your work</p><h2>Profile and portfolio</h2>
<p class='lead'>This area is reserved for learner profiles, project portfolios and shared certificates.</p>
<div class='callout' role='status'><b>Temporarily offline:</b> Cloud profiles and portfolio sharing have been disabled because the previous hosted data service is no longer connected. Your local course progress and study records remain separate and are not changed by this update. A secure backend is needed before profile details or uploads can be stored online.</div>
</section>

<section id='dash' data-v='dash' class='dsh'>
<p class='kicker'>Overview</p><h2>Welcome back, <span id='d-nm'>learner</span></h2>
<p class='lead'>A free, interactive platform for electronics and communication engineering. Follow a path, log what you study, and track every course. Numbers below come only from what you do here.</p>
<div class='dst' id='d-st'></div>
<div class='dgrid'><div>
<div class='dhd'><h3>Learning paths</h3><a class='dl2' href='#learn'>View all</a></div><div class='dc3' id='d-cs'></div>
<div class='dcard'><h3>Learning progress</h3><small>Minutes studied in the last 7 days, from your logged sessions</small><div class='dch' id='d-ch'></div></div>
</div><aside>
<div class='dcard'><h3>Continue learning</h3><div id='d-ct'></div></div>
<div class='dcard'><h3>Suggested activities</h3><div id='d-sg'></div></div>
</aside></div>
<h3 style='margin-top:22px'>My course tracker</h3>
<p class='lead'>Select a course, set a status and target date, and update it as you go. Mark Completed only after you pass its hands-on check in the Learn tab.</p>
<div class='feature'><div class='pick'><label class='fld'>Course<select id='d-tc' class='tool-input'></select></label><label class='fld'>Status<select id='d-ts' class='tool-input'><option>Planned</option><option>In progress</option><option>Revising</option><option>Completed</option></select></label><label class='fld'>Target date<input id='d-td' type='date' class='tool-input'></label></div>
<p class='err' id='d-te' role='alert'></p><button class='action' id='d-ta'>Add to tracker</button>
<div class='tw' style='margin-top:12px'><table class='trk'><thead><tr><th>Course</th><th>Status</th><th>Target</th><th></th></tr></thead><tbody id='d-tb'></tbody></table></div><p id='d-tm' class='dark-note'></p></div>
<script>
(function(){
const $=s=>document.querySelector(s),ld=(k,d)=>{try{const v=JSON.parse(localStorage.getItem(k));return v==null?d:v}catch(e){return d}},sv=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const day=t=>new Date(t).toISOString().slice(0,10),SC={Planned:'#64748b','In progress':'#2f63ff',Revising:'#d97706',Completed:'#16a34a'};
const root=document.documentElement,th=ld('eh-theme','dark');root.dataset.theme=th;
const tb=$('#th');tb.textContent=th=='light'?'Dark mode':'Light mode';
tb.onclick=()=>{const n=root.dataset.theme=='light'?'dark':'light';root.dataset.theme=n;sv('eh-theme',n);tb.textContent=n=='light'?'Dark mode':'Light mode'};
const w=document.createElement('div');w.id='wmk';w.setAttribute('aria-hidden','true');
w.innerHTML='<b>@theadityakryadav</b>';
document.body.append(w);
function render(){const P=window.EHP||[],D=ld('eh-paths',{}),L=ld('eh-log',[]),T=ld('eh-track',[]);let cur=+ld('eh-cur',0)||0;if(cur>=P.length)cur=0;
const pr=ld('eh-profile',null);$('#d-nm').textContent=pr&&pr.n?pr.n.split(' ')[0]:'learner';
const ps=P.map((p,i)=>({t:p[4].length,d:p[4].filter((s,j)=>D[i+'-'+j]).length,h:p[4].reduce((a,s)=>a+s[2],0)*8}));
const d1=ps.reduce((a,x)=>a+x.d,0),t1=ps.reduce((a,x)=>a+x.t,0),mins=L.reduce((a,x)=>a+x.m,0),wl=L.filter(x=>x.ts>Date.now()-6048e5);
const ds=new Set(L.map(x=>x.d));let n=0,c=new Date();if(!ds.has(day(c)))c.setDate(c.getDate()-1);while(ds.has(day(c))){n++;c.setDate(c.getDate()-1)}
$('#d-st').innerHTML=[['Steps passed',d1,'of '+t1+' across all paths'],['Study sessions',L.length,wl.length+' this week'],['Learning time',(mins/60).toFixed(1)+' h',wl.reduce((a,x)=>a+x.m,0)+' min this week'],['Streak',n+(n==1?' day':' days'),'from logged sessions']].map(x=>`<div class='dsc'><small>${x[0]}</small><b>${x[1]}</b><em>${x[2]}</em></div>`).join('');
$('#d-cs').innerHTML=P.map((p,i)=>{const q=ps[i],pc=Math.round(q.d/q.t*100);return `<div class='dcc' style='--pc:${p[2]}'><div class='dart'>${p[0]}</div><div class='bd'><small>${q.t} steps · about ${q.h} h</small><h4>${esc(p[1])}</h4><small>${esc(p[3])}</small><div class='dbar' role='progressbar' aria-valuenow='${pc}' aria-valuemin='0' aria-valuemax='100'><i style='width:${pc}%'></i></div><small>${pc}% complete</small><button class='dbtn' data-i='${i}' style='margin-top:8px'>${q.d?'Continue learning':'Start path'}</button></div></div>`}).join('');
const bars=[];for(let k=6;k>=0;k--){const dt=new Date();dt.setDate(dt.getDate()-k);const m=L.filter(x=>x.d==day(dt)).reduce((a,x)=>a+x.m,0);bars.push([dt.toLocaleDateString(undefined,{weekday:'short'}),m])}
const mx=Math.max(30,...bars.map(b=>b[1]));$('#d-ch').innerHTML=bars.map(b=>`<div><span>${b[1]||''}</span><i style='height:${b[1]/mx*100}%'></i><span>${b[0]}</span></div>`).join('');
const p=P[cur];if(p){const j=p[4].findIndex((s,k)=>!D[cur+'-'+k]);$('#d-ct').innerHTML=j<0?`<p><b>${esc(p[1])}</b> is complete. Pick another path.</p>`:`<p><b>${esc(p[4][j][0])}</b><br><small>${esc(p[1])} · step ${j+1} of ${p[4].length}</small></p><button class='dbtn' data-i='${cur}'>Continue</button>`;
$('#d-sg').innerHTML=p[4].filter((s,k)=>!D[cur+'-'+k]).slice(0,3).map(s=>`<div class='dsg'><b>${esc(s[0])}</b><br><small>${esc(s[6])}</small></div>`).join('')||'<small>Nothing pending in this path.</small>'}
$('#d-tb').innerHTML=T.map((x,i)=>`<tr><td>${esc(x.t)}<br><small>${esc(x.p)}</small></td><td><span class='st' style='background:${SC[x.s]}'>${x.s}</span><select data-i='${i}' class='tool-input' style='margin:6px 0 0' aria-label='Status of ${esc(x.t)}'>${Object.keys(SC).map(s=>`<option ${s==x.s?'selected':''}>${s}</option>`).join('')}</select></td><td>${x.dt||'-'}</td><td><button class='action secondary' data-r='${i}'>Remove</button></td></tr>`).join('')||'<tr><td colspan=4><small>No courses tracked yet.</small></td></tr>';
$('#d-tm').textContent=T.length?Object.keys(SC).map(s=>s+': '+T.filter(x=>x.s==s).length).join(' · '):''}
function init(){const P=window.EHP||[];$('#d-tc').innerHTML="<option value=''>Select a course</option>"+P.map((p,i)=>`<optgroup label='${esc(p[1])}'>${p[4].map(s=>`<option value='${i}|${esc(s[0])}'>${esc(s[0])}</option>`).join('')}</optgroup>`).join('');
const V=ld('eh-profile',null);if(V&&V.c&&!ld('eh-country',null))sv('eh-country',V.c);
document.addEventListener('click',e=>{const b=e.target.closest('.dbtn');if(b){sv('eh-cur',+b.dataset.i);location.hash='learn';return}
const r=e.target.closest('[data-r]');if(r){const T=ld('eh-track',[]);T.splice(+r.dataset.r,1);sv('eh-track',T);render()}});
document.addEventListener('change',e=>{const s=e.target.closest('#d-tb select');if(s){const T=ld('eh-track',[]);if(T[+s.dataset.i]){T[+s.dataset.i].s=s.value;sv('eh-track',T);render()}}});
$('#d-ta').onclick=()=>{const v=$('#d-tc').value,e=$('#d-te'),dt=$('#d-td').value,T=ld('eh-track',[]);if(!v)return e.textContent='Select a course first.';
const [pi,t]=v.split('|');if(T.some(x=>x.t==t))return e.textContent='That course is already in your tracker.';
if(dt&&dt<day(Date.now())&&$('#d-ts').value!='Completed')return e.textContent='Choose a target date from today onward.';
e.textContent='';T.push({t,p:window.EHP[+pi][1],s:$('#d-ts').value,dt});sv('eh-track',T);render()};
render()}
addEventListener('load',init);addEventListener('hashchange',()=>{if(window.EHP&&$('#d-st'))render()});
})();
</script>
</section>

<section id="paths" class="pw" data-v="learn">
<p class="kicker">Choose your way</p><h2>Learning paths</h2>
<p class="lead">Pick a career direction and follow it step by step. Every step has a free resource, a video search and a hands-on check. Tick a step only after you pass its check.</p>
<div class="chips"><a href="https://nptel.ac.in" target="_blank" rel="noopener noreferrer">NPTEL</a><a href="https://swayam.gov.in" target="_blank" rel="noopener noreferrer">SWAYAM</a><a href="https://ocw.mit.edu" target="_blank" rel="noopener noreferrer">MIT OCW</a><a href="https://www.khanacademy.org" target="_blank" rel="noopener noreferrer">Khan Academy</a><a href="https://www.kaggle.com/learn" target="_blank" rel="noopener noreferrer">Kaggle Learn</a><a href="https://www.allaboutcircuits.com/textbook/" target="_blank" rel="noopener noreferrer">All About Circuits</a></div>
<div class="ptabs" id="lpt" role="tablist" aria-label="Learning paths"></div><div id="lpb" aria-live="polite"></div>
<p class="dark-note">Resources are free to read or audit at the time of writing; some sites may ask for sign-up. Week counts assume about 8 hours a week and are estimates, not guarantees.</p>
<script>
(function(){
const P=[
["🧠","ECE Foundations","#2f63ff","University and GATE core: circuits to control.",[
["Circuits and network theory","B",6,"All About Circuits textbook","https://www.allaboutcircuits.com/textbook/","network theory KVL KCL mesh nodal lecture","Solve a 3-loop network by mesh analysis and match it in the Falstad simulator."],
["Digital electronics","B",5,"Nand2Tetris","https://www.nand2tetris.org","digital electronics logic gates K-map lecture","Build a 4-bit adder from gates and verify all 256 input cases."],
["Devices and analog circuits","I",6,"Electronics Tutorials","https://www.electronics-tutorials.ws","BJT MOSFET biasing amplifier lecture","Compute a BJT bias point by hand and match it in simulation."],
["Signals and systems","I",6,"MIT OpenCourseWare","https://ocw.mit.edu","signals and systems convolution Fourier lecture","Compute a convolution by hand, then confirm with Python."],
["Digital signal processing","A",5,"The Scientist and Engineer's Guide to DSP","https://www.dspguide.com","DSP FIR filter design tutorial","Design an FIR low-pass filter and show its frequency response."],
["Control systems","A",6,"Control Tutorials (Univ. of Michigan)","https://ctms.engin.umich.edu","control systems PID root locus tutorial","Tune a PID controller and plot the step response with overshoot and settling time."]]],
["🔬","VLSI Engineer","#d63384","From logic gates to RTL, verification and open-source chip flow.",[
["Verilog basics","B",4,"HDLBits","https://hdlbits.01xz.net","Verilog tutorial for beginners","Finish the HDLBits combinational and sequential sets with no hints."],
["Simulation and testbenches","B",3,"EDA Playground","https://www.edaplayground.com","Verilog testbench waveform tutorial","Write a self-checking testbench for a counter."],
["CMOS and timing","I",6,"NPTEL","https://nptel.ac.in","CMOS inverter VLSI design lecture","Explain setup and hold time and compute a slack by hand."],
["SystemVerilog and verification","I",6,"ChipVerify","https://www.chipverify.com","SystemVerilog UVM tutorial","Build a constrained-random testbench for a FIFO."],
["RTL to layout with open tools","A",8,"Zero to ASIC Course","https://zerotoasiccourse.com","open source ASIC design flow tutorial","Take a small design through synthesis and report area and timing."],
["RISC-V processor","A",8,"RISC-V International","https://riscv.org","RISC-V CPU design Verilog tutorial","Run a short assembly program on your own simple core in simulation."]]],
["🔌","Embedded Engineer","#0b8fb0","Firmware, microcontrollers, protocols and RTOS.",[
["C programming","B",4,"Learn-C.org","https://www.learn-c.org","C programming pointers tutorial","Write a program using pointers and structs that you can explain line by line."],
["Arduino and first circuits","B",3,"Arduino documentation","https://docs.arduino.cc","Arduino beginner project tutorial","Read a sensor and show the value on serial output."],
["ARM Cortex-M and STM32","I",6,"Arm Developer","https://developer.arm.com","STM32 embedded C GPIO timer interrupt tutorial","Blink an LED from a hardware timer interrupt, not a delay loop."],
["UART, SPI, I2C on ESP32","I",5,"Espressif docs","https://docs.espressif.com","ESP32 I2C SPI UART tutorial","Read an I2C sensor and verify the bytes on a logic analyser or in a simulator."],
["FreeRTOS","A",5,"FreeRTOS","https://www.freertos.org","FreeRTOS tasks queues tutorial","Run two tasks that share data through a queue without race conditions."],
["Embedded Linux","A",6,"Bootlin training materials","https://bootlin.com/training/","embedded Linux Yocto beginner tutorial","Boot a minimal Linux image on QEMU or a board."]]],
["🤖","AI and Edge AI","#7c4dff","Python, maths, ML and models that run on small devices.",[
["Python","B",4,"Python official tutorial","https://docs.python.org/3/tutorial/","Python for beginners full course","Write a script that reads a CSV and plots one column."],
["Maths for ML","B",4,"3Blue1Brown","https://www.3blue1brown.com","essence of linear algebra","Multiply two matrices by hand and explain what the result does geometrically."],
["Data analysis","I",4,"Kaggle Learn","https://www.kaggle.com/learn","pandas data analysis tutorial","Clean a messy dataset and report three findings."],
["Machine learning","I",6,"Kaggle Learn: ML","https://www.kaggle.com/learn","machine learning scikit-learn tutorial","Train a classifier and explain its train versus test accuracy."],
["Deep learning","A",8,"fast.ai","https://course.fast.ai","deep learning neural network tutorial","Train a small image model and show its confusion matrix."],
["TinyML on microcontrollers","A",6,"Edge Impulse docs","https://docs.edgeimpulse.com","TinyML microcontroller tutorial","Deploy a small sensor model and report its memory use and latency."]]],
["📡","IoT and Robotics","#16a34a","Sensors, wireless links and autonomous systems.",[
["Sensors and ESP32","B",4,"Espressif docs","https://docs.espressif.com","ESP32 sensor project tutorial","Log temperature readings every minute for a day."],
["Prototype in a simulator","B",2,"Wokwi","https://wokwi.com","Wokwi ESP32 simulator tutorial","Share a working simulated circuit and its code."],
["MQTT messaging","I",3,"MQTT.org","https://mqtt.org","MQTT broker publish subscribe tutorial","Send sensor data to a broker and read it from a second client."],
["LoRa long-range links","I",4,"LoRa Alliance","https://lora-alliance.org","LoRa LoRaWAN tutorial","Explain range versus data rate and spreading factor trade-offs."],
["Robotics with ROS 2","A",8,"ROS 2 documentation","https://docs.ros.org","ROS 2 beginner tutorial","Make two nodes talk over a topic and drive a simulated robot."]]],
["🧩","PCB and Hardware","#ea580c","Schematic to manufactured board.",[
["Schematic capture in KiCad","B",3,"KiCad documentation","https://docs.kicad.org","KiCad schematic beginner tutorial","Draw a complete schematic and pass the electrical rules check."],
["PCB layout","I",4,"KiCad documentation","https://docs.kicad.org","KiCad PCB layout tutorial","Route a two-layer board with no design-rule errors."],
["Soldering and assembly","B",2,"SparkFun Learn","https://learn.sparkfun.com","soldering through hole SMD tutorial","Solder a kit and test it with a multimeter."],
["Power and signal integrity","A",5,"Texas Instruments","https://www.ti.com","PCB signal integrity decoupling grounding tutorial","Explain where you placed decoupling capacitors and why."],
["Enclosures and CAD","I",3,"FreeCAD","https://www.freecad.org","FreeCAD enclosure design tutorial","Design a case that fits your PCB with mounting holes."]]]
];
window.EHP=P;const LV={B:["Beginner","#16a34a"],I:["Intermediate","#d97706"],A:["Advanced","#dc2626"]};
const KP="eh-paths",ld=()=>{try{return JSON.parse(localStorage.getItem(KP))||{}}catch(e){return{}}},sv=v=>{try{localStorage.setItem(KP,JSON.stringify(v))}catch(e){}};
let cur=+(localStorage.getItem('eh-cur')||0)||0;const pt=document.getElementById("lpt"),pb=document.getElementById("lpb");
const Y=q=>"https://www.youtube.com/results?search_query="+encodeURIComponent(q);
function draw(){const D=ld(),p=P[cur],done=p[4].filter((s,i)=>D[cur+"-"+i]).length,tot=p[4].length,wk=p[4].reduce((a,s)=>a+s[2],0);
pt.innerHTML=P.map((x,i)=>`<button role="tab" aria-selected="${i==cur}" style="--pc:${x[2]}" data-i="${i}">${x[0]} ${x[1]}</button>`).join("");
pb.innerHTML=`<div style="--pc:${p[2]}"><div class="phead"><h3>${p[0]} ${p[1]}</h3><p>${p[3]} About ${wk} weeks in total.</p><div class="b2" role="progressbar" aria-valuemin="0" aria-valuemax="${tot}" aria-valuenow="${done}"><i style="width:${done/tot*100}%"></i></div><small style="color:#fff">${done} of ${tot} steps passed</small></div>`+
p[4].map((s,i)=>`<div class="stp ${D[cur+"-"+i]?"ok":""}" data-n="${i+1}"><h4>${s[0]}<span class="lvl" style="background:${LV[s[1]][1]}">${LV[s[1]][0]}</span> <small>· ~${s[2]} wk</small></h4><div class="row"><a class="res" href="${s[4]}" target="_blank" rel="noopener noreferrer">📖 ${s[3]}</a><a class="vid" href="${Y(s[5])}" target="_blank" rel="noopener noreferrer">▶ Watch videos</a></div><label><input type="checkbox" data-k="${cur}-${i}" ${D[cur+"-"+i]?"checked":""}><span><b>Check:</b> ${s[6]}</span></label></div>`).join("")+"</div>"}
pt.onclick=e=>{const b=e.target.closest("button");if(b){cur=+b.dataset.i;try{localStorage.setItem('eh-cur',cur)}catch(x){}draw()}};addEventListener('hashchange',()=>{cur=+(localStorage.getItem('eh-cur')||0)||0;draw()});
pb.onchange=e=>{const k=e.target.dataset.k;if(k){const D=ld();D[k]=e.target.checked;sv(D);draw()}};
draw()})();
</script>
</section>

<section id="launchpad" class="lp" data-v="learn">
<div class="mot" role="note"><svg viewBox="0 0 96 96" aria-hidden="true"><rect x="14" y="14" width="68" height="68" rx="10" fill="#fff" opacity=".18"/><rect x="30" y="30" width="36" height="36" rx="5" fill="#fff"/><g stroke="#fff" stroke-width="4" stroke-linecap="round"><path d="M38 8v14M58 8v14M38 74v14M58 74v14M8 38h14M8 58h14M74 38h14M74 58h14"/></g><path d="M40 52l6 6 11-14" stroke="#5b4bff" stroke-width="5" fill="none" stroke-linecap="round" stroke-linejoin="round"/></svg>
<div><q id="mq"></q><small id="mn">Every expert was once a beginner. Your next 30 minutes count.</small></div></div>

<h2 style="margin-top:28px">My dashboard</h2>
<p class="lead">Streaks count only sessions you log with what you actually studied. Saved in this browser.</p>
<div class="stat"><div><b id="s1">0</b>day streak</div><div><b id="s2">0</b>sessions</div><div><b id="s3">0</b>min this week</div><div><b id="s4">0%</b>today's target</div></div>
<div class="feature"><label class="fld" for="ls">Subject
<select id="ls" class="tool-input"><option>Digital Electronics</option><option>Analog Electronics</option><option>Signals and Systems</option><option>Network Theory</option><option>VLSI / Verilog</option><option>Embedded C</option><option>Communication Systems</option><option>Control Systems</option><option>Maths / Physics</option><option>Other</option></select></label>
<label class="fld" for="lm">Minutes studied<input id="lm" class="tool-input" type="number" min="5" max="600" value="30" inputmode="numeric"></label>
<label class="fld" for="lt">What did you learn? (min. 10 characters)<input id="lt" class="tool-input" maxlength="140" placeholder="e.g. Karnaugh maps for 4 variables"></label>
<label class="fld" for="dg">Daily target (minutes)<input id="dg" class="tool-input" type="number" min="10" max="600" value="60" inputmode="numeric"></label>
<p class="err" id="le" role="alert"></p><button class="action" id="lb">Log study session</button> <button class="action secondary" id="lx">Clear log</button>
<h4>Recent sessions &amp; weak-topic hint</h4><div id="lh" class="tool-output">No sessions yet.</div></div>

<h2 style="margin-top:32px">Your country</h2>
<p class="lead">Pick a country to see its official education and semiconductor/skills programmes.</p>
<div class="pick"><label for="cs" class="fld">Country<select id="cs" class="tool-input"></select></label></div>
<div id="gv" class="module-grid"></div>
<p class="dark-note">Links go to official government or programme sites. Eligibility, dates and funding change often: always confirm on the official page. A live news feed needs a backend; the "Latest" links open each official newsroom.</p>

<h2 style="margin-top:32px">Free study links and videos</h2>
<p class="lead">Video buttons open a YouTube search for the topic (not hand-picked video IDs, so they never go dead).</p>
<div id="sl" class="module-grid"></div>

<h2 id="register" style="margin-top:32px">Register</h2>
<p class="lead">Create a learner profile. Saved on this device only; it is not a secure server account.</p>
<form id="rf" class="feature" novalidate style="max-width:520px">
<label class="fld" for="rn">Full name<input id="rn" class="tool-input" autocomplete="name" required></label>
<label class="fld" for="re">Email<input id="re" class="tool-input" type="email" autocomplete="email" required></label>
<label class="fld" for="ry">Year / level<select id="ry" class="tool-input"><option>1st year</option><option>2nd year</option><option>3rd year</option><option>Final year</option><option>Diploma</option><option>Self-learner</option><option>Professional</option></select></label>
<label class="fld" for="rc">Country<select id="rc" class="tool-input"></select></label>
<label class="fld" for="rp">Password (8+ characters)<input id="rp" class="tool-input" type="password" autocomplete="new-password" minlength="8"></label>
<label style="display:flex;gap:8px;margin:8px 0"><input id="rk" type="checkbox"> I understand this stores data only in my browser and I won't reuse a real password.</label>
<p class="err" id="rr" role="alert"></p><button class="action" type="submit">Create profile</button></form>
<p id="rw2" class="callout" style="max-width:520px" hidden></p>
<script>
(function(){
const pl=q=>"https://www.youtube.com/results?search_query="+encodeURIComponent(q)+"&sp=EgIQAw%3D%3D";
const E=[
["Khan Academy","https://www.khanacademy.org/math","engineering mathematics full course","Practise on Khan Academy, then follow an NPTEL maths course."],
["All About Circuits textbook","https://www.allaboutcircuits.com/textbook/","basic electrical engineering full course","Read Volume I (DC) and II (AC), watch a playlist, then redo every example."],
["Electronics Tutorials","https://www.electronics-tutorials.ws","electronic devices and circuits lecture series","Read the diode and transistor chapters, then verify bias points in a simulator."],
["Nand2Tetris","https://www.nand2tetris.org","digital electronics full course","Learn gates and K-maps from a playlist, then build the Nand2Tetris chips."],
["MIT OpenCourseWare","https://ocw.mit.edu","signals and systems full course","Watch one lecture, solve its problem set by hand, then plot it in Python."],
["NPTEL","https://nptel.ac.in","network theory lecture series","Follow the NPTEL lecture order and derive each transfer function yourself."],
["NPTEL","https://nptel.ac.in","analog and digital communication lecture series","Watch modulation lectures, then simulate AM, FM and BER in Python."],
["MIT OpenCourseWare","https://ocw.mit.edu","electromagnetic theory lecture series","Start with vector calculus, then transmission lines and the Smith chart."],
["Control Tutorials (Univ. of Michigan)","https://ctms.engin.umich.edu","control systems engineering lecture series","Work the tutorials, then tune a PID in simulation."],
["NPTEL","https://nptel.ac.in","microprocessors and computer architecture lecture series","Learn one instruction set well, then write small assembly programs."],
["DSP Guide (free book)","https://www.dspguide.com","digital signal processing and embedded tutorial","Read the filter chapters, then implement an FIR filter on a microcontroller."],
["NPTEL","https://nptel.ac.in","power electronics lecture series","Watch converter lectures, then model a buck converter and check ripple."]];
const A=[
["Python official tutorial","https://docs.python.org/3/tutorial/","python programming full course","Type every example yourself, then build a small CSV-to-plot script."],
["3Blue1Brown","https://www.3blue1brown.com","essence of linear algebra","Watch the series, then do matrix exercises by hand."],
["Kaggle Learn","https://www.kaggle.com/learn","pandas numpy data analysis course","Finish Pandas and Data Visualization, then analyse one real dataset."],
["scikit-learn user guide","https://scikit-learn.org/stable/user_guide.html","machine learning full course scikit-learn","Follow a playlist, then reproduce each model in scikit-learn."],
["fast.ai","https://course.fast.ai","deep learning neural networks course","Watch a lesson, run its notebook, then change the data and compare."],
["Kaggle public datasets","https://www.kaggle.com/datasets","sensor anomaly detection predictive maintenance machine learning","Pick a sensor dataset, check its license, and build a baseline first."],
["Edge Impulse docs","https://docs.edgeimpulse.com","TinyML microcontroller course","Train a small model, deploy it, and measure memory and latency."],
["Google ML Crash Course","https://developers.google.com/machine-learning/crash-course","responsible AI bias fairness machine learning","Read the fairness material, then write a limitations section for a past project."]];
function add(id,L,name,more){const sec=document.getElementById(id);if(!sec)return;
sec.querySelectorAll(".module-grid .feature").forEach((el,i)=>{const d=L[i];if(!d)return;
const w=document.createElement("div");w.className="fw";
w.innerHTML=`<a class="fa" href="${d[1]}" target="_blank" rel="noopener noreferrer">\ud83d\udcd6 ${d[0]}</a><a class="fb" href="${pl(d[2])}" target="_blank" rel="noopener noreferrer">\u25b6 Playlists</a><small><b>Free way:</b> ${d[3]}</small>`;el.append(w)});
const b=document.createElement("div");b.className="fban";
b.innerHTML=`<b>Free ways to learn ${name}</b><br><a href="https://nptel.ac.in" target="_blank" rel="noopener noreferrer">NPTEL</a><a href="https://swayam.gov.in" target="_blank" rel="noopener noreferrer">SWAYAM</a><a href="https://ocw.mit.edu" target="_blank" rel="noopener noreferrer">MIT OCW</a>${more}<a href="#learn">Step-by-step paths \u2192 Learn tab</a><br><small>Playlist buttons open a YouTube search filtered to playlists, so you choose the one that suits you.</small>`;
const lead=sec.querySelector(".lead");(lead||sec.querySelector("h2")).insertAdjacentElement("afterend",b)}
add("ece-academy",E,"ECE","<a href=\"https://www.khanacademy.org\" target=\"_blank\" rel=\"noopener noreferrer\">Khan Academy</a>");
add("ai-data",A,"AI and ML","<a href=\"https://www.kaggle.com/learn\" target=\"_blank\" rel=\"noopener noreferrer\">Kaggle Learn</a><a href=\"https://course.fast.ai\" target=\"_blank\" rel=\"noopener noreferrer\">fast.ai</a>");
})();
</script>
</section>
<footer>Study materials by @theadityakryadav. Keep every project on GitHub with a README, waveforms and results.</footer>
</main>
<div class='bnav' role='navigation' aria-label='Quick navigation'><a href='#dash'><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><rect x='3' y='3' width='7' height='9' rx='1.5'/><rect x='14' y='3' width='7' height='5' rx='1.5'/><rect x='14' y='12' width='7' height='9' rx='1.5'/><rect x='3' y='16' width='7' height='5' rx='1.5'/></svg>Dashboard</a><a href='#learn'><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M2 9l10-5 10 5-10 5z'/><path d='M6 11v5c0 1.5 3 3 6 3s6-1.5 6-3v-5'/></svg>Learn</a><a href='#community'><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><path d='M21 12a8 8 0 0 1-11.6 7.1L4 20l1-4.6A8 8 0 1 1 21 12z'/></svg>Community</a><a href='#profile'><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' aria-hidden='true'><circle cx='12' cy='8' r='4'/><path d='M4 21a8 8 0 0 1 16 0'/></svg>Profile</a></div>


<dialog id="cd" style="width:min(660px,94vw)"><h3>Your certificate</h3><input class="t" id="cn" placeholder="Name on the certificate"><div id="cv"></div><p id="cm" role="status" style="margin:4px 0;color:var(--r)"></p><button class="yt" id="cdl" style="--c:var(--ac)">Download</button> <button class="yt" id="cc2" style="--c:var(--mu)">Close</button><p><small>A self-study completion certificate. It is not an accredited qualification and cannot be verified by a third party.</small></p></dialog>
<dialog id="dl"><div class="tabs"><button class="yt" id="tl" style="--c:var(--ac)">Log in</button><button class="yt" id="ts" style="--c:var(--mu)">Sign up</button></div>
<h3 id="dt">Log in</h3>
<input class="t" id="un" placeholder="Username" autocomplete="username">
<input class="t" id="pw" type="password" placeholder="Password (6+ characters)" autocomplete="current-password">
<p id="dm" role="status" style="margin:4px 0;color:var(--r)"></p>
<button class="yt" id="go" style="--c:var(--ac)">Log in</button> <button class="yt" id="cl" style="--c:var(--mu)">Close</button>
<p><small>Accounts live only in this browser and save your roadmap progress on this device. They are not secure server accounts, so never reuse a real password.</small></p></dialog>
<script>
const $=s=>document.querySelector(s);
let p="";for(let i=0;i<8;i++){const o=40+i*30;p+=`<rect x="${o}" y="6" width="10" height="22"/><rect x="${o}" y="272" width="10" height="22"/><rect x="6" y="${o}" width="22" height="10"/><rect x="272" y="${o}" width="22" height="10"/>`}
const bl=[["RTL","r",48,48],["DV","b",156,48],["PD","v",48,156],["DFT","g",156,156]];
$("#die").innerHTML=`<svg viewBox="0 0 300 300" role="img" aria-label="Chip die with RTL, DV, PD and DFT blocks"><g fill="var(--mu)" opacity=".55">${p}</g><rect x="28" y="28" width="244" height="244" rx="14" fill="var(--sf)" stroke="var(--ac)" stroke-width="2"/><path d="M144 96H156M96 144V156M204 144V156M144 204H156" stroke="var(--ac)" stroke-width="3"/>${bl.map(b=>`<rect x="${b[2]}" y="${b[3]}" width="96" height="96" rx="10" fill="var(--${b[1]})"/><text x="${b[2]+48}" y="${b[3]+54}" text-anchor="middle" font-size="18" font-weight="700" fill="var(--bg)">${b[0]}</text>`).join("")}</svg>`;
const F=[
["Spec","g","Architects define what the chip must do: features, speed, power and area targets.","Architect","Documents, block diagrams"],
["RTL design","r","Describe the hardware in Verilog or SystemVerilog: registers, FSMs and datapaths.","RTL design engineer","Icarus Verilog, Verilator, GTKWave"],
["Verification","b","Prove the RTL matches the spec using testbenches, assertions, coverage and UVM. Often more than half of project effort.","Design verification engineer","Verilator, cocotb; UVM on commercial simulators"],
["Synthesis","v","Turn RTL into a gate-level netlist built from a standard-cell library, trading off area, speed and power.","Synthesis and physical design","Yosys; Synopsys Design Compiler, Cadence Genus"],
["Place and route","v","Floorplan, place cells, build the clock tree and route wires. Timing and congestion decide whether it closes.","Physical design engineer","OpenROAD; Cadence Innovus, Synopsys ICC2"],
["Signoff","v","Final checks: static timing, power, DRC (design rules) and LVS (layout matches netlist).","Physical design engineer","OpenSTA, Magic, Netgen; PrimeTime, Calibre"],
["Tape-out","g","The final layout file (GDSII) goes to the foundry. Fabrication, bring-up and testing follow.","Whole team","GDSII, foundry PDK"]];
const fl=$("#flow-tabs"),fp=$("#fp");
function show(i){[...fl.children].forEach((b,j)=>b.setAttribute("aria-selected",j==i));const f=F[i];fp.style.setProperty("--c","var(--"+f[1]+")");fp.innerHTML="<h3>"+f[0]+"</h3><p>"+f[2]+"</p><p><b>Who:</b> "+f[3]+"<br><b>Tools:</b> "+f[4]+"</p>"}
F.forEach((f,i)=>{const b=document.createElement("button");b.textContent=f[0];b.setAttribute("role","tab");b.style.setProperty("--c","var(--"+f[1]+")");b.onclick=()=>show(i);fl.append(b)});
show(1);
const pts=[.6,.7,.8,.9,1,1.1,1.2].map((v,i)=>[40+i*50,150-v*v*90]);
const PW=`<div class="fig"><svg viewBox="0 0 360 180" role="img" aria-label="Dynamic power rising with supply voltage"><path d="M40 10V150H350" stroke="var(--mu)" fill="none"/><polyline fill="none" stroke="var(--r)" stroke-width="3" points="${pts.join(" ")}"/>${pts.map(q=>`<circle cx="${q[0]}" cy="${q[1]}" r="4" fill="var(--r)"/>`).join("")}<g fill="var(--mu)" font-size="11"><text x="40" y="170">0.6 V</text><text x="300" y="170">1.2 V</text><text x="46" y="22">Power</text></g></svg><small>Dynamic power grows with the square of supply voltage (relative units).</small></div>`;
const TM=`<div class="fig"><svg viewBox="0 0 360 150" role="img" aria-label="Setup and hold window around a clock edge"><g fill="none" stroke-width="2"><path d="M10 40H50V15H110V40H170V15H230V40H290V15H350" stroke="var(--ac)"/><path d="M10 120H115L128 100H205L218 120H350" stroke="var(--tx)"/></g><rect x="128" y="10" width="42" height="120" fill="var(--b)" opacity=".25"/><rect x="170" y="10" width="35" height="120" fill="var(--r)" opacity=".25"/><path d="M170 8V135" stroke="var(--tx)" stroke-dasharray="4"/><g font-size="11" fill="var(--tx)"><text x="12" y="30">clk</text><text x="12" y="112">data</text><text x="130" y="145">setup</text><text x="175" y="145">hold</text></g></svg><small>Data must be stable in the shaded window around the capturing clock edge.</small></div>`;
const V=`<pre>module dff (input logic clk, rst_n, d, output logic q);
  always_ff @(posedge clk or negedge rst_n)
    if (!rst_n) q &lt;= 1'b0;
    else        q &lt;= d;
endmodule</pre>`;
const SV=`<pre>assert property (@(posedge clk) req |-> ##[1:4] gnt);</pre>`;
const T=[
["Digital logic","g","Every chip is built from two kinds of logic. Combinational logic computes outputs from current inputs only; sequential logic adds memory, so outputs depend on history. Master this split and every later topic gets easier.",
["Two’s complement: negate by inverting the bits and adding 1. An n-bit signed range is −2^(n−1) to 2^(n−1)−1.","K-maps group adjacent 1s in powers of two to remove variables. Learn them once, then let tools do it.","A latch is level-sensitive, a flip-flop is edge-triggered. Most synchronous design uses flip-flops.","FSM design: draw the state diagram, choose Moore or Mealy, encode the states, then write code."],
["Build a 4-bit adder from full adders on paper, then in Verilog.","Design a 1011 sequence detector as a Moore FSM."],
[["Neso Academy digital electronics","Neso Academy digital electronics"],["NPTEL digital circuits","NPTEL digital circuits lecture"]],""],
["CMOS and transistors","g","A CMOS gate pairs a PMOS pull-up network with an NMOS pull-down network. Only one conducts at a time, so power is spent mainly when signals switch.",
["Dynamic power P = α·C·V²·f. Halving voltage cuts switching power to a quarter, which is why supply voltages keep falling.","Leakage and short-circuit current add to power in modern nodes.","Gate delay grows with load capacitance; sizing transistors trades speed against area.","FinFETs wrap the gate around the channel for better control than planar transistors."],
["Draw transistor-level 2-input NAND and NOR gates.","Simulate an inverter transfer curve with ngspice."],
[["CMOS inverter explained","CMOS inverter voltage transfer characteristic"],["NPTEL VLSI design","NPTEL VLSI design lecture"]],PW],
["Verilog and SystemVerilog","r","Verilog describes hardware, not a program: every always block and assign runs concurrently. Write code you can picture as registers and gates.",
["Use always_ff with non-blocking (&lt;=) for registers and always_comb with blocking (=) for logic.","Give outputs a default value at the top of combinational blocks to avoid inferred latches.","Parameters and generate make blocks reusable for width and depth.","Testbenches are not synthesizable: use initial, delays, $display and $finish freely there."],
["Solve the first 50 HDLBits problems.","Write an 8-bit counter with enable and synchronous reset, plus a testbench."],
[["Verilog for beginners","Verilog tutorial for beginners RTL design"],["HDLBits walkthroughs","HDLBits Verilog solutions walkthrough"]],V],
["Timing and clock domains","v","Timing decides how fast a chip can run. A flip-flop needs its input stable just before the clock edge (setup) and just after it (hold).",
["Setup slack = clock period − (clk-to-Q + logic delay + setup time). Negative slack means the path is too slow.","Hold slack = clk-to-Q + minimum logic delay − hold time. Fix hold by adding delay buffers.","Metastability cannot be removed, only made rare: a two-flop synchronizer gives it time to settle.","Multi-bit buses crossing clock domains need an async FIFO or handshake, not plain synchronizers.","SDC constraints tell the tools your clocks, input delays and output delays."],
["Find fmax for a path with 0.4 ns clk-to-Q, 1.8 ns logic and 0.1 ns setup.","Write a two-flop synchronizer and explain why it fails for a bus."],
[["Static timing analysis","static timing analysis setup hold explained"],["Clock domain crossing","clock domain crossing synchronizer explained"]],TM],
["Architecture and buses","r","A processor is a datapath plus control. Pipelining overlaps instructions like an assembly line, raising throughput at the cost of hazards.",
["Five classic stages: fetch, decode, execute, memory, write-back.","Hazards: data (forward or stall), control (predict or flush), structural (duplicate resources).","FIFOs and ready/valid handshakes connect blocks that run at different rates.","APB is simple for registers; AXI is high-performance with separate channels."],
["Draw a single-cycle RISC-V datapath for add, lw and beq.","Implement a synchronous FIFO with full and empty flags."],
[["RISC-V pipeline design","RISC-V processor pipeline Verilog"],["NPTEL computer architecture","NPTEL computer architecture pipelining"]],""],
["Verification","b","Verification asks whether the design does what the spec says in every situation. You answer with stimulus, checking and coverage.",
["A scoreboard compares DUT output with a reference model.","Constrained-random stimulus finds unexpected cases; functional coverage tells you when you are done.","UVM structure: test, environment, agent (driver, monitor, sequencer), scoreboard.","SVA example: a request must be granted within 1 to 4 cycles."],
["Write a self-checking testbench for your FIFO.","Add coverage for full, empty and simultaneous read and write."],
[["UVM for beginners","UVM tutorial for beginners SystemVerilog"],["SystemVerilog assertions","SystemVerilog assertions SVA tutorial"]],SV]];
const yt=q=>"https://www.youtube.com/results?search_query="+encodeURIComponent(q);
const li=a=>a.map(x=>"<li>"+x+"</li>").join("");
$("#gd").innerHTML=T.map((t,i)=>`<details class="guide" style="--c:var(--${t[1]})"${i?"":" open"}><summary>${t[0]}<span class="mk">@theadityakryadav</span></summary><div><p>${t[2]}</p>${t[6]}<h4>Go deeper</h4><ul>${li(t[3])}</ul><h4>Practice</h4><ul>${li(t[4])}</ul><p>${t[5].map(v=>`<a class="yt" href="${yt(v[1])}" target="_blank" rel="noopener">▶ ${v[0]}</a>`).join("")}</p></div></details>`).join("");
const R=[
["Months 1–2: Digital foundations","g","Think in bits and gates before writing any code.",["Number systems and two’s complement (NPTEL digital circuits)","Boolean algebra, K-maps, muxes, decoders, adders","Latches, flip-flops, counters, Moore and Mealy FSMs","Set up Linux, Git and a GitHub profile"]],
["Months 3–4: Verilog RTL","r","Write synthesizable hardware and read it as waveforms.",["Solve HDLBits problems every day","Simulate with Icarus Verilog and inspect waves in GTKWave","Build an ALU, shift register and FSM-based traffic light","Build a UART transmitter and receiver"]],
["Months 5–6: SystemVerilog and testing","b","Learn to prove a design works instead of hoping.",["Self-checking testbenches, tasks, functions, interfaces","Assertions (SVA), constrained random, functional coverage","Verify your own UART and a synchronous FIFO","Python scripting and cocotb for test automation"]],
["Months 7–8: Timing, CDC and architecture","r","The ideas interviewers return to again and again.",["Setup and hold, slack, critical paths, clock skew","Clock domain crossing, synchronizers, async FIFO","Single-cycle, then 5-stage RISC-V core","CMOS basics: inverter, NAND and NOR, power and delay"]],
["Months 9–10: Synthesis and physical flow","v","Follow your RTL all the way to a layout.",["Synthesize a design with Yosys and read area and timing reports","Run a small design through OpenROAD or OpenLane (SKY130)","Write basic SDC timing constraints","Optional: submit a tiny design to Tiny Tapeout"]],
["Months 11–12: UVM and interview sprint","b","Turn projects into offers.",["Build a UVM testbench for an APB or AXI-lite slave","Work through an interview question bank, one topic a day","Run mock interviews; write a one-page resume with GitHub links","Apply to RTL, DV and ASIC roles while you keep building"]]];
let S={};try{S=JSON.parse(localStorage.getItem("vlsi-hub")||"{}")}catch(e){}
let n=0;
R.forEach((q,i)=>{const d=document.createElement("article");d.className="ph";d.style.setProperty("--c","var(--"+q[1]+")");d.innerHTML="<h3>"+q[0]+"</h3><p>"+q[2]+"</p>"+q[3].map((t,j)=>{n++;const k=i+"-"+j;return '<label><input type="checkbox" data-k="'+k+'"'+(S[k]?" checked":"")+"> <span>"+t+"</span></label>"}).join("");$("#rm").append(d)});
function upd(){const c=Object.values(S).filter(Boolean).length;$("#pg").max=n;$("#pg").value=c;$("#pt").textContent=c+" of "+n+" tasks done"}
$("#rm").onchange=e=>{S[e.target.dataset.k]=e.target.checked;try{localStorage.setItem(pk(),JSON.stringify(S))}catch(x){}upd()};
upd();
const tm={},nm={g:"Foundations",r:"RTL design",b:"Verification",v:"Physical"};
R.forEach(q=>tm[q[1]]=(tm[q[1]]||0)+2);
$("#ch").innerHTML=Object.keys(nm).map(k=>`<div class="bar"><span>${nm[k]}</span><i style="width:${tm[k]/4*100}%;--c:var(--${k})"></i><b>${tm[k]} mo</b></div>`).join("");
const L=[
["Free courses","g",[["NPTEL","https://nptel.ac.in","IIT courses on digital circuits, VLSI and architecture"],["MIT OpenCourseWare","https://ocw.mit.edu","Computation structures, digital systems labs"],["Neso Academy","https://www.nesoacademy.org","Digital electronics videos"]]],
["Practice HDL","r",[["HDLBits","https://hdlbits.01xz.net","Verilog puzzles with instant feedback"],["EDA Playground","https://www.edaplayground.com","Run Verilog, SystemVerilog, UVM in the browser"],["ChipVerify","https://www.chipverify.com","Short tutorials"],["Nandland","https://nandland.com","Beginner digital design"]]],
["Verification","b",[["Verification Academy","https://verificationacademy.com","SystemVerilog and UVM courses"],["cocotb","https://www.cocotb.org","Testbenches in Python"]]],
["Open-source tools","v",[["Icarus Verilog","https://steveicarus.github.io/iverilog/","Simulator"],["Verilator","https://verilator.org","Fast simulator and linter"],["GTKWave","https://gtkwave.sourceforge.net","Waveform viewer"],["Yosys","https://yosyshq.net/yosys/","Synthesis"],["OpenROAD","https://theopenroadproject.org","Place and route"],["Tiny Tapeout","https://tinytapeout.com","Get a small design made into silicon"]]],
["Books","g",[["Digital Design, M. Morris Mano","","Logic and FSMs"],["Digital Design and Computer Architecture, Harris and Harris","","Gates to a RISC-V processor"],["CMOS VLSI Design, Weste and Harris","","Transistors, delay, power"],["Verilog HDL, Samir Palnitkar","","Classic Verilog text"],["SystemVerilog for Verification, Spear and Tumbush","","Testbench concepts"]]]];
$("#res").innerHTML=L.map(g=>'<div class="grp" style="--c:var(--'+g[1]+')"><h3>'+g[0]+"</h3><ul>"+g[2].map(x=>"<li>"+(x[1]?'<a href="'+x[1]+'" target="_blank" rel="noopener">'+x[0]+"</a>":"<b>"+x[0]+"</b>")+"<br><small>"+x[2]+"</small></li>").join("")+"</ul></div>").join("");
let w="";for(let x=20;x<180;x+=16)for(let y=20;y<180;y+=16)if(Math.hypot(x+6-100,y+6-100)<84)w+=`<rect x="${x}" y="${y}" width="13" height="13" rx="2" fill="var(--${(x*7+y*3)%11==0?"r":"ac"})" opacity=".75"/>`;
$("#wf").innerHTML=`<svg viewBox="0 0 200 200" role="img" aria-label="Wafer with dies" style="max-width:200px"><circle cx="100" cy="100" r="95" fill="var(--sf)" stroke="var(--mu)" stroke-width="2"/>${w}</svg><small>A wafer holds hundreds of dies. The pink ones failed testing.</small>`;
const th=(c,i)=>`<svg viewBox="0 0 72 72" aria-hidden="true"><rect x="6" y="6" width="60" height="60" rx="12" fill="var(--${c})"/>${["<rect x='24' y='24' width='24' height='24' rx='4'","<circle cx='36' cy='36' r='13'","<path d='M36 22L50 48H22Z'"][i%3]} fill="var(--bg)"/></svg>`;
const N=[
["g","India’s Semicon 2.0 puts chip design first","The policy approved in July 2026 lists chip design as its first pillar, aiming for at least 200 design startups and companies plus 1 lakh trained technicians.","BusinessToday, Sep 18, 2026","https://www.businesstoday.in/technology/news/story/semicon-2-0-india-targets-200-chip-design-startups-and-1-lakh-semiconductor-technicians-556379-2026-09-18"],
["b","ChipAgents widens agentic AI to digital and analog design","The platform now covers more of the design and verification flow, and Rambus says it is adopting it for IP design and verification.","EEJournal, Oct 28, 2026","https://www.eejournal.com/industry_news/chipagents-expands-full-stack-agentic-ai-across-digital-and-analog-chip-design/"],
["r","Synopsys opens its design tools to European startups","Through the European Chips Design Platform, startups and research teams get access to Synopsys design solutions for AI and high-performance computing.","EEJournal, Nov 5, 2026","https://www.eejournal.com/industry_news/synopsys-expands-access-to-advanced-chip-design-capabilities-through-european-chips-design-platform/"],
["v","Record chip revenue in Q2 2026","Omdia reports global semiconductor revenue of about $425B, up 31.4% from the previous quarter on AI demand and rising memory prices.","Semiconductor Engineering weekly review","https://semiengineering.com/chip-industry-week-in-review-156/"],
["v","Fab equipment spending set to climb","SEMI projects 300mm front-end fab equipment spending to rise 31% to $149B in 2026, driven by AI and leading-edge demand.","Semiconductor Engineering weekly review","https://semiengineering.com/chip-industry-week-in-review-160/"]];
$("#nw").innerHTML=N.map((n,i)=>`<div class="grp nw" style="--c:var(--${n[0]})">${th(n[0],i)}<div><h3>${n[1]}</h3><small>${n[3]}</small><p style="margin:4px 0">${n[2]}</p><a href="${n[4]}" target="_blank" rel="noopener">Read the article</a></div></div>`).join("");
$("#ds").innerHTML=[["Semiconductor Engineering","https://semiengineering.com"],["EE Times","https://www.eetimes.com"],["SemiWiki","https://semiwiki.com"],["EDN","https://www.edn.com"],["EEJournal","https://www.eejournal.com"]].map(s=>`<a class="yt" style="--c:var(--ac)" href="${s[1]}" target="_blank" rel="noopener">${s[0]}</a>`).join("");
const KU="vlsi-users",KS="vlsi-session",dl=$("#dl");let mode="in";
const ld=k=>{try{return JSON.parse(localStorage.getItem(k)||"null")}catch(e){return null}};
const sv=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
const hs=async(u,p)=>{const b=await crypto.subtle.digest("SHA-256",new TextEncoder().encode("vlsi:"+u+":"+p));return [...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,"0")).join("")};
const pk=()=>"vlsi-hub"+(ld(KS)?":"+ld(KS):"");
function loadProg(){try{S=JSON.parse(localStorage.getItem(pk())||"{}")}catch(e){S={}}document.querySelectorAll("#rm input").forEach(c=>c.checked=!!S[c.dataset.k]);upd();typeof loadP=="function"&&loadP()}
function ui(){const s=ld(KS);$("#au").textContent=s?"Hi, "+s+" (log out)":"Sign in"}
function setMode(m){mode=m;$("#dt").textContent=$("#go").textContent=m=="in"?"Log in":"Sign up";$("#tl").style.setProperty("--c",m=="in"?"var(--ac)":"var(--mu)");$("#ts").style.setProperty("--c",m=="up"?"var(--ac)":"var(--mu)");$("#dm").textContent=""}
$("#au").onclick=()=>{if(ld(KS)){sv(KS,null);ui();loadProg()}else{setMode("in");dl.showModal()}};
$("#tl").onclick=()=>setMode("in");$("#ts").onclick=()=>setMode("up");$("#cl").onclick=()=>dl.close();
$("#go").onclick=async()=>{const u=$("#un").value.trim().toLowerCase(),p=$("#pw").value,U=ld(KU)||{},m=$("#dm");
if(!/^[a-z0-9_.]{3,20}$/.test(u))return m.textContent="Username: 3–20 letters, numbers, _ or .";
if(p.length<6)return m.textContent="Password needs 6 or more characters";
const h=await hs(u,p);
if(mode=="up"){if(U[u])return m.textContent="That username is taken";U[u]=h;sv(KU,U)}
else if(U[u]!==h)return m.textContent="Wrong username or password";
sv(KS,u);$("#pw").value="";dl.close();ui();loadProg()};
ui();
const D={
embedded:{n:"Embedded systems",c:"b",h:"Make hardware think: from blinking an LED to shipping reliable firmware.",
L:[["C basics: variables, pointers, arrays, functions","Digital I/O: blink, button and PWM on an Arduino","Read datasheets and pinouts; use a multimeter","Debug with serial prints"],["Timers, interrupts, ADC and DAC on STM32 or ESP32","Protocols: UART, I2C, SPI","State machines to structure firmware","Git, makefiles and a hardware debugger (SWD, GDB)"],["RTOS basics: tasks, queues, semaphores (FreeRTOS)","DMA, low-power modes, bootloaders","Stack vs heap, linker scripts, startup code","Unit tests and static analysis"],["Bring up a custom board from schematic to firmware","Embedded Linux: device tree, drivers, Yocto","Security and safety: secure boot, watchdogs, OTA updates","Profiling and CI for firmware"]],
tl:["Arduino IDE","STM32CubeIDE","PlatformIO","ESP-IDF","FreeRTOS","Logic analyzer"],vd:[["Embedded systems basics","embedded systems for beginners"],["STM32 tutorial","STM32 tutorial for beginners"],["FreeRTOS tutorial","FreeRTOS tutorial"]]},
iot:{n:"Internet of Things",c:"g",h:"Connect sensors to the cloud: low power, secure and measurable.",
L:[["How sensors, actuators and microcontrollers connect","Build with an ESP32 and a temperature sensor","Wi-Fi and Bluetooth Low Energy basics","Read data on a phone or serial monitor"],["MQTT: publish and subscribe with Mosquitto","Send data to a dashboard (Grafana, ThingsBoard)","REST APIs and JSON","Power budgeting: sleep modes and batteries"],["LoRa and LoRaWAN, Zigbee, Thread basics","Edge processing and TinyML","Device security: TLS, certificates, provisioning","Over-the-air firmware updates"],["Cloud IoT platforms (AWS IoT Core, Azure IoT Hub)","Fleet monitoring at scale","Design for certification and EMC","Write an architecture document for a product"]],
tl:["ESP32","Raspberry Pi","MQTT","Node-RED","Grafana","Wireshark"],vd:[["IoT with ESP32","IoT with ESP32 tutorial"],["MQTT explained","MQTT explained"],["TinyML","TinyML tutorial"]]},
design:{n:"Industrial design and automation",c:"v",h:"Turn circuits into real products: PCBs, enclosures, factory-grade control.",
L:[["Draw schematics in KiCad; learn footprints and nets","Basic 3D CAD: sketch, extrude, assemble (Fusion 360 or FreeCAD)","Ohm’s law, regulators, decoupling capacitors","Solder through-hole and SMD parts"],["Two-layer PCB layout: placement, routing, ground return","Design an enclosure that fits your PCB","Design rules and Gerber export","3D print and test-fit prototypes"],["Four-layer boards, impedance control, high-speed basics","EMI and EMC: grounding, filtering, shielding","Design for manufacturing and assembly","PLC basics: ladder logic, sensors, actuators"],["Industry 4.0: SCADA, OPC UA, Modbus, CAN","Reliability: thermal design, FMEA, derating","Product lifecycle: BOM, certification, supply chain","Human factors and usability testing"]],
tl:["KiCad","Fusion 360","FreeCAD","Altium Designer","CODESYS","LTspice"],vd:[["KiCad for beginners","KiCad tutorial for beginners"],["PCB design","PCB design tutorial"],["PLC programming","PLC programming for beginners"]]},
projects:{n:"Projects ladder",c:"r",h:"Ship one project per level. Each needs a README, a diagram, a demo video, measured results and a note on what failed.",
L:[["Blink LEDs with a button and PWM dimming (Embedded)","4-bit adder and counter in Verilog (VLSI)","Temperature display on an OLED (IoT)","First schematic in KiCad (Design)"],["UART and SPI sensor logger (Embedded)","Wi-Fi weather station with MQTT dashboard (IoT)","FIFO in Verilog with a testbench (VLSI)","Two-layer PCB for your sensor board (Design)"],["FreeRTOS motor controller with PID (Embedded)","LoRa field sensor with deep sleep (IoT)","UVM testbench for an APB slave (VLSI)","Enclosure plus PCB for a finished device (Design)"],["RISC-V core taken through OpenROAD (VLSI)","Secure OTA-updated IoT fleet demo (IoT)","Reproduce a paper and publish the code (Research)","Portfolio site with demo videos and READMEs"]]},
research:{n:"Research and study abroad",c:"ac",h:"Learn to read, reproduce and publish research, then use it to open doors at universities abroad, Germany first.",
L:[["Read one survey paper and summarize it in a page","Learn LaTeX and a reference manager (Zotero)","Set alerts on IEEE Xplore, arXiv and Google Scholar","Reproduce one result from an open-source paper"],["Join a professor’s lab or a summer fellowship","Keep a lab notebook and version-control your code","Read results critically: baselines, ablations, error bars","Present a poster at a college event"],["Write a short paper: abstract, method, results, limits","Submit to a student conference or workshop","Use simulators: SPICE, Verilator, MATLAB, ns-3","Earn a recommendation letter from a supervisor"],["Publish at an IEEE or ACM venue","Open-source your code and data","Mentor juniors and apply for research fellowships","Choose: masters, PhD or an industry research role"]],
vd:[["How to read a research paper","how to read a research paper"],["LaTeX for beginners","LaTeX tutorial for beginners"],["Study in Germany","study in Germany for Indian students"]],
x:`<div class="cc rv"><h3>Study and research abroad, Germany first</h3><ul><li>German public universities are among the lowest-cost options for international students. Check each state’s fee rules on <a href="https://www.daad.de" target="_blank" rel="noopener">DAAD</a>.</li><li>Build three documented projects on GitHub: one hardware, one firmware, one research-style report with measured results.</li><li>Programs to check for eligibility and dates on their official sites: DAAD WISE (Germany), <a href="https://www.mitacs.ca" target="_blank" rel="noopener">Mitacs Globalink</a> (Canada), Charpak (France), the Indian Academy of Sciences Summer Research Fellowship, and INUP-i2i at IISc and the IITs.</li><li>Plan your English test (IELTS or TOEFL) and German basics (A1 to B1) early.</li></ul><h4>Five-line email to a professor</h4><pre>Subject: Summer research interest in [their topic]
I am a [year] ECE student at [your college], India.
Your paper “[title]” caught my attention because [one specific point].
I built [project] and measured [result]; code: [link].
May I join your group for [dates], or what should I read first?</pre></div>`}};
const ks=Object.keys(D),NM={home:"Home",vlsi:"VLSI",embedded:"Embedded",iot:"IoT",design:"Design",projects:"Projects",research:"Research",industry:"Industry",learn:"Learn",dash:"Dashboard",community:"Community",profile:"Profile",chipnews:"Chip News",year:"1-Year Plan"};
const VM={top:"home",journey:"home",news:"home",flow:"vlsi",basics:"vlsi",roadmap:"vlsi",resources:"vlsi",careers:"vlsi"};
const LV=[["Beginner","4–8 weeks"],["Intermediate","2–3 months"],["Advanced","3–4 months"],["Professional","6+ months"]];
const GL=["Learn the vocabulary and finish a first working build.","Combine parts into systems and learn to debug them.","Work like a team member: reliable, tested, documented.","Own a product or research direction end to end."];
let P=ld(pk()+"-p")||{},st=ld("vh-streak")||{d:"",n:0};
// Streaks are updated only after an explicit completed study session, never on page load.
function pageHTML(k){const t=D[k];return `<h2>${t.n} <span class="mk">@theadityakryadav</span></h2><p class="lead">${t.h}</p><div class="b2"><i id="b-${k}"></i></div><small id="s-${k}"></small>`+t.L.map((L,i)=>`<article class="lv rv" id="${k}-l${i}" style="--c:var(--${t.c})"><h3>Level ${i+1}: ${LV[i][0]} <em class="nx">Next up</em></h3><small>${GL[i]} Typical time: ${LV[i][1]}.</small>${L.map((x,j)=>`<label><input type="checkbox" data-pk="${k}-${i}-${j}"> <span>${x}</span></label>`).join("")}</article>`).join("")+(t.tl?`<div class="cc rv"><h3>Tools to learn</h3>${t.tl.map(x=>`<span class="chip">${x}</span>`).join("")}</div>`:"")+(t.vd?`<div class="cc rv"><h3>Watch</h3>${t.vd.map(v=>`<a class="yt" style="--c:var(--${t.c})" href="${yt(v[1])}" target="_blank" rel="noopener">▶ ${v[0]}</a>`).join("")}</div>`:"")+(t.x||"")}
const M=$("main"),hm=document.createElement("section");
hm.id="journey";hm.innerHTML=`<h2>Your learning journey</h2><div class="cc rv"><div class="b2"><i id="gb"></i></div><p id="gs" style="margin:6px 0"></p><p id="rs" style="margin:6px 0"></p></div><div class="grid" id="pa"></div><div class="cc rv" style="margin-top:16px"><h3>Why this hub is built this way</h3><ul><li>Your journey bar starts with one step already done. Research on the endowed-progress effect (Nunes and Drèze, 2006) links a head start to higher completion.</li><li>Bars and “Next up” markers use the goal-gradient effect (Kivetz, Urminsky and Zheng, 2006): effort tends to rise as a goal gets closer.</li><li>Unfinished levels stay highlighted because of the Zeigarnik effect (1927), the idea that unfinished tasks stay on your mind. Later replications are mixed.</li><li>Small daily tasks follow the Fogg Behavior Model (2009): motivation, ability and a prompt must meet.</li></ul><small>Streaks and confetti are there to help you study, not to keep you scrolling.</small></div>`;
$("#top").after(hm);hm.dataset.v="home";
ks.forEach(k=>{const s=document.createElement("section");s.id=k;s.dataset.v=k;s.innerHTML=pageHTML(k);M.insertBefore(s,$("footer"))});
$("#pa").innerHTML=`<a class="grp rv" href="#vlsi" style="--c:var(--v);text-decoration:none;color:inherit"><h3>VLSI</h3><small>Chip flow, study guides, 12-month roadmap and interview prep.</small></a>`+ks.map(k=>`<a class="grp rv" href="#${k}" style="--c:var(--${D[k].c});text-decoration:none;color:inherit"><h3>${D[k].n}</h3><small>${D[k].h}</small><div class="b2" style="margin-top:8px"><i id="pb-${k}"></i></div></a>`).join("");
function cnt(k){let d=0,t=0;D[k].L.forEach((L,i)=>L.forEach((x,j)=>{t++;if(P[k+"-"+i+"-"+j])d++}));return[d,t]}
function refresh(){let a=1+Object.values(S).filter(Boolean).length,b=1+n;
ks.forEach(k=>{const[d,t]=cnt(k);a+=d;b+=t;const w=d/t*100+"%";$("#b-"+k).style.width=w;$("#pb-"+k).style.width=w;$("#s-"+k).textContent=d+" of "+t+" tasks done";let cur=-1;D[k].L.forEach((L,i)=>{const dn=L.every((x,j)=>P[k+"-"+i+"-"+j]),e=$("#"+k+"-l"+i);e.classList.toggle("done",dn);e.classList.remove("cur");if(!dn&&cur<0)cur=i});if(cur>=0)$("#"+k+"-l"+cur).classList.add("cur")});
const pc=Math.round(a/b*100),lv=ld("vh-last");$("#gb").style.width=pc+"%";$("#jp").textContent=pc+"%";
$("#gs").textContent="Journey: "+pc+"% complete. Step 1 was opening this hub. Streak: "+st.n+(st.n==1?" day":" days")+".";
const r=$("#rs");r.textContent="";if(Object.hasOwn(NM,lv)&&lv!="home"){const l=document.createElement("a");l.href="#"+lv;l.textContent=NM[lv];r.append("Pick up where you left off: ",l)}else r.textContent="Start with any path below."}
function loadP(){P=ld(pk()+"-p")||{};document.querySelectorAll("input[data-pk]").forEach(c=>c.checked=!!P[c.dataset.pk]);refresh()}
function boom(el){const r=el.getBoundingClientRect(),cs=["#2f63ff","#7c4dff","#d63384","#0b8fb0"];for(let i=0;i<22;i++){const s=document.createElement("span");s.className="cf";s.style.cssText=`left:${r.left}px;top:${r.top}px;background:${cs[i%4]};--dx:${(Math.random()-.5)*260}px;--dy:${-40-Math.random()*160}px`;document.body.append(s);setTimeout(()=>s.remove(),1200)}}
document.addEventListener("change",e=>{const k=e.target.dataset&&e.target.dataset.pk;if(!k)return;P[k]=e.target.checked;sv(pk()+"-p",P);refresh();const[g,i]=k.split("-");if(e.target.checked&&D[g].L[i].every((x,j)=>P[g+"-"+i+"-"+j]))boom(e.target)});
function route(){const h=location.hash.slice(1),v=Object.hasOwn(NM,h)?h:(VM[h]||(h?"home":"dash"));
document.querySelectorAll("main>section").forEach(s=>s.hidden=(s.dataset.v||VM[s.id])!==v);
document.querySelectorAll("nav a").forEach(a=>a.classList.toggle("on",a.getAttribute("href")=="#"+v));
if(v!="home"){sv("vh-last",v);refresh()}scrollTo(0,0)}
addEventListener("hashchange",route);
document.querySelectorAll(".ph,.grp,details,.cc").forEach(x=>x.classList.add("rv"));
const io="IntersectionObserver" in window?new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add("in");io.unobserve(e.target)}}),{threshold:.05}):null;
document.querySelectorAll(".rv").forEach(x=>io?io.observe(x):x.classList.add("in"));
const W=["VLSI","embedded systems","IoT","industrial design","research"];let wi=0;
setInterval(()=>{const r=$("#rw");r.classList.add("o");setTimeout(()=>{r.textContent=W[++wi%W.length];r.classList.remove("o")},400)},2600);
const QN={vlsi:"VLSI",embedded:"Embedded Systems",iot:"Internet of Things",design:"Industrial Design and Automation",research:"Research and Study Abroad"};
const QZ={
vlsi:[["Which assignment style belongs in a clocked always_ff block?",["Blocking (=)","Non-blocking (&lt;=)","assign","force"],1],["Setup time is the interval before the clock edge when the data input must be…",["stable","rising","inverted","floating"],0],["A two-flop synchronizer mainly reduces the risk of…",["Latch inference","Metastability","Clock skew","Glitch power"],1],["Dynamic power in CMOS grows with which quantity squared?",["Frequency","Capacitance","Supply voltage","Temperature"],2],["Which stage turns RTL into a gate-level netlist?",["Synthesis","Place and route","Signoff","Tape-out"],0]],
embedded:[["An interrupt service routine should be…",["Long and blocking","Short and fast","Full of delay loops","Allocating heap memory"],1],["Which bus uses just two wires, SDA and SCL, with device addresses?",["SPI","UART","I2C","CAN"],2],["PWM is mainly used to control…",["Clock frequency","Average power delivered","Memory size","Bus width"],1],["What does a watchdog timer do?",["Resets the system if software stops responding","Measures temperature","Compresses data","Sets the baud rate"],0],["In an RTOS, a mutex is used to…",["Speed up the CPU","Protect a shared resource","Increase RAM","Generate a clock"],1]],
iot:[["MQTT is based on which messaging model?",["Request and response only","Publish and subscribe through a broker","Peer-to-peer broadcast","Polling over USB"],1],["LoRa is best suited for…",["Video streaming","Long-range, low-power, low-data-rate links","Gigabit local networks","Wired control loops"],1],["TLS is used to…",["Encrypt data in transit and authenticate servers","Increase Wi-Fi range","Compress sensor data","Reduce battery drain"],0],["Deep sleep helps a battery device mainly by…",["Raising the clock speed","Lowering average current draw","Adding memory","Improving signal strength"],1],["An OTA update means…",["Updating firmware wirelessly","Replacing the battery","Overclocking the chip","Resetting the router"],0]],
design:[["Decoupling capacitors sit near IC power pins to…",["Store data","Supply local charge and filter supply noise","Raise the voltage","Replace the regulator"],1],["Gerber files are used to…",["Program the microcontroller","Send PCB layer data to the manufacturer","Simulate analog circuits","Write PLC code"],1],["DFM stands for…",["Design for Manufacturing","Digital Flow Mapping","Data Flow Model","Dynamic Fault Mode"],0],["Ladder logic is a programming language for…",["FPGAs","PLCs","GPUs","Web servers"],1],["FMEA is used to…",["Route PCB traces","Identify possible failure modes and their effects","Measure frequency","Print enclosures"],1]],
research:[["A good first step into a new research field is to read…",["A recent survey paper","Only the abstracts of ten papers","A patent database","A textbook index"],0],["In an experiment, a baseline is…",["A reference method you compare against","The final result","A type of error bar","A citation style"],0],["Reproducing a published result helps you…",["Skip reading the paper","Check the claim and learn the method","Avoid writing code","Change the data"],1],["LaTeX is mainly used for…",["Typesetting papers and documents","Circuit simulation","Version control","Soldering"],0],["The strongest part of a cold email to a professor is…",["A specific point from their paper plus your relevant project","A long list of your grades","A request for a scholarship","A generic compliment"],0]]};
let Q=ld(pk()+"-q")||{},CERT="",ck="";
const full=k=>k=="vlsi"?(n>0&&Object.values(S).filter(Boolean).length>=n):cnt(k)[0]==cnt(k)[1];
function quizHTML(k){return `<h3>Final test: ${QN[k]} <span class="mk">@theadityakryadav</span></h3><small>5 questions. Score 4 or more and finish every task to unlock your certificate. Retake any time.</small>`+QZ[k].map((q,i)=>`<fieldset class="qq"><legend>${i+1}. ${q[0]}</legend>${q[1].map((o,j)=>`<label style="display:flex;gap:10px"><input type="radio" name="${k}q${i}" value="${j}"> <span>${o}</span></label>`).join("")}<small class="fb" id="${k}f${i}"></small></fieldset>`).join("")+`<button class="yt" data-q="${k}" style="--c:var(--ac)">Check answers</button> <span id="${k}r"></span><p id="${k}c"></p>`}
Object.keys(QZ).forEach(k=>{const c=document.createElement("div");c.className="cc rv";c.innerHTML=quizHTML(k);if(k=="vlsi"){const s=document.createElement("section");s.id="vq";s.dataset.v="vlsi";s.append(c);$("#careers").after(s)}else $("#"+k).append(c)});
function qrefresh(){let e=0;Object.keys(QZ).forEach(k=>{const ok=full(k),b=Q[k]||0;if(ok&&b>=4)e++;$("#"+k+"c").innerHTML=`<small>Checklist ${ok?"complete":"incomplete"}. Test ${b>=4?"passed":"not passed yet"}.</small> `+(ok&&b>=4?`<button class="yt" data-cert="${k}" style="--c:var(--g)">Get your certificate</button>`:"")});$("#gs").textContent+=" Certificates earned: "+e+" of 5."}
const R0=refresh;refresh=()=>{R0();qrefresh()};
const L0=loadP;loadP=()=>{Q=ld(pk()+"-q")||{};L0()};
document.addEventListener("change",e=>{if(e.target.dataset&&e.target.dataset.k)setTimeout(refresh,0)});
document.addEventListener("click",async e=>{const d=e.target.dataset||{};
if(d.q){const k=d.q,a=QZ[k].map((q,i)=>{const c=document.querySelector(`input[name="${k}q${i}"]:checked`);return c&&+c.value==q[2]}),s=a.filter(Boolean).length;QZ[k].forEach((q,i)=>{$("#"+k+"f"+i).textContent=a[i]?"Correct.":(s>=4?"Answer: ":"Not quite. Review the study material.");if(!a[i]&&s>=4)$("#"+k+"f"+i).innerHTML="Answer: "+q[1][q[2]]});Q[k]=Math.max(Q[k]||0,s);sv(pk()+"-q",Q);$("#"+k+"r").textContent="Score: "+s+" of 5. Best: "+Q[k]+".";if(s>=4)boom(e.target);refresh()}
if(d.cert){ck=d.cert;$("#cn").value=ld(KS)||"";$("#cm").textContent="";await mkc();$("#cd").showModal()}});
const esc=s=>s.replace(/[&<>"']/g,c=>"&#"+c.charCodeAt(0)+";");
async function mkc(){const nm=$("#cn").value.trim().slice(0,40)||"Your name",d=new Date().toISOString().slice(0,10),id=(await hs(nm.toLowerCase(),ck+d)).slice(0,10).toUpperCase(),t=(y,sz,f,w,txt)=>`<text x="320" y="${y}" text-anchor="middle" font-size="${sz}" fill="${f}"${w?' font-weight="700"':""}>${txt}</text>`;
CERT=`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 440" width="640" height="440" font-family="Space Grotesk,Arial,sans-serif"><defs><linearGradient id="cg" x1="0" x2="1"><stop offset="0" stop-color="#2f63ff"/><stop offset=".5" stop-color="#7c4dff"/><stop offset="1" stop-color="#d63384"/></linearGradient></defs><rect width="640" height="440" fill="#fff"/><rect x="14" y="14" width="612" height="412" rx="18" fill="none" stroke="url(#cg)" stroke-width="6"/>`+t(86,16,"#5a5f86",0,"ECE Study Hub")+t(140,38,"url(#cg)",1,"Certificate of Completion")+t(190,16,"#5a5f86",0,"This certifies that")+t(240,34,"#14163a",1,esc(nm))+t(282,16,"#5a5f86",0,"completed every task and passed the final test in")+t(322,24,"#14163a",1,QN[ck])+t(372,13,"#5a5f86",0,"Date "+d+"   Certificate ID "+id+"   Test score "+Q[ck]+" of 5")+t(398,11,"#5a5f86",0,"Self-study certificate, not an accredited qualification. Study materials by @theadityakryadav")+"</svg>";$("#cv").innerHTML=CERT}
$("#cn").oninput=mkc;$("#cc2").onclick=()=>$("#cd").close();
$("#cdl").onclick=()=>{try{const blob=new Blob([CERT],{type:"image/svg+xml;charset=utf-8"});const url=URL.createObjectURL(blob);const a=document.createElement("a");a.href=url;a.download="ece-study-hub-"+ck+"-certificate.svg";document.body.append(a);a.click();a.remove();window.setTimeout(()=>URL.revokeObjectURL(url),1000);$("#cm").textContent="Certificate downloaded."}catch(x){$("#cm").textContent="Could not download the certificate in this browser."}};
const nw=q=>"https://news.google.com/search?q="+encodeURIComponent(q),ln=(u,t)=>`<a class="chip" href="${u}" target="_blank" rel="noopener">${t}</a>`;
const CO=[
["Arm","ECE","https://careers.arm.com",[["Learning Paths: embedded and microcontrollers","https://learn.arm.com/learning-paths/embedded-and-microcontrollers/"],["Get started with Microcontrollers","https://learn.arm.com/learning-paths/embedded-and-microcontrollers/intro/"],["Learn the Architecture guides","https://www.arm.com/architecture/learn-the-architecture"]]],
["NVIDIA","ECE","https://www.nvidia.com/en-us/about-nvidia/careers/",[["Free self-paced courses (some give certificates)","https://www.nvidia.com/en-in/training/self-paced-courses/"],["An Even Easier Introduction to CUDA (1 hour, free)","https://courses.nvidia.com/courses/course-v1:DLI+T-AC-01+V1/about"],["Teaching Kits for students and educators","https://developer.nvidia.com/teaching-kits"]]],
["Texas Instruments","ECE and EEE","https://careers.ti.com",[["TI Training portal","https://training.ti.com"],["E2E engineering community","https://e2e.ti.com"],["TI Precision Labs videos",yt("TI Precision Labs")]]],
["Analog Devices","ECE and EEE","https://www.analog.com/en/about-adi/careers.html",[["Analog Dialogue articles","https://www.analog.com/en/resources/analog-dialogue.html"],["ADI Wiki: tools and refere
