<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0,viewport-fit=cover">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="不良判级">
<meta name="theme-color" content="#070b13">
<title>(显示-制造) 不良辅助判级系统</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600;700&family=Rajdhani:wght@500;600;700&display=swap" rel="stylesheet">
<link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='20' fill='%23070b13'/%3E%3Crect width='100' height='100' rx='20' fill='url(%23g)'/%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0' stop-color='%231d74e8'/%3E%3Cstop offset='1' stop-color='%2306c2b8'/%3E%3C/linearGradient%3E%3C/defs%3E%3Ctext x='50' y='68' text-anchor='middle' font-size='52' fill='white'%3E%E2%AC%A1%3C/text%3E%3C/svg%3E">
<style>
/* ── Design Tokens ── */
:root {
  --bg:        #070b13;
  --surface:   #0c1422;
  --surface-2: #111d30;
  --surface-3: #0a101e;
  --border:    #182a42;
  --border-2:  #1e3858;
  --border-3:  #244870;
  --text:      #dde8f5;
  --text-2:    #5d7fa0;
  --text-3:    #243650;
  --blue:      #1d74e8;
  --blue-dim:  #1554aa;
  --cyan:      #06c2b8;
  --cyan-dim:  #047a73;
  --green:     #10b98a;
  --amber:     #f0a500;
  --red:       #e8503a;
  --purple:    #8b5cf6;
  --font-mono: 'JetBrains Mono', 'Courier New', monospace;
  --font-display: 'Rajdhani', 'PingFang SC', 'Microsoft YaHei', sans-serif;
  --font-body: 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', system-ui, sans-serif;
  --radius-sm: 5px;
  --radius:    8px;
  --radius-lg: 12px;
  --shadow:    0 2px 12px rgba(0,0,0,.45);
  --shadow-lg: 0 8px 32px rgba(0,0,0,.6);
  --glow-blue: 0 0 16px rgba(29,116,232,.25);
  --glow-cyan: 0 0 16px rgba(6,194,184,.2);
  --transition: all .18s cubic-bezier(.4,0,.2,1);
}

/* ── Reset ── */
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  background:var(--bg);
  color:var(--text);
  font-family:var(--font-body);
  min-height:100vh;
  /* Subtle grid texture */
  background-image:
    linear-gradient(rgba(29,116,232,.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(29,116,232,.03) 1px, transparent 1px);
  background-size:48px 48px;
}
::-webkit-scrollbar{width:5px;height:5px}
::-webkit-scrollbar-track{background:transparent}
::-webkit-scrollbar-thumb{background:var(--border-2);border-radius:3px}
::-webkit-scrollbar-thumb:hover{background:var(--border-3)}
button{font-family:var(--font-body);cursor:pointer}
textarea,input{font-family:var(--font-body)}
a{color:var(--blue);text-decoration:none}

/* ── Utility ── */
.flex{display:flex}.flex-col{display:flex;flex-direction:column}.flex-wrap{display:flex;flex-wrap:wrap}
.gap-4{gap:4px}.gap-6{gap:6px}.gap-8{gap:8px}.gap-10{gap:10px}.gap-12{gap:12px}.gap-14{gap:14px}.gap-16{gap:16px}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:18px}

/* ── Card ── */
.card{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:var(--radius-lg);
  padding:18px 20px;
  transition:var(--transition);
}
.card-hover:hover{border-color:var(--border-2);box-shadow:var(--shadow)}

/* ── Section Title ── */
.sec-title{
  font-size:10px;
  letter-spacing:3px;
  color:var(--text-2);
  text-transform:uppercase;
  margin-bottom:12px;
  padding-bottom:8px;
  border-bottom:1px solid var(--border);
  font-family:var(--font-mono);
  display:flex;
  align-items:center;
  gap:8px;
}
.sec-title::before{
  content:'';
  display:inline-block;
  width:3px;height:12px;
  background:linear-gradient(135deg,var(--blue),var(--cyan));
  border-radius:2px;
  flex-shrink:0;
}

/* ── Buttons ── */
.btn{
  border-radius:var(--radius-sm);
  padding:6px 14px;
  font-size:12px;
  font-family:var(--font-body);
  border:1px solid var(--border-2);
  background:transparent;
  color:var(--text-2);
  transition:var(--transition);
  cursor:pointer;
  white-space:nowrap;
}
.btn:hover{border-color:var(--border-3);color:var(--text);background:rgba(255,255,255,.03)}
.btn.active{
  background:var(--blue);
  border-color:var(--blue);
  color:#fff;
  box-shadow:0 0 12px rgba(29,116,232,.3);
}
.btn-prim{
  background:linear-gradient(135deg,var(--blue),var(--cyan));
  border:none;
  color:#fff;
  border-radius:var(--radius);
  padding:12px;
  font-size:13px;
  font-weight:600;
  width:100%;
  letter-spacing:.5px;
  transition:var(--transition);
  cursor:pointer;
  font-family:var(--font-body);
  box-shadow:0 2px 16px rgba(29,116,232,.25);
  position:relative;
  overflow:hidden;
}
.btn-prim::after{
  content:'';
  position:absolute;inset:0;
  background:linear-gradient(135deg,transparent,rgba(255,255,255,.08),transparent);
  opacity:0;
  transition:opacity .2s;
}
.btn-prim:hover::after{opacity:1}
.btn-prim:hover{box-shadow:0 4px 20px rgba(29,116,232,.4);transform:translateY(-1px)}
.btn-prim:active{transform:translateY(0)}
.btn-prim:disabled{opacity:.38;cursor:not-allowed;transform:none;box-shadow:none}

/* ── Inputs ── */
.inp{
  background:var(--surface-3);
  border:1px solid var(--border);
  color:var(--text);
  border-radius:var(--radius-sm);
  padding:9px 12px;
  font-size:12px;
  width:100%;
  font-family:var(--font-body);
  transition:var(--transition);
  outline:none;
}
.inp:focus{border-color:var(--blue);box-shadow:0 0 0 3px rgba(29,116,232,.1)}
.inp::placeholder{color:var(--text-3)}

/* ── Tags ── */
.tag{
  display:inline-block;
  border-radius:var(--radius-sm);
  padding:2px 8px;
  font-size:11px;
  margin:2px;
  font-family:var(--font-body);
}
.badge{
  border-radius:var(--radius-sm);
  padding:3px 9px;
  font-size:11px;
  font-weight:700;
  letter-spacing:.5px;
  color:#fff;
  font-family:var(--font-mono);
}

/* ── Drop Zone ── */
.drop-zone{
  border:2px dashed var(--border-2);
  border-radius:var(--radius-lg);
  padding:32px 20px;
  text-align:center;
  cursor:pointer;
  transition:var(--transition);
  background:var(--surface-3);
}
.drop-zone:hover,.drop-zone.over{
  border-color:var(--cyan);
  background:rgba(6,194,184,.04);
  box-shadow:inset 0 0 20px rgba(6,194,184,.05);
}

/* ── Modal ── */
.modal-overlay{
  position:fixed;inset:0;
  background:rgba(0,0,0,.78);
  backdrop-filter:blur(4px);
  display:flex;align-items:center;justify-content:center;
  z-index:1000;padding:16px;
}
.modal{
  background:var(--surface);
  border:1px solid var(--border-2);
  border-radius:var(--radius-lg);
  padding:22px;
  width:100%;max-width:560px;
  max-height:88vh;overflow-y:auto;
  box-shadow:var(--shadow-lg);
  animation:modalIn .2s cubic-bezier(.34,1.4,.64,1);
}
@keyframes modalIn{from{opacity:0;transform:scale(.96) translateY(8px)}to{opacity:1;transform:none}}

/* ── Header ── */
.hdr{
  background:linear-gradient(180deg,rgba(13,22,42,.98),rgba(10,18,34,.95));
  border-bottom:1px solid var(--border);
  padding:0 28px;
  height:58px;
  display:flex;align-items:center;gap:16px;
  position:sticky;top:0;z-index:400;
  backdrop-filter:blur(12px);
}
.hdr-logo{
  width:38px;height:38px;
  background:linear-gradient(135deg,var(--blue),var(--cyan));
  border-radius:var(--radius);
  display:flex;align-items:center;justify-content:center;
  font-size:18px;color:#fff;flex-shrink:0;
  box-shadow:0 2px 12px rgba(29,116,232,.3);
}
.hdr-title{
  font-size:15px;font-weight:700;
  letter-spacing:.5px;
  font-family:var(--font-display);
  color:var(--text);
  white-space:nowrap;
}
.hdr-sub{
  font-size:9px;color:var(--text-2);
  letter-spacing:2.5px;
  font-family:var(--font-mono);
  margin-top:2px;
}
.hdr-actions{display:flex;gap:6px;align-items:center;margin-left:auto}

/* ── Tab Bar ── */
.tab-bar{
  display:flex;
  border-bottom:1px solid var(--border);
  background:rgba(10,15,28,.9);
  padding:0 24px;
  overflow-x:auto;
  backdrop-filter:blur(8px);
  -ms-overflow-style:none;scrollbar-width:none;
}
.tab-bar::-webkit-scrollbar{display:none}
.tab-btn{
  background:none;border:none;
  border-bottom:2px solid transparent;
  color:var(--text-2);
  padding:13px 18px;
  font-size:12px;letter-spacing:.5px;
  font-family:var(--font-body);
  white-space:nowrap;flex-shrink:0;
  cursor:pointer;
  transition:var(--transition);
  display:flex;align-items:center;gap:6px;
}
.tab-btn:hover{color:var(--text)}
.tab-btn.active{
  border-bottom-color:var(--blue);
  color:#fff;
  text-shadow:0 0 12px rgba(29,116,232,.5);
}
.tab-btn .tab-icon{font-size:14px}

/* ── Mobile Bottom Nav ── */
#mobile-bottom-nav{
  display:none;
  position:fixed;bottom:0;left:0;right:0;
  background:rgba(10,15,28,.95);
  border-top:1px solid var(--border);
  z-index:500;
  backdrop-filter:blur(16px);
  padding:8px 0 max(8px, env(safe-area-inset-bottom));
}
.bottom-nav-btn{
  flex:1;display:flex;flex-direction:column;align-items:center;gap:3px;
  background:none;border:none;color:var(--text-2);
  font-size:10px;font-family:var(--font-body);
  padding:4px 8px;cursor:pointer;
  transition:var(--transition);
}
.bottom-nav-btn .bnav-icon{font-size:20px;line-height:1;transition:var(--transition)}
.bottom-nav-btn.active{color:var(--blue)}
.bottom-nav-btn.active .bnav-icon{filter:drop-shadow(0 0 6px rgba(29,116,232,.7))}

/* ── Case Cards ── */
.case-card{
  background:var(--surface-3);
  border:1px solid var(--border);
  border-radius:var(--radius);
  padding:14px 16px;
  margin-bottom:10px;
  cursor:pointer;
  transition:var(--transition);
}
.case-card:hover{
  border-color:var(--border-3);
  background:var(--surface);
  transform:translateY(-1px);
  box-shadow:var(--shadow);
}
.case-card:active{transform:none}

/* ── Similar Card ── */
.similar-card{
  background:var(--surface-3);
  border:1px solid var(--border);
  border-radius:var(--radius);
  padding:12px;
  margin-bottom:8px;
  cursor:pointer;
  transition:var(--transition);
}
.similar-card:hover{border-color:var(--border-3);background:var(--surface)}

