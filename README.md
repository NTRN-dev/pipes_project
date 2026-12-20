<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>Медная разводка — интерактивная схема ГВС / ХВС · ред. 6</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@500;700;900&family=IBM+Plex+Sans:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0A1320; --bg2:#0D1930; --surface:#122238; --surface2:#182C46;
    --line:#24405F; --line-soft:#1B3350;
    --ink:#EAF1F9; --muted:#93A9C4; --faint:#5F7896;
    --copper:#D98E4A; --copper-deep:#B26E33; --copper-hi:#F2C08A;
    --hot:#FF6A3D; --cold:#38A6FF; --brass:#E3B34F; --ppr:#F2F5F7;
    --ok:#3DDC97; --warn:#FFB020; --danger:#FF4D5E; --info:#4FC3E8;
    --far-green:#2E9E44; --far-red:#E02812; --far-blue:#2E8FE6;
    --shadow:0 18px 50px rgba(2,8,18,.55);
    --header-h:60px;
  }
  body.paper{
    --bg:#EDE4D2; --bg2:#F3ECDD; --surface:#F8F2E4; --surface2:#EFE6D2;
    --line:#CDBD9E; --line-soft:#DCCFB4;
    --ink:#2A2118; --muted:#6B5B44; --faint:#9A8A6E;
    --shadow:0 18px 44px rgba(90,70,40,.22);
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{
    background:
      radial-gradient(1100px 500px at 85% -10%, rgba(217,142,74,.10), transparent 60%),
      radial-gradient(900px 600px at -10% 30%, rgba(56,166,255,.08), transparent 55%),
      linear-gradient(180deg, var(--bg2), var(--bg) 420px);
    color:var(--ink);
    font-family:'IBM Plex Sans',system-ui,sans-serif;
    font-size:14px;line-height:1.55;overflow-x:hidden;
    transition:background .4s,color .4s;
  }
  ::selection{background:var(--copper);color:#1A0F06}
  *{scrollbar-width:thin;scrollbar-color:var(--copper-deep) var(--surface)}
  *::-webkit-scrollbar{width:10px;height:10px}
  *::-webkit-scrollbar-track{background:var(--surface);border-radius:8px}
  *::-webkit-scrollbar-thumb{background:linear-gradient(180deg,var(--copper-hi),var(--copper-deep));border-radius:8px;border:2px solid var(--surface)}
  *::-webkit-scrollbar-thumb:hover{background:var(--copper)}

  header{position:fixed;inset:0 0 auto 0;height:var(--header-h);z-index:60;display:flex;align-items:center;gap:14px;padding:0 16px;
    background:color-mix(in srgb, var(--bg) 84%, transparent);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
    border-bottom:1px solid var(--line-soft);animation:dropIn .7s cubic-bezier(.2,.9,.25,1) both}
  header::after{content:"";position:absolute;left:0;right:0;bottom:-1px;height:2px;
    background:linear-gradient(90deg,transparent,var(--ppr) 12%,var(--copper) 34%,var(--hot) 55%,var(--cold) 78%,transparent);opacity:.7;pointer-events:none}
  @keyframes dropIn{from{transform:translateY(-100%)}to{transform:none}}
  .brand{display:flex;align-items:center;gap:10px;min-width:0}
  .brand-title{font-family:'Unbounded';font-weight:900;font-size:15px;letter-spacing:.04em;white-space:nowrap}
  .brand-title em{font-style:normal;color:var(--copper)}
  .brand-sub{font-family:'JetBrains Mono';font-size:9.5px;color:var(--muted);letter-spacing:.14em;text-transform:uppercase;white-space:nowrap}
  nav{display:flex;gap:4px;margin-left:6px}
  nav a{font-family:'JetBrains Mono';font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:var(--muted);text-decoration:none;padding:8px 10px;border-radius:9px;position:relative;transition:color .2s,background .2s}
  nav a:hover{color:var(--ink);background:var(--surface)}
  nav a.active{color:var(--copper-hi)}
  nav a.active::after{content:"";position:absolute;left:10px;right:10px;bottom:3px;height:2px;border-radius:2px;background:var(--copper)}
  .head-chips{margin-left:auto;display:flex;gap:8px;align-items:center}
  .hchip{display:flex;align-items:center;gap:7px;padding:6px 11px;border-radius:99px;border:1px solid var(--line);background:var(--surface);font-family:'JetBrains Mono';font-size:11px;white-space:nowrap}
  .hchip .dot{width:7px;height:7px;border-radius:50%;flex:none}
  .hchip b{font-weight:700}
  .icon-btn{width:38px;height:38px;border-radius:11px;border:1px solid var(--line);background:var(--surface);color:var(--copper);cursor:pointer;font-size:16px;display:grid;place-items:center;transition:transform .15s,box-shadow .2s,border-color .2s}
  .icon-btn:hover{transform:translateY(-1px);border-color:var(--copper);box-shadow:0 6px 18px rgba(217,142,74,.25)}
  .icon-btn:active{transform:scale(.94)}

  main{padding-top:var(--header-h)}
  section{scroll-margin-top:calc(var(--header-h) + 14px)}

  .app{display:grid;grid-template-columns:minmax(0,1fr) 344px;grid-template-rows:minmax(0,1fr) auto;gap:14px;padding:14px 16px 10px;height:calc(100vh - var(--header-h));min-height:680px}
  .stage{grid-column:1;grid-row:1;position:relative;min-height:0;border:1px solid var(--line);border-radius:18px;overflow:hidden;
    box-shadow:var(--shadow),inset 0 0 0 1px rgba(242,192,138,.06);animation:stageIn .8s .15s cubic-bezier(.2,.9,.25,1) both;touch-action:none}
  @keyframes stageIn{from{opacity:0;transform:translateY(16px) scale(.985)}to{opacity:1;transform:none}}
  .stage svg{position:absolute;inset:0;width:100%;height:100%;display:block;cursor:grab}
  .stage svg.dragging{cursor:grabbing}
  .stage-top{position:absolute;top:12px;left:14px;right:64px;z-index:5;display:flex;flex-wrap:wrap;gap:8px;pointer-events:none}
  .mode-badge{pointer-events:auto;display:flex;align-items:center;gap:8px;font-family:'JetBrains Mono';font-size:11px;letter-spacing:.08em;padding:7px 12px;border-radius:10px;border:1px solid var(--copper-deep);background:color-mix(in srgb,var(--surface) 88%,transparent);color:var(--copper-hi);box-shadow:0 4px 14px rgba(0,0,0,.25)}
  .mode-badge .pulse{width:8px;height:8px;border-radius:50%;background:var(--hot);box-shadow:0 0 10px var(--hot);animation:pulse 1.8s infinite}
  @keyframes pulse{0%,100%{opacity:1}50%{opacity:.35}}
  .edit-badge{pointer-events:auto;display:none;align-items:center;gap:8px;font-family:'JetBrains Mono';font-size:11px;letter-spacing:.08em;padding:7px 12px;border-radius:10px;border:1px solid var(--warn);background:color-mix(in srgb,var(--surface) 90%,transparent);color:var(--warn);box-shadow:0 4px 14px rgba(0,0,0,.25)}
  body.editing .edit-badge{display:flex}
  .warn-chip{pointer-events:auto;cursor:pointer;border:1px solid;border-radius:10px;padding:7px 12px;font-size:11.5px;font-weight:600;display:flex;gap:7px;align-items:center;background:color-mix(in srgb,var(--surface) 90%,transparent);animation:warnIn .35s cubic-bezier(.2,.9,.3,1.4) both;transition:transform .15s}
  .warn-chip:hover{transform:translateY(-1px)}
  @keyframes warnIn{from{opacity:0;transform:translateY(-8px) scale(.9)}to{opacity:1;transform:none}}
  .warn-chip.warn{color:var(--warn);border-color:color-mix(in srgb,var(--warn) 55%,transparent)}
  .warn-chip.danger{color:var(--danger);border-color:color-mix(in srgb,var(--danger) 55%,transparent)}
  .warn-chip.info{color:var(--info);border-color:color-mix(in srgb,var(--info) 55%,transparent)}
  .zoombar{position:absolute;right:12px;top:12px;z-index:5;display:flex;flex-direction:column;gap:6px}
  .zoombar button{width:36px;height:36px;border-radius:10px;border:1px solid var(--line);background:color-mix(in srgb,var(--surface) 90%,transparent);color:var(--ink);font-size:16px;cursor:pointer;transition:border-color .2s,transform .12s;font-family:'JetBrains Mono'}
  .zoombar button:hover{border-color:var(--copper);color:var(--copper-hi)}
  .zoombar button:active{transform:scale(.92)}
  .hint{position:absolute;left:14px;bottom:12px;z-index:5;pointer-events:none;font-family:'JetBrains Mono';font-size:10px;letter-spacing:.05em;color:var(--faint);background:color-mix(in srgb,var(--bg) 72%,transparent);padding:6px 10px;border-radius:8px;border:1px solid var(--line-soft);max-width:70%}
  .legend{grid-column:1;grid-row:2;display:flex;gap:6px;align-items:stretch;overflow-x:auto;padding:8px 10px;border:1px solid var(--line-soft);border-radius:14px;background:var(--surface)}
  .legend-item{flex:none;display:flex;align-items:center;gap:8px;padding:4px 10px;border-right:1px dashed var(--line-soft)}
  .legend-item:last-child{border-right:none}
  .legend-item svg{width:44px;height:32px;flex:none}
  .legend-item span{font-size:10.5px;color:var(--muted);white-space:nowrap;line-height:1.3}

  .panel{grid-column:2;grid-row:1 / span 2;min-height:0;overflow-y:auto;border:1px solid var(--line);border-radius:18px;background:var(--surface);box-shadow:var(--shadow);padding:16px 16px 20px;animation:stageIn .8s .3s cubic-bezier(.2,.9,.25,1) both}
  .panel-title{font-family:'Unbounded';font-weight:700;font-size:13px;letter-spacing:.06em;margin-bottom:2px}
  .panel-sub{font-size:11px;color:var(--muted);margin-bottom:14px}
  .pgroup{margin-bottom:18px}
  .pgroup-head{display:flex;align-items:center;gap:10px;margin-bottom:10px;font-family:'JetBrains Mono';font-size:10px;letter-spacing:.18em;color:var(--copper);text-transform:uppercase}
  .pgroup-head::after{content:"";flex:1;height:1px;background:linear-gradient(90deg,var(--copper-deep),transparent)}
  .segmented{display:grid;grid-template-columns:1fr 1fr;gap:6px;margin-bottom:10px}
  .segmented button{padding:10px 8px;border-radius:11px;border:1px solid var(--line);cursor:pointer;background:var(--surface2);color:var(--muted);font-family:'IBM Plex Sans';font-weight:600;font-size:12.5px;transition:all .2s;display:flex;flex-direction:column;gap:2px;align-items:center}
  .segmented button small{font-weight:400;font-size:10px;opacity:.75}
  .segmented button[aria-pressed="true"]{background:linear-gradient(160deg,var(--copper-hi),var(--copper-deep));color:#1A0F06;border-color:var(--copper-hi);box-shadow:0 6px 18px rgba(217,142,74,.35)}
  .switch-row{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:7px 2px}
  .switch-row .sw-label{font-size:12.5px;font-weight:500}
  .switch-row .sw-note{display:block;font-size:10.5px;color:var(--muted);font-weight:400}
  .switch{position:relative;width:42px;height:23px;flex:none;cursor:pointer}
  .switch input{position:absolute;opacity:0;inset:0;cursor:pointer}
  .switch .track{position:absolute;inset:0;border-radius:99px;background:var(--surface2);border:1px solid var(--line);transition:background .25s,border-color .25s}
  .switch .knob{position:absolute;top:3px;left:3px;width:17px;height:17px;border-radius:50%;background:linear-gradient(160deg,#cfd6de,#8b97a5);transition:transform .25s cubic-bezier(.3,1.4,.5,1),background .25s;box-shadow:0 2px 5px rgba(0,0,0,.35)}
  .switch input:checked ~ .track{background:linear-gradient(90deg,var(--copper-deep),var(--copper));border-color:var(--copper-hi)}
  .switch input:checked ~ .knob{transform:translateX(19px);background:linear-gradient(160deg,#fff2df,var(--copper-hi))}
  .switch input:focus-visible ~ .track{outline:2px solid var(--cold);outline-offset:2px}
  .fixture-grid{display:grid;grid-template-columns:1fr 1fr;gap:7px}
  .fx-chip{display:flex;align-items:center;gap:8px;padding:9px 10px;border-radius:12px;border:1px solid var(--line);background:var(--surface2);cursor:pointer;color:var(--ink);font-family:'IBM Plex Sans';font-size:12px;font-weight:600;text-align:left;transition:all .2s;position:relative}
  .fx-chip svg{width:19px;height:19px;flex:none;stroke:var(--muted);transition:stroke .2s}
  .fx-chip .fx-meta{min-width:0}
  .fx-chip .fx-name{display:block;line-height:1.15}
  .fx-chip .fx-rate{font-family:'JetBrains Mono';font-size:9.5px;color:var(--faint);font-weight:400}
  .fx-chip .fx-dot{position:absolute;top:8px;right:8px;width:7px;height:7px;border-radius:50%;background:var(--faint);transition:all .25s}
  .fx-chip:hover{border-color:var(--copper-deep);transform:translateY(-1px)}
  .fx-chip[aria-pressed="true"]{border-color:var(--copper);background:linear-gradient(160deg,rgba(217,142,74,.22),rgba(217,142,74,.07));box-shadow:0 4px 16px rgba(217,142,74,.18)}
  .fx-chip[aria-pressed="true"] svg{stroke:var(--copper-hi)}
  .fx-chip[aria-pressed="true"] .fx-dot{background:var(--ok);box-shadow:0 0 8px var(--ok)}
  .fx-chip[aria-pressed="true"] .fx-rate{color:var(--copper-hi)}
  .slider-row{padding:6px 2px 2px}
  .slider-head{display:flex;justify-content:space-between;align-items:baseline;margin-bottom:4px}
  .slider-head label{font-size:12.5px;font-weight:500}
  .slider-head output{font-family:'JetBrains Mono';font-size:11.5px;color:var(--copper-hi);font-weight:700}
  input[type=range]{-webkit-appearance:none;appearance:none;width:100%;height:6px;border-radius:6px;background:linear-gradient(90deg,var(--copper) 50%,var(--surface2) 50%);outline:none;border:1px solid var(--line-soft);cursor:pointer}
  input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;width:18px;height:18px;border-radius:50%;background:radial-gradient(circle at 32% 30%,var(--copper-hi),var(--copper-deep));border:2px solid #2a1608;box-shadow:0 0 0 3px rgba(217,142,74,.22),0 3px 8px rgba(0,0,0,.4);transition:transform .15s}
  input[type=range]::-webkit-slider-thumb:hover{transform:scale(1.18)}
  input[type=range]::-moz-range-thumb{width:16px;height:16px;border-radius:50%;background:radial-gradient(circle at 32% 30%,var(--copper-hi),var(--copper-deep));border:2px solid #2a1608;box-shadow:0 0 0 3px rgba(217,142,74,.22)}
  input[type=range]:focus-visible{outline:2px solid var(--cold);outline-offset:3px}
  .btn-grid{display:grid;grid-template-columns:1fr 1fr;gap:7px}
  .btn{padding:10px 10px;border-radius:11px;border:1px solid var(--line);cursor:pointer;background:var(--surface2);color:var(--ink);font-family:'IBM Plex Sans';font-weight:600;font-size:12.5px;transition:all .18s;display:flex;align-items:center;justify-content:center;gap:7px}
  .btn:hover{border-color:var(--copper);transform:translateY(-1px);box-shadow:0 6px 16px rgba(217,142,74,.2)}
  .btn:active{transform:scale(.96)}
  .btn.primary{grid-column:1/-1;background:linear-gradient(160deg,var(--copper-hi),var(--copper-deep));color:#1A0F06;border-color:var(--copper-hi)}
  .btn.primary:hover{box-shadow:0 8px 22px rgba(217,142,74,.45)}
  .btn.warnbtn{border-color:color-mix(in srgb,var(--warn) 55%,transparent);color:var(--warn)}
  .btn .kbd{font-family:'JetBrains Mono';font-size:9px;border:1px solid currentColor;border-radius:4px;padding:1px 4px;opacity:.6}
  .panel-foot{font-size:10.5px;color:var(--faint);margin-top:12px;line-height:1.6}
  .panel-foot b{color:var(--muted)}
  .hidden{display:none !important}

  .edit-outline{display:none;fill:none;stroke:var(--warn);stroke-width:1.6;stroke-dasharray:6 5;opacity:.85;pointer-events:none}
  svg.editing .edit-outline{display:block}
  svg.editing [data-fixture-drag]{cursor:grab}
  svg.editing [data-fixture-drag].dragging-fx{cursor:grabbing}

  .content-section{max-width:1240px;margin:0 auto;padding:64px 24px 8px}
  .sec-kicker{font-family:'JetBrains Mono';font-size:11px;letter-spacing:.22em;color:var(--copper);text-transform:uppercase;margin-bottom:10px}
  .sec-title{font-family:'Unbounded';font-weight:700;font-size:clamp(21px,3vw,30px);line-height:1.2;margin-bottom:12px}
  .sec-lead{color:var(--muted);max-width:820px;margin-bottom:30px;font-size:14.5px}
  .cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:14px}
  .card{border:1px solid var(--line);border-radius:16px;padding:20px 20px 18px;background:linear-gradient(165deg,var(--surface),var(--surface2));position:relative;overflow:hidden;transition:transform .25s,border-color .25s,box-shadow .25s}
  .card::before{content:"";position:absolute;inset:0 auto 0 0;width:3px;background:linear-gradient(180deg,var(--copper-hi),var(--copper-deep));opacity:.85}
  .card:hover{transform:translateY(-4px);border-color:var(--copper-deep);box-shadow:0 16px 34px rgba(0,0,0,.3)}
  .card-num{font-family:'JetBrains Mono';font-weight:700;font-size:12px;color:var(--copper);letter-spacing:.1em;margin-bottom:9px}
  .card h3{font-size:15.5px;font-weight:700;margin-bottom:7px}
  .card p{font-size:12.8px;color:var(--muted);line-height:1.6}
  .card .tag{display:inline-block;margin-top:11px;font-family:'JetBrains Mono';font-size:9.5px;letter-spacing:.08em;padding:3px 8px;border-radius:6px;border:1px solid var(--line);color:var(--copper-hi)}
  .reveal{opacity:0;transform:translateY(26px);transition:opacity .7s cubic-bezier(.2,.8,.3,1),transform .7s cubic-bezier(.2,.8,.3,1)}
  .reveal.revealed{opacity:1;transform:none}

  .qa{display:grid;grid-template-columns:1fr 1fr;gap:14px}
  .qa .card p b{color:var(--ink)}
  .qa code{font-family:'JetBrains Mono';font-size:11.5px;background:var(--surface2);border:1px solid var(--line-soft);border-radius:6px;padding:2px 6px;color:var(--copper-hi)}
  .qa ol{margin:8px 0 0 18px;color:var(--muted);font-size:12.8px;line-height:1.7}

  .modes-wrap{display:grid;grid-template-columns:1.1fr 1fr;gap:26px;align-items:start}
  .mode-note{border:1px solid var(--line);border-radius:16px;padding:22px;background:var(--surface)}
  .mode-note h4{font-size:14.5px;margin-bottom:8px;display:flex;gap:9px;align-items:center}
  .mode-note h4 .dot{width:9px;height:9px;border-radius:50%}
  .mode-note p{font-size:12.8px;color:var(--muted);margin-bottom:16px}
  .mode-note p:last-child{margin-bottom:0}
  table.valve-table,table.spec{width:100%;border-collapse:collapse;font-size:12.5px}
  table.valve-table th,table.spec th{font-family:'JetBrains Mono';font-size:10px;letter-spacing:.12em;text-transform:uppercase;color:var(--copper);text-align:left;padding:10px 12px;border-bottom:2px solid var(--copper-deep)}
  table.valve-table td,table.spec td{padding:9px 12px;border-bottom:1px solid var(--line-soft)}
  table.valve-table td:first-child{font-weight:600}
  .state-open{color:var(--ok);font-family:'JetBrains Mono';font-size:11px}
  .state-closed{color:var(--danger);font-family:'JetBrains Mono';font-size:11px}
  .spec-wrap{border:1px solid var(--line);border-radius:16px;overflow:hidden;background:var(--surface)}
  .spec-scroll{overflow-x:auto}
  table.spec{min-width:640px}
  table.spec tbody tr{transition:background .15s}
  table.spec tbody tr:nth-child(even){background:color-mix(in srgb,var(--surface2) 55%,transparent)}
  table.spec tbody tr:hover{background:rgba(217,142,74,.08)}
  table.spec td:nth-child(1),table.spec td:nth-child(3){font-family:'JetBrains Mono';color:var(--copper-hi);white-space:nowrap}
  table.spec td:nth-child(4){color:var(--muted);font-size:12px}
  .spec-note{padding:13px 16px;font-size:11.5px;color:var(--faint);border-top:1px solid var(--line-soft)}

  footer{margin-top:70px;border-top:1px solid var(--line-soft);padding:26px 24px 34px;position:relative}
  footer::before{content:"";position:absolute;top:-1px;left:0;right:0;height:2px;background:linear-gradient(90deg,transparent,var(--copper-deep),transparent)}
  .foot-inner{max-width:1240px;margin:0 auto;display:flex;gap:16px;align-items:center;justify-content:space-between;flex-wrap:wrap}
  .foot-inner p{font-size:11.5px;color:var(--faint);max-width:780px}
  .cu-badge{font-family:'Unbounded';font-weight:900;font-size:13px;color:var(--copper);border:1px solid var(--copper-deep);padding:8px 14px;border-radius:10px;letter-spacing:.08em}

  #tooltip{position:fixed;z-index:90;pointer-events:none;max-width:290px;background:color-mix(in srgb,var(--surface) 96%,transparent);border:1px solid var(--copper-deep);border-radius:12px;padding:11px 13px;box-shadow:0 14px 34px rgba(0,0,0,.45);opacity:0;transform:translateY(6px) scale(.97);transition:opacity .16s,transform .16s}
  #tooltip.show{opacity:1;transform:none}
  #tooltip .tt-title{font-weight:700;font-size:12.5px;margin-bottom:3px;color:var(--copper-hi)}
  #tooltip .tt-desc{font-size:11.5px;color:var(--muted);line-height:1.5}
  #tooltip .tt-state{font-family:'JetBrains Mono';font-size:10.5px;margin-top:6px}
  #tooltip .tt-hint{font-size:10px;color:var(--faint);margin-top:4px}
  #toasts{position:fixed;right:18px;bottom:18px;z-index:95;display:flex;flex-direction:column;gap:9px;max-width:min(360px,calc(100vw - 36px))}
  .toast{border:1px solid var(--line);border-left:4px solid var(--copper);border-radius:12px;background:color-mix(in srgb,var(--surface) 96%,transparent);padding:12px 15px;font-size:12.5px;box-shadow:0 14px 34px rgba(0,0,0,.45);animation:toastIn .4s cubic-bezier(.2,.9,.3,1.3) both}
  .toast.ok{border-left-color:var(--ok)}.toast.warn{border-left-color:var(--warn)}.toast.danger{border-left-color:var(--danger)}.toast.info{border-left-color:var(--cold)}
  .toast.out{animation:toastOut .3s forwards}
  @keyframes toastIn{from{opacity:0;transform:translateX(40px)}to{opacity:1;transform:none}}
  @keyframes toastOut{to{opacity:0;transform:translateX(40px)}}

  @media (max-width:1120px){
    .app{grid-template-columns:1fr;grid-template-rows:auto auto auto;height:auto}
    .stage{grid-column:1;grid-row:1;height:70vh;min-height:480px}
    .legend{grid-row:2}
    .panel{grid-column:1;grid-row:3;max-height:none;overflow:visible}
    .modes-wrap,.qa{grid-template-columns:1fr}
  }
  @media (max-width:820px){
    nav{display:none}
    .hchip.optional{display:none}
    .brand-sub{display:none}
    .content-section{padding:48px 16px 6px}
    .stage{height:74vh;min-height:440px}
    .hint{max-width:60%;font-size:9px}
  }
  @media (max-width:480px){
    .brand-title{font-size:13px}
    .hchip{padding:5px 8px;font-size:10px}
    .stage-top{right:56px}
    .stage{height:78vh}
  }
  @media (prefers-reduced-motion:reduce){
    *,*::before,*::after{animation-duration:.01ms !important;transition-duration:.01ms !important}
  }
</style>
</head>
<body>

<header>
  <div class="brand">
    <svg width="30" height="30" viewBox="0 0 30 30" fill="none" aria-hidden="true">
      <path d="M4 26 L4 16" stroke="#F2F5F7" stroke-width="6" stroke-linecap="round"/>
      <path d="M4 16 L4 13 Q4 7 10 7 L26 7" stroke="#B26E33" stroke-width="7" stroke-linecap="round"/>
      <path d="M4 16 L4 13 Q4 7 10 7 L26 7" stroke="#F2C08A" stroke-width="2.4" stroke-linecap="round" opacity=".8"/>
      <rect x="1" y="14" width="7" height="4" rx="1.4" fill="#E3B34F"/>
      <rect x="24" y="3" width="4" height="8" rx="1.4" fill="#E3B34F"/>
    </svg>
    <div>
      <div class="brand-title">МЕДНАЯ <em>РАЗВОДКА</em></div>
      <div class="brand-sub">PPR ввод · Cu работа · FAR · ред. 6</div>
    </div>
  </div>
  <nav aria-label="Разделы">
    <a href="#scheme" class="active">Схема</a>
    <a href="#additions">Дополнения</a>
    <a href="#qa">Вопросы</a>
    <a href="#deploy">Развёртывание</a>
    <a href="#spec">Спецификация</a>
  </nav>
  <div class="head-chips">
    <div class="hchip" title="Суммарный водоразбор"><span class="dot" style="background:var(--ok)"></span><b id="chipFlow">0.0</b>&nbsp;л/мин</div>
    <div class="hchip optional" title="Источник горячей воды"><span class="dot" id="chipSourceDot" style="background:var(--hot)"></span><b id="chipSource">стояк ГВС</b></div>
    <div class="hchip optional" title="Температура бойлера"><span class="dot" style="background:var(--warn)"></span><b id="chipTemp">61°</b></div>
    <button class="icon-btn" id="btnTheme" title="Сменить тему" aria-label="Сменить тему">◐</button>
  </div>
</header>

<main>
  <section class="app" id="scheme">
    <div class="stage" id="stage">
      <svg id="scene" viewBox="0 0 1560 1000" preserveAspectRatio="xMidYMid meet" role="img" aria-label="Интерактивная схема водоснабжения со свободной перестановкой приборов"></svg>
      <div class="stage-top">
        <div class="mode-badge"><span class="pulse" id="modePulse"></span><span id="modeBadge">РЕЖИМ: СТОЯК ГВС</span></div>
        <div class="edit-badge">✥ ПЕРЕСТАНОВКА · тяните прибор в любое место</div>
        <div id="warnings" style="display:flex;flex-wrap:wrap;gap:8px"></div>
      </div>
      <div class="zoombar">
        <button id="btnZoomIn" title="Приблизить">+</button>
        <button id="btnZoomOut" title="Отдалить">−</button>
        <button id="btnZoomFit" title="Вся схема (F / двойной тап)">⛶</button>
      </div>
      <div class="hint" id="stageHint"></div>
    </div>

    <div class="legend" id="legend" aria-label="Условные обозначения"></div>

    <aside class="panel" aria-label="Панель управления">
      <div class="panel-title">ПУЛЬТ СХЕМЫ</div>
      <div class="panel-sub">Все изменения применяются мгновенно</div>

      <div class="pgroup">
        <div class="pgroup-head">Источник ГВС</div>
        <div class="segmented" role="group" aria-label="Источник горячей воды">
          <button id="btnSrcRiser" aria-pressed="true">Стояк ГВС<small>городская горячая</small></button>
          <button id="btnSrcBoiler" aria-pressed="false">Бойлер<small>отключение ГВС</small></button>
        </div>
        <div class="switch-row"><span class="sw-label">Кран ввода ГВС<span class="sw-note">существующий · до счётчика</span></span><label class="switch"><input type="checkbox" id="swValveHot" checked><span class="track"></span><span class="knob"></span></label></div>
        <div class="switch-row"><span class="sw-label">Кран ввода ХВС<span class="sw-note">питает холодное + бойлер</span></span><label class="switch"><input type="checkbox" id="swValveCold" checked><span class="track"></span><span class="knob"></span></label></div>
        <div class="switch-row"><span class="sw-label">Байпас бойлера<span class="sw-note">опция · норм. закрыт</span></span><label class="switch"><input type="checkbox" id="swBypass"><span class="track"></span><span class="knob"></span></label></div>
        <div class="switch-row hidden" id="rowBypassValve"><span class="sw-label" style="color:var(--warn)">Кран байпаса<span class="sw-note">открыть = ХВС в ГВС</span></span><label class="switch"><input type="checkbox" id="swBypassValve"><span class="track"></span><span class="knob"></span></label></div>
      </div>

      <div class="pgroup">
        <div class="pgroup-head">Приборы · водоразбор</div>
        <div class="fixture-grid" id="fixtureGrid"></div>
      </div>

      <div class="pgroup">
        <div class="pgroup-head">Свободная перестановка</div>
        <div class="switch-row"><span class="sw-label">Режим редактирования<span class="sw-note">тяните прибор в любое место чертежа</span></span><label class="switch"><input type="checkbox" id="swEditMode"><span class="track"></span><span class="knob"></span></label></div>
        <div class="btn-grid"><button class="btn warnbtn" id="btnResetLayout" style="grid-column:1/-1">⟲ Сброс позиций приборов</button></div>
        <div class="panel-foot">Трубы и обратные клапаны душа перестраиваются автоматически при переносе: ортогональные трассы, сетка 8 px, хопы на пересечениях, клапаны смотрят по потоку. Приборы можно ставить где угодно в пределах листа.</div>
      </div>

      <div class="pgroup">
        <div class="pgroup-head">Параметры</div>
        <div class="slider-row"><div class="slider-head"><label for="rngPressure">Давление в стояке</label><output id="valPressure">4.5 бар</output></div><input type="range" id="rngPressure" min="2" max="8" step="0.1" value="4.5"></div>
        <div class="slider-row"><div class="slider-head"><label for="rngTemp">Температура бойлера</label><output id="valTemp">60 °C</output></div><input type="range" id="rngTemp" min="40" max="75" step="1" value="60"></div>
        <div class="slider-row"><div class="slider-head"><label for="rngSpeed">Скорость потока</label><output id="valSpeed">×1.0</output></div><input type="range" id="rngSpeed" min="0.2" max="2.5" step="0.1" value="1"></div>
        <div class="slider-row"><div class="slider-head"><label for="rngDensity">Плотность частиц</label><output id="valDensity">×1.0</output></div><input type="range" id="rngDensity" min="0.3" max="2" step="0.1" value="1"></div>
        <div class="slider-row"><div class="slider-head"><label for="rngWidth">Диаметр труб</label><output id="valWidth">9 мм</output></div><input type="range" id="rngWidth" min="6" max="14" step="1" value="9"></div>
      </div>

      <div class="pgroup">
        <div class="pgroup-head">Оснащение и вид</div>
        <div class="switch-row"><span class="sw-label">Фильтры тонкой очистки<span class="sw-note">латунь · 100 мкм · после счётчиков</span></span><label class="switch"><input type="checkbox" id="swFineFilters" checked><span class="track"></span><span class="knob"></span></label></div>
        <div class="switch-row"><span class="sw-label">Цветная схема труб<span class="sw-note">ГВС красные · ХВС синие</span></span><label class="switch"><input type="checkbox" id="swColorPipes"><span class="track"></span><span class="knob"></span></label></div>
        <div class="switch-row"><span class="sw-label">Редукторы давления<span class="sw-note">после счётчиков · 3.5 бар</span></span><label class="switch"><input type="checkbox" id="swReducers" checked><span class="track"></span><span class="knob"></span></label></div>
        <div class="switch-row"><span class="sw-label">Подписи элементов</span><label class="switch"><input type="checkbox" id="swLabels" checked><span class="track"></span><span class="knob"></span></label></div>
        <div class="switch-row"><span class="sw-label">Сетка чертежа</span><label class="switch"><input type="checkbox" id="swGrid" checked><span class="track"></span><span class="knob"></span></label></div>
        <div class="switch-row"><span class="sw-label">Бумажная тема</span><label class="switch"><input type="checkbox" id="swPaper"><span class="track"></span><span class="knob"></span></label></div>
      </div>

      <div class="pgroup">
        <div class="pgroup-head">Действия</div>
        <div class="btn-grid">
          <button class="btn primary" id="btnReplay">✦ Перерисовать <span class="kbd">R</span></button>
          <button class="btn" id="btnRandom">🎲 Случайный водоразбор</button>
          <button class="btn" id="btnReset">⟲ Сброс всего</button>
          <button class="btn" id="btnExportSvg">⬇ SVG</button>
          <button class="btn" id="btnExportPng">⬇ PNG ×2</button>
        </div>
        <div class="panel-foot"><b>Ред. 6:</b> клапаны душа едут с прибором и смотрят по потоку; свободная перестановка по всему листу; клик ЛКМ по приборам работает; мобильная версия открывается в читаемом масштабе.</div>
      </div>
    </aside>
  </section>

  <section class="content-section" id="additions">
    <div class="sec-kicker">// наша зона — от счётчиков и дальше</div>
    <h2 class="sec-title">Что добавлено и уточнено</h2>
    <p class="sec-lead">Коллекторы FAR на уровне колена, ванна и раковина выше. После счётчиков — ОК, редукторы и латунные фильтры 100 мкм. Перестановка теперь свободная: прибор можно поставить в любое место листа, трассы и клапаны перестроятся сами.</p>
    <div class="cards" id="cards"></div>
  </section>

  <section class="content-section" id="qa">
    <div class="sec-kicker">// вопросы по гидравлике</div>
    <h2 class="sec-title">Обратные клапаны на гигиеническом душе</h2>
    <div class="qa">
      <div class="card reveal"><div class="card-num">Q1 /</div><h3>Куда должен смотреть клапан ГВС на входе в душ?</h3>
        <p>По потоку — <b>в смеситель</b>. На подводке сверху треугольник смотрит вниз, на подводке снизу — вверх. В прошлой редакции горячий клапан был развёрнут против потока — исправлено: теперь направление вычисляется автоматически от того, с какой стороны труба подходит к прибору, и клапан всегда пропускает воду в душ, а не обратно.</p><span class="tag">ИСПРАВЛЕНО</span></div>
      <div class="card reveal"><div class="card-num">Q2 /</div><h3>Зачем дублировать, если ОК уже после счётчиков?</h3>
        <p>У них разные задачи. Клапаны <b>после счётчиков</b> защищают домовую сеть и стояк от обратного потока и требуются правилами учёта. Пара ОК <b>на самом душе</b> защищает от перетока между ГВС и ХВС через смеситель: когда лейка с кнопкой закрыта, а смеситель открыт, высокое давление горячей полезет в холодную ветку. Это происходит <b>ниже</b> счётчиковых клапанов, поэтому они его не видят. Без местных ОК из «холодного» крана пойдёт тёплая и будет крутить счётчик. Обе пары нужны.</p><span class="tag">РАЗНЫЕ ЗАДАЧИ</span></div>
    </div>
  </section>

  <section class="content-section" id="deploy">
    <div class="sec-kicker">// открыть с любого устройства</div>
    <h2 class="sec-title">Бесплатное развёртывание без сервера</h2>
    <p class="sec-lead">Это один статический файл <code style="font-family:'JetBrains Mono';color:var(--copper-hi)">index.html</code> — сервер не нужен. Любой бесплатный статический хостинг даст ссылку, которая открывается с телефона, планшета и компьютера.</p>
    <div class="qa">
      <div class="card reveal"><div class="card-num">01 /</div><h3>Netlify Drop — быстрее всего</h3>
        <ol><li>Откройте <code>app.netlify.com/drop</code>.</li><li>Перетащите папку с <code>index.html</code>.</li><li>Получите ссылку вида <code>…netlify.app</code> — готово, открывается с любого устройства.</li></ol><span class="tag">БЕЗ СБОРКИ</span></div>
      <div class="card reveal"><div class="card-num">02 /</div><h3>GitHub Pages</h3>
        <ol><li>Создайте репозиторий, положите <code>index.html</code>.</li><li>Settings → Pages → Deploy from branch (main, root).</li><li>Ссылка <code>username.github.io/repo</code>.</li></ol><span class="tag">БЕСПЛАТНО</span></div>
      <div class="card reveal"><div class="card-num">03 /</div><h3>Cloudflare Pages / Vercel</h3>
        <ol><li>Подключите репозиторий.</li><li>Framework: none, output: пусто.</li><li>Автоматический HTTPS и глобальный CDN.</li></ol><span class="tag">CDN</span></div>
      <div class="card reveal"><div class="card-num">04 /</div><h3>Локально в одной Wi‑Fi сети</h3>
        <ol><li>В папке с файлом: <code>python3 -m http.server 8000</code>.</li><li>На телефоне: <code>http://IP-компьютера:8000</code>.</li></ol><span class="tag">БЕЗ ИНТЕРНЕТА</span></div>
    </div>
  </section>

  <section class="content-section" id="modes">
    <div class="sec-kicker">// логика кранов</div>
    <h2 class="sec-title">Два режима горячей воды</h2>
    <div class="modes-wrap">
      <div class="mode-note reveal">
        <h4><span class="dot" style="background:var(--hot)"></span>Режим «Стояк ГВС»</h4>
        <p>Горячая вода из PPR-стояка через существующие кран, фильтр, счётчик, затем по меди через ОК, редуктор и фильтр 100 мкм в торец коллектора ГВС. Краны бойлера закрыты.</p>
        <h4><span class="dot" style="background:var(--warn)"></span>Режим «Бойлер»</h4>
        <p>Кран ГВС закрывается. ХВС после счётчика через ОК и ПК поднимается в бак (оба подвода снизу), греется и выходит в торец коллектора ГВС. Счётчик ГВС стоит.</p>
        <h4><span class="dot" style="background:var(--far-green)"></span>Коллекторы FAR</h4>
        <p>Зелёная окантовка маховиков у обоих; диск ГВС красный, ХВС синий. Отводы вниз; поворот на 90° закрывает ветку.</p>
      </div>
      <div class="spec-wrap reveal">
        <div class="spec-scroll">
        <table class="valve-table">
          <thead><tr><th>Кран</th><th>Стояк ГВС</th><th>Бойлер</th></tr></thead>
          <tbody>
            <tr><td>Ввод ГВС</td><td class="state-open">открыт</td><td class="state-closed">закрыт</td></tr>
            <tr><td>Ввод ХВС</td><td class="state-open">открыт</td><td class="state-open">открыт</td></tr>
            <tr><td>Вход бойлера</td><td class="state-closed">закрыт</td><td class="state-open">открыт</td></tr>
            <tr><td>Выход бойлера</td><td class="state-closed">закрыт</td><td class="state-open">открыт</td></tr>
            <tr><td>Байпас</td><td class="state-closed">закрыт</td><td class="state-closed">закрыт</td></tr>
          </tbody>
        </table>
        </div>
        <div class="spec-note">ОК после счётчиков — всегда. Фильтры 100 мкм и редукторы — тумблеры.</div>
      </div>
    </div>
  </section>

  <section class="content-section" id="spec">
    <div class="sec-kicker">// ведомость материалов</div>
    <h2 class="sec-title">Спецификация узлов</h2>
    <div class="spec-wrap reveal">
      <div class="spec-scroll">
      <table class="spec">
        <thead><tr><th>№</th><th>Наименование</th><th>Кол-во</th><th>Примечание</th></tr></thead>
        <tbody id="specBody"></tbody>
      </table>
      </div>
      <div class="spec-note">Схема условная и интерактивная — не заменяет рабочий проект. Монтаж по СП 30.13330.</div>
    </div>
  </section>
</main>

<footer>
  <div class="foot-inner">
    <p>Ред. 6: свободная перестановка приборов с автопрокладкой и переносом клапанов; клапаны душа по потоку; клик ЛКМ исправлен; мобильный читаемый масштаб; бесплатный деплой. Экспорт сохраняет текущее состояние и позиции.</p>
    <div class="cu-badge">PPR → Cu · FAR · 2026</div>
  </div>
</footer>

<div id="tooltip" role="tooltip"></div>
<div id="toasts" aria-live="polite"></div>

<script>
(function(){
'use strict';
const SCENE_W=1560, SCENE_H=1000;
const prefersReducedMotion=window.matchMedia('(prefers-reduced-motion: reduce)').matches;
const defaultState=()=>({hotSource:'riser',valves:{hotMain:true,coldMain:true,boilerIn:true,boilerOut:true,bypass:false},fixtures:{sink:true,bath:false,washer:false,hyg:false,toilet:false},pressure:4.5,boilerTarget:60,flowSpeed:prefersReducedMotion?0.5:1,density:1,pipeWidth:9,reducers:true,fineFilters:true,bypassShown:false,labels:true,grid:true,paper:false,colorPipes:false,editMode:false});
let state=defaultState();
const sim={boilerTemp:61,tubLevel:0.15,tankLevel:0.35,toiletPhase:'idle',washerCycle:0,washerPhase:'off',drumAngle:0,drumSpeed:0,washerWater:0,hotLiters:0,coldLiters:0,hotImpeller:0,coldImpeller:0,meterHotBase:124.382,meterColdBase:87.614,uiTimer:0};
const FIXTURE_META={sink:{name:'Раковина',hot:3,cold:3,icon:'sink'},bath:{name:'Ванна',hot:6,cold:6,icon:'bath'},washer:{name:'Стиральная машина',hot:0,cold:8,icon:'washer'},hyg:{name:'Гигиенический душ',hot:3,cold:3,icon:'hyg'},toilet:{name:'Унитаз',hot:0,cold:6,icon:'toilet'}};
const layout={bath:{dx:0,dy:0},sink:{dx:0,dy:0},washer:{dx:0,dy:0},hyg:{dx:0,dy:0},toilet:{dx:0,dy:0}};
const BBOX={bath:[54,142,206,368],sink:[256,142,426,272],washer:[1026,812,1154,924],hyg:[1294,626,1392,738],toilet:[1424,654,1538,800]};
const HOT='#FF6A3D', COLD='#38A6FF';
const GVS_PORTS=[640,730,810], HVS_PORTS=[600,680,770,850,920];
const LANES={bathHot:538,bathCold:560,sinkHot:582,sinkCold:604,washer:626,hygHot:648,hygCold:670,toilet:692};

const STATIC_CORNERS={
  riserHot:[[1210,860],[1210,670]], riserCold:[[1250,860],[1250,740]],
  hotChain:[[1210,720],[694,720]], coldChain:[[1250,776],[694,776]],
  feedHot:[[694,720],[470,720],[470,380],[570,380]],
  feedCold:[[694,776],[435,776],[435,480],[570,480]],
  boilerFeed:[[950,480],[1075,480],[1075,330],[1020,330],[1020,290]],
  boilerOut:[[920,290],[920,320],[1005,320],[1005,380],[950,380]],
  bypass:[[1075,450],[1105,450],[1105,56],[850,56],[850,320],[920,320]]
};
const FIX_GEOM={
  bath:{hotX:118,coldX:142,top:150,bot:182,cy:166},
  sink:{hotX:330,coldX:350,top:150,bot:182,cy:166},
  washer:{hotX:1090,coldX:1090,top:820,bot:920,cy:870},
  hyg:{hotX:1347,coldX:1323,top:700,bot:726,cy:713},
  toilet:{hotX:1480,coldX:1480,top:660,bot:796,cy:728}
};
function anchorY(fx,lane){const g=FIX_GEOM[fx],d=layout[fx];return (lane < g.cy+d.dy)? g.top+d.dy : g.bot+d.dy;}
function routeCorners(){
  const b=layout.bath,s=layout.sink,w=layout.washer,h=layout.hyg,t=layout.toilet;
  const r={};
  r.bathHot=[[640,416],[640,LANES.bathHot],[118+b.dx,LANES.bathHot],[118+b.dx,anchorY('bath',LANES.bathHot)]];
  r.bathCold=[[600,516],[600,LANES.bathCold],[142+b.dx,LANES.bathCold],[142+b.dx,anchorY('bath',LANES.bathCold)]];
  r.sinkHot=[[730,416],[730,LANES.sinkHot],[330+s.dx,LANES.sinkHot],[330+s.dx,anchorY('sink',LANES.sinkHot)]];
  r.sinkCold=[[680,516],[680,LANES.sinkCold],[350+s.dx,LANES.sinkCold],[350+s.dx,anchorY('sink',LANES.sinkCold)]];
  r.washer=[[770,516],[770,LANES.washer],[1090+w.dx,LANES.washer],[1090+w.dx,anchorY('washer',LANES.washer)]];
  r.hygHot=[[810,416],[810,LANES.hygHot],[1347+h.dx,LANES.hygHot],[1347+h.dx,anchorY('hyg',LANES.hygHot)]];
  r.hygCold=[[850,516],[850,LANES.hygCold],[1323+h.dx,LANES.hygCold],[1323+h.dx,anchorY('hyg',LANES.hygCold)]];
  r.toilet=[[920,516],[920,LANES.toilet],[1480+t.dx,LANES.toilet],[1480+t.dx,anchorY('toilet',LANES.toilet)]];
  return r;
}
const SEG_META={riserHot:{kind:'hot',mult:1.4,order:0,mat:'ppr'},riserCold:{kind:'cold',mult:1.4,order:1,mat:'ppr'},hotChain:{kind:'hot',mult:1.25,order:2,mat:'ppr'},coldChain:{kind:'cold',mult:1.25,order:3,mat:'ppr'},feedHot:{kind:'hot',mult:1.1,order:4,mat:'cu'},feedCold:{kind:'cold',mult:1.1,order:5,mat:'cu'},boilerFeed:{kind:'cold',mult:1,order:6,mat:'cu'},boilerOut:{kind:'hot',mult:1,order:7,mat:'cu'},bypass:{kind:'cold',mult:0.9,order:16,mat:'cu'},sinkHot:{kind:'hot',mult:1,order:8,mat:'cu'},sinkCold:{kind:'cold',mult:1,order:9,mat:'cu'},bathHot:{kind:'hot',mult:1,order:10,mat:'cu'},bathCold:{kind:'cold',mult:1,order:11,mat:'cu'},washer:{kind:'cold',mult:1,order:12,mat:'cu'},hygHot:{kind:'hot',mult:1,order:13,mat:'cu'},hygCold:{kind:'cold',mult:1,order:14,mat:'cu'},toilet:{kind:'cold',mult:1,order:15,mat:'cu'}};
const DYNAMIC_KEYS=['hotChain','coldChain','bathHot','bathCold','sinkHot','sinkCold','washer','hygHot','hygCold','toilet'];
const GVS_DROP_KEYS=['bathHot','sinkHot','hygHot'];

function emitPath(corners,hopsByEdge){
  const radius=6;let d='M'+corners[0][0]+','+corners[0][1];
  for(let i=1;i<corners.length;i++){
    const prev=corners[i-1],cur=corners[i];
    const horizontal=Math.abs(cur[1]-prev[1])<0.01;
    const hops=hopsByEdge[i];
    if(hops&&hops.length){
      if(horizontal){const dir=cur[0]>prev[0]?1:-1;hops.slice().sort((a,b)=>(a-b)*dir).forEach(hx=>{d+=' L'+(hx-6*dir)+','+cur[1];d+=' Q'+hx+','+(cur[1]-7)+' '+(hx+6*dir)+','+cur[1];});}
      else{const dir=cur[1]>prev[1]?1:-1;hops.slice().sort((a,b)=>(a-b)*dir).forEach(hy=>{d+=' L'+cur[0]+','+(hy-6*dir);d+=' Q'+(cur[0]+10)+','+hy+' '+cur[0]+','+(hy+6*dir);});}
    }
    if(i<corners.length-1){const next=corners[i+1];
      const inDx=Math.sign(cur[0]-prev[0]),inDy=Math.sign(cur[1]-prev[1]);
      const outDx=Math.sign(next[0]-cur[0]),outDy=Math.sign(next[1]-cur[1]);
      d+=' L'+(cur[0]-inDx*radius)+','+(cur[1]-inDy*radius);
      d+=' Q'+cur[0]+','+cur[1]+' '+(cur[0]+outDx*radius)+','+(cur[1]+outDy*radius);
    } else d+=' L'+cur[0]+','+cur[1];
  }
  return d;
}
function computeAllPaths(){
  const routes=routeCorners();const all={};
  Object.keys(STATIC_CORNERS).forEach(k=>all[k]=STATIC_CORNERS[k]);
  Object.keys(routes).forEach(k=>all[k]=routes[k]);
  const result={};
  Object.keys(all).forEach(key=>{
    const corners=all[key];const hopsByEdge={};
    for(let i=1;i<corners.length;i++){
      const prev=corners[i-1],cur=corners[i];
      const horizontal=Math.abs(cur[1]-prev[1])<0.01;
      const hops=[];
      if(horizontal){
        const y=cur[1],x1=Math.min(prev[0],cur[0]),x2=Math.max(prev[0],cur[0]);
        Object.keys(all).forEach(ok=>{const o=all[ok];
          for(let j=1;j<o.length;j++){const a=o[j-1],b=o[j];
            if(Math.abs(b[0]-a[0])>0.01)continue;
            const x=b[0],vy1=Math.min(a[1],b[1]),vy2=Math.max(a[1],b[1]);
            if(x>x1+14&&x<x2-14&&y>vy1+2&&y<vy2-2)hops.push(x);
          }});
      }
      if(hops.length)hopsByEdge[i]=hops;
    }
    if(GVS_DROP_KEYS.indexOf(key)>=0){ // manual hop over HVS bar on the port drop
      const e=1;const arr=hopsByEdge[e]||[];arr.push(480);hopsByEdge[e]=arr;
    }
    result[key]=emitPath(corners,hopsByEdge);
  });
  return result;
}

/* ---- builders ---- */
function valveSVG(cx,cy,action,vert,scale,tip){const s=scale||1;return '<g class="device valve" data-action="'+action+'" data-tip="'+tip+'" data-vertical="'+(vert?1:0)+'"><circle cx="'+cx+'" cy="'+cy+'" r="'+16*s+'" fill="transparent" class="hit"/><circle cx="'+cx+'" cy="'+cy+'" r="'+10*s+'" fill="url(#brassGrad)" stroke="#3A2410" stroke-width="2"/><circle cx="'+cx+'" cy="'+cy+'" r="'+3.4*s+'" class="valve-dot" fill="#3DDC97" stroke="#123322" stroke-width="1"/><g class="lever" style="transform-origin:'+cx+'px '+cy+'px"><rect x="'+(cx-2.75*s)+'" y="'+(cy-21*s)+'" width="'+5.5*s+'" height="'+(19*s)+'" rx="'+2.4*s+'" fill="url(#leverGrad)" stroke="#3A2410" stroke-width="1.4"/><circle cx="'+cx+'" cy="'+(cy-21*s)+'" r="'+4*s+'" fill="#D98E4A" stroke="#3A2410" stroke-width="1.4"/></g></g>';}
function farHandwheelSVG(cx,cy,ring,action,tip,isCold){const disc=isCold?'url(#blueDiscGrad)':'url(#redDiscGrad)';const ds=isCold?'#12508F':'#7A1410';return '<g class="device valve far-valve" data-action="'+action+'" data-tip="'+tip+'" data-vertical="0"><circle cx="'+cx+'" cy="'+cy+'" r="22" fill="transparent" class="hit"/><circle cx="'+cx+'" cy="'+cy+'" r="20.5" fill="none" stroke="'+ring+'" stroke-width="2.2" opacity=".9"/><circle cx="'+cx+'" cy="'+cy+'" r="17" fill="url(#greenGrad)" stroke="#0E4A1C" stroke-width="1.6"/><circle cx="'+cx+'" cy="'+cy+'" r="17" fill="none" stroke="#0B3D17" stroke-width="3.4" stroke-dasharray="2.6 2.3" opacity=".8"/><circle cx="'+cx+'" cy="'+cy+'" r="10.5" fill="'+disc+'" stroke="'+ds+'" stroke-width="1.2"/><text x="'+cx+'" y="'+(cy-3.2)+'" text-anchor="middle" font-size="5.4" font-weight="700" fill="#FFF">FAR</text><g class="lever" style="transform-origin:'+cx+'px '+cy+'px"><rect x="'+(cx-8)+'" y="'+(cy+1)+'" width="16" height="3.4" rx="1.7" fill="#E8ECEF" stroke="#8A939E" stroke-width=".8"/></g><circle cx="'+cx+'" cy="'+cy+'" r="2.4" class="valve-dot" fill="#3DDC97" stroke="#123322" stroke-width=".8"/></g>';}
function filterSVG(cx,cy,tip){return '<g class="device" data-tip="'+tip+'"><rect x="'+(cx-25)+'" y="'+(cy-11)+'" width="50" height="22" rx="7" fill="url(#brassGrad)" stroke="#3A2410" stroke-width="2"/><g transform="rotate(-45 '+cx+' '+cy+')"><rect x="'+(cx-7.5)+'" y="'+(cy+4)+'" width="15" height="24" rx="4" fill="url(#brassGrad)" stroke="#3A2410" stroke-width="2"/><rect x="'+(cx-10.5)+'" y="'+(cy+26)+'" width="21" height="8" rx="2.5" fill="#E3B34F" stroke="#3A2410" stroke-width="1.6"/></g><circle cx="'+cx+'" cy="'+cy+'" r="14" fill="transparent" class="hit"/></g>';}
function fineFilterSVG(cx,cy){let mesh='';for(let i=0;i<5;i++){const mx=cx-8+i*4;mesh+='<line x1="'+mx+'" y1="'+(cy+13)+'" x2="'+mx+'" y2="'+(cy+27)+'" stroke="#2A1808" stroke-width="1"/>';}mesh+='<line x1="'+(cx-10)+'" y1="'+(cy+17)+'" x2="'+(cx+10)+'" y2="'+(cy+17)+'" stroke="#2A1808" stroke-width="1"/><line x1="'+(cx-10)+'" y1="'+(cy+23)+'" x2="'+(cx+10)+'" y2="'+(cy+23)+'" stroke="#2A1808" stroke-width="1"/>';return '<g class="device" data-tip="fine"><rect x="'+(cx-22)+'" y="'+(cy-10)+'" width="44" height="20" rx="6" fill="url(#brassGrad)" stroke="#3A2410" stroke-width="2"/><rect x="'+(cx-12)+'" y="'+(cy-6)+'" width="24" height="12" rx="2" fill="#1A2430" stroke="#3A2410" stroke-width="1"/><path d="M'+(cx-10)+','+(cy-4)+' l8,8 m0,-8 l-8,8 m12,-8 l8,8 m0,-8 l-8,8" stroke="#8FA3B8" stroke-width="1" fill="none"/><rect x="'+(cx-12)+'" y="'+(cy+10)+'" width="24" height="20" rx="4" fill="url(#brassGrad)" stroke="#3A2410" stroke-width="1.8"/>'+mesh+'<line x1="'+(cx-12)+'" y1="'+(cy+30)+'" x2="'+(cx+12)+'" y2="'+(cy+30)+'" stroke="#3A2410" stroke-width="1.6"/><line x1="'+cx+'" y1="'+(cy+30)+'" x2="'+cx+'" y2="'+(cy+38)+'" stroke="#B26E33" stroke-width="3.4" stroke-linecap="round"/><rect x="'+(cx-5)+'" y="'+(cy+36)+'" width="10" height="4" rx="2" fill="#E3B34F" stroke="#3A2410" stroke-width="1"/><circle cx="'+cx+'" cy="'+(cy+8)+'" r="24" fill="transparent" class="hit"/></g>';}
function meterSVG(cx,cy,kind,id){const ring=kind==='hot'?HOT:COLD;return '<g class="device" data-tip="meter-'+kind+'"><circle cx="'+cx+'" cy="'+cy+'" r="21" fill="url(#steelGrad)" stroke="#2A333E" stroke-width="2"/><circle cx="'+cx+'" cy="'+cy+'" r="21" fill="none" stroke="'+ring+'" stroke-width="3" opacity=".9"/><circle cx="'+cx+'" cy="'+cy+'" r="16" fill="var(--sMeterFace,#0B1626)" stroke="#2A333E" stroke-width="1"/><text id="'+id+'Digits" class="mono" x="'+cx+'" y="'+(cy-2)+'" text-anchor="middle" font-size="7.4" fill="var(--sInk,#EAF1F9)" font-weight="700">0000.000</text><text class="lbl" x="'+cx+'" y="'+(cy+5.5)+'" text-anchor="middle" font-size="5.4" fill="var(--sMuted,#93A9C4)">м³</text><g id="'+id+'Impeller"><path d="M'+(cx-5)+','+(cy+10.5)+' L'+(cx+5)+','+(cy+10.5)+' M'+cx+','+(cy+5.5)+' L'+cx+','+(cy+15.5)+'" stroke="'+ring+'" stroke-width="1.8" stroke-linecap="round"/></g><circle cx="'+cx+'" cy="'+cy+'" r="21" fill="transparent" class="hit"/></g>';}
function checkSymbol(){return '<circle r="11" fill="url(#brassGrad)" stroke="#3A2410" stroke-width="2"/><path d="M-5,-5.5 L4,0 L-5,5.5 Z" fill="#2A1808"/><line x1="5.5" y1="-6" x2="5.5" y2="6" stroke="#2A1808" stroke-width="2.4"/>';}
function checkSVG(cx,cy,ang,tip){return '<g class="device" data-tip="'+tip+'" transform="rotate('+ang+' '+cx+' '+cy+')"><g transform="translate('+cx+' '+cy+')">'+checkSymbol()+'</g><circle cx="'+cx+'" cy="'+cy+'" r="13" fill="transparent" class="hit"/></g>';}
function reducerSVG(cx,cy,kind){const nid=kind==='hot'?'needleHot':'needleCold';const gx=cx+22,gy=cy+22;return '<g class="device" data-action="reducers:toggle" data-tip="reducer"><rect x="'+(cx-19)+'" y="'+(cy-10)+'" width="38" height="20" rx="6" fill="url(#brassGrad)" stroke="#3A2410" stroke-width="2"/><path d="M'+(cx-13)+','+(cy+10)+' Q'+cx+','+(cy+30)+' '+(cx+13)+','+(cy+10)+' Z" fill="url(#steelGrad)" stroke="#2A333E" stroke-width="2"/><rect x="'+(cx-2.5)+'" y="'+(cy+26)+'" width="5" height="8" rx="2" fill="#E3B34F" stroke="#3A2410" stroke-width="1.2"/><circle cx="'+gx+'" cy="'+gy+'" r="9" fill="var(--sMeterFace,#0B1626)" stroke="#2A333E" stroke-width="2"/><line id="'+nid+'" x1="'+gx+'" y1="'+gy+'" x2="'+gx+'" y2="'+(gy-7)+'" stroke="'+(kind==='hot'?HOT:COLD)+'" stroke-width="2" stroke-linecap="round"/><circle cx="'+gx+'" cy="'+gy+'" r="1.8" fill="#E3B34F"/><text class="lbl" x="'+(cx-24)+'" y="'+(cy+26)+'" text-anchor="end" font-size="9" fill="var(--sMuted,#93A9C4)">редуктор</text><circle cx="'+cx+'" cy="'+(cy+8)+'" r="24" fill="transparent" class="hit"/></g>';}
function safetySVG(cx,cy){return '<g class="device" data-tip="safety"><rect x="'+(cx-9)+'" y="'+(cy-9)+'" width="18" height="18" rx="4" fill="url(#brassGrad)" stroke="#3A2410" stroke-width="2"/><path d="M'+(cx+9)+','+cy+' L'+(cx+20)+','+cy+' L'+(cx+26)+','+(cy+8)+'" fill="none" stroke="#B26E33" stroke-width="4" stroke-linecap="round"/><text class="lbl" x="'+(cx-14)+'" y="'+(cy+4)+'" text-anchor="end" font-size="9" fill="var(--sMuted,#93A9C4)">ПК 6 бар</text><circle cx="'+cx+'" cy="'+cy+'" r="14" fill="transparent" class="hit"/></g>';}
function collectorSVG(yBar,kind,ports,farX){const ring=kind==='hot'?HOT:COLD;const isCold=kind==='cold';let stubs='';ports.forEach(px=>{stubs+='<rect x="'+(px-6)+'" y="'+(yBar+18)+'" width="12" height="18" rx="2" fill="url(#nickelGrad)" stroke="#4A5560" stroke-width="1.6"/><line x1="'+(px-6)+'" y1="'+(yBar+23)+'" x2="'+(px+6)+'" y2="'+(yBar+23)+'" stroke="#8A939E"/><line x1="'+(px-6)+'" y1="'+(yBar+28)+'" x2="'+(px+6)+'" y2="'+(yBar+28)+'" stroke="#8A939E"/><line x1="'+(px-6)+'" y1="'+(yBar+33)+'" x2="'+(px+6)+'" y2="'+(yBar+33)+'" stroke="#8A939E"/>';});let wheels='';const acts=isCold?['fixture:bath','fixture:sink','fixture:washer','fixture:hyg','fixture:toilet']:['fixture:bath','fixture:sink','fixture:hyg'];const tips=isCold?['port-bathCold','port-sinkCold','port-washer','port-hygCold','port-toilet']:['port-bathHot','port-sinkHot','port-hygHot'];ports.forEach((px,i)=>{wheels+=farHandwheelSVG(px,yBar,ring,acts[i],tips[i],isCold);});return '<g class="device" data-tip="collector-'+kind+'" filter="url(#barShadow)"><rect x="548" y="'+(yBar-7)+'" width="24" height="14" rx="2" fill="url(#nickelGrad)" stroke="#4A5560" stroke-width="1.6"/><rect x="570" y="'+(yBar-18)+'" width="380" height="36" rx="10" fill="url(#nickelGrad)" stroke="#4A5560" stroke-width="2.6"/><line x1="584" y1="'+(yBar-10)+'" x2="936" y2="'+(yBar-10)+'" stroke="#FFF" stroke-width="3" stroke-linecap="round" opacity=".65"/><line x1="584" y1="'+(yBar+12)+'" x2="936" y2="'+(yBar+12)+'" stroke="#8A939E" stroke-width="2" opacity=".5"/><text x="'+farX+'" y="'+(yBar+5)+'" text-anchor="middle" font-size="10" font-weight="700" fill="#7A828C" letter-spacing="2" font-family="Unbounded">FAR</text><rect x="944" y="'+(yBar-13)+'" width="16" height="26" rx="3" fill="url(#steelGrad)" stroke="#4A5560" stroke-width="1.8"/>'+stubs+'<circle cx="570" cy="'+yBar+'" r="3.6" fill="'+ring+'"/><circle cx="950" cy="'+yBar+'" r="3.6" fill="'+ring+'"/><rect x="566" y="'+(yBar-20)+'" width="398" height="40" rx="11" fill="transparent" class="hit"/></g>'+wheels;}
function labelSVG(x,y,t,s,a,c){return '<text class="lbl '+(c||'')+'" x="'+x+'" y="'+y+'" text-anchor="'+(a||'middle')+'" font-size="'+(s||10)+'" fill="var(--sMuted,#93A9C4)">'+t+'</text>';}
function breakMark(x,y){return '<path d="M'+(x-13)+','+(y+3)+' l6,-7 l7,7 l7,-7 l6,7" fill="none" stroke="var(--sFrame,#3A5878)" stroke-width="1.8"/>';}
function riserCapSVG(cx,top){return '<g class="device" data-tip="cap"><rect x="'+(cx-8)+'" y="'+(top-12)+'" width="16" height="13" rx="3.5" fill="#E8EDF2" stroke="#8E99A6" stroke-width="1.8"/><line x1="'+(cx-8)+'" y1="'+(top-6)+'" x2="'+(cx+8)+'" y2="'+(top-6)+'" stroke="#B9C2CC" stroke-width="1.2"/><circle cx="'+cx+'" cy="'+(top-6)+'" r="13" fill="transparent" class="hit"/></g>';}

const svg=document.getElementById('scene'),stage=document.getElementById('stage');
function pipeLayers(key,d){const m=SEG_META[key];const tint=m.kind==='hot'?HOT:COLD;const mk=m.kind==='hot'?'arrowHot':'arrowCold';
  if(m.mat==='ppr')return '<g data-seg-group="'+key+'"><path class="pipe-outline" data-seg="'+key+'" d="'+d+'" fill="none" stroke="#8E99A6" stroke-linecap="round" stroke-linejoin="round"/><path class="pipe-body" data-seg="'+key+'" d="'+d+'" fill="none" stroke="#F2F5F7" stroke-linecap="round" stroke-linejoin="round"/><path class="pipe-sheen" data-seg="'+key+'" d="'+d+'" fill="none" stroke="#FFF" stroke-linecap="round" opacity=".65"/><path class="pipe-tint" data-seg="'+key+'" d="'+d+'" fill="none" stroke="'+tint+'" stroke-linecap="round" opacity=".2" marker-end="url(#'+mk+')"/><path class="flowcore" id="core-'+key+'" data-seg="'+key+'" d="'+d+'" fill="none" stroke="'+tint+'" stroke-linecap="round" opacity="0"/></g>';
  return '<g data-seg-group="'+key+'"><path class="pipe-outline" data-seg="'+key+'" d="'+d+'" fill="none" stroke="#2A1608" stroke-linecap="round" stroke-linejoin="round"/><path class="pipe-body" data-seg="'+key+'" d="'+d+'" fill="none" stroke="url(#copperGrad)" stroke-linecap="round" stroke-linejoin="round"/><path class="pipe-sheen" data-seg="'+key+'" d="'+d+'" fill="none" stroke="#F7CE9E" stroke-linecap="round" opacity=".4"/><path class="pipe-tint" data-seg="'+key+'" d="'+d+'" fill="none" stroke="'+tint+'" stroke-linecap="round" opacity=".14" marker-end="url(#'+mk+')"/><path class="flowcore" id="core-'+key+'" data-seg="'+key+'" d="'+d+'" fill="none" stroke="'+tint+'" stroke-linecap="round" opacity="0"/></g>';}

function buildScene(){
  const P=computeAllPaths();let mk='';
  mk+='<style>text{font-family:"IBM Plex Sans",system-ui,sans-serif;user-select:none}.mono{font-family:"JetBrains Mono",monospace}.flowcore{stroke-dasharray:3 17;animation:flowdash 1.1s linear infinite;transition:opacity .5s}@keyframes flowdash{to{stroke-dashoffset:-20}}.lever{transition:transform .5s cubic-bezier(.34,1.56,.64,1);transform-box:view-box}.valve-dot{transition:fill .3s}.device{cursor:pointer}.fx-group{cursor:pointer}.stream{stroke-dasharray:4 6;animation:flowdash .5s linear infinite;opacity:0;transition:opacity .3s}.running .stream{opacity:.9}.spray line{stroke-dasharray:2 5;animation:flowdash .4s linear infinite}.spray{opacity:0;transition:opacity .3s}.running .spray{opacity:1}.splash{opacity:0}.running .splash{animation:splashPulse 1s infinite}@keyframes splashPulse{0%,100%{opacity:.15}50%{opacity:.7}}.chev{animation:chevRise 2.4s linear infinite}@keyframes chevRise{0%{opacity:0;transform:translateY(14px)}25%{opacity:.85}75%{opacity:.85}100%{opacity:0;transform:translateY(-14px)}}.heat-glow{opacity:0;transition:opacity .8s}.heating .heat-glow{opacity:1;animation:heatPulse 1.6s infinite}@keyframes heatPulse{0%,100%{opacity:.55}50%{opacity:1}}.heat-coil{stroke:#5A4432;transition:stroke .6s}.heating .heat-coil{stroke:#FF6A3D;animation:heatPulse 1.2s infinite}.wave{animation:waveMove 1.7s linear infinite}@keyframes waveMove{to{transform:translateX(-60px)}}.building .flowcore,.building .pipe-tint,.building .pipe-sheen,.building #layer-particles{opacity:0!important}.nolabels .lbl{display:none}.nogrid #gridRect{display:none}.atmo{animation:atmoDrift 16s ease-in-out infinite alternate}@keyframes atmoDrift{from{transform:translate(-14px,-8px)}to{transform:translate(14px,10px)}}</style>';
  mk+='<defs><linearGradient id="copperGrad" gradientUnits="userSpaceOnUse" x1="0" y1="0" x2="1560" y2="1000"><stop offset="0" stop-color="#8A4A22"/><stop offset=".22" stop-color="#C97F3F"/><stop offset=".45" stop-color="#E9A86B"/><stop offset=".62" stop-color="#B06A2E"/><stop offset=".82" stop-color="#D08B4C"/><stop offset="1" stop-color="#7C421C"/></linearGradient><linearGradient id="redPipeGrad" gradientUnits="userSpaceOnUse" x1="0" y1="0" x2="1560" y2="1000"><stop offset="0" stop-color="#8A2413"/><stop offset=".25" stop-color="#D8402A"/><stop offset=".5" stop-color="#FF7A5C"/><stop offset=".7" stop-color="#C23320"/><stop offset="1" stop-color="#E85A40"/></linearGradient><linearGradient id="bluePipeGrad" gradientUnits="userSpaceOnUse" x1="0" y1="0" x2="1560" y2="1000"><stop offset="0" stop-color="#123A6B"/><stop offset=".25" stop-color="#2E7FD0"/><stop offset=".5" stop-color="#6FB6FF"/><stop offset=".7" stop-color="#2266B0"/><stop offset="1" stop-color="#3E92E0"/></linearGradient><linearGradient id="nickelGrad" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#FAFBFC"/><stop offset=".4" stop-color="#D9DEE3"/><stop offset=".75" stop-color="#AEB6BE"/><stop offset="1" stop-color="#C4CAD1"/></linearGradient><radialGradient id="greenGrad" cx=".35" cy=".3" r=".9"><stop offset="0" stop-color="#5BC46E"/><stop offset=".6" stop-color="#2E9E44"/><stop offset="1" stop-color="#0E5A1F"/></radialGradient><radialGradient id="redDiscGrad" cx=".35" cy=".3" r=".9"><stop offset="0" stop-color="#FF7A5E"/><stop offset=".6" stop-color="#E02812"/><stop offset="1" stop-color="#A81608"/></radialGradient><radialGradient id="blueDiscGrad" cx=".35" cy=".3" r=".9"><stop offset="0" stop-color="#7FC4FF"/><stop offset=".6" stop-color="#2E8FE6"/><stop offset="1" stop-color="#12508F"/></radialGradient><linearGradient id="brassGrad" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#F0CE7E"/><stop offset=".55" stop-color="#D9A441"/><stop offset="1" stop-color="#8F6420"/></linearGradient><linearGradient id="leverGrad" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#F2C08A"/><stop offset="1" stop-color="#B26E33"/></linearGradient><linearGradient id="steelGrad" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#D7DEE6"/><stop offset="1" stop-color="#7D8894"/></linearGradient><linearGradient id="enamelGrad" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#EFE9DF"/><stop offset=".5" stop-color="#FAF6EE"/><stop offset="1" stop-color="#CFC6BA"/></linearGradient><radialGradient id="pgradHot"><stop offset="0" stop-color="#FFE3C2"/><stop offset=".45" stop-color="#FF8A4D"/><stop offset="1" stop-color="#FF6A3D" stop-opacity="0"/></radialGradient><radialGradient id="pgradCold"><stop offset="0" stop-color="#D6EEFF"/><stop offset=".45" stop-color="#5FBAFF"/><stop offset="1" stop-color="#38A6FF" stop-opacity="0"/></radialGradient><radialGradient id="atmoCu"><stop offset="0" stop-color="#D98E4A" stop-opacity=".09"/><stop offset="1" stop-color="#D98E4A" stop-opacity="0"/></radialGradient><radialGradient id="atmoAz"><stop offset="0" stop-color="#38A6FF" stop-opacity=".08"/><stop offset="1" stop-color="#38A6FF" stop-opacity="0"/></radialGradient><radialGradient id="heatGrad"><stop offset="0" stop-color="#FFB020" stop-opacity=".8"/><stop offset=".6" stop-color="#FF6A3D" stop-opacity=".35"/><stop offset="1" stop-color="#FF6A3D" stop-opacity="0"/></radialGradient><pattern id="gridMinor" width="24" height="24" patternUnits="userSpaceOnUse"><path d="M24,0 L0,0 L0,24" fill="none" stroke="var(--sGrid,#16283E)"/></pattern><pattern id="gridMajor" width="120" height="120" patternUnits="userSpaceOnUse"><rect width="120" height="120" fill="url(#gridMinor)"/><path d="M120,0 L0,0 L0,120" fill="none" stroke="var(--sGridMajor,#1B3350)" stroke-width="1.4"/></pattern><pattern id="wallHatch" width="10" height="10" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><rect width="10" height="10" fill="var(--sWallBg,#122238)"/><line x1="0" y1="0" x2="0" y2="10" stroke="var(--sWallLine,#3A5878)" stroke-width="2.4"/></pattern><pattern id="shaftHatch" width="26" height="26" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><rect width="26" height="26" fill="var(--sShaftBg,#101F33)"/><line x1="0" y1="0" x2="0" y2="26" stroke="var(--sShaftLine,#1E3A5C)" stroke-width="1.4"/></pattern><marker id="arrowHot" viewBox="0 0 8 8" refX="6" refY="4" markerWidth="5" markerHeight="5" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="'+HOT+'"/></marker><marker id="arrowCold" viewBox="0 0 8 8" refX="6" refY="4" markerWidth="5" markerHeight="5" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="'+COLD+'"/></marker><filter id="softGlow" x="-60%" y="-60%" width="220%" height="220%"><feGaussianBlur stdDeviation="7"/></filter><filter id="barShadow" x="-20%" y="-40%" width="140%" height="200%"><feDropShadow dx="0" dy="4" stdDeviation="5" flood-color="#000" flood-opacity=".4"/></filter><filter id="grain"><feTurbulence type="fractalNoise" baseFrequency="0.9" numOctaves="2" stitchTiles="stitch"/><feColorMatrix type="matrix" values="0 0 0 0 0.8 0 0 0 0 0.7 0 0 0 0 0.55 0 0 0 0.05 0"/></filter><clipPath id="tubClip"><rect x="68" y="186" width="124" height="166" rx="12"/></clipPath><clipPath id="tankClip"><rect x="1435" y="666" width="90" height="52" rx="5"/></clipPath><clipPath id="drumClip"><circle cx="1090" cy="870" r="23"/></clipPath></defs>';
  mk+='<g id="layer-bg"><rect width="1560" height="1000" fill="var(--sBg,#0C1826)"/><g class="atmo"><ellipse cx="430" cy="240" rx="480" ry="300" fill="url(#atmoCu)"/><ellipse cx="1180" cy="700" rx="520" ry="340" fill="url(#atmoAz)"/></g><rect id="gridRect" x="14" y="14" width="1532" height="922" fill="url(#gridMajor)" opacity=".8"/><rect width="1560" height="1000" filter="url(#grain)" opacity=".5" pointer-events="none"/><text x="470" y="84" font-family="Unbounded" font-weight="900" font-size="30" fill="var(--sInk,#EAF1F9)" opacity=".06">ВАННАЯ КОМНАТА</text><text x="1366" y="920" text-anchor="middle" font-family="Unbounded" font-weight="700" font-size="15" fill="var(--sInk,#EAF1F9)" opacity=".1">ТУАЛЕТНАЯ ЗОНА</text><rect x="950" y="60" width="200" height="860" fill="url(#shaftHatch)" stroke="var(--sFrame,#3A5878)" stroke-width="1.6"/><text class="lbl" x="1128" y="300" text-anchor="middle" font-size="10" fill="var(--sMuted,#93A9C4)" transform="rotate(-90 1128 300)" letter-spacing="3">ВЕНТИЛЯЦИОННЫЙ КОРОБ</text><rect x="1150" y="60" width="30" height="860" fill="url(#wallHatch)" stroke="var(--sWallLine,#3A5878)" stroke-width="1.6"/><rect x="1146" y="712" width="38" height="16" rx="3" fill="url(#steelGrad)" stroke="#2A333E" stroke-width="1.4"/><rect x="1146" y="768" width="38" height="16" rx="3" fill="url(#steelGrad)" stroke="#2A333E" stroke-width="1.4"/><rect x="252" y="170" width="180" height="140" rx="16" fill="none" stroke="var(--sMuted,#93A9C4)" stroke-width="1.6" stroke-dasharray="6 6" opacity=".35"/>'+labelSVG(342,328,'старая ванна · демонтаж',9)+'<rect x="662" y="690" width="300" height="140" rx="12" fill="none" stroke="var(--sMuted,#93A9C4)" stroke-width="1.4" stroke-dasharray="5 6" opacity=".5"/>'+labelSVG(812,846,'СУЩЕСТВУЮЩИЙ ВВОД · PPR · НЕ ТРОГАЕМ',9.5,'middle','mono')+labelSVG(760,340,'НАША РАБОТА · МЕДЬ Cu 15×1 · КОЛЛЕКТОРЫ FAR',9.5,'middle','mono')+'<rect x="8" y="8" width="1544" height="984" fill="none" stroke="var(--sFrame,#3A5878)" stroke-width="2.4"/><rect x="14" y="14" width="1532" height="972" fill="none" stroke="var(--sFrame,#3A5878)"/><line x1="14" y1="940" x2="1546" y2="940" stroke="var(--sFrame,#3A5878)" stroke-width="1.4"/><text class="mono" x="30" y="961" font-size="11" fill="var(--sMuted,#93A9C4)" font-weight="700">СХЕМА ВОДОСНАБЖЕНИЯ · PPR → Cu · FAR</text><text class="mono" x="916" y="961" font-size="10" fill="var(--sMuted,#93A9C4)">МАСШТАБ УСЛОВНЫЙ</text><text class="mono" x="1256" y="961" font-size="10" fill="var(--sMuted,#93A9C4)">ЛИСТ 1 · РЕД. 6 · 2026</text></g>';
  mk+='<g id="layer-pipes">';Object.keys(SEG_META).forEach(k=>{if(k!=='bypass')mk+=pipeLayers(k,P[k]);});mk+='</g>';
  mk+='<g id="layer-bypass" style="display:none"><path class="pipe-outline" data-seg="bypass" d="'+P.bypass+'" fill="none" stroke="#2A1608" stroke-linecap="round" stroke-dasharray="7 6"/><path class="pipe-body" data-seg="bypass" d="'+P.bypass+'" fill="none" stroke="url(#copperGrad)" stroke-linecap="round" stroke-dasharray="7 6" opacity=".8"/><path class="flowcore" id="core-bypass" data-seg="bypass" d="'+P.bypass+'" fill="none" stroke="'+COLD+'" stroke-linecap="round" opacity="0"/>'+valveSVG(975,56,'valve:bypass',false,1,'valve-bypass')+labelSVG(975,30,'БАЙПАС · НОРМ. ЗАКРЫТ',9.5)+'</g>';
  mk+='<g id="layer-particles" pointer-events="none"></g>';
  mk+='<g id="layer-devices">';
  mk+='<g data-tip="riser-node" class="device">'+riserCapSVG(1210,670)+riserCapSVG(1250,740)+breakMark(1210,860)+breakMark(1250,860)+'<g stroke="'+HOT+'" stroke-width="2.2" fill="none" stroke-linecap="round"><path class="chev" d="M1203,698 L1210,690 L1217,698"/><path class="chev" style="animation-delay:1.2s" d="M1203,828 L1210,820 L1217,828"/></g><g stroke="'+COLD+'" stroke-width="2.2" fill="none" stroke-linecap="round"><path class="chev" style="animation-delay:.5s" d="M1243,764 L1250,756 L1257,764"/><path class="chev" style="animation-delay:1.7s" d="M1243,838 L1250,830 L1257,838"/></g><circle cx="1210" cy="720" r="6" fill="#E8EDF2" stroke="#8E99A6" stroke-width="2"/><circle cx="1250" cy="776" r="6" fill="#E8EDF2" stroke="#8E99A6" stroke-width="2"/>'+labelSVG(1186,780,'СТОЯК ГВС · PPR',9.5,'middle','mono').replace('x="1186" y="780"','x="1186" y="780" transform="rotate(-90 1186 780)"')+labelSVG(1266,790,'СТОЯК ХВС · PPR',9.5,'middle','mono').replace('x="1266" y="790"','x="1266" y="790" transform="rotate(-90 1266 790)"')+labelSVG(1230,645,'ПОСЛЕДНИЙ ЭТАЖ · ЗАГЛУШКИ',9.5,'middle','mono')+labelSVG(1230,886,'к нижним этажам',9)+'<rect x="1198" y="658" width="24" height="202" fill="transparent" class="hit"/><rect x="1238" y="728" width="24" height="132" fill="transparent" class="hit"/></g>';
  [920,845,760].forEach(cx=>{mk+='<rect x="'+(cx-6)+'" y="712" width="12" height="16" rx="3" fill="#E6EBF0" stroke="#97A2AE" stroke-width="1.6" data-tip="ppr-coupling" class="device"/><rect x="'+(cx-6)+'" y="768" width="12" height="16" rx="3" fill="#E6EBF0" stroke="#97A2AE" stroke-width="1.6" data-tip="ppr-coupling" class="device"/>';});
  mk+='<rect x="688" y="712" width="12" height="16" rx="3" fill="url(#brassGrad)" stroke="#3A2410" stroke-width="1.6" data-tip="transition" class="device"/><rect x="688" y="768" width="12" height="16" rx="3" fill="url(#brassGrad)" stroke="#3A2410" stroke-width="1.6" data-tip="transition" class="device"/>';
  mk+=valveSVG(885,720,'valve:hotMain',false,1.15,'valve-hotMain')+filterSVG(800,720,'filter')+meterSVG(715,720,'hot','meterHot');
  mk+=valveSVG(885,776,'valve:coldMain',false,1.15,'valve-coldMain')+filterSVG(800,776,'filter')+meterSVG(715,776,'cold','meterCold');
  mk+=labelSVG(885,750,'кран',9)+labelSVG(800,750,'фильтр грубый',9)+labelSVG(715,750,'счётчик ГВС',9);
  mk+=labelSVG(885,806,'кран',9)+labelSVG(800,806,'фильтр грубый',9)+labelSVG(715,806,'счётчик ХВС',9);
  mk+=checkSVG(660,720,180,'check')+'<g id="reducerHot">'+reducerSVG(606,720,'hot')+'</g><g id="fineHot">'+fineFilterSVG(545,720)+'</g>';
  mk+=checkSVG(660,776,180,'check')+'<g id="reducerCold">'+reducerSVG(606,776,'cold')+'</g><g id="fineCold">'+fineFilterSVG(545,776)+'</g>';
  mk+=labelSVG(660,750,'ОК',9)+labelSVG(660,806,'ОК',9)+labelSVG(519,742,'100 мкм',8.5,'end')+labelSVG(519,798,'100 мкм',8.5,'end');
  mk+=collectorSVG(380,'hot',GVS_PORTS,880)+collectorSVG(480,'cold',HVS_PORTS,810);
  mk+=labelSVG(530,384,'КОЛЛЕКТОР ГВС · FAR · 3 выхода',10.5,'end','mono')+labelSVG(498,484,'КОЛЛЕКТОР ХВС · FAR · 5 выходов',10.5,'end','mono');
  mk+='<path d="M570,400 L570,414 M565,414 L575,414" stroke="#B26E33" stroke-width="3" stroke-linecap="round"/>'+labelSVG(556,418,'слив',7.5,'end');
  mk+=valveSVG(1075,442,'valve:boilerIn',true,0.9,'valve-boilerIn')+checkSVG(1075,398,-90,'check-boiler')+safetySVG(1075,358)+valveSVG(960,320,'valve:boilerOut',false,0.9,'valve-boilerOut');
  mk+=labelSVG(1058,446,'кран бойлера',8.5,'end')+labelSVG(1058,402,'ОК',8.5,'end')+labelSVG(960,306,'кран выхода',8.5);
  // dynamic hyg check valves (move with fixture, orient by flow)
  mk+='<g id="hygCheckHot" class="device" data-tip="check-hyg"><g transform="translate(0 0)">'+checkSymbol()+'</g><text class="lbl" x="16" y="4" font-size="8" fill="var(--sMuted,#93A9C4)">ОК</text><circle r="14" fill="transparent" class="hit"/></g>';
  mk+='<g id="hygCheckCold" class="device" data-tip="check-hyg"><g transform="translate(0 0)">'+checkSymbol()+'</g><text class="lbl" x="-16" y="4" text-anchor="end" font-size="8" fill="var(--sMuted,#93A9C4)">ОК</text><circle r="14" fill="transparent" class="hit"/></g>';
  mk+='</g>';
  mk+='<g id="layer-fixtures">';
  mk+='<g id="fx-boiler" class="fx-group" data-action="source:toggle" data-tip="boiler"><ellipse class="heat-glow" cx="970" cy="282" rx="120" ry="44" fill="url(#heatGrad)" filter="url(#softGlow)"/><rect x="880" y="70" width="180" height="220" rx="34" fill="url(#enamelGrad)" stroke="#4A3A28" stroke-width="2.6"/><line x1="888" y1="106" x2="1052" y2="106" stroke="#B9AE9E" stroke-width="1.6"/><line x1="888" y1="252" x2="1052" y2="252" stroke="#B9AE9E" stroke-width="1.6"/><text x="970" y="132" text-anchor="middle" font-family="Unbounded" font-weight="700" font-size="15" fill="#4A3A28">БОЙЛЕР</text><text class="lbl" x="970" y="148" text-anchor="middle" font-size="9.5" fill="#8A7A64">80 л · подводы снизу</text><text id="boilerTempText" class="mono" x="970" y="186" text-anchor="middle" font-size="26" font-weight="700" fill="#B2402A">61°</text><circle id="boilerLed" cx="924" cy="202" r="4.5" fill="#3DDC97"/><text id="boilerStatus" class="lbl" x="970" y="206" text-anchor="middle" font-size="10" fill="#6B5B44">резерв</text><path class="heat-coil" d="M904,232 q10,-9 20,0 q10,9 20,0 q10,-9 20,0 q10,9 20,0 q10,-9 20,0 q10,9 20,0 q10,-9 20,0" fill="none" stroke-width="3.4" stroke-linecap="round"/><rect x="1066" y="110" width="9" height="140" rx="4.5" fill="var(--sMeterFace,#0B1626)" stroke="#4A3A28" stroke-width="1.6"/><rect id="boilerThermo" x="1068" y="170" width="5" height="78" rx="2.5" fill="'+HOT+'"/><rect x="914" y="286" width="12" height="10" fill="url(#copperGrad)" stroke="#3A2410" stroke-width="1.4"/><rect x="1014" y="286" width="12" height="10" fill="url(#copperGrad)" stroke="#3A2410" stroke-width="1.4"/><text class="lbl" x="908" y="282" text-anchor="end" font-size="8" fill="'+HOT+'">выход ГВС</text><text class="lbl" x="1032" y="282" text-anchor="start" font-size="8" fill="'+COLD+'">вход ХВС</text><rect x="880" y="70" width="180" height="220" rx="34" fill="transparent" class="hit"/></g>';
  mk+='<g id="fx-bath" class="fx-group" data-fixture-drag="bath" data-action="fixture:bath" data-tip="fx-bath"><rect class="edit-outline" x="52" y="142" width="156" height="226" rx="14"/>'+labelSVG(210,140,'НОВАЯ ВАННА · ГВС СЛЕВА',10.5,'start','mono')+'<rect x="60" y="150" width="140" height="210" rx="20" fill="var(--sFixture,#182C46)" stroke="var(--sFixtureLine,#5F7896)" stroke-width="2.6"/><g clip-path="url(#tubClip)"><g id="tubWater"><rect id="tubWaterRect" x="68" y="322" width="124" height="34" fill="#58B7E6" opacity=".5"/><path class="wave" id="tubWave" d="M20,0 q15,-5 30,0 t30,0 t30,0 t30,0 t30,0 t30,0 t30,0 t30,0 L300,10 L20,10 Z" fill="#7ECBEE" opacity=".65"/></g></g><rect x="72" y="186" width="116" height="166" rx="14" fill="none" stroke="var(--sFixtureLine,#5F7896)" stroke-width="1.2" opacity=".5"/><path class="stream" d="M130,186 L130,230" stroke="#58B7E6" stroke-width="3.6" fill="none" stroke-linecap="round"/><rect x="106" y="150" width="48" height="32" rx="8" fill="url(#steelGrad)" stroke="#2A333E" stroke-width="2"/><circle cx="118" cy="166" r="4.5" fill="none" stroke="'+HOT+'" stroke-width="2.4"/><circle cx="142" cy="166" r="4.5" fill="none" stroke="'+COLD+'" stroke-width="2.4"/><rect x="54" y="142" width="152" height="226" fill="transparent" class="hit"/></g>';
  mk+='<g id="fx-sink" class="fx-group" data-fixture-drag="sink" data-action="fixture:sink" data-tip="fx-sink"><rect class="edit-outline" x="256" y="142" width="170" height="130" rx="14"/>'+labelSVG(340,282,'РАКОВИНА · ГВС СЛЕВА',10.5,'middle','mono')+'<ellipse cx="340" cy="230" rx="78" ry="34" fill="var(--sFixture,#182C46)" stroke="var(--sFixtureLine,#5F7896)" stroke-width="2.4"/><ellipse cx="340" cy="226" rx="58" ry="22" fill="none" stroke="var(--sFixtureLine,#5F7896)" stroke-width="1.4" opacity=".6"/><ellipse class="splash" cx="340" cy="220" rx="13" ry="4" fill="'+COLD+'"/><path class="stream" d="M340,192 L340,214" stroke="'+COLD+'" stroke-width="3.4" fill="none" stroke-linecap="round"/><path d="M340,182 L340,194" stroke="url(#steelGrad)" stroke-width="7" stroke-linecap="round"/><rect x="316" y="150" width="48" height="32" rx="8" fill="url(#steelGrad)" stroke="#2A333E" stroke-width="2"/><circle cx="330" cy="166" r="4.5" fill="none" stroke="'+HOT+'" stroke-width="2.4"/><circle cx="350" cy="166" r="4.5" fill="none" stroke="'+COLD+'" stroke-width="2.4"/><rect x="256" y="142" width="170" height="130" fill="transparent" class="hit"/></g>';
  mk+='<g id="fx-washer" class="fx-group" data-fixture-drag="washer" data-action="fixture:washer" data-tip="fx-washer"><rect class="edit-outline" x="1026" y="816" width="128" height="108" rx="12"/><rect x="1030" y="820" width="120" height="100" rx="10" fill="var(--sFixture,#182C46)" stroke="var(--sFixtureLine,#5F7896)" stroke-width="2.4"/><rect x="1038" y="827" width="104" height="13" rx="4" fill="var(--sMeterFace,#0B1626)"/><circle id="washerLed" cx="1046" cy="833.5" r="3" fill="#5F7896"/><circle cx="1132" cy="833.5" r="4.5" fill="none" stroke="var(--sFixtureLine,#5F7896)" stroke-width="1.8"/><circle cx="1090" cy="870" r="30" fill="var(--sMeterFace,#0B1626)" stroke="var(--sFixtureLine,#5F7896)" stroke-width="2.6"/><g clip-path="url(#drumClip)"><rect id="washerWater" x="1067" y="893" width="46" height="24" fill="#58B7E6" opacity=".55"/><g id="washerDrum" stroke="var(--sFixtureLine,#5F7896)" stroke-width="2.2" fill="none" opacity=".85"><circle cx="1090" cy="870" r="22"/><path d="M1090,848 L1090,858 M1109,881 L1100,876 M1071,881 L1080,876"/></g></g><text id="washerStatus" class="lbl mono" x="1090" y="912" text-anchor="middle" font-size="8.5" fill="var(--sMuted,#93A9C4)">выключена</text>'+labelSVG(1090,812,'СТИРАЛЬНАЯ МАШИНА · ХВС',9.5,'middle','mono')+'<rect x="1026" y="816" width="128" height="108" fill="transparent" class="hit"/></g>';
  mk+='<g id="fx-hyg" class="fx-group" data-fixture-drag="hyg" data-action="fixture:hyg" data-tip="fx-hyg"><rect class="edit-outline" x="1294" y="626" width="98" height="112" rx="12"/>'+labelSVG(1335,748,'ГИГ. ДУШ',10,'middle','mono')+'<path d="M1335,700 C1335,672 1348,676 1355,662" fill="none" stroke="url(#steelGrad)" stroke-width="4.6" stroke-linecap="round"/><g transform="rotate(30 1357 654)"><rect x="1349" y="636" width="16" height="24" rx="6" fill="url(#steelGrad)" stroke="#2A333E" stroke-width="2"/><rect x="1346" y="656" width="22" height="6" rx="3" fill="#7D8894" stroke="#2A333E" stroke-width="1.4"/></g><g class="spray" stroke="'+COLD+'" stroke-width="2" stroke-linecap="round"><line x1="1350" y1="666" x2="1328" y2="688"/><line x1="1356" y1="670" x2="1338" y2="694"/><line x1="1362" y1="672" x2="1350" y2="698"/><line x1="1368" y1="670" x2="1362" y2="696"/></g><rect x="1310" y="700" width="50" height="26" rx="7" fill="url(#steelGrad)" stroke="#2A333E" stroke-width="2"/><circle cx="1323" cy="713" r="4" fill="none" stroke="'+COLD+'" stroke-width="2.2"/><circle cx="1347" cy="713" r="4" fill="none" stroke="'+HOT+'" stroke-width="2.2"/><rect x="1294" y="626" width="98" height="112" fill="transparent" class="hit"/></g>';
  mk+='<g id="fx-toilet" class="fx-group" data-fixture-drag="toilet" data-action="fixture:toilet" data-tip="fx-toilet"><rect class="edit-outline" x="1424" y="654" width="114" height="152" rx="12"/><rect x="1430" y="660" width="100" height="64" rx="9" fill="var(--sFixture,#182C46)" stroke="var(--sFixtureLine,#5F7896)" stroke-width="2.4"/><g clip-path="url(#tankClip)"><rect id="tankWater" x="1435" y="700" width="90" height="18" fill="'+COLD+'" opacity=".5"/></g><rect x="1440" y="666" width="18" height="7" rx="3" fill="url(#steelGrad)" stroke="#2A333E" stroke-width="1.2"/><path d="M1438,724 L1522,724 Q1524,752 1500,762 L1496,796 L1464,796 L1460,762 Q1438,752 1438,724 Z" fill="var(--sFixture,#182C46)" stroke="var(--sFixtureLine,#5F7896)" stroke-width="2.4"/><path class="stream" d="M1480,664 L1480,696" stroke="'+COLD+'" stroke-width="3" fill="none" stroke-linecap="round"/>'+labelSVG(1480,820,'УНИТАЗ · ХВС',10,'middle','mono')+'<text id="tankPercent" class="lbl mono" x="1480" y="696" text-anchor="middle" font-size="9" fill="var(--sMuted,#93A9C4)">35%</text><rect x="1424" y="654" width="114" height="152" fill="transparent" class="hit"/></g>';
  mk+='</g>';
  svg.innerHTML=mk;
}
buildScene();

const particleLayer=document.getElementById('layer-particles');
const segRecords={};const jitterTable=[];for(let i=0;i<40;i++)jitterTable.push(Math.random());
Object.keys(SEG_META).forEach(k=>{const b=svg.querySelector('.pipe-body[data-seg="'+k+'"]');const c=document.getElementById('core-'+k);segRecords[k]={key:k,pathEl:b,coreEl:c,len:b.getTotalLength(),phase:0,circles:[],active:false,rate:0,kind:SEG_META[k].kind,lastFill:''};});
const fixtureGroups={bath:document.getElementById('fx-bath'),sink:document.getElementById('fx-sink'),washer:document.getElementById('fx-washer'),hyg:document.getElementById('fx-hyg'),toilet:document.getElementById('fx-toilet')};
const hygCheckHot=document.getElementById('hygCheckHot'),hygCheckCold=document.getElementById('hygCheckCold');

function placeHygChecks(){
  const h=layout.hyg;
  const hotLane=LANES.hygHot, coldLane=LANES.hygCold;
  const hotX=1347+h.dx, coldX=1323+h.dx;
  const hotA=anchorY('hyg',hotLane), coldA=anchorY('hyg',coldLane);
  const hotDown=hotA>hotLane, coldDown=coldA>coldLane;
  const hotY=hotDown?hotA-44:hotA+44, coldY=coldDown?coldA-44:coldA+44;
  hygCheckHot.setAttribute('transform','translate('+hotX+' '+hotY+') rotate('+(hotDown?90:-90)+')');
  hygCheckCold.setAttribute('transform','translate('+coldX+' '+coldY+') rotate('+(coldDown?90:-90)+')');
}
function rebuildRoutes(){
  const paths=computeAllPaths();
  DYNAMIC_KEYS.forEach(k=>{const d=paths[k];svg.querySelectorAll('[data-seg="'+k+'"]').forEach(p=>p.setAttribute('d',d));segRecords[k].len=segRecords[k].pathEl.getTotalLength();});
  Object.keys(layout).forEach(k=>fixtureGroups[k].setAttribute('transform','translate('+layout[k].dx+' '+layout[k].dy+')'));
  placeHygChecks();
}
function applyPipeWidth(){const base=state.pipeWidth;Object.keys(segRecords).forEach(k=>{const w=base*SEG_META[k].mult;svg.querySelectorAll('[data-seg="'+k+'"]').forEach(p=>{if(p.classList.contains('pipe-outline'))p.setAttribute('stroke-width',w+3.6);else if(p.classList.contains('pipe-body'))p.setAttribute('stroke-width',w);else if(p.classList.contains('pipe-sheen'))p.setAttribute('stroke-width',Math.max(1.6,w*0.3));else if(p.classList.contains('pipe-tint'))p.setAttribute('stroke-width',w*0.55);else if(p.classList.contains('flowcore'))p.setAttribute('stroke-width',w*0.42);});});}
function applyPipeAppearance(){Object.keys(segRecords).forEach(k=>{const m=SEG_META[k];const hot=m.kind==='hot';let bs,os,ss,so,to;if(state.colorPipes){bs=hot?'url(#redPipeGrad)':'url(#bluePipeGrad)';os=hot?'#6E1A0E':'#0E335F';ss=hot?'#FFC1B0':'#BFE0FF';so='.5';to='.3';}else if(m.mat==='ppr'){bs='#F2F5F7';os='#8E99A6';ss='#FFF';so='.65';to='.2';}else{bs='url(#copperGrad)';os='#2A1608';ss='#F7CE9E';so='.4';to='.14';}const g=svg.querySelector('[data-seg-group="'+k+'"]');if(!g)return;const b=g.querySelector('.pipe-body'),o=g.querySelector('.pipe-outline'),s=g.querySelector('.pipe-sheen'),t=g.querySelector('.pipe-tint');if(b)b.setAttribute('stroke',bs);if(o)o.setAttribute('stroke',os);if(s){s.setAttribute('stroke',ss);s.setAttribute('opacity',so);}if(t)t.setAttribute('opacity',to);});}
applyPipeWidth();applyPipeAppearance();rebuildRoutes();

function computeFlows(){const fx=state.fixtures,v=state.valves;const bok=v.coldMain&&v.boilerIn&&v.boilerOut;const bf=state.bypassShown&&v.bypass&&v.coldMain;const ha=bf||(state.hotSource==='riser'?v.hotMain:bok);const hd=(fx.sink?3:0)+(fx.bath?6:0)+(fx.hyg?3:0);const wf=fx.washer&&(sim.washerPhase==='fill'||sim.washerPhase==='rinse');const tf=fx.toilet&&sim.tankLevel<1;const bfeed=state.hotSource==='boiler'&&bok&&hd>0&&!bf;const hcf=state.hotSource==='riser'&&v.hotMain&&hd>0&&!bf;const hk=bf?'cold':'hot';const cd=(v.coldMain?((fx.sink?3:0)+(fx.bath?6:0)+(fx.hyg?3:0)+(wf?8:0)+(tf?6:0)):0)+(bfeed?hd:0)+(bf?hd:0);const ccf=v.coldMain&&cd>0;
const flows={riserHot:{active:hcf,rate:hd,kind:'hot'},riserCold:{active:ccf,rate:cd,kind:'cold'},hotChain:{active:hcf,rate:hd,kind:'hot'},coldChain:{active:ccf,rate:cd,kind:'cold'},feedHot:{active:hcf,rate:hd,kind:'hot'},feedCold:{active:ccf,rate:cd,kind:'cold'},boilerFeed:{active:bfeed,rate:hd,kind:'cold'},boilerOut:{active:bfeed,rate:hd,kind:'hot'},bypass:{active:bf&&hd>0,rate:hd,kind:'cold'},sinkHot:{active:fx.sink&&ha,rate:3,kind:hk},sinkCold:{active:fx.sink&&v.coldMain,rate:3,kind:'cold'},bathHot:{active:fx.bath&&ha,rate:6,kind:hk},bathCold:{active:fx.bath&&v.coldMain,rate:6,kind:'cold'},washer:{active:wf&&v.coldMain,rate:8,kind:'cold'},hygHot:{active:fx.hyg&&ha,rate:3,kind:hk},hygCold:{active:fx.hyg&&v.coldMain,rate:3,kind:'cold'},toilet:{active:tf&&v.coldMain,rate:6,kind:'cold'}};
const cons=(fx.sink&&(ha||v.coldMain)?(ha?3:0)+(v.coldMain?3:0):0)+(fx.bath&&(ha||v.coldMain)?(ha?6:0)+(v.coldMain?6:0):0)+(fx.hyg&&(ha||v.coldMain)?(ha?3:0)+(v.coldMain?3:0):0)+(wf&&v.coldMain?8:0)+(tf&&v.coldMain?6:0);
return{flows,hotAvailable:ha,hotDemand:hd,consumption:cons,boilerFeeding:bfeed,bypassFeeding:bf};}

const refs={chipFlow:document.getElementById('chipFlow'),chipSource:document.getElementById('chipSource'),chipSourceDot:document.getElementById('chipSourceDot'),chipTemp:document.getElementById('chipTemp'),modeBadge:document.getElementById('modeBadge'),modePulse:document.getElementById('modePulse'),warnings:document.getElementById('warnings'),boilerTempText:document.getElementById('boilerTempText'),boilerStatus:document.getElementById('boilerStatus'),boilerLed:document.getElementById('boilerLed'),boilerThermo:document.getElementById('boilerThermo'),fxBoiler:document.getElementById('fx-boiler'),meterHotDigits:document.getElementById('meterHotDigits'),meterColdDigits:document.getElementById('meterColdDigits'),meterHotImpeller:document.getElementById('meterHotImpeller'),meterColdImpeller:document.getElementById('meterColdImpeller'),needleHot:document.getElementById('needleHot'),needleCold:document.getElementById('needleCold'),reducerHot:document.getElementById('reducerHot'),reducerCold:document.getElementById('reducerCold'),fineHot:document.getElementById('fineHot'),fineCold:document.getElementById('fineCold'),layerBypass:document.getElementById('layer-bypass'),tubWaterRect:document.getElementById('tubWaterRect'),tubWave:document.getElementById('tubWave'),tankWater:document.getElementById('tankWater'),tankPercent:document.getElementById('tankPercent'),washerDrum:document.getElementById('washerDrum'),washerWater:document.getElementById('washerWater'),washerStatus:document.getElementById('washerStatus'),washerLed:document.getElementById('washerLed'),fxSink:document.getElementById('fx-sink'),fxBath:document.getElementById('fx-bath'),fxWasher:document.getElementById('fx-washer'),fxHyg:document.getElementById('fx-hyg'),fxToilet:document.getElementById('fx-toilet'),tooltip:document.getElementById('tooltip'),toasts:document.getElementById('toasts'),stageHint:document.getElementById('stageHint')};
function setLever(el,open){if(!el)return;const vert=el.getAttribute('data-vertical')==='1';const far=el.classList.contains('far-valve');const deg=far?(open?0:90):((vert?0:90)+(open?0:90));el.querySelector('.lever').style.transform='rotate('+deg+'deg)';el.querySelector('.valve-dot').setAttribute('fill',open?'#3DDC97':'#FF4D5E');}
function valveEl(a){return svg.querySelector('.valve[data-action="'+a+'"]');}
function allValveEls(a){return svg.querySelectorAll('.valve[data-action="'+a+'"]');}
function sliderFill(i){const mn=parseFloat(i.min),mx=parseFloat(i.max),v=parseFloat(i.value);const p=((v-mn)/(mx-mn))*100;i.style.background='linear-gradient(90deg,var(--copper) '+p+'%,var(--surface2) '+p+'%)';}
function applyTheme(){document.body.classList.toggle('paper',state.paper);const tv=state.paper?{'--sBg':'#F6EFDF','--sGrid':'#E2D6BC','--sGridMajor':'#D3C4A4','--sInk':'#2A2118','--sMuted':'#6B5B44','--sFrame':'#8A7452','--sWallBg':'#EAE0C8','--sWallLine':'#B4A17C','--sMeterFace':'#FFFDF6','--sFixture':'#EFE6D2','--sFixtureLine':'#8A7452','--sShaftBg':'#EFE7D4','--sShaftLine':'#D8CBB0'}:{'--sBg':'#0C1826','--sGrid':'#16283E','--sGridMajor':'#1B3350','--sInk':'#EAF1F9','--sMuted':'#93A9C4','--sFrame':'#3A5878','--sWallBg':'#122238','--sWallLine':'#3A5878','--sMeterFace':'#0B1626','--sFixture':'#182C46','--sFixtureLine':'#5F7896','--sShaftBg':'#101F33','--sShaftLine':'#1E3A5C'};Object.keys(tv).forEach(k=>svg.style.setProperty(k,tv[k]));stage.style.background=tv['--sBg'];}
function renderWarnings(m){const it=[];const any=state.fixtures.sink||state.fixtures.bath||state.fixtures.hyg;if(m.bypassFeeding)it.push({tone:'danger',text:'⚠ Байпас открыт: в ГВС холодная',fix:'closeBypass'});if(any&&!m.hotAvailable)it.push({tone:'warn',text:'Нет ГВС — включить бойлер?',fix:'toBoiler'});if(state.pressure>5&&!state.reducers)it.push({tone:'warn',text:'Давление '+state.pressure.toFixed(1)+' бар — редукторы',fix:'reducers'});if(!state.valves.coldMain)it.push({tone:'info',text:'ХВС перекрыт',fix:'openCold'});refs.warnings.innerHTML=it.map(x=>'<button class="warn-chip '+x.tone+'" data-fix="'+x.fix+'">'+x.text+'</button>').join('');}
function sync(){const m=computeFlows();setLever(valveEl('valve:hotMain'),state.valves.hotMain);setLever(valveEl('valve:coldMain'),state.valves.coldMain);setLever(valveEl('valve:boilerIn'),state.valves.boilerIn);setLever(valveEl('valve:boilerOut'),state.valves.boilerOut);setLever(valveEl('valve:bypass'),state.valves.bypass);Object.keys(state.fixtures).forEach(k=>allValveEls('fixture:'+k).forEach(el=>setLever(el,state.fixtures[k])));
refs.fxSink.classList.toggle('running',state.fixtures.sink&&(m.hotAvailable||state.valves.coldMain));refs.fxBath.classList.toggle('running',state.fixtures.bath&&(m.hotAvailable||state.valves.coldMain));refs.fxHyg.classList.toggle('running',state.fixtures.hyg&&(m.hotAvailable||state.valves.coldMain));refs.fxToilet.classList.toggle('running',state.fixtures.toilet&&state.valves.coldMain&&sim.tankLevel<1);refs.fxWasher.classList.toggle('running',state.fixtures.washer);
document.querySelectorAll('.fx-chip').forEach(c=>c.setAttribute('aria-pressed',state.fixtures[c.getAttribute('data-fixture')]?'true':'false'));
document.getElementById('swValveHot').checked=state.valves.hotMain;document.getElementById('swValveCold').checked=state.valves.coldMain;document.getElementById('swBypass').checked=state.bypassShown;document.getElementById('swBypassValve').checked=state.valves.bypass;document.getElementById('rowBypassValve').classList.toggle('hidden',!state.bypassShown);document.getElementById('swReducers').checked=state.reducers;document.getElementById('swFineFilters').checked=state.fineFilters;document.getElementById('swLabels').checked=state.labels;document.getElementById('swGrid').checked=state.grid;document.getElementById('swPaper').checked=state.paper;document.getElementById('swColorPipes').checked=state.colorPipes;document.getElementById('swEditMode').checked=state.editMode;
document.getElementById('btnSrcRiser').setAttribute('aria-pressed',state.hotSource==='riser'?'true':'false');document.getElementById('btnSrcBoiler').setAttribute('aria-pressed',state.hotSource==='boiler'?'true':'false');
refs.reducerHot.style.display=state.reducers?'':'none';refs.reducerCold.style.display=state.reducers?'':'none';refs.fineHot.style.display=state.fineFilters?'':'none';refs.fineCold.style.display=state.fineFilters?'':'none';refs.layerBypass.style.display=state.bypassShown?'':'none';
svg.classList.toggle('nolabels',!state.labels);svg.classList.toggle('nogrid',!state.grid);svg.classList.toggle('editing',state.editMode);document.body.classList.toggle('editing',state.editMode);
refs.stageHint.textContent=state.editMode?'ПЕРЕСТАНОВКА: тяните прибор в любое место · E — выход · двойной тап — вся схема':'клик по прибору/крану — управление · колесо/щипок — масштаб · тянуть фон — панорама · E — перестановка · двойной тап — вся схема';
applyTheme();applyPipeAppearance();
const na=-120+(state.pressure/8)*240;refs.needleHot.setAttribute('transform','rotate('+na+' 628 742)');refs.needleCold.setAttribute('transform','rotate('+na+' 628 798)');
const sl=m.bypassFeeding?'байпас ⚠':(state.hotSource==='riser'?'стояк ГВС':'бойлер');refs.modeBadge.textContent='РЕЖИМ: '+sl.toUpperCase();refs.chipSource.textContent=sl;refs.chipSourceDot.style.background=m.bypassFeeding?'var(--danger)':(state.hotSource==='riser'?'var(--hot)':'var(--warn)');refs.modePulse.style.background=state.hotSource==='riser'?'var(--hot)':'var(--warn)';
document.getElementById('valPressure').textContent=state.pressure.toFixed(1)+' бар'+(state.reducers?' → 3.5':'');document.getElementById('valTemp').textContent=state.boilerTarget+' °C';document.getElementById('valSpeed').textContent='×'+state.flowSpeed.toFixed(1);document.getElementById('valDensity').textContent='×'+state.density.toFixed(1);document.getElementById('valWidth').textContent=state.pipeWidth+' мм';
['rngPressure','rngTemp','rngSpeed','rngDensity','rngWidth'].forEach(id=>sliderFill(document.getElementById(id)));
const db=state.reducers?3.5:state.pressure;const sp=62*state.flowSpeed*(0.55+db/6);Object.keys(segRecords).forEach(k=>{const ls=k.indexOf('riser')===0?62*state.flowSpeed*(0.55+state.pressure/6):sp;segRecords[k].coreEl.style.animationDuration=Math.max(0.15,20/ls)+'s';});
renderWarnings(m);}

function toast(msg,tone){const t=document.createElement('div');t.className='toast '+(tone||'info');t.textContent=msg;refs.toasts.appendChild(t);while(refs.toasts.children.length>3)refs.toasts.firstChild.remove();setTimeout(()=>{t.classList.add('out');setTimeout(()=>t.remove(),320);},3600);}
const TIP={'valve-hotMain':{t:'Кран ввода ГВС',d:'Существующий, до счётчика.',s:()=>state.valves.hotMain?'открыт':'закрыт'},'valve-coldMain':{t:'Кран ввода ХВС',d:'Существующий.',s:()=>state.valves.coldMain?'открыт':'закрыт'},'valve-boilerIn':{t:'Кран входа бойлера',d:'Нижний подвод ХВС.',s:()=>state.valves.boilerIn?'открыт':'закрыт'},'valve-boilerOut':{t:'Кран выхода бойлера',d:'В торец коллектора ГВС.',s:()=>state.valves.boilerOut?'открыт':'закрыт'},'valve-bypass':{t:'Кран байпаса',d:'Норм. закрыт.',s:()=>state.valves.bypass?'ОТКРЫТ':'закрыт'},'filter':{t:'Фильтр грубый',d:'До счётчика, не трогаем.'},'fine':{t:'Фильтр тонкий 100 мкм',d:'Латунный промывной, не колба. После счётчика.',s:()=>state.fineFilters?'установлен':'отключён'},'meter-hot':{t:'Счётчик ГВС',d:'Начало нашей меди.',s:()=>(sim.meterHotBase+sim.hotLiters/1000).toFixed(3)+' м³'},'meter-cold':{t:'Счётчик ХВС',d:'Включая бойлер.',s:()=>(sim.meterColdBase+sim.coldLiters/1000).toFixed(3)+' м³'},'check':{t:'ОК после счётчика',d:'Защита стояка от обратного потока.'},'check-boiler':{t:'ОК бойлера',d:'Не даёт горячий воде в ХВС.'},'check-hyg':{t:'ОК гиг. душа',d:'Защита от перетока ГВС↔ХВС через смеситель. Смотрит по потоку в душ. Едет с прибором.'},'reducer':{t:'Редуктор',d:'После счётчика, 3.5 бар.',s:()=>state.pressure.toFixed(1)+'→3.5'},'safety':{t:'ПК 6 бар',d:'Сброс расширения при нагреве.'},'collector-hot':{t:'Коллектор ГВС FAR',d:'Зелёная окантовка, красный диск. 3 отвода вниз.'},'collector-cold':{t:'Коллектор ХВС FAR',d:'Зелёная окантовка, синий диск. 5 отводов вниз.'},'boiler':{t:'Бойлер 80 л',d:'Оба подвода снизу.',s:()=>Math.round(sim.boilerTemp)+'°C'},'fx-sink':{t:'Раковина',d:'ГВС слева. Выше коллекторов. Тяните в режиме перестановки.',s:()=>state.fixtures.sink?'вода идёт':'закрыт'},'fx-bath':{t:'Ванна',d:'ГВС слева, смеситель по центру. Тяните.',s:()=>state.fixtures.bath?'наполняется':'закрыт'},'fx-washer':{t:'Стиральная машина',d:'ХВС. Тяните.',s:()=>state.fixtures.washer?refs.washerStatus.textContent:'выключена'},'fx-hyg':{t:'Гиг. душ',d:'ОК на обоих входах, по потоку. Тяните — клапаны едут с ним.',s:()=>state.fixtures.hyg?'вода идёт':'закрыт'},'fx-toilet':{t:'Унитаз',d:'Крайняя правая точка. Тяните.',s:()=>'бачок '+Math.round(sim.tankLevel*100)+'%'},'riser-node':{t:'Стояки PPR',d:'Последний этаж, заглушки после отвода.'},'cap':{t:'Заглушка',d:'Глухой конец стояка.'},'ppr-coupling':{t:'Муфта PPR',d:'Существующая.'},'transition':{t:'Переход PPR→Cu',d:'Граница работ.'},'port-bathHot':{t:'Маховик FAR ванна ГВС',d:'Красный диск.'},'port-sinkHot':{t:'Маховик FAR раковина ГВС',d:'Красный диск.'},'port-bathCold':{t:'Маховик FAR ванна ХВС',d:'Синий диск.'},'port-sinkCold':{t:'Маховик FAR раковина ХВС',d:'Синий диск.'},'port-hygHot':{t:'Маховик FAR душ ГВС',d:'Красный диск.'},'port-hygCold':{t:'Маховик FAR душ ХВС',d:'Синий диск.'},'port-toilet':{t:'Маховик FAR унитаз',d:'Синий диск.'},'port-washer':{t:'Маховик FAR стиралка',d:'Синий диск.'}};
let tooltipTarget=null;
svg.addEventListener('pointerover',e=>{if(e.pointerType==='touch')return;const t=e.target.closest('[data-tip]');if(!t)return;tooltipTarget=t;const i=TIP[t.getAttribute('data-tip')];if(!i)return;refs.tooltip.innerHTML='<div class="tt-title">'+i.t+'</div><div class="tt-desc">'+i.d+'</div>'+(i.s?'<div class="tt-state">▸ '+i.s()+'</div>':'');refs.tooltip.classList.add('show');});
svg.addEventListener('pointermove',e=>{if(!refs.tooltip.classList.contains('show'))return;const r=refs.tooltip.getBoundingClientRect();let l=e.clientX+14,t=e.clientY+14;if(l+r.width>innerWidth-8)l=e.clientX-r.width-14;if(t+r.height>innerHeight-8)t=e.clientY-r.height-14;refs.tooltip.style.left=l+'px';refs.tooltip.style.top=t+'px';});
svg.addEventListener('pointerout',e=>{if(tooltipTarget&&!tooltipTarget.contains(e.relatedTarget)){refs.tooltip.classList.remove('show');tooltipTarget=null;}});

function setSource(src,silent){state.hotSource=src;if(src==='boiler'){state.valves.hotMain=false;state.valves.boilerIn=true;state.valves.boilerOut=true;if(!silent)toast('Режим бойлера.','warn');}else{state.valves.hotMain=true;state.valves.boilerIn=false;state.valves.boilerOut=false;if(!silent)toast('Режим стояка.','ok');}sync();}
function toggleFixture(k){if(k==='toilet'){if(!state.fixtures.toilet&&sim.tankLevel>=0.98){sim.toiletPhase='flush';toast('Смыв.','info');}else{state.fixtures.toilet=!state.fixtures.toilet;sim.toiletPhase=state.fixtures.toilet?'fill':'idle';}}else if(k==='washer'){state.fixtures.washer=!state.fixtures.washer;if(state.fixtures.washer){sim.washerCycle=0;sim.washerPhase='fill';}else sim.washerPhase='off';}else state.fixtures[k]=!state.fixtures[k];sync();}
function handleAction(a){const p=a.split(':');const k=p[0],n=p[1];if(k==='valve'){state.valves[n]=!state.valves[n];if(n==='bypass'&&state.valves.bypass)toast('Байпас открыт!','danger');sync();}else if(k==='fixture'){if(state.editMode)return;toggleFixture(n);}else if(k==='source')setSource(state.hotSource==='riser'?'boiler':'riser');else if(k==='reducers'){state.reducers=!state.reducers;sync();}}
let dragMoved=false;
svg.addEventListener('click',e=>{if(dragMoved)return;const a=e.target.closest('[data-action]');if(a)handleAction(a.getAttribute('data-action'));});
refs.warnings.addEventListener('click',e=>{const c=e.target.closest('[data-fix]');if(!c)return;const f=c.getAttribute('data-fix');if(f==='reducers'){state.reducers=true;}if(f==='toBoiler')setSource('boiler');if(f==='closeBypass')state.valves.bypass=false;if(f==='openCold')state.valves.coldMain=true;sync();});

const FX_ICONS={sink:'<path d="M3 10 Q3 16 9.5 16 Q16 16 16 10 Z M9.5 10 L9.5 4 Q9.5 2.5 11 2.5 L13 2.5" fill="none" stroke-width="1.7" stroke-linecap="round"/>',bath:'<path d="M2 9 L17 9 Q17 14 13 15 L6 15 Q2 14 2 9 Z M4 15 L3 17 M15 15 L16 17 M5 9 L5 4 Q5 2.5 6.5 2.5" fill="none" stroke-width="1.7" stroke-linecap="round"/>',washer:'<rect x="3" y="2.5" width="13" height="14" rx="2" fill="none" stroke-width="1.7"/><circle cx="9.5" cy="10.5" r="3.6" fill="none" stroke-width="1.7"/>',hyg:'<path d="M11 3 Q14 3 14 6 L14 7 M10 7 L16 7 M11 10 L9 13 M13 10 L12 14 M15 10 L16 13" fill="none" stroke-width="1.7" stroke-linecap="round"/>',toilet:'<path d="M5 2.5 L13 2.5 L13 8 L5 8 Z M5.5 8 Q5.5 12 8 13 L8 16 L11 16 L11 13 Q13.5 12 13.5 8" fill="none" stroke-width="1.7" stroke-linejoin="round"/>'};
const fg=document.getElementById('fixtureGrid');
fg.innerHTML=Object.keys(FIXTURE_META).map(k=>'<button class="fx-chip" data-fixture="'+k+'" aria-pressed="false"><svg viewBox="0 0 19 19" fill="none">'+FX_ICONS[FIXTURE_META[k].icon]+'</svg><span class="fx-meta"><span class="fx-name">'+FIXTURE_META[k].name+'</span><span class="fx-rate" id="rate-'+k+'">— л/мин</span></span><span class="fx-dot"></span></button>').join('');
fg.addEventListener('click',e=>{const c=e.target.closest('[data-fixture]');if(c)toggleFixture(c.getAttribute('data-fixture'));});
document.getElementById('btnSrcRiser').onclick=()=>setSource('riser');
document.getElementById('btnSrcBoiler').onclick=()=>setSource('boiler');
document.getElementById('swValveHot').onchange=e=>{state.valves.hotMain=e.target.checked;sync();};
document.getElementById('swValveCold').onchange=e=>{state.valves.coldMain=e.target.checked;sync();};
document.getElementById('swBypass').onchange=e=>{state.bypassShown=e.target.checked;if(!state.bypassShown)state.valves.bypass=false;sync();};
document.getElementById('swBypassValve').onchange=e=>{state.valves.bypass=e.target.checked;sync();};
document.getElementById('swReducers').onchange=e=>{state.reducers=e.target.checked;sync();};
document.getElementById('swFineFilters').onchange=e=>{state.fineFilters=e.target.checked;sync();};
document.getElementById('swLabels').onchange=e=>{state.labels=e.target.checked;sync();};
document.getElementById('swGrid').onchange=e=>{state.grid=e.target.checked;sync();};
document.getElementById('swPaper').onchange=e=>{state.paper=e.target.checked;sync();};
document.getElementById('swColorPipes').onchange=e=>{state.colorPipes=e.target.checked;sync();};
document.getElementById('swEditMode').onchange=e=>{state.editMode=e.target.checked;toast(state.editMode?'Режим перестановки: тяните приборы.':'Перестановка выключена.','info');sync();};
document.getElementById('btnResetLayout').onclick=()=>{Object.keys(layout).forEach(k=>{layout[k].dx=0;layout[k].dy=0;});rebuildRoutes();toast('Позиции сброшены.','ok');};
document.getElementById('btnTheme').onclick=()=>{state.paper=!state.paper;sync();};
function bindSlider(id,fn){const i=document.getElementById(id);i.addEventListener('input',()=>{fn(parseFloat(i.value));sync();});}
bindSlider('rngPressure',v=>state.pressure=v);bindSlider('rngTemp',v=>state.boilerTarget=v);bindSlider('rngSpeed',v=>state.flowSpeed=v);bindSlider('rngDensity',v=>state.density=v);bindSlider('rngWidth',v=>{state.pipeWidth=v;applyPipeWidth();});
document.getElementById('btnRandom').onclick=()=>{const ks=Object.keys(state.fixtures);ks.forEach(k=>state.fixtures[k]=Math.random()<0.45);if(!ks.some(k=>state.fixtures[k]))state.fixtures[ks[0]]=true;if(state.fixtures.toilet){sim.toiletPhase='fill';sim.tankLevel=Math.min(sim.tankLevel,0.6);}if(state.fixtures.washer){sim.washerCycle=0;sim.washerPhase='fill';}sync();};
document.getElementById('btnReset').onclick=()=>{state=defaultState();sim.tubLevel=0.15;sim.tankLevel=0.35;sim.toiletPhase='idle';sim.washerCycle=0;sim.washerPhase='off';sim.boilerTemp=61;Object.keys(layout).forEach(k=>{layout[k].dx=0;layout[k].dy=0;});document.getElementById('rngPressure').value=state.pressure;document.getElementById('rngTemp').value=state.boilerTarget;document.getElementById('rngSpeed').value=state.flowSpeed;document.getElementById('rngDensity').value=state.density;document.getElementById('rngWidth').value=state.pipeWidth;applyPipeWidth();applyPipeAppearance();rebuildRoutes();fitView();sync();toast('Сброс.','ok');};

/* view / zoom / pan / drag */
const view={x:0,y:0,w:SCENE_W,h:SCENE_H};
function applyView(){svg.setAttribute('viewBox',view.x+' '+view.y+' '+view.w+' '+view.h);}
function fitView(){view.x=0;view.y=0;view.w=SCENE_W;view.h=SCENE_H;applyView();}
function clientToScene(cx,cy){const p=svg.createSVGPoint();p.x=cx;p.y=cy;const m=svg.getScreenCTM();if(!m)return{x:view.x+view.w/2,y:view.y+view.h/2};const t=p.matrixTransform(m.inverse());return{x:t.x,y:t.y};}
function zoomAt(cx,cy,f){const a=clientToScene(cx,cy);const nw=Math.min(2800,Math.max(300,view.w*f));const rf=nw/view.w;view.x=a.x-(a.x-view.x)*rf;view.y=a.y-(a.y-view.y)*rf;view.w=nw;view.h=SCENE_H*(nw/SCENE_W);applyView();}
stage.addEventListener('wheel',e=>{e.preventDefault();zoomAt(e.clientX,e.clientY,Math.exp(e.deltaY*0.0012));},{passive:false});
const activePointers=new Map();let panStart=null,panCaptured=false,pinchDist=0,fixtureDrag=null;
svg.addEventListener('pointerdown',e=>{
  if(state.editMode){const dt=e.target.closest('[data-fixture-drag]');if(dt){const k=dt.getAttribute('data-fixture-drag');const sp=clientToScene(e.clientX,e.clientY);fixtureDrag={k,sx:sp.x,sy:sp.y,bdx:layout[k].dx,bdy:layout[k].dy};dt.classList.add('dragging-fx');svg.setPointerCapture(e.pointerId);dragMoved=false;refs.tooltip.classList.remove('show');return;}}
  activePointers.set(e.pointerId,{x:e.clientX,y:e.clientY});dragMoved=false;panCaptured=false;
  if(activePointers.size===1){panStart={cx:e.clientX,cy:e.clientY,vx:view.x,vy:view.y};}
  else if(activePointers.size===2){const p=Array.from(activePointers.values());pinchDist=Math.hypot(p[0].x-p[1].x,p[0].y-p[1].y);panStart=null;}
});
svg.addEventListener('pointermove',e=>{
  if(fixtureDrag){const sp=clientToScene(e.clientX,e.clientY);const bb=BBOX[fixtureDrag.k];let ndx=fixtureDrag.bdx+(sp.x-fixtureDrag.sx),ndy=fixtureDrag.bdy+(sp.y-fixtureDrag.sy);ndx=Math.round(ndx/8)*8;ndy=Math.round(ndy/8)*8;
    ndx=Math.max(16-bb[0],Math.min(1544-bb[2],ndx));ndy=Math.max(16-bb[1],Math.min(936-bb[3],ndy));
    if(ndx!==layout[fixtureDrag.k].dx||ndy!==layout[fixtureDrag.k].dy){layout[fixtureDrag.k].dx=ndx;layout[fixtureDrag.k].dy=ndy;dragMoved=true;rebuildRoutes();}
    return;}
  if(!activePointers.has(e.pointerId))return;activePointers.set(e.pointerId,{x:e.clientX,y:e.clientY});
  if(activePointers.size===2){const p=Array.from(activePointers.values());const d=Math.hypot(p[0].x-p[1].x,p[0].y-p[1].y);if(pinchDist>0&&d>0){zoomAt((p[0].x+p[1].x)/2,(p[0].y+p[1].y)/2,pinchDist/d);pinchDist=d;dragMoved=true;}return;}
  if(!panStart)return;const dx=e.clientX-panStart.cx,dy=e.clientY-panStart.cy;
  if(!panCaptured&&Math.hypot(dx,dy)>5){panCaptured=true;svg.setPointerCapture(e.pointerId);svg.classList.add('dragging');dragMoved=true;}
  if(!panCaptured)return;const r=svg.getBoundingClientRect();const sc=Math.min(r.width/view.w,r.height/view.h);view.x=panStart.vx-dx/sc;view.y=panStart.vy-dy/sc;applyView();
});
function endPointer(e){
  if(fixtureDrag){fixtureGroups[fixtureDrag.k].classList.remove('dragging-fx');if(dragMoved)toast('Прибор перенесён — трассы и клапаны перестроены.','ok');fixtureDrag=null;setTimeout(()=>dragMoved=false,0);return;}
  activePointers.delete(e.pointerId);if(activePointers.size<2)pinchDist=0;
  if(activePointers.size===0){panStart=null;panCaptured=false;svg.classList.remove('dragging');setTimeout(()=>dragMoved=false,0);}
}
svg.addEventListener('pointerup',endPointer);svg.addEventListener('pointercancel',endPointer);
svg.addEventListener('dblclick',fitView);
document.getElementById('btnZoomIn').onclick=()=>{const r=svg.getBoundingClientRect();zoomAt(r.left+r.width/2,r.top+r.height/2,0.78);};
document.getElementById('btnZoomOut').onclick=()=>{const r=svg.getBoundingClientRect();zoomAt(r.left+r.width/2,r.top+r.height/2,1.28);};
document.getElementById('btnZoomFit').onclick=fitView;

/* build animation */
let buildAnims=[];
function playBuild(){buildAnims.forEach(a=>{try{a.cancel();}catch(_){}});buildAnims=[];if(prefersReducedMotion){svg.classList.remove('building');return;}svg.classList.add('building');const sd=110,dd=600;
Object.keys(segRecords).forEach(k=>{const r=segRecords[k];const o=SEG_META[k].order;const L=r.len;if(k==='bypass'){buildAnims.push(r.pathEl.animate([{opacity:0},{opacity:0,offset:.3},{opacity:.8}],{duration:800,delay:o*sd,fill:'forwards'}));return;}
[svg.querySelector('.pipe-outline[data-seg="'+k+'"]'),r.pathEl].forEach(p=>{if(!p)return;p.style.strokeDasharray=L+' '+L;p.style.strokeDashoffset=L;const a=p.animate([{strokeDashoffset:L},{strokeDashoffset:0}],{duration:dd,delay:o*sd,easing:'cubic-bezier(.6,0,.2,1)',fill:'forwards'});a.onfinish=()=>{p.style.strokeDashoffset='0';p.style.strokeDasharray='none';};buildAnims.push(a);});});
svg.querySelectorAll('#layer-devices > g, #layer-fixtures > g, #layer-bg').forEach((g,i)=>{buildAnims.push(g.animate([{opacity:0},{opacity:0,offset:.35},{opacity:1}],{duration:900,delay:300+Math.min(i,30)*45,fill:'forwards'}));});
const t=setTimeout(()=>svg.classList.remove('building'),16*sd+dd+500);buildAnims.push({cancel:()=>clearTimeout(t)});}
document.getElementById('btnReplay').onclick=playBuild;

/* main loop */
let lastFrame=performance.now();
function ensureParticles(r,n){while(r.circles.length<n){const c=document.createElementNS('http://www.w3.org/2000/svg','circle');c.setAttribute('r','4');particleLayer.appendChild(c);r.circles.push(c);}}
function fmtMeter(b,l){const t=b+l/1000;const w=Math.floor(t);const f=Math.floor((t-w)*1000);return String(w).padStart(4,'0')+'.'+String(f).padStart(3,'0');}
function tick(now){const dt=Math.min(0.05,(now-lastFrame)/1000);lastFrame=now;
if(state.fixtures.washer){sim.washerCycle+=dt;const cp=sim.washerCycle%21;sim.washerPhase=cp<5?'fill':cp<12?'wash':cp<15?'rinse':'spin';const ts=sim.washerPhase==='spin'?640:(sim.washerPhase==='fill'?24:60*Math.sign(Math.sin(sim.washerCycle*0.8)||1));sim.drumSpeed+=(ts-sim.drumSpeed)*Math.min(1,dt*3);if(sim.washerPhase==='fill'||sim.washerPhase==='rinse')sim.washerWater=Math.min(1,sim.washerWater+dt*0.22);if(sim.washerPhase==='spin')sim.washerWater=Math.max(0,sim.washerWater-dt*0.5);}else{sim.drumSpeed+=(0-sim.drumSpeed)*Math.min(1,dt*2);sim.washerWater=Math.max(0,sim.washerWater-dt*0.3);}
sim.drumAngle=(sim.drumAngle+sim.drumSpeed*dt)%360;
if(sim.toiletPhase==='flush'){sim.tankLevel=Math.max(0,sim.tankLevel-dt/1.4);if(sim.tankLevel<=0){sim.toiletPhase='fill';state.fixtures.toilet=true;sync();}}else if(state.fixtures.toilet&&state.valves.coldMain){sim.tankLevel=Math.min(1,sim.tankLevel+dt/7);if(sim.tankLevel>=1){state.fixtures.toilet=false;sim.toiletPhase='idle';toast('Бачок наполнен.','ok');sync();}}
const m=computeFlows();const bf=state.fixtures.bath&&(m.hotAvailable||state.valves.coldMain);if(bf)sim.tubLevel=Math.min(1,sim.tubLevel+dt*0.05);else sim.tubLevel=Math.max(0,sim.tubLevel-dt*0.09);
if(state.valves.coldMain){const hr=state.hotSource==='boiler'?1.3:0.35;if(sim.boilerTemp<state.boilerTarget)sim.boilerTemp=Math.min(state.boilerTarget,sim.boilerTemp+hr*dt);if(sim.boilerTemp>state.boilerTarget)sim.boilerTemp=Math.max(state.boilerTarget,sim.boilerTemp-0.4*dt);}else sim.boilerTemp=Math.max(20,sim.boilerTemp-0.06*dt);
if(m.boilerFeeding)sim.boilerTemp=Math.max(25,sim.boilerTemp-m.hotDemand*0.045*dt);
const heating=state.valves.coldMain&&sim.boilerTemp<state.boilerTarget-0.8;refs.fxBoiler.classList.toggle('heating',heating);
if(m.flows.hotChain.active)sim.hotLiters+=m.flows.hotChain.rate*dt;if(m.flows.coldChain.active)sim.coldLiters+=m.flows.coldChain.rate*dt;
sim.hotImpeller=(sim.hotImpeller+(m.flows.hotChain.active?m.flows.hotChain.rate:0)*dt*26)%360;sim.coldImpeller=(sim.coldImpeller+(m.flows.coldChain.active?m.flows.coldChain.rate:0)*dt*26)%360;
const db=state.reducers?3.5:state.pressure;const bs=62*state.flowSpeed*(0.55+db/6);
Object.keys(segRecords).forEach(k=>{const r=segRecords[k];const f=m.flows[k];const vis=k!=='bypass'||state.bypassShown;r.active=f.active&&vis;r.rate=f.rate;r.kind=f.kind;const c=r.coreEl;if(r.active){c.setAttribute('stroke',f.kind==='hot'?HOT:COLD);c.style.opacity='0.6';c.style.animationPlayState='running';}else{c.style.opacity='0';c.style.animationPlayState='paused';}
const ls=(k.indexOf('riser')===0?62*state.flowSpeed*(0.55+state.pressure/6):bs)*(0.8+f.rate/20);let n=0;if(r.active){n=Math.max(2,Math.min(34,Math.round((r.len/(36/state.density))*(0.5+f.rate/14))));r.phase=(r.phase+(ls/r.len)*dt)%1;}
ensureParticles(r,n);const fa=f.kind==='hot'?'url(#pgradHot)':'url(#pgradCold)';
for(let i=0;i<r.circles.length;i++){const c=r.circles[i];if(i>=n){if(c.style.display!=='none')c.style.display='none';continue;}if(c.style.display==='none')c.style.display='';if(r.lastFill!==fa)c.setAttribute('fill',fa);const pr=(r.phase+i/n+jitterTable[i%40]*0.25/n)%1;const pt=r.pathEl.getPointAtLength(pr*r.len);const rad=state.pipeWidth*SEG_META[k].mult*0.26+1.6;c.setAttribute('cx',pt.x.toFixed(1));c.setAttribute('cy',pt.y.toFixed(1));c.setAttribute('r',rad.toFixed(1));c.setAttribute('opacity',(Math.min(1,pr*9,(1-pr)*9)*0.95).toFixed(2));}
r.lastFill=fa;});
refs.washerDrum.setAttribute('transform','rotate('+sim.drumAngle.toFixed(1)+' 1090 870)');
refs.meterHotImpeller.setAttribute('transform','rotate('+sim.hotImpeller.toFixed(1)+' 715 730.5)');
refs.meterColdImpeller.setAttribute('transform','rotate('+sim.coldImpeller.toFixed(1)+' 715 786.5)');
const ty=352-sim.tubLevel*160;refs.tubWaterRect.setAttribute('y',ty);refs.tubWaterRect.setAttribute('height',Math.max(0.1,352-ty+4));refs.tubWave.setAttribute('transform','translate(0 '+(ty-4).toFixed(1)+')');refs.tubWaterRect.setAttribute('opacity',sim.tubLevel>0.01?'0.5':'0');refs.tubWave.setAttribute('opacity',sim.tubLevel>0.02?'0.65':'0');
refs.tankWater.setAttribute('y',718-sim.tankLevel*52);refs.tankWater.setAttribute('height',Math.max(0.1,sim.tankLevel*52));
refs.washerWater.setAttribute('y',893-sim.washerWater*22);refs.washerWater.setAttribute('height',Math.max(0.1,sim.washerWater*22+2));
const th=Math.max(4,((sim.boilerTemp-20)/60)*136);refs.boilerThermo.setAttribute('y',248-th);refs.boilerThermo.setAttribute('height',th);
sim.uiTimer+=dt;if(sim.uiTimer>0.15){sim.uiTimer=0;refs.meterHotDigits.textContent=fmtMeter(sim.meterHotBase,sim.hotLiters);refs.meterColdDigits.textContent=fmtMeter(sim.meterColdBase,sim.coldLiters);refs.boilerTempText.textContent=Math.round(sim.boilerTemp)+'°';refs.chipTemp.textContent=Math.round(sim.boilerTemp)+'°';refs.chipFlow.textContent=m.consumption.toFixed(1);refs.boilerStatus.textContent=!state.valves.coldMain?'нет подачи':(heating?'нагрев…':(state.hotSource==='boiler'?'работает':'резерв'));refs.boilerLed.setAttribute('fill',!state.valves.coldMain?'#FF4D5E':(heating?'#FFB020':'#3DDC97'));refs.tankPercent.textContent=Math.round(sim.tankLevel*100)+'%';const pn={off:'выключена',fill:'набор воды',wash:'стирка',rinse:'полоскание',spin:'отжим'};refs.washerStatus.textContent=state.fixtures.washer?pn[sim.washerPhase]:'выключена';refs.washerLed.setAttribute('fill',state.fixtures.washer?(sim.washerPhase==='spin'?'#FFB020':'#3DDC97'):'#5F7896');
Object.keys(FIXTURE_META).forEach(k=>{const b=document.getElementById('rate-'+k);if(!b)return;let r=0;if(state.fixtures[k]){if(k==='washer')r=m.flows.washer.active?8:0;else if(k==='toilet')r=m.flows.toilet.active?6:0;else r=(m.hotAvailable?FIXTURE_META[k].hot:0)+(state.valves.coldMain?FIXTURE_META[k].cold:0);}b.textContent=state.fixtures[k]?r.toFixed(0)+' л/мин':'закрыт';});
refs.fxToilet.classList.toggle('running',state.fixtures.toilet&&state.valves.coldMain&&sim.tankLevel<1);}
requestAnimationFrame(tick);}

/* export */
function serialize(){const c=svg.cloneNode(true);c.setAttribute('xmlns','http://www.w3.org/2000/svg');c.setAttribute('width',SCENE_W);c.setAttribute('height',SCENE_H);c.setAttribute('viewBox','0 0 '+SCENE_W+' '+SCENE_H);c.classList.remove('building','dragging','editing');c.querySelectorAll('.hit').forEach(x=>x.remove());c.querySelectorAll('.edit-outline').forEach(x=>x.remove());c.setAttribute('style',svg.getAttribute('style')||'');return new XMLSerializer().serializeToString(c);}
function dl(b,f){const u=URL.createObjectURL(b);const a=document.createElement('a');a.href=u;a.download=f;document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(u),4000);}
document.getElementById('btnExportSvg').onclick=()=>{try{dl(new Blob([serialize()],{type:'image/svg+xml;charset=utf-8'}),'razvodka-red6.svg');toast('SVG сохранён.','ok');}catch(e){toast('Ошибка SVG.','danger');}};
document.getElementById('btnExportPng').onclick=()=>{try{const u=URL.createObjectURL(new Blob([serialize()],{type:'image/svg+xml;charset=utf-8'}));const im=new Image();im.onload=()=>{const cv=document.createElement('canvas');cv.width=SCENE_W*2;cv.height=SCENE_H*2;cv.getContext('2d').drawImage(im,0,0,cv.width,cv.height);URL.revokeObjectURL(u);cv.toBlob(b=>{if(b){dl(b,'razvodka-red6.png');toast('PNG сохранён.','ok');}},'image/png');};im.onerror=()=>{URL.revokeObjectURL(u);toast('Ошибка PNG.','danger');};im.src=u;}catch(e){toast('Ошибка PNG.','danger');}};

/* legend / cards / spec */
const legendItems=[
 {svg:'<rect x="4" y="10" width="36" height="12" rx="5" fill="url(#nickelGrad)" stroke="#4A5560" stroke-width="1.4"/><circle cx="13" cy="16" r="6" fill="url(#greenGrad)" stroke="#0E4A1C"/><circle cx="13" cy="16" r="3.4" fill="url(#redDiscGrad)"/><circle cx="31" cy="16" r="6" fill="url(#greenGrad)" stroke="#0E4A1C"/><circle cx="31" cy="16" r="3.4" fill="url(#blueDiscGrad)"/>',label:'Коллектор FAR<br>окантовка зелёная'},
 {svg:'<rect x="8" y="8" width="24" height="10" rx="3" fill="url(#brassGrad)" stroke="#3A2410"/><rect x="14" y="18" width="12" height="10" rx="2" fill="url(#brassGrad)" stroke="#3A2410"/><path d="M16,20 v6 m3,-6 v6 m3,-6 v6 M15,22 h10 M15,25 h10" stroke="#2A1808" stroke-width=".8"/>',label:'Фильтр тонкий<br>100 мкм'},
 {svg:'<line x1="4" y1="16" x2="36" y2="16" stroke="#8E99A6" stroke-width="10" stroke-linecap="round"/><line x1="4" y1="16" x2="36" y2="16" stroke="#F2F5F7" stroke-width="7" stroke-linecap="round"/>',label:'PPR домовой'},
 {svg:'<line x1="4" y1="16" x2="36" y2="16" stroke="#2A1608" stroke-width="10" stroke-linecap="round"/><line x1="4" y1="16" x2="36" y2="16" stroke="url(#copperGrad)" stroke-width="7" stroke-linecap="round"/>',label:'Медь Cu'},
 {svg:'<g transform="translate(20 16) rotate(90)">'+checkSymbol()+'</g>',label:'ОК по потоку<br>едет с прибором'},
 {svg:'<rect x="8" y="8" width="24" height="16" rx="4" fill="none" stroke="#FFB020" stroke-width="1.4" stroke-dasharray="4 3"/><path d="M20,12 v8 m-4,-4 h8" stroke="#FFB020" stroke-width="1.4"/>',label:'Свободная<br>перестановка'},
 {svg:'<line x1="4" y1="16" x2="36" y2="16" stroke="'+HOT+'" stroke-width="3" stroke-dasharray="3 6"/><circle cx="14" cy="16" r="3.4" fill="url(#pgradHot)"/><circle cx="28" cy="16" r="3.4" fill="url(#pgradHot)"/>',label:'Поток ГВС'},
 {svg:'<line x1="4" y1="16" x2="36" y2="16" stroke="'+COLD+'" stroke-width="3" stroke-dasharray="3 6"/><circle cx="14" cy="16" r="3.4" fill="url(#pgradCold)"/><circle cx="28" cy="16" r="3.4" fill="url(#pgradCold)"/>',label:'Поток ХВС'}
];
document.getElementById('legend').innerHTML=legendItems.map(i=>'<div class="legend-item"><svg viewBox="0 0 40 32">'+i.svg+'</svg><span>'+i.label+'</span></div>').join('');
const ADD=[
 {t:'Клапаны душа едут с прибором',d:'При переносе гигиенического душа оба ОК перемещаются вместе с ним и автоматически разворачиваются по потоку (в смеситель). Больше не остаются на старых позициях.',tag:'ИСПРАВЛЕНО'},
 {t:'Свободная перестановка по всему листу',d:'Никакой «песочницы»: прибор можно поставить в любое место чертежа. Трассы перестраиваются ортогонально с хопами, клапаны и подписи следуют за прибором. Если прибор выше коллектора — труба подходит снизу, если ниже — сверху.',tag:'СВОБОДНО'},
 {t:'Клик ЛКМ по приборам работает',d:'Причина была в захвате указателя для панорамы, который перехватывал клик. Теперь захват включается только после реального движения — простой клик открывает/закрывает прибор.',tag:'ИСПРАВЛЕНО'},
 {t:'Мобильная версия читаема',d:'На телефоне схема открывается сразу в увеличенном читаемом масштабе вокруг узла; панорама одним пальцем, зум щипком, двойной тап — вся схема. Панель и легенда не обрезаются.',tag:'МОБИЛЬНО'},
 {t:'Фильтры 100 мкм + редукторы + ОК',d:'После счётчиков на меди: ОК (защита стояка), редукторы 3.5 бар и латунные промывные фильтры 100 мкм с тумблером. Существующий ввод не трогаем.',tag:'ОБЯЗАТЕЛЬНО'},
 {t:'Зачем ОК на душе, если есть после счётчиков',d:'Счётчиковые защищают домовую сеть. Пара на душе — от перетока ГВС↔ХВС через смеситель при закрытой лейке; это ниже счётчиковых клапанов, поэтому они его не видят. Обе пары нужны.',tag:'ГИДРАВЛИКА'}
];
document.getElementById('cards').innerHTML=ADD.map((c,i)=>'<div class="card reveal" style="transition-delay:'+(i%3)*90+'ms"><div class="card-num">0'+(i+1)+' /</div><h3>'+c.t+'</h3><p>'+c.d+'</p><span class="tag">'+c.tag+'</span></div>').join('');
const SPEC=[['Существующий ввод PPR','—','не входит в работу'],['Заглушка PPR 25','2','последний этаж'],['Муфта PPR→Cu','2','граница работ'],['ОК 1/2″','5','после счётчиков ×2, бойлер, душ ×2'],['Редуктор 1/2″','2','тумблер'],['Фильтр тонкий 100 мкм','2','латунь, тумблер'],['Труба Cu 15×1','≈32 м','ветки'],['Коллектор FAR ГВС 3','1','красный диск'],['Коллектор FAR ХВС 5','1','синий диск'],['Бойлер 80 л','1','подводы снизу'],['Кран бойлера','2','вход/выход'],['ПК 6 бар','1','со сливом'],['Гильза в стене','5','переходы'],['Смеситель раковины','1','ГВС слева'],['Ванна+смеситель','1','ГВС слева'],['Гиг. душ','1','ОК ×2'],['Унитаз','1','крайняя правая'],['Стиральная машина','1','ХВС']];
document.getElementById('specBody').innerHTML=SPEC.map((r,i)=>'<tr><td>'+String(i+1).padStart(2,'0')+'</td><td>'+r[0]+'</td><td>'+r[1]+'</td><td>'+r[2]+'</td></tr>').join('');

document.addEventListener('keydown',e=>{if(e.target.tagName==='INPUT'||e.target.tagName==='TEXTAREA')return;const ks=['sink','bath','washer','hyg','toilet'];const d=parseInt(e.key,10);if(d>=1&&d<=5)toggleFixture(ks[d-1]);else if(e.key==='r'||e.key==='R'||e.key==='к')playBuild();else if(e.key==='f'||e.key==='F'||e.key==='а')fitView();else if(e.key==='e'||e.key==='E'||e.key==='у'){state.editMode=!state.editMode;sync();}else if(e.key==='Escape')refs.tooltip.classList.remove('show');});
const ro=new IntersectionObserver(en=>{en.forEach(x=>{if(x.isIntersecting){x.target.classList.add('revealed');ro.unobserve(x.target);}});},{threshold:0.12});
document.querySelectorAll('.reveal').forEach(el=>ro.observe(el));
const navLinks=document.querySelectorAll('nav a');
const so=new IntersectionObserver(en=>{en.forEach(x=>{if(!x.isIntersecting)return;navLinks.forEach(l=>l.classList.toggle('active',l.getAttribute('href')==='#'+x.target.id));});},{rootMargin:'-40% 0px -50% 0px'});
['scheme','additions','qa','deploy','modes','spec'].forEach(id=>{const el=document.getElementById(id);if(el)so.observe(el);});

/* start: mobile opens zoomed to the node for readability */
if(prefersReducedMotion)document.getElementById('rngSpeed').value=state.flowSpeed;
sync();
if(innerWidth<700){view.x=380;view.y=250;view.w=820;view.h=SCENE_H*(820/SCENE_W);applyView();}else fitView();
playBuild();
requestAnimationFrame(t=>{lastFrame=t;requestAnimationFrame(tick);});
})();
</script>
</body>
</html>


Copyright (c) 2026 NTRN-DEV. All rights reserved.

This code is published for viewing purposes only. Copying, modification, distribution, sublicensing, or commercial use of this software or its parts without explicit written permission from the author is strictly prohibited.
