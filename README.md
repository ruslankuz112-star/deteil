<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover,user-scalable=no,maximum-scale=1,minimum-scale=1">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="ATELIER">
<meta name="theme-color" content="#000000">
<meta name="format-detection" content="telephone=no">
<title>ATELIER</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{height:100%;overscroll-behavior-y:none}
body{
  background:#000;color:#fff;
  font:17px/1.4 -apple-system,BlinkMacSystemFont,"SF Pro Text","Segoe UI",Roboto,sans-serif;
  -webkit-font-smoothing:antialiased;-webkit-text-size-adjust:100%;
  user-select:none;-webkit-user-select:none;
}
input,textarea{font:inherit;color:inherit;user-select:text;-webkit-user-select:text}
button{font:inherit;color:inherit;background:none;border:none;cursor:pointer;touch-action:manipulation}
a{color:inherit;text-decoration:none;touch-action:manipulation}

:root{
  --safe-top:env(safe-area-inset-top,0px);
  --safe-bottom:env(safe-area-inset-bottom,0px);
  --safe-left:env(safe-area-inset-left,0px);
  --safe-right:env(safe-area-inset-right,0px);
  --nav-h:44px;--tab-h:49px;
  --bg:#000;--bg-1:#1c1c1e;--bg-2:#2c2c2e;--bg-3:#3a3a3c;
  --sep:rgba(255,255,255,.1);--sep-op:rgba(255,255,255,.06);
  --txt:#fff;--txt-2:rgba(235,235,245,.6);--txt-3:rgba(235,235,245,.3);
  --gold:#d4b878;--gold-dim:#a8915a;--gold-bg:rgba(212,184,120,.14);
  --blue:#0a84ff;--green:#30d158;--orange:#ff9f0a;--red:#ff453a;--yellow:#ffd60a;
  --tr:.22s cubic-bezier(.2,.9,.3,1);
}

/* ===== APP SHELL ===== */
.app{display:flex;flex-direction:column;height:100dvh;overflow:hidden}

/* ===== NAVBAR ===== */
.navbar{
  flex:none;position:relative;z-index:50;
  padding-top:var(--safe-top);
  background:rgba(20,20,22,.78);
  -webkit-backdrop-filter:saturate(180%) blur(20px);
  backdrop-filter:saturate(180%) blur(20px);
  border-bottom:.5px solid transparent;
  transition:border-color .2s;
}
.navbar.scrolled{border-bottom-color:var(--sep)}
.navbar-inner{
  height:var(--nav-h);display:flex;align-items:center;
  padding:0 8px;gap:4px;
  padding-left:calc(8px + var(--safe-left));
  padding-right:calc(8px + var(--safe-right));
}
.navbar-title{
  flex:1;text-align:center;font-size:17px;font-weight:600;letter-spacing:-.02em;
  opacity:0;transition:opacity .18s;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;
}
.navbar-title.visible{opacity:1}
.nav-btn{
  min-width:44px;height:44px;display:flex;align-items:center;gap:4px;
  color:var(--blue);font-size:17px;padding:0 8px;
  border-radius:10px;transition:background .15s;
}
.nav-btn:active{background:rgba(255,255,255,.08)}
.nav-btn.icon-only{justify-content:center;padding:0}
.nav-btn .chev{width:12px;height:20px;flex:none}
.nav-spacer{min-width:44px;height:44px}
.nav-badge{
  position:absolute;top:6px;right:6px;
  background:var(--red);color:#fff;font-size:10px;font-weight:700;
  min-width:16px;height:16px;padding:0 4px;border-radius:20px;
  display:grid;place-items:center;border:1.5px solid #141416;
}

/* ===== SCREEN ===== */
.screen{
  flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch;
  padding-bottom:20px;
}
.screen.has-tabbar{padding-bottom:calc(var(--tab-h) + var(--safe-bottom) + 12px)}
.screen.animate-push{animation:pushIn .28s cubic-bezier(.2,.9,.3,1)}
.screen.animate-tab{animation:fadeIn .18s}
@keyframes pushIn{from{transform:translateX(24px);opacity:0}to{transform:none;opacity:1}}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}

.large-title{
  font-size:34px;font-weight:700;letter-spacing:-.028em;
  padding:8px 20px 16px;line-height:1.15;
  padding-left:calc(20px + var(--safe-left));
  padding-right:calc(20px + var(--safe-right));
}
.large-sub{
  font-size:13px;color:var(--txt-2);margin-top:-10px;
  padding:0 20px 20px;line-height:1.4;
  padding-left:calc(20px + var(--safe-left));
  padding-right:calc(20px + var(--safe-right));
}

/* ===== TABBAR ===== */
.tabbar{
  flex:none;z-index:50;
  background:rgba(20,20,22,.82);
  -webkit-backdrop-filter:saturate(180%) blur(20px);
  backdrop-filter:saturate(180%) blur(20px);
  border-top:.5px solid var(--sep);
  display:flex;justify-content:space-around;
  padding:6px 0 calc(6px + var(--safe-bottom));
}
.tab{
  flex:1;display:flex;flex-direction:column;align-items:center;gap:3px;
  padding:4px 0;color:var(--txt-3);font-size:10px;font-weight:500;
  letter-spacing:.01em;position:relative;transition:color .15s;
  min-height:44px;justify-content:center;
}
.tab.active{color:var(--gold)}
.tab svg{width:26px;height:26px;stroke-width:1.6;fill:none;stroke:currentColor}
.tab.active svg{stroke-width:2}
.tab .tab-badge{
  position:absolute;top:2px;right:calc(50% - 20px);
  background:var(--red);color:#fff;font-size:9px;font-weight:700;
  min-width:15px;height:15px;padding:0 3px;border-radius:20px;
  display:grid;place-items:center;border:1.5px solid #141416;
}