/* ── AI Result ── */
#ai-result{font-size:12px;line-height:1.9;color:#c0d4e8}
.ai-section{
  margin-bottom:10px;
  padding:11px 14px;
  background:var(--surface-3);
  border-radius:var(--radius);
  border-left:2px solid var(--blue);
}
.ai-section-title{
  font-size:10px;color:var(--cyan);font-weight:700;
  margin-bottom:5px;letter-spacing:1.5px;
  font-family:var(--font-mono);
  text-transform:uppercase;
}
.ai-section-body{font-size:12px;color:#c4d8ed;line-height:1.8}

/* ── Grade Pills ── */
.grade-s{background:rgba(232,80,58,.15);border:1px solid rgba(232,80,58,.4);color:#e8503a}
.grade-a{background:rgba(240,165,0,.12);border:1px solid rgba(240,165,0,.35);color:#f0a500}
.grade-b{background:rgba(16,185,138,.12);border:1px solid rgba(16,185,138,.3);color:#10b98a}
.grade-x{background:rgba(100,110,120,.15);border:1px solid rgba(100,110,120,.3);color:#8a9ab0}

/* ── Image Thumbnails ── */
.img-thumb{
  width:88px;height:68px;
  object-fit:cover;
  border-radius:var(--radius-sm);
  flex-shrink:0;
  border:1px solid var(--border);
  background:var(--surface-3);
  transition:var(--transition);
}
.img-thumb:hover{border-color:var(--cyan);transform:scale(1.03)}
.img-preview{
  width:100%;max-height:220px;
  object-fit:contain;
  border-radius:var(--radius);
  display:block;
  background:var(--surface-3);
}

/* ── Library Layout ── */
.lib-grid{display:grid;grid-template-columns:200px 1fr;gap:16px}
.lib-sidebar{display:flex;flex-direction:column;gap:12px;min-width:0}

/* ── Filter Drawer (mobile) ── */
.filter-drawer{
  display:none;
  position:fixed;inset:0;z-index:600;
  background:var(--bg);
  flex-direction:column;
  padding:20px;
  overflow-y:auto;
}
.filter-drawer.open{display:flex}

/* ── Stat Box ── */
.stat-box{
  background:var(--surface-3);
  border:1px solid var(--border);
  border-radius:var(--radius);
  padding:14px;
  text-align:center;
}
.stat-num{
  font-size:26px;font-weight:700;
  font-family:var(--font-display);
  line-height:1.1;
}
.stat-label{font-size:10px;color:var(--text-2);margin-top:3px;letter-spacing:1px;font-family:var(--font-mono)}

/* ── Info Row in Detail View ── */
.info-row{margin-bottom:12px}
.info-label{font-size:10px;color:var(--text-2);margin-bottom:4px;letter-spacing:1px;font-family:var(--font-mono);text-transform:uppercase}
.info-value{font-size:12px;color:var(--text);line-height:1.7}
.info-mono{font-family:var(--font-mono);background:var(--surface-3);padding:8px 10px;border-radius:var(--radius-sm);font-size:11px;border:1px solid var(--border)}

/* ── Spin animation ── */
.spin{display:inline-block;animation:spin 1s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}

/* ── Lightbox ── */
.lightbox{
  position:fixed;inset:0;
  background:rgba(0,0,0,.94);
  backdrop-filter:blur(8px);
  z-index:3000;
  display:flex;align-items:center;justify-content:center;
  padding:16px;cursor:zoom-out;
}
.lightbox img{
  max-width:100%;max-height:100%;
  object-fit:contain;border-radius:var(--radius);
  box-shadow:0 0 60px rgba(0,0,0,.8);
}
.lightbox-close{
  position:fixed;top:16px;right:16px;
  background:rgba(255,255,255,.12);
  border:1px solid rgba(255,255,255,.2);
  color:#fff;font-size:20px;
  width:40px;height:40px;
  border-radius:50%;cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  z-index:3001;
  transition:var(--transition);
}
.lightbox-close:hover{background:rgba(255,255,255,.22)}
.zoomable{cursor:zoom-in!important}

/* ── Pulse animation for loading ── */
@keyframes pulse{0%,100%{opacity:.6}50%{opacity:1}}
.pulse{animation:pulse 1.6s ease-in-out infinite}

/* ── Offline Banner ── */
#offline-banner{
  display:none;
  background:linear-gradient(135deg,#c0392b,#8e1a0e);
  color:#fff;padding:9px 20px;
  font-size:12px;align-items:center;gap:8px;
  justify-content:center;font-family:var(--font-mono);
}

/* ── Mobile menu ── */
#mobile-menu{
  display:none;
  background:var(--surface);
  border-bottom:1px solid var(--border);
  padding:12px 16px;gap:8px;flex-wrap:wrap;
}

/* ── Responsive ── */
@media(max-width:680px){
  .grid2{grid-template-columns:1fr}
  .lib-grid{grid-template-columns:1fr}
  .lib-sidebar{display:none}
  #main{padding:12px!important;padding-bottom:80px!important}
  .hdr{padding:0 14px;height:52px}
  .hdr-title{font-size:13px}
  .hdr-sub{display:none}
  .hdr-mgr-btns{display:none}
  .tab-bar{display:none}
  #mobile-bottom-nav{display:flex}
  .card{padding:14px 15px}
  .modal{padding:16px;max-height:92vh;border-radius:var(--radius)}
  .mobile-filter-btn{display:flex!important}
  .mobile-only{display:block!important}
  .desktop-only{display:none!important}
}
@media(min-width:681px){
  .mobile-filter-btn{display:none!important}
  .mobile-only{display:none!important}
  #mobile-bottom-nav{display:none!important}
}

/* ── Divider ── */
.divider{border:none;border-top:1px solid var(--border);margin:16px 0}

/* ── Scan line effect on logo ── */
.hdr-logo{position:relative;overflow:hidden}
.hdr-logo::after{
  content:'';
  position:absolute;
  top:-50%;left:0;right:0;height:40%;
  background:linear-gradient(180deg,transparent,rgba(255,255,255,.15),transparent);
  animation:scan 3s ease-in-out infinite;
}
@keyframes scan{0%,100%{transform:translateY(-50%);opacity:0}50%{opacity:1}60%{transform:translateY(220%);opacity:0}}

/* ── Admin overlay ── */
#admin-overlay{position:fixed;inset:0;background:rgba(0,0,0,.78);backdrop-filter:blur(6px);z-index:5000;display:flex;align-items:center;justify-content:center;padding:20px}
.admin-login-card{background:#0c1422;border:1px solid #1e3858;border-radius:14px;padding:28px;width:100%;max-width:360px;box-shadow:0 16px 48px rgba(0,0,0,.6);animation:modalIn .25s cubic-bezier(.34,1.4,.64,1)}
.role-pill{display:inline-flex;align-items:center;gap:5px;border-radius:20px;padding:3px 10px;font-size:11px;font-weight:700;letter-spacing:.5px;font-family:'JetBrains Mono','Courier New',monospace}
/* 管理员专属元素默认隐藏，body.admin-mode 时显示 */
.admin-only{display:none!important}
body.admin-mode .admin-only{display:inline-flex!important}
body.admin-mode .admin-only.tab-btn{display:inline-flex!important}
body.admin-mode button.admin-only{display:inline-flex!important}
body.admin-mode a.admin-only{display:inline-flex!important}

</style>
</head>
<body>

<!-- HEADER -->
<header class="hdr">
  <div class="hdr-logo">⬡</div>
  <div>
    <div class="hdr-title">(显示-制造) 不良辅助判级系统</div>
    <div class="hdr-sub">DISPLAY-FAB DEFECT GRADING ASSISTANT</div>
  </div>
  <div class="hdr-actions">
    <span id="case-count-badge" class="badge" style="background:#1a6ed8;box-shadow:0 0 10px rgba(29,116,232,.25)">0 案例</span>
    <span id="ai-status-badge" class="badge desktop-only" style="background:#636e72">AI 未配置</span>
    <span id="role-badge" class="role-pill desktop-only" style="background:rgba(16,185,138,.12);border:1px solid rgba(16,185,138,.3);color:#10b98a">👷 员工</span>
    <!-- 管理员专属（桌面端） -->
    <button type="button" id="hdr-btn-product" class="btn hdr-mgr-btns desktop-only admin-only" onclick="openMgr('product')" style="font-size:11px;padding:5px 11px">⚙ 产品</button>
    <button type="button" id="hdr-btn-defect" class="btn hdr-mgr-btns desktop-only admin-only" onclick="openMgr('defect')" style="font-size:11px;padding:5px 11px;border-color:#6d3ab5;color:#a67de8">🏷 缺陷</button>
    <button type="button" id="hdr-btn-pwd" class="btn hdr-mgr-btns desktop-only admin-only" onclick="openPwdChange()" style="font-size:11px;padding:5px 11px;border-color:#4a7ab5;color:#4a7ab5">🔐 密码</button>
    <button type="button" id="hdr-btn-data" class="btn hdr-mgr-btns desktop-only admin-only" onclick="openDataMgr()" style="font-size:11px;padding:5px 11px;border-color:#886a00;color:#d4ac0d">💾 数据</button>
    <!-- 所有人可见（桌面端） -->
    <button type="button" class="btn hdr-mgr-btns desktop-only" onclick="openServerModal()" style="font-size:11px;padding:5px 11px;border-color:#0d9e8a;color:#0d9e8a">🖥 服务器</button>
    <button type="button" class="btn hdr-mgr-btns desktop-only" onclick="openApiKeyModal()" style="font-size:11px;padding:5px 11px">🔑 API Key</button>
    <!-- 管理员登录/退出（桌面端） -->
    <button type="button" id="admin-login-btn" class="btn desktop-only" onclick="openAdminLogin()" style="font-size:11px;padding:5px 11px;border-color:#f0a500;color:#f0a500">🛡 管理员</button>
    <button type="button" id="admin-logout-btn" class="btn desktop-only" onclick="doAdminLogout()" style="font-size:11px;padding:5px 11px;border-color:#e8503a;color:#e8503a;display:none">退出管理</button>
    <!-- 移动端：汉堡菜单 -->
    <button type="button" class="btn mobile-only" onclick="toggleMobileMenu()" style="padding:6px 12px;font-size:16px;display:none">☰</button>
  </div>
</header>

<!-- Mobile menu -->
<div id="mobile-menu" style="display:none;flex-wrap:wrap;gap:8px;padding:12px 16px;background:var(--surface);border-bottom:1px solid var(--border)">
  <!-- 角色状态行 -->
  <div style="width:100%;display:flex;align-items:center;justify-content:space-between;padding-bottom:8px;border-bottom:1px solid #1a2e4a;margin-bottom:2px">
    <span id="mm-role-badge" style="font-size:11px;font-weight:700;padding:3px 10px;border-radius:20px;background:rgba(16,185,138,.12);border:1px solid rgba(16,185,138,.3);color:#10b98a">👷 员工模式</span>
    <div style="display:flex;gap:6px">
      <button type="button" id="mm-admin-login-btn" class="btn" onclick="openAdminLogin();toggleMobileMenu()" style="padding:5px 10px;font-size:11px;border-color:#f0a500;color:#f0a500">🛡 管理员登录</button>
      <button type="button" id="mm-admin-logout-btn" class="btn" onclick="doAdminLogout();toggleMobileMenu()" style="padding:5px 10px;font-size:11px;border-color:#e8503a;color:#e8503a;display:none">退出管理</button>
    </div>
  </div>
  <!-- 管理员专属 -->
  <button type="button" id="mm-btn-product" class="btn admin-only" onclick="openMgr('product');toggleMobileMenu()" style="flex:1;padding:8px;font-size:12px;display:none">⚙ 管理产品</button>
  <button type="button" id="mm-btn-defect" class="btn admin-only" onclick="openMgr('defect');toggleMobileMenu()" style="flex:1;padding:8px;font-size:12px;border-color:#6d3ab5;color:#a67de8;display:none">🏷 管理缺陷</button>
  <button type="button" id="mm-btn-pwd" class="btn admin-only" onclick="openPwdChange();toggleMobileMenu()" style="flex:1;padding:8px;font-size:12px;border-color:#4a7ab5;color:#4a7ab5;display:none">🔐 密码管理</button>
  <button type="button" id="mm-btn-data" class="btn admin-only" onclick="openDataMgr();toggleMobileMenu()" style="flex:1;padding:8px;font-size:12px;border-color:#886a00;color:#d4ac0d;display:none">💾 数据</button>
  <!-- 所有人可见 -->
  <button type="button" class="btn" onclick="openServerModal();toggleMobileMenu()" style="flex:1;padding:8px;font-size:12px;border-color:#0d9e8a;color:#0d9e8a">🖥 服务器</button>
  <button type="button" class="btn" onclick="openApiKeyModal();toggleMobileMenu()" style="flex:1;padding:8px;font-size:12px">🔑 API Key</button>
</div>

<!-- Offline Banner -->
<div id="offline-banner" style="display:none;background:linear-gradient(135deg,#c0392b,#8e1a0e);color:#fff;padding:8px 20px;font-size:11px;align-items:center;gap:8px;justify-content:center;font-family:var(--font-mono)">
  <span>📵 当前无网络，AI分析功能不可用，案例管理功能正常使用</span>
</div>

<!-- Desktop TABS -->
<div class="tab-bar">
  <button type="button" class="tab-btn active" onclick="switchTab('judge',this)"><span class="tab-icon">🔍</span>判级分析</button>
  <button type="button" class="tab-btn" onclick="switchTab('library',this)"><span class="tab-icon">📚</span>案例库</button>
  <button type="button" id="tab-add" class="tab-btn admin-only" onclick="switchTab('add',this)" style="display:none"><span class="tab-icon">➕</span>新增案例</button>
  <button type="button" class="tab-btn" onclick="switchTab('analytics',this)"><span class="tab-icon">📊</span>统计分析</button>
</div>

<!-- MAIN -->
<div id="main" style="padding:20px 24px;max-width:1080px;margin:0 auto"></div>

<!-- Mobile Bottom Navigation -->
<nav id="mobile-bottom-nav">
  <button type="button" class="bottom-nav-btn active" onclick="switchTab('judge',this)">
    <span class="bnav-icon">🔍</span>判级
  </button>
  <button type="button" class="bottom-nav-btn" onclick="switchTab('library',this)">
    <span class="bnav-icon">📚</span>案例库
  </button>
  <button type="button" id="bnav-add" class="bottom-nav-btn admin-only" onclick="switchTab('add',this)" style="display:none">
    <span class="bnav-icon">➕</span>新增
  </button>
  <button type="button" class="bottom-nav-btn" onclick="switchTab('analytics',this)">
    <span class="bnav-icon">📊</span>统计
  </button>
</nav>

<!-- MODAL -->
<div id="modal" class="modal-overlay" style="display:none" onclick="if(event.target===this)closeModal()">
  <div class="modal" id="modal-body"></div>
</div>

<script>
// ── Data ──────────────────────────────────────────────────────
const LS = { products:'jp_v1', cases:'jc_v1', defects:'jd_v1', adminPwd:'jp_pwd_v1', staffPwd:'jp_spwd_v1', apiKey:'jp_apikey_v1', serverAddr:'jp_server_v1' };

// ── IndexedDB ─────────────────────────────────────────────────
const DB_NAME='judgingApp', DB_VER=2, STORE='kv', IMG_STORE='imgs';
let _db=null;
function openDB(){
  return new Promise((res,rej)=>{
    if(_db){res(_db);return;}
    const req=indexedDB.open(DB_NAME,DB_VER);
    req.onupgradeneeded=e=>{
      const db=e.target.result;
      if(!db.objectStoreNames.contains(STORE)) db.createObjectStore(STORE);
      if(!db.objectStoreNames.contains(IMG_STORE)) db.createObjectStore(IMG_STORE);
    };
    req.onsuccess=e=>{_db=e.target.result;res(_db);};
    req.onerror=()=>rej(req.error);
  });
}
const idb={
  get:async(k,def)=>{try{const db=await openDB();return new Promise(res=>{const tx=db.transaction(STORE,'readonly');const req=tx.objectStore(STORE).get(k);req.onsuccess=()=>res(req.result!==undefined?req.result:def);req.onerror=()=>res(def);});}catch(e){return def;}},
  set:async(k,v)=>{try{const db=await openDB();return new Promise(res=>{const tx=db.transaction(STORE,'readwrite');tx.objectStore(STORE).put(v,k);tx.oncomplete=()=>res(true);tx.onerror=()=>res(false);});}catch(e){return false;}}
};
const imgDB={
  save:async(b64,mime)=>{
    if(!b64||!mime) return null;
    try{
      const db=await openDB();
      const bytes=atob(b64);const arr=new Uint8Array(bytes.length);
      for(let i=0;i<bytes.length;i++) arr[i]=bytes.charCodeAt(i);
      const blob=new Blob([arr],{type:mime});
      const key='img_'+Date.now()+'_'+Math.random().toString(36).slice(2,7);
      return new Promise(res=>{const tx=db.transaction(IMG_STORE,'readwrite');tx.objectStore(IMG_STORE).put(blob,key);tx.oncomplete=()=>res(key);tx.onerror=()=>res(null);});
    }catch(e){return null;}
  },
  load:async(key)=>{
    if(!key) return null;
    try{
      const db=await openDB();
      return new Promise(res=>{
        const tx=db.transaction(IMG_STORE,'readonly');
        const req=tx.objectStore(IMG_STORE).get(key);
        req.onsuccess=()=>{
          if(!req.result){res(null);return;}
          const reader=new FileReader();
          reader.onload=()=>res(reader.result);reader.onerror=()=>res(null);
          reader.readAsDataURL(req.result);
        };
        req.onerror=()=>res(null);
      });
    }catch(e){return null;}
  },
  del:async(key)=>{if(!key)return;try{const db=await openDB();const tx=db.transaction(IMG_STORE,'readwrite');tx.objectStore(IMG_STORE).delete(key);}catch(e){}}
};
const ls={
  get:(k,d)=>{try{const v=localStorage.getItem(k);return v?JSON.parse(v):d;}catch(e){return d;}},
  set:(k,v)=>{idb.set(k,v);try{localStorage.setItem(k,JSON.stringify(v));}catch(e){}}
};
const imgCache={};
async function getImgUrl(key){
  if(!key) return null;
  if(imgCache[key]) return imgCache[key];
  const url=await imgDB.load(key);
  if(url) imgCache[key]=url;
  return url;
}
async function initFromDB(){
  try{
    const [p,ca,d,pwd,ak,sa]=await Promise.all([
      idb.get(LS.products,null),idb.get(LS.cases,null),idb.get(LS.defects,null),
      idb.get(LS.adminPwd,null),idb.get(LS.apiKey,null),idb.get(LS.serverAddr,null),
    ]);
    let changed=false;
    if(p!==null){products=p;changed=true;}
    if(ca!==null){cases=ca;changed=true;}
    if(d!==null){defects=d;changed=true;}
    if(pwd!==null){adminPwd=pwd;}
    if(ak!==null){apiKey=ak;}
    if(sa!==null){serverAddr=sa;}
    if(changed) render();
  }catch(e){console.warn('IndexedDB load failed',e);}
}

const DEF_PRODUCTS=[
  {id:'CVD-DF',name:'CVD-DF',customers:['B4','B9','T6','AM','LM']},
  {id:'CVD-SS',name:'CVD-SS',customers:['B4','B9','T6']},
  {id:'CVD-BP',name:'CVD-BP',customers:['B4','T6','AM']},
  {id:'CVD-SF',name:'CVD-SF',customers:['B9','LM']},
  {id:'Liner', name:'Liner', customers:['B4','B9','T6','AM','LM']},
  {id:'UE',    name:'UE',    customers:['B4','B9']},
];
const DEF_DEFECTS={'表面腐蚀':'#e85d3a','边角崩缺':'#f0a500','平面度超差':'#1d74e8','涂层剥离':'#c0392b','划伤':'#8b5cf6','孔隙堵塞':'#06c2b8','氧化层脱落':'#e67e22','裂纹':'#e74c3c'};
const GRADES={
  'S级':{color:'#e8503a',cls:'grade-s',desc:'疑难/高价值件，需高级员工独立处理',icon:'◆'},
  'A级':{color:'#f0a500',cls:'grade-a',desc:'常规件，中级及以上员工处理',icon:'◈'},
  'B级':{color:'#10b98a',cls:'grade-b',desc:'简单件，初级员工可独立完成',icon:'◇'},
  '报废':{color:'#6b7a8d',cls:'grade-x',desc:'损伤超出修复范围，建议报废',icon:'✕'},
};
const DEF_CASES=[
  {id:'CASE-001',product:'CVD-DF',customer:'B4',defects:['边角崩缺','表面腐蚀'],grade:'A级',date:'2026-01-15',operator:'张三（高级）',desc:'右下角崩缺约0.3mm，表面轻微腐蚀，喷砂前确认崩缺深度后正常修复',process:'喷砂→整形→阳极氧化→研磨',result:'良品',rework:0,params:'喷砂：80目/0.3MPa，阳极氧化：52μm',imgB64:null,imgMime:null},
  {id:'CASE-002',product:'Liner', customer:'T6', defects:['平面度超差','划伤'],grade:'S级',date:'2026-01-22',operator:'冯十一（高级）',desc:'平面度偏差1.2mm（标准≤0.5mm），内壁多处划伤，整形难度高',process:'来检→整形→研磨→终检',result:'良品',rework:1,params:'整形压力：分3次递增，每次0.1mm',imgB64:null,imgMime:null},
  {id:'CASE-003',product:'CVD-SS',customer:'B9', defects:['涂层剥离'],grade:'A级',date:'2026-02-03',operator:'赵六（高级）',desc:'熔射涂层局部剥离约15%面积，基材完好，重新熔射后合格',process:'喷砂→熔射→检验',result:'良品',rework:0,params:'熔射距离：120mm，粉末批次：LOT-2026020',imgB64:null,imgMime:null},
  {id:'CASE-004',product:'UE',    customer:'B4', defects:['裂纹','孔隙堵塞'],grade:'报废',date:'2026-02-18',operator:'冯十一（高级）',desc:'内壁裂纹贯穿，长度约45mm，超出修复极限，判定报废',process:'来检→判定报废',result:'报废',rework:0,params:'裂纹深度测量：>2mm，超标',imgB64:null,imgMime:null},
  {id:'CASE-005',product:'CVD-BP',customer:'AM', defects:['氧化层脱落','表面腐蚀'],grade:'A级',date:'2026-02-25',operator:'周八（高级）',desc:'氧化层大面积脱落，重新阳极氧化后各项指标合格',process:'喷砂→阳极氧化→研磨→终检',result:'良品',rework:0,params:'阳极氧化：膜厚目标55μm，实测57μm',imgB64:null,imgMime:null},
  {id:'CASE-006',product:'Liner', customer:'B9', defects:['边角崩缺'],grade:'B级',date:'2026-03-01',operator:'李四（中级）',desc:'边角轻微崩缺，深度<0.1mm，喷砂后研磨可消除',process:'喷砂→研磨→终检',result:'良品',rework:0,params:'研磨：320目→600目→抛光',imgB64:null,imgMime:null},
];


const BUILT_IN_KEY      = '';  // 管理员填入 sk-ant-... Key，随文件分发
const BUILT_IN_PWD      = '';  // 管理员密码（留空=首次登录时设置）
const BUILT_IN_STAFF_PWD= '';  // 员工密码（留空=员工直接进入）

// ── 在任何代码执行前，保存原始脚本内容（用于生成配置版）──────
// 必须在最顶部，此时 script 内容还未被浏览器修改
var _RAW_HTML_SOURCE = (function(){
  try{
    var allScripts = document.querySelectorAll('script');
    for(var _i=0;_i<allScripts.length;_i++){
      var _s = allScripts[_i];
      if(_s.textContent.indexOf('BUILT_IN_KEY')!==-1 && _s.textContent.indexOf('_RAW_HTML_SOURCE')!==-1){
        return _s.textContent;
      }
    }
  }catch(e2){}
  return null;
})();

let apiKey    = BUILT_IN_KEY || ls.get(LS.apiKey, '');
let serverAddr = ls.get(LS.serverAddr, '');
let adminPwd  = BUILT_IN_PWD || ls.get(LS.adminPwd, '');
let staffPwd  = BUILT_IN_STAFF_PWD || ls.get(LS.staffPwd, '');
let products = ls.get(LS.products, DEF_PRODUCTS);
let defects  = ls.get(LS.defects,  DEF_DEFECTS);
let cases    = ls.get(LS.cases,    DEF_CASES);

// ── Role System ───────────────────────────────────────────────
let isAdminMode = false;
const isAdmin = function(){ return isAdminMode; };

// ── State ─────────────────────────────────────────────────────
let S = {
  tab:'judge', imgMode:false,
  product:'', customer:'', selDefs:[], desc:'', aiResult:'', loading:false,
  imgSrc:null, imgB64:null, imgMime:null,
  libProd:'', libCust:'', libDef:'', selCase:null,
  addData:{product:'',customer:'',defects:[],grade:'',desc:'',process:'',params:'',operator:'',result:'良品',imgB64:null,imgMime:null,imgKey:null},
  searchKeyword:'', editingCaseId:null, libStar:false,
  addImgSrc:null, addMsg:'', analyticsPeriod:'all',
};

// ── Helpers ───────────────────────────────────────────────────
const h=(tag,attrs={},children=[])=>{
  const el=document.createElement(tag);
  Object.entries(attrs).forEach(([k,v])=>{if(k==='style'&&typeof v==='object'){Object.assign(el.style,v);}else if(k.startsWith('on')){el.addEventListener(k.slice(2).toLowerCase(),v);}else{el.setAttribute(k,v);}});
  children.forEach(c=>{if(c==null||c===false)return;el.appendChild(typeof c==='string'?document.createTextNode(c):c);});
  return el;
};
const mkTag=(name,color)=>{const el=document.createElement('span');el.className='tag';el.style.background=color+'22';el.style.border=`1px solid ${color}44`;el.style.color=color;el.textContent=name;return el;};
const mkBadge=(txt,color)=>{const el=document.createElement('span');el.className='badge';el.style.background=color;el.textContent=txt;return el;};
const btn=(txt,active,color='var(--blue)',extra={})=>{
  const el=document.createElement('button');el.className='btn'+(active?' active':'');el.type='button';el.textContent=txt;
  if(active){el.style.background=color;el.style.borderColor=color;el.style.color='#fff';}
  Object.assign(el.style,extra);return el;
};
const inp=(placeholder,val,onchange)=>{const el=document.createElement('input');el.className='inp';el.placeholder=placeholder;el.value=val||'';if(onchange)el.addEventListener('input',onchange);return el;};
const div=(attrs={},children=[])=>h('div',attrs,children);
const updateCaseBadge=()=>{const b=document.getElementById('case-count-badge');if(b)b.textContent=cases.length+' 案例';};

// ── Grade class helper ─────────────────────────────────────────
function gradeClass(g){
  if(g==='S级') return 'grade-s';
  if(g==='A级') return 'grade-a';
  if(g==='B级') return 'grade-b';
  return 'grade-x';
}

// ── AI Result formatter ───────────────────────────────────────
function formatAIResult(text){
  const wrap=document.createElement('div');
  // Try to parse numbered sections like "1." or "1.【title】" or "1、"
  const sectionRe=/^(\d+)[.．、【]\s*(?:【([^】]*)】\s*)?/;
  const lines=text.split('\n');
  let currentSection=null;
  let currentLines=[];
  let titleBuf='';
  const flush=()=>{
    if(currentSection!==null){
      const sec=document.createElement('div');
      sec.className='ai-section';
      if(titleBuf){
        const t=document.createElement('div');t.className='ai-section-title';t.textContent=currentSection+'. '+titleBuf;sec.appendChild(t);
      }
      const b=document.createElement('div');b.className='ai-section-body';b.textContent=currentLines.join('\n').trim();sec.appendChild(b);
      wrap.appendChild(sec);
    }
    currentSection=null;currentLines=[];titleBuf='';
  };
  let hasSections=false;
  lines.forEach(line=>{
    const m=line.match(sectionRe);
    if(m){hasSections=true;flush();currentSection=m[1];titleBuf=m[2]||'';currentLines=[line.replace(sectionRe,'').trim()];}
    else if(currentSection!==null){currentLines.push(line);}
    else{
      const p=document.createElement('div');p.style.cssText='font-size:12px;color:#c0d4e8;line-height:1.8;margin-bottom:4px';p.textContent=line;wrap.appendChild(p);
    }
  });
  flush();
  if(!hasSections){wrap.innerHTML='';const p=document.createElement('div');p.id='ai-result';p.textContent=text;wrap.appendChild(p);}
  return wrap;
}

// ── Image processing ──────────────────────────────────────────
async function processImage(file){
  return new Promise((res,rej)=>{
    const reader=new FileReader();
    reader.onerror=()=>rej(new Error('图片读取失败'));
    reader.onload=e=>{
      const img=new Image();
      img.onerror=()=>rej(new Error('图片解析失败'));
      img.onload=async()=>{
        try{
          const MAX=1600,Q=0.85;
          let w=img.width,hh=img.height;
          if(w>MAX){hh=Math.round(hh*MAX/w);w=MAX;}
          const canvas=document.createElement('canvas');canvas.width=w;canvas.height=hh;
          canvas.getContext('2d').drawImage(img,0,0,w,hh);
          const mime='image/jpeg';const dataUrl=canvas.toDataURL(mime,Q);
          const b64=dataUrl.split(',')[1];
          const imgKey=await imgDB.save(b64,mime);
          if(imgKey) imgCache[imgKey]=dataUrl;
          res({b64,mime,imgKey});
        }catch(err){rej(err);}
      };
      img.src=e.target.result;
    };
    reader.readAsDataURL(file);
  });
}

// ── API ───────────────────────────────────────────────────────
// ── API Provider 自动识别 ─────────────────────────────────────
// Anthropic: sk-ant- 开头
// 阿里云百炼: sk- 开头但不是 sk-ant-
function getProvider(){
  const key = BUILT_IN_KEY || apiKey;
  if(!key) return 'none';
  if(key.startsWith('sk-ant-')) return 'anthropic';
  return 'aliyun'; // 阿里云百炼 / 通义千问
}

function getApiUrl(){
  if(serverAddr){
    const addr=serverAddr.startsWith('http')?serverAddr:'http://'+serverAddr;
    return addr.replace(/\/+$/,'')+'/ai';
  }
  if(getProvider()==='aliyun'){
    return 'https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions';
  }
  return 'https://api.anthropic.com/v1/messages';
}

function getApiHeaders(){
  if(serverAddr) return {'Content-Type':'application/json'};
  const key=BUILT_IN_KEY||apiKey;
  if(!key){openApiKeyModal();throw new Error('NO_API_KEY');}
  if(getProvider()==='aliyun'){
    return{
      'Content-Type':'application/json',
      'Authorization':'Bearer '+key
    };
  }
  return{
    'Content-Type':'application/json',
    'x-api-key':key,
    'anthropic-version':'2023-06-01',
    'anthropic-dangerous-direct-browser-access':'true'
  };
}

// 统一解析响应（兼容 Anthropic 和 OpenAI 格式）
function parseAIResponse(d, fallback){
  if(!d) return fallback;
  // Anthropic 格式: {content:[{type:'text',text:'...'}]}
  if(d.content && d.content[0] && d.content[0].text) return d.content[0].text;
  // OpenAI 兼容格式: {choices:[{message:{content:'...'}}]}
  if(d.choices && d.choices[0] && d.choices[0].message && d.choices[0].message.content){
    return d.choices[0].message.content;
  }
  // 错误信息透传
  if(d.error && d.error.message) return '⚠ API错误：'+d.error.message;
  return fallback;
}

// 构建请求体（兼容两种格式）
function buildRequestBody(messages, useVision){
  const provider = serverAddr ? 'openai_compat' : getProvider();
  if(provider === 'anthropic'){
    // Anthropic 原生格式
    return JSON.stringify({
      model:'claude-sonnet-4-20250514',
      max_tokens: useVision ? 1400 : 1200,
      messages: messages
    });
  }
  // OpenAI 兼容格式（阿里云百炼 / 服务器中转）
  const model = useVision ? 'qwen-vl-plus' : 'qwen-plus';
  // 转换 Anthropic 格式的 image source 为 OpenAI 格式
  const convertedMessages = messages.map(function(msg){
    if(!Array.isArray(msg.content)) return msg;
    const parts = msg.content.map(function(part){
      if(part.type==='text') return {type:'text',text:part.text};
      if(part.type==='image' && part.source){
        return {
          type:'image_url',
          image_url:{
            url:'data:'+part.source.media_type+';base64,'+part.source.data
          }
        };
      }
      return part;
    });
    return {role:msg.role, content:parts};
  });
  return JSON.stringify({
    model: model,
    max_tokens: useVision ? 1400 : 1200,
    messages: convertedMessages
  });
}

function openApiKeyModal(){
  const provider = getProvider();
  const hasKey = !!(BUILT_IN_KEY||apiKey);
  const wrap=document.createElement('div');
  wrap.innerHTML=`
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px">
      <div style="font-size:14px;font-weight:700;color:#7ab8f5">🔑 设置 API Key</div>
      <button type="button" onclick="closeModal()" style="background:transparent;border:1px solid var(--red);color:var(--red);border-radius:6px;padding:4px 10px;cursor:pointer;font-family:inherit">✕</button>
    </div>
    <div style="font-size:12px;color:var(--text-2);line-height:1.9;margin-bottom:16px;background:var(--surface-3);border-radius:8px;padding:12px;border:1px solid var(--border)">
      ${hasKey
        ? (provider==='aliyun'
            ? '✅ 已配置阿里云百炼 Key，使用通义千问模型。'
            : '✅ 已配置 Anthropic Key，使用 Claude 模型。')
        : '支持两种 AI 服务，填入对应 Key 即可：'}
      <br><br>
      <span style="color:#f0a500">🟡 阿里云百炼（推荐，国内访问快）</span><br>
      获取地址：<span style="color:#06c2b8">bailian.console.aliyun.com</span><br>
      Key格式：<span style="color:#e0e6f0;font-family:monospace">sk-xxxx...</span>（不含 ant）<br><br>
      <span style="color:#7ab8f5">🔵 Anthropic Claude（海外访问）</span><br>
      获取地址：<span style="color:#06c2b8">console.anthropic.com</span><br>
      Key格式：<span style="color:#e0e6f0;font-family:monospace">sk-ant-api03-...</span>
    </div>
    ${hasKey ? '<div style="font-size:12px;padding:8px 12px;background:rgba(16,185,138,.08);border:1px solid rgba(16,185,138,.2);border-radius:6px;color:#10b98a;margin-bottom:12px">当前：'+(provider==='aliyun'?'🟡 阿里云百炼 (qwen-plus / qwen-vl-plus)':'🔵 Anthropic Claude')+'</div>' : ''}
    <div class="info-label" style="margin-bottom:6px">API Key</div>
    <input type="password" id="apikey-input" placeholder="sk-xxxx... 或 sk-ant-api03-..."
      style="background:var(--surface-3);border:1px solid var(--border-2);color:var(--text);border-radius:6px;padding:10px 12px;font-size:12px;width:100%;font-family:monospace;outline:none;margin-bottom:10px">
    <div style="font-size:11px;color:var(--text-2);margin-bottom:14px">⚠ Key 仅存储在本设备，不会上传</div>
    <div id="apikey-err" style="font-size:11px;color:var(--red);margin-bottom:8px;display:none"></div>
    <button type="button" id="apikey-save"
      style="width:100%;background:linear-gradient(135deg,#1a6ed8,#0d9e8a);border:none;color:#fff;border-radius:8px;padding:11px;font-size:13px;font-weight:bold;cursor:pointer;font-family:inherit">
      保存并启用 AI 功能
    </button>`;
  wrap.querySelector('#apikey-save').onclick=()=>{
    const val=wrap.querySelector('#apikey-input').value.trim();
    const err=wrap.querySelector('#apikey-err');
    if(!val.startsWith('sk-')){err.textContent='Key 格式不对，应以 sk- 开头';err.style.display='block';return;}
    apiKey=val;ls.set(LS.apiKey,apiKey);idb.set(LS.apiKey,apiKey);
    const p=getProvider();
    closeModal();
    showToast('✓ API Key 已保存（'+(p==='aliyun'?'阿里云百炼':'Anthropic Claude')+'）');
    render();
  };
  wrap.querySelector('#apikey-input').addEventListener('keydown',e=>{if(e.key==='Enter')wrap.querySelector('#apikey-save').click();});
  openModal(wrap);
}

async function callAI(product,customer,selDefs,desc,rel){
  const similar=getSimilarCases(product,selDefs);
  const summary=buildCaseSummary(similar);
  const prompt='你是半导体零部件修复专家，专注CVD腔体件、Liner、UE等产品的喷砂、整形、阳极氧化、研磨、熔射工序修复判级。\n\n来件信息：\n产品：'+product+(customer?' 客户：'+customer:'')+'\n缺陷：'+selDefs.join('、')+'\n描述：'+(desc||'无')+'\n\n历史相似案例（按相关度排序）：\n'+(summary||'暂无历史案例')+'\n\n请结合历史案例分析，提供：\n1.【等级判定】S级/A级/B级/报废，引用相似案例ID支撑判断\n2.【修复工序】参考历史成功案例工序，用→连接\n3.【关键参数】参考历史案例的具体工艺参数值\n4.【注意事项】2-3条针对本件的具体注意点\n5.【风险提示】最重要1条\n\n简洁专业的中文，直接给出具体参数，避免模糊表述。';
  const messages=[{role:'user',content:prompt}];
  const res=await fetch(getApiUrl(),{method:'POST',headers:getApiHeaders(),body:buildRequestBody(messages,false)});
  const d=await res.json();
  return parseAIResponse(d,'分析失败，请重试');
}

async function callAIImg(b64,mime,product,customer,desc,rel){
  const similar=getSimilarCases(product||'',Object.keys(defects));
  const summary=buildCaseSummary(similar);
  const prompt='你是半导体零部件修复专家，专注CVD腔体件、Liner、UE等产品的喷砂、整形、阳极氧化、研磨、熔射工序修复。\n\n请仔细观察图片并结合历史案例进行专业判级。\n\n已知：产品：'+(product||'未指定')+(customer?' 客户：'+customer:'')+'\n描述：'+(desc||'无')+'\n\n历史相似案例：\n'+(summary||'暂无历史案例')+'\n\n请提供：\n1.【图像识别】识别缺陷类型、位置及严重程度\n2.【等级判定】S级/A级/B级/报废，引用相似案例支撑\n3.【修复工序】参考历史成功案例工序\n4.【关键参数】参考历史案例具体数值\n5.【注意事项】2-3条针对本件缺陷特征\n6.【风险提示】最重要1条\n\nAI辅助判断，最终以人工确认为准。简洁专业中文。';
  const messages=[{role:'user',content:[
    {type:'image',source:{type:'base64',media_type:mime,data:b64}},
    {type:'text',text:prompt}
  ]}];
  const res=await fetch(getApiUrl(),{method:'POST',headers:getApiHeaders(),body:buildRequestBody(messages,true)});
  const d=await res.json();
  return parseAIResponse(d,'图片分析失败，请重试');
}


// ── Tab switch ────────────────────────────────────────────────
function openServerModal(){
  const wrap=document.createElement('div');
  const isConnected=!!serverAddr;
  wrap.innerHTML=`
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px">
      <div style="font-size:14px;font-weight:700;color:#7ab8f5">🖥 AI服务器地址</div>
      <button type="button" onclick="closeModal()" style="background:transparent;border:1px solid var(--red);color:var(--red);border-radius:6px;padding:4px 10px;cursor:pointer;font-family:inherit">✕</button>
    </div>
    <div style="font-size:12px;color:var(--text-2);line-height:1.8;margin-bottom:16px;background:var(--surface-3);border-radius:8px;padding:12px;border:1px solid var(--border)">
      ${isConnected?'✅ 已连接本地服务器，AI功能由服务器提供。':'填入IT管理员提供的服务器地址，即可使用AI功能。<br>格式：<span style="color:#06c2b8">192.168.x.x:3388</span>'}
    </div>
    <div style="margin-bottom:8px">
      <div class="info-label" style="margin-bottom:6px">服务器地址</div>
      <input type="text" id="server-input" placeholder="192.168.1.100:3388" value="${serverAddr}"
        style="background:var(--surface-3);border:1px solid var(--border-2);color:var(--text);border-radius:6px;padding:10px 12px;font-size:13px;width:100%;font-family:monospace;letter-spacing:1px;outline:none">
    </div>
    <div style="font-size:11px;color:var(--text-2);margin-bottom:16px">留空则使用直连模式（需配置API Key）</div>
    <div id="server-err" style="font-size:11px;color:var(--red);margin-bottom:8px;display:none"></div>
    <div style="display:flex;gap:8px">
      ${isConnected?'<button type="button" id="server-clear" style="flex:1;background:transparent;border:1px solid var(--red);color:var(--red);border-radius:8px;padding:10px;font-size:12px;cursor:pointer;font-family:inherit">断开连接</button>':''}
      <button type="button" id="server-test" style="flex:1;background:transparent;border:1px solid #1a6ed8;color:#1a6ed8;border-radius:8px;padding:10px;font-size:12px;cursor:pointer;font-family:inherit">测试连接</button>
      <button type="button" id="server-save" style="flex:2;background:linear-gradient(135deg,#1a6ed8,#0d9e8a);border:none;color:#fff;border-radius:8px;padding:10px;font-size:12px;font-weight:bold;cursor:pointer;font-family:inherit">保存</button>
    </div>`;
  const testBtn=wrap.querySelector('#server-test');const saveBtn=wrap.querySelector('#server-save');
  const clearBtn=wrap.querySelector('#server-clear');const sinp=wrap.querySelector('#server-input');const err=wrap.querySelector('#server-err');
  testBtn.onclick=async()=>{
    const addr=sinp.value.trim();if(!addr){err.textContent='请先输入地址';err.style.display='block';return;}
    testBtn.textContent='测试中...';testBtn.disabled=true;
    try{const url=(addr.startsWith('http')?addr:'http://'+addr).replace(/\/+$/,'')+'/';const ctrl=new AbortController();const tid=setTimeout(()=>ctrl.abort(),5000);const res=await fetch(url,{signal:ctrl.signal});clearTimeout(tid);const txt=await res.text();
      if(txt.includes('中转服务')||res.ok){err.style.display='none';testBtn.textContent='✓ 连接成功';testBtn.style.borderColor='#2ecc71';testBtn.style.color='#2ecc71';}
      else throw new Error('响应异常');
    }catch(e){err.textContent='连接失败：'+e.message;err.style.display='block';testBtn.textContent='测试连接';testBtn.disabled=false;}
  };
  saveBtn.onclick=()=>{serverAddr=sinp.value.trim();ls.set(LS.serverAddr,serverAddr);idb.set(LS.serverAddr,serverAddr);closeModal();showToast(serverAddr?'✓ 服务器地址已保存':'✓ 已切换到直连模式');render();};
  if(clearBtn) clearBtn.onclick=()=>{serverAddr='';ls.set(LS.serverAddr,'');idb.set(LS.serverAddr,'');closeModal();showToast('已断开服务器连接');render();};
  sinp.addEventListener('keydown',function(e){if(e.key==='Enter')saveBtn.click();});
  openModal(wrap);
}

function switchTab(tab,btnEl){
  S.tab=tab;S.selCase=null;
  const mm=document.getElementById('mobile-menu');if(mm)mm.style.display='none';
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
  document.querySelectorAll('.bottom-nav-btn').forEach(b=>b.classList.remove('active'));
  const TABS=['judge','library','add','analytics'];
  const idx=TABS.indexOf(tab);
  const topBtns=document.querySelectorAll('.tab-btn');
  const botBtns=document.querySelectorAll('.bottom-nav-btn');
  if(topBtns[idx]) topBtns[idx].classList.add('active');
  if(botBtns[idx]) botBtns[idx].classList.add('active');
  if(btnEl) btnEl.classList.add('active');
  render();
}

// ── Modal ─────────────────────────────────────────────────────
function openModal(content){document.getElementById('modal-body').innerHTML='';document.getElementById('modal-body').appendChild(content);document.getElementById('modal').style.display='flex';}
function closeModal(){document.getElementById('modal').style.display='none';}

function openPwdChange(){
  const wrap=document.createElement('div');
  wrap.innerHTML=`
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:20px">
      <div style="font-size:14px;font-weight:700;color:#7ab8f5;font-family:var(--font-display)">🔐 修改管理密码</div>
      <button type="button" onclick="closeModal()" style="background:transparent;border:1px solid var(--red);color:var(--red);border-radius:6px;padding:4px 10px;cursor:pointer;font-family:inherit">✕</button>
    </div>
    <div style="margin-bottom:12px">
      <div class="info-label" style="margin-bottom:6px">新密码</div>
      <input type="password" id="new-pwd1" placeholder="输入新密码（4位以上）" class="inp">
    </div>
    <div style="margin-bottom:16px">
      <div class="info-label" style="margin-bottom:6px">确认新密码</div>
      <input type="password" id="new-pwd2" placeholder="再次输入新密码" class="inp">
    </div>
    <div id="pwd-change-err" style="font-size:11px;color:var(--red);margin-bottom:10px;display:none"></div>
    <div style="display:flex;gap:8px">
      <button type="button" id="clear-pwd-btn" style="flex:1;background:transparent;border:1px solid var(--red);color:var(--red);border-radius:8px;padding:10px;font-size:12px;cursor:pointer;font-family:inherit">清除密码</button>
      <button type="button" id="save-pwd-btn" style="flex:1;background:linear-gradient(135deg,var(--blue),var(--cyan));border:none;color:#fff;border-radius:8px;padding:10px;font-size:12px;font-weight:bold;cursor:pointer;font-family:inherit">保存新密码</button>
    </div>`;
  wrap.querySelector('#save-pwd-btn').onclick=()=>{
    const p1=wrap.querySelector('#new-pwd1').value;const p2=wrap.querySelector('#new-pwd2').value;const err=wrap.querySelector('#pwd-change-err');
    if(p1.length<4){err.textContent='密码至少4位';err.style.display='block';return;}
    if(p1!==p2){err.textContent='两次密码不一致';err.style.display='block';return;}
    adminPwd=p1;ls.set(LS.adminPwd,adminPwd);closeModal();showToast('✓ 密码已更新');
  };
  wrap.querySelector('#clear-pwd-btn').onclick=()=>{showConfirm('确定清除密码保护？',()=>{adminPwd='';ls.set(LS.adminPwd,'');closeModal();showToast('密码保护已关闭');});};
  openModal(wrap);
}

// ── Toast ─────────────────────────────────────────────────────
function showToast(msg,duration=2500){
  const t=document.createElement('div');
  t.textContent=msg;
  t.style.cssText='position:fixed;bottom:80px;left:50%;transform:translateX(-50%) translateY(10px);background:var(--surface-2);border:1px solid var(--border-2);color:var(--text);padding:10px 20px;border-radius:8px;font-size:12px;z-index:9999;white-space:nowrap;box-shadow:var(--shadow-lg);font-family:var(--font-body);transition:all .2s cubic-bezier(.34,1.4,.64,1)';
  document.body.appendChild(t);
  requestAnimationFrame(()=>requestAnimationFrame(()=>{t.style.transform='translateX(-50%) translateY(0)';t.style.opacity='1';}));
  setTimeout(()=>{t.style.transform='translateX(-50%) translateY(8px)';t.style.opacity='0';setTimeout(()=>t.remove(),200);},duration);
}

// ── Confirm ───────────────────────────────────────────────────
function showConfirm(msg,onOk){
  const overlay=document.createElement('div');
  overlay.style.cssText='position:fixed;inset:0;background:rgba(0,0,0,.75);backdrop-filter:blur(4px);display:flex;align-items:center;justify-content:center;z-index:2000;padding:20px';
  overlay.innerHTML=`
    <div style="background:var(--surface);border:1px solid var(--border-2);border-radius:12px;padding:24px;max-width:340px;width:100%;box-shadow:var(--shadow-lg)">
      <div style="font-size:13px;color:var(--text);line-height:1.7;margin-bottom:20px">${msg}</div>
      <div style="display:flex;gap:10px">
        <button type="button" id="conf-cancel" style="flex:1;background:transparent;border:1px solid var(--border-2);color:var(--text-2);border-radius:8px;padding:10px;font-size:12px;cursor:pointer;font-family:inherit">取消</button>
        <button type="button" id="conf-ok" style="flex:1;background:var(--red);border:none;color:#fff;border-radius:8px;padding:10px;font-size:12px;font-weight:bold;cursor:pointer;font-family:inherit">确定</button>
      </div>
    </div>`;
  document.body.appendChild(overlay);
  overlay.querySelector('#conf-ok').onclick=()=>{overlay.remove();onOk();};
  overlay.querySelector('#conf-cancel').onclick=()=>overlay.remove();
}

function toggleMobileMenu(){const m=document.getElementById('mobile-menu');m.style.display=m.style.display==='flex'?'none':'flex';}

// ── Data Export/Import ────────────────────────────────────────
async function exportData(){
  const casesWithImgs=await Promise.all(cases.map(async ca=>{
    if(ca.imgKey){const url=await getImgUrl(ca.imgKey);return{...ca,_exportImg:url||null};}
    return{...ca,_exportImg:ca.imgB64?`data:${ca.imgMime};base64,${ca.imgB64}`:null};
  }));
  const exportObj={version:2,exportDate:new Date().toISOString(),products,defects,cases:casesWithImgs};
  const blob=new Blob([JSON.stringify(exportObj,null,2)],{type:'application/json'});
  const url=URL.createObjectURL(blob);const a=document.createElement('a');a.href=url;
  a.download=`不良判级数据备份_${new Date().toLocaleDateString('zh-CN').replace(/\//g,'-')}.json`;
  a.click();URL.revokeObjectURL(url);showToast('✓ 数据已导出');
}
function importData(){
  const fi=document.createElement('input');fi.type='file';fi.accept='.json';
  fi.onchange=async e=>{
    const file=e.target.files[0];if(!file)return;
    try{
      const text=await file.text();const obj=JSON.parse(text);
      if(!obj.version||!obj.cases){showToast('⚠ 文件格式不正确');return;}
      showConfirm(`导入将覆盖当前数据。\n发现 ${obj.cases.length} 条案例、${(obj.products&&obj.products.length)||0} 个产品。\n\n确定导入吗？`,async()=>{
        showToast('⏳ 导入中，请稍候...',4000);
        if(obj.products){products=obj.products;ls.set(LS.products,products);}
        if(obj.defects){defects=obj.defects;ls.set(LS.defects,defects);}
        const restoredCases=await Promise.all((obj.cases||[]).map(async ca=>{
          const{_exportImg,imgB64,imgMime,imgKey:oldKey,...caseData}=ca;
          const imgSrc=_exportImg||(imgB64&&imgMime?`data:${imgMime};base64,${imgB64}`:null);
          if(imgSrc){const b64=imgSrc.split(',')[1];const mime=imgSrc.split(';')[0].split(':')[1];const newKey=await imgDB.save(b64,mime);if(newKey)imgCache[newKey]=imgSrc;return{...caseData,imgKey:newKey,imgB64:null,imgMime:null};}
          return{...caseData,imgKey:null,imgB64:null,imgMime:null};
        }));
        cases=restoredCases;ls.set(LS.cases,cases);render();showToast(`✓ 成功导入 ${cases.length} 条案例`);
      });
    }catch(e){showToast('⚠ 导入失败：文件损坏或格式错误');}
  };
  document.body.appendChild(fi);fi.click();fi.remove();
}

function openDataMgr(){
  if(!isAdmin()){showToast('⚠ 需要管理员权限');return;}
  const wrap=document.createElement('div');
  const caseCount=cases.length;const imgCount=cases.filter(c=>c.imgKey||c.imgB64).length;
  wrap.innerHTML=`
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px">
      <div style="font-size:14px;font-weight:700;color:#7ab8f5;font-family:var(--font-display)">💾 数据管理</div>
      <button type="button" onclick="closeModal()" style="background:transparent;border:1px solid var(--red);color:var(--red);border-radius:6px;padding:4px 10px;cursor:pointer;font-family:inherit">✕</button>
    </div>
    <div style="background:var(--surface-3);border:1px solid var(--border);border-radius:10px;padding:16px;margin-bottom:18px">
      <div style="display:flex;justify-content:space-around;text-align:center;gap:10px">
        <div class="stat-box" style="flex:1"><div class="stat-num" style="color:var(--blue)">${caseCount}</div><div class="stat-label">案例总数</div></div>
        <div class="stat-box" style="flex:1"><div class="stat-num" style="color:#0d9e8a">${imgCount}</div><div class="stat-label">含图案例</div></div>
        <div class="stat-box" style="flex:1"><div class="stat-num" style="color:#d4ac0d">${products.length}</div><div class="stat-label">产品型号</div></div>
      </div>
    </div>
    <div style="margin-bottom:14px">
      <div style="font-size:13px;font-weight:600;color:var(--text);margin-bottom:6px">📤 导出数据</div>
      <div style="font-size:12px;color:var(--text-2);margin-bottom:10px;line-height:1.6">将所有案例、图片、产品配置导出为 JSON 文件，换新模板时导入即可恢复。</div>
      <button type="button" id="export-btn" style="width:100%;background:linear-gradient(135deg,#1a6ed8,#0d9e8a);border:none;color:#fff;border-radius:8px;padding:11px;font-size:13px;font-weight:bold;cursor:pointer;font-family:inherit">📤 导出备份文件</button>
    </div>
    <hr class="divider">
    <div style="margin-bottom:14px">
      <div style="font-size:13px;font-weight:600;color:var(--text);margin-bottom:6px">📥 导入数据</div>
      <div style="font-size:12px;color:var(--text-2);margin-bottom:10px;line-height:1.6">从备份文件恢复数据。<span style="color:var(--red)">⚠ 导入会覆盖当前所有数据，请先导出备份。</span></div>
      <button type="button" id="import-btn" style="width:100%;background:transparent;border:1px solid #d4ac0d;color:#d4ac0d;border-radius:8px;padding:11px;font-size:13px;font-weight:bold;cursor:pointer;font-family:inherit">📥 从备份文件导入</button>
    </div>
    <hr class="divider">
    <div>
      <div style="font-size:13px;font-weight:600;color:#06c2b8;margin-bottom:6px">🔧 生成配置版（分发给员工）</div>
      <div style="font-size:12px;color:var(--text-2);margin-bottom:10px;line-height:1.6">将 API Key、管理员密码烧录进 HTML 文件，员工打开即可直接使用，无需任何配置。<br><span style="color:#d4ac0d">⚠ 请通过内网/企业微信分发，勿上传至公开网络。</span></div>
      <button type="button" id="genconfig-btn" style="width:100%;background:transparent;border:1px solid #06c2b8;color:#06c2b8;border-radius:8px;padding:11px;font-size:13px;font-weight:bold;cursor:pointer;font-family:inherit">🔧 生成配置版文件</button>
    </div>`;
  wrap.querySelector('#export-btn').onclick=()=>{closeModal();exportData();};
  wrap.querySelector('#import-btn').onclick=()=>{closeModal();importData();};
  wrap.querySelector('#genconfig-btn').onclick=()=>{closeModal();generateConfiguredVersion();};
  openModal(wrap);
}

// ── 生成配置版 HTML ───────────────────────────────────────────
function generateConfiguredVersion(){
  if(!isAdmin()){showToast('⚠ 需要管理员权限');return;}
  const curKey = BUILT_IN_KEY || apiKey;
  const curPwd = adminPwd;
  const curSPwd = staffPwd;
  const curSvr = serverAddr;
  const wrap = document.createElement('div');
  const provider = getProvider();
  wrap.innerHTML = '<div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px">'
    + '<div style="font-size:14px;font-weight:700;color:#7ab8f5">🔧 生成配置版文件</div>'
    + '<button type="button" onclick="closeModal()" style="background:transparent;border:1px solid var(--red);color:var(--red);border-radius:6px;padding:4px 10px;cursor:pointer;font-family:inherit">✕</button>'
    + '</div>'
    + '<div style="font-size:12px;color:var(--text-2);line-height:1.9;margin-bottom:16px;background:var(--surface-3);border-radius:8px;padding:14px;border:1px solid var(--border)">'
    + '将当前配置 <strong style="color:#06c2b8">烧录进 HTML 文件</strong>，发给员工后<strong style="color:var(--text)">无需任何设置</strong>，打开即可使用 AI 功能。<br><br>'
    + '<span style="color:#d4ac0d">⚠ 文件中含 API Key，请仅在内网/企业微信分发，不要上传至互联网。</span>'
    + '</div>'
    + '<div style="font-size:11px;color:var(--text-2);margin-bottom:14px;background:#050810;border-radius:8px;padding:12px;line-height:2;font-family:monospace">'
    + 'API Key：' + (curKey ? '<span style="color:#10b98a">' + curKey.slice(0,16) + '••••</span> (' + (provider==='aliyun'?'🟡 阿里云':'🔵 Anthropic') + ')' : '<span style="color:var(--red)">未配置</span>') + '<br>'
    + '管理员密码：' + (curPwd ? '<span style="color:#10b98a">已设置 ✓</span>' : '<span style="color:var(--text-2)">未设置</span>') + '<br>'
    + '员工密码：' + (curSPwd ? '<span style="color:#10b98a">已设置 ✓</span>' : '<span style="color:var(--text-2)">未设置（直接进入）</span>') + '<br>'
    + '服务器地址：' + (curSvr ? '<span style="color:#06c2b8">' + curSvr + '</span>' : '<span style="color:var(--text-2)">直连模式</span>')
    + '</div>'
    + '<div id="gen-err" style="font-size:11px;color:var(--red);margin-bottom:8px;display:none"></div>'
    + '<button type="button" id="gen-btn" style="width:100%;background:linear-gradient(135deg,#1a6ed8,#0d9e8a);border:none;color:#fff;border-radius:8px;padding:11px;font-size:13px;font-weight:bold;cursor:pointer;font-family:inherit">🔧 生成并下载配置版</button>';
  wrap.querySelector('#gen-btn').onclick = function(){
    const err = wrap.querySelector('#gen-err');
    if(!curKey && !curSvr){err.textContent='⚠ 请先配置 API Key 或服务器地址';err.style.display='block';return;}

    try{
      // 用页面加载时保存的原始脚本内容
      if(!_RAW_HTML_SOURCE) throw new Error('原始源码未捕获，请刷新页面后重试');

      // 在原始脚本中替换配置常量
      var newScript = _RAW_HTML_SOURCE;
      function escVal(v){ return (v||'').replace(/\\/g,'\\\\').replace(/'/g,"\\'"); }

      newScript = newScript.replace(
        /const BUILT_IN_KEY\s*=\s*'[^']*'/,
        "const BUILT_IN_KEY      = '" + escVal(curKey) + "'"
      );
      newScript = newScript.replace(
        /const BUILT_IN_PWD\s*=\s*'[^']*'/,
        "const BUILT_IN_PWD      = '" + escVal(curPwd) + "'"
      );
      newScript = newScript.replace(
        /const BUILT_IN_STAFF_PWD\s*=\s*'[^']*'/,
        "const BUILT_IN_STAFF_PWD= '" + escVal(curSPwd) + "'"
      );
      newScript = newScript.replace(
        /let serverAddr\s*=\s*ls\.get\(LS\.serverAddr,\s*'[^']*'\)/,
        "let serverAddr = ls.get(LS.serverAddr, '" + escVal(curSvr) + "')"
      );

      // 验证 Key 替换成功
      if(curKey && newScript.indexOf(curKey.slice(0,10)) === -1){
        throw new Error('Key 替换失败，Key 中可能含有特殊字符，请联系开发者');
      }

      // 找到原始 HTML 中的 script 标签，用修改后的内容替换
      var origHtml = document.documentElement.outerHTML;
      // 只替换 script 标签里的内容（用原始内容定位）
      var scriptStart = origHtml.indexOf(_RAW_HTML_SOURCE);
      var finalHtml;
      if(scriptStart !== -1){
        finalHtml = '<!DOCTYPE html>\n'
          + origHtml.slice(0, scriptStart)
          + newScript
          + origHtml.slice(scriptStart + _RAW_HTML_SOURCE.length);
      } else {
        // Fallback：直接对 outerHTML 做替换
        finalHtml = '<!DOCTYPE html>\n' + origHtml;
        finalHtml = finalHtml.replace(/const BUILT_IN_KEY\s*=\s*'[^']*'/, "const BUILT_IN_KEY      = '" + escVal(curKey) + "'");
        finalHtml = finalHtml.replace(/const BUILT_IN_PWD\s*=\s*'[^']*'/, "const BUILT_IN_PWD      = '" + escVal(curPwd) + "'");
        finalHtml = finalHtml.replace(/const BUILT_IN_STAFF_PWD\s*=\s*'[^']*'/, "const BUILT_IN_STAFF_PWD= '" + escVal(curSPwd) + "'");
      }

      // 触发下载（在用户直接点击的同步上下文中）
      var blob = new Blob([finalHtml], {type:'text/html;charset=utf-8'});
      var url  = URL.createObjectURL(blob);
      var a    = document.createElement('a');
      a.href   = url;
      a.download = '不良判级系统_配置版_' + new Date().toLocaleDateString('zh-CN').replace(/\//g,'-') + '.html';
      a.style.display = 'none';
      document.body.appendChild(a);
      a.click();
      setTimeout(function(){ URL.revokeObjectURL(url); if(a.parentNode) a.parentNode.removeChild(a); }, 2000);

      closeModal();
      showToast('✓ 配置版已生成！如浏览器未自动下载，请允许弹出下载', 4000);
    }catch(e){
      err.textContent = '⚠ ' + e.message;
      err.style.display = 'block';
      console.error('generateConfiguredVersion:', e);
    }
  };
  openModal(wrap);
}

// ── Lightbox ──────────────────────────────────────────────────
function openLightbox(src){
  const lb=document.getElementById('lightbox');const img=document.getElementById('lightbox-img');
  img.src=src;lb.style.display='flex';document.body.style.overflow='hidden';
}
function closeLightbox(){document.getElementById('lightbox').style.display='none';document.getElementById('lightbox-img').src='';document.body.style.overflow='';}
document.addEventListener('keydown',e=>{if(e.key==='Escape')closeLightbox();});

// ── Managers ──────────────────────────────────────────────────
function openMgr(type){checkAdmin(()=>{type==='product'?renderProductMgr():renderDefectMgr();});}

function renderProductMgr(){
  let localProds=products.map(p=>({...p,customers:[...p.customers]}));
  const wrap=div({});
  const rebuild=()=>{
    wrap.innerHTML='';
    wrap.appendChild(div({style:{display:'flex',justifyContent:'space-between',alignItems:'center',marginBottom:'18px'}},
      [h('div',{style:{fontSize:'14px',fontWeight:'700',color:'#7ab8f5',fontFamily:'var(--font-display)'}},['⚙ 产品与客户型号管理']),
       Object.assign(btn('✕',false,'var(--red)'),{onclick:closeModal})]));
    const pInp=inp('新产品型号，如：CVD-DF','');
    const addBtn=btn('+ 添加',true);
    const pErr=div({style:{fontSize:'11px',color:'var(--red)',marginTop:'6px'}});
    pInp.addEventListener('keydown',e=>{if(e.key==='Enter')addBtn.click();});
    addBtn.onclick=()=>{const name=pInp.value.trim().toUpperCase();if(!name)return;if(localProds.find(p=>p.id===name)){pErr.textContent='产品型号已存在';return;}localProds.push({id:name,name,customers:[]});pInp.value='';pErr.textContent='';rebuild();};
    wrap.appendChild(div({class:'card',style:{marginBottom:'14px'}},[div({class:'sec-title'},['新增产品型号']),div({style:{display:'flex',gap:'8px',marginBottom:'6px'}},[pInp,addBtn]),pErr]));
    wrap.appendChild(div({class:'sec-title',style:{marginBottom:'10px'}},['产品列表']));
    localProds.forEach((p,pi)=>{
      const custWrap=div({style:{display:'flex',flexWrap:'wrap',gap:'6px',marginBottom:'10px',maxHeight:'90px',overflowY:'auto',padding:'2px'}});
      p.customers.forEach(c=>{
        const ct=div({style:{display:'inline-flex',alignItems:'center',gap:'4px',background:'rgba(29,116,232,.12)',border:'1px solid rgba(29,116,232,.3)',borderRadius:'4px',padding:'2px 8px',fontSize:'11px',color:'#7ab8f5',flexShrink:'0'}},
          [document.createTextNode(c)]);
        const del=h('span',{style:{cursor:'pointer',color:'var(--red)',fontSize:'13px',lineHeight:'1'}},['×']);
        del.onclick=()=>{p.customers=p.customers.filter(x=>x!==c);rebuild();};
        ct.appendChild(del);custWrap.appendChild(ct);
      });
      if(!p.customers.length) custWrap.appendChild(h('span',{style:{fontSize:'11px',color:'var(--text-3)'}},['暂无客户型号']));
      const cInp=inp('客户型号，如：B4','');cInp.style.cssText='font-size:11px;padding:6px 10px';
      const cAdd=btn('+ 添加',true,'var(--cyan)');cAdd.style.cssText='font-size:11px;padding:6px 12px;white-space:nowrap';
      cInp.addEventListener('keydown',e=>{if(e.key==='Enter')cAdd.click();});
      cAdd.onclick=()=>{const c=cInp.value.trim().toUpperCase();if(!c||p.customers.includes(c))return;if(p.customers.length>=20){return;}p.customers.push(c);cInp.value='';rebuild();};
      const delProd=btn('删除',false,'var(--red)');delProd.style.cssText='font-size:11px;padding:3px 8px';
      delProd.onclick=()=>{localProds.splice(pi,1);rebuild();};
      wrap.appendChild(div({style:{background:'var(--surface-3)',border:'1px solid var(--border)',borderRadius:'8px',padding:'14px',marginBottom:'10px'}},[
        div({style:{display:'flex',justifyContent:'space-between',alignItems:'center',marginBottom:'10px'}},
          [h('span',{style:{fontWeight:'700',color:'#7ab8f5',fontSize:'13px',fontFamily:'var(--font-mono)'}},[p.name]),delProd]),
        div({style:{fontSize:'10px',color:'var(--text-2)',marginBottom:'8px',letterSpacing:'1px',fontFamily:'var(--font-mono)'}},[`客户型号 ${p.customers.length}/20`]),
        custWrap,
        p.customers.length>=20
          ? h('div',{style:{fontSize:'11px',color:'var(--red)',padding:'4px 0'}},['⚠ 已达上限'])
          : div({style:{display:'flex',gap:'8px'}},[cInp,cAdd])
      ]));
    });
    const saveBtn=btn('✓ 保存设置',true);saveBtn.style.cssText='width:100%;padding:11px;margin-top:8px';
    saveBtn.onclick=()=>{products=localProds;ls.set(LS.products,products);render();showToast('✓ 产品设置已保存');};
    wrap.appendChild(saveBtn);
  };
  rebuild();openModal(wrap);
}

function renderDefectMgr(){
  const COLORS=['#e85d3a','#f0a500','#1d74e8','#c0392b','#8b5cf6','#06c2b8','#e67e22','#e74c3c','#10b98a','#1abc9c','#3498db','#9b59b6','#f39c12','#1a6ed8','#0d9e8a','#e91e63'];
  let localDefs=Object.entries(defects).map(([n,c])=>({name:n,color:c}));
  let selColor='#1d74e8';
  const wrap=div({});
  const rebuild=()=>{
    wrap.innerHTML='';
    wrap.appendChild(div({style:{display:'flex',justifyContent:'space-between',alignItems:'center',marginBottom:'18px'}},
      [h('div',{style:{fontSize:'14px',fontWeight:'700',color:'#7ab8f5',fontFamily:'var(--font-display)'}},['🏷 缺陷类型管理']),
       Object.assign(btn('✕',false,'var(--red)'),{onclick:closeModal})]));
    const nInp=inp('缺陷名称，如：崩边、气孔...','');
    const colorInput=h('input',{type:'color',value:selColor});colorInput.style.cssText='width:40px;height:36px;border:1px solid var(--border-2);border-radius:6px;background:none;cursor:pointer;padding:2px';
    colorInput.addEventListener('input',e=>{selColor=e.target.value;refreshDots();});
    const addBtn=btn('+ 添加',true);addBtn.style.whiteSpace='nowrap';
    const pErr=div({style:{fontSize:'11px',color:'var(--red)',marginTop:'6px'}});
    nInp.addEventListener('keydown',e=>{if(e.key==='Enter')addBtn.click();});
    addBtn.onclick=()=>{const n=nInp.value.trim();if(!n){pErr.textContent='请输入缺陷名称';return;}if(localDefs.find(d=>d.name===n)){pErr.textContent='已存在';return;}localDefs.push({name:n,color:selColor});nInp.value='';pErr.textContent='';rebuild();};
    const dotRow=div({style:{display:'flex',flexWrap:'wrap',gap:'6px',marginTop:'8px',marginBottom:'4px'}});
    const refreshDots=()=>{dotRow.innerHTML='';COLORS.forEach(c=>{const d=div({style:{width:'20px',height:'20px',borderRadius:'4px',cursor:'pointer',background:c,border:`2px solid ${c===selColor?'#fff':'transparent'}`,transition:'var(--transition)',flexShrink:'0'}});d.onclick=()=>{selColor=c;colorInput.value=c;refreshDots();};dotRow.appendChild(d);});};
    refreshDots();
    wrap.appendChild(div({class:'card',style:{marginBottom:'14px'}},[div({class:'sec-title'},['新增缺陷类型']),div({style:{display:'flex',gap:'8px',marginBottom:'8px'}},[nInp,colorInput,addBtn]),dotRow,pErr]));
    wrap.appendChild(div({class:'sec-title',style:{marginBottom:'10px'}},['缺陷列表']));
    const list=div({style:{maxHeight:'300px',overflowY:'auto'}});
    localDefs.forEach((d,i)=>{
      const dot=div({style:{width:'12px',height:'12px',borderRadius:'3px',background:d.color,flexShrink:'0'}});
      const nameEl=h('span',{style:{flex:'1',fontSize:'12px',color:'var(--text)'}},[d.name]);
      const editBtn=btn('编辑',false,'var(--blue)');editBtn.style.cssText='padding:3px 8px;font-size:11px';
      const delBtn=btn('删除',false,'var(--red)');delBtn.style.cssText='padding:3px 8px;font-size:11px';
      delBtn.onclick=()=>{localDefs.splice(i,1);rebuild();};
      editBtn.onclick=()=>{
        const row=editBtn.closest('.def-row');
        const eInp=inp('',d.name,'');eInp.style.cssText='flex:1;padding:4px 8px;font-size:12px';
        const eColor=h('input',{type:'color',value:d.color});eColor.style.cssText='width:32px;height:28px;border:1px solid var(--border);border-radius:4px;background:none;cursor:pointer;padding:1px';
        const ok=btn('✓',true,'var(--green)');ok.style.cssText='padding:4px 10px;font-size:11px';
        const cancel=btn('✕',false);cancel.style.cssText='padding:4px 8px;font-size:11px';
        ok.onclick=()=>{const n=eInp.value.trim();if(!n)return;d.name=n;d.color=eColor.value;rebuild();};
        cancel.onclick=()=>rebuild();
        row.innerHTML='';row.appendChild(dot);row.appendChild(eInp);row.appendChild(eColor);row.appendChild(ok);row.appendChild(cancel);
      };
      const row=div({class:'def-row',style:{background:'var(--surface-3)',border:'1px solid var(--border)',borderRadius:'8px',padding:'10px 12px',marginBottom:'8px',display:'flex',alignItems:'center',gap:'10px'}},
        [dot,nameEl,editBtn,delBtn]);
      list.appendChild(row);
    });
    if(!localDefs.length) list.appendChild(div({style:{textAlign:'center',color:'var(--text-3)',fontSize:'12px',padding:'20px 0'}},['暂无缺陷类型']));
    wrap.appendChild(list);
    const saveBtn=btn('✓ 保存设置',true);saveBtn.style.cssText='width:100%;padding:11px;margin-top:16px';
    saveBtn.onclick=()=>{defects={};localDefs.forEach(d=>defects[d.name]=d.color);ls.set(LS.defects,defects);render();showToast('✓ 缺陷设置已保存');};
    wrap.appendChild(saveBtn);
  };
  rebuild();openModal(wrap);
}

// ── File Input ────────────────────────────────────────────────
function makeFileInput(onFile){
  document.querySelectorAll('input[data-tmp-fi]').forEach(el=>el.remove());
  const fi=h('input',{type:'file',accept:'image/*'});fi.style.display='none';fi.setAttribute('data-tmp-fi','1');
  fi.addEventListener('change',async e=>{const f=e.target.files[0];if(f)await onFile(f);fi.value='';});
  document.body.appendChild(fi);return fi;
}


// ── Admin Login / Logout ──────────────────────────────────────
function openAdminLogin(){
  if(isAdmin()){showToast('✅ 已是管理员模式');return;}
  const wrap=document.createElement('div');
  wrap.innerHTML='<div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px"><div style="font-size:14px;font-weight:bold;color:#f0a500">🛡 管理员登录</div><button type="button" onclick="closeModal()" style="background:transparent;border:1px solid #c0392b;color:#c0392b;border-radius:6px;padding:4px 10px;cursor:pointer;font-family:inherit">✕</button></div>'
  +'<div style="font-size:12px;color:#8aabcc;margin-bottom:14px;line-height:1.7;background:#050810;border-radius:8px;padding:10px;border:1px solid #1e3a5f">管理员模式可编辑/删除案例、管理产品缺陷、导入导出数据。</div>'
  +'<input type="password" id="admin-login-input" placeholder="输入管理员密码" class="inp" style="font-size:14px;padding:11px 14px;margin-bottom:10px">'
  +'<div id="admin-login-err" style="font-size:11px;color:#e74c3c;margin-bottom:8px;display:none">密码错误</div>'
  +'<button type="button" id="admin-login-ok" style="width:100%;background:linear-gradient(135deg,#1a6ed8,#0d9e8a);border:none;color:#fff;border-radius:8px;padding:11px;font-size:13px;font-weight:bold;cursor:pointer;font-family:inherit">进入管理员模式</button>'
  +'<div style="text-align:center;margin-top:10px"><button type="button" id="admin-first-setup" style="background:transparent;border:none;color:#4a7ab5;font-size:11px;cursor:pointer;font-family:inherit;text-decoration:underline">首次使用？点此设置密码</button></div>';
  const doAdminIn=()=>{
    const val=wrap.querySelector('#admin-login-input').value;
    const err=wrap.querySelector('#admin-login-err');
    if(!adminPwd){showFirstSetup();return;}
    if(val!==adminPwd){err.style.display='block';wrap.querySelector('#admin-login-input').select();return;}
    isAdminMode=true;closeModal();applyRoleUI();render();showToast('🛡 管理员模式已开启');
  };
  wrap.querySelector('#admin-login-ok').onclick=doAdminIn;
  wrap.querySelector('#admin-login-input').addEventListener('keydown',e=>{if(e.key==='Enter')doAdminIn();});
  wrap.querySelector('#admin-first-setup').onclick=()=>{closeModal();showFirstSetup();};
  openModal(wrap);
}

function showFirstSetup(){
  const wrap=document.createElement('div');
  wrap.innerHTML='<div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:16px"><div style="font-size:14px;font-weight:bold;color:#f0a500">🛡 设置管理员密码</div><button type="button" onclick="closeModal()" style="background:transparent;border:1px solid #c0392b;color:#c0392b;border-radius:6px;padding:4px 10px;cursor:pointer;font-family:inherit">✕</button></div>'
  +'<div style="font-size:12px;color:#8aabcc;margin-bottom:14px;line-height:1.7">首次使用，请设置管理员密码。<br>设置后进入管理员模式需输入密码。<br><span style="color:#d4ac0d">如跳过，任何人都能进入管理员模式。</span></div>'
  +'<input type="password" id="fs-pwd1" placeholder="设置管理员密码（4位以上）" class="inp" style="margin-bottom:7px">'
  +'<input type="password" id="fs-pwd2" placeholder="确认密码" class="inp" style="margin-bottom:12px">'
  +'<div id="fs-err" style="font-size:11px;color:#e74c3c;margin-bottom:8px;display:none"></div>'
  +'<div style="display:flex;gap:8px">'
  +'<button type="button" id="fs-skip" style="flex:1;background:transparent;border:1px solid #2a4060;color:#8aabcc;border-radius:8px;padding:10px;font-size:12px;cursor:pointer;font-family:inherit">跳过直接进入</button>'
  +'<button type="button" id="fs-set" style="flex:2;background:linear-gradient(135deg,#1a6ed8,#0d9e8a);border:none;color:#fff;border-radius:8px;padding:10px;font-size:12px;font-weight:bold;cursor:pointer;font-family:inherit">设置并进入</button>'
  +'</div>';
  wrap.querySelector('#fs-set').onclick=()=>{
    const p1=wrap.querySelector('#fs-pwd1').value,p2=wrap.querySelector('#fs-pwd2').value,err=wrap.querySelector('#fs-err');
    if(p1.length<4){err.textContent='密码至少4位';err.style.display='block';return;}
    if(p1!==p2){err.textContent='两次不一致';err.style.display='block';return;}
    adminPwd=p1;ls.set(LS.adminPwd,adminPwd);
    isAdminMode=true;closeModal();applyRoleUI();render();showToast('🛡 密码已设置，管理员模式开启');
  };
  wrap.querySelector('#fs-skip').onclick=()=>{isAdminMode=true;closeModal();applyRoleUI();render();showToast('🛡 管理员模式已开启（未设密码）');};
  openModal(wrap);
}

function doAdminLogout(){
  isAdminMode=false;
  // 如果当前在新增tab，切回判级
  if(S.tab==='add') switchTab('judge');
  applyRoleUI();render();showToast('已退出管理员模式');
}

function applyRoleUI(){
  const admin=isAdmin();
  // Body class controls .admin-only visibility via CSS
  document.body.classList.toggle('admin-mode', admin);
  // Header role badge
  const rb=document.getElementById('role-badge');
  if(rb){rb.textContent=admin?'🛡 管理员':'👷 员工';rb.style.background=admin?'rgba(232,80,58,.15)':'rgba(16,185,138,.12)';rb.style.borderColor=admin?'rgba(232,80,58,.35)':'rgba(16,185,138,.3)';rb.style.color=admin?'#e8503a':'#10b98a';}
  const mmRB=document.getElementById('mm-role-badge');
  if(mmRB){mmRB.textContent=admin?'🛡 管理员模式':'👷 员工模式';mmRB.style.background=admin?'rgba(232,80,58,.15)':'rgba(16,185,138,.12)';mmRB.style.borderColor=admin?'rgba(232,80,58,.35)':'rgba(16,185,138,.3)';mmRB.style.color=admin?'#e8503a':'#10b98a';}
  // Login/logout buttons (not admin-only class, handle separately)
  const loginBtn=document.getElementById('admin-login-btn');const logoutBtn=document.getElementById('admin-logout-btn');
  const mmLoginBtn=document.getElementById('mm-admin-login-btn');const mmLogoutBtn=document.getElementById('mm-admin-logout-btn');
  if(loginBtn){loginBtn.style.display=admin?'none':'';}
  if(logoutBtn){logoutBtn.style.display=admin?'':'none';}
  if(mmLoginBtn){mmLoginBtn.style.display=admin?'none':'';}
  if(mmLogoutBtn){mmLogoutBtn.style.display=admin?'':'none';}
}

// ── RENDER ────────────────────────────────────────────────────
function render(){
  try{
  const main=document.getElementById('main');if(!main)return;
  main.innerHTML='';updateCaseBadge();
  applyRoleUI();
  const offlineBanner=document.getElementById('offline-banner');if(offlineBanner)offlineBanner.style.display=navigator.onLine?'none':'flex';
  const aiBadge=document.getElementById('ai-status-badge');
  if(aiBadge){
    const p=getProvider();
    if(serverAddr){aiBadge.textContent='🖥 服务器模式';aiBadge.style.background='#0d9e8a';}
    else if(p==='aliyun'){aiBadge.textContent='🟡 通义千问';aiBadge.style.background='#c47a00';}
    else if(p==='anthropic'){aiBadge.textContent='🔵 Claude';aiBadge.style.background='#1a6ed8';}
    else{aiBadge.textContent='○ 未配置 API Key';aiBadge.style.background='#636e72';}
  }
  if(S.tab==='judge')     main.appendChild(renderJudge());
  if(S.tab==='library')   main.appendChild(renderLibrary());
  if(S.tab==='add'&&isAdmin()) main.appendChild(renderAdd());
  if(S.tab==='add'&&!isAdmin()){S.tab='judge';main.appendChild(renderJudge());}
  if(S.tab==='analytics') main.appendChild(renderAnalytics());
  }catch(err){
    console.error('render error:',err);
    const main2=document.getElementById('main');
    if(main2)main2.innerHTML='<div style="padding:24px;color:#e74c3c;font-size:12px;background:#0f1624;border-radius:8px;margin:16px">⚠ 渲染错误：'+String(err)+'<br><button onclick="location.reload()" style="margin-top:12px;padding:8px 16px;background:#1a6ed8;border:none;color:#fff;border-radius:6px;cursor:pointer">🔄 刷新重试</button></div>';
  }
}

// ── Judge Tab ─────────────────────────────────────────────────
function renderJudge(){
  const wrap=div({class:'grid2'});
  const left=div({style:{display:'flex',flexDirection:'column',gap:'14px'}});
  const right=div({style:{display:'flex',flexDirection:'column',gap:'14px'}});
  wrap.appendChild(left);wrap.appendChild(right);

  // Mode toggle
  const modeCard=div({class:'card'});
  modeCard.appendChild(div({class:'sec-title'},['分析模式']));
  const modeRow=div({style:{display:'flex',gap:'10px'}});
  const mText=btn('📝 手动选择缺陷',!S.imgMode);mText.style.cssText='flex:1;padding:9px';
  const mImg=btn('📷 图片 AI 识别',S.imgMode,'var(--cyan)');mImg.style.cssText='flex:1;padding:9px';
  mText.onclick=()=>{S.imgMode=false;render();};mImg.onclick=()=>{S.imgMode=true;render();};
  modeRow.appendChild(mText);modeRow.appendChild(mImg);modeCard.appendChild(modeRow);left.appendChild(modeCard);

  // Image upload
  if(S.imgMode){
    const imgCard=div({class:'card'});
    imgCard.appendChild(div({class:'sec-title'},['来件图片']));
    if(!S.imgSrc){
      const dz=div({class:'drop-zone'});
      dz.innerHTML='<div style="font-size:36px;margin-bottom:10px;opacity:.7">📷</div><div style="font-size:13px;color:var(--text-2);margin-bottom:6px">点击或拖拽上传图片</div><div style="font-size:11px;color:var(--text-3)">JPG · PNG · WEBP</div>';
      const fi=makeFileInput(async f=>{try{showToast('⏳ 处理图片中...',1000);const r=await processImage(f);S.imgMime=r.mime;S.imgB64=r.b64;S.imgSrc=imgCache[r.imgKey]||`data:${r.mime};base64,${r.b64}`;}catch(e){showToast('⚠ 图片读取失败');}render();});
      dz.onclick=()=>fi.click();
      dz.addEventListener('dragover',e=>{e.preventDefault();dz.classList.add('over');});
      dz.addEventListener('dragleave',()=>dz.classList.remove('over'));
      dz.addEventListener('drop',async e=>{e.preventDefault();dz.classList.remove('over');const f=e.dataTransfer.files[0];if(f){try{showToast('⏳ 处理图片中...',1000);const r=await processImage(f);S.imgMime=r.mime;S.imgB64=r.b64;S.imgSrc=imgCache[r.imgKey]||`data:${r.mime};base64,${r.b64}`;}catch(e){showToast('⚠ 图片读取失败');}render();}});
      imgCard.appendChild(dz);
    }else{
      const img=h('img',{src:S.imgSrc,class:'img-preview zoomable',alt:'来件',title:'点击放大'});img.onclick=()=>openLightbox(S.imgSrc);imgCard.appendChild(img);
      const row=div({style:{display:'flex',gap:'8px',marginTop:'10px'}});
      const reBtn=btn('🔄 重新上传',false);reBtn.style.cssText='flex:1;font-size:11px';
      const clBtn=btn('✕ 清除',false,'var(--red)');clBtn.style.cssText='flex:1;font-size:11px';
      const fi=makeFileInput(async f=>{try{showToast('⏳ 处理图片中...',1000);const r=await processImage(f);S.imgMime=r.mime;S.imgB64=r.b64;S.imgSrc=imgCache[r.imgKey]||`data:${r.mime};base64,${r.b64}`;}catch(e){showToast('⚠ 图片读取失败');}render();});
      reBtn.onclick=()=>fi.click();clBtn.onclick=()=>{S.imgSrc=null;S.imgB64=null;S.imgMime=null;render();};
      row.appendChild(reBtn);row.appendChild(clBtn);imgCard.appendChild(row);
      imgCard.appendChild(div({style:{marginTop:'8px',padding:'6px 10px',background:'rgba(6,194,184,.08)',border:'1px solid rgba(6,194,184,.2)',borderRadius:'6px',fontSize:'11px',color:'var(--cyan)'}},['✓ 图片已加载，AI将直接识别缺陷']));
    }
    left.appendChild(imgCard);
  }

  // Product selector
  const prodCard=div({class:'card'});
  prodCard.appendChild(div({class:'sec-title'},[S.imgMode?'产品型号（可选）':'01 · 产品型号']));
  const prodRow=div({class:'flex-wrap',style:{gap:'8px'}});
  products.forEach(p=>{
    const b=btn(p.name,S.product===p.id);b.style.fontFamily='var(--font-mono)';
    b.onclick=()=>{S.product=S.product===p.id?'':p.id;S.customer='';render();};prodRow.appendChild(b);
  });
  prodCard.appendChild(prodRow);left.appendChild(prodCard);

  // Customer
  const curP=products.find(p=>p.id===S.product);
  if(curP&&curP.customers.length){
    const custCard=div({class:'card'});
    custCard.appendChild(div({class:'sec-title'},['客户型号（可选）']));
    const custRow=div({class:'flex-wrap',style:{gap:'8px'}});
    curP.customers.forEach(c=>{const b=btn(c,S.customer===c,'var(--cyan)');b.onclick=()=>{S.customer=S.customer===c?'':c;render();};custRow.appendChild(b);});
    custCard.appendChild(custRow);left.appendChild(custCard);
  }

  // Defects
  if(!S.imgMode){
    const defCard=div({class:'card'});
    defCard.appendChild(div({class:'sec-title'},['02 · 缺陷类型（可多选）']));
    const defRow=div({class:'flex-wrap',style:{gap:'8px'}});
    Object.entries(defects).forEach(([d,c])=>{
      const b=btn(d,S.selDefs.includes(d),c);
      b.onclick=()=>{S.selDefs=S.selDefs.includes(d)?S.selDefs.filter(x=>x!==d):[...S.selDefs,d];render();};defRow.appendChild(b);
    });
    defCard.appendChild(defRow);left.appendChild(defCard);
  }

  // Desc
  const descCard=div({class:'card'});
  descCard.appendChild(div({class:'sec-title'},['补充描述（可选）']));
  const ta=h('textarea',{class:'inp',placeholder:'描述缺陷位置、尺寸、严重程度等细节...'});ta.style.cssText='height:74px;resize:vertical';
  ta.value=S.desc||'';ta.addEventListener('input',e=>S.desc=e.target.value);
  descCard.appendChild(ta);left.appendChild(descCard);

  // Analyze button
  const canAnalyze=S.imgMode?!!S.imgB64:(!!S.product&&S.selDefs.length>0);
  const anaBtn=h('button',{type:'button',class:'btn-prim'},[
    S.loading?'⟳  分析中...':(S.imgMode?'📷  图像识别判级':'▶  启动 AI 辅助判级')
  ]);
  if(!canAnalyze||S.loading){anaBtn.style.opacity='0.38';anaBtn.disabled=true;}
  anaBtn.onclick=async()=>{
    if(!canAnalyze||S.loading)return;
    if(!serverAddr&&!BUILT_IN_KEY&&!apiKey){openServerModal();return;}
    S.loading=true;S.aiResult='';render();
    try{
      const rel=[];
      S.aiResult=S.imgMode?await callAIImg(S.imgB64,S.imgMime,S.product,S.customer,S.desc,rel):await callAI(S.product,S.customer,S.selDefs,S.desc,rel);
    }catch(e){if(e.message!=='NO_API_KEY')S.aiResult='连接失败，请检查网络后重试。';}
    S.loading=false;render();
  };
  left.appendChild(anaBtn);

  // Right: AI result
  const resCard=div({class:'card',style:{flex:'1',minHeight:'240px'}});
  const resHead=div({style:{display:'flex',justifyContent:'space-between',alignItems:'center',marginBottom:'14px'}});
  const rTitle=div({class:'sec-title',style:{marginBottom:'0',flex:'1'}},['AI 判级结果']);
  resHead.appendChild(rTitle);
  if(S.imgMode){const b=h('span',{class:'badge',style:{background:'rgba(6,194,184,.15)',border:'1px solid rgba(6,194,184,.3)',color:'var(--cyan)',fontSize:'10px'}},['图像识别']);resHead.appendChild(b);}
  resCard.appendChild(resHead);

  if(!S.aiResult&&!S.loading){
    const empty=div({style:{color:'var(--text-3)',textAlign:'center',padding:'44px 0 36px',fontSize:'13px'}});
    empty.innerHTML='<div style="font-size:36px;margin-bottom:12px;opacity:.3">◎</div><div>选择产品和缺陷后<br>点击分析按钮</div>';
    resCard.appendChild(empty);
  }else if(S.loading){
    const loadDiv=div({style:{textAlign:'center',padding:'44px 0 36px'}});
    loadDiv.innerHTML=`<div class="spin" style="font-size:28px;margin-bottom:12px;display:block">◎</div><div style="font-size:12px;color:var(--text-2)">${S.imgMode?'正在识别图片中的缺陷...':'正在分析来件数据...'}</div>`;
    resCard.appendChild(loadDiv);
  }else{
    resCard.appendChild(formatAIResult(S.aiResult));
  }
  right.appendChild(resCard);

  // Similar cases
  if(!S.imgMode){
    const simCard=div({class:'card'});
    simCard.appendChild(div({class:'sec-title'},['相似历史案例']));
    const similar=cases.filter(c=>c.product===S.product||c.defects.some(d=>S.selDefs.includes(d))).slice(0,3);
    if(similar.length){
      similar.forEach(c=>{
        const gc=(GRADES[c.grade]&&GRADES[c.grade].color)||'#888';
        const sc=div({class:'similar-card',style:{borderLeft:`3px solid ${gc}`}});
        const row=div({style:{display:'flex',justifyContent:'space-between',marginBottom:'6px',alignItems:'center'}});
        const ll=div({style:{display:'flex',gap:'6px',alignItems:'center'}});
        ll.appendChild(h('span',{style:{color:'var(--text-2)',fontSize:'11px',fontFamily:'var(--font-mono)'}},[c.id]));
        if(c.customer)ll.appendChild(mkTag(c.customer,'var(--cyan)'));
        row.appendChild(ll);
        const gb=h('span',{class:'badge '+gradeClass(c.grade),style:{background:'transparent'}},[((GRADES[c.grade]&&GRADES[c.grade].icon)||'●')+' '+c.grade]);
        row.appendChild(gb);sc.appendChild(row);
        sc.appendChild(div({style:{fontSize:'12px',color:gc,marginBottom:'4px',fontFamily:'var(--font-mono)'}},[c.product+' · '+c.defects.join(' · ')]));
        sc.appendChild(div({style:{fontSize:'11px',color:'var(--text-2)',lineHeight:'1.5'}},[c.desc.slice(0,60)+'...']));
        sc.onclick=()=>{S.selCase=c;switchTab('library',document.querySelectorAll('.tab-btn')[1]);};
        simCard.appendChild(sc);
      });
    }else{
      simCard.appendChild(div({style:{color:'var(--text-3)',fontSize:'12px',padding:'12px 0',textAlign:'center'}},['选择产品/缺陷后自动匹配']));
    }
    right.appendChild(simCard);
  }else{
    const infoCard=div({class:'card',style:{background:'var(--surface-3)'}});
    infoCard.appendChild(div({class:'sec-title'},['图像识别说明']));
    [['📷','AI将直接观察图片识别缺陷类型'],['🔍','无需手动勾选，自动判断等级'],['⚠️','结果仅供参考，最终以人工确认为准'],['💡','拍摄时建议光线充足、正对缺陷']].forEach(([icon,line])=>{
      const row=div({style:{display:'flex',gap:'8px',alignItems:'flex-start',padding:'5px 0',borderBottom:'1px solid var(--border)'}});
      row.appendChild(h('span',{style:{fontSize:'14px',flexShrink:'0',width:'22px'}},[icon]));
      row.appendChild(h('span',{style:{fontSize:'12px',color:'var(--text-2)',lineHeight:'1.6'}},[line]));
      infoCard.appendChild(row);
    });
    right.appendChild(infoCard);
  }
  return wrap;
}

// ── Library Tab ───────────────────────────────────────────────
function renderLibrary(){
  const searchWrap=div({style:{marginBottom:'14px',position:'relative'}});
  const searchIcon=div({style:{position:'absolute',left:'12px',top:'50%',transform:'translateY(-50%)',fontSize:'14px',pointerEvents:'none',color:'var(--text-2)'}},['🔍']);
  const searchInp=document.createElement('input');
  searchInp.className='inp';
  searchInp.placeholder='搜索案例（产品 / 缺陷 / 描述 / 操作员）';
  searchInp.value=S.searchKeyword||'';
  searchInp.style.cssText='padding-left:36px;padding-top:10px;padding-bottom:10px';
  searchInp.addEventListener('input',e=>{S.searchKeyword=e.target.value;render();});
  searchWrap.appendChild(searchIcon);searchWrap.appendChild(searchInp);

  const wrap=div({class:'lib-grid'});
  const sidebar=div({class:'lib-sidebar'});

  // Product filter
  const pf=div({class:'card',style:{padding:'14px 16px'}});
  pf.appendChild(div({class:'sec-title'},['产品筛选']));
  const pfCol=div({style:{display:'flex',flexDirection:'column',gap:'5px'}});
  const allPBtn=btn('全部',!S.libProd);allPBtn.style.cssText='width:100%;text-align:left;justify-content:flex-start';allPBtn.onclick=()=>{S.libProd='';S.libCust='';render();};pfCol.appendChild(allPBtn);
  products.forEach(p=>{const b=btn(p.name,S.libProd===p.id);b.style.cssText='width:100%;text-align:left;font-family:var(--font-mono);font-size:11px';b.onclick=()=>{S.libProd=p.id;S.libCust='';render();};pfCol.appendChild(b);});
  pf.appendChild(pfCol);sidebar.appendChild(pf);

  const libP=products.find(p=>p.id===S.libProd);
  if(libP&&libP.customers.length){
    const cf=div({class:'card',style:{padding:'14px 16px'}});
    cf.appendChild(div({class:'sec-title'},['客户筛选']));
    const cfCol=div({style:{display:'flex',flexDirection:'column',gap:'5px'}});
    const allCBtn=btn('全部',!S.libCust);allCBtn.style.width='100%';allCBtn.onclick=()=>{S.libCust='';render();};cfCol.appendChild(allCBtn);
    libP.customers.forEach(c=>{const b=btn(c,S.libCust===c,'var(--cyan)');b.style.cssText='width:100%;text-align:left';b.onclick=()=>{S.libCust=c;render();};cfCol.appendChild(b);});
    cf.appendChild(cfCol);sidebar.appendChild(cf);
  }

  const df=div({class:'card',style:{padding:'14px 16px'}});
  df.appendChild(div({class:'sec-title'},['缺陷筛选']));
  const dfCol=div({style:{display:'flex',flexDirection:'column',gap:'5px'}});
  const allDBtn=btn('全部',!S.libDef);allDBtn.style.width='100%';allDBtn.onclick=()=>{S.libDef='';render();};dfCol.appendChild(allDBtn);
  Object.entries(defects).forEach(([d,c])=>{const b=btn(d,S.libDef===d,c);b.style.cssText='width:100%;text-align:left';b.onclick=()=>{S.libDef=d;render();};dfCol.appendChild(b);});
  df.appendChild(dfCol);sidebar.appendChild(df);

  // Star filter + count
  const quickCard=div({class:'card',style:{padding:'14px 16px'}});
  quickCard.appendChild(div({class:'sec-title'},['快速筛选']));
  const starBtn=btn(S.libStar?'★ 仅看收藏':'☆ 收藏案例',S.libStar,'var(--amber)');starBtn.style.width='100%';
  starBtn.onclick=()=>{S.libStar=!S.libStar;render();};quickCard.appendChild(starBtn);sidebar.appendChild(quickCard);

  const kw=(S.searchKeyword||'').toLowerCase();
  const filtered=cases.filter(c=>{
    if(S.libStar&&!c.starred)return false;
    if(!(!S.libProd||c.product===S.libProd)&&(!S.libCust||c.customer===S.libCust)&&(!S.libDef||(Array.isArray(c.defects)&&c.defects.includes(S.libDef))))return false;
    if(S.libProd&&c.product!==S.libProd)return false;
    if(S.libCust&&c.customer!==S.libCust)return false;
    if(S.libDef&&!(Array.isArray(c.defects)&&c.defects.includes(S.libDef)))return false;
    if(!kw)return true;
    return(c.product+c.customer+(Array.isArray(c.defects)?c.defects:[]).join('')+(c.desc||'')+(c.operator||'')+(c.id||'')+(c.params||'')+(c.process||'')).toLowerCase().includes(kw);
  });

  const cntCard=div({class:'stat-box'});
  cntCard.appendChild(div({class:'stat-num',style:{color:'var(--blue)'}},[String(filtered.length)]));
  cntCard.appendChild(div({class:'stat-label'},['匹配案例']));
  sidebar.appendChild(cntCard);

  // Mobile filter drawer
  const oldDrawer=document.getElementById('lib-filter-drawer');if(oldDrawer)oldDrawer.remove();
  const filterDrawer=div({class:'filter-drawer',id:'lib-filter-drawer'});
  const drawerCloseBtn=h('button',{type:'button',class:'btn',style:{marginBottom:'16px',padding:'12px',width:'100%',background:'var(--blue)',borderColor:'var(--blue)',color:'#fff',borderRadius:'8px'}},['✓ 完成筛选']);
  drawerCloseBtn.onclick=()=>filterDrawer.classList.remove('open');
  filterDrawer.appendChild(drawerCloseBtn);
  Array.from(sidebar.children).forEach(ch=>filterDrawer.appendChild(ch.cloneNode(true)));
  document.body.appendChild(filterDrawer);
  filterDrawer.querySelectorAll('button').forEach(b=>{
    if(b===drawerCloseBtn)return;
    const txt=b.textContent.trim();
    b.onclick=()=>{
      const prod=products.find(p=>p.name===txt||p.id===txt);
      if(txt==='全部'){S.libProd=S.libCust=S.libDef='';render();}
      else if(prod){S.libProd=prod.id;S.libCust='';render();}
      else if(Object.keys(defects).includes(txt)){S.libDef=S.libDef===txt?'':txt;render();}
      else{const pp=products.find(p=>p.customers.includes(txt));if(pp){S.libCust=txt;render();}}
      filterDrawer.classList.remove('open');
    };
  });

  const mobileFilterBtn=h('button',{type:'button',class:'btn mobile-filter-btn',style:{display:'none',width:'100%',padding:'11px',marginBottom:'12px',fontSize:'12px',background:'var(--surface)',borderColor:'var(--border-2)'}},['🔍 筛选 · 当前 '+filtered.length+' 条']);
  mobileFilterBtn.onclick=()=>filterDrawer.classList.add('open');
  wrap.appendChild(mobileFilterBtn);
  wrap.appendChild(sidebar);

  // Content
  const content=div({});
  if(S.selCase){
    const c=S.selCase;const gc=(GRADES[c.grade]&&GRADES[c.grade].color)||'#888';
    const det=div({class:'card'});
    // Top action row
    const topRow=div({style:{display:'flex',justifyContent:'space-between',alignItems:'center',marginBottom:'18px',flexWrap:'wrap',gap:'8px'}});
    const backBtn=btn('← 返回列表',false);backBtn.style.fontSize='11px';backBtn.onclick=()=>{S.selCase=null;render();};
    const actRow=div({style:{display:'flex',gap:'6px',alignItems:'center',flexWrap:'wrap'}});
    const starBtn=btn(c.starred?'★':'☆',false,c.starred?'var(--amber)':'var(--text-2)');starBtn.style.cssText='padding:5px 10px;font-size:13px';
    starBtn.title=c.starred?'取消收藏':'收藏';
    starBtn.onclick=()=>{const idx=cases.findIndex(x=>x.id===c.id);if(idx>=0){cases[idx].starred=!cases[idx].starred;S.selCase=cases[idx];ls.set(LS.cases,cases);render();}};
    const editBtn=btn('✏ 编辑',false,'var(--blue)');editBtn.style.fontSize='11px';
    editBtn.onclick=()=>{checkAdmin(()=>{S.addData={...c};S.addImgSrc=null;S.editingCaseId=c.id;switchTab('add',document.querySelectorAll('.tab-btn')[2]);showToast('已载入案例，修改后点保存更新');});};
    const delBtn=btn('🗑',false,'var(--red)');delBtn.style.fontSize='11px';
    delBtn.onclick=()=>{checkAdmin(()=>{showConfirm(`确定删除案例 ${c.id}？`,()=>{if(c.imgKey)imgDB.del(c.imgKey);cases=cases.filter(x=>x.id!==c.id);ls.set(LS.cases,cases);S.selCase=null;render();showToast('🗑 案例已删除');});});};
    // Grade indicator
    const gradeEl=h('span',{class:'badge '+gradeClass(c.grade),style:{fontSize:'12px',padding:'4px 12px'}},[((GRADES[c.grade]&&GRADES[c.grade].icon)||'●')+' '+c.grade]);
    actRow.appendChild(starBtn);actRow.appendChild(editBtn);actRow.appendChild(delBtn);actRow.appendChild(gradeEl);
    topRow.appendChild(backBtn);topRow.appendChild(actRow);det.appendChild(topRow);

    // ID + meta bar
    const metaBar=div({style:{background:'var(--surface-3)',border:'1px solid var(--border)',borderRadius:'8px',padding:'12px 14px',marginBottom:'16px',display:'flex',gap:'16px',alignItems:'center',flexWrap:'wrap'}});
    metaBar.appendChild(h('span',{style:{fontFamily:'var(--font-mono)',fontSize:'15px',fontWeight:'700',color:'var(--blue)'}},[c.id]));
    metaBar.appendChild(mkTag(c.product,'var(--blue)'));
    if(c.customer)metaBar.appendChild(mkTag(c.customer,'var(--cyan)'));
    metaBar.appendChild(h('span',{style:{marginLeft:'auto',fontSize:'11px',color:'var(--text-2)',fontFamily:'var(--font-mono)'}},[c.date]));
    metaBar.appendChild(h('span',{style:{fontSize:'11px',color:'var(--text-2)'}},[c.operator]));
    det.appendChild(metaBar);

    const grid=div({class:'grid2'});
    const gl=div({style:{display:'flex',flexDirection:'column',gap:'12px'}});
    // Defects
    const dm=div({class:'info-row'});dm.appendChild(div({class:'info-label'},['缺陷类型']));const dw=div({});c.defects.forEach(d=>dw.appendChild(mkTag(d,defects[d]||'#888')));dm.appendChild(dw);gl.appendChild(dm);
    // Process
    const pm=div({class:'info-row'});pm.appendChild(div({class:'info-label'},['修复工序']));pm.appendChild(div({class:'info-value'},[c.process]));gl.appendChild(pm);
    // Params
    const parM=div({class:'info-row'});parM.appendChild(div({class:'info-label'},['关键参数']));parM.appendChild(div({class:'info-mono'},[c.params||'—']));gl.appendChild(parM);
    grid.appendChild(gl);

    const gr=div({style:{display:'flex',flexDirection:'column',gap:'12px'}});
    const descM=div({class:'info-row'});descM.appendChild(div({class:'info-label'},['问题描述']));descM.appendChild(div({class:'info-value',style:{lineHeight:'1.8'}},[c.desc]));gr.appendChild(descM);
    // Stats row
    const stats=div({style:{display:'flex',gap:'10px'}});
    const resBox=div({class:'stat-box',style:{flex:'1'}});
    resBox.appendChild(div({class:'stat-num',style:{color:c.result==='良品'?'var(--green)':'var(--red)',fontSize:'18px'}},[c.result]));
    resBox.appendChild(div({class:'stat-label'},['最终结果']));
    const rwBox=div({class:'stat-box',style:{flex:'1'}});
    rwBox.appendChild(div({class:'stat-num',style:{color:c.rework>0?'var(--amber)':'var(--green)',fontSize:'18px'}},[c.rework+'次']));
    rwBox.appendChild(div({class:'stat-label'},['返工次数']));
    stats.appendChild(resBox);stats.appendChild(rwBox);gr.appendChild(stats);
    // Image
    if(c.imgKey||c.imgB64){
      const imgBox=div({class:'info-row'});imgBox.appendChild(div({class:'info-label'},['现场图片']));
      const detailImg=h('img',{src:'',class:'zoomable',style:{width:'100%',maxHeight:'200px',objectFit:'contain',borderRadius:'8px',display:'block',background:'var(--surface-3)',border:'1px solid var(--border)'},title:'点击放大'});
      detailImg.src='data:image/gif;base64,R0lGODlhAQABAAD/ACwAAAAAAQABAAACADs=';
      if(c.imgKey){getImgUrl(c.imgKey).then(url=>{if(url){detailImg.src=url;detailImg.onclick=()=>openLightbox(url);}});}
      else if(c.imgB64&&c.imgMime){const src=`data:${c.imgMime};base64,${c.imgB64}`;detailImg.src=src;detailImg.onclick=()=>openLightbox(src);}
      imgBox.appendChild(detailImg);
      const useBtn=btn('📷 用此图片进行 AI 判级分析',false,'var(--cyan)');useBtn.style.cssText='width:100%;margin-top:8px;font-size:11px;padding:8px';
      useBtn.onclick=async()=>{const url=c.imgKey?await getImgUrl(c.imgKey):(c.imgB64?`data:${c.imgMime};base64,${c.imgB64}`:null);if(!url){showToast('⚠ 图片加载失败');return;}S.imgSrc=url;S.imgB64=url.split(',')[1];S.imgMime='image/jpeg';S.product=c.product;S.imgMode=true;switchTab('judge',document.querySelectorAll('.tab-btn')[0]);};
      imgBox.appendChild(useBtn);gr.appendChild(imgBox);
    }
    grid.appendChild(gr);det.appendChild(grid);content.appendChild(det);
  }else{
    filtered.forEach(c=>{
      const gc=(GRADES[c.grade]&&GRADES[c.grade].color)||'#888';
      const cc=div({class:'case-card',style:{borderLeft:`3px solid ${gc}`}});
      const topRow=div({style:{display:'flex',justifyContent:'space-between',alignItems:'center',marginBottom:'8px'}});
      const tl=div({style:{display:'flex',gap:'6px',alignItems:'center',flexWrap:'wrap'}});
      if(c.starred)tl.appendChild(h('span',{style:{color:'var(--amber)',fontSize:'13px'}},['★']));
      tl.appendChild(h('span',{style:{color:'var(--blue)',fontSize:'12px',fontWeight:'700',fontFamily:'var(--font-mono)'}},[c.id]));
      tl.appendChild(mkTag(c.product,'var(--blue)'));
      if(c.customer)tl.appendChild(mkTag(c.customer,'var(--cyan)'));
      const tr=div({style:{display:'flex',gap:'6px',alignItems:'center',flexShrink:'0'}});
      tr.appendChild(h('span',{style:{fontSize:'10px',color:'var(--text-2)',fontFamily:'var(--font-mono)'}},[c.date]));
      const gb=h('span',{class:'badge '+gradeClass(c.grade),style:{background:'transparent',fontSize:'10px'}},[c.grade]);tr.appendChild(gb);
      const resB=h('span',{class:'badge',style:{background:c.result==='良品'?'rgba(16,185,138,.15)':'rgba(232,80,58,.15)',color:c.result==='良品'?'var(--green)':'var(--red)',border:`1px solid ${c.result==='良品'?'rgba(16,185,138,.3)':'rgba(232,80,58,.3)'}`,fontSize:'10px',fontWeight:'600'}},[c.result]);tr.appendChild(resB);
      const cardDelBtn=btn('×',false,'var(--red)');cardDelBtn.style.cssText='padding:2px 7px;font-size:12px;opacity:.6;border-color:transparent';
      cardDelBtn.onclick=e=>{e.stopPropagation();checkAdmin(()=>{showConfirm(`确定删除案例 ${c.id}？`,()=>{if(c.imgKey)imgDB.del(c.imgKey);cases=cases.filter(x=>x.id!==c.id);ls.set(LS.cases,cases);render();showToast('🗑 案例已删除');});});};
      tr.appendChild(cardDelBtn);
      topRow.appendChild(tl);topRow.appendChild(tr);cc.appendChild(topRow);
      if(c.imgKey||c.imgB64){
        const imgRow=div({style:{display:'flex',gap:'12px',alignItems:'flex-start'}});
        const thumb=h('img',{src:'',class:'img-thumb zoomable',title:'点击放大'});
        thumb.src='data:image/gif;base64,R0lGODlhAQABAAD/ACwAAAAAAQABAAACADs=';
        if(c.imgKey){getImgUrl(c.imgKey).then(url=>{if(url){thumb.src=url;thumb.onclick=e=>{e.stopPropagation();openLightbox(url);}}});}
        else if(c.imgB64&&c.imgMime){const src=`data:${c.imgMime};base64,${c.imgB64}`;thumb.src=src;thumb.onclick=e=>{e.stopPropagation();openLightbox(src);};}
        imgRow.appendChild(thumb);
        const txtSide=div({style:{flex:'1',minWidth:'0'}});
        const dRow=div({style:{marginBottom:'5px'}});c.defects.forEach(d=>dRow.appendChild(mkTag(d,defects[d]||'#888')));txtSide.appendChild(dRow);
        txtSide.appendChild(h('div',{style:{fontSize:'11px',color:'var(--text-2)',lineHeight:'1.5',overflow:'hidden',textOverflow:'ellipsis',display:'-webkit-box',WebkitLineClamp:'2',WebkitBoxOrient:'vertical'}},[c.desc]));
        imgRow.appendChild(txtSide);cc.appendChild(imgRow);
      }else{
        const dRow=div({style:{marginBottom:'6px'}});c.defects.forEach(d=>dRow.appendChild(mkTag(d,defects[d]||'#888')));cc.appendChild(dRow);
        cc.appendChild(h('div',{style:{fontSize:'11px',color:'var(--text-2)',lineHeight:'1.5',overflow:'hidden',textOverflow:'ellipsis',display:'-webkit-box',WebkitLineClamp:'2',WebkitBoxOrient:'vertical'}},[c.desc]));
      }
      cc.onclick=()=>{S.selCase=c;render();};
      content.appendChild(cc);
    });
    if(!filtered.length){
      const empty=div({class:'card',style:{textAlign:'center',padding:'48px 20px',color:'var(--text-3)'}});
      empty.innerHTML='<div style="font-size:32px;margin-bottom:12px;opacity:.3">◎</div><div>暂无匹配案例</div>';
      content.appendChild(empty);
    }
  }
  wrap.appendChild(content);
  const libContainer=div({});
  libContainer.appendChild(searchWrap);libContainer.appendChild(wrap);
  return libContainer;
}

// ── Add Tab ───────────────────────────────────────────────────
function renderAdd(){
  const wrap=div({style:{maxWidth:'680px'}});
  const card2=div({class:'card'});
  // Header with edit indicator
  const titleRow=div({style:{display:'flex',justifyContent:'space-between',alignItems:'center',marginBottom:'18px'}});
  titleRow.appendChild(div({class:'sec-title',style:{marginBottom:'0',flex:'1'}},[S.editingCaseId?`✏ 编辑案例 ${S.editingCaseId}`:'录入新案例']));
  card2.appendChild(titleRow);
  const ad=S.addData;

  // Product + Grade in 2-col
  const pg=div({style:{display:'grid',gridTemplateColumns:'1fr 1fr',gap:'16px',marginBottom:'16px'}});
  const pSec=div({});
  pSec.appendChild(div({class:'info-label',style:{marginBottom:'7px'}},['产品型号 *']));
  const pRow=div({class:'flex-wrap',style:{gap:'6px'}});
  products.forEach(p=>{const b=btn(p.name,ad.product===p.id);b.style.fontFamily='var(--font-mono)';b.onclick=()=>{ad.product=p.id;ad.customer='';render();};pRow.appendChild(b);});
  pSec.appendChild(pRow);pg.appendChild(pSec);
  const gSec=div({});
  gSec.appendChild(div({class:'info-label',style:{marginBottom:'7px'}},['判定等级 *']));
  const gRow=div({class:'flex-wrap',style:{gap:'6px'}});
  Object.entries(GRADES).forEach(([g,{color}])=>{
    const b=btn((GRADES[g].icon||'')+' '+g,ad.grade===g,color);
    b.onclick=()=>{ad.grade=g;render();};gRow.appendChild(b);
  });
  gSec.appendChild(gRow);pg.appendChild(gSec);card2.appendChild(pg);

  // Customer
  const addP=products.find(p=>p.id===ad.product);
  if(addP&&addP.customers.length){
    const cSec=div({style:{marginBottom:'14px'}});
    cSec.appendChild(div({class:'info-label',style:{marginBottom:'7px'}},['客户型号（可选）']));
    const cRow=div({class:'flex-wrap',style:{gap:'6px'}});
    addP.customers.forEach(c=>{const b=btn(c,ad.customer===c,'var(--cyan)');b.onclick=()=>{ad.customer=ad.customer===c?'':c;render();};cRow.appendChild(b);});
    cSec.appendChild(cRow);card2.appendChild(cSec);
  }

  // Defects
  const dSec=div({style:{marginBottom:'14px'}});
  dSec.appendChild(div({class:'info-label',style:{marginBottom:'7px'}},['缺陷类型 *（可多选）']));
  const dRow=div({class:'flex-wrap',style:{gap:'6px'}});
  Object.entries(defects).forEach(([d,c])=>{const b=btn(d,ad.defects.includes(d),c);b.onclick=()=>{ad.defects=(Array.isArray(ad.defects)&&ad.defects.includes(d))?(ad.defects.filter(x=>x!==d)):[...(Array.isArray(ad.defects)?ad.defects:[]),d];render();};dRow.appendChild(b);});
  dSec.appendChild(dRow);card2.appendChild(dSec);

  // Text fields
  [['问题描述','desc','描述缺陷位置、尺寸、严重程度...'],
   ['修复工序路径','process','如：喷砂→整形→阳极氧化→研磨'],
   ['关键参数记录','params','如：阳极氧化膜厚52μm，喷砂压力0.3MPa'],
   ['操作员','operator','如：张三（高级）']].forEach(([label,key,ph])=>{
    const s=div({style:{marginBottom:'12px'}});
    s.appendChild(div({class:'info-label',style:{marginBottom:'6px'}},[label]));
    s.appendChild(inp(ph,ad[key],e=>ad[key]=e.target.value));card2.appendChild(s);
  });

  // Result
  const rSec=div({style:{marginBottom:'16px'}});
  rSec.appendChild(div({class:'info-label',style:{marginBottom:'7px'}},['最终结果']));
  const rRow=div({style:{display:'flex',gap:'8px'}});
  [['良品','var(--green)'],['不良-返修','var(--amber)'],['报废','var(--red)']].forEach(([r,c])=>{const b=btn(r,ad.result===r,c);b.onclick=()=>{ad.result=r;render();};rRow.appendChild(b);});
  rSec.appendChild(rRow);card2.appendChild(rSec);

  // Image upload
  const imgSec=div({style:{marginBottom:'16px'}});
  imgSec.appendChild(div({class:'info-label',style:{marginBottom:'7px'}},['现场图片（可选）']));
  if(!S.addImgSrc){
    const dz=div({class:'drop-zone',style:{padding:'20px',borderRadius:'8px'}});
    dz.innerHTML='<div style="font-size:24px;margin-bottom:6px;opacity:.6">📷</div><div style="font-size:12px;color:var(--text-2)">点击上传来件图片</div><div style="font-size:11px;color:var(--text-3);margin-top:3px">JPG · PNG · WEBP</div>';
    const fi=makeFileInput(async f=>{try{showToast('⏳ 处理图片中...',1000);const r=await processImage(f);ad.imgMime=r.mime;ad.imgB64=r.b64;ad.imgKey=r.imgKey;S.addImgSrc=imgCache[r.imgKey]||`data:${r.mime};base64,${r.b64}`;}catch(e){showToast('⚠ 图片读取失败');}render();});
    dz.onclick=()=>fi.click();imgSec.appendChild(dz);
  }else{
    const addPrev=h('img',{src:S.addImgSrc,class:'zoomable',style:{width:'100%',maxHeight:'180px',objectFit:'contain',borderRadius:'8px',display:'block',marginBottom:'8px',border:'1px solid var(--border)'},title:'点击放大'});
    addPrev.onclick=()=>openLightbox(S.addImgSrc);imgSec.appendChild(addPrev);
    const ir=div({style:{display:'flex',gap:'8px'}});
    const reBtn=btn('🔄 重新上传',false);reBtn.style.cssText='flex:1;font-size:11px';
    const clBtn=btn('✕ 删除图片',false,'var(--red)');clBtn.style.cssText='flex:1;font-size:11px';
    const fi=makeFileInput(async f=>{try{showToast('⏳ 处理图片中...',1000);const r=await processImage(f);ad.imgMime=r.mime;ad.imgB64=r.b64;ad.imgKey=r.imgKey;S.addImgSrc=imgCache[r.imgKey]||`data:${r.mime};base64,${r.b64}`;}catch(e){showToast('⚠ 图片读取失败');}render();});
    reBtn.onclick=()=>fi.click();clBtn.onclick=()=>{if(ad.imgKey)imgDB.del(ad.imgKey);S.addImgSrc=null;ad.imgB64=null;ad.imgMime=null;ad.imgKey=null;render();};
    ir.appendChild(reBtn);ir.appendChild(clBtn);imgSec.appendChild(ir);
    imgSec.appendChild(div({style:{marginTop:'8px',padding:'6px 10px',background:'rgba(6,194,184,.08)',border:'1px solid rgba(6,194,184,.2)',borderRadius:'6px',fontSize:'11px',color:'var(--cyan)'}},['✓ 图片已附加，保存后可供识别分析使用']));
  }
  card2.appendChild(imgSec);

  // Message
  if(S.addMsg){
    const isOk=S.addMsg.startsWith('✓');
    card2.appendChild(div({style:{background:isOk?'rgba(16,185,138,.08)':'rgba(232,80,58,.08)',border:`1px solid ${isOk?'rgba(16,185,138,.25)':'rgba(232,80,58,.25)'}`,borderRadius:'6px',padding:'9px 12px',marginBottom:'12px',fontSize:'12px',color:isOk?'var(--green)':'var(--red)'}},[S.addMsg]));
  }

  // Save button
  const saveBtn=h('button',{type:'button',class:'btn-prim'},[S.editingCaseId?'✓  保存修改':'＋  保存到案例库']);
  saveBtn.onclick=()=>{
    if(!ad.product||!ad.grade||!(Array.isArray(ad.defects)&&ad.defects.length)){S.addMsg='⚠ 请填写产品型号、缺陷类型和判定等级';render();return;}
    const baseId=`CASE-${String(cases.length+1).padStart(3,'0')}`;
    const newId=cases.find(x=>x.id===baseId)?`CASE-${Date.now().toString().slice(-6)}`:baseId;
    const{imgB64:_b,...adLight}=ad;
    if(S.editingCaseId){
      const idx=cases.findIndex(x=>x.id===S.editingCaseId);
      if(idx>=0){
        cases[idx]={...adLight,id:S.editingCaseId,rework:cases[idx].rework||0};
        ls.set(LS.cases,cases);S.editingCaseId=null;
        S.addData={product:'',customer:'',defects:[],grade:'',desc:'',process:'',params:'',operator:'',result:'良品',imgB64:null,imgMime:null,imgKey:null};
        S.addImgSrc=null;S.addMsg='✓ 案例已更新';render();setTimeout(()=>{S.addMsg='';render();},3000);return;
      }
    }
    const newC={...adLight,id:newId,date:new Date().toISOString().split('T')[0],rework:0};
    cases.push(newC);ls.set(LS.cases,cases);
    if(cases.length%50===0)setTimeout(()=>showToast('📦 已积累'+cases.length+'条案例，建议备份！',4000),1000);
    S.addData={product:'',customer:'',defects:[],grade:'',desc:'',process:'',params:'',operator:'',result:'良品',imgB64:null,imgMime:null,imgKey:null};
    S.addImgSrc=null;S.addMsg='✓ 案例已保存';render();setTimeout(()=>{S.addMsg='';render();},3000);
  };
  card2.appendChild(saveBtn);
  if(S.editingCaseId){
    const cancelEdit=btn('取消编辑',false,'var(--text-2)');cancelEdit.style.cssText='width:100%;padding:10px;margin-top:8px';
    cancelEdit.onclick=()=>{S.editingCaseId=null;S.addData={product:'',customer:'',defects:[],grade:'',desc:'',process:'',params:'',operator:'',result:'良品',imgB64:null,imgMime:null,imgKey:null};S.addImgSrc=null;render();};
    card2.appendChild(cancelEdit);
  }
  wrap.appendChild(card2);

  // Grade reference card
  const refCard=div({class:'card',style:{marginTop:'14px'}});
  refCard.appendChild(div({class:'sec-title'},['等级参考标准']));
  Object.entries(GRADES).forEach(([g,{color,cls,desc}])=>{
    const row=div({style:{display:'flex',alignItems:'flex-start',gap:'12px',padding:'9px 0',borderBottom:'1px solid var(--border)'}});
    const gb=h('span',{class:'badge '+cls,style:{minWidth:'46px',textAlign:'center',background:'transparent',flexShrink:'0',fontSize:'12px'}},[(GRADES[g].icon)+' '+g]);
    row.appendChild(gb);row.appendChild(h('span',{style:{fontSize:'12px',color:'var(--text-2)',lineHeight:'1.6'}},[desc]));
    refCard.appendChild(row);
  });
  wrap.appendChild(refCard);return wrap;
}

// ── Analytics Tab ─────────────────────────────────────────────
function renderAnalytics(){
  const wrap=document.createElement('div');
  wrap.style.cssText='display:flex;flex-direction:column;gap:16px';
  const period=S.analyticsPeriod||'all';
  const now=new Date();
  function filterByPeriod(list){
    if(period==='all')return list;
    const days=period==='30'?30:period==='90'?90:180;
    const cutoff=new Date(now-days*86400000);
    return list.filter(c=>new Date(c.date)>=cutoff);
  }
  const filtered=filterByPeriod(cases);
  // Summary stats
  const total=filtered.length,sC=filtered.filter(c=>c.grade==='S级').length,rC=filtered.filter(c=>c.rework>0).length,scC=filtered.filter(c=>c.grade==='报废').length;
  const statsRow=document.createElement('div');statsRow.style.cssText='display:grid;grid-template-columns:repeat(4,1fr);gap:12px';
  [{n:total,l:'分析案例',c:'#1a6ed8'},{n:sC,l:'S级疑难件',c:'#e85d3a'},{n:rC,l:'返工件',c:'#d4ac0d'},{n:scC,l:'报废件',c:'#636e72'}].forEach(function(item){
    const s=document.createElement('div');s.className='card';s.style.textAlign='center';
    const num=document.createElement('div');num.style.cssText='font-size:28px;font-weight:bold;color:'+item.c;num.textContent=String(item.n);
    const lbl=document.createElement('div');lbl.style.cssText='font-size:10px;color:#4a7ab5;margin-top:3px;letter-spacing:1px';lbl.textContent=item.l;
    s.appendChild(num);s.appendChild(lbl);
    if(total>0){const b=document.createElement('div');b.style.cssText='margin-top:8px;height:3px;border-radius:2px;background:#1a2e4a;overflow:hidden';const f=document.createElement('div');f.style.cssText='height:100%;border-radius:2px;background:'+item.c+';width:0%;transition:width .6s ease';b.appendChild(f);s.appendChild(b);setTimeout(function(){f.style.width=Math.round(item.n/total*100)+'%';},50);}
    statsRow.appendChild(s);
  });
  wrap.appendChild(statsRow);
  // Period filter
  const pfCard=document.createElement('div');pfCard.className='card';pfCard.style.padding='12px 16px';
  const pfRow=document.createElement('div');pfRow.style.cssText='display:flex;gap:8px;align-items:center;flex-wrap:wrap';
  const lbl=document.createElement('span');lbl.style.cssText='font-size:11px;color:#4a7ab5;letter-spacing:1px';lbl.textContent='统计区间：';pfRow.appendChild(lbl);
  [['all','全部'],['30','近30天'],['90','近90天'],['180','近半年']].forEach(function(pf){
    const b=btn(pf[1],period===pf[0]);b.onclick=function(){S.analyticsPeriod=pf[0];render();};pfRow.appendChild(b);
  });
  pfCard.appendChild(pfRow);wrap.appendChild(pfCard);
  if(!filtered.length){const e=document.createElement('div');e.className='card';e.style.cssText='text-align:center;padding:48px 20px;color:#2a4060';e.innerHTML='<div style="font-size:32px;opacity:.3;margin-bottom:12px">📊</div><div>该区间暂无案例数据</div>';wrap.appendChild(e);return wrap;}
  const grid2=document.createElement('div');grid2.className='grid2';
  // ── Pareto ──
  const paretoCard=document.createElement('div');paretoCard.className='card';
  const ptitle=document.createElement('div');ptitle.className='sec-title';ptitle.textContent='不良 Top10 Pareto 分析';paretoCard.appendChild(ptitle);
  const defCount={};
  filtered.forEach(c=>(Array.isArray(c.defects)?c.defects:[]).forEach(d=>{defCount[d]=(defCount[d]||0)+1;}));
  const sorted=Object.entries(defCount).sort((a,b)=>b[1]-a[1]).slice(0,10);
  const totalDefs=sorted.reduce((s,x)=>s+x[1],0)||1;
  const maxBar=(sorted[0]&&sorted[0][1])||1;
  const svgW=480,svgH=220,pL=44,pR=50,pT=14,pB=48,cW=svgW-pL-pR,cH=svgH-pT-pB;
  const bW=Math.max(12,Math.floor(cW/Math.max(sorted.length,1))-4),gap2=(cW-bW*sorted.length)/(sorted.length+1);
  let svg='<svg viewBox="0 0 '+svgW+' '+svgH+'" style="width:100%;overflow:visible">';
  [0,25,50,75,100].forEach(function(pct){const y=pT+cH-(pct/100)*cH;svg+='<line x1="'+pL+'" y1="'+y+'" x2="'+(pL+cW)+'" y2="'+y+'" stroke="#1a2e4a" stroke-width="1"/><text x="'+(pL-4)+'" y="'+(y+4)+'" text-anchor="end" fill="#4a7ab5" font-size="9">'+pct+'%</text>';});
  [0,1,2,3,4].forEach(function(i){const y=pT+cH-(i/4)*cH;svg+='<text x="'+(pL+cW+4)+'" y="'+(y+4)+'" fill="#4a7ab5" font-size="9">'+Math.round(maxBar*i/4)+'</text>';});
  let cum=0;const lpts=[];
  sorted.forEach(function(item,i){
    const name=item[0],count=item[1];
    const x=pL+gap2+(bW+gap2)*i,bH2=(count/maxBar)*cH,y=pT+cH-bH2;
    const color=defects[name]||'#1a6ed8';
    svg+='<rect x="'+x+'" y="'+y+'" width="'+bW+'" height="'+bH2+'" rx="2" fill="'+color+'" fill-opacity="0.78"/>';
    svg+='<text x="'+(x+bW/2)+'" y="'+(y-4)+'" text-anchor="middle" fill="'+color+'" font-size="9" font-weight="600">'+count+'</text>';
    const lx=x+bW/2,ly=pT+cH+12,sn=name.length>4?name.slice(0,4)+'…':name;
    svg+='<text transform="translate('+lx+','+ly+') rotate(30)" text-anchor="start" fill="#8aabcc" font-size="9">'+sn+'</text>';
    cum+=count/totalDefs*100;lpts.push([x+bW/2,pT+cH-(cum/100)*cH,cum]);
  });
  const y80=pT+cH-0.8*cH;
  svg+='<line x1="'+pL+'" y1="'+y80+'" x2="'+(pL+cW)+'" y2="'+y80+'" stroke="#d4ac0d" stroke-width="1" stroke-dasharray="4,3" opacity="0.7"/>';
  svg+='<text x="'+(pL+cW-2)+'" y="'+(y80-4)+'" text-anchor="end" fill="#d4ac0d" font-size="9">80%</text>';
  if(lpts.length>1){
    svg+='<polyline points="'+lpts.map(function(p){return p[0]+','+p[1];}).join(' ')+'" fill="none" stroke="#0d9e8a" stroke-width="1.5"/>';
    lpts.forEach(function(p,li){svg+='<circle cx="'+p[0]+'" cy="'+p[1]+'" r="3" fill="#0d9e8a"/>';if(p[2]<=82||li===0)svg+='<text x="'+p[0]+'" y="'+(p[1]-6)+'" text-anchor="middle" fill="#0d9e8a" font-size="8">'+Math.round(p[2])+'%</text>';});
  }
  svg+='<line x1="'+pL+'" y1="'+pT+'" x2="'+pL+'" y2="'+(pT+cH)+'" stroke="#1e3a5f" stroke-width="1.5"/>';
  svg+='<line x1="'+pL+'" y1="'+(pT+cH)+'" x2="'+(pL+cW)+'" y2="'+(pT+cH)+'" stroke="#1e3a5f" stroke-width="1.5"/>';
  svg+='</svg>';
  const svgDiv=document.createElement('div');svgDiv.style.cssText='margin-top:8px;overflow-x:auto';svgDiv.innerHTML=svg;paretoCard.appendChild(svgDiv);
  // Pareto chips
  const tbl=document.createElement('div');tbl.style.cssText='margin-top:14px;display:grid;grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:8px';
  let cumT=0;
  sorted.forEach(function(item){
    const name=item[0],count=item[1];
    cumT+=count;const pct=Math.round(count/totalDefs*100),cumP=Math.round(cumT/totalDefs*100);
    const color=defects[name]||'#1a6ed8';
    const chip=document.createElement('div');chip.style.cssText='background:#0a1220;border:1px solid '+color+'33;border-left:3px solid '+color+';border-radius:6px;padding:8px 10px';
    chip.innerHTML='<div style="font-size:12px;color:'+color+';font-weight:600;margin-bottom:3px">'+name+'</div><div style="display:flex;justify-content:space-between;font-size:11px;color:#4a7ab5"><span>'+count+'次 ('+pct+'%)</span><span>累计'+cumP+'%</span></div>';
    tbl.appendChild(chip);
  });
  paretoCard.appendChild(tbl);grid2.appendChild(paretoCard);
  // ── Team Comparison ──
  const teamCard=document.createElement('div');teamCard.className='card';
  const ttitle=document.createElement('div');ttitle.className='sec-title';ttitle.textContent='班组对比（操作员 · 等级分布）';teamCard.appendChild(ttitle);
  const opMap={};
  filtered.forEach(function(c){const op=c.operator||'未记录';if(!opMap[op])opMap[op]={name:op,total:0,S:0,A:0,B:0,废:0,良:0,rw:0};opMap[op].total++;if(c.grade==='S级')opMap[op].S++;else if(c.grade==='A级')opMap[op].A++;else if(c.grade==='B级')opMap[op].B++;else opMap[op]['废']++;if(c.result==='良品')opMap[op].良++;if(c.rework>0)opMap[op].rw+=c.rework;});
  const ops=Object.values(opMap).sort((a,b)=>b.total-a.total).slice(0,8);
  const maxT=ops.length?ops[0].total:1;
  if(!ops.length){const e=document.createElement('div');e.style.cssText='color:#2a4060;font-size:12px;padding:20px 0;text-align:center';e.textContent='暂无数据';teamCard.appendChild(e);}
  else ops.forEach(function(op){
    const row=document.createElement('div');row.style.cssText='margin-bottom:14px;padding-bottom:14px;border-bottom:1px solid #1a2e4a';
    const top=document.createElement('div');top.style.cssText='display:flex;justify-content:space-between;align-items:center;margin-bottom:6px;flex-wrap:wrap;gap:4px';
    const nm=document.createElement('span');nm.style.cssText='font-size:12px;font-weight:600;color:#e0e6f0';nm.textContent=op.name;
    const st=document.createElement('div');st.style.cssText='display:flex;gap:8px;font-size:11px;flex-wrap:wrap';
    st.innerHTML='<span style="color:#4a7ab5">'+op.total+'件</span><span style="color:#2ecc71">'+Math.round(op.良/op.total*100)+'%良品</span>'+(op.rw>0?'<span style="color:#d4ac0d">返工'+op.rw+'次</span>':'')+(op['废']>0?'<span style="color:#636e72">报废'+op['废']+'件</span>':'');
    top.appendChild(nm);top.appendChild(st);row.appendChild(top);
    const track=document.createElement('div');track.style.cssText='height:10px;border-radius:5px;background:#0a1220;overflow:hidden;display:flex';
    [{g:'S',c:'#e85d3a'},{g:'A',c:'#d4ac0d'},{g:'B',c:'#2ecc71'},{g:'废',c:'#636e72'}].forEach(function(item){
      const cnt=op[item.g]||0;if(!cnt)return;
      const seg=document.createElement('div');seg.style.cssText='height:100%;background:'+item.c+';width:0%;transition:width .6s ease';seg.title=item.g+'级: '+cnt+'件';track.appendChild(seg);setTimeout(function(){seg.style.width=(cnt/maxT*100)+'%';},80);
    });
    row.appendChild(track);
    const chips=document.createElement('div');chips.style.cssText='display:flex;gap:5px;margin-top:6px;flex-wrap:wrap';
    [{g:'S级',c:'#e85d3a',v:op.S},{g:'A级',c:'#d4ac0d',v:op.A},{g:'B级',c:'#2ecc71',v:op.B},{g:'报废',c:'#636e72',v:op['废']}].filter(x=>x.v>0).forEach(function(item){
      const chip=document.createElement('span');chip.style.cssText='background:'+item.c+'18;border:1px solid '+item.c+'44;border-radius:4px;padding:1px 7px;font-size:10px;color:'+item.c;chip.textContent=item.g+' ×'+item.v;chips.appendChild(chip);
    });
    row.appendChild(chips);teamCard.appendChild(row);
  });
  grid2.appendChild(teamCard);wrap.appendChild(grid2);
  // ── Grade Donut ──
  const distCard=document.createElement('div');distCard.className='card';
  const dtitle=document.createElement('div');dtitle.className='sec-title';dtitle.textContent='等级分布 & 产品排行';distCard.appendChild(dtitle);
  const distGrid=document.createElement('div');distGrid.style.cssText='display:grid;grid-template-columns:180px 1fr;gap:20px;align-items:start';
  const gC={'S级':0,'A级':0,'B级':0,'报废':0},gCol={'S级':'#e85d3a','A级':'#d4ac0d','B级':'#2ecc71','报废':'#636e72'};
  filtered.forEach(c=>{if(gC[c.grade]!==undefined)gC[c.grade]++;});
  const tot2=Object.values(gC).reduce((a,b)=>a+b,0)||1;
  let cumA=-Math.PI/2,dSvg='<svg viewBox="0 0 200 200" width="160" height="160">';
  Object.entries(gC).filter(([,v])=>v>0).forEach(function(entry){
    const g=entry[0],v=entry[1];
    const angle=(v/tot2)*2*Math.PI,x1=100+70*Math.cos(cumA),y1=100+70*Math.sin(cumA);cumA+=angle;
    const x2=100+70*Math.cos(cumA),y2=100+70*Math.sin(cumA);
    dSvg+='<path d="M100,100 L'+x1+','+y1+' A70,70 0 '+(angle>Math.PI?1:0)+',1 '+x2+','+y2+' Z" fill="'+gCol[g]+'" fill-opacity="0.82"/>';
  });
  dSvg+='<circle cx="100" cy="100" r="46" fill="#0f1624"/>';
  dSvg+='<text x="100" y="96" text-anchor="middle" fill="#e0e6f0" font-size="22" font-weight="bold">'+tot2+'</text>';
  dSvg+='<text x="100" y="113" text-anchor="middle" fill="#4a7ab5" font-size="9">案例总数</text></svg>';
  const donutEl=document.createElement('div');donutEl.innerHTML=dSvg;distGrid.appendChild(donutEl);
  const legCol=document.createElement('div');legCol.style.cssText='display:flex;flex-direction:column;gap:8px';
  Object.entries(gC).forEach(function(entry){
    const g=entry[0],v=entry[1];
    const row=document.createElement('div');row.style.cssText='display:flex;align-items:center;gap:10px';
    const dot=document.createElement('div');dot.style.cssText='width:10px;height:10px;border-radius:50%;background:'+gCol[g]+';flex-shrink:0';
    const lb=document.createElement('span');lb.style.cssText='flex:1;font-size:12px;color:#8aabcc';lb.textContent=g;
    const cnt=document.createElement('span');cnt.style.cssText='font-size:12px;color:'+gCol[g]+';font-weight:bold';cnt.textContent=v+'件 ('+Math.round(v/tot2*100)+'%)';
    row.appendChild(dot);row.appendChild(lb);row.appendChild(cnt);legCol.appendChild(row);
  });
  const pRankTitle=document.createElement('div');pRankTitle.style.cssText='margin-top:10px;padding-top:8px;border-top:1px solid #1a2e4a;font-size:10px;color:#4a7ab5;letter-spacing:1.5px';pRankTitle.textContent='产品不良排行';legCol.appendChild(pRankTitle);
  const pCount={};filtered.forEach(c=>{pCount[c.product]=(pCount[c.product]||0)+1;});const maxP=Math.max.apply(null,Object.values(pCount).concat([1]));
  Object.entries(pCount).sort((a,b)=>b[1]-a[1]).slice(0,5).forEach(function(entry,i){
    const prod=entry[0],cnt2=entry[1];
    const r=document.createElement('div');r.style.marginBottom='6px';
    const rt=document.createElement('div');rt.style.cssText='display:flex;justify-content:space-between;margin-bottom:3px';
    const l=document.createElement('span');l.style.cssText='font-size:11px;color:#e0e6f0';l.textContent=(i+1)+'. '+prod;
    const r2=document.createElement('span');r2.style.cssText='font-size:11px;color:#1a6ed8';r2.textContent=cnt2+'件';
    rt.appendChild(l);rt.appendChild(r2);r.appendChild(rt);
    const bg=document.createElement('div');bg.style.cssText='height:5px;border-radius:3px;background:#0a1220;overflow:hidden';
    const fill=document.createElement('div');fill.style.cssText='height:100%;border-radius:3px;background:#1a6ed8;width:0%;transition:width .5s ease';
    bg.appendChild(fill);r.appendChild(bg);legCol.appendChild(r);
    setTimeout(function(){fill.style.width=Math.round(cnt2/maxP*100)+'%';},100);
  });
  distGrid.appendChild(legCol);distCard.appendChild(distGrid);wrap.appendChild(distCard);
  return wrap;
}

// ── Init ──────────────────────────────────────────────────────
function getSimilarCases(product,selDefs){
  return cases.map(function(c){
    var sc=0;if(c.product===product)sc+=10;
    var defs=Array.isArray(c.defects)?c.defects:[];
    sc+=defs.filter(function(d){return (selDefs||[]).includes(d);}).length*5;
    if(c.result==='良品')sc+=1;
    return Object.assign({},c,{_sc:sc});
  }).filter(function(c){return c._sc>0;}).sort(function(a,b){return b._sc-a._sc;}).slice(0,6);
}
function buildCaseSummary(rel){
  return rel.map(function(c){
    var defs=Array.isArray(c.defects)?c.defects:[];
    return '['+c.id+'] 产品:'+c.product+(c.customer?' 客户:'+c.customer:'')+' 缺陷:'+defs.join('+')+' 判定:'+c.grade+' 结果:'+c.result+(c.process?' 工序:'+c.process:'')+(c.params?' 参数:'+c.params:'');
  }).join('\n');
}

// ── 服务器数据同步层 ──────────────────────────────────────────
// 检测是否运行在服务器模式（非 file:// 协议）
const SERVER_MODE = window.location.protocol !== 'file:';
const SERVER_BASE = SERVER_MODE ? (window.location.origin) : '';
let   _syncTimer  = null;
let   _lastSyncTs = 0;

// 上传图片到服务器，返回服务器 key
async function uploadImgToServer(b64, mime, caseId){
  if(!SERVER_MODE || !b64) return null;
  try{
    const res = await fetch(SERVER_BASE + '/api/img', {
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body: JSON.stringify({b64, mime, caseId: caseId||''})
    });
    const d = await res.json();
    return d.ok ? d.key : null;
  }catch(e){ return null; }
}

// 获取图片 URL（服务器模式用 HTTP URL，本地模式用 IndexedDB）
function getImgSrc(c){
  if(SERVER_MODE && c.imgKey) return SERVER_BASE + '/api/img/' + c.imgKey;
  return null; // fallback to IndexedDB via getImgUrl()
}

// 把当前数据推送到服务器
async function pushToServer(){
  if(!SERVER_MODE) return;
  try{
    await fetch(SERVER_BASE + '/api/data', {
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body: JSON.stringify({cases, products, defects, adminPwd, staffPwd, apiKey, serverAddr})
    });
  }catch(e){ console.warn('推送服务器失败:', e.message); }
}

// 从服务器拉取最新数据
async function pullFromServer(){
  if(!SERVER_MODE) return false;
  try{
    const res = await fetch(SERVER_BASE + '/api/data');
    const d   = await res.json();
    if(!d.ok) return false;
    const data = d.data;
    let changed = false;
    if(JSON.stringify(data.cases)     !== JSON.stringify(cases))    { cases=data.cases;       changed=true; }
    if(JSON.stringify(data.products)  !== JSON.stringify(products)) { products=data.products; changed=true; }
    if(JSON.stringify(data.defects)   !== JSON.stringify(defects))  { defects=data.defects;   changed=true; }
    if(data.adminPwd  !== undefined) adminPwd  = data.adminPwd;
    if(data.staffPwd  !== undefined) staffPwd  = data.staffPwd;
    if(data.apiKey    && !BUILT_IN_KEY) apiKey = data.apiKey;
    _lastSyncTs = d.ts;
    if(changed){ render(); }
    return changed;
  }catch(e){ return false; }
}

// 自动轮询（每 15 秒同步一次）
function startAutoSync(){
  if(!SERVER_MODE) return;
  if(_syncTimer) clearInterval(_syncTimer);
  _syncTimer = setInterval(function(){
    pullFromServer();
  }, 15000);
}

// 覆盖 ls.set，服务器模式下同步推送
const _origLsSet = ls.set;
ls.set = function(k, v){
  _origLsSet(k, v);
  if(SERVER_MODE){
    // 更新内存变量
    if(k===LS.cases)    cases    = v;
    if(k===LS.products) products = v;
    if(k===LS.defects)  defects  = v;
    if(k===LS.adminPwd) adminPwd = v;
    if(k===LS.staffPwd) staffPwd = v;
    if(k===LS.apiKey)   apiKey   = v;
    pushToServer();
  }
};

// ── 服务器模式图片处理 ────────────────────────────────────────
// 覆盖 getImgUrl，优先返回服务器 URL
const _origGetImgUrl = getImgUrl;
async function getImgUrl(key){
  if(SERVER_MODE && key) return SERVER_BASE + '/api/img/' + key;
  return _origGetImgUrl(key);
}

// ── 显示同步状态 ──────────────────────────────────────────────
function showSyncBadge(){
  if(!SERVER_MODE) return;
  const badge = document.getElementById('ai-status-badge');
  const syncEl = document.getElementById('sync-badge');
  if(!syncEl){
    const el = document.createElement('span');
    el.id = 'sync-badge';
    el.className = 'badge desktop-only';
    el.style.cssText = 'background:rgba(16,185,138,.15);border:1px solid rgba(16,185,138,.3);color:#10b98a';
    el.textContent = '🔗 联网模式';
    if(badge && badge.parentNode) badge.parentNode.insertBefore(el, badge.nextSibling);
  }
}

render();
applyRoleUI();

// ── 初始化（服务器模式优先从服务器加载，否则从 IndexedDB）────
(async function(){
  if(SERVER_MODE){
    // 服务器模式：直接从服务器拉取
    showToast('⏳ 正在从服务器加载数据...', 1500);
    const ok = await pullFromServer();
    if(!ok){
      // 服务器无数据时，从本地 IndexedDB 推一份上去
      await initFromDB();
      await pushToServer();
    }
    showSyncBadge();
    startAutoSync();
    showToast('✅ 已连接服务器，数据实时同步', 2000);
  } else {
    // 本地模式：从 IndexedDB 加载
    await initFromDB();
  }
})();

window.addEventListener('online',function(){render();showToast('✓ 网络已恢复');});
window.addEventListener('offline',function(){render();showToast('⚠ 网络已断开');});
window.addEventListener('beforeunload',function(){if(SERVER_MODE)pushToServer();});

</script>

<!-- Lightbox -->
<div id="lightbox" class="lightbox" style="display:none" onclick="closeLightbox()">
  <button type="button" class="lightbox-close" onclick="closeLightbox()">✕</button>
  <img id="lightbox-img" src="" alt="放大图片" onclick="event.stopPropagation()">
</div>

<!-- Install Banner (Android/Desktop) -->
<div id="install-banner" style="display:none;position:fixed;bottom:0;left:0;right:0;background:rgba(12,20,34,.96);border-top:1px solid var(--border-2);padding:14px 20px;z-index:900;align-items:center;gap:12px;box-shadow:0 -4px 20px rgba(0,0,0,.5);backdrop-filter:blur(12px)">
  <div style="flex:1">
    <div style="font-size:13px;font-weight:700;color:var(--text);font-family:var(--font-display);margin-bottom:2px">安装到手机桌面</div>
    <div style="font-size:11px;color:var(--text-2)">像 APP 一样使用，离线也可管理案例</div>
  </div>
  <button type="button" id="install-btn" style="background:linear-gradient(135deg,var(--blue),var(--cyan));border:none;color:#fff;border-radius:8px;padding:8px 18px;font-size:12px;font-weight:bold;font-family:inherit;cursor:pointer;white-space:nowrap">安装</button>
  <button type="button" id="dismiss-btn" style="background:transparent;border:1px solid var(--border-2);color:var(--text-2);border-radius:8px;padding:8px 12px;font-size:12px;font-family:inherit;cursor:pointer">✕</button>
</div>

<!-- iOS Safari hint -->
<div id="ios-hint" style="display:none;position:fixed;bottom:0;left:0;right:0;background:rgba(12,20,34,.96);border-top:1px solid var(--border-2);padding:16px 20px;z-index:900;box-shadow:0 -4px 20px rgba(0,0,0,.5);backdrop-filter:blur(12px)">
  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
    <div style="font-size:13px;font-weight:700;color:var(--text);font-family:var(--font-display)">安装到主屏幕</div>
    <button type="button" id="ios-close" style="background:transparent;border:none;color:var(--text-2);font-size:18px;cursor:pointer;padding:0 4px">✕</button>
  </div>
  <div style="font-size:12px;color:var(--text-2);line-height:1.9">
    1. 点击底部 <span style="color:var(--cyan);font-weight:600">分享按钮</span>（方框加箭头图标）<br>
    2. 找到 <span style="color:var(--cyan);font-weight:600">「添加到主屏幕」</span> 并点击<br>
    3. 点击「添加」，桌面出现图标即完成 ✓
  </div>
</div>

<script>
// ── PWA ───────────────────────────────────────────────────────
if('serviceWorker' in navigator){
  const swCode=`self.addEventListener('install',e=>{e.waitUntil(caches.open('v2').then(cache=>cache.add('/')));self.skipWaiting();});self.addEventListener('fetch',e=>{e.respondWith(fetch(e.request).catch(()=>caches.match(e.request)));});`;
  const blob=new Blob([swCode],{type:'application/javascript'});
  navigator.serviceWorker.register(URL.createObjectURL(blob)).catch(()=>{});
}
const manifest={name:'(显示-制造) 不良辅助判级系统',short_name:'不良判级',description:'半导体零部件不良辅助判级与案例管理系统',start_url:'.',display:'standalone',background_color:'#070b13',theme_color:'#070b13',orientation:'any',icons:[{src:"data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='20' fill='%23070b13'/%3E%3Crect width='100' height='100' rx='20' fill='url(%23g)'/%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0' stop-color='%231d74e8'/%3E%3Cstop offset='1' stop-color='%2306c2b8'/%3E%3C/linearGradient%3E%3C/defs%3E%3Ctext x='50' y='68' text-anchor='middle' font-size='52' fill='white'%3E%E2%AC%A1%3C/text%3E%3C/svg%3E",sizes:'192x192',type:'image/svg+xml'}]};
const mBlob=new Blob([JSON.stringify(manifest)],{type:'application/json'});
const mLink=document.createElement('link');mLink.rel='manifest';mLink.href=URL.createObjectURL(mBlob);document.head.appendChild(mLink);

let deferredPrompt=null;
const banner=document.getElementById('install-banner');
window.addEventListener('beforeinstallprompt',e=>{e.preventDefault();deferredPrompt=e;banner.style.display='flex';});
document.getElementById('install-btn').onclick=async()=>{if(!deferredPrompt)return;deferredPrompt.prompt();await deferredPrompt.userChoice;deferredPrompt=null;banner.style.display='none';};
document.getElementById('dismiss-btn').onclick=()=>{banner.style.display='none';localStorage.setItem('pwa_dismissed','1');};
const isIOS=/iPad|iPhone|iPod/.test(navigator.userAgent)&&!window.MSStream;
if(isIOS&&!window.navigator.standalone&&!localStorage.getItem('pwa_dismissed')){document.getElementById('ios-hint').style.display='block';}
document.getElementById('ios-close').onclick=()=>{document.getElementById('ios-hint').style.display='none';localStorage.setItem('pwa_dismissed','1');};
</script>
</body>
</html># studious-guide