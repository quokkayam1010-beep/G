<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>사격 아레나 - 멀티플레이</title>
<style>
:root{--card:#fff;--ink:#14171C;--muted:#5B6470;--accent:#FF4655;--on:#fff;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light;}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--card:#181B21;--ink:#ECEEF1;--muted:#98A1AD;color-scheme:dark;}}
:root[data-theme="dark"]{--card:#181B21;--ink:#ECEEF1;--muted:#98A1AD;color-scheme:dark;}
*,*::before,*::after{box-sizing:inherit;}
html,body{margin:0;height:100%;overflow:hidden;background:#9fb4c9;font-family:system-ui,-apple-system,"Apple SD Gothic Neo","Noto Sans KR",sans-serif;-webkit-user-select:none;user-select:none;-webkit-touch-callout:none;}
canvas{position:fixed;inset:0;width:100%;height:100%;touch-action:none;display:block;}
#hud{position:fixed;left:0;right:0;top:calc(env(safe-area-inset-top,0px) + 12px);display:flex;justify-content:space-between;padding:0 16px;color:#fff;font-weight:600;font-size:17px;text-shadow:0 1px 3px rgba(0,0,0,.6);pointer-events:none;font-variant-numeric:tabular-nums;}
#room-badge{position:fixed;left:16px;top:calc(env(safe-area-inset-top,0px) + 44px);padding:6px 10px;border-radius:8px;background:rgba(0,0,0,.78);color:#fff;font-size:13px;font-weight:600;cursor:pointer;z-index:15;}
#room-badge[hidden]{display:none;}
#cross{position:fixed;left:50%;top:50%;width:0;height:0;pointer-events:none;--c:#fff;}
#cross i,#cross::before,#cross::after{content:"";position:absolute;background:var(--c);box-shadow:0 0 2px #000;}
#cross::before{width:12px;height:2px;left:-6px;top:-1px;}
#cross::after{width:2px;height:12px;left:-1px;top:-6px;}
#cross.hit{--c:var(--accent);}
#ammo{position:fixed;right:16px;bottom:calc(env(safe-area-inset-bottom,0px) + 128px);color:#fff;font-weight:600;text-shadow:0 1px 3px rgba(0,0,0,.6);pointer-events:none;}
#inv-badge{position:fixed;left:50%;top:calc(env(safe-area-inset-top,0px) + 44px);transform:translateX(-50%);background:rgba(59,130,246,.85);color:#fff;padding:5px 12px;border-radius:14px;font-size:13px;font-weight:700;pointer-events:none;z-index:5;}
#inv-badge[hidden]{display:none;}
#lock-hint{position:fixed;left:50%;bottom:calc(env(safe-area-inset-bottom,0px) + 28px);transform:translateX(-50%);background:rgba(20,23,28,.65);color:#fff;padding:7px 14px;border-radius:16px;font-size:13px;font-weight:600;pointer-events:none;z-index:6;white-space:nowrap;}
#lock-hint[hidden]{display:none;}
body.touch #lock-hint{display:none!important;}
#hurt{position:fixed;inset:0;pointer-events:none;opacity:0;transition:opacity .4s;background:radial-gradient(transparent 45%,rgba(255,70,85,.75));}
#stick{position:fixed;left:24px;bottom:calc(env(safe-area-inset-bottom,0px) + 28px);width:110px;height:110px;border-radius:50%;background:rgba(255,255,255,.28);border:2px solid rgba(255,255,255,.7);touch-action:none;display:none;}
#knob{position:absolute;left:35px;top:35px;width:40px;height:40px;border-radius:50%;background:rgba(255,255,255,.9);}
#fire{position:fixed;right:24px;bottom:calc(env(safe-area-inset-bottom,0px) + 36px);width:84px;height:84px;border-radius:50%;background:var(--accent);color:var(--on);border:3px solid #fff;font:600 16px inherit;touch-action:none;display:none;}
#jump-btn{position:fixed;right:120px;bottom:calc(env(safe-area-inset-bottom,0px) + 44px);width:64px;height:64px;border-radius:50%;background:rgba(255,255,255,.32);color:#fff;border:2px solid rgba(255,255,255,.8);font:600 14px inherit;touch-action:none;display:none;text-shadow:0 1px 2px rgba(0,0,0,.5);}
#crouch-btn{position:fixed;right:196px;bottom:calc(env(safe-area-inset-bottom,0px) + 44px);width:64px;height:64px;border-radius:50%;background:rgba(20,23,28,.45);color:#fff;border:2px solid rgba(255,255,255,.8);font:600 14px inherit;touch-action:none;display:none;text-shadow:0 1px 2px rgba(0,0,0,.5);}
#crouch-btn.active{background:var(--accent);border-color:#fff;}
#zoom-btn{position:fixed;right:196px;bottom:calc(env(safe-area-inset-bottom,0px) + 116px);width:64px;height:48px;border-radius:16px;background:rgba(20,23,28,.55);color:#fff;border:2px solid rgba(255,255,255,.85);font:600 13px inherit;touch-action:none;display:none;text-shadow:0 1px 2px rgba(0,0,0,.5);}
#zoom-btn.active{background:var(--accent);}
#scope-overlay{position:fixed;inset:0;z-index:4;pointer-events:none;display:none;}
#scope-overlay.active{display:block;}
#scope-overlay:before{content:"";position:absolute;left:50%;top:50%;width:min(86vmin,760px);height:min(86vmin,760px);transform:translate(-50%,-50%);border:2px solid rgba(255,255,255,.92);border-radius:50%;box-shadow:0 0 0 100vmax rgba(0,0,0,.78),inset 0 0 16px rgba(0,0,0,.35);}
#scope-overlay:after{content:"";position:absolute;left:50%;top:50%;width:min(86vmin,760px);height:1px;transform:translate(-50%,-50%);background:rgba(255,255,255,.82);box-shadow:0 -1px 0 rgba(20,23,28,.65);}
#scope-vline{position:absolute;left:50%;top:50%;height:min(86vmin,760px);width:1px;transform:translate(-50%,-50%);background:rgba(255,255,255,.82);box-shadow:1px 0 0 rgba(20,23,28,.65);}
#scope-dot{position:absolute;left:50%;top:50%;width:5px;height:5px;border:1px solid #fff;border-radius:50%;transform:translate(-50%,-50%);box-shadow:0 0 2px #000;}
.card.voting #pname,.card.voting #mapseg,.card.voting #seg,.card.voting #go,.card.voting #host-btn,.card.voting .mp-row{display:none;}
#vote-ui[hidden]{display:none;}
#vote-ui{margin-top:10px;}
.vote-title{font-size:14px;font-weight:700;margin:0 0 8px;color:var(--ink);}
.vote-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:7px;}
.vote-choice{padding:10px 4px!important;font-size:13px!important;background:transparent!important;color:var(--ink)!important;border:1.5px solid var(--muted)!important;}
.vote-choice.selected{background:var(--accent)!important;color:#fff!important;border-color:var(--accent)!important;}
.vote-note{margin:8px 0 0!important;font-size:12px!important;color:var(--muted)!important;}
@media (orientation:landscape) and (max-height:560px){
  #ov{padding:6px 10px;align-items:center;overflow-y:auto;}
  .card.voting{width:min(560px,100%);max-height:calc(100dvh - 12px);padding:10px 14px;overflow-y:auto;}
  .card.voting h1{font-size:19px;line-height:1.15;margin:0 0 4px;}
  .card.voting #op{display:block;font-size:12px;line-height:1.25;margin:0 0 6px;}
  .card.voting .mp-box{margin-top:0;padding-top:5px;}
  .card.voting #mp-status{margin:2px 0 0;min-height:14px;font-size:11px;line-height:1.2;}
  .card.voting #vote-ui{margin-top:4px;}
  .card.voting .vote-title{font-size:12px;margin-bottom:3px;}
  .card.voting .vote-grid{gap:5px;}
  .card.voting .vote-choice{padding:7px 3px!important;font-size:12px!important;line-height:1.15;}
  .card.voting .vote-note{margin-top:4px!important;font-size:10px!important;line-height:1.2;}
}
@media (orientation:landscape) and (max-height:560px){
  #ov:not([hidden]){padding:6px 10px;align-items:center;overflow-y:auto;}
  #ov .card:not(.voting){
    width:min(680px,100%);max-width:680px;max-height:calc(100dvh - 12px);
    padding:10px 14px;overflow-y:auto;display:grid;
    grid-template-columns:1fr 1fr;column-gap:12px;row-gap:5px;align-content:center;
  }
  #ov .card:not(.voting) h1,#ov .card:not(.voting) p,#ov .card:not(.voting) .pname,
  #ov .card:not(.voting) .mp-box{grid-column:1/-1;}
  #ov .card:not(.voting) h1{font-size:19px;line-height:1.15;margin:0;}
  #ov .card:not(.voting) p{font-size:11px;line-height:1.25;margin:0;}
  #ov .card:not(.voting) .pname{padding:7px 9px;margin:0;font-size:13px;}
  #ov .card:not(.voting) .seg{gap:5px;margin:0;}
  #ov .card:not(.voting) .seg button{padding:6px 2px;font-size:12px;}
  #ov .card:not(.voting) #go{grid-column:1/-1;padding:8px;margin:0;font-size:13px;}
  #ov .card:not(.voting) .mp-box{margin:0;padding-top:5px;display:grid;grid-template-columns:1fr 1fr;gap:5px;align-items:center;}
  #ov .card:not(.voting) .mp-box>.ghost{grid-column:1/-1;margin:0;padding:7px;font-size:13px;}
  #ov .card:not(.voting) .mp-row{margin:0;gap:5px;}
  #ov .card:not(.voting) .mp-row input{padding:7px 8px;font-size:12px;}
  #ov .card:not(.voting) .mp-row button{padding:7px 10px;font-size:12px;}
  #ov .card:not(.voting) #mp-status{grid-column:1/-1;margin:0;min-height:14px;font-size:11px;}
}
@media (orientation:landscape) and (max-height:420px){
  #ov .card:not(.voting){row-gap:3px;padding:7px 12px;}
  #ov .card:not(.voting) p{font-size:10px;line-height:1.15;}
  #ov .card:not(.voting) .seg button{padding:4px 2px;font-size:11px;}
  #ov .card:not(.voting) .mp-box>.ghost,#ov .card:not(.voting) #go{padding:6px;font-size:12px;}
}
@media (orientation:portrait) and (max-width:600px) and (max-height:900px){
  #ov{padding:10px;align-items:center;overflow-y:auto;}
  #ov .card:not(.voting){
    width:100%;max-width:420px;max-height:calc(100dvh - 20px);
    padding:16px 16px 14px;overflow-y:auto;
  }
  #ov .card:not(.voting) h1{font-size:20px;margin:0 0 6px;}
  #ov .card:not(.voting) p{
    font-size:11px;line-height:1.28;margin:0 0 7px;
    display:block;overflow:visible;
  }
  #ov .card:not(.voting) .pname{padding:8px 10px;margin:0 0 8px;font-size:14px;}
  #ov .card:not(.voting) .seg{gap:6px;margin:0 0 8px;}
  #ov .card:not(.voting) .seg button{padding:7px 3px;font-size:12px;}
  #ov .card:not(.voting) #go{padding:9px;margin:0;font-size:14px;}
  #ov .card:not(.voting) .mp-box{margin-top:8px;padding-top:8px;}
  #ov .card:not(.voting) .mp-box>.ghost{margin-top:0;padding:9px;font-size:13px;}
  #ov .card:not(.voting) .mp-row{gap:6px;margin-top:6px;}
  #ov .card:not(.voting) .mp-row input{padding:8px 9px;font-size:13px;}
  #ov .card:not(.voting) .mp-row button{padding:8px 11px;font-size:13px;}
  #ov .card:not(.voting) #mp-status{margin:4px 0 0;min-height:14px;font-size:11px;}
}
@media (orientation:portrait) and (max-width:600px) and (max-height:700px){
  #ov{padding:6px;}
  #ov .card:not(.voting){max-height:calc(100dvh - 12px);padding:11px 13px 10px;}
  #ov .card:not(.voting) h1{font-size:18px;margin-bottom:4px;}
  #ov .card:not(.voting) p{display:block;overflow:visible;margin-bottom:6px;font-size:10px;line-height:1.18;}
  #ov .card:not(.voting) .pname{padding:7px 9px;margin-bottom:6px;}
  #ov .card:not(.voting) .seg{margin-bottom:6px;}
  #ov .card:not(.voting) .seg button{padding:5px 2px;font-size:11px;}
  #ov .card:not(.voting) #go{padding:7px;}
  #ov .card:not(.voting) .mp-box{margin-top:6px;padding-top:6px;}
  #ov .card:not(.voting) .mp-box>.ghost{padding:7px;font-size:12px;}
}
#auto-btn{position:fixed;right:120px;bottom:calc(env(safe-area-inset-bottom,0px) + 116px);padding:8px 14px;border-radius:18px;background:var(--accent);color:#fff;border:2px solid rgba(255,255,255,.85);font:600 13px inherit;touch-action:none;display:none;text-shadow:0 1px 2px rgba(0,0,0,.5);}
#auto-btn.off{background:rgba(20,23,28,.55);}
.touch #stick,.touch #fire,.touch #jump-btn,.touch #crouch-btn,.touch #auto-btn,.touch #zoom-btn{display:block;}
#ov{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(10,14,20,.55);padding:24px;z-index:10;}
#ov[hidden]{display:none;}
.card{background:var(--card);color:var(--ink);border-radius:16px;padding:24px 22px;max-width:360px;width:100%;max-height:92vh;overflow-y:auto;}
.card h1{font-size:22px;margin:0 0 10px;letter-spacing:-.02em;}
.card p{margin:0 0 16px;color:var(--muted);line-height:1.55;font-size:14px;}
.card button{width:100%;font:600 15px inherit;padding:12px;border:0;border-radius:10px;background:var(--accent);color:var(--on);cursor:pointer;}
.card button:disabled{opacity:.6;cursor:not-allowed;}
.card button:focus-visible{outline:2px solid var(--ink);outline-offset:3px;}
.card .seg{display:flex;gap:8px;margin:0 0 12px;}
.card .seg button{flex:1;width:auto;padding:9px 0;font-size:14px;background:transparent;color:var(--ink);border:1.5px solid var(--muted);}
.card .seg button[aria-pressed="true"]{background:var(--accent);color:var(--on);border-color:var(--accent);}
.card .ghost{margin-top:8px;background:transparent;color:var(--ink);border:1.5px solid var(--muted);}
.card .pname{width:100%;margin:0 0 12px;padding:10px 12px;border-radius:10px;border:1.5px solid var(--muted);background:transparent;color:var(--ink);font:600 15px inherit;-webkit-user-select:text;user-select:text;}
.mp-box{margin-top:12px;padding-top:12px;border-top:1px solid rgba(128,128,128,.25);}
.mp-row{display:flex;gap:8px;margin-top:8px;}
.mp-row input{flex:1;min-width:0;padding:10px 12px;border-radius:10px;border:1.5px solid var(--muted);background:transparent;color:var(--ink);font:600 15px inherit;text-transform:uppercase;letter-spacing:.08em;}
.mp-row button{width:auto;padding:10px 16px;white-space:nowrap;}
#mp-status{margin:8px 0 0;font-size:13px;color:var(--accent);min-height:18px;}
.mode-buttons{display:grid;grid-template-columns:1fr;gap:10px;margin-top:12px;}
.menu-back{margin-top:8px;}
#main-menu,#single-panel,#multi-panel{width:100%;}
#single-panel[hidden],#multi-panel[hidden],#main-menu[hidden]{display:none!important;}
#single-panel #go{margin-top:0;}
#multi-panel.mp-box{margin-top:0;}
@media (min-width:650px){.mode-buttons{grid-template-columns:1fr 1fr;}}

#quit{position:fixed;right:16px;top:calc(env(safe-area-inset-top,0px) + 44px);padding:6px 12px;border-radius:8px;border:0;background:rgba(0,0,0,.72);color:#fff;font:600 14px inherit;cursor:pointer;z-index:20;pointer-events:auto;}
#quit[hidden]{display:none;}
#toast{position:fixed;left:50%;bottom:calc(env(safe-area-inset-bottom,0px) + 165px);transform:translateX(-50%);background:rgba(20,23,28,.85);color:#fff;padding:8px 14px;border-radius:20px;font-size:13px;font-weight:600;opacity:0;pointer-events:none;transition:opacity .25s;z-index:20;}


#ov:not([hidden]) .card:not(.voting){text-align:center;display:flex;flex-direction:column;align-items:stretch;justify-content:center;gap:9px;}
#ov:not([hidden]) .card:not(.voting)>h1,#ov:not([hidden]) .card:not(.voting)>p{text-align:center;margin-bottom:2px;}
#main-menu,#single-panel,#multi-panel,#settings-panel,#help-panel{width:100%;}
#main-menu[hidden],#single-panel[hidden],#multi-panel[hidden],#settings-panel[hidden],#help-panel[hidden]{display:none!important;}
.mode-buttons{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:2px;}
.mode-buttons button{margin:0!important;}
.sub-panel{display:flex;flex-direction:column;gap:8px;width:100%;}
.sub-panel h2{font-size:18px;text-align:center;margin:0 0 3px;}
.help-text{text-align:left;font-size:13px;line-height:1.4;}
.help-text p{margin:0 0 7px;}
.help-text p:last-child{margin-bottom:0;}
#single-panel .seg{margin:0 0 7px;}
#single-panel #go{margin:0;}
#multi-panel.mp-box{margin:0;padding-top:7px;text-align:center;}
#multi-panel .mp-row{margin-top:7px;}
@media (orientation:landscape) and (max-height:560px){.help-text{font-size:11px;line-height:1.2}.help-text p{margin-bottom:4px}.sub-panel h2{font-size:16px}.mode-buttons{gap:5px}}
@media (orientation:portrait) and (max-width:600px){.help-text{font-size:12px;line-height:1.3}.help-text p{margin-bottom:5px}}


#ov:not([hidden]) .card:not(.voting){margin:auto;text-align:center;}
#ov:not([hidden]) .card:not(.voting)>p{text-align:center;}
#ov:not([hidden]) .card:not(.voting) .mode-buttons{max-width:100%;}
@media (orientation:portrait) and (max-width:600px){
 #ov:not([hidden]){align-items:center;}
 #ov:not([hidden]) .card:not(.voting){max-height:calc(100dvh - 24px);}
}


/* Diep.io-inspired game lobby, retaining this game's language and functions */
#ov{background:rgba(10,14,20,.4);}
#ov:not([hidden]) .card.home-screen{
 width:min(760px,calc(100vw - 32px));max-width:760px;max-height:calc(100dvh - 28px);
 padding:24px clamp(20px,5vw,52px);gap:12px;overflow-y:auto;
 border:1px solid rgba(255,255,255,.28);border-radius:16px;
 background:rgba(52,57,64,.82);color:#fff;
 box-shadow:0 12px 44px rgba(0,0,0,.32);backdrop-filter:blur(6px);
}
#ov:not([hidden]) .card.home-screen h1{margin:0;text-align:center;color:#fff;font-size:clamp(34px,5vw,54px);font-weight:900;letter-spacing:.01em;text-shadow:0 3px 0 #414141,0 5px 0 rgba(0,0,0,.55);}
#ov:not([hidden]) .card.home-screen #op{margin:0;text-align:center;color:rgba(255,255,255,.85);font-size:14px;line-height:1.35;}
#ov:not([hidden]) .card.home-screen #main-menu{display:flex;flex-direction:column;gap:11px;}
#ov:not([hidden]) .card.home-screen .pname{margin:0;padding:13px 15px;background:#fff;color:#333;border:3px solid #d4d4d4;border-radius:8px;text-align:center;font-size:17px;font-weight:700;}
#ov:not([hidden]) .card.home-screen .pname::placeholder{color:#777;}
#ov:not([hidden]) .card.home-screen .mode-buttons{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:0;}
#ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:58px;margin:0!important;padding:12px;background:#59a9d0;color:#fff;border:3px solid #347a9c;border-radius:8px;font-size:18px;font-weight:850;text-shadow:0 2px 0 rgba(0,0,0,.45);box-shadow:0 4px 0 rgba(0,0,0,.2);}
#ov:not([hidden]) .card.home-screen .mode-buttons #single-mode-btn{background:#82d66c;border-color:#579c47;}
#ov:not([hidden]) .card.home-screen .mode-buttons #multi-mode-btn{background:#59a9d0;border-color:#347a9c;}
#ov:not([hidden]) .card.home-screen .mode-buttons #settings-mode-btn,#ov:not([hidden]) .card.home-screen .mode-buttons #help-mode-btn{min-height:42px;padding:8px;background:#555b63;border-color:#3d4248;font-size:14px;box-shadow:none;}
#ov:not([hidden]) .card.home-screen .mode-buttons button:active{transform:translateY(2px);box-shadow:none;}
#ov:not([hidden]) .card:not(.voting):not(.home-screen){background:rgba(255,255,255,.97);color:var(--ink);}
@media (orientation:landscape) and (max-height:560px){
 #ov:not([hidden]) .card.home-screen{width:min(850px,calc(100vw - 28px));padding:11px 28px;gap:6px;}
 #ov:not([hidden]) .card.home-screen h1{font-size:clamp(25px,5vh,36px);}
 #ov:not([hidden]) .card.home-screen #op{font-size:12px;}
 #ov:not([hidden]) .card.home-screen #main-menu{gap:6px;}
 #ov:not([hidden]) .card.home-screen .pname{padding:8px 12px;font-size:14px;}
 #ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:40px;padding:7px;font-size:15px;}
 #ov:not([hidden]) .card.home-screen .mode-buttons #settings-mode-btn,#ov:not([hidden]) .card.home-screen .mode-buttons #help-mode-btn{min-height:30px;font-size:12px;}
}
@media (orientation:portrait) and (max-width:600px){
 #ov:not([hidden]) .card.home-screen{width:min(420px,calc(100vw - 24px));padding:19px 16px;gap:10px;}
 #ov:not([hidden]) .card.home-screen h1{font-size:36px;}
 #ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:53px;font-size:15px;}
}


#ov:not([hidden]) .card.home-screen #op:empty{display:none;}

/* Landing lobby: keep the reference-style menu compact and vertically centered */
#ov:not([hidden]) .card.home-screen #op{display:none!important;}
#ov:not([hidden]){align-items:center;justify-content:center;overflow-y:auto;padding:12px;}
#ov:not([hidden]) .card.home-screen{
  width:min(760px,calc(100vw - 28px));
  max-height:calc(100dvh - 24px);
  overflow-y:auto;
  padding:20px clamp(18px,4vw,42px);
  gap:10px;
}
#ov:not([hidden]) .card.home-screen h1{margin:0;line-height:1.1;}
#ov:not([hidden]) .card.home-screen #main-menu{gap:9px;}
#ov:not([hidden]) .card.home-screen .pname{padding:10px 12px;}
#ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:50px;padding:9px;}
@media (orientation:portrait) and (max-width:600px){
  #ov:not([hidden]){padding:10px;}
  #ov:not([hidden]) .card.home-screen{width:calc(100vw - 20px);max-height:calc(100dvh - 20px);padding:17px 14px;gap:8px;}
  #ov:not([hidden]) .card.home-screen h1{font-size:32px;}
  #ov:not([hidden]) .card.home-screen .mode-buttons{gap:7px;}
  #ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:46px;font-size:14px;}
}
@media (orientation:landscape) and (max-height:560px){
  #ov:not([hidden]) .card.home-screen{width:min(850px,calc(100vw - 28px));max-height:calc(100dvh - 14px);padding:8px 24px;gap:5px;}
  #ov:not([hidden]) .card.home-screen h1{font-size:clamp(23px,5vh,32px);}
  #ov:not([hidden]) .card.home-screen #main-menu{gap:5px;}
  #ov:not([hidden]) .card.home-screen .pname{padding:7px 10px;font-size:14px;}
  #ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:36px;padding:5px;font-size:13px;}
}


/* reference-inspired start lobby */
#ov{background:rgba(10,14,20,.38);}
#ov:not([hidden]) .card.home-screen{width:min(820px,calc(100vw - 28px));max-width:820px;max-height:calc(100dvh - 24px);padding:24px clamp(18px,4vw,48px);gap:15px;overflow-y:auto;border:1px solid rgba(255,255,255,.28);border-radius:16px;background:rgba(45,51,59,.84);color:#fff;box-shadow:0 12px 42px rgba(0,0,0,.32);backdrop-filter:blur(6px);}
#ov:not([hidden]) .card.home-screen h1{margin:0;text-align:center;color:#fff;font-size:clamp(34px,5vw,54px);font-weight:900;text-shadow:0 3px 0 #454545,0 6px 16px rgba(0,0,0,.35);}
#ov:not([hidden]) .card.home-screen #op{display:none!important;}
#ov:not([hidden]) .card.home-screen #main-menu{display:flex;flex-direction:column;gap:13px;}
.home-selectors{display:grid;grid-template-columns:1fr 1fr;gap:12px;}
.selector-group{text-align:left;min-width:0;}
.selector-group>label{display:block;margin:0 0 5px;color:#fff;font-size:14px;font-weight:800;text-shadow:0 1px 2px #333;}
#ov:not([hidden]) .card.home-screen .selector-group .seg{display:flex;gap:4px;margin:0;padding:4px;background:rgba(20,24,29,.58);border:1px solid rgba(255,255,255,.17);border-radius:8px;}
#ov:not([hidden]) .card.home-screen .selector-group .seg button{flex:1;min-width:0;margin:0;padding:10px 3px;border:1px solid transparent;border-radius:6px;background:transparent;color:#fff;font-size:13px;font-weight:700;}
#ov:not([hidden]) .card.home-screen .selector-group .seg button[aria-pressed="true"]{background:#83d96c;color:#203022;border-color:#64b951;}
#ov:not([hidden]) .card.home-screen .pname{margin:0;padding:12px 14px;border:2px solid #d4d7db;border-radius:8px;background:#fff;color:#333;text-align:left;font-size:16px;}
#ov:not([hidden]) .card.home-screen .mode-buttons{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin:0;}
#ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:54px;margin:0!important;padding:10px;background:#59a9d0;color:#fff;border:2px solid #3986a7;border-radius:8px;font-size:17px;font-weight:850;text-shadow:0 1px 2px #345;box-shadow:0 3px 0 rgba(0,0,0,.2);}
#ov:not([hidden]) .card.home-screen .mode-buttons #single-mode-btn{background:#79d568;border-color:#57a849;color:#18301a;}
#ov:not([hidden]) .card.home-screen .mode-buttons #multi-mode-btn{background:#55a9d5;border-color:#377fa5;}
#ov:not([hidden]) .card.home-screen .mode-buttons #settings-mode-btn,#ov:not([hidden]) .card.home-screen .mode-buttons #help-mode-btn{min-height:38px;padding:7px;background:rgba(255,255,255,.14);border-color:rgba(255,255,255,.18);font-size:13px;box-shadow:none;}
#ov:not([hidden]) .card:not(.voting):not(.home-screen){background:rgba(255,255,255,.97);color:var(--ink);}
@media (orientation:landscape) and (max-height:560px){
 #ov:not([hidden]) .card.home-screen{width:min(880px,calc(100vw - 24px));max-height:calc(100dvh - 14px);padding:10px 26px;gap:7px;}
 #ov:not([hidden]) .card.home-screen h1{font-size:clamp(24px,5vh,34px);}
 #ov:not([hidden]) .card.home-screen #main-menu{gap:7px;}
 .selector-group>label{font-size:11px;margin-bottom:2px;}
 #ov:not([hidden]) .card.home-screen .selector-group .seg{padding:2px;}
 #ov:not([hidden]) .card.home-screen .selector-group .seg button{padding:6px 2px;font-size:11px;}
 #ov:not([hidden]) .card.home-screen .pname{padding:7px 10px;font-size:13px;}
 #ov:not([hidden]) .card.home-screen .mode-buttons{gap:5px;}
 #ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:34px;padding:5px;font-size:13px;}
 #ov:not([hidden]) .card.home-screen .mode-buttons #settings-mode-btn,#ov:not([hidden]) .card.home-screen .mode-buttons #help-mode-btn{min-height:27px;font-size:11px;}
}
@media (orientation:portrait) and (max-width:600px){
 #ov:not([hidden]) .card.home-screen{width:calc(100vw - 20px);max-height:calc(100dvh - 20px);padding:16px 13px;gap:10px;}
 #ov:not([hidden]) .card.home-screen h1{font-size:34px;}
 .home-selectors{gap:7px;}
 .selector-group>label{font-size:12px;}
 #ov:not([hidden]) .card.home-screen .selector-group .seg button{padding:8px 2px;font-size:11px;}
 #ov:not([hidden]) .card.home-screen .mode-buttons{gap:7px;}
 #ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:47px;font-size:14px;}
}


/* Full-screen lobby: use the whole viewport, with a calm centered control column */
#ov:not([hidden]){position:fixed;inset:0;padding:0;overflow:auto;display:flex;align-items:stretch;justify-content:stretch;background:rgba(12,18,26,.38);}
#ov:not([hidden]) .card.home-screen{
  width:100%;max-width:none;height:100%;max-height:none;min-height:100%;
  margin:0;padding:clamp(22px,5vh,54px) clamp(18px,6vw,84px);
  border:0;border-radius:0;overflow-y:auto;box-shadow:none;
  background:linear-gradient(180deg,rgba(20,28,38,.36),rgba(20,28,38,.58));
  backdrop-filter:blur(2px);display:flex;flex-direction:column;justify-content:center;align-items:center;gap:clamp(14px,3vh,28px);
}
#ov:not([hidden]) .card.home-screen h1{width:100%;font-size:clamp(36px,6vw,62px);line-height:1.05;}
#ov:not([hidden]) .card.home-screen #main-menu{width:min(100%,720px);display:flex;flex-direction:column;gap:clamp(12px,2.3vh,20px);}
#ov:not([hidden]) .card.home-screen .home-selectors{gap:clamp(10px,2vw,18px);}
#ov:not([hidden]) .card.home-screen .selector-group>label{font-size:clamp(14px,1.5vw,17px);margin:0 0 7px 2px;}
#ov:not([hidden]) .card.home-screen .selector-group .seg{padding:5px;gap:5px;}
#ov:not([hidden]) .card.home-screen .selector-group .seg button{min-height:clamp(46px,7vh,62px);font-size:clamp(13px,1.5vw,16px);}
#ov:not([hidden]) .card.home-screen .pname{min-height:clamp(48px,7vh,62px);padding:12px 16px;font-size:clamp(15px,1.7vw,18px);}
#ov:not([hidden]) .card.home-screen .mode-buttons{gap:clamp(8px,1.5vh,12px);}
#ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:clamp(52px,8vh,70px);font-size:clamp(15px,1.8vw,19px);}
#ov:not([hidden]) .card.home-screen .mode-buttons #settings-mode-btn,
#ov:not([hidden]) .card.home-screen .mode-buttons #help-mode-btn{min-height:clamp(40px,5vh,50px);font-size:clamp(13px,1.4vw,15px);}
@media (orientation:portrait) and (max-width:600px){
  #ov:not([hidden]) .card.home-screen{padding:24px 18px calc(24px + env(safe-area-inset-bottom,0px));gap:24px;}
  #ov:not([hidden]) .card.home-screen h1{font-size:clamp(34px,10vw,48px);}
  #ov:not([hidden]) .card.home-screen #main-menu{width:min(100%,480px);gap:16px;}
  #ov:not([hidden]) .card.home-screen .home-selectors{grid-template-columns:1fr;gap:12px;}
  #ov:not([hidden]) .card.home-screen .selector-group .seg button{min-height:48px;font-size:13px;}
  #ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:54px;font-size:15px;}
}
@media (orientation:landscape) and (max-height:560px){
  #ov:not([hidden]) .card.home-screen{padding:12px 26px;gap:9px;}
  #ov:not([hidden]) .card.home-screen h1{font-size:clamp(27px,7vh,40px);}
  #ov:not([hidden]) .card.home-screen #main-menu{width:min(100%,820px);gap:7px;}
  #ov:not([hidden]) .card.home-screen .home-selectors{grid-template-columns:1fr 1fr;gap:12px;}
  #ov:not([hidden]) .card.home-screen .selector-group>label{margin-bottom:3px;font-size:12px;}
  #ov:not([hidden]) .card.home-screen .selector-group .seg{padding:2px;}
  #ov:not([hidden]) .card.home-screen .selector-group .seg button{min-height:34px;padding:4px 2px;font-size:11px;}
  #ov:not([hidden]) .card.home-screen .pname{min-height:38px;padding:7px 10px;font-size:13px;}
  #ov:not([hidden]) .card.home-screen .mode-buttons{gap:6px;}
  #ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:38px;padding:6px;font-size:14px;}
  #ov:not([hidden]) .card.home-screen .mode-buttons #settings-mode-btn,
  #ov:not([hidden]) .card.home-screen .mode-buttons #help-mode-btn{min-height:30px;font-size:11px;}
}


#main-menu,#single-panel,#multi-panel,#settings-panel,#help-panel{width:min(100%,720px);margin:0 auto;}
#main-menu[hidden],#single-panel[hidden],#multi-panel[hidden],#settings-panel[hidden],#help-panel[hidden]{display:none!important;}
#single-panel{display:flex;flex-direction:column;gap:14px;}
#single-panel .home-selectors{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
#single-panel .selector-group{text-align:left;min-width:0;}
#single-panel .selector-group>label{display:block;margin:0 0 6px;color:var(--ink);font-weight:700;}
#single-panel .selector-group .seg{display:flex;gap:5px;margin:0;padding:4px;border-radius:10px;background:rgba(128,128,128,.12);}
#single-panel .selector-group .seg button{flex:1;min-width:0;padding:10px 4px;font-size:13px;}
#single-panel #go,#single-panel .menu-back{margin:0;}
#multi-panel.mp-box{width:min(100%,720px);margin:0 auto;padding-top:4px;}
#settings-panel,#help-panel{display:flex;flex-direction:column;gap:12px;}
#settings-panel[hidden],#help-panel[hidden]{display:none!important;}
@media (orientation:landscape) and (max-height:560px){
 #single-panel{gap:6px;}
 #single-panel .home-selectors{gap:8px;}
 #single-panel .selector-group>label{font-size:12px;margin-bottom:2px;}
 #single-panel .selector-group .seg{padding:2px;gap:2px;}
 #single-panel .selector-group .seg button{padding:5px 2px;font-size:11px;}
 #single-panel #go,#single-panel .menu-back{padding:6px;font-size:13px;}
}
@media (orientation:portrait) and (max-width:600px){
 #single-panel{gap:10px;}
 #single-panel .home-selectors{grid-template-columns:1fr;gap:9px;}
 #single-panel .selector-group .seg button{padding:8px 3px;font-size:12px;}
}


/* Landscape-first mobile game orientation prompt */
#rotate-overlay{display:none;position:fixed;inset:0;z-index:10000;background:#080a0d;color:#fff;align-items:center;justify-content:center;text-align:center;padding:24px;}
#rotate-overlay .rotate-card{width:min(88vw,420px);display:flex;flex-direction:column;align-items:center;gap:12px;}
#rotate-overlay .rotate-icon{font-size:clamp(56px,16vw,84px);line-height:1;transform:rotate(-45deg);color:#fff;}
#rotate-overlay .rotate-title{font-size:clamp(21px,6vw,28px);font-weight:800;letter-spacing:-.03em;}
#rotate-overlay .rotate-caption{font-size:14px;color:rgba(255,255,255,.68);}
@media (orientation:portrait){#rotate-overlay{display:flex;}body>*:not(#rotate-overlay){visibility:hidden!important;}}
@media (orientation:landscape){#rotate-overlay{display:none;}body>*:not(#rotate-overlay){visibility:visible;}}
@media (orientation:landscape) and (max-height:560px){
  #ov:not([hidden]){padding:8px 12px;}
  #ov:not([hidden]) .card:not(.voting){max-height:calc(100dvh - 16px);overflow-y:auto;}
  #ov:not([hidden]) .card.home-screen{width:min(900px,calc(100vw - 30px));padding:10px clamp(22px,5vw,56px);gap:8px;}
  #ov:not([hidden]) .card.home-screen #main-menu{width:min(100%,820px);gap:7px;}
  #ov:not([hidden]) .card.home-screen h1{font-size:clamp(26px,6vh,40px);}
  #ov:not([hidden]) .card.home-screen .pname{min-height:38px;padding:7px 12px;font-size:14px;}
  #ov:not([hidden]) .card.home-screen .mode-buttons{gap:6px;}
  #ov:not([hidden]) .card.home-screen .mode-buttons button{min-height:38px;padding:6px;font-size:14px;}
  #ov:not([hidden]) .card.home-screen .mode-buttons #settings-mode-btn,#ov:not([hidden]) .card.home-screen .mode-buttons #help-mode-btn{min-height:29px;font-size:11px;}
}


/* Keep every top-level menu section in the same full-viewport lobby shell */
#ov:not([hidden]) .card.home-screen #single-panel,
#ov:not([hidden]) .card.home-screen #multi-panel,
#ov:not([hidden]) .card.home-screen #settings-panel,
#ov:not([hidden]) .card.home-screen #help-panel{width:min(100%,760px);margin:0 auto;}
#ov:not([hidden]) .card.home-screen #single-panel,
#ov:not([hidden]) .card.home-screen #settings-panel,
#ov:not([hidden]) .card.home-screen #help-panel{display:flex;flex-direction:column;align-items:stretch;gap:clamp(12px,2.5vh,22px);}
#ov:not([hidden]) .card.home-screen #multi-panel{display:flex;flex-direction:column;align-items:stretch;gap:10px;padding:0;border:0;background:transparent;}
#ov:not([hidden]) .card.home-screen #single-panel[hidden],
#ov:not([hidden]) .card.home-screen #multi-panel[hidden],
#ov:not([hidden]) .card.home-screen #settings-panel[hidden],
#ov:not([hidden]) .card.home-screen #help-panel[hidden]{display:none!important;}
#ov:not([hidden]) .card.home-screen #single-panel .home-selectors{display:grid;grid-template-columns:1fr 1fr;gap:clamp(10px,2vw,18px);}
#ov:not([hidden]) .card.home-screen #single-panel .selector-group>label{display:block;margin:0 0 7px;color:#fff;font-size:clamp(14px,1.5vw,17px);font-weight:800;}
#ov:not([hidden]) .card.home-screen #single-panel .selector-group .seg{display:flex;gap:5px;margin:0;padding:5px;border-radius:8px;background:rgba(15,20,27,.42);}
#ov:not([hidden]) .card.home-screen #single-panel .selector-group .seg button{flex:1;min-width:0;min-height:clamp(46px,7vh,62px);padding:9px 4px;border:1px solid rgba(255,255,255,.25);border-radius:6px;background:rgba(255,255,255,.12);color:#fff;font-size:clamp(13px,1.5vw,16px);}
#ov:not([hidden]) .card.home-screen #single-panel .selector-group .seg button[aria-pressed="true"]{background:#83d96c;color:#203022;border-color:#64b951;}
#ov:not([hidden]) .card.home-screen #single-panel #go,
#ov:not([hidden]) .card.home-screen #single-panel .menu-back,
#ov:not([hidden]) .card.home-screen #multi-panel button,
#ov:not([hidden]) .card.home-screen #settings-panel button,
#ov:not([hidden]) .card.home-screen #help-panel button{min-height:50px;border-radius:9px;font-size:16px;}
#ov:not([hidden]) .card.home-screen #multi-panel .mp-row{display:flex;gap:8px;margin:0;}
#ov:not([hidden]) .card.home-screen #multi-panel .mp-row input{min-height:48px;border-radius:8px;padding:10px 14px;font-size:16px;}
#ov:not([hidden]) .card.home-screen #multi-panel #mp-status{color:#fff;}
#ov:not([hidden]) .card.home-screen #settings-panel h2,
#ov:not([hidden]) .card.home-screen #help-panel h2{color:#fff;text-align:center;font-size:clamp(24px,3vw,34px);margin:0;}
#ov:not([hidden]) .card.home-screen #help-panel .help-text{color:rgba(255,255,255,.9);font-size:clamp(14px,1.4vw,17px);line-height:1.55;text-align:left;}
#ov:not([hidden]) .card.home-screen #help-panel .help-text p{margin:0 0 12px;}
@media (orientation:landscape) and (max-height:560px){
 #ov:not([hidden]) .card.home-screen #single-panel,
 #ov:not([hidden]) .card.home-screen #settings-panel,
 #ov:not([hidden]) .card.home-screen #help-panel{gap:7px;}
 #ov:not([hidden]) .card.home-screen #single-panel .selector-group>label{font-size:12px;margin-bottom:3px;}
 #ov:not([hidden]) .card.home-screen #single-panel .selector-group .seg{padding:2px;gap:2px;}
 #ov:not([hidden]) .card.home-screen #single-panel .selector-group .seg button{min-height:34px;padding:4px 2px;font-size:11px;}
 #ov:not([hidden]) .card.home-screen #single-panel #go,
 #ov:not([hidden]) .card.home-screen #single-panel .menu-back,
 #ov:not([hidden]) .card.home-screen #multi-panel button,
 #ov:not([hidden]) .card.home-screen #settings-panel button,
 #ov:not([hidden]) .card.home-screen #help-panel button{min-height:34px;padding:5px;font-size:13px;}
 #ov:not([hidden]) .card.home-screen #help-panel .help-text{font-size:12px;line-height:1.25;}
 #ov:not([hidden]) .card.home-screen #help-panel .help-text p{margin-bottom:5px;}
}
@media (orientation:portrait) and (max-width:600px){
 #ov:not([hidden]) .card.home-screen #single-panel .home-selectors{grid-template-columns:1fr;gap:10px;}
 #ov:not([hidden]) .card.home-screen #single-panel .selector-group .seg button{min-height:44px;font-size:12px;}
 #ov:not([hidden]) .card.home-screen #help-panel .help-text{font-size:14px;}
}


/* High-contrast menu typography for readability */
#ov:not([hidden]) .card.home-screen{color:#fff;}
#ov:not([hidden]) .card.home-screen h1,
#ov:not([hidden]) .card.home-screen h2,
#ov:not([hidden]) .card.home-screen .selector-group>label,
#ov:not([hidden]) .card.home-screen #multi-panel #mp-status,
#ov:not([hidden]) .card.home-screen #help-panel .help-text,
#ov:not([hidden]) .card.home-screen .sub-panel{color:#fff!important;text-shadow:0 1px 3px rgba(0,0,0,.9);}
#ov:not([hidden]) .card.home-screen #op,
#ov:not([hidden]) .card.home-screen .vote-note{color:#f4f6f8!important;text-shadow:0 1px 3px rgba(0,0,0,.9);}
#ov:not([hidden]) .card.home-screen .mode-buttons button,
#ov:not([hidden]) .card.home-screen .selector-group .seg button,
#ov:not([hidden]) .card.home-screen #multi-panel button,
#ov:not([hidden]) .card.home-screen #settings-panel button,
#ov:not([hidden]) .card.home-screen #help-panel button{color:#fff;text-shadow:0 1px 3px rgba(0,0,0,.95);}
#ov:not([hidden]) .card.home-screen .selector-group .seg button[aria-pressed="true"]{color:#152411;text-shadow:none;font-weight:800;}
#ov:not([hidden]) .card.home-screen #single-panel #go{color:#152411;text-shadow:none;font-weight:850;}
#ov:not([hidden]) .card.home-screen input{color:#20242a;}
#ov:not([hidden]) .card.home-screen input::placeholder{color:#545b63;opacity:1;}
#ov:not([hidden]) .card.home-screen #single-panel .selector-group>label{color:#fff!important;}


/* Force all labels, instructions and button text in the four menu pages to white */
#ov:not([hidden]) .card.home-screen #single-panel,
#ov:not([hidden]) .card.home-screen #single-panel *,
#ov:not([hidden]) .card.home-screen #multi-panel,
#ov:not([hidden]) .card.home-screen #multi-panel *,
#ov:not([hidden]) .card.home-screen #settings-panel,
#ov:not([hidden]) .card.home-screen #settings-panel *,
#ov:not([hidden]) .card.home-screen #help-panel,
#ov:not([hidden]) .card.home-screen #help-panel *{color:#fff!important;}
#ov:not([hidden]) .card.home-screen #single-panel button,
#ov:not([hidden]) .card.home-screen #multi-panel button,
#ov:not([hidden]) .card.home-screen #settings-panel button,
#ov:not([hidden]) .card.home-screen #help-panel button{text-shadow:0 1px 3px rgba(0,0,0,.95);}
#ov:not([hidden]) .card.home-screen #single-panel .selector-group .seg button[aria-pressed="true"]{color:#fff!important;}
#ov:not([hidden]) .card.home-screen #single-panel .selector-group>label,
#ov:not([hidden]) .card.home-screen #help-panel b{color:#fff!important;}


/* Make the room-code placeholder and single-play button label explicitly white */
#ov:not([hidden]) .card.home-screen #multi-panel #join-code::placeholder{color:#fff!important;opacity:1!important;}
#ov:not([hidden]) .card.home-screen #single-mode-btn{color:#fff!important;-webkit-text-fill-color:#fff!important;text-shadow:0 1px 3px rgba(0,0,0,.85)!important;}
#ov:not([hidden]) .card.home-screen #single-panel #go{color:#fff!important;-webkit-text-fill-color:#fff!important;}

</style>
</head>
<body>
<div id="rotate-overlay" role="status" aria-live="polite">
  <div class="rotate-card">
    <div class="rotate-icon" aria-hidden="true">↻</div>
    <div class="rotate-title">화면을 가로로 돌려주세요</div>
    <div class="rotate-caption">이 게임은 가로 화면에 맞춰져 있어요</div>
  </div>
</div>
<canvas id="cv"></canvas>
<div id="hud"><span id="sc">점수 0</span><span id="tm">60</span><span id="hp">HP 100</span></div>
<div id="room-badge" hidden title="클릭해서 방 코드 복사">방 코드: <b id="room-code-txt"></b> 📋</div>
<div id="inv-badge" hidden>🛡️ 부활 무적 중</div>
<div id="cross"></div>
<div id="scope-overlay" aria-hidden="true"><i id="scope-vline"></i><i id="scope-dot"></i></div>
<div id="ammo"></div>
<div id="lock-hint" hidden>마우스 잠금 해제됨 · V키를 눌러 고정 / 다시 누르면 해제 · 잠금 안 되면 드래그로 조준</div>
<div id="hurt"></div><button id="quit" hidden>나가기</button>
<div id="stick"><div id="knob"></div></div>
<button id="crouch-btn">앉기</button>
<button id="jump-btn">점프</button>
<button id="fire">발사</button>
<button id="auto-btn">오토 ON</button>
<button id="zoom-btn" aria-pressed="false">줌</button>
<div id="toast"></div>
<div id="ov"><div class="card home-screen">
<h1 id="ot">사격 아레나</h1>
<p id="op">60초 동안 사방에서 나타나는 로봇을 쓰러뜨리세요. 머리를 노리면 점수가 두 배예요.<br>대전은 3분 제한이고, 가장 많이 쓰러뜨린 사람이 이겨요. 맵은 방 만든 사람이 고른 걸로 정해져요.<br><br>폰: 조이스틱 이동 · 화면 드래그 조준 · 앉기/점프 버튼 · 오토 버튼으로 자동 조준·발사 켜기/끄기(쉬움·보통)<br>PC: WASD 이동 · C/Ctrl 앉기 · Space 점프 · 마우스 고정 조준(V키 토글) · 클릭 발사 · R 장전</p>
<div id="main-menu">
  <input id="pname" class="pname" type="text" maxlength="10" placeholder="이름 (최대 10자)" autocomplete="off">
  <div class="mode-buttons">
    <button id="single-mode-btn" type="button">싱글 플레이</button>
    <button id="multi-mode-btn" type="button">멀티 플레이</button>
    <button id="settings-mode-btn" type="button" class="ghost">설정</button>
    <button id="help-mode-btn" type="button" class="ghost">게임 방법</button>
  </div>
</div>
<div id="single-panel" hidden>
  <div class="home-selectors">
    <div class="selector-group">
      <label>맵</label>
      <div class="seg" id="mapseg"><button data-m="arena" aria-pressed="false">야외</button><button data-m="warehouse" aria-pressed="true">창고</button><button data-m="city" aria-pressed="false">도시 골목</button></div>
    </div>
    <div class="selector-group">
      <label>난이도</label>
      <div class="seg" id="seg">
        <button data-d="easy" aria-pressed="false">쉬움</button>
        <button data-d="normal" aria-pressed="true">보통</button>
        <button data-d="hard" aria-pressed="false">어려움</button>
      </div>
    </div>
  </div>
  <button id="go">싱글 플레이 시작</button>
  <button id="single-back" class="ghost menu-back" type="button">뒤로</button>
</div>
<div class="mp-box" id="multi-panel" hidden>
  <button id="host-btn" class="ghost">방 만들기</button>
  <div class="mp-row">
    <input id="join-code" type="text" maxlength="6" placeholder="방 코드 입력" autocomplete="off">
    <button id="join-btn">입장</button>
  </div>
  <button id="multi-back" class="ghost menu-back" type="button">뒤로</button>
  <div id="mp-status"></div>
  <div id="vote-ui" hidden></div>
</div>
<div id="settings-panel" class="sub-panel" hidden>
  <h2>설정</h2>
  <button id="sound-toggle" type="button" aria-pressed="true">효과음: 켜짐</button>
  <button id="settings-back" class="ghost menu-back" type="button">뒤로</button>
</div>
<div id="help-panel" class="sub-panel" hidden>
  <h2>게임 방법</h2>
  <div class="help-text">
    <p><b>싱글 플레이</b><br>60초 동안 로봇을 쓰러뜨려 점수를 얻으세요. 머리를 맞히면 점수가 두 배입니다.</p>
    <p><b>멀티 플레이</b><br>방을 만들고 코드를 친구에게 알려주세요. 친구가 들어오면 맵 투표 후 3분 대전이 시작됩니다.</p>
    <p><b>PC 조작</b><br>WASD 이동 · 마우스 드래그 조준 · 왼쪽 클릭 발사 · 오른쪽 클릭 줌 전환 · V 마우스 고정 · C 앉기 · Space 점프 · R 장전</p>
    <p><b>모바일 조작</b><br>왼쪽 조이스틱 이동 · 화면 드래그 조준 · 발사/점프/앉기 버튼 · 줌 버튼으로 확대 전환</p>
  </div>
  <button id="help-back" class="ghost menu-back" type="button">뒤로</button>
</div>
</div></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
(function(){
var T=THREE, $=function(i){return document.getElementById(i);}, cv=$('cv');
var touch=('ontouchstart' in window)||navigator.maxTouchPoints>0;
function updateOrientationPrompt(){var el=document.getElementById('rotate-overlay');if(el)el.style.display=window.matchMedia('(orientation: portrait)').matches?'flex':'none';}
window.addEventListener('orientationchange',updateOrientationPrompt);window.addEventListener('resize',updateOrientationPrompt);updateOrientationPrompt();var autoOn=true;
if(touch) document.body.classList.add('touch');
function toast(msg){var el=$('toast');el.textContent=msg;el.style.opacity=1;clearTimeout(toast._t);toast._t=setTimeout(function(){el.style.opacity=0;},2000);}
var guestName='플레이어'+Math.floor(100+Math.random()*900),myName=guestName;
function curName(){var n=($('pname').value||'').replace(/[<>&"'`]/g,'').trim().slice(0,10);return n||guestName;}
function saveName(){try{localStorage.setItem('arena-name',$('pname').value.trim().slice(0,10));}catch(e){}}
try{var sv=localStorage.getItem('arena-name');if(sv)$('pname').value=sv.slice(0,10);}catch(e){}
function esc(t){return String(t).replace(/[&<>"']/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];});}
var R=new T.WebGLRenderer({canvas:cv,antialias:true});
R.setPixelRatio(Math.min(window.devicePixelRatio||1,2));
var scene=new T.Scene(); scene.background=new T.Color(0x23272e); scene.fog=new T.Fog(0x23272e,18,60);
var cam=new T.PerspectiveCamera(75,1,.1,100); cam.rotation.order='YXZ'; cam.position.set(0,1.6,0);
var zoomed=false;
function setZoom(on){zoomed=!!on;cam.fov=zoomed?42:75;cam.updateProjectionMatrix();var zb=document.getElementById('zoom-btn');if(zb){zb.classList.toggle('active',zoomed);zb.setAttribute('aria-pressed',zoomed?'true':'false');}var scope=document.getElementById('scope-overlay');if(scope)scope.classList.toggle('active',zoomed);}
var hemi=new T.HemisphereLight(0xffffff,0x6b7280,1.15);scene.add(hemi);
var sun=new T.DirectionalLight(0xffffff,.5); sun.position.set(10,20,5); scene.add(sun);
function rnd(a,b){return a+Math.random()*(b-a);}
var seed=12345;function srnd(a,b){seed=(seed*1664525+1013904223)>>>0;return a+(seed/4294967296)*(b-a);}
var covers=[], blocks=[], mapG=null, curMap='', selMap='warehouse';
function box(w,h,d,x,z,col){var m=new T.Mesh(new T.BoxGeometry(w,h,d),new T.MeshLambertMaterial({color:col})); m.position.set(x,h/2,z); m.add(new T.LineSegments(new T.EdgesGeometry(m.geometry),new T.LineBasicMaterial({color:0x000000,transparent:true,opacity:.3}))); mapG.add(m); covers.push(m); return m;}
function blk(w,h,d,x,z,col){box(w,h,d,x,z,col);blocks.push({x:x,z:z,h:h,r:Math.max(w,d)/2,hw:w/2,hd:d/2});}
function ground(col,gc){var f=new T.Mesh(new T.PlaneGeometry(80,80),new T.MeshLambertMaterial({color:col}));f.rotation.x=-Math.PI/2;mapG.add(f);var g=new T.GridHelper(80,40,gc,gc);g.position.y=.01;mapG.add(g);}
function walls(h,col){box(60,h,1,0,-30,col);box(60,h,1,0,30,col);box(1,h,60,-30,0,col);box(1,h,60,30,0,col);}
function sky(bg,fn,ff,hi,si){scene.background=new T.Color(bg);scene.fog=new T.Fog(bg,fn,ff);hemi.intensity=hi;sun.intensity=si;}
function strip(w,d,x,z,col){var m=new T.Mesh(new T.PlaneGeometry(w,d),new T.MeshBasicMaterial({color:col}));m.rotation.x=-Math.PI/2;m.position.set(x,.02,z);mapG.add(m);}
var MAPS={
arena:function(){
  sky(0x9fb4c9,20,70,1,.6);ground(0x6b7785,0x59636f);walls(5,0x3c4452);seed=12345;
  for(var i=0;i<14;i++){var w=srnd(2,4),h=srnd(1.2,2.6),d=srnd(1,3),x=srnd(-24,24),z=srnd(-24,24);if(Math.hypot(x,z)<5){x+=8;}blk(w,h,d,x,z,i%2?0xd7dde4:0x4b5563);}
},
warehouse:function(){
  sky(0x23272e,18,60,1.15,.5);ground(0x80858d,0x6f747d);walls(8,0x424a56);
  var ceil=new T.Mesh(new T.PlaneGeometry(60,60),new T.MeshLambertMaterial({color:0x2e343c}));ceil.rotation.x=Math.PI/2;ceil.position.y=8;mapG.add(ceil);
  var lm=new T.MeshBasicMaterial({color:0xfff1c0});
  [-18,0,18].forEach(function(gx){[-18,0,18].forEach(function(gz){var l=new T.Mesh(new T.PlaneGeometry(4,.7),lm);l.rotation.x=Math.PI/2;l.position.set(gx,7.95,gz);mapG.add(l);});});
  strip(.35,56,-3.5,0,0xe6b422);strip(.35,56,3.5,0,0xe6b422);
  var CC={g:0x5a7a45,m:0xc9972b,b:0x7a5a3c,s:0x6b7280,w:0xc9ccd1,k:0x56606e};
  blk(6,2.6,2.4,-18,-14,CC.g);blk(6,2.6,2.4,-6,-14,CC.m);blk(6,2.6,2.4,10,-14,CC.b);
  blk(2.4,2.6,6,20,-6,CC.s);blk(2.4,2.6,6,-23,0,CC.w);
  blk(6,2.6,2.4,-12,9,CC.m);blk(6,2.6,2.4,7,9,CC.g);
  blk(2.4,2.6,6,18,16,CC.b);blk(6,2.6,2.4,-4,21,CC.s);blk(6,2.6,2.4,-20,20,CC.w);
  blk(1.4,1,1.4,-12,5.3,CC.b);blk(1.4,2,1.4,-12,6.7,CC.b);
  blk(1.4,1,1.4,4.6,-14,CC.m);blk(1.4,2,1.4,6,-14,CC.m);
  blk(1.4,1.1,1.4,-3,-6,CC.m);blk(1.4,1.1,1.4,3.5,-5.5,CC.b);blk(1.4,1.1,1.4,0,14,CC.g);
  blk(1.4,1.1,1.4,-8,-24,CC.b);blk(1.4,1.1,1.4,12,-24,CC.m);blk(1.4,1.1,1.4,24,22,CC.g);
  blk(1.4,1.1,1.4,-26,-20,CC.m);blk(1.4,1.1,1.4,24,-24,CC.b);blk(1.4,1.1,1.4,2,26,CC.m);
  blk(1,5,1,-11,-3,CC.s);blk(1,5,1,11,-3,CC.s);blk(1,5,1,-11,16,CC.s);blk(1,5,1,11,16,CC.s);
  blk(8,2.2,.8,-8,-26.5,CC.k);blk(8,2.2,.8,8,-26.5,CC.k);blk(.8,2.2,8,26.5,6,CC.k);blk(.8,2.2,8,-26.5,-12,CC.k);
},
city:function(){
  sky(0xe8bf93,25,75,1.05,.7);ground(0x5d5f63,0x4e5054);walls(9,0x8b8478);
  strip(.3,56,0,0,0xe9e6dc);strip(56,.3,0,0,0xe9e6dc);
  var BC=[0x8c8478,0x6f7c85,0x9a8f7e,0x77706a,0x7e8a74];
  blk(9,8,9,-16,-16,BC[0]);blk(9,9,9,16,-16,BC[1]);blk(9,8,9,-16,16,BC[2]);blk(9,9,9,16,16,BC[3]);
  blk(7,8,6,0,-24,BC[4]);blk(7,9,6,0,24,BC[0]);blk(6,8,7,-24,0,BC[1]);blk(6,9,7,24,0,BC[2]);
  blk(3.6,1.2,1.7,-8,-5,0x4d6b5a);blk(3.6,1.2,1.7,8,5,0xc9972b);blk(3.6,1.2,1.7,-5,10,0x9aa0a6);blk(3.6,1.2,1.7,6,-10,0x4d6b5a);
  blk(1.7,1.2,3.6,-20,8,0x9aa0a6);blk(1.7,1.2,3.6,20,-8,0xc9972b);
  blk(2,1.1,1.2,-3,-14,0x3f5a48);blk(2,1.1,1.2,3,14,0x3f5a48);blk(2,1.1,1.2,-12,0,0x3f5a48);blk(2,1.1,1.2,12,0,0x3f5a48);
  blk(2.4,1,.6,0,-8,0xb8b2a6);blk(2.4,1,.6,0,8,0xb8b2a6);blk(.6,1,2.4,-8,0,0xb8b2a6);blk(.6,1,2.4,8,0,0xb8b2a6);
}
};
function buildMap(id){if(!MAPS[id])id='warehouse';if(curMap===id)return;curMap=id;if(mapG)scene.remove(mapG);mapG=new T.Group();scene.add(mapG);covers.length=0;blocks.length=0;MAPS[id]();}
buildMap('warehouse');
var enemies=[], ray=new T.Raycaster(), ray2=new T.Raycaster();
var gun=new T.Group(),gm=new T.MeshLambertMaterial({color:0x2b3038}),gm2=new T.MeshLambertMaterial({color:0x4a525e}),gr=0;
function gp(w,h,d,x,y,z,m){var q=new T.Mesh(new T.BoxGeometry(w,h,d),m);q.position.set(x,y,z);gun.add(q);}
gp(.07,.1,.34,0,0,0,gm);gp(.035,.035,.22,0,.025,-.26,gm2);gp(.05,.12,.07,0,-.1,.06,gm2);gp(.025,.03,.03,0,.065,-.1,gm2);gp(.05,.08,.08,0,-.07,.16,gm);
var mz=new T.Mesh(new T.SphereGeometry(.05,8,6),new T.MeshBasicMaterial({color:0xffd24a}));mz.position.set(0,.025,-.4);mz.visible=false;gun.add(mz);
scene.add(cam);cam.add(gun);gun.position.set(.2,-.22,-.5);
var dead=false,deadT=0,invT=0,pt=0,mode='solo',others={};
var feetY=0,velY=0,onGround=true,crouching=false,eyeOffset=1.6;
var peer=null,conns={},isHost=false,roomCode='';
var mpPhase='playing',mpVotes={},voteEndsAt=0,voteTimer=null;
var LV={easy:{hp:150,max:3,dmg:5,fm:1.5,as:.05,sp:1.2},normal:{hp:200,max:4,dmg:8,fm:1,as:.03,sp:1.5},hard:{hp:250,max:6,dmg:10,fm:.75,as:0,sp:2.2}},D=LV.normal;
var state='idle',score=0,hp=100,tl=60,ammo=20,rl=0,cd=0,sp=0,firing=false,yaw=0,pitch=0,f=0,s=0,mv={x:0,y:0},keys={},ac=null;
var menuMode='home',soundEnabled=true;
function setMenuMode(next){menuMode=next;document.querySelector('#ov .card').classList.toggle('home-screen',['home','single','multi','settings','help'].indexOf(next)>=0);$('main-menu').hidden=next!=='home';$('single-panel').hidden=next!=='single';$('multi-panel').hidden=next!=='multi';$('settings-panel').hidden=next!=='settings';$('help-panel').hidden=next!=='help';$('ot').textContent=next==='single'?'싱글 플레이':next==='multi'?'멀티 플레이':next==='settings'?'설정':next==='help'?'게임 방법':'사격 아레나';$('op').textContent='';}
function isPointerLocked(){return document.pointerLockElement===cv;}
function updateLockHint(){if(state!=='play'||touch){$('lock-hint').hidden=true;return;}$('lock-hint').hidden=isPointerLocked();}
function tryPointerLock(){if(state!=='play')return;if(isPointerLocked()){updateLockHint();return;}if(!cv.requestPointerLock){toast('이 브라우저에서는 마우스 잠금을 지원하지 않아요.');return;}try{var result=cv.requestPointerLock();if(result&&typeof result.then==='function'){result.then(function(){updateLockHint();}).catch(function(){updateLockHint();toast('마우스 잠금에 실패했어요. HTTPS 또는 localhost에서 실행해 주세요.');});}else{setTimeout(function(){updateLockHint();if(!isPointerLocked())toast('마우스 잠금에 실패했어요. V키를 다시 눌러 보세요.');},150);}}catch(err){updateLockHint();toast('마우스 잠금 요청이 거부되었어요.');}}
function unlockPointer(){firing=false;mouseDragging=false;try{if(document.exitPointerLock)document.exitPointerLock();}catch(e){}updateLockHint();}
document.addEventListener('pointerlockchange',function(){if(!isPointerLocked()){firing=false;mouseDragging=false;}updateLockHint();});
document.addEventListener('pointerlockerror',function(){updateLockHint();toast('마우스 잠금에 실패했어요. V키를 다시 눌러 보세요.');});
function beep(fr,d){if(!soundEnabled)return;try{ac=ac||new(window.AudioContext||window.webkitAudioContext)();var o=ac.createOscillator(),g=ac.createGain();o.type='square';o.frequency.value=fr;g.gain.value=.03;o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+d);}catch(e){}}
function hitSound(headshot){if(!soundEnabled)return;try{ac=ac||new(window.AudioContext||window.webkitAudioContext)();var now=ac.currentTime;function tone(freq,delay,duration,volume,type){var o=ac.createOscillator(),g=ac.createGain();o.type=type;o.frequency.setValueAtTime(freq,now+delay);g.gain.setValueAtTime(volume,now+delay);g.gain.exponentialRampToValueAtTime(.001,now+delay+duration);o.connect(g);g.connect(ac.destination);o.start(now+delay);o.stop(now+delay+duration);}if(headshot){tone(1046,0,.09,.12,'triangle');tone(1568,.055,.14,.10,'sine');}else{tone(480,0,.07,.065,'triangle');}}catch(e){}}
function doJump(){if(state!=='play'||dead||!onGround)return;if(crouching){crouching=false;$('crouch-btn').classList.remove('active');}velY=7.2;onGround=false;beep(300,.04);}
function setCrouch(val){if(state!=='play'||dead)return;crouching=!!val;$('crouch-btn').classList.toggle('active',crouching);}
function spawn(){var x,z,k=0,ok;do{var a=rnd(0,6.283),dd=rnd(10,24);x=Math.sin(a)*dd;z=-Math.cos(a)*dd;ok=blocks.every(function(b){return Math.hypot(x-b.x,z-b.z)>b.r+1.2;});}while(!ok&&++k<12);var g=new T.Group(),mat=new T.MeshLambertMaterial({color:0xff4655});var body=new T.Mesh(new T.BoxGeometry(.7,1.1,.4),mat);body.position.y=.75;var head=new T.Mesh(new T.SphereGeometry(.22,12,10),new T.MeshLambertMaterial({color:0xffd2d6}));head.position.y=1.6;body.userData={e:g,head:false};head.userData={e:g,head:true};g.add(body,head);g.position.set(x,0,z);g.userData={hp:D.hp,life:rnd(6,9),dir:Math.random()<.5?1:-1,fire:rnd(1.2,2.4),parts:[body,head],mat:mat};scene.add(g);enemies.push(g);}
function kill(g){scene.remove(g);var i=enemies.indexOf(g);if(i>-1)enemies.splice(i,1);}
function flash(el,cls,ms){el.classList.add(cls);setTimeout(function(){el.classList.remove(cls);},ms);}
function broadcast(msg){Object.keys(conns).forEach(function(id){var c=conns[id];if(c&&c.open){try{c.send(msg);}catch(e){}}});}
function shoot(){if(state!=='play'||dead||cd>0||rl>0)return;if(ammo<=0){rl=1.2;return;}ammo--;cd=.27;pitch+=.012;gr=1;mz.visible=true;setTimeout(function(){mz.visible=false;},45);beep(180,.05);ray.setFromCamera({x:0,y:0},cam);var objs=covers.slice();enemies.forEach(function(g){objs.push(g.userData.parts[0],g.userData.parts[1]);});Object.keys(others).forEach(function(k){var o=others[k];if(o.g.visible&&!o.inv)objs.push(o.body,o.head);});var h=ray.intersectObjects(objs,false)[0];var as=null;if(!(h&&(h.object.userData.e||h.object.userData.rp))){as=assist();}if(as){h={object:as};}if(h&&h.object.userData.e){var g=h.object.userData.e,hd=h.object.userData.head;g.userData.hp-=hd?100:50;flash($('cross'),'hit',120);hitSound(!!hd);g.userData.mat.emissive.setHex(0xffffff);setTimeout(function(){g.userData.mat.emissive.setHex(0);},70);if(g.userData.hp<=0){score+=hd?2:1;kill(g);}}if(h&&h.object.userData.rp){var targetId=h.object.userData.rp;var targetObj=others[targetId];if(targetObj&&targetObj.inv){toast('상대가 부활 무적 상태예요!');}else{var hd2=h.object.userData.head;flash($('cross'),'hit',120);hitSound(!!hd2);var dmg=hd2?40:20;if(isHost){var tc=conns[targetId];if(tc&&tc.open)tc.send({t:'hit',from:peer.id,d:dmg});}else{broadcast({t:'hit',to:targetId,from:peer.id,d:dmg});}}}if(ammo===0)rl=1.2;}
function getSupportHeight(x,z,curFeetY){var support=0;blocks.forEach(function(b){if(Math.abs(x-b.x)<b.hw+.35&&Math.abs(z-b.z)<b.hd+.35){if(curFeetY>=b.h-.15&&b.h>support)support=b.h;}});return support;}
function push(p,rad,curFeetY){blocks.forEach(function(b){if(curFeetY>=b.h-.1)return;var cx=Math.max(b.x-b.hw,Math.min(b.x+b.hw,p.x)),cz=Math.max(b.z-b.hd,Math.min(b.z+b.hd,p.z)),dx=p.x-cx,dz=p.z-cz,d=Math.hypot(dx,dz);if(d>=rad)return;if(d>0){p.x+=dx/d*(rad-d);p.z+=dz/d*(rad-d);}else{var ox=b.hw-Math.abs(p.x-b.x),oz=b.hd-Math.abs(p.z-b.z);if(ox<oz)p.x+=(p.x>=b.x?1:-1)*(ox+rad);else p.z+=(p.z>=b.z?1:-1)*(oz+rad);}});}
function assist(){if(!touch||!D.as||!autoOn)return null;var fw=new T.Vector3(),best=null,ba=D.as*(mode==='mp'?.6:1);cam.getWorldDirection(fw);enemies.forEach(function(g){var P=g.userData.parts,hv=new T.Vector3(g.position.x,1.6,g.position.z).sub(cam.position),bv=new T.Vector3(g.position.x,1,g.position.z).sub(cam.position),ah=fw.angleTo(hv),ab=fw.angleTo(bv),isH=ah<.02,a=isH?ah:ab,dv=isH?hv:bv,dist=dv.length();if(a<ba){ray2.set(cam.position,dv.clone().normalize());ray2.far=dist;if(ray2.intersectObjects(covers,false).length===0){ba=a;best=P[isH?1:0];}}});if(mode==='mp'){Object.keys(others).forEach(function(k){var o=others[k];if(!o.g.visible||o.inv)return;var oy=o.g.position.y,cScale=o.crouch?0.65:1.0;var hv=new T.Vector3(o.g.position.x,oy+1.6*cScale,o.g.position.z).sub(cam.position),bv=new T.Vector3(o.g.position.x,oy+1.0*cScale,o.g.position.z).sub(cam.position),ah=fw.angleTo(hv),ab=fw.angleTo(bv),isH=ah<.02,a=isH?ah:ab,dv=isH?hv:bv,dist=dv.length();if(a<ba){ray2.set(cam.position,dv.clone().normalize());ray2.far=dist;if(ray2.intersectObjects(covers,false).length===0){ba=a;best=isH?o.head:o.body;}}});}return best;}
function update(dt){if(mode!=='mp'||isHost)tl-=dt;if(cd>0)cd-=dt;if(invT>0){invT=Math.max(0,invT-dt);$('inv-badge').hidden=(invT<=0);if(invT>0)$('inv-badge').textContent='🛡️ 부활 무적 '+invT.toFixed(1)+'초';}if(rl>0){rl-=dt;if(rl<=0)ammo=20;}if(firing||(touch&&assist()))shoot();var keyCrouch=!!(keys.KeyC||keys.ControlLeft||keys.ControlRight);var isCrouchingNow=crouching||keyCrouch;f=Math.max(-1,Math.min(1,(keys.KeyW?1:0)-(keys.KeyS?1:0)+mv.y));s=Math.max(-1,Math.min(1,(keys.KeyD?1:0)-(keys.KeyA?1:0)+mv.x));var speedMult=isCrouchingNow?0.6:1.0;var v=5*speedMult*dt;cam.position.x=Math.max(-27,Math.min(27,cam.position.x+(-Math.sin(yaw)*f+Math.cos(yaw)*s)*v));cam.position.z=Math.max(-27,Math.min(27,cam.position.z+(-Math.cos(yaw)*f-Math.sin(yaw)*s)*v));push(cam.position,.45,feetY);velY-=19.5*dt;feetY+=velY*dt;var groundH=getSupportHeight(cam.position.x,cam.position.z,feetY);if(feetY<=groundH){feetY=groundH;velY=0;onGround=true;}else onGround=false;var targetEye=isCrouchingNow?1.05:1.6;eyeOffset+=(targetEye-eyeOffset)*Math.min(1,dt*14);pitch=Math.max(-1.2,Math.min(1.2,pitch));cam.rotation.set(pitch,yaw,0);sp-=dt;if(mode==='solo'&&sp<=0&&enemies.length<D.max){spawn();sp=1.2;}enemies.slice().forEach(function(g){var u=g.userData;u.life-=dt;if(u.life<=0){kill(g);return;}g.lookAt(cam.position.x,0,cam.position.z);g.translateX(u.dir*D.sp*dt);if(blocks.some(function(b){return Math.abs(g.position.x-b.x)<b.hw+.5&&Math.abs(g.position.z-b.z)<b.hd+.5;})){g.translateX(-u.dir*D.sp*dt);u.dir*=-1;}if(Math.abs(g.position.x)>26||Math.abs(g.position.z)>26||Math.random()<.004)u.dir*=-1;u.fire-=dt;if(u.fire<=0){u.fire=rnd(1.6,2.6)*D.fm;var o=new T.Vector3();u.parts[1].getWorldPosition(o);var dv=cam.position.clone().sub(o),dist=dv.length();ray2.set(o,dv.normalize());ray2.far=dist;if(ray2.intersectObjects(covers,false).length===0&&Math.random()<.7){hp-=D.dmg;beep(110,.12);var hu=$('hurt');hu.style.opacity=.8;setTimeout(function(){hu.style.opacity=0;},120);}}});if(mode==='mp'){mpTick(dt);}else{cam.position.y=feetY+eyeOffset;if(tl<=0||hp<=0)end();}}
function mkPlayer(id){var g=new T.Group(),mat=new T.MeshLambertMaterial({color:0x3b82f6,transparent:true,opacity:1});var body=new T.Mesh(new T.BoxGeometry(.7,1.1,.4),mat);body.position.y=.75;var headMat=new T.MeshLambertMaterial({color:0xffe3c2,transparent:true,opacity:1});var head=new T.Mesh(new T.SphereGeometry(.22,12,10),headMat);head.position.y=1.6;var gn=new T.Mesh(new T.BoxGeometry(.1,.1,.5),new T.MeshLambertMaterial({color:0x2b3038}));gn.position.set(.25,1,-.35);body.userData={rp:id,head:false};head.userData={rp:id,head:true};g.add(body,head,gn);scene.add(g);return{g:g,body:body,head:head,mat:mat,headMat:headMat,tx:0,tyPos:0,tz:0,ty:0,crouch:false,inv:false,lastSeen:performance.now()};}
function setTag(o){if(o.tag){o.g.remove(o.tag);if(o.tag.material.map)o.tag.material.map.dispose();o.tag.material.dispose();}var c=document.createElement('canvas');c.width=256;c.height=64;var x=c.getContext('2d');x.font='600 30px system-ui,sans-serif';x.textAlign='center';x.textBaseline='middle';x.lineWidth=6;x.strokeStyle='rgba(0,0,0,.7)';x.strokeText(o.name,128,32);x.fillStyle='#fff';x.fillText(o.name,128,32);var spr=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(c),transparent:true}));spr.scale.set(1.6,.4,1);spr.position.y=2.05;o.g.add(spr);o.tag=spr;}
function removePlayer(id){if(others[id]){scene.remove(others[id].g);delete others[id];}}
function respawn(withInv){var x,z,k=0;do{x=rnd(-24,24);z=rnd(-24,24);}while(blocks.some(function(b){return Math.abs(x-b.x)<b.hw+1&&Math.abs(z-b.z)<b.hd+1;})&&++k<20);feetY=0;velY=0;onGround=true;crouching=false;eyeOffset=1.6;$('crouch-btn').classList.remove('active');cam.position.set(x,1.6,z);hp=100;ammo=20;rl=0;dead=false;gun.visible=true;if(withInv){invT=2.0;$('inv-badge').hidden=false;$('inv-badge').textContent='🛡️ 부활 무적 2.0초';}else{invT=0;$('inv-badge').hidden=true;}}
function die(by){dead=true;deadT=3;invT=0;crouching=false;firing=false;gun.visible=false;$('crouch-btn').classList.remove('active');$('inv-badge').hidden=true;toast('쓰러졌어요! 3초 뒤 다시 나타나요');if(isHost){if(by===peer.id)score++;else if(conns[by]&&conns[by].open)conns[by].send({t:'kill',k:by,v:myName});}else broadcast({t:'kill',k:by,v:myName});}
function handleMsg(senderId,m){if(!m||typeof m!=='object')return;if(m.t==='pos'){var pid=m.id||senderId;if(peer&&pid===peer.id)return;var o=others[pid]||(others[pid]=mkPlayer(pid));o.tx=+m.x||0;o.tyPos=+m.h||0;o.tz=+m.z||0;o.ty=+m.y||0;o.g.visible=(m.a===1);o.crouch=(m.c===1);o.inv=(m.inv===1);o.score=+m.s||0;if(m.n&&o.name!==String(m.n).slice(0,10)){o.name=String(m.n).slice(0,10);setTag(o);}o.lastSeen=performance.now();if(isHost){Object.keys(conns).forEach(function(cid){if(cid!==senderId&&conns[cid]&&conns[cid].open)conns[cid].send(m);});}}else if(m.t==='hit'){if(isHost&&m.to&&m.to!==peer.id){if(conns[m.to]&&conns[m.to].open)conns[m.to].send(m);return;}if(mode!=='mp'||dead||invT>0)return;hp-=Math.max(0,Math.min(50,+m.d||0));beep(110,.12);var hu=$('hurt');hu.style.opacity=.8;setTimeout(function(){hu.style.opacity=0;},120);if(hp<=0)die(m.from);}else if(m.t==='kill'){if(isHost&&m.k&&m.k!==peer.id){if(conns[m.k]&&conns[m.k].open)conns[m.k].send(m);return;}if(mode==='mp'&&peer&&m.k===peer.id){score++;toast((m.v?String(m.v).slice(0,10):'상대')+'님을 쓰러뜨렸어요! (+1점)');}}else if(m.t==='ready'&&isHost&&mpPhase==='waiting'){beginVoteCountdown();}else if(m.t==='vote'&&isHost&&mpPhase==='vote'){if(['arena','warehouse','city'].indexOf(m.map)>=0)mpVotes[senderId]=m.map;}else if(m.t==='lobby'&&!isHost){if(voteTimer){clearTimeout(voteTimer);voteTimer=null;}mpPhase='vote';mpVotes={};voteEndsAt=Date.now()+10000;if(m.map&&m.map!==curMap){buildMap(m.map);selMap=m.map;}tl=0;showMPVote();}else if(m.t==='roundstart'&&!isHost){startMPRound(m.map);}else if(m.t==='tl'){if(!isHost){if(typeof m.v==='number')tl=m.v;if(m.map&&m.map!==curMap){buildMap(m.map);respawn(false);}}}else if(m.t==='leave'){removePlayer(m.id||senderId);if(isHost)broadcast({t:'leave',id:m.id||senderId});toast('플레이어 1명이 나갔어요');}}
function bindConn(c){conns[c.peer]=c;c.on('data',function(d){handleMsg(c.peer,d);});c.on('close',function(){delete conns[c.peer];removePlayer(c.peer);if(isHost)broadcast({t:'leave',id:c.peer});toast('연결이 종료되었어요');});}
function genCode(){var chars='ABCDEFGHJKLMNPQRSTUVWXYZ23456789',s='';for(var i=0;i<5;i++)s+=chars[Math.floor(Math.random()*chars.length)];return s;}
function enterMPGame(code){mpPhase='playing';mpVotes={};voteEndsAt=0;if(voteTimer){clearTimeout(voteTimer);voteTimer=null;}roomCode=code;myName=curName();saveName();if(isHost)buildMap(selMap);enemies.slice().forEach(kill);mode='mp';score=0;hp=100;tl=180;ammo=20;rl=0;cd=0;dead=false;yaw=0;pitch=0;respawn(false);$('ov').hidden=true;$('quit').hidden=false;$('room-code-txt').textContent=roomCode;$('room-badge').hidden=false;state='play';beep(440,.08);updateLockHint();}
function enterRoomWaiting(code){roomCode=code;myName=curName();saveName();buildMap(selMap);enemies.slice().forEach(kill);mode='mp';mpPhase='waiting';mpVotes={};voteEndsAt=0;score=0;hp=100;tl=180;ammo=20;rl=0;cd=0;dead=false;invT=0;yaw=0;pitch=0;cam.position.set(0,1.6,0);gun.visible=true;$('room-code-txt').textContent=roomCode;$('room-badge').hidden=false;$('quit').hidden=false;$('inv-badge').hidden=true;showMPVote(true);$('mp-status').textContent='방 코드 ['+roomCode+']를 친구에게 보내세요. 친구가 들어오면 투표가 시작됩니다.';state='lobby';updateLockHint();}
function beginVoteCountdown(){if(!isHost||mpPhase!=='waiting')return;mpPhase='vote';voteEndsAt=Date.now()+10000;showMPVote(false);$('mp-status').textContent='친구가 입장했습니다. 10초 동안 맵을 투표하세요.';broadcast({t:'lobby',seconds:10,map:curMap});if(voteTimer)clearTimeout(voteTimer);voteTimer=setTimeout(finishVote,10000);}
function createRoom(){if(typeof Peer==='undefined'){$('mp-status').textContent='통신 라이브러리 로드 실패. 인터넷 연결을 확인해 주세요.';return;}cleanupPeer();isHost=true;var code=genCode();var hb=$('host-btn');hb.disabled=true;$('mp-status').textContent='방 생성 중…';peer=new Peer('shoot-arena-'+code);peer.on('open',function() {hb.disabled=false;$('mp-status').textContent='';enterRoomWaiting(code);toast('방 코드 ['+code+'] 생성! 친구 입장을 기다립니다');});peer.on('connection',function(c){bindConn(c);c.on('open',function(){toast('친구가 입장했어요!');});});peer.on('error',function(err){hb.disabled=false;$('mp-status').textContent='방 생성 오류 ('+err.type+'). 다시 시도해 주세요.';});}
function joinRoom(){var raw=$('join-code').value.trim().toUpperCase().replace(/[^A-Z0-9]/g,'');if(raw.length<4){$('mp-status').textContent='방 코드를 정확히 입력해 주세요.';return;}if(typeof Peer==='undefined'){$('mp-status').textContent='통신 라이브러리 로드 실패. 인터넷 연결을 확인해 주세요.';return;}cleanupPeer();isHost=false;var jb=$('join-btn');jb.disabled=true;$('mp-status').textContent='방 ['+raw+']에 연결 중…';peer=new Peer();peer.on('open',function(){var c=peer.connect('shoot-arena-'+raw,{reliable:false});var timeout=setTimeout(function(){if(!c.open){jb.disabled=false;$('mp-status').textContent='방을 찾을 수 없거나 응답이 없어요. 코드를 확인해 주세요.';cleanupPeer();}},7000);c.on('open',function(){clearTimeout(timeout);jb.disabled=false;$('mp-status').textContent='';bindConn(c);enterMPGame(raw);broadcast({t:'ready'});toast('방 ['+raw+'] 입장 완료!');});c.on('error',function(){clearTimeout(timeout);jb.disabled=false;$('mp-status').textContent='방 연결에 실패했어요.';});});peer.on('error',function(err){jb.disabled=false;$('mp-status').textContent='연결 오류 ('+err.type+'). 방 코드를 확인해 주세요.';});}
function cleanupPeer(){if(voteTimer){clearTimeout(voteTimer);voteTimer=null;}mpPhase='playing';mpVotes={};voteEndsAt=0;if(peer){try{broadcast({t:'leave',id:peer.id});peer.destroy();}catch(e){}}peer=null;conns={};isHost=false;roomCode='';Object.keys(others).forEach(function(k){scene.remove(others[k].g);});others={};}
function fmtT(t){t=Math.max(0,Math.ceil(t));return Math.floor(t/60)+':'+('0'+(t%60)).slice(-2);}
function mapLabel(id){return id==='arena'?'야외':id==='city'?'도시 골목':'창고';}
function showMPVote(waiting){
  mpPhase=waiting?'waiting':'vote';state='lobby';firing=false;dead=false;gun.visible=true;setZoom(false);
  var list=[{n:myName,s:score,me:true}],i=0;
  Object.keys(others).forEach(function(k){i++;list.push({n:others[k].name||('플레이어 '+i),s:others[k].score||0});});
  list.sort(function(a,b){return b.s-a.s;});
  var rank=1+list.filter(function(x){return x.s>score;}).length;
  var tied=list.some(function(x){return x.s===score&&!x.me;});
  var results='<b>'+(rank===1?(tied?'공동 1위':'🏆 1위'):rank+'위')+'</b><br>'+list.map(function(x,j){return (x.me?'<b>':'')+(j+1)+'. '+esc(x.n)+(x.me?' (나)':'')+' - '+x.s+'점'+(x.me?'</b>':'');}).join('<br>');
  $('quit').hidden=false;$('room-code-txt').textContent=roomCode;$('room-badge').hidden=false;$('inv-badge').hidden=true;$('lock-hint').hidden=true;
  $('ot').textContent=waiting?'친구 입장 대기 · 맵 선택':'대전 종료 · 다음 맵 투표';
  $('op').innerHTML=(waiting?'친구가 들어올 때까지 기다리는 중입니다.<br><br>원하는 맵을 미리 선택해 두세요.':results+'<br><br>다음 대전에서 플레이할 맵을 선택하세요.')+'<br><br><b>방 참가 코드: '+esc(roomCode)+'</b>';
  var card=document.querySelector('#ov .card');card.classList.add('voting');
  var ui=$('vote-ui');ui.hidden=false;
  ui.innerHTML='<div class="vote-title">다음 맵</div><div class="vote-grid">'+
    '<button type="button" class="vote-choice" data-vote-map="arena">🌤️ 야외</button>'+ 
    '<button type="button" class="vote-choice" data-vote-map="warehouse">🏭 창고</button>'+ 
    '<button type="button" class="vote-choice" data-vote-map="city">🏙️ 도시 골목</button>'+ 
    '</div><p class="vote-note">'+(waiting?'친구가 입장하면 10초 투표가 시작됩니다.':'10초 후 자동 시작 · 투표하지 않으면 현재 맵으로 처리됩니다.')+'</p>';
  Array.prototype.forEach.call(ui.querySelectorAll('[data-vote-map]'),function(btn){
    btn.classList.toggle('selected',btn.dataset.voteMap===(mpVotes[peer.id]||curMap));
    btn.addEventListener('click',function(){
      var chosen=btn.dataset.voteMap;
      if(['arena','warehouse','city'].indexOf(chosen)<0)return;
      if(isHost)mpVotes[peer.id]=chosen;else broadcast({t:'vote',map:chosen});
      Array.prototype.forEach.call(ui.querySelectorAll('[data-vote-map]'),function(other){other.classList.toggle('selected',other===btn);});
      $('mp-status').textContent='내 투표: '+mapLabel(chosen);
    });
  });
  $('go').disabled=true;$('ov').hidden=false;
}
function startMPRound(chosen){
  if(['arena','warehouse','city'].indexOf(chosen)<0)chosen='warehouse';
  if(voteTimer){clearTimeout(voteTimer);voteTimer=null;}
  mpPhase='playing';voteEndsAt=0;mpVotes={};$('vote-ui').hidden=true;document.querySelector('#ov .card').classList.remove('voting');setZoom(false);
  buildMap(chosen);selMap=chosen;
  Array.prototype.forEach.call(document.querySelectorAll('#mapseg button'),function(b){b.setAttribute('aria-pressed',b.dataset.m===chosen?'true':'false');});
  enemies.slice().forEach(kill);
  score=0;hp=100;tl=180;ammo=20;rl=0;cd=0;dead=false;deadT=0;invT=0;
  feetY=0;velY=0;onGround=true;crouching=false;eyeOffset=1.6;yaw=0;pitch=0;gun.visible=true;
  cam.position.set(0,1.6,0);$('crouch-btn').classList.remove('active');$('inv-badge').hidden=true;
  Object.keys(others).forEach(function(k){others[k].score=0;});
  $('go').disabled=false;$('quit').hidden=false;$('room-code-txt').textContent=roomCode;$('room-badge').hidden=false;$('ov').hidden=true;state='play';updateLockHint();
}
function finishVote(){
  if(!isHost||mpPhase!=='vote')return;
  var players=[peer.id].concat(Object.keys(conns).filter(function(id){return conns[id]&&conns[id].open;}));
  var counts={};
  players.forEach(function(id){var chosen=mpVotes[id]||curMap;counts[chosen]=(counts[chosen]||0)+1;});
  var max=0,winners=[];
  Object.keys(counts).forEach(function(id){if(counts[id]>max){max=counts[id];winners=[id];}else if(counts[id]===max)winners.push(id);});
  var chosen=winners.indexOf(mpVotes[peer.id])>=0?mpVotes[peer.id]:(winners.indexOf(curMap)>=0?curMap:(winners[0]||'warehouse'));
  broadcast({t:'roundstart',map:chosen});startMPRound(chosen);
}
function endMP(){
  if(!isHost||mpPhase!=='playing')return;
  mpVotes={};mpVotes[peer.id]=curMap;showMPVote(false);
  beginVoteCountdown();
}
function mpTick(dt){if(tl<=0){if(isHost)endMP();return;}if(isHost&&Object.keys(conns).length>0){mpTick._ts=(mpTick._ts||0)-dt;if(mpTick._ts<=0){mpTick._ts=1;broadcast({t:'tl',v:+tl.toFixed(1),map:curMap});}}if(dead){deadT-=dt;if(deadT<=0){respawn(true);toast('부활했어요! 2초간 무적 상태입니다');}}cam.position.y=dead?0.5:(feetY+eyeOffset);var isCrouchNow=crouching||!!(keys.KeyC||keys.ControlLeft||keys.ControlRight);pt-=dt;if(pt<=0&&peer&&peer.id){pt=.05;broadcast({t:'pos',id:peer.id,x:+cam.position.x.toFixed(2),h:+feetY.toFixed(2),z:+cam.position.z.toFixed(2),y:+yaw.toFixed(2),a:dead?0:1,c:isCrouchNow?1:0,inv:invT>0?1:0,s:score,n:myName});}var now=performance.now();var blink=(Math.floor(now/100)%2===0)?0.35:0.85;Object.keys(others).forEach(function(k){var o=others[k];if(now-o.lastSeen>10000){removePlayer(k);return;}var f=Math.min(1,dt*14);o.g.position.x+=(o.tx-o.g.position.x)*f;o.g.position.y+=(o.tyPos-o.g.position.y)*f;o.g.position.z+=(o.tz-o.g.position.z)*f;o.g.rotation.y=o.ty;var targetScaleY=o.crouch?0.65:1.0;o.g.scale.y+=(targetScaleY-o.g.scale.y)*Math.min(1,dt*14);if(o.inv){o.mat.opacity=blink;o.headMat.opacity=blink;o.mat.emissive.setHex(0x3b82f6);}else{o.mat.opacity=1;o.headMat.opacity=1;o.mat.emissive.setHex(0x000000);}});}
function leaveMP(){cleanupPeer();$('vote-ui').hidden=true;document.querySelector('#ov .card').classList.remove('voting');$('go').disabled=false;setZoom(false);buildMap(selMap);mode='solo';state='idle';firing=false;dead=false;invT=0;feetY=0;velY=0;onGround=true;crouching=false;eyeOffset=1.6;$('crouch-btn').classList.remove('active');$('lock-hint').hidden=true;gun.visible=true;cam.position.set(0,1.6,0);$('quit').hidden=true;$('room-badge').hidden=true;$('inv-badge').hidden=true;$('ot').textContent='마인크래프트 아레나';$('op').textContent='친구와 함께하거나 혼자서 플레이하세요.';setMenuMode('home');$('ov').hidden=false;unlockPointer();}
function end(){state='over';firing=false;setZoom(false);$('lock-hint').hidden=true;unlockPointer();$('ot').textContent=hp<=0?'쓰러졌어요':'시간 종료';$('op').innerHTML='점수 <b>'+score+'</b>점<br>머리를 노리면 점수가 두 배예요.';$('go').textContent='싱글 플레이 시작';setMenuMode('single');$('ov').hidden=false;}
function start(){$('vote-ui').hidden=true;document.querySelector('#ov .card').classList.remove('voting');$('go').disabled=false;setZoom(false);cleanupPeer();buildMap(selMap);mode='solo';dead=false;invT=0;feetY=0;velY=0;onGround=true;crouching=false;eyeOffset=1.6;$('crouch-btn').classList.remove('active');$('quit').hidden=true;$('room-badge').hidden=true;$('inv-badge').hidden=true;gun.visible=true;enemies.slice().forEach(kill);score=0;hp=100;tl=60;ammo=20;rl=0;cd=0;sp=0;yaw=0;pitch=0;cam.position.set(0,1.6,0);$('ov').hidden=true;state='play';beep(440,.08);updateLockHint();}
$('single-mode-btn').addEventListener('click',function(){setMenuMode('single');});$('multi-mode-btn').addEventListener('click',function(){setMenuMode('multi');});$('settings-mode-btn').addEventListener('click',function(){setMenuMode('settings');});$('help-mode-btn').addEventListener('click',function(){setMenuMode('help');});$('single-back').addEventListener('click',function(){setMenuMode('home');});$('multi-back').addEventListener('click',function(){setMenuMode('home');});$('settings-back').addEventListener('click',function(){setMenuMode('home');});$('help-back').addEventListener('click',function(){setMenuMode('home');});$('sound-toggle').addEventListener('click',function(){soundEnabled=!soundEnabled;$('sound-toggle').textContent='효과음: '+(soundEnabled?'켜짐':'꺼짐');$('sound-toggle').setAttribute('aria-pressed',soundEnabled?'true':'false');});
$('go').addEventListener('click',start);$('host-btn').addEventListener('click',createRoom);$('join-btn').addEventListener('click',joinRoom);$('join-code').addEventListener('keydown',function(e){if(e.key==='Enter')joinRoom();});$('quit').addEventListener('click',leaveMP);
$('room-badge').addEventListener('click',function(){if(!roomCode)return;if(navigator.clipboard&&navigator.clipboard.writeText){navigator.clipboard.writeText(roomCode).then(function(){toast('방 코드 ['+roomCode+'] 복사됨!');});}else toast('방 코드: '+roomCode);});
var mb=document.querySelectorAll('#mapseg button');Array.prototype.forEach.call(mb,function(b){b.addEventListener('click',function(){selMap=b.dataset.m;buildMap(selMap);Array.prototype.forEach.call(mb,function(x){x.setAttribute('aria-pressed',x===b?'true':'false');});});});
var sb=document.querySelectorAll('#seg button');Array.prototype.forEach.call(sb,function(b){b.addEventListener('click',function(){D=LV[b.dataset.d];Array.prototype.forEach.call(sb,function(x){x.setAttribute('aria-pressed',x===b?'true':'false');});});});
var lk={};var mouseDragging=false;var lastMouseX=0,lastMouseY=0;
cv.addEventListener('pointerdown',function(e){if(state!=='play')return;if(e.pointerType==='mouse'){if(e.button===0)firing=true;if(!isPointerLocked()){mouseDragging=true;lastMouseX=e.clientX;lastMouseY=e.clientY;}return;}lk[e.pointerId]=[e.clientX,e.clientY];cv.setPointerCapture(e.pointerId);});
cv.addEventListener('pointermove',function(e){if(state!=='play')return;if(e.pointerType!=='mouse'){var p=lk[e.pointerId];if(!p)return;yaw-=(e.clientX-p[0])*.008;pitch-=(e.clientY-p[1])*.008;p[0]=e.clientX;p[1]=e.clientY;return;}if(mouseDragging&&!isPointerLocked()){yaw-=(e.clientX-lastMouseX)*.004;pitch-=(e.clientY-lastMouseY)*.004;lastMouseX=e.clientX;lastMouseY=e.clientY;}});
function lend(e){delete lk[e.pointerId];if(e.pointerType==='mouse'){if(e.button===0)firing=false;mouseDragging=false;}}cv.addEventListener('pointerup',lend);cv.addEventListener('pointercancel',lend);
document.addEventListener('mousemove',function(e){if(state!=='play')return;if(isPointerLocked()){yaw-=e.movementX*.0022;pitch-=e.movementY*.0022;}});
document.addEventListener('contextmenu',function(e){if(state==='play')e.preventDefault();});
document.addEventListener('mousedown',function(e){if(state!=='play')return;if(e.button===0)firing=true;if(e.button===2)setZoom(!zoomed);});document.addEventListener('mouseup',function(e){if(e.button===0){firing=false;mouseDragging=false;}});
document.addEventListener('keydown',function(e){if(e.target&&e.target.tagName==='INPUT')return;keys[e.code]=true;if(e.code==='KeyV'){e.preventDefault();if(e.repeat)return;if(state==='play'){if(isPointerLocked())unlockPointer();else tryPointerLock();}return;}if(e.code==='KeyR'&&rl<=0&&ammo<20)rl=1.2;if(e.code==='Space'){if(state==='play'){e.preventDefault();doJump();}}if(e.code==='KeyC'||e.code==='ControlLeft'||e.code==='ControlRight'){if(state==='play')setCrouch(true);}});
document.addEventListener('keyup',function(e){keys[e.code]=false;if(e.code==='KeyC'||e.code==='ControlLeft'||e.code==='ControlRight')setCrouch(false);});
var jb=$('jump-btn');jb.addEventListener('pointerdown',function(e){e.preventDefault();doJump();});var cb=$('crouch-btn');cb.addEventListener('pointerdown',function(e){e.preventDefault();setCrouch(!crouching);});
var autoBtn=$('auto-btn');autoBtn.addEventListener('pointerdown',function(e){e.preventDefault();autoOn=!autoOn;autoBtn.textContent=autoOn?'오토 ON':'오토 OFF';autoBtn.classList.toggle('off',!autoOn);toast(autoOn?'오토 조준·발사 켜짐':'오토 꺼짐 · 직접 조준하세요');});
var zoomBtn=$('zoom-btn');zoomBtn.addEventListener('pointerdown',function(e){e.preventDefault();setZoom(!zoomed);});
var fb=$('fire');var fp=null;fb.addEventListener('pointerdown',function(e){firing=true;fp=[e.clientX,e.clientY];fb.setPointerCapture(e.pointerId);});fb.addEventListener('pointermove',function(e){if(!fp||state!=='play')return;yaw-=(e.clientX-fp[0])*.008;pitch-=(e.clientY-fp[1])*.008;fp=[e.clientX,e.clientY];});['pointerup','pointercancel'].forEach(function(n){fb.addEventListener(n,function(){firing=false;fp=null;});});
var st=$('stick'),kn=$('knob'),sid=null;function sup(e){var r=st.getBoundingClientRect(),Rr=r.width/2,dx=e.clientX-(r.left+Rr),dy=e.clientY-(r.top+Rr),m=Math.hypot(dx,dy);if(m>Rr){dx*=Rr/m;dy*=Rr/m;}mv.x=dx/Rr;mv.y=-dy/Rr;kn.style.transform='translate('+dx+'px,'+dy+'px)';}st.addEventListener('pointerdown',function(e){sid=e.pointerId;st.setPointerCapture(sid);sup(e);});st.addEventListener('pointermove',function(e){if(e.pointerId===sid)sup(e);});function sen(e){if(e.pointerId===sid){sid=null;mv.x=mv.y=0;kn.style.transform='translate(0,0)';}}st.addEventListener('pointerup',sen);st.addEventListener('pointercancel',sen);
function resize(){var w=window.innerWidth,h=window.innerHeight;R.setSize(w,h,false);cam.aspect=w/h;cam.updateProjectionMatrix();gun.position.x=Math.min(.2,.767*.5*cam.aspect*.55);}window.addEventListener('resize',resize);resize();
var last=performance.now();function loop(now){var dt=Math.min(.05,(now-last)/1000);last=now;if(state==='play')update(dt);if(mpPhase==='vote'&&voteEndsAt){var remain=Math.max(0,Math.ceil((voteEndsAt-Date.now())/1000));var status=$('mp-status').textContent;$('mp-status').textContent='자동 시작까지 '+remain+'초'+(status.indexOf('내 투표:')===0?' · '+status:' · 맵을 선택하세요');}else if(mpPhase==='waiting'&&$('mp-status').textContent.indexOf('방 코드 [')!==0){$('mp-status').textContent='친구 입장을 기다리는 중…';}$('sc').textContent='점수 '+score;var pCount=Object.keys(others).length+1;$('tm').textContent=mode==='mp'?(pCount+'명 · '+fmtT(tl)):Math.max(0,Math.ceil(tl));$('hp').textContent='HP '+Math.max(0,hp);$('ammo').textContent=dead?'쓰러짐 · 곧 다시 나타나요':(rl>0?'장전 중':ammo+' / 20');gr=Math.max(0,gr-dt*9);var mvg=Math.abs(mv.x)+Math.abs(mv.y)+((keys.KeyW||keys.KeyS||keys.KeyA||keys.KeyD)?1:0);gun.position.z=-.5+gr*.06;gun.rotation.x=gr*.06;gun.position.y=-.22+(mvg>0&&onGround&&state==='play'?Math.sin(now/110)*.008:0);R.render(scene,cam);requestAnimationFrame(loop);}requestAnimationFrame(loop);
})();
</script>
</body>

</html>