/* ===== LOGIN ===== */
.login{
  min-height:100dvh;display:flex;flex-direction:column;
  align-items:center;justify-content:center;
  padding:40px 24px calc(40px + var(--safe-bottom));
  padding-top:calc(40px + var(--safe-top));
  background:radial-gradient(ellipse 600px 400px at 50% 0%,rgba(212,184,120,.12),transparent 70%);
}
.login-logo{
  width:72px;height:72px;border-radius:18px;
  background:linear-gradient(135deg,#e0c890,#8a6d3b);
  display:grid;place-items:center;color:#1a1a1a;
  font-size:32px;font-weight:800;letter-spacing:-.02em;
  margin-bottom:16px;box-shadow:0 12px 32px rgba(212,184,120,.25);
}
.login h1{font-size:28px;font-weight:700;letter-spacing:.2em;margin-bottom:4px}
.login-brand-sub{
  font-size:11px;color:var(--txt-2);letter-spacing:.24em;
  font-weight:600;margin-bottom:40px;
}
.login h2{font-size:24px;font-weight:700;letter-spacing:-.02em;margin-bottom:8px;text-align:center}
.login .hint{
  font-size:14px;color:var(--txt-2);text-align:center;
  max-width:320px;line-height:1.45;margin-bottom:28px;
}
.login-form{width:100%;max-width:360px}

/* ===== FORM CONTROLS ===== */
.ios-field{
  background:var(--bg-1);border-radius:12px;
  padding:0 16px;height:52px;
  display:flex;align-items:center;margin-bottom:12px;
  transition:background .15s;
}
.ios-field:focus-within{background:var(--bg-2)}
.ios-field input{
  flex:1;background:none;border:none;outline:none;
  color:#fff;font-size:17px;height:100%;
}
.ios-field input::placeholder{color:var(--txt-3)}
.ios-field input.otp{
  text-align:center;letter-spacing:.5em;font-size:24px;font-weight:600;
  padding-left:.5em;
}

.ios-btn{
  height:50px;width:100%;border-radius:12px;
  font-size:17px;font-weight:600;letter-spacing:-.01em;
  display:flex;align-items:center;justify-content:center;gap:8px;
  transition:transform .1s,opacity .15s,background .15s;
}
.ios-btn:active{transform:scale(.97);opacity:.85}
.ios-btn-primary{background:var(--gold);color:#1a1a1a}
.ios-btn-secondary{background:var(--bg-2);color:#fff}
.ios-btn-danger{background:rgba(255,69,58,.12);color:var(--red)}
.ios-btn-sm{height:36px;font-size:15px;border-radius:10px;padding:0 14px;width:auto}

/* ===== GROUPED LISTS (iOS) ===== */
.group{margin:0 16px 24px;padding-left:var(--safe-left);padding-right:var(--safe-right)}
.group-title{
  font-size:13px;color:var(--txt-2);text-transform:uppercase;
  letter-spacing:.06em;font-weight:500;
  padding:0 16px 8px;margin-left:-16px;
}
.group-body{background:var(--bg-1);border-radius:12px;overflow:hidden}
.group-row{
  display:flex;align-items:center;gap:12px;
  padding:13px 16px;min-height:52px;
  border-top:.5px solid var(--sep);
  transition:background .15s;
  cursor:pointer;position:relative;
}
.group-row:first-child{border-top:none}
.group-row:active{background:var(--bg-2)}
.group-row-main{flex:1;min-width:0}
.group-row-title{font-size:16px;font-weight:500;line-height:1.3;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.group-row-sub{font-size:13px;color:var(--txt-2);margin-top:2px;line-height:1.35}
.group-row-chev{
  width:8px;height:13px;flex:none;color:var(--txt-3);
}
.group-row-value{font-size:16px;color:var(--txt-2);flex:none}
.group-row.gold .group-row-title{color:var(--gold)}

/* ===== CARDS ===== */
.card{
  background:var(--bg-1);border-radius:14px;
  padding:16px;margin:0 16px 16px;
  margin-left:calc(16px + var(--safe-left));
  margin-right:calc(16px + var(--safe-right));
}
.card-head{display:flex;justify-content:space-between;align-items:flex-start;gap:12px;margin-bottom:10px}
.card-title-sm{font-size:12px;color:var(--txt-2);text-transform:uppercase;letter-spacing:.06em;font-weight:600;margin-bottom:12px}
.card-h{font-size:17px;font-weight:600;letter-spacing:-.01em}
.card-sub{font-size:13px;color:var(--txt-2);margin-top:2px}
.card.hl{border:1px solid rgba(212,184,120,.35);background:linear-gradient(180deg,rgba(212,184,120,.06),var(--bg-1))}

/* ===== STATS GRID ===== */
.stats-grid{
  display:grid;grid-template-columns:1fr 1fr;gap:10px;
  padding:0 16px 16px;
  padding-left:calc(16px + var(--safe-left));
  padding-right:calc(16px + var(--safe-right));
}
.stat-card{
  background:var(--bg-1);border-radius:14px;padding:14px;
  min-height:88px;display:flex;flex-direction:column;justify-content:space-between;
}
.stat-label{font-size:11px;color:var(--txt-2);text-transform:uppercase;letter-spacing:.05em;font-weight:600}
.stat-value{font-size:26px;font-weight:700;letter-spacing:-.03em;line-height:1.1}
.stat-value.gold{color:var(--gold)}
.stat-value.green{color:var(--green)}

/* ===== PILLS / CHIPS ===== */
.pill{
  display:inline-flex;align-items:center;gap:5px;
  font-size:12px;font-weight:600;padding:3px 9px;border-radius:20px;
  white-space:nowrap;
}
.pill::before{content:"";width:6px;height:6px;border-radius:50%;background:currentColor}
.pill.gold{background:rgba(212,184,120,.15);color:var(--gold)}
.pill.green{background:rgba(48,209,88,.15);color:var(--green)}
.pill.gray{background:rgba(235,235,245,.1);color:var(--txt-2)}
.pill.orange{background:rgba(255,159,10,.15);color:var(--orange)}
.pill.red{background:rgba(255,69,58,.15);color:var(--red)}
.pill.blue{background:rgba(10,132,255,.15);color:var(--blue)}
.chips{display:flex;flex-wrap:wrap;gap:6px;margin-top:10px}
.chip{
  font-size:12px;color:var(--txt-2);background:var(--bg-2);
  padding:4px 10px;border-radius:20px;
}
.chip.gold{color:var(--gold);background:rgba(212,184,120,.12)}

/* ===== PROGRESS / TIMELINE ===== */
.progress{height:4px;background:var(--bg-3);border-radius:4px;overflow:hidden;margin:12px 0 6px}
.progress span{display:block;height:100%;background:linear-gradient(90deg,var(--gold-dim),var(--gold));border-radius:4px;transition:width .4s}
.progress-meta{display:flex;justify-content:space-between;font-size:12px;color:var(--txt-2)}

.timeline{display:flex;flex-direction:column;margin-top:16px}
.tl-row{display:flex;gap:12px;padding-bottom:16px;position:relative}
.tl-row:last-child{padding-bottom:0}
.tl-row::before{content:"";position:absolute;left:6px;top:16px;bottom:0;width:1.5px;background:var(--bg-3)}
.tl-row:last-child::before{display:none}
.tl-dot{width:13px;height:13px;border-radius:50%;border:2px solid var(--bg-3);background:#000;flex:none;margin-top:3px;z-index:1}
.tl-row.done .tl-dot{background:var(--gold);border-color:var(--gold)}
.tl-row.active .tl-dot{border-color:var(--gold);box-shadow:0 0 0 4px rgba(212,184,120,.15)}
.tl-name{font-size:14px;font-weight:500}
.tl-row.done .tl-name{color:var(--txt-2)}
.tl-row.active .tl-name{color:var(--gold);font-weight:600}
.tl-ts{font-size:12px;color:var(--txt-2);margin-top:2px}

/* ===== ESTIMATE ===== */
.est-line{display:flex;justify-content:space-between;gap:12px;padding:10px 0;border-bottom:.5px solid var(--sep);font-size:14px}
.est-line:last-of-type{border-bottom:none}
.est-line .lbl{color:var(--txt-2);flex:1}
.est-line .price{font-weight:600;white-space:nowrap}
.est-total{display:flex;justify-content:space-between;padding-top:12px;margin-top:4px;border-top:.5px solid var(--sep);font-size:17px;font-weight:700}
.est-actions{display:flex;gap:8px;margin-top:14px}
.est-actions .ios-btn{flex:1;height:44px;font-size:15px}

/* ===== PHOTO GRID ===== */
.photo-grid{
  display:grid;grid-template-columns:repeat(2,1fr);gap:6px;
  margin:0 16px 16px;margin-left:calc(16px + var(--safe-left));margin-right:calc(16px + var(--safe-right));
}
.photo{
  aspect-ratio:1;border-radius:10px;overflow:hidden;position:relative;
  background-size:cover;background-position:center;
  transition:transform .1s;cursor:pointer;
}
.photo:active{transform:scale(.97)}
.photo .tag{
  position:absolute;left:7px;top:7px;font-size:10px;font-weight:700;
  letter-spacing:.08em;padding:2px 7px;border-radius:20px;
  background:rgba(0,0,0,.7);-webkit-backdrop-filter:blur(6px);backdrop-filter:blur(6px);
}
.photo .ts{
  position:absolute;left:7px;bottom:7px;font-size:10px;color:rgba(255,255,255,.85);
  background:rgba(0,0,0,.55);padding:2px 6px;border-radius:5px;
}

/* ===== LIGHTBOX ===== */
.lb{
  position:fixed;inset:0;background:#000;z-index:400;
  display:flex;flex-direction:column;animation:fadeIn .2s;
}
.lb-top{
  position:absolute;top:0;left:0;right:0;z-index:2;
  display:flex;justify-content:space-between;align-items:center;
  padding:8px 12px;padding-top:calc(8px + var(--safe-top));
  background:linear-gradient(180deg,rgba(0,0,0,.65),transparent);
}
.lb-btn{
  width:44px;height:44px;border-radius:50%;
  background:rgba(255,255,255,.12);-webkit-backdrop-filter:blur(10px);backdrop-filter:blur(10px);
  display:grid;place-items:center;color:#fff;
  transition:transform .15s;
}
.lb-btn:active{transform:scale(.9)}
.lb-stage{
  flex:1;background-size:cover;background-position:center;position:relative;
  margin:auto;max-width:100%;max-height:100%;
}
.lb-meta{
  position:absolute;left:16px;bottom:calc(16px + var(--safe-bottom));
  right:16px;background:rgba(0,0,0,.65);-webkit-backdrop-filter:blur(10px);backdrop-filter:blur(10px);
  padding:10px 14px;border-radius:12px;font-size:13px;text-align:center;
}
.lb-nav{
  position:absolute;top:50%;transform:translateY(-50%);
  width:48px;height:48px;border-radius:50%;
  background:rgba(0,0,0,.5);-webkit-backdrop-filter:blur(10px);backdrop-filter:blur(10px);
  border:1px solid rgba(255,255,255,.15);
  display:grid;place-items:center;color:#fff;z-index:2;
}
.lb-nav.prev{left:12px}
.lb-nav.next{right:12px}

/* ===== CALENDAR ===== */
.calendar{
  display:grid;grid-template-columns:repeat(7,1fr);gap:4px;
  padding:4px 0;
}
.cal-dow{font-size:11px;color:var(--txt-3);text-align:center;font-weight:600;padding:4px 0}
.cal-day{
  aspect-ratio:1;border-radius:9px;
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  font-size:14px;font-weight:600;position:relative;
  transition:background .1s;
}
.cal-day:active{background:var(--bg-3)}
.cal-day.disabled{opacity:.25;pointer-events:none}
.cal-day.empty{pointer-events:none}
.cal-day.selected{background:var(--gold);color:#1a1a1a}
.cal-day .cnt{font-size:9px;color:var(--green);font-weight:700;margin-top:-2px}
.cal-day.selected .cnt{color:#1a1a1a;opacity:.7}

.slots{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:14px}
.slot{
  padding:14px 8px;background:var(--bg-2);border-radius:10px;
  font-size:15px;font-weight:600;text-align:center;
  transition:all .15s;
}
.slot:active{transform:scale(.96)}
.slot.selected{background:var(--gold);color:#1a1a1a}
.slot.taken{opacity:.3;text-decoration:line-through;pointer-events:none}

/* ===== CHAT ===== */
.chat{
  display:flex;flex-direction:column;height:calc(100dvh - var(--nav-h) - var(--safe-top));
  background:#000;
}
.chat-body{flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:6px}
.msg{
  max-width:78%;padding:9px 14px;border-radius:18px;
  font-size:15px;line-height:1.35;word-wrap:break-word;
  animation:msgIn .2s;
}
.msg.them{background:var(--bg-2);align-self:flex-start;border-bottom-left-radius:4px}
.msg.me{background:var(--blue);color:#fff;align-self:flex-end;border-bottom-right-radius:4px}
.msg .ts{font-size:10px;opacity:.6;display:block;margin-top:3px}
@keyframes msgIn{from{opacity:0;transform:translateY(4px)}to{opacity:1;transform:none}}
.chat-input{
  display:flex;gap:8px;padding:10px 12px;
  padding-bottom:calc(10px + var(--safe-bottom));
  background:var(--bg-1);border-top:.5px solid var(--sep);
}
.chat-input input{
  flex:1;background:var(--bg-2);border:none;border-radius:20px;
  padding:10px 16px;font-size:16px;color:#fff;outline:none;
}
.chat-send{
  width:38px;height:38px;border-radius:50%;background:var(--blue);
  display:grid;place-items:center;color:#fff;flex:none;
  transition:transform .15s;
}
.chat-send:active{transform:scale(.9)}

/* ===== SHEET ===== */
.sheet-backdrop{
  position:fixed;inset:0;background:rgba(0,0,0,.4);
  z-index:300;animation:fadeIn .2s;
  -webkit-backdrop-filter:blur(2px);backdrop-filter:blur(2px);
}
.sheet{
  position:fixed;left:0;right:0;bottom:0;
  background:var(--bg-1);border-radius:16px 16px 0 0;
  z-index:301;max-height:85vh;
  padding-bottom:var(--safe-bottom);
  animation:sheetIn .32s cubic-bezier(.2,.9,.3,1);
  display:flex;flex-direction:column;
}
.sheet-grabber{width:36px;height:5px;background:var(--bg-3);border-radius:3px;margin:8px auto 0;flex:none}
.sheet-head{padding:14px 20px 10px;flex:none;display:flex;justify-content:space-between;align-items:center}
.sheet-title{font-size:20px;font-weight:700;letter-spacing:-.02em}
.sheet-close{
  width:32px;height:32px;border-radius:50%;
  background:var(--bg-2);display:grid;place-items:center;
  color:var(--txt-2);
}
.sheet-body{flex:1;overflow-y:auto;padding-bottom:12px}
@keyframes sheetIn{from{transform:translateY(100%)}to{transform:none}}

/* ===== ALERT ===== */
.alert-backdrop{
  position:fixed;inset:0;background:rgba(0,0,0,.4);z-index:300;
  display:grid;place-items:center;padding:40px 24px;
  animation:fadeIn .18s;
}
.alert{
  background:rgba(44,44,46,.94);
  -webkit-backdrop-filter:blur(20px);backdrop-filter:blur(20px);
  border-radius:14px;max-width:280px;width:100%;overflow:hidden;
  animation:alertIn .22s cubic-bezier(.2,.9,.3,1);
}
.alert-body{padding:19px 16px 16px;text-align:center}
.alert-title{font-size:17px;font-weight:600;margin-bottom:4px}
.alert-text{font-size:13px;color:var(--txt-2);line-height:1.4}
.alert-actions{display:flex;border-top:.5px solid rgba(255,255,255,.12)}
.alert-btn{
  flex:1;padding:12px;font-size:17px;color:var(--blue);
  border-right:.5px solid rgba(255,255,255,.12);
}
.alert-btn:last-child{border-right:none}
.alert-btn.danger{color:var(--red);font-weight:600}
.alert-btn.primary{font-weight:600}
.alert-btn:active{background:rgba(255,255,255,.06)}
@keyframes alertIn{from{opacity:0;transform:scale(1.08)}to{opacity:1;transform:none}}

/* ===== TOAST ===== */
.toast-root{
  position:fixed;top:calc(var(--safe-top) + 8px);left:12px;right:12px;
  z-index:500;display:flex;flex-direction:column;gap:8px;pointer-events:none;
}
.toast{
  background:rgba(44,44,46,.94);
  -webkit-backdrop-filter:blur(20px);backdrop-filter:blur(20px);
  padding:12px 16px;border-radius:14px;
  font-size:14px;font-weight:500;
  display:flex;align-items:center;gap:10px;
  box-shadow:0 8px 24px rgba(0,0,0,.4);
  animation:toastIn .3s cubic-bezier(.2,.9,.3,1);
  pointer-events:auto;
}
.toast.ok{border-left:3px solid var(--green)}
.toast.err{border-left:3px solid var(--red)}
.toast svg{width:18px;height:18px;stroke:currentColor;fill:none;stroke-width:2;flex:none}
.toast.ok svg{color:var(--green)}
.toast.err svg{color:var(--red)}
@keyframes toastIn{from{transform:translateY(-20px);opacity:0}to{transform:none;opacity:1}}

/* ===== VEHICLE / SEARCH / MISC ===== */
.veh{display:flex;gap:14px;align-items:center}
.veh-photo{
  width:80px;height:56px;border-radius:10px;flex:none;
  background-size:cover;background-position:center;
  border:1px solid var(--sep);
}
.search-wrap{
  padding:0 16px 12px;
  padding-left:calc(16px + var(--safe-left));padding-right:calc(16px + var(--safe-right));
}
.search-field{
  background:var(--bg-2);border-radius:10px;height:38px;
  display:flex;align-items:center;padding:0 10px;gap:8px;
  color:var(--txt-2);
}
.search-field input{
  flex:1;background:none;border:none;outline:none;
  color:#fff;font-size:16px;
}
.search-field svg{width:16px;height:16px;stroke:currentColor;fill:none;stroke-width:2}
.filter-seg{
  display:flex;background:var(--bg-2);border-radius:9px;
  padding:2px;margin:0 16px 12px;
  margin-left:calc(16px + var(--safe-left));margin-right:calc(16px + var(--safe-right));
}
.filter-seg button{
  flex:1;padding:8px 4px;font-size:13px;font-weight:600;color:var(--txt-2);
  border-radius:7px;transition:all .15s;
}
.filter-seg button.active{background:var(--bg-3);color:#fff}

/* ===== SWITCH ===== */
.switch{
  position:relative;width:51px;height:31px;flex:none;
  border-radius:20px;background:var(--bg-3);transition:background .2s;
}
.switch input{position:absolute;opacity:0;width:0;height:0}
.switch::after{
  content:"";position:absolute;top:2px;left:2px;
  width:27px;height:27px;border-radius:50%;background:#fff;
  transition:transform .2s;box-shadow:0 2px 4px rgba(0,0,0,.2);
}
.switch.on{background:var(--green)}
.switch.on::after{transform:translateX(20px)}

/* ===== EMPTY ===== */
.empty{
  padding:60px 20px;text-align:center;color:var(--txt-2);
  font-size:14px;line-height:1.5;
}
.empty svg{width:48px;height:48px;stroke:var(--txt-3);fill:none;stroke-width:1.2;margin-bottom:12px}
.empty-title{font-size:17px;font-weight:600;color:var(--txt);margin-bottom:4px}

/* ===== TAB BAR HIDDEN ===== */
.screen.no-pad{padding-bottom:var(--safe-bottom)!important}
</style>
</head>
<body>

<div id="app"></div>
<div class="toast-root" id="toast-root"></div>
<div id="overlay-root"></div>

<script>
'use strict';

/* ================================================================
   DB
   ================================================================ */
const DB_KEY='atelier_ios_v1';
const DEFAULT_DB = {
  auth:false,
  user:{ id:'u1', name:'Александр Волков', phone:'+7 999 123-45-67',
    email:'a.volkov@mail.ru', tier:'Platinum', bonuses:2400, since:2023,
    notify:{email:true,sms:true,push:true} },
  vehicles:[
    { id:'v1', make:'Porsche', model:'911 Carrera S', year:2022,
      plate:'А 911 АС 77', vin:'WP0AB2A99NS212345', mileage:24800,
      color:'Guards Red', grad:'linear-gradient(135deg,#3a1a1a,#7a2a2a,#1a0a0a)',
      warrantyUntil:'2027-03-15',
      access:[
        {id:'a1',name:'Александр Волков',role:'owner',roleLabel:'Владелец',me:true},
        {id:'a2',name:'Ирина Волкова',role:'member',roleLabel:'Член семьи · без платежей'}
      ]},
    { id:'v2', make:'Mercedes-Benz', model:'GLE 450', year:2021,
      plate:'М 450 МВ 77', vin:'4JGFB4KB1MA123456', mileage:41200,
      color:'Obsidian Black', grad:'linear-gradient(135deg,#1e2a33,#33475a,#131a20)',
      warrantyUntil:'2026-08-01',
      access:[{id:'a3',name:'Александр Волков',role:'owner',roleLabel:'Владелец',me:true}]}
  ],
  orders:[
    { id:'o1', vehicleId:'v1', title:'Комплексный детейлинг + керамика 9H',
      created:'2026-11-12', status:'in_progress', manager:'Дмитрий Ковалёв',
      stages:[
        {name:'Приёмка и дефектовка',state:'done',ts:'12.11 · 09:40'},
        {name:'Мойка и обезжиривание',state:'done',ts:'12.11 · 11:15'},
        {name:'Полировка кузова (3 этапа)',state:'active',ts:'в работе · 14:20'},
        {name:'Нанесение керамики',state:'pending',ts:'—'},
        {name:'Контроль качества и выдача',state:'pending',ts:'—'}
      ],
      estimate:{status:'pending',items:[
        {label:'Комплексная мойка и обезжиривание',price:12000},
        {label:'Полировка кузова (3 этапа)',price:38000},
        {label:'Керамическое покрытие 9H, 3 слоя',price:42000},
        {label:'Химчистка колёсных дисков',price:8000}
      ]},
      photos:[
        {id:'p1',stage:'ДО',ts:'12.11 · 09:44',grad:'linear-gradient(135deg,#3a2b20,#5c4430,#221812)'},
        {id:'p2',stage:'ДО',ts:'12.11 · 09:45',grad:'linear-gradient(135deg,#2f2a24,#4d4437,#1c1915)'},
        {id:'p3',stage:'ПРОЦЕСС',ts:'12.11 · 12:10',grad:'linear-gradient(135deg,#1c2a35,#2f4a5c,#0f171d)'},
        {id:'p4',stage:'ПРОЦЕСС',ts:'12.11 · 14:32',grad:'linear-gradient(135deg,#20303a,#35505f,#101a20)'}
      ]},
    { id:'o2', vehicleId:'v2', title:'Химчистка салона + озонирование',
      created:'2026-11-05', status:'ready', manager:'Дмитрий Ковалёв',
      stages:[
        {name:'Приёмка',state:'done',ts:'05.11 · 10:00'},
        {name:'Химчистка салона',state:'done',ts:'05.11 · 13:20'},
        {name:'Озонирование',state:'done',ts:'05.11 · 15:00'},
        {name:'Готов к выдаче',state:'active',ts:'05.11 · 16:10'}
      ],
      estimate:{status:'approved',items:[
        {label:'Химчистка салона (полная)',price:24000},
        {label:'Озонирование',price:4500},
        {label:'Уход за кожаным салоном',price:6500}
      ]},
      photos:[
        {id:'p5',stage:'ДО',ts:'05.11 · 10:05',grad:'linear-gradient(135deg,#2e2320,#4a3a34,#1a1311)'},
        {id:'p6',stage:'ПОСЛЕ',ts:'05.11 · 16:02',grad:'linear-gradient(135deg,#1f2b26,#33513f,#101a16)'}
      ]},
    { id:'o3', vehicleId:'v1', title:'Полировка + защита ЛКП',
      created:'2026-09-03', status:'done', manager:'Артём Соколов',
      stages:[
        {name:'Приёмка',state:'done',ts:'03.09 · 09:00'},
        {name:'Полировка',state:'done',ts:'03.09 · 14:00'},
        {name:'Защита ЛКП',state:'done',ts:'04.09 · 12:00'},
        {name:'Выдача',state:'done',ts:'04.09 · 17:30'}
      ],
      estimate:{status:'approved',items:[
        {label:'Полировка кузова',price:32000},
        {label:'Защитный состав',price:14000}
      ]},
      photos:[
        {id:'p7',stage:'ПОСЛЕ',ts:'04.09 · 17:10',grad:'linear-gradient(135deg,#2a2a30,#4a4a58,#181820)'}
      ]}
  ],
  payments:[
    {id:'pay1',date:'12.11.2026',orderId:'o1',method:'СБП',amount:30000,status:'paid',kind:'Предоплата'},
    {id:'pay2',date:'05.11.2026',orderId:'o2',method:'Карта',amount:35000,status:'paid',kind:'Полная оплата'},
    {id:'pay3',date:'04.09.2026',orderId:'o3',method:'Карта',amount:46000,status:'paid',kind:'Полная оплата'}
  ],
  documents:[
    {id:'d1',orderId:'o1',title:'Смета №O1-11/2026',type:'Смета',date:'12.11.2026',size:'124 КБ'},
    {id:'d2',orderId:'o1',title:'Чек об оплате (предоплата)',type:'Чек',date:'12.11.2026',size:'86 КБ'},
    {id:'d3',orderId:'o2',title:'Акт выполненных работ',type:'Акт',date:'05.11.2026',size:'156 КБ'},
    {id:'d4',orderId:'o2',title:'Гарантийный талон',type:'Гарантия',date:'05.11.2026',size:'98 КБ'},
    {id:'d5',orderId:'o3',title:'Акт выполненных работ',type:'Акт',date:'04.09.2026',size:'142 КБ'},
    {id:'d6',orderId:'o3',title:'Гарантийный талон',type:'Гарантия',date:'04.09.2026',size:'92 КБ'}
  ],
  messages:[
    {id:'m1',from:'them',text:'Александр, добрый день! Заказ №O1 принят в работу. Начинаем с дефектовки.',ts:'12.11 · 09:35'},
    {id:'m2',from:'them',text:'Обнаружили несколько микроцарапин на капоте — включили в смету доп. полировку.',ts:'12.11 · 14:10'},
    {id:'m3',from:'me',text:'Спасибо, посмотрю смету.',ts:'12.11 · 14:22'}
  ],
  notifications:[
    {id:'n1',title:'Смета на согласовании',text:'Заказ №O1 · комплексный детейлинг',ts:'14:10',read:false},
    {id:'n2',title:'Фотоотчёт обновлён',text:'4 новых фото по заказу №O1',ts:'14:32',read:false},
    {id:'n3',title:'Автомобиль готов к выдаче',text:'Mercedes-Benz GLE 450 · заказ №O2',ts:'05.11',read:true}
  ],
  sessions:[
    {id:'s1',device:'Chrome · Windows',place:'Москва',last:'сейчас',current:true},
    {id:'s2',device:'Safari · iPhone 15',place:'Москва',last:'2 дня назад',current:false}
  ]
};

function loadDB(){
  try{
    const raw=localStorage.getItem(DB_KEY);
    if(raw) return Object.assign({},DEFAULT_DB,JSON.parse(raw));
  }catch(e){}
  return JSON.parse(JSON.stringify(DEFAULT_DB));
}
let DB=loadDB();
function save(){ try{localStorage.setItem(DB_KEY,JSON.stringify(DB));}catch(e){} }
function resetDemo(){
  localStorage.removeItem(DB_KEY);
  DB=JSON.parse(JSON.stringify(DEFAULT_DB));
  DB.auth=true;
  location.hash='#/dashboard';
  render();
  toast('Демо сброшено','ok');
}

/* ================================================================
   UTILS
   ================================================================ */
const $=(s,el=document)=>el.querySelector(s);
const $$=(s,el=document)=>Array.from(el.querySelectorAll(s));
const money=n=>n.toLocaleString('ru-RU')+' ₽';
const initials=n=>n.split(' ').map(w=>w[0]).slice(0,2).join('').toUpperCase();
const carName=id=>{const v=DB.vehicles.find(x=>x.id===id);return v?v.make+' '+v.model:'—';};
const total=est=>est.items.reduce((s,i)=>s+i.price,0);
const pendingEstimates=()=>DB.orders.filter(o=>o.estimate.status==='pending').length;
const unreadNotifs=()=>DB.notifications.filter(n=>!n.read).length;
const activeOrders=()=>DB.orders.filter(o=>o.status!=='done');
const progressOf=o=>{
  const done=o.stages.filter(s=>s.state==='done').length;
  return Math.round(done/o.stages.length*100);
};
const STATUS={
  in_progress:{cls:'gold',label:'В работе'},
  ready:{cls:'green',label:'Готов к выдаче'},
  done:{cls:'gray',label:'Завершён'}
};
const formatDate=iso=>new Date(iso).toLocaleDateString('ru-RU',{day:'2-digit',month:'2-digit',year:'numeric'});
const nowTs=()=>{
  const d=new Date();
  return d.toLocaleDateString('ru-RU',{day:'2-digit',month:'2-digit'})+' · '+
         d.toLocaleTimeString('ru-RU',{hour:'2-digit',minute:'2-digit'});
};
const escapeHtml=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const haptic=(ms=8)=>{ try{ navigator.vibrate && navigator.vibrate(ms); }catch(e){} };

function icon(name,cls=''){
  return '<svg class="ico '+cls+'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" style="width:18px;height:18px"><use href="#i-'+name+'"/></svg>';
}

function toast(msg,type=''){
  const el=document.createElement('div');
  el.className='toast '+type;
  const ic=type==='ok'?'<svg viewBox="0 0 24 24"><path d="M20 6 9 17l-5-5"/></svg>':
    type==='err'?'<svg viewBox="0 0 24 24"><path d="M18 6 6 18M6 6l12 12"/></svg>':
    '<svg viewBox="0 0 24 24"><path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"/></svg>';
  el.innerHTML=ic+'<span>'+escapeHtml(msg)+'</span>';
  $('#toast-root').appendChild(el);
  setTimeout(()=>{el.style.transition='opacity .3s,transform .3s';el.style.opacity='0';el.style.transform='translateY(-10px)';},2400);
  setTimeout(()=>el.remove(),2800);
}

function downloadText(filename,content){
  const blob=new Blob([content],{type:'text/plain;charset=utf-8'});
  const url=URL.createObjectURL(blob);
  const a=document.createElement('a');
  a.href=url;a.download=filename;a.style.display='none';
  document.body.appendChild(a);a.click();
  setTimeout(()=>{a.remove();URL.revokeObjectURL(url);},200);
}

function openAlert({title,text,confirmText='OK',cancelText='Отмена',danger=false,onConfirm}){
  const root=$('#overlay-root');
  root.innerHTML=
    '<div class="alert-backdrop">'+
      '<div class="alert">'+
        '<div class="alert-body">'+
          '<div class="alert-title">'+escapeHtml(title)+'</div>'+
          '<div class="alert-text">'+escapeHtml(text)+'</div>'+
        '</div>'+
        '<div class="alert-actions">'+
          '<button class="alert-btn" data-act="alert-close">'+escapeHtml(cancelText)+'</button>'+
          '<button class="alert-btn '+(danger?'danger':'primary')+'" data-act="alert-confirm">'+escapeHtml(confirmText)+'</button>'+
        '</div>'+
      '</div>'+
    '</div>';
}
function closeOverlay(){ $('#overlay-root').innerHTML=''; }

function openSheet({title,body,onMount}){
  const root=$('#overlay-root');
  root.innerHTML=
    '<div class="sheet-backdrop" data-act="sheet-close"></div>'+
    '<div class="sheet">'+
      '<div class="sheet-grabber"></div>'+
      '<div class="sheet-head">'+
        '<div class="sheet-title">'+escapeHtml(title)+'</div>'+
        '<button class="sheet-close" data-act="sheet-close"><svg viewBox="0 0 24 24" width="16" height="16" stroke="currentColor" fill="none" stroke-width="2.4"><path d="M18 6 6 18M6 6l12 12"/></svg></button>'+
      '</div>'+
      '<div class="sheet-body">'+body+'</div>'+
    '</div>';
  if(onMount) setTimeout(onMount,50);
}

/* ================================================================
   ROUTER + STATE
   ================================================================ */
const TAB_ROUTES=['dashboard','orders','booking','photos','profile'];
const PUSHED_ROUTES=['estimates','documents','payments','messages','vehicles'];

let state={
  route:'/dashboard',
  orderFilter:'all',
  orderQuery:'',
  booking:{day:null,slot:null,vehicle:null,service:null},
  lightbox:null,
  navScrolled:false
};

function parseRoute(hash){
  const path=hash.replace('#','')||'/dashboard';
  const parts=path.split('/').filter(Boolean);
  return {path,parts};
}
function navigate(path){
  if(location.hash==='#'+path){ render(); return; }
  location.hash='#'+path;
}
window.addEventListener('hashchange',()=>{
  const {path}=parseRoute(location.hash);
  state.route=path;
  state.lightbox=null;
  render();
  window.scrollTo(0,0);
  const screen=$('#screen');
  if(screen) screen.scrollTop=0;
});

/* ================================================================
   RENDER
   ================================================================ */
function render(){
  const app=$('#app');
  if(!DB.auth){ app.innerHTML=renderLogin(); return; }

  const {parts}=parseRoute(state.route);
  const section=parts[0]||'dashboard';
  const orderId=parts[0]==='orders'&&parts[1]?parts[1]:null;
  const isRoot=TAB_ROUTES.includes(section)&&!orderId;
  const isPushed=!isRoot;

  app.innerHTML=
    '<div class="app">'+
      renderNavbar(section,isPushed,orderId)+
      '<div class="screen'+(isRoot?' has-tabbar':' no-pad')+(isPushed?' animate-push':'')+'" id="screen">'+
        renderPage(section,orderId)+
      '</div>'+
      (isRoot?renderTabbar(section):'')+
    '</div>';

  bindScreen();
  if(section==='messages'){
    const body=$('#chat-body');
    if(body) body.scrollTop=body.scrollHeight;
  }
}

/* ---------- NAVBAR ---------- */
function renderNavbar(section,isPushed,orderId){
  const titles={
    dashboard:'Главная',orders:orderId?'Заказ':'Заказы',
    booking:'Запись',photos:'Фото',profile:'Профиль',
    estimates:'Сметы',documents:'Документы',payments:'Платежи',
    messages:'Чат',vehicles:'Мои авто'
  };
  let left='', right='', centerTitle=titles[section]||'';
  const unread=unreadNotifs();

  if(isPushed){
    left='<button class="nav-btn" data-act="back"><svg class="chev" viewBox="0 0 12 20" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="m10 2-8 8 8 8"/></svg><span>Назад</span></button>';
  } else {
    left='<div class="nav-spacer"></div>';
  }

  if(section==='dashboard'||isPushed){
    right='<div class="nav-spacer"></div>';
  } else {
    right='<button class="nav-btn icon-only" data-act="open-notifs" aria-label="Уведомления" style="position:relative">'+
      '<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"/><path d="M10.3 21a1.9 1.9 0 0 0 3.4 0"/></svg>'+
      (unread?'<span class="nav-badge">'+unread+'</span>':'')+
    '</button>';
  }

  // для dashboard — колокольчик + профиль
  if(section==='dashboard'){
    right='<button class="nav-btn icon-only" data-act="open-notifs" style="position:relative">'+
      '<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"/><path d="M10.3 21a1.9 1.9 0 0 0 3.4 0"/></svg>'+
      (unread?'<span class="nav-badge">'+unread+'</span>':'')+
    '</button>';
  }

  return '<div class="navbar" id="navbar">'+
    '<div class="navbar-inner">'+
      left+
      '<div class="navbar-title" id="navbar-title">'+escapeHtml(centerTitle)+'</div>'+
      right+
    '</div>'+
  '</div>';
}

function bindScreen(){
  const screen=$('#screen');
  const nav=$('#navbar');
  const navTitle=$('#navbar-title');
  if(!screen||!nav) return;

  const checkScroll=()=>{
    const lt=$('.large-title',$('#app'));
    const scrolled=screen.scrollTop>4;
    nav.classList.toggle('scrolled',scrolled);
    if(lt&&navTitle){
      const ltRect=lt.getBoundingClientRect();
      const navRect=nav.getBoundingClientRect();
      navTitle.classList.toggle('visible',ltRect.bottom<navRect.bottom+8);
    }
  };
  screen.addEventListener('scroll',checkScroll,{passive:true});
  checkScroll();
}

/* ---------- TABBAR ---------- */
function renderTabbar(section){
  const tabs=[
    {id:'dashboard',label:'Главная',icon:'<path d="M12 3 2 12h3v9h6v-6h2v6h6v-9h3L12 3z"/>'},
    {id:'orders',label:'Заказы',icon:'<path d="M8 6h13M8 12h13M8 18h13"/><circle cx="4" cy="6" r="1.2" fill="currentColor"/><circle cx="4" cy="12" r="1.2" fill="currentColor"/><circle cx="4" cy="18" r="1.2" fill="currentColor"/>'},
    {id:'booking',label:'Запись',icon:'<rect x="3" y="4" width="18" height="17" rx="3"/><path d="M16 2v4M8 2v4M3 10h18"/>'},
    {id:'photos',label:'Фото',icon:'<rect x="3" y="3" width="18" height="18" rx="3"/><circle cx="8.5" cy="8.5" r="1.6"/><path d="m3 17 5-5 4 4 4-4 5 5"/>'},
    {id:'profile',label:'Профиль',icon:'<circle cx="12" cy="8" r="4"/><path d="M4 21c0-4.4 3.6-8 8-8s8 3.6 8 8"/>'}
  ];
  const pend=pendingEstimates();
  return '<nav class="tabbar">'+tabs.map(t=>{
    const active=section===t.id;
    return '<button class="tab'+(active?' active':'')+'" data-act="tab" data-id="'+t.id+'">'+
      '<svg viewBox="0 0 24 24">'+t.icon+'</svg>'+
      '<span>'+t.label+'</span>'+
      (t.id==='orders'&&pend?'<span class="tab-badge">'+pend+'</span>':'')+
    '</button>';
  }).join('')+'</nav>';
}

/* ---------- LOGIN ---------- */
let loginStep='phone';
let loginPhone='+7 999 123-45-67';

function renderLogin(){
  const pending=pendingEstimates();
  return '<div class="login">'+
    '<div class="login-logo">A</div>'+
    '<h1>ATELIER</h1>'+
    '<div class="login-brand-sub">PREMIUM DETAILING</div>'+
    (loginStep==='otp'?
      '<h2>Введите код</h2>'+
      '<p class="hint">Мы отправили код на <b>'+escapeHtml(loginPhone)+'</b>. Он действует 5 минут.</p>'+
      '<div class="login-form">'+
        '<div class="ios-field"><input id="otp-input" class="otp" maxlength="4" inputmode="numeric" autocomplete="one-time-code" placeholder="0000" autofocus></div>'+
        '<button class="ios-btn ios-btn-primary" data-act="verify-otp" style="margin-top:8px">Войти</button>'+
        '<div style="text-align:center;margin-top:18px;font-size:13px;color:var(--txt-2)">Демо-код: <b style="color:var(--gold)">1234</b></div>'+
        '<button data-act="back-phone" style="color:var(--txt-2);font-size:14px;width:100%;padding:14px 0;margin-top:8px">← Изменить номер</button>'+
      '</div>'
    :
      '<h2>Личный кабинет</h2>'+
      '<p class="hint">Управляйте заказами, следите за статусом авто и получайте фотоотчёты.</p>'+
      '<div class="login-form">'+
        '<div class="ios-field"><input id="phone-input" type="tel" inputmode="tel" autocomplete="tel" value="'+escapeHtml(loginPhone)+'" placeholder="+7 999 123-45-67"></div>'+
        '<button class="ios-btn ios-btn-primary" data-act="send-otp" style="margin-top:8px">Получить код</button>'+
        '<div style="text-align:center;margin-top:18px;font-size:13px;color:var(--txt-2)">Демо: любой номер, код <b style="color:var(--gold)">1234</b></div>'+
        (pending?'<div style="margin-top:20px;padding:12px 14px;background:var(--gold-bg);border-radius:10px;font-size:13px;color:var(--gold);text-align:center">⚠ '+pending+' смета на согласовании</div>':'')+
      '</div>'
    )+
  '</div>';
}

/* ---------- PAGE ROUTER ---------- */
function renderPage(section,orderId){
  if(section==='dashboard') return pageDashboard();
  if(section==='vehicles') return pageVehicles();
  if(section==='orders') return orderId?pageOrderDetail(orderId):pageOrders();
  if(section==='booking') return pageBooking();
  if(section==='estimates') return pageEstimates();
  if(section==='photos') return pagePhotos();
  if(section==='documents') return pageDocuments();
  if(section==='payments') return pagePayments();
  if(section==='messages') return pageMessages();
  if(section==='profile') return pageProfile();
  return pageDashboard();
}

/* ---------- DASHBOARD ---------- */
function pageDashboard(){
  const active=DB.orders.find(o=>o.status==='in_progress');
  const ready=DB.orders.find(o=>o.status==='ready');
  const pend=pendingEstimates();
  const totalPaid=DB.payments.filter(p=>p.status==='paid').reduce((s,p)=>s+p.amount,0);

  let html='<div class="large-title">Привет, '+escapeHtml(DB.user.name.split(' ')[0])+'</div>'+
    '<div class="large-sub">Менеджер — '+escapeHtml(active?active.manager:'Дмитрий Ковалёв')+' · на связи до 21:00</div>';

  html+='<div class="stats-grid">'+
    '<div class="stat-card"><div class="stat-label">Активные заказы</div><div class="stat-value">'+activeOrders().length+'</div></div>'+
    '<div class="stat-card"><div class="stat-label">Сметы</div><div class="stat-value'+(pend?' gold':'')+'">'+pend+'</div></div>'+
    '<div class="stat-card"><div class="stat-label">Бонусы</div><div class="stat-value gold">'+DB.user.bonuses+'</div></div>'+
    '<div class="stat-card"><div class="stat-label">Оплачено</div><div class="stat-value">'+(totalPaid/1000).toFixed(0)+'k ₽</div></div>'+
  '</div>';

  if(pend){
    const o=DB.orders.find(x=>x.estimate.status==='pending');
    html+='<div class="card hl">'+
      '<div class="card-head"><div>'+
        '<div class="card-h">Нужно согласование</div>'+
        '<div class="card-sub">'+escapeHtml(o.title)+' · '+escapeHtml(carName(o.vehicleId))+'</div>'+
      '</div><span class="pill orange">Смета</span></div>'+
      '<div class="est-total"><span>Итого</span><span>'+money(total(o.estimate))+'</span></div>'+
      '<div class="est-actions">'+
        '<button class="ios-btn ios-btn-primary" data-act="approve" data-id="'+o.id+'">Принять</button>'+
        '<button class="ios-btn ios-btn-danger" data-act="reject" data-id="'+o.id+'">Отклонить</button>'+
      '</div>'+
    '</div>';
  }

  if(active){
    const p=progressOf(active);
    html+='<div class="card">'+
      '<div class="card-head"><div>'+
        '<div class="card-h">'+escapeHtml(carName(active.vehicleId))+'</div>'+
        '<div class="card-sub">'+escapeHtml(active.title)+'</div>'+
      '</div><span class="pill gold">В работе</span></div>'+
      '<div class="progress"><span style="width:'+p+'%"></span></div>'+
      '<div class="progress-meta"><span>'+p+'%</span><span>'+active.stages.filter(s=>s.state==='done').length+' / '+active.stages.length+'</span></div>'+
      '<div class="timeline">'+active.stages.map(tlRow).join('')+'</div>'+
      '<button class="ios-btn ios-btn-secondary" style="margin-top:14px" data-act="nav" data-path="/orders/'+active.id+'">Открыть заказ</button>'+
    '</div>';
  }

  if(ready){
    html+='<div class="card" style="border:1px solid rgba(48,209,88,.3)">'+
      '<div class="card-head"><div>'+
        '<div class="card-h">'+escapeHtml(carName(ready.vehicleId))+' готова</div>'+
        '<div class="card-sub">'+escapeHtml(ready.title)+'</div>'+
      '</div><span class="pill green">Готов</span></div>'+
      '<button class="ios-btn ios-btn-primary" style="margin-top:12px" data-act="schedule-pickup" data-id="'+ready.id+'">Согласовать выдачу</button>'+
    '</div>';
  }

  html+='<div class="group">'+
    '<div class="group-title">Быстрые действия</div>'+
    '<div class="group-body">'+
      '<div class="group-row" data-act="nav" data-path="/booking">'+
        '<div class="group-row-main"><div class="group-row-title">Записаться на детейлинг</div><div class="group-row-sub">Свободные слоты</div></div>'+
        chev()+
      '</div>'+
      '<div class="group-row" data-act="nav" data-path="/documents">'+
        '<div class="group-row-main"><div class="group-row-title">Документы</div><div class="group-row-sub">'+DB.documents.length+' файла</div></div>'+
        chev()+
      '</div>'+
      '<div class="group-row" data-act="nav" data-path="/payments">'+
        '<div class="group-row-main"><div class="group-row-title">Платежи</div><div class="group-row-sub">'+DB.payments.length+' транзакций</div></div>'+
        chev()+
      '</div>'+
      '<div class="group-row" data-act="nav" data-path="/messages">'+
        '<div class="group-row-main"><div class="group-row-title">Сообщения</div><div class="group-row-sub">Чат с менеджером</div></div>'+
        chev()+
      '</div>'+
    '</div>'+
  '</div>';

  html+='<div class="group">'+
    '<div class="group-title">Гараж</div>'+
    '<div class="group-body">'+
      DB.vehicles.map(v=>
        '<div class="group-row" data-act="nav" data-path="/vehicles">'+
          '<div class="veh-photo" style="background:'+v.grad+'"></div>'+
          '<div class="group-row-main"><div class="group-row-title">'+escapeHtml(v.make+' '+v.model)+'</div>'+
          '<div class="group-row-sub">'+escapeHtml(v.plate)+' · '+v.year+'</div></div>'+
          chev()+
        '</div>'
      ).join('')+
    '</div>'+
  '</div>';

  return html;
}

function chev(){
  return '<svg class="group-row-chev" viewBox="0 0 8 13" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m1 1 6 5.5L1 12"/></svg>';
}

function tlRow(s){
  return '<div class="tl-row '+s.state+'">'+
    '<div class="tl-dot"></div>'+
    '<div><div class="tl-name">'+escapeHtml(s.name)+'</div>'+
    '<div class="tl-ts">'+escapeHtml(s.ts)+'</div></div>'+
  '</div>';
}

/* ---------- ORDERS LIST ---------- */
function pageOrders(){
  const q=(state.orderQuery||'').toLowerCase();
  const filter=state.orderFilter;
  let list=DB.orders.slice();
  if(filter!=='all') list=list.filter(o=>o.status===filter);
  if(q) list=list.filter(o=>
    o.title.toLowerCase().includes(q)||
    carName(o.vehicleId).toLowerCase().includes(q)||
    o.id.toLowerCase().includes(q)
  );

  const filters=[['all','Все'],['in_progress','В работе'],['ready','К выдаче'],['done','Готово']];

  let html='<div class="large-title">Заказы</div>'+
    '<div class="search-wrap"><div class="search-field">'+
      '<svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="7"/><path d="m20 20-4.5-4.5"/></svg>'+
      '<input id="search-input" placeholder="Поиск" value="'+escapeHtml(state.orderQuery)+'">'+
    '</div></div>'+
    '<div class="filter-seg">'+
      filters.map(([id,label])=>'<button class="'+(filter===id?'active':'')+'" data-act="filter" data-id="'+id+'">'+label+'</button>').join('')+
    '</div>';

  if(!list.length){
    return html+'<div class="empty">'+
      '<svg viewBox="0 0 24 24"><path d="M8 6h13M8 12h13M8 18h13M3 6h.01M3 12h.01M3 18h.01"/></svg>'+
      '<div class="empty-title">Ничего не найдено</div>'+
      '<div>Попробуйте изменить фильтр</div>'+
      '<button class="ios-btn ios-btn-primary" style="margin-top:20px;max-width:240px" data-act="nav" data-path="/booking">Записаться</button>'+
    '</div>';
  }

  html+='<div class="group"><div class="group-body">';
  list.forEach(o=>{
    const st=STATUS[o.status];
    const p=progressOf(o);
    html+='<div class="group-row" data-act="nav" data-path="/orders/'+o.id+'">'+
      '<div class="group-row-main">'+
        '<div class="group-row-title">'+escapeHtml(o.title)+'</div>'+
        '<div class="group-row-sub">'+escapeHtml(carName(o.vehicleId))+' · '+formatDate(o.created)+'</div>'+
        (o.status==='in_progress'?'<div class="progress" style="margin-top:8px"><span style="width:'+p+'%"></span></div>':'')+
      '</div>'+
      '<div style="display:flex;flex-direction:column;align-items:flex-end;gap:4px;flex:none">'+
        '<span class="pill '+st.cls+'">'+st.label+'</span>'+
        '<span style="font-size:13px;color:var(--txt-2);font-weight:600">'+money(total(o.estimate))+'</span>'+
      '</div>'+
      chev()+
    '</div>';
  });
  html+='</div></div>';
  return html;
}

/* ---------- ORDER DETAIL ---------- */
function pageOrderDetail(id){
  const o=DB.orders.find(x=>x.id===id);
  if(!o) return '<div class="empty">Заказ не найден</div>';
  const st=STATUS[o.status];
  const p=progressOf(o);
  const v=DB.vehicles.find(x=>x.id===o.vehicleId);
  const orderDocs=DB.documents.filter(d=>d.orderId===o.id);

  let html='<div style="padding:0 20px 20px">'+
    '<div style="display:flex;justify-content:space-between;align-items:flex-start;gap:12px;margin-bottom:8px">'+
      '<div style="flex:1;min-width:0">'+
        '<div style="font-size:22px;font-weight:700;letter-spacing:-.02em;line-height:1.2">'+escapeHtml(o.title)+'</div>'+
        '<div style="font-size:13px;color:var(--txt-2);margin-top:6px">'+escapeHtml(carName(o.vehicleId))+' · '+formatDate(o.created)+'</div>'+
      '</div>'+
      '<span class="pill '+st.cls+'">'+st.label+'</span>'+
    '</div>'+
  '</div>';

  // Прогресс
  html+='<div class="card">'+
    '<div class="card-title-sm">Прогресс</div>'+
    '<div class="progress" style="margin-top:4px"><span style="width:'+p+'%"></span></div>'+
    '<div class="progress-meta"><span>'+p+'% выполнено</span><span>'+o.stages.filter(s=>s.state==='done').length+' / '+o.stages.length+'</span></div>'+
    '<div class="timeline">'+o.stages.map(tlRow).join('')+'</div>'+
  '</div>';

  // Смета
  html+='<div class="card">'+
    '<div class="card-title-sm">Смета</div>'+
    o.estimate.items.map(i=>'<div class="est-line"><span class="lbl">'+escapeHtml(i.label)+'</span><span class="price">'+money(i.price)+'</span></div>').join('')+
    '<div class="est-total"><span>Итого</span><span>'+money(total(o.estimate))+'</span></div>'+
    (o.estimate.status==='pending'?
      '<div class="est-actions">'+
        '<button class="ios-btn ios-btn-primary" data-act="approve" data-id="'+o.id+'">Принять</button>'+
        '<button class="ios-btn ios-btn-danger" data-act="reject" data-id="'+o.id+'">Отклонить</button>'+
      '</div>' :
      '<div style="margin-top:14px;font-size:14px;color:'+(o.estimate.status==='rejected'?'var(--red)':'var(--green)')+';display:flex;align-items:center;gap:6px">'+
        (o.estimate.status==='rejected'?'✕ Смета отклонена':'✓ Смета согласована')+
      '</div>')+
  '</div>';

  // Авто
  if(v){
    html+='<div class="card">'+
      '<div class="card-title-sm">Автомобиль</div>'+
      '<div class="veh">'+
        '<div class="veh-photo" style="background:'+v.grad+'"></div>'+
        '<div style="min-width:0;flex:1">'+
          '<div class="card-h">'+escapeHtml(v.make+' '+v.model)+'</div>'+
          '<div class="card-sub">'+escapeHtml(v.plate)+' · '+v.year+'</div>'+
        '</div>'+
      '</div>'+
    '</div>';
  }

  // Документы
  html+='<div class="group">'+
    '<div class="group-title">Документы</div>'+
    '<div class="group-body">'+
      (orderDocs.length?
        orderDocs.map(d=>'<div class="group-row" data-act="download-doc" data-id="'+d.id+'">'+
          '<div class="group-row-main"><div class="group-row-title" style="font-size:15px">'+escapeHtml(d.title)+'</div>'+
          '<div class="group-row-sub">'+escapeHtml(d.type)+' · '+d.size+'</div></div>'+
          '<svg viewBox="0 0 24 24" style="width:20px;height:20px;color:var(--blue);fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><path d="m7 10 5 5 5-5M12 15V3"/></svg>'+
        '</div>').join(''):
        '<div class="empty" style="padding:24px">Нет документов</div>')+
    '</div>'+
  '</div>';

  // Фото
  html+='<div style="padding:0 20px 12px"><div class="card-title-sm" style="margin:0">Фотоотчёт ('+o.photos.length+')</div></div>';
  if(o.photos.length){
    html+='<div class="photo-grid">'+o.photos.map(photoTile).join('')+'</div>';
  } else {
    html+='<div class="empty" style="padding:30px">Фото появятся после начала работ</div>';
  }

  return html;
}

function photoTile(p){
  return '<div class="photo" style="background:'+p.grad+'" data-act="open-photo" data-id="'+p.id+'">'+
    '<span class="tag">'+escapeHtml(p.stage)+'</span>'+
    '<span class="ts">'+escapeHtml(p.ts)+'</span>'+
  '</div>';
}

/* ---------- ESTIMATES ---------- */
function pageEstimates(){
  const pending=DB.orders.filter(o=>o.estimate.status==='pending');
  const approved=DB.orders.filter(o=>o.estimate.status==='approved');

  let html='<div class="large-title">Сметы</div>';

  if(!pending.length&&!approved.length){
    return html+'<div class="empty">'+
      '<svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M14 2v6h6"/></svg>'+
      '<div class="empty-title">Смет пока нет</div>'+
    '</div>';
  }

  if(pending.length){
    html+='<div style="padding:0 20px 8px"><div class="group-title" style="padding:0;margin:0;color:var(--orange)">Требуют согласования</div></div>';
    pending.forEach(o=>{
      html+='<div class="card hl">'+
        '<div class="card-head"><div>'+
          '<div class="card-h">'+escapeHtml(carName(o.vehicleId))+'</div>'+
          '<div class="card-sub">'+escapeHtml(o.title)+'</div>'+
        '</div><span class="pill orange">Смета</span></div>'+
        o.estimate.items.map(i=>'<div class="est-line"><span class="lbl">'+escapeHtml(i.label)+'</span><span class="price">'+money(i.price)+'</span></div>').join('')+
        '<div class="est-total"><span>Итого</span><span>'+money(total(o.estimate))+'</span></div>'+
        '<div class="est-actions">'+
          '<button class="ios-btn ios-btn-primary" data-act="approve" data-id="'+o.id+'">Принять</button>'+
          '<button class="ios-btn ios-btn-danger" data-act="reject" data-id="'+o.id+'">Отклонить</button>'+
        '</div>'+
      '</div>';
    });
  }

  if(approved.length){
    html+='<div class="group">'+
      '<div class="group-title">Согласованные</div>'+
      '<div class="group-body">'+
        approved.map(o=>'<div class="group-row" data-act="nav" data-path="/orders/'+o.id+'">'+
          '<div class="group-row-main"><div class="group-row-title" style="font-size:15px">'+escapeHtml(carName(o.vehicleId))+'</div>'+
          '<div class="group-row-sub">'+escapeHtml(o.title)+'</div></div>'+
          '<span style="font-weight:600;font-size:14px">'+money(total(o.estimate))+'</span>'+
          chev()+
        '</div>').join('')+
      '</div>'+
    '</div>';
  }
  return html;
}

/* ---------- PHOTOS ---------- */
function pagePhotos(){
  const withPhotos=DB.orders.filter(o=>o.photos.length);
  let html='<div class="large-title">Фотоотчёты</div>';

  if(!withPhotos.length){
    return html+'<div class="empty">'+
      '<svg viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="3"/><circle cx="8.5" cy="8.5" r="1.6"/><path d="m3 17 5-5 4 4 4-4 5 5"/></svg>'+
      '<div class="empty-title">Фотоотчётов пока нет</div>'+
    '</div>';
  }

  withPhotos.forEach(o=>{
    html+='<div style="padding:0 20px 8px;display:flex;justify-content:space-between;align-items:flex-end;gap:8px">'+
      '<div style="min-width:0;flex:1">'+
        '<div style="font-size:16px;font-weight:600">'+escapeHtml(carName(o.vehicleId))+'</div>'+
        '<div style="font-size:13px;color:var(--txt-2);margin-top:2px">'+escapeHtml(o.title)+' · '+o.photos.length+' фото</div>'+
      '</div>'+
      '<button class="ios-btn ios-btn-sm ios-btn-secondary" data-act="copy-report" data-id="'+o.id+'">Ссылка</button>'+
    '</div>';
    html+='<div class="photo-grid">'+o.photos.map(photoTile).join('')+'</div>';
  });

  return html;
}

/* ---------- LIGHTBOX ---------- */
function renderLightbox(){
  const {orderId,photoId}=state.lightbox;
  const o=DB.orders.find(x=>x.id===orderId);
  if(!o) return '';
  const idx=o.photos.findIndex(p=>p.id===photoId);
  const p=o.photos[idx];
  if(!p) return '';
  return '<div class="lb">'+
    '<div class="lb-top">'+
      '<button class="lb-btn" data-act="close-photo" aria-label="Закрыть"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round"><path d="M18 6 6 18M6 6l12 12"/></svg></button>'+
      '<span style="font-size:13px;color:rgba(255,255,255,.85)">'+(idx+1)+' / '+o.photos.length+'</span>'+
      '<div style="width:44px"></div>'+
    '</div>'+
    (idx>0?'<button class="lb-nav prev" data-act="photo-prev"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="m15 18-6-6 6-6"/></svg></button>':'')+
    (idx<o.photos.length-1?'<button class="lb-nav next" data-act="photo-next"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="m9 18 6-6-6-6"/></svg></button>':'')+
    '<div class="lb-stage" style="background:'+p.grad+';position:absolute;inset:0;margin:70px 0 90px"></div>'+
    '<div class="lb-meta">'+escapeHtml(p.stage)+' · '+escapeHtml(p.ts)+'</div>'+
  '</div>';
}

/* ---------- DOCUMENTS ---------- */
function pageDocuments(){
  let html='<div class="large-title">Документы</div>';
  html+='<div class="group">'+
    '<div class="group-body">'+
      DB.documents.map(d=>'<div class="group-row" data-act="download-doc" data-id="'+d.id+'">'+
        '<div class="group-row-main"><div class="group-row-title" style="font-size:15px">'+escapeHtml(d.title)+'</div>'+
        '<div class="group-row-sub">'+escapeHtml(d.type)+' · '+escapeHtml(d.date)+' · '+d.size+'</div></div>'+
        '<svg viewBox="0 0 24 24" style="width:20px;height:20px;color:var(--blue);fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><path d="m7 10 5 5 5-5M12 15V3"/></svg>'+
      '</div>').join('')+
    '</div>'+
  '</div>';
  return html;
}

/* ---------- PAYMENTS ---------- */
function pagePayments(){
  const paid=DB.payments.filter(p=>p.status==='paid').reduce((s,p)=>s+p.amount,0);
  let html='<div class="large-title">Платежи</div>'+
    '<div class="large-sub">Всего оплачено '+money(paid)+'</div>';

  html+='<div class="group">'+
    '<div class="group-body">'+
      DB.payments.map(p=>'<div class="group-row" data-act="download-receipt" data-id="'+p.id+'">'+
        '<div class="group-row-main">'+
          '<div class="group-row-title" style="font-size:15px">'+money(p.amount)+'</div>'+
          '<div class="group-row-sub">'+escapeHtml(p.kind)+' · '+escapeHtml(p.method)+' · '+escapeHtml(p.date)+'</div>'+
        '</div>'+
        '<span style="font-size:13px;color:var(--blue);font-weight:500">Чек</span>'+
      '</div>').join('')+
    '</div>'+
  '</div>';
  return html;
}

/* ---------- MESSAGES (CHAT) ---------- */
function pageMessages(){
  const o=activeOrders()[0];
  const manager=o?.manager||'Дмитрий Ковалёв';
  return '<div class="chat">'+
    '<div class="chat-body" id="chat-body">'+
      DB.messages.map(m=>'<div class="msg '+(m.from==='me'?'me':'them')+'">'+
        escapeHtml(m.text)+'<span class="ts">'+escapeHtml(m.ts)+'</span></div>').join('')+
    '</div>'+
    '<div class="chat-input">'+
      '<input id="chat-in" placeholder="Сообщение..." autocomplete="off">'+
      '<button class="chat-send" data-act="send-msg" aria-label="Отправить">'+
        '<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="m22 2-7 20-4-9-9-4z"/><path d="M22 2 11 13"/></svg>'+
      '</button>'+
    '</div>'+
  '</div>';
}

/* ---------- BOOKING ---------- */
function pageBooking(){
  const today=new Date();
  today.setHours(0,0,0,0);
  const days=[];
  for(let i=0;i<28;i++){
    const d=new Date(today); d.setDate(today.getDate()+i);
    const dow=d.getDay();
    days.push({
      iso:d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0'),
      day:d.getDate(), dow,
      disabled:dow===0||i===0
    });
  }
  const selDay=state.booking.day;
  const slotsByDay={};
  days.forEach(d=>{
    if(d.disabled) return;
    slotsByDay[d.iso]=['10:00','11:30','13:00','14:30','16:00','17:30']
      .map((t,i)=>({time:t,taken:(i+d.day)%4===0}));
  });

  const ready=state.booking.service&&state.booking.vehicle&&selDay&&state.booking.slot;

  let html='<div class="large-title">Запись</div>';

  html+='<div class="group">'+
    '<div class="group-title">Услуга</div>'+
    '<div class="group-body">'+
      ['Комплексный детейлинг','Полировка и защита','Химчистка салона','Керамика 9H'].map(s=>
        '<div class="group-row" data-act="select-service" data-id="'+escapeHtml(s)+'">'+
          '<div class="group-row-main"><div class="group-row-title" style="font-size:15px">'+escapeHtml(s)+'</div></div>'+
          (state.booking.service===s?'<span style="color:var(--gold);font-weight:600">✓</span>':'')+
        '</div>'
      ).join('')+
    '</div>'+
  '</div>';

  html+='<div class="group">'+
    '<div class="group-title">Автомобиль</div>'+
    '<div class="group-body">'+
      DB.vehicles.map(v=>
        '<div class="group-row" data-act="select-vehicle" data-id="'+v.id+'">'+
          '<div class="group-row-main"><div class="group-row-title" style="font-size:15px">'+escapeHtml(v.make+' '+v.model)+'</div>'+
          '<div class="group-row-sub">'+escapeHtml(v.plate)+'</div></div>'+
          (state.booking.vehicle===v.id?'<span style="color:var(--gold);font-weight:600">✓</span>':'')+
        '</div>'
      ).join('')+
    '</div>'+
  '</div>';

  html+='<div class="group">'+
    '<div class="group-title">Дата</div>'+
    '<div class="group-body" style="padding:12px">'+
      '<div class="calendar">'+
        ['пн','вт','ср','чт','пт','сб','вс'].map(d=>'<div class="cal-dow">'+d+'</div>').join('')+
        (()=>{
          const first=days[0];
          const dow=new Date(first.iso+'T00:00:00').getDay();
          const offset=dow===0?6:dow-1;
          let cells='';
          for(let i=0;i<offset;i++) cells+='<div class="cal-day empty"></div>';
          days.forEach(d=>{
            const isSel=selDay===d.iso;
            const free=d.disabled?0:slotsByDay[d.iso].filter(s=>!s.taken).length;
            cells+='<div class="cal-day'+(d.disabled?' disabled':'')+(isSel?' selected':'')+'"'+
              (!d.disabled?' data-act="select-day" data-id="'+d.iso+'"':'')+'>'+
              d.day+
              (!d.disabled&&free?'<span class="cnt">'+free+'</span>':'')+
            '</div>';
          });
          return cells;
        })()+
      '</div>'+
    '</div>'+
  '</div>';

  if(selDay){
    html+='<div class="group">'+
      '<div class="group-title">Время</div>'+
      '<div class="group-body" style="padding:12px">'+
        '<div class="slots">'+
          slotsByDay[selDay].map(s=>'<div class="slot'+(s.taken?' taken':'')+(state.booking.slot===s.time?' selected':'')+'"'+
            (!s.taken?' data-act="select-slot" data-id="'+s.time+'"':'')+'>'+s.time+'</div>').join('')+
        '</div>'+
      '</div>'+
    '</div>';
  }

  if(ready){
    html+='<div style="padding:0 16px 20px">'+
      '<button class="ios-btn ios-btn-primary" data-act="confirm-booking">Подтвердить запись</button>'+
      '<div style="text-align:center;font-size:12px;color:var(--txt-2);margin-top:10px">'+
        escapeHtml(state.booking.service)+' · '+escapeHtml(carName(state.booking.vehicle))+' · '+formatDate(selDay)+' в '+state.booking.slot+
      '</div>'+
    '</div>';
  }

  return html;
}

/* ---------- PROFILE ---------- */
function pageProfile(){
  let html='<div class="large-title">Профиль</div>';

  // Юзер
  html+='<div style="padding:0 20px 20px;display:flex;align-items:center;gap:16px">'+
    '<div style="width:64px;height:64px;border-radius:50%;background:linear-gradient(135deg,#e0c890,#8a6d3b);display:grid;place-items:center;color:#1a1a1a;font-weight:700;font-size:20px">'+initials(DB.user.name)+'</div>'+
    '<div><div style="font-size:19px;font-weight:600">'+escapeHtml(DB.user.name)+'</div>'+
    '<div style="font-size:13px;color:var(--gold);margin-top:2px">'+escapeHtml(DB.user.tier)+' · с '+DB.user.since+'</div></div>'+
  '</div>';

  // Контакты
  html+='<div class="group">'+
    '<div class="group-title">Контакты</div>'+
    '<div class="group-body">'+
      '<div class="group-row">'+
        '<div class="group-row-main"><div class="group-row-title" style="font-size:15px">'+escapeHtml(DB.user.phone)+'</div>'+
        '<div class="group-row-sub">Телефон · подтверждён</div></div>'+
        '<span style="color:var(--green)">✓</span>'+
      '</div>'+
      '<div class="group-row">'+
        '<div class="group-row-main"><div class="group-row-title" style="font-size:15px">'+escapeHtml(DB.user.email)+'</div>'+
        '<div class="group-row-sub">Email</div></div>'+
      '</div>'+
      '<div class="group-row">'+
        '<div class="group-row-main"><div class="group-row-title" style="font-size:15px">Бонусный баланс</div></div>'+
        '<span style="color:var(--gold);font-weight:700">'+DB.user.bonuses+' б.</span>'+
      '</div>'+
    '</div>'+
  '</div>';

  // Уведомления
  html+='<div class="group">'+
    '<div class="group-title">Уведомления</div>'+
    '<div class="group-body">'+
      [['email','Email'],['sms','SMS'],['push','Push']].map(([k,label])=>
        '<div class="group-row">'+
          '<div class="group-row-main"><div class="group-row-title" style="font-size:15px">'+label+'</div></div>'+
          '<div class="switch'+(DB.user.notify[k]?' on':'')+'" data-act="toggle-notify" data-id="'+k+'"><input type="checkbox" '+(DB.user.notify[k]?'checked':'')+'></div>'+
        '</div>'
      ).join('')+
    '</div>'+
  '</div>';

  // Сессии
  html+='<div class="group">'+
    '<div class="group-title">Устройства</div>'+
    '<div class="group-body">'+
      DB.sessions.map(s=>'<div class="group-row">'+
        '<div class="group-row-main">'+
          '<div class="group-row-title" style="font-size:15px">'+escapeHtml(s.device)+(s.current?' · это устройство':'')+'</div>'+
          '<div class="group-row-sub">'+escapeHtml(s.place)+' · '+escapeHtml(s.last)+'</div>'+
        '</div>'+
        (s.current?'<span style="color:var(--txt-2);font-size:13px">активно</span>':
          '<button class="ios-btn ios-btn-sm ios-btn-danger" data-act="revoke-session" data-id="'+s.id+'">Выйти</button>')+
      '</div>').join('')+
      (DB.sessions.some(s=>!s.current)?
        '<div class="group-row" data-act="revoke-all"><div class="group-row-main"><div class="group-row-title" style="font-size:15px;color:var(--red)">Завершить все другие сессии</div></div></div>':'')+
    '</div>'+
  '</div>';

  // Доступы к авто
  html+='<div class="group">'+
    '<div class="group-title">Доступ к авто</div>'+
    DB.vehicles.map(v=>
      '<div class="group-body" style="margin-bottom:8px">'+
        '<div class="group-row" style="background:var(--bg-2)">'+
          '<div class="group-row-main"><div class="group-row-title" style="font-size:14px">'+escapeHtml(v.make+' '+v.model)+'</div>'+
          '<div class="group-row-sub">'+escapeHtml(v.plate)+'</div></div>'+
        '</div>'+
        v.access.map(a=>'<div class="group-row">'+
          '<div style="width:32px;height:32px;border-radius:50%;background:linear-gradient(135deg,#e0c890,#8a6d3b);display:grid;place-items:center;color:#1a1a1a;font-weight:700;font-size:11px;flex:none">'+initials(a.name)+'</div>'+
          '<div class="group-row-main"><div class="group-row-title" style="font-size:14px">'+escapeHtml(a.name)+'</div>'+
          '<div class="group-row-sub">'+escapeHtml(a.roleLabel)+'</div></div>'+
          (a.me?'<span style="color:var(--gold);font-size:13px">вы</span>':
            '<button class="ios-btn ios-btn-sm ios-btn-danger" data-act="revoke-access" data-id="'+v.id+'" data-aid="'+a.id+'">Отозвать</button>')+
        '</div>').join('')+
        '<div class="group-row" data-act="invite-access" data-id="'+v.id+'">'+
          '<div class="group-row-main"><div class="group-row-title" style="font-size:14px;color:var(--blue)">+ Пригласить водителя</div></div>'+
        '</div>'+
      '</div>'
    ).join('')+
  '</div>';

  // Опасная зона
  html+='<div class="group">'+
    '<div class="group-title">Опасная зона</div>'+
    '<div class="group-body">'+
      '<div class="group-row" data-act="request-delete"><div class="group-row-main"><div class="group-row-title" style="font-size:15px;color:var(--red)">Удалить аккаунт</div></div></div>'+
      '<div class="group-row" data-act="reset-demo"><div class="group-row-main"><div class="group-row-title" style="font-size:15px">Сбросить демо-данные</div></div></div>'+
      '<div class="group-row" data-act="logout"><div class="group-row-main"><div class="group-row-title" style="font-size:15px;color:var(--blue)">Выйти из кабинета</div></div></div>'+
    '</div>'+
  '</div>';

  return html;
}

/* ---------- VEHICLES ---------- */
function pageVehicles(){
  let html='<div class="large-title">Мои авто</div>';
  DB.vehicles.forEach(v=>{
    const hist=DB.orders.filter(o=>o.vehicleId===v.id);
    const wu=new Date(v.warrantyUntil);
    const wOk=wu>new Date();
    html+='<div class="card">'+
      '<div class="veh" style="margin-bottom:12px">'+
        '<div class="veh-photo" style="background:'+v.grad+';width:100px;height:70px"></div>'+
        '<div style="min-width:0;flex:1">'+
          '<div class="card-h">'+escapeHtml(v.make+' '+v.model)+'</div>'+
          '<div class="card-sub">'+v.year+' · '+escapeHtml(v.plate)+'</div>'+
        '</div>'+
      '</div>'+
      '<div class="chips">'+
        '<span class="chip">'+v.mileage.toLocaleString('ru-RU')+' км</span>'+
        '<span class="chip">История: '+hist.length+'</span>'+
        '<span class="chip'+(wOk?' gold':'')+'">'+(wOk?'Гарантия до '+formatDate(v.warrantyUntil):'Гарантия истекла')+'</span>'+
      '</div>'+
      '<div style="display:flex;gap:8px;margin-top:14px">'+
        '<button class="ios-btn ios-btn-secondary" style="flex:1;height:40px;font-size:15px" data-act="invite-access" data-id="'+v.id+'">Пригласить</button>'+
        '<button class="ios-btn ios-btn-secondary" style="flex:1;height:40px;font-size:15px" data-act="nav" data-path="/booking">Записаться</button>'+
      '</div>'+
    '</div>';
  });
  return html;
}

/* ================================================================
   ACTIONS
   ================================================================ */
function sendChatMessage(){
  const inp=$('#chat-in');
  const text=inp?.value.trim();
  if(!text) return;
  DB.messages.push({id:'m'+Date.now(),from:'me',text,ts:nowTs()});
  save();
  inp.value='';
  const body=$('#chat-body');
  if(body){
    const div=document.createElement('div');
    div.className='msg me';
    div.innerHTML=escapeHtml(text)+'<span class="ts">'+nowTs()+'</span>';
    body.appendChild(div);
    body.scrollTop=body.scrollHeight;
  }
}

const ACTIONS={
  'nav':(el)=>{ navigate(el.dataset.path); },
  'back':()=>{
    history.length>1?history.back():navigate('/dashboard');
  },
  'tab':(el)=>{
    const id=el.dataset.id;
    const {parts}=parseRoute(state.route);
    const current=parts[0];
    if(current===id){
      // уже на этом табе — скролл вверх
      const s=$('#screen'); if(s) s.scrollTo({top:0,behavior:'smooth'});
      return;
    }
    navigate('/'+id);
  },

  'open-notifs':()=>{
    openSheet({
      title:'Уведомления',
      body:'<div class="group" style="margin:0">'+
        (DB.notifications.length?
          DB.notifications.map(n=>'<div class="group-row" data-act="read-notif" data-id="'+n.id+'">'+
            '<div style="width:8px;height:8px;border-radius:50%;background:'+(n.read?'transparent':'var(--gold)')+';flex:none;margin-top:6px"></div>'+
            '<div class="group-row-main">'+
              '<div class="group-row-title" style="font-size:15px;white-space:normal">'+escapeHtml(n.title)+'</div>'+
              '<div class="group-row-sub" style="white-space:normal">'+escapeHtml(n.text)+'</div>'+
              '<div style="font-size:11px;color:var(--txt-3);margin-top:4px">'+escapeHtml(n.ts)+'</div>'+
            '</div>'+
          '</div>').join(''):
          '<div class="empty" style="padding:40px">Нет уведомлений</div>')+
      '</div>'
    });
  },
  'read-notif':(el)=>{
    const n=DB.notifications.find(x=>x.id===el.dataset.id);
    if(n&&!n.read){ n.read=true; save(); closeOverlay(); render(); }
  },
  'sheet-close':()=>closeOverlay(),
  'alert-close':()=>closeOverlay(),
  'alert-confirm':()=>{
    if(window._alertCallback){ const cb=window._alertCallback; window._alertCallback=null; closeOverlay(); cb(); }
    else closeOverlay();
  },

  'logout':()=>{
    openAlert({
      title:'Выйти из кабинета?',
      text:'Вы сможете войти снова по коду из SMS.',
      confirmText:'Выйти',danger:true,
      onConfirm:()=>{ closeOverlay(); DB.auth=false; save(); loginStep='phone'; render(); }
    });
  },
  'send-otp':()=>{
    const v=$('#phone-input')?.value.trim();
    if(!v||v.replace(/\D/g,'').length<5){ toast('Введите номер','err'); return; }
    loginPhone=v; loginStep='otp'; render();
    setTimeout(()=>$('#otp-input')?.focus(),80);
  },
  'back-phone':()=>{ loginStep='phone'; render(); },
  'verify-otp':()=>{
    const code=$('#otp-input')?.value.trim();
    if(code!=='1234'){ toast('Неверный код (1234)','err'); return; }
    DB.auth=true; DB.user.phone=loginPhone; save();
    if(location.hash!=='#/dashboard') location.hash='#/dashboard';
    render();
    toast('Добро пожаловать, '+DB.user.name.split(' ')[0],'ok');
  },

  'approve':(el)=>{
    const o=DB.orders.find(x=>x.id===el.dataset.id); if(!o) return;
    openAlert({
      title:'Принять смету?',
      text:'Итого '+money(total(o.estimate))+'. После подтверждения начнутся работы.',
      confirmText:'Принять',
      onConfirm:()=>{ o.estimate.status='approved'; save(); render(); toast('Смета согласована · '+money(total(o.estimate)),'ok'); }
    });
  },
  'reject':(el)=>{
    const o=DB.orders.find(x=>x.id===el.dataset.id); if(!o) return;
    openAlert({
      title:'Отклонить смету?',
      text:'Менеджер свяжется с вами.',
      confirmText:'Отклонить',danger:true,
      onConfirm:()=>{ o.estimate.status='rejected'; save(); render(); toast('Смета отклонена','err'); }
    });
  },

  'open-photo':(el)=>{
    const photoId=el.dataset.id;
    const order=DB.orders.find(o=>o.photos.some(p=>p.id===photoId));
    if(!order) return;
    state.lightbox={orderId:order.id,photoId};
    haptic(10);
    // показать лайтбокс как оверлей, не перерисовывая весь экран
    const root=$('#overlay-root');
    const lb=document.createElement('div');
    lb.id='lb-overlay';
    lb.innerHTML=renderLightbox();
    root.appendChild(lb);
  },
  'close-photo':()=>{ state.lightbox=null; $('#lb-overlay')?.remove(); },
  'photo-prev':()=>{
    if(!state.lightbox) return;
    const {orderId,photoId}=state.lightbox;
    const o=DB.orders.find(x=>x.id===orderId);
    const idx=o.photos.findIndex(p=>p.id===photoId);
    if(idx>0){ state.lightbox.photoId=o.photos[idx-1].id; $('#lb-overlay').innerHTML=renderLightbox(); }
  },
  'photo-next':()=>{
    if(!state.lightbox) return;
    const {orderId,photoId}=state.lightbox;
    const o=DB.orders.find(x=>x.id===orderId);
    const idx=o.photos.findIndex(p=>p.id===photoId);
    if(idx<o.photos.length-1){ state.lightbox.photoId=o.photos[idx+1].id; $('#lb-overlay').innerHTML=renderLightbox(); }
  },

  'copy-report':(el)=>{
    const id=el.dataset.id;
    const url=location.origin+location.pathname+'#/report/'+id;
    if(navigator.clipboard){
      navigator.clipboard.writeText(url).then(
        ()=>toast('Ссылка скопирована','ok'),
        ()=>toast(url)
      );
    } else toast(url);
  },

  'filter':(el)=>{ state.orderFilter=el.dataset.id; render(); },

  'download-doc':(el)=>{
    const d=DB.documents.find(x=>x.id===el.dataset.id); if(!d) return;
    downloadText(d.title+'.txt','ATELIER · '+d.title+'\nТип: '+d.type+'\nДата: '+d.date+'\nЗаказ: №'+d.orderId.toUpperCase());
    toast('Скачано','ok');
  },
  'download-receipt':(el)=>{
    const p=DB.payments.find(x=>x.id===el.dataset.id); if(!p) return;
    downloadText('receipt-'+p.id+'.txt','ATELIER · Чек\nЗаказ: №'+p.orderId.toUpperCase()+'\nДата: '+p.date+'\nТип: '+p.kind+'\nСумма: '+money(p.amount));
    toast('Скачано','ok');
  },

  'schedule-pickup':(el)=>{
    const o=DB.orders.find(x=>x.id===el.dataset.id); if(!o) return;
    openAlert({
      title:'Согласовать выдачу',
      text:carName(o.vehicleId)+' готов. Записаться на удобное время?',
      confirmText:'Записаться',
      onConfirm:()=>{ state.booking.vehicle=o.vehicleId; state.booking.service='Химчистка салона'; closeOverlay(); navigate('/booking'); }
    });
  },

  'invite-access':(el)=>{
    const v=DB.vehicles.find(x=>x.id===el.dataset.id); if(!v) return;
    openAlert({
      title:'Пригласить водителя',
      text:'Приглашение на '+v.make+' '+v.model+' будет отправлено. Водитель получит доступ без права оплаты.',
      confirmText:'Отправить',
      onConfirm:()=>{ closeOverlay(); toast('Приглашение отправлено','ok'); }
    });
  },
  'revoke-access':(el)=>{
    const v=DB.vehicles.find(x=>x.id===el.dataset.id); if(!v) return;
    const a=v.access.find(x=>x.id===el.dataset.aid); if(!a) return;
    openAlert({
      title:'Отозвать доступ?',
      text:a.name+' потеряет доступ к '+v.make+' '+v.model+'.',
      confirmText:'Отозвать',danger:true,
      onConfirm:()=>{ closeOverlay(); v.access=v.access.filter(x=>x.id!==a.id); save(); render(); toast('Доступ отозван','ok'); }
    });
  },
  'revoke-session':(el)=>{
    const s=DB.sessions.find(x=>x.id===el.dataset.id); if(!s) return;
    openAlert({
      title:'Завершить сессию?',
      text:s.device+' · '+s.place,
      confirmText:'Завершить',danger:true,
      onConfirm:()=>{ closeOverlay(); DB.sessions=DB.sessions.filter(x=>x.id!==s.id); save(); render(); toast('Сессия завершена','ok'); }
    });
  },
  'revoke-all':()=>{
    openAlert({
      title:'Завершить все сессии?',
      text:'Все устройства кроме текущего будут разлогинены.',
      confirmText:'Завершить',danger:true,
      onConfirm:()=>{ closeOverlay(); DB.sessions=DB.sessions.filter(s=>s.current); save(); render(); toast('Готово','ok'); }
    });
  },
  'request-delete':()=>{
    openAlert({
      title:'Удалить аккаунт?',
      text:'Заявка обрабатывается 30 дней. Документы сохраняются по закону.',
      confirmText:'Отправить',danger:true,
      onConfirm:()=>{ closeOverlay(); toast('Заявка отправлена','ok'); }
    });
  },
  'reset-demo':()=>{
    openAlert({
      title:'Сбросить демо?',
      text:'Все изменения будут потеряны.',
      confirmText:'Сбросить',danger:true,
      onConfirm:resetDemo
    });
  },
  'toggle-notify':(el)=>{
    const key=el.dataset.id;
    DB.user.notify[key]=!DB.user.notify[key];
    save();
    el.classList.toggle('on',DB.user.notify[key]);
    haptic(6);
  },

  'select-service':(el)=>{ state.booking.service=el.dataset.id; render(); },
  'select-vehicle':(el)=>{ state.booking.vehicle=el.dataset.id; render(); },
  'select-day':(el)=>{ state.booking.day=el.dataset.id; state.booking.slot=null; render(); },
  'select-slot':(el)=>{ state.booking.slot=el.dataset.id; render(); },
  'confirm-booking':()=>{
    const {service,vehicle,day,slot}=state.booking;
    if(!service||!vehicle||!day||!slot) return;
    const newId='o'+(DB.orders.length+1);
    DB.orders.unshift({
      id:newId, vehicleId:vehicle, title:service+' (запись)',
      created:new Date().toISOString().slice(0,10),
      status:'in_progress', manager:'Дмитрий Ковалёв',
      stages:[
        {name:'Приёмка',state:'active',ts:'ожидается · '+formatDate(day)+' '+slot},
        {name:'Работы',state:'pending',ts:'—'},
        {name:'Выдача',state:'pending',ts:'—'}
      ],
      estimate:{status:'pending',items:[
        {label:service,price:25000},
        {label:'Материалы',price:5000}
      ]},
      photos:[]
    });
    DB.notifications.unshift({
      id:'n'+Date.now(),title:'Запись подтверждена',
      text:service+' · '+formatDate(day)+' в '+slot,
      ts:'только что',read:false
    });
    state.booking={day:null,slot:null,vehicle:null,service:null};
    save();
    haptic(20);
    toast('Запись на '+formatDate(day)+' в '+slot,'ok');
    navigate('/orders/'+newId);
  },

  'send-msg':()=>sendChatMessage()
};

/* ================================================================
   EVENT DELEGATION
   ================================================================ */
document.addEventListener('click',(e)=>{
  const el=e.target.closest('[data-act]');
  const act=el?.dataset.act;
  if(act&&ACTIONS[act]){
    if(!['toggle-notify','read-notif','sheet-close','alert-close','alert-confirm','open-notifs'].includes(act)){
      haptic(6);
    }
    ACTIONS[act](el,e);
  } else if(e.target.id==='lb-overlay'||e.target.closest('.lb')&&!e.target.closest('.lb-stage')&&!e.target.closest('.lb-btn')){
    ACTIONS['close-photo']();
  }
});

document.addEventListener('input',(e)=>{
  const t=e.target;
  if(t.id==='search-input'){
    state.orderQuery=t.value;
    const pos=t.selectionStart;
    render();
    const inp=$('#search-input');
    if(inp){ inp.focus(); inp.setSelectionRange(pos,pos); }
  } else if(t.id==='otp-input'){
    t.value=t.value.replace(/\D/g,'');
  }
});

document.addEventListener('keydown',(e)=>{
  const id=e.target.id;
  if(e.key==='Escape'){
    if($('#overlay-root').innerHTML){ closeOverlay(); return; }
  }
  if(e.key==='Enter'){
    if(id==='phone-input') ACTIONS['send-otp']();
    else if(id==='otp-input') ACTIONS['verify-otp']();
    else if(id==='chat-in'){ e.preventDefault(); sendChatMessage(); }
  }
});

/* ================================================================
   INIT
   ================================================================ */
if(!location.hash) location.hash='#/dashboard';
state.route=location.hash.replace('#','')||'/dashboard';
render();
</script>

<!-- ICONS (не используются визуально, но пригодятся) -->
<svg style="display:none" xmlns="http://www.w3.org/2000/svg">
  <symbol id="i-check" viewBox="0 0 24 24"><path d="M20 6 9 17l-5-5"/></symbol>
  <symbol id="i-x" viewBox="0 0 24 24"><path d="M18 6 6 18M6 6l12 12"/></symbol>
</svg>
</body>
</html>