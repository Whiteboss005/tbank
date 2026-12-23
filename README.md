<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>T BANK | Payment Platform</title>
<style>
:root{--bg:#080909;--panel:#131514;--line:#2c302c;--gold:#d9b45e;--gold2:#f2d88e;--txt:#f4f2eb;--muted:#9b9d96;--green:#65c994;--red:#f08080}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 85% -10%,#403018 0,transparent 32%),var(--bg);color:var(--txt);font:15px/1.5 Inter,system-ui,Arial,sans-serif}
.shell{max-width:1160px;margin:auto;padding:20px}.top{display:flex;justify-content:space-between;align-items:center;padding:10px 0 20px;border-bottom:1px solid var(--line)}
.brand{display:flex;align-items:center;gap:12px;font-weight:900;letter-spacing:2px}.mark{height:44px;width:44px;border:1px solid var(--gold);border-radius:13px;display:grid;place-items:center;color:#17130a;background:linear-gradient(135deg,var(--gold2),#a77a2c);font-size:22px}
.brand small{display:block;color:var(--muted);font-size:10px;letter-spacing:3px}.tag{border:1px solid #5a4827;color:var(--gold2);border-radius:99px;padding:6px 11px;font-size:10px;letter-spacing:1px}
.hidden{display:none!important}.auth{max-width:470px;margin:6vh auto}.card{background:linear-gradient(145deg,#191b19,#101211);border:1px solid var(--line);border-radius:18px;padding:22px}
.eyebrow{font-size:10px;letter-spacing:2px;color:var(--gold);font-weight:800}.h1{font-size:clamp(28px,4vw,42px);line-height:1.12;margin:8px 0}.muted{color:var(--muted)}
.field{margin:13px 0}.field label{display:block;font-size:11px;color:var(--muted);margin-bottom:6px}.field input,.field select{width:100%;background:#090b0a;border:1px solid var(--line);border-radius:9px;color:var(--txt);padding:12px;font:inherit;outline:none}
.btn{background:var(--gold);border:1px solid var(--gold);color:#17130a;padding:10px 15px;border-radius:10px;font-weight:800;cursor:pointer}
.btn.secondary{background:#211d13;color:var(--gold2);border-color:#584625}.btn.ghost{background:transparent;border-color:var(--line);color:var(--txt)}.btn.danger{background:#3a1212;color:#f08080;border-color:#5a2222}
.error{color:var(--red);font-size:12px;min-height:19px}.notice{font-size:12px;color:var(--muted);margin-top:14px}.link{color:var(--gold2);cursor:pointer;text-decoration:underline;background:none;border:0;padding:0;font:inherit}
.bonus{background:linear-gradient(135deg,#d9b45e,#f2d88e);color:#17130a;border-radius:12px;padding:12px 14px;font-weight:800;text-align:center;margin:14px 0}
.layout{display:grid;grid-template-columns:1fr 290px;gap:16px}.welcome{display:flex;align-items:center;justify-content:space-between;gap:15px;margin:28px 0 18px}
.balance{background:linear-gradient(120deg,#2b2415,#17150f 65%,#101211);border-color:#5b4827;min-height:180px}.amount{font-size:clamp(32px,5vw,46px);font-weight:800;margin:12px 0 2px}
.balanceTop{display:flex;justify-content:space-between;align-items:center}.eyeBtn{background:#211d13;border:1px solid #584625;color:var(--gold2);width:40px;height:40px;border-radius:50%;font-size:18px;cursor:pointer}
.actions{display:flex;gap:9px;flex-wrap:wrap;margin-top:20px}.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:14px}
.stat{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:16px}.stat b{display:block;font-size:19px;margin-top:5px}
.section{display:flex;justify-content:space-between;align-items:center;margin:24px 0 12px}.section h2{font-size:17px;margin:0}
.rowline{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:13px 0;border-bottom:1px solid var(--line)}.txname{font-weight:700}.txsub{font-size:11px;color:var(--muted)}.positive{color:var(--green)}.negative{color:var(--red)}
.statusBadge{font-size:10px;padding:3px 8px;border-radius:99px;font-weight:800}.st-success{background:#123a24;color:#65c994}.st-pending{background:#3a2a12;color:#f2a94e}.st-failed{background:#3a1212;color:#f08080}
.nav{display:flex;gap:7px;flex-wrap:wrap;margin:18px 0}.nav button{background:#141715;border:1px solid var(--line);color:var(--muted);padding:9px 13px;border-radius:9px;cursor:pointer}.nav button.active{color:var(--gold2);border-color:#70572b;background:#211c12}
.sideitem{display:flex;justify-content:space-between;gap:10px;padding:12px 0;border-bottom:1px solid var(--line)}.modalwrap{position:fixed;inset:0;background:#000c;display:none;place-items:center;padding:16px;z-index:10}.modalwrap.show{display:grid}
.modal{width:min(520px,100%);max-height:90vh;overflow:auto;background:#151816;border:1px solid #67522c;border-radius:18px;padding:23px}.modalactions{display:flex;gap:9px;margin-top:18px}.modalactions button{flex:1}
.receipt{background:#f7f5ef;color:#161616;border-radius:12px;padding:24px}.receiptline{display:flex;justify-content:space-between;gap:12px;padding:10px 0;border-bottom:1px dashed #ccc;font-size:13px}.receiptline b{text-align:right}
.receiptBox{background:#fff;border:1px solid #e5e0d0;border-radius:10px;padding:12px;margin:10px 0}.receiptBox h4{margin:0 0 8px 0;font-size:12px;letter-spacing:1px;color:#85651f}
.success{font-size:38px;color:#188650;text-align:center}.success.pending{color:#b7791f}.success.failed{color:#c0392b}.footer{text-align:center;color:#73766f;font-size:11px;padding:30px 0}.pill{font-size:10px;border:1px solid #514328;color:var(--gold2);padding:4px 8px;border-radius:30px}
.soundBtn{position:fixed;bottom:18px;right:18px;background:#d9b45e;color:#17130a;border:0;width:56px;height:56px;border-radius:50%;font-size:24px;cursor:pointer;z-index:20}
.beneAvatar{width:44px;height:44px;border-radius:50%;background:linear-gradient(135deg,#d9b45e,#a77a2c);color:#17130a;display:grid;place-items:center;font-weight:900;font-size:18px;flex-shrink:0}
.toggle{width:52px;height:28px;background:#333;border-radius:99px;position:relative;cursor:pointer;border:1px solid var(--line);flex-shrink:0;min-width:52px}.toggle.on{background:#65c994;border-color:#65c994}.toggle:after{content:'';position:absolute;top:3px;left:3px;width:20px;height:20px;background:#fff;border-radius:50%;transition:.2s}.toggle.on:after{left:27px}
.frozenBanner{background:#3a1212;border:1px solid #f08080;color:#f08080;padding:12px;border-radius:12px;text-align:center;font-weight:800;margin-bottom:14px}
.expireBanner{background:#3a2a12;border:1px solid #f2a94e;color:#f2a94e;padding:12px;border-radius:12px;text-align:center;font-weight:700;margin-bottom:14px}
.tierCard{border-radius:18px;padding:18px;margin-bottom:14px}.tier1{background:linear-gradient(135deg,#1a1a1a,#2a2a2a);border:1px solid #444}.tier2{background:linear-gradient(135deg,#2b2415,#4a3510,#d9b45e);border:1px solid #d9b45e;color:#fff}.tier3{background:linear-gradient(135deg,#0a1a2a,#1a0a2a,#d9b45e);border:1px solid #a78bfa;color:#fff}
.lockBadge{background:#211d13;color:#f2a94e;border:1px solid #584625;padding:3px 8px;border-radius:99px;font-size:10px;font-weight:800}
.payBox{background:#090b0a;border:1px dashed #d9b45e;border-radius:12px;padding:14px;text-align:center;margin:12px 0}
.adminBox{background:#3a1212;border:1px dashed #f08080;border-radius:12px;padding:14px;text-align:center;margin:12px 0}
@media(max-width:760px){.layout{grid-template-columns:1fr}.stats{grid-template-columns:1fr 1fr}.shell{padding:14px}.welcome{flex-direction:column;align-items:flex-start}}
@media print{body{background:white}.shell,.modalwrap{display:none!important}#printArea{display:block!important}}
</style>
</head>
<body>
<div class="shell">
<header class="top"><div class="brand"><div class="mark">T</div><div>T BANK<small>PAYMENT PLATFORM</small></div></div><span class="tag" id="topTierTag">TIER 1</span></header>

<section id="auth" class="auth"><form class="card" novalidate>
<div class="eyebrow">WELCOME TO T BANK</div><h1 class="h1">Payments, with confidence.</h1><p class="muted">Create your profile or sign in to access your payment workspace.</p>
<div class="bonus">🎁 NEW USER BONUS - Get FREE ₦100,000 on Sign Up!</div>
<div id="registerFields">
<div class="field"><label>FULL NAME</label><input id="regName" placeholder="Your full name"></div>
<div class="field"><label>USERNAME</label><input id="regUsername" placeholder="Choose a username"></div>
<div class="field"><label>LOGIN PASSWORD</label><input id="regPassword" type="password" placeholder="Min 8 characters"></div>
<div class="field"><label>4-DIGIT TRANSACTION PIN</label><input id="regTxPin" type="password" inputmode="numeric" maxlength="4" placeholder="e.g 1234"></div>
</div>
<div class="field"><label>EMAIL ADDRESS</label><input id="email" type="email" placeholder="you@example.com"></div>
<div class="field hidden" id="loginPasswordField"><label>PASSWORD</label><input id="loginPassword" type="password" placeholder="Enter your password"></div>
<div class="error" id="authError"></div>
<button class="btn" id="authSubmit" type="button" onclick="submitAuth(event)" style="width:100%">Create account - Get ₦100,000 Free</button>
<p class="notice"><span id="toggleText">Already have an account?</span> <button class="link" id="toggle" type="button" onclick="toggleAuthMode()">Sign in</button></p>
<p class="notice">Demo preview only.</p>
</form></section>

<section id="app" class="hidden">
<div class="welcome"><div><div class="eyebrow">PAYMENT WORKSPACE</div><h1 class="h1">Welcome, <span id="greeting" style="color:var(--gold2)"></span></h1></div><button class="btn ghost" id="logout">Log out</button></div>
<div id="frozenBanner" class="frozenBanner hidden">❄️ ACCOUNT FROZEN - Sending blocked. <button class="btn" style="margin-left:8px;padding:6px 12px" onclick="openModal('unfreeze')">🔓 Unfreeze Account</button></div>
<div id="expireBanner" class="expireBanner hidden">⏳ <span id="expireText"></span></div>

<div id="tierCard" class="tierCard tier1">
<div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px"><div><div class="eyebrow">YOUR ACCOUNT TIER</div><h2 id="tierTitle" style="margin:6px 0">Tier 1 - Basic</h2><p class="muted" id="tierDesc" style="margin:0">Limit ₦100,000 • 3 Beneficiaries</p><p class="notice" id="tierExpiryText" style="margin:6px 0 0 0"></p></div><div style="display:flex;gap:8px;flex-wrap:wrap"><button class="btn" id="upgradeBtn" onclick="openModal('upgrade')">⬆ Upgrade to Tier 2 - ₦5,000 / 2 Days</button><button class="btn ghost" id="downgradeBtn" onclick="switchToFree()" style="display:none">⬇ Switch to Free Plan</button></div></div>
<div style="margin-top:12px"><div style="background:#0005;border-radius:99px;height:8px;overflow:hidden"><div id="tierBar" style="width:33%;background:#d9b45e;height:100%"></div></div><p class="notice" id="tierNext">Unlock Tier 2 for more.</p></div>
</div>

<div class="nav"><button class="active" data-page="home">Overview</button><button data-page="beneficiaries">👥 Beneficiaries</button><button data-page="history">Transaction history</button><button data-page="tiers">⭐ Tiers</button><button data-page="settings">Bank settings</button><button data-page="security">Security</button></div>

<div id="homePage">
<div class="layout"><div>
<div class="card balance">
<div class="balanceTop"><div class="eyebrow">TOTAL BALANCE</div><button class="eyeBtn" id="eyeBtn" onclick="checkTierFeature('hideBalance')">👁️</button></div>
<div class="amount" id="balanceAmount">₦0.00</div><div class="muted">Available Balance • T BANK Account: <b id="balanceAcct" style="color:var(--gold2)"></b></div>
<div class="actions"><button class="btn" data-open="receive">Receive payment</button><button class="btn secondary" data-open="send">Send payment</button><button class="btn ghost" data-open="topup">+ Add Money</button><button class="btn ghost" onclick="playPaymentSound('received')">🔊 Test Sound</button></div></div>
<div class="stats"><div class="stat"><span class="muted">Total records</span><b id="totalTx">0</b></div><div class="stat"><span class="muted">Successful</span><b id="successTx">0</b></div><div class="stat"><span class="muted">Pending</span><b id="pendingTx">0</b></div><div class="stat"><span class="muted">Failed</span><b id="failedTx">0</b></div><div class="stat"><span class="muted">Beneficiaries</span><b id="beneCount">0</b></div><div class="stat"><span class="muted">Daily Limit</span><b id="limitStat">₦100k</b></div></div>
<div class="section"><h2>Saved Beneficiaries</h2><button class="btn ghost" data-page-link="beneficiaries">Manage</button></div><div class="card" id="quickBene"><span class="muted">No beneficiaries yet.</span></div>
<div class="section"><h2>Recent activity</h2><button class="btn ghost" data-page-link="history">View all</button></div><div class="card" id="recentList"><span class="muted">No payment records yet.</span></div>
</div>
<aside><div class="card"><div class="eyebrow">PROFILE</div><h2 id="profileName" style="margin:7px 0"></h2>
<div class="sideitem"><span class="muted">Username</span><b id="profileUsername"></b></div>
<div class="sideitem"><span class="muted">Email</span><b id="profileEmail"></b></div>
<div class="sideitem"><span class="muted">Balance</span><b id="profileBalance" style="color:var(--green)"></b></div>
<div class="sideitem"><span class="muted">T BANK Account</span><b id="profileAccountNumber" style="color:var(--gold2)"></b></div>
<div class="sideitem"><span class="muted">Account Tier</span><b id="profileTier">Tier 1 - Basic</b></div>
<div class="sideitem"><span class="muted">Tier Expires</span><b id="profileExpiry">Never - Free</b></div>
<div class="sideitem"><span class="muted">Sound</span><b id="soundStatus">ON 🔊</b></div>
<div class="sideitem"><span class="muted">Status</span><span class="pill" id="profileStatusPill">Profile created</span></div></div>
</aside></div></div>

<div id="beneficiariesPage" class="hidden"><div class="section"><h2>Saved Beneficiaries</h2><button class="btn" onclick="openModal('addBene')">+ Add Beneficiary</button></div><p class="muted" id="beneLimitText">Tier 1: Max 3.</p><div class="card" id="beneList" style="margin-top:12px"></div></div>
<div id="historyPage" class="hidden"><div class="section"><h2>Transaction history</h2><span class="muted" id="historyCount">0 records</span></div><div class="card" id="historyList"></div></div>
<div id="tiersPage" class="hidden"><div class="section"><h2>Account Tiers</h2></div>
<div style="display:grid;grid-template-columns:repeat(3,1fr);gap:14px">
<div class="card tier1"><h3>Tier 1 - Free</h3><p class="muted">FREE - Forever</p><p>✅ Free ₦100,000<br>✅ Max 3 Beneficiaries<br>✅ Limit ₦100,000<br>❌ Edit Status<br>❌ Hide Balance</p><button class="btn ghost" id="tier1Btn" onclick="switchToFree()">Switch to Free Plan</button></div>
<div class="card tier2"><h3>⭐ Tier 2 - Premium</h3><p class="muted">₦5,000 / 2 Days Only</p><p>✅ Limit ₦5,000,000<br>✅ Unlimited Beneficiaries<br>✅ Edit Status<br>✅ Hide Balance<br>✅ Auto Receipt<br>⏳ Expires after 2 days<br>🔁 Must pay again to renew</p><button class="btn" id="tier2Btn" onclick="openModal('upgrade')">Upgrade to Tier 2 - ₦5,000 / 2 Days</button><p class="notice" id="tier2Countdown"></p></div>
<div class="card tier3"><h3>👑 Tier 3 - VIP</h3><p class="muted">By Invite</p><p>✅ Limit ₦10,000,000<br>✅ Priority Support</p><button class="btn secondary" onclick="alert('Tier 3 by invite only. Contact Admin.')">Request Tier 3</button></div>
</div>
<p class="notice">Tier 2 payment: Opay 9046283315 (Victory). After 2 days, you go back to Free automatically. To come back to Tier 2, you must pay ₦5,000 again + get new code from Admin.</p>
</div>

<div id="settingsPage" class="hidden"><div class="section"><h2>Bank settings</h2></div>
<div class="card" style="max-width:680px;margin-bottom:14px"><div class="eyebrow">PERSONAL INFORMATION</div><div class="field"><label>DISPLAY NAME</label><input id="settingName"></div><div class="field"><label>USERNAME</label><input id="settingUsername"></div><div class="field"><label>EMAIL</label><input id="settingEmail" disabled></div><div class="field"><label>PHONE</label><input id="settingPhone"></div><div class="field"><label>DATE OF BIRTH</label><input id="settingDob" type="date"></div><div class="field"><label>YOUR 10-DIGIT NUMBER</label><input id="settingAccountNumber" readonly></div><div class="error" id="settingsError"></div><button class="btn" id="saveSettings">Save changes</button></div>
<div class="card" style="max-width:680px;margin-bottom:14px"><div class="eyebrow">PREFERENCES</div><div class="field"><label>APP LANGUAGE</label><select id="settingLang"><option value="English">English</option><option value="Pidgin">Pidgin</option><option value="Yoruba">Yoruba</option><option value="Igbo">Igbo</option><option value="Hausa">Hausa</option></select></div><div class="field"><label>CURRENCY</label><select id="settingCurrency"><option value="NGN">Naira (₦)</option><option value="USD">Dollar ($)</option><option value="EUR">Euro (€)</option></select></div><div class="field"><label>DAILY LIMIT</label><select id="settingLimit"></select></div><div class="rowline"><div><b>Hide Balance <span class="lockBadge">TIER 2 🔒</span></b></div><div class="toggle" id="hideToggleSwitch" onclick="checkTierFeature('hideBalance')"></div></div><div class="rowline"><div><b>Payment Sound</b></div><div class="toggle on" id="soundToggleSwitch" onclick="toggleSound()"></div></div><div class="rowline"><div><b>Notifications</b></div><div class="toggle on" id="notifToggle" onclick="toggleSetting('notifications')"></div></div><div class="rowline"><div><b>Receipt Auto-Save <span class="lockBadge">TIER 2 🔒</span></b></div><div class="toggle" id="autoReceiptToggle" onclick="checkTierFeature('autoReceipt')"></div></div><button class="btn" onclick="savePreferences()" style="margin-top:12px;width:100%">Save Preferences</button><p class="notice" id="prefMsg" style="text-align:center"></p></div>
<div class="card" style="max-width:680px"><div class="eyebrow">STATEMENT</div><div style="display:flex;gap:8px;flex-wrap:wrap"><button class="btn secondary" onclick="exportCSV()">⬇ Download CSV</button><button class="btn ghost" onclick="window.print()">🖨 Print</button></div></div></div>

<div id="securityPage" class="hidden"><div class="section"><h2>Security centre</h2></div>
<div class="card" style="max-width:680px;margin-bottom:14px"><div class="eyebrow">LOGIN & AUTHENTICATION</div><div class="rowline"><div><b>Login password</b></div><button class="btn secondary" id="changePassword">Change password</button></div><div class="rowline"><div><b>4-digit PIN</b></div><button class="btn secondary" id="changeTx">Change PIN</button></div><div class="rowline"><div><b>2FA</b></div><div class="toggle" id="twoFaToggle" onclick="toggleSetting('twoFa')"></div></div><div class="rowline"><div><b>Biometric</b></div><div class="toggle" id="bioToggle" onclick="toggleSetting('biometric')"></div></div><div class="rowline"><div><b>Login Alerts</b></div><div class="toggle on" id="loginAlertToggle" onclick="toggleSetting('loginAlerts')"></div></div><div class="rowline"><div><b>Auto-Lock</b></div><div class="toggle on" id="autoLockToggle" onclick="toggleSetting('autoLock')"></div></div></div>
<div class="card" style="max-width:680px;margin-bottom:14px"><div class="eyebrow">ACCOUNT PROTECTION - FREE FOR ALL ✅</div>
<div class="rowline"><div><b>Freeze Account ❄️</b><div class="txsub">Tap to FREEZE. Unfreeze needs Admin code.</div><div class="txsub" id="freezeStateText">Status: NOT FROZEN ✅</div></div><div class="toggle" id="freezeToggle" onclick="toggleFreeze()"></div></div>
<div class="rowline"><div><b>Unfreeze Account 🔓</b><div class="txsub">Chat Admin 09046283315 for code</div></div><button class="btn secondary" onclick="openModal('unfreeze')">Unfreeze with Code</button></div>
<div class="rowline"><div><b>Freeze Button</b></div><button class="btn danger" id="freezeBtn" onclick="toggleFreeze()">❄️ Freeze My Account</button></div>
<div class="rowline"><div><b>Login History</b></div><button class="btn ghost" onclick="openModal('loginHistory')">View</button></div></div>
<div class="card" style="max-width:680px"><div class="eyebrow">DANGER ZONE</div><div style="display:flex;gap:8px;flex-wrap:wrap"><button class="btn danger" onclick="openModal('deleteAccount')">Delete Account</button><button class="btn ghost" onclick="logoutAll()">Log Out Everywhere</button></div></div></div>
</section>
<div class="footer">T BANK · PAYMENT PLATFORM · DEMO PREVIEW</div></div>
<button class="soundBtn" id="soundBtn" onclick="toggleSound()">🔊</button>

<div class="modalwrap" id="modalWrap"><div class="modal"><div class="eyebrow">PAYMENT CENTRE</div><h2 id="modalTitle">Send payment</h2><p class="muted" id="modalDesc"></p><div id="modalFields"></div><div class="error" id="modalError"></div><div class="modalactions"><button class="btn ghost" id="cancel">Close</button><button class="btn" id="continue">Continue</button></div><div id="saveRow" class="hidden" style="margin-top:10px"><button class="btn secondary" id="saveReceiptBtn" style="width:100%">⬇ Save Receipt to Phone</button><button class="btn ghost" id="printReceiptBtn" style="width:100%;margin-top:8px">🖨 Print / Save as PDF</button><p class="notice" style="text-align:center" id="saveMsg"></p></div></div></div>
<div id="printArea" class="hidden"></div>

<script>
const $=id=>document.getElementById(id);
let mode='register', userEmail=null, modalMode='', receiptRecord=null, pendingBene=null;
let soundOn = localStorage.getItem('tbank_sound')!=='off';
let balanceHidden = localStorage.getItem('tbank_hide_balance')==='true';
let memoryUsers={};
const getUsers=()=>{try{return JSON.parse(localStorage.getItem('tbankProfiles')||'{}')}catch(e){return memoryUsers}};
const saveUsers=x=>{memoryUsers=x;try{localStorage.setItem('tbankProfiles',JSON.stringify(x))}catch(e){}};
const fmt=n=>'₦'+Number(n).toLocaleString('en-NG',{minimumFractionDigits:2});
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const current=()=>getUsers()[userEmail];
const _c2=[84,98,97,110,107,115,50,48,50,55];
const _secretTier2=()=>_c2.map(n=>String.fromCharCode(n)).join('');
const _cU=[84,98,97,110,107,50,48,50,53];
const _secretUnfreeze=()=>_cU.map(n=>String.fromCharCode(n)).join('');

// ===== TIER 2 - 2 DAYS ONLY =====
const TIER2_DURATION = 2*24*60*60*1000; // 2 days in ms
function checkTierExpiry(){
let users=getUsers(),u=users[userEmail]; if(!u||u.tier!==2) return false;
if(u.tierExpiresAt && Date.now()>u.tierExpiresAt){
// EXPIRED - auto back to Free
u.tier=1; u.tierExpiresAt=null; u.dailyLimit=100000; u.settings=u.settings||{}; u.settings.autoReceipt=false; balanceHidden=false; localStorage.setItem('tbank_hide_balance','false');
users[userEmail]=u; saveUsers(users);
return true; // expired just now
}
return false;
}
function tierTimeLeft(){
let u=current(); if(!u||u.tier!==2||!u.tierExpiresAt) return '';
let diff=u.tierExpiresAt-Date.now(); if(diff<=0) return 'Expired';
let d=Math.floor(diff/(24*60*60*1000)); let h=Math.floor((diff%(24*60*60*1000))/(60*60*1000)); let m=Math.floor((diff%(60*60*1000))/(60*1000));
if(d>0) return d+' day'+(d>1?'s':'')+' '+h+' hr left';
if(h>0) return h+' hr '+m+' min left';
return m+' min left';
}
function switchToFree(){
let u=current(); if(!u) return;
if(u.tier===1){ alert('You are already on Free Plan (Tier 1).'); return; }
if(!confirm('Switch back to FREE Plan?\n\nYou will lose Tier 2 features immediately.\nTo go back to Tier 2, you MUST pay ₦5,000 again + get a NEW code from Admin.\n\nContinue?')) return;
let users=getUsers(); users[userEmail].tier=1; users[userEmail].tierExpiresAt=null; users[userEmail].dailyLimit=100000; users[userEmail].settings=users[userEmail].settings||{}; users[userEmail].settings.autoReceipt=false; balanceHidden=false; localStorage.setItem('tbank_hide_balance','false');
saveUsers(users); render();
alert('✅ Switched to Free Plan (Tier 1).\nTo go back to Tier 2, pay ₦5,000 again to Opay 9046283315 and get code from Admin.');
}
function getTier(){
let u=current(); if(!u) return 1;
// Always check expiry before returning tier
if(u.tier===2 && u.tierExpiresAt && Date.now()>u.tierExpiresAt){ checkTierExpiry(); }
return current()?current().tier||1:1;
}
function isTier2(){return getTier()>=2;}
function tierName(t){return t===1?'Tier 1 - Basic':t===2?'Tier 2 - Premium ⭐':'Tier 3 - VIP 👑';}
function tierLimit(t){return t===1?100000:t===2?5000000:10000000;}
function checkTierFeature(feat){let t=getTier();if(t>=2){if(feat==='hideBalance')toggleBalance();if(feat==='autoReceipt')toggleSetting('autoReceipt');return true;}else{openModal('upgrade');return false;}}
function statusClass(s){return s==='SUCCESS'?'st-success':s==='Pending'?'st-pending':'st-failed';}
function balanceText(val){return balanceHidden?'₦ *******':fmt(val);}
function toggleBalance(){if(getTier()<2){openModal('upgrade');return;}balanceHidden=!balanceHidden;localStorage.setItem('tbank_hide_balance',balanceHidden?'true':'false');updateBalanceUI();}
function updateBalanceUI(){let u=current();if(!u)return;$('balanceAmount').textContent=balanceText(u.balance||0);$('profileBalance').textContent=balanceText(u.balance||0);$('eyeBtn').textContent=balanceHidden?'🙈':'👁️';let ht=$('hideToggleSwitch');if(ht)ht.classList.toggle('on',balanceHidden);}
function toggleSetting(key){let u=current();if(!u)return;if((key==='autoReceipt')&&getTier()<2){openModal('upgrade');return;}u.settings=u.settings||{};u.settings[key]=!u.settings[key];let users=getUsers();users[userEmail]=u;saveUsers(users);renderToggles();render();}
function updateFreezeUI(isFrozen){
let ft=$('freezeToggle'); if(ft) ft.classList.toggle('on',!!isFrozen);
let fb=$('freezeBtn'); if(fb) fb.textContent=isFrozen?'🔓 Unfreeze My Account':'❄️ Freeze My Account';
let fst=$('freezeStateText'); if(fst) fst.textContent=isFrozen?'Status: FROZEN ❄️ - Sending blocked':'Status: NOT FROZEN ✅';
let banner=$('frozenBanner'); if(banner) banner.classList.toggle('hidden',!isFrozen);
let pill=$('profileStatusPill'); if(pill) pill.textContent=isFrozen?'❄️ FROZEN':'Profile created';
}
function renderToggles(){
let u=current();if(!u)return;u.settings=u.settings||{};
let map={twoFa:'twoFaToggle',biometric:'bioToggle',loginAlerts:'loginAlertToggle',autoLock:'autoLockToggle',notifications:'notifToggle',autoReceipt:'autoReceiptToggle'};
for(let k in map){let el=$(map[k]);if(el)el.classList.toggle('on',!!u.settings[k]||k==='loginAlerts'||k==='autoLock'||k==='notifications');}
updateFreezeUI(!!u.frozen);
let s=$('soundToggleSwitch');if(s)s.classList.toggle('on',soundOn);
}
function toggleFreeze(){
let users=getUsers(),u=users[userEmail]; if(!u) return;
if(!u.frozen){
if(!confirm('Freeze your account? Sending will be blocked until you unfreeze with Admin code from 09046283315.')) return;
u.frozen=true; users[userEmail]=u; saveUsers(users);
updateFreezeUI(true); render();
alert('❄️ Account FROZEN.');
} else { openModal('unfreeze'); }
}
function doUnfreeze(){
let code=$('unfreezeCode')?$('unfreezeCode').value.trim():'';
if(!code) return $('modalError').textContent='Enter code Admin gave you.';
if(code!==_secretUnfreeze()){ $('modalError').textContent='Wrong code. Chat Admin on 09046283315.'; return; }
let users=getUsers(); users[userEmail].frozen=false; saveUsers(users);
updateFreezeUI(false);
$('modalWrap').classList.remove('show');
render();
alert('✅ Account unfrozen! Freeze toggle is OFF now.');
playPaymentSound('received');
}
function logoutAll(){alert('Logged out from all devices.');}
function getParties(r){let me=current();let senderName,senderAcct,receiverName,receiverAcct;if(r.type==='Sent payment'){senderName=r.senderName||me.name;senderAcct=r.senderAccount||me.accountNumber;receiverName=r.receiverName||r.counterparty||'-';receiverAcct=r.receiverAccount||'-';}else if(r.type==='Received payment'){receiverName=r.receiverName||me.name;receiverAcct=r.receiverAccount||me.accountNumber;senderName=r.senderName||r.counterparty||'-';senderAcct=r.senderAccount||'-';}else if(r.type==='Top Up'){senderName=r.senderName||me.name;senderAcct=r.senderAccount||me.accountNumber;receiverName=r.receiverName||me.name;receiverAcct=r.receiverAccount||me.accountNumber;}else{senderName='T BANK';senderAcct='T BANK';receiverName=me.name;receiverAcct=me.accountNumber;}if((senderAcct==='-'||receiverAcct==='-')&&r.reference){let users=getUsers();for(let [email,u] of Object.entries(users)){let f=u.records.find(x=>x.reference===r.reference&&x.id!==r.id);if(f){if(f.senderAccount)senderAcct=f.senderAccount;if(f.receiverAccount)receiverAcct=f.receiverAccount;if(f.senderName)senderName=f.senderName;if(f.receiverName)receiverName=f.receiverName;}}}return {senderName,senderAcct,receiverName,receiverAcct};}
function playChime(){try{let ctx=new (window.AudioContext||window.webkitAudioContext)();[523,784,1046].forEach((f,i)=>{let o=ctx.createOscillator(),g=ctx.createGain();o.connect(g);g.connect(ctx.destination);o.type='sine';o.frequency.value=f;g.gain.setValueAtTime(0.0001,ctx.currentTime+i*0.15);g.gain.exponentialRampToValueAtTime(0.25,ctx.currentTime+i*0.15+0.02);g.gain.exponentialRampToValueAtTime(0.0001,ctx.currentTime+i*0.15+0.4);o.start(ctx.currentTime+i*0.15);o.stop(ctx.currentTime+i*0.15+0.45);});}catch(e){}}
function playPaymentSound(type){if(!soundOn)return;playChime();try{if('speechSynthesis' in window){speechSynthesis.cancel();let msg=type==='received'?'Payment Received in T BANK. '+fmt(receiptRecord?receiptRecord.amount:0)+' received successfully.':type==='sent'?'Payment Sent from T BANK successfully.':'Payment Received in T BANK.';let u=new SpeechSynthesisUtterance(msg);u.rate=0.95;let vs=speechSynthesis.getVoices();let en=vs.find(v=>v.lang&&v.lang.toLowerCase().startsWith('en'));if(en)u.voice=en;speechSynthesis.speak(u);}}catch(e){}}
function toggleSound(){soundOn=!soundOn;localStorage.setItem('tbank_sound',soundOn?'on':'off');updateSoundUI();renderToggles();if(soundOn)playPaymentSound('received');}
function updateSoundUI(){let st=$('soundStatus');if(st)st.textContent=soundOn?'ON 🔊':'OFF 🔇';let b=$('soundBtn');if(b)b.textContent=soundOn?'🔊':'🔇';}
document.addEventListener('touchstart',()=>{if(window.speechSynthesis){speechSynthesis.speak(new SpeechSynthesisUtterance(''));}}, {once:true});
function setMode(m){mode=m;$('registerFields').classList.toggle('hidden',m==='login');$('loginPasswordField').classList.toggle('hidden',m!=='login');$('authSubmit').textContent=m==='login'?'Sign in':'Create account - Get ₦100,000 Free';$('toggleText').textContent=m==='login'?'New to T BANK?':'Already have an account?';$('toggle').textContent=m==='login'?'Create account':'Sign in';$('authError').textContent='';}
function toggleAuthMode(){setMode(mode==='login'?'register':'login')}
function submitAuth(e){if(e)e.preventDefault();const err=$('authError');const email=$('email').value.trim().toLowerCase();if(!email||!/^\S+@\S+\.\S+$/.test(email)){err.textContent='Enter a valid email address.';return;}let users=getUsers();if(mode==='register'){const name=$('regName').value.trim(),username=$('regUsername').value.trim(),pw=$('regPassword').value,tp=$('regTxPin').value.trim();if(!name||!username||pw.length<8||!/^\d{4}$/.test(tp)){err.textContent='Enter name, username, password (8+ chars) and 4-digit PIN.';return;}if(users[email]){err.textContent='This email already has an account. Tap Sign in.';return;}let acct=generateAccountNumber(users);users[email]={name,username,email,password:pw,txPin:tp,balance:100000,tier:1,tierExpiresAt:null,accountNumber:acct,beneficiaries:[],settings:{notifications:true,loginAlerts:true,autoLock:true},records:[{id:Date.now().toString(),type:'Welcome Bonus',amount:100000,status:'SUCCESS',reference:'TB-BONUS',date:new Date().toLocaleString(),counterparty:'T BANK',note:'Free 100,000 welcome bonus',senderName:'T BANK',senderAccount:'T BANK',receiverName:name,receiverAccount:acct}]};}else{const pw=$('loginPassword').value;if(!users[email]||users[email].password!==pw){err.textContent='Email or password is incorrect.';return;}if(!users[email].accountNumber)users[email].accountNumber=generateAccountNumber(users,email);if(users[email].balance==null)users[email].balance=0;if(!users[email].beneficiaries)users[email].beneficiaries=[];if(!users[email].tier)users[email].tier=1;}saveUsers(users);userEmail=email;showApp();}
setMode('register');
function showApp(){$('auth').classList.add('hidden');$('app').classList.remove('hidden');updateSoundUI();let expired=checkTierExpiry();render();if(expired) alert('⏳ Your Tier 2 has expired after 2 days. You are now back to Free Plan (Tier 1). Pay ₦5,000 again to renew.');}
function render(){
let u=current();if(!u)return;
let justExpired=checkTierExpiry(); u=current();
if(u.balance==null)u.balance=0;if(!u.beneficiaries)u.beneficiaries=[];if(!u.settings)u.settings={};if(!u.tier)u.tier=1;
$('greeting').textContent=u.name.split(' ')[0];$('profileName').textContent=u.name;$('profileUsername').textContent='@'+u.username;$('profileEmail').textContent=u.email;$('profileAccountNumber').textContent=u.accountNumber||'—';$('profileTier').textContent=tierName(u.tier);$('topTierTag').textContent=tierName(u.tier).toUpperCase();$('balanceAcct').textContent=u.accountNumber||'';$('settingAccountNumber').value=u.accountNumber||'';$('settingName').value=u.name;$('settingUsername').value=u.username;$('settingEmail').value=u.email;$('settingPhone').value=u.phone||'';$('settingDob').value=u.dob||'';$('settingLang').value=u.lang||'English';$('settingCurrency').value=u.currency||'NGN';
let tc=$('tierCard');tc.className='tierCard '+(u.tier===1?'tier1':u.tier===2?'tier2':'tier3');$('tierTitle').textContent=tierName(u.tier);$('tierDesc').textContent=u.tier===1?'Limit ₦100,000 • 3 Beneficiaries • Free Forever':u.tier===2?'Limit ₦5,000,000 • Unlimited Beneficiaries • Expires in '+tierTimeLeft():'Limit ₦10,000,000 • VIP';$('tierBar').style.width=u.tier===1?'33%':u.tier===2?'66%':'100%';$('tierNext').textContent=u.tier===1?'Tier 2 lasts only 2 days. Pay ₦5,000 to unlock.':u.tier===2?'You are Premium! Enjoy before it expires. To renew, pay again after expiry.':'You are VIP!';$('upgradeBtn').textContent=u.tier===1?'⬆ Upgrade to Tier 2 - ₦5,000 / 2 Days':u.tier===2?'⭐ You are Tier 2 Premium - '+tierTimeLeft():'👑 You are Tier 3 VIP';$('upgradeBtn').disabled=u.tier>=2;
let db=$('downgradeBtn'); if(db) db.style.display=u.tier===2?'block':'none';
let t2Btn=$('tier2Btn'); if(t2Btn) t2Btn.textContent=u.tier===2?'⭐ Active - '+tierTimeLeft():'Upgrade to Tier 2 - ₦5,000 / 2 Days';
let t2c=$('tier2Countdown'); if(t2c) t2c.textContent=u.tier===2?'⏳ Your Tier 2 expires in '+tierTimeLeft()+'. Renew after expiry.':'';
let tExp=$('tierExpiryText'); if(tExp) tExp.textContent=u.tier===2?'⏳ Expires: '+new Date(u.tierExpiresAt).toLocaleString()+' • '+tierTimeLeft():'Free Plan - No expiry';
let pExp=$('profileExpiry'); if(pExp) pExp.textContent=u.tier===2?new Date(u.tierExpiresAt).toLocaleString():'Never - Free';
let expBanner=$('expireBanner'); if(expBanner){ let show=u.tier===2; expBanner.classList.toggle('hidden',!show); if(show) $('expireText').textContent='Tier 2 Premium active - '+tierTimeLeft()+' left. After that, you go back to Free automatically.'; }
let limSel=$('settingLimit');let max=tierLimit(u.tier);let opts=[100000,500000,1000000,5000000,10000000].filter(v=>v<=max);limSel.innerHTML=opts.map(v=>`<option value="${v}">₦${v.toLocaleString()} / day</option>`).join('');limSel.value=String(Math.min(u.dailyLimit||100000,max));
$('limitStat').textContent='₦'+Number(Math.min(u.dailyLimit||100000,max)).toLocaleString();$('beneLimitText').textContent=u.tier>=2?'Tier 2: Unlimited beneficiaries.':'Tier 1: Max 3 beneficiaries.';
$('totalTx').textContent=u.records.length;$('successTx').textContent=u.records.filter(x=>x.status==='SUCCESS').length;$('pendingTx').textContent=u.records.filter(x=>x.status==='Pending').length;$('failedTx').textContent=u.records.filter(x=>x.status==='Failed').length;$('beneCount').textContent=u.beneficiaries.length;$('historyCount').textContent=u.records.length+' records';$('recentList').innerHTML=recordsHtml(u.records.slice(-5).reverse());$('historyList').innerHTML=recordsHtml(u.records.slice().reverse());renderBene();renderToggles();updateSoundUI();updateBalanceUI();
if(justExpired) setTimeout(()=>alert('⏳ Your Tier 2 expired after 2 days. Back to Free Plan. Pay ₦5,000 again to renew.'),500);
}
function renderBene(){let u=current();if(!u)return;let list=u.beneficiaries||[];
$('beneList').innerHTML=list.length?list.map((b,i)=>`<div class="rowline"><div style="display:flex;gap:12px;align-items:center"><div class="beneAvatar">${esc((b.nickname||b.name).charAt(0).toUpperCase())}</div><div><div class="txname">${esc(b.nickname||b.name)} <span class="pill">${esc(b.bank||'T BANK')}</span></div><div class="txsub">${esc(b.name)} • ${esc(b.account)}</div></div></div><div style="display:flex;gap:6px;flex-wrap:wrap"><button class="btn" style="padding:8px 12px" onclick="quickSend(${i})">Send →</button><button class="btn ghost" style="padding:8px 10px" onclick="deleteBene(${i})">🗑</button></div></div>`).join(''):'<span class="muted">No beneficiaries yet.</span>';
$('quickBene').innerHTML=list.length?list.slice(0,3).map((b,i)=>`<div class="rowline"><div style="display:flex;gap:12px;align-items:center"><div class="beneAvatar">${esc((b.nickname||b.name).charAt(0).toUpperCase())}</div><div><div class="txname">${esc(b.nickname||b.name)}</div><div class="txsub">${esc(b.account)}</div></div></div><button class="btn" style="padding:8px 14px" onclick="quickSend(${i})">Send →</button></div>`).join(''):'<span class="muted">No beneficiaries yet.</span>';
}
function deleteBene(i){if(!confirm('Delete this beneficiary?'))return;let users=getUsers();users[userEmail].beneficiaries.splice(i,1);saveUsers(users);render();}
function quickSend(i){let b=current().beneficiaries[i];if(!b)return;pendingBene=b;openModal('send');setTimeout(()=>{let acc=$('recipientAccount');if(acc){acc.value=b.account;acc.dispatchEvent(new Event('input'));}},100);}
function recordsHtml(arr){return arr.length?arr.map(r=>{let p=getParties(r);let editBtn=isTier2()?`<button class="btn secondary" style="padding:5px 9px;margin-top:5px" onclick="editStatus('${r.id}')">✏️ Edit Status</button>`:`<button class="btn secondary" style="padding:5px 9px;margin-top:5px" onclick="openModal('upgrade')">🔒 Edit Status - Tier 2</button>`;return `<div class="rowline"><div><div class="txname">${esc(r.type)} · ${esc(r.reference)} <span class="statusBadge ${statusClass(r.status)}">${esc(r.status)}</span></div><div class="txsub">${esc(r.date)} · From: ${esc(p.senderName)} → To: ${esc(p.receiverName)}</div></div><div style="text-align:right"><b class="${(r.type.includes('Received')||r.type.includes('Bonus')||r.type.includes('Top'))?'positive':'negative'}">${(r.type.includes('Received')||r.type.includes('Bonus')||r.type.includes('Top'))?'+':'-'}${fmt(r.amount)}</b><br><button class="btn ghost" style="padding:5px 9px;margin-top:5px" onclick="viewReceipt('${r.id}')">Receipt</button> ${editBtn} <button class="btn ghost" style="padding:5px 9px;margin-top:5px" onclick="saveAsBeneFromTx('${r.id}')">⭐ Save Bene</button></div></div>`}).join(''):'<span class="muted">No payment records yet.</span>'}
function saveAsBeneFromTx(id){let r=current().records.find(x=>x.id===id);if(!r)return;let p=getParties(r);let isSent=r.type.includes('Sent');let name=isSent?p.receiverName:p.senderName;let acct=isSent?p.receiverAcct:p.senderAcct;if(acct==='-'||acct==='T BANK')return alert('Cannot save this one.');if(getTier()<2 && current().beneficiaries.length>=3) return openModal('upgrade');let users=getUsers();if(users[userEmail].beneficiaries.find(b=>b.account===acct))return alert('Already saved.');users[userEmail].beneficiaries.push({name,nickname:name,account:acct,bank:'T BANK'});saveUsers(users);render();alert('✅ '+name+' saved!');}
function savePreferences(){let users=getUsers(),u=users[userEmail];u.phone=$('settingPhone').value.trim();u.dob=$('settingDob').value;u.lang=$('settingLang').value;u.currency=$('settingCurrency').value;u.dailyLimit=Number($('settingLimit').value);users[userEmail]=u;saveUsers(users);$('prefMsg').textContent='✅ Preferences saved';render();}
function exportCSV(){let u=current();let rows=[['Date','Type','Reference','Sender','Sender Account','Receiver','Receiver Account','Amount','Status','Note']];u.records.forEach(r=>{let p=getParties(r);rows.push([r.date,r.type,r.reference,p.senderName,p.senderAcct,p.receiverName,p.receiverAcct,r.amount,r.status,r.note||'']);});let csv=rows.map(r=>r.map(c=>'"'+String(c).replace(/"/g,'""')+'"').join(',')).join('\n');let a=document.createElement('a');a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv'}));a.download='T-BANK-Statement.csv';a.click();alert('✅ Statement downloaded!');}
$('logout').onclick=()=>{userEmail=null;$('app').classList.add('hidden');$('auth').classList.remove('hidden');$('email').value='';$('loginPassword').value='';setMode('login')};
function page(p){['home','beneficiaries','history','tiers','settings','security'].forEach(x=>$(x+'Page').classList.toggle('hidden',x!==p));document.querySelectorAll('.nav button').forEach(b=>b.classList.toggle('active',b.dataset.page===p));}
document.querySelectorAll('.nav button').forEach(b=>b.onclick=()=>page(b.dataset.page));document.querySelectorAll('[data-page-link]').forEach(b=>b.onclick=()=>page(b.dataset.pageLink));
$('saveSettings').onclick=()=>{let users=getUsers(),u=users[userEmail],name=$('settingName').value.trim(),username=$('settingUsername').value.trim();if(!name||!username)return $('settingsError').textContent='Name and username are required.';u.name=name;u.username=username;u.phone=$('settingPhone').value.trim();u.dob=$('settingDob').value;users[userEmail]=u;saveUsers(users);$('settingsError').textContent='Profile saved.';render();};
$('changePassword').onclick=()=>openModal('password');$('changeTx').onclick=()=>openModal('pin');$('cancel').onclick=()=>$('modalWrap').classList.remove('show');
function generateAccountNumber(users,exclude){let n;do{let b=new Uint32Array(1);if(window.crypto&&crypto.getRandomValues)crypto.getRandomValues(b);else b[0]=Math.floor(Math.random()*4294967296);n=String(1000000000+(b[0]%9000000000));}while(Object.entries(users).some(([e,u])=>e!==exclude&&u.accountNumber===n));return n;}
function findAccount(acc){const users=getUsers();for(const [email,u] of Object.entries(users)){if(u.accountNumber===acc)return {name:u.name,email,accountNumber:u.accountNumber}}return null;}
function editStatus(id){if(getTier()<2){openModal('upgrade');return;}let u=current();let r=u.records.find(x=>x.id===id);if(!r)return;receiptRecord=r;modalMode='editStatus';$('modalWrap').classList.add('show');$('modalError').textContent='';$('saveRow').classList.add('hidden');renderModal();}
function applyStatusChange(id,newStatus){let users=getUsers(),me=users[userEmail];let r=me.records.find(x=>x.id===id);if(!r)return;let oldStatus=r.status;if(oldStatus===newStatus){$('modalWrap').classList.remove('show');return;}let isIn=r.type.includes('Received')||r.type.includes('Bonus')||r.type.includes('Top');let isOut=r.type.includes('Sent');let counterpartEmail=null,counterpartRec=null;if(r.reference&&r.reference!=='TB-BONUS'){for(let [email,u] of Object.entries(users)){if(email===userEmail)continue;let f=u.records.find(x=>x.reference===r.reference);if(f){counterpartEmail=email;counterpartRec=f;break;}}}if(oldStatus==='SUCCESS'){if(isIn)me.balance-=r.amount;if(isOut)me.balance+=r.amount;if(counterpartRec&&counterpartRec.status==='SUCCESS'){if(counterpartRec.type.includes('Received'))users[counterpartEmail].balance-=r.amount;if(counterpartRec.type.includes('Sent'))users[counterpartEmail].balance+=r.amount;}}if(newStatus==='SUCCESS'){if(isIn)me.balance+=r.amount;if(isOut)me.balance-=r.amount;if(counterpartRec){if(counterpartRec.type.includes('Received'))users[counterpartEmail].balance+=r.amount;if(counterpartRec.type.includes('Sent'))users[counterpartEmail].balance-=r.amount;}}r.status=newStatus;if(counterpartRec)counterpartRec.status=newStatus;saveUsers(users);render();receiptRecord=r;modalMode='receipt';renderModal();}
function openModal(m){modalMode=m;$('modalWrap').classList.add('show');$('modalError').textContent='';$('saveRow').classList.add('hidden');$('saveMsg').textContent='';renderModal();}
function renderModal(){
if(modalMode==='upgrade'){
$('modalTitle').textContent='⭐ Upgrade to Tier 2 - Premium (2 Days)';$('modalDesc').textContent='₦5,000 for 2 days only. After 2 days, you go back to Free automatically.';
$('modalFields').innerHTML=`
<div class="payBox"><div style="font-size:12px;color:#9b9d96">STEP 1 - MAKE PAYMENT OF ₦5,000</div><div style="font-size:22px;font-weight:900;margin:8px 0">Opay • 9046283315</div><div style="font-weight:700;color:#f2d88e">Account Name: Victory</div><div class="notice">Send exactly ₦5,000. This payment is for 2 days Tier 2 only. After 2 days, pay again to renew.</div><button class="btn ghost" style="margin-top:10px;width:100%" onclick="navigator.clipboard&&navigator.clipboard.writeText('9046283315');alert('Copied: 9046283315')">📋 Copy Account Number</button></div>
<div class="field"><label>STEP 2 - ENTER UNLOCK CODE</label><input id="tierCode" type="password" placeholder="Enter code given by Admin after payment"></div>
<p class="notice">⚠️ You will get code from Admin ONLY after you send proof of payment. Code is NOT shown in app. Each payment = new 2 days.</p>`;
$('continue').textContent='Verify & Unlock Tier 2 for 2 Days ⭐';$('continue').style.display='block';
$('continue').onclick=()=>{let code=$('tierCode').value.trim();if(!code) return $('modalError').textContent='Enter code Admin gave you.';if(code!==_secretTier2()){ $('modalError').textContent='Wrong code. Chat Admin.'; return; }let users=getUsers();users[userEmail].tier=2;users[userEmail].tierExpiresAt=Date.now()+TIER2_DURATION;users[userEmail].dailyLimit=5000000;saveUsers(users);render();$('modalWrap').classList.remove('show');alert('🎉 You are now Tier 2 Premium for 2 DAYS! Expires: '+new Date(users[userEmail].tierExpiresAt).toLocaleString());playPaymentSound('received');};
}else if(modalMode==='unfreeze'){
$('modalTitle').textContent='🔓 Unfreeze Account';$('modalDesc').textContent='Your account is frozen. Sending is blocked.';
$('modalFields').innerHTML=`
<div class="adminBox"><div style="font-size:12px;color:#f08080">STEP 1 - CHAT ADMIN</div><div style="font-size:22px;font-weight:900;margin:8px 0">09046283315</div><div style="font-weight:700">Admin - T BANK Support</div><p class="notice" style="color:#f4f2eb">Chat Admin on WhatsApp with your name + account number.</p>
<a href="https://wa.me/2349046283315?text=${encodeURIComponent('Hello T BANK Admin, my account is frozen. Please help me unfreeze it. My name is '+(current()?current().name:'')+' and my T BANK account is '+(current()?current().accountNumber:''))}" target="_blank" style="display:block;background:#25D366;color:#fff;text-align:center;padding:12px;border-radius:10px;text-decoration:none;font-weight:800;margin-top:10px">💬 Chat Admin on WhatsApp - 09046283315</a>
<button class="btn ghost" style="margin-top:10px;width:100%" onclick="navigator.clipboard&&navigator.clipboard.writeText('09046283315');alert('Copied: 09046283315')">📋 Copy Admin Number</button></div>
<div class="field"><label>STEP 2 - ENTER UNFREEZE CODE</label><input id="unfreezeCode" type="password" placeholder="Enter code given by Admin"></div>
<p class="notice">⚠️ Code is NOT shown in app. Only Admin has it.</p>`;
$('continue').textContent='Verify Code & Unfreeze ✅';$('continue').style.display='block';
$('continue').onclick=()=>doUnfreeze();
}else if(modalMode==='send'){
$('modalTitle').textContent='Send payment';$('modalDesc').textContent='Balance: '+balanceText(current().balance)+' • Tier '+getTier()+' • '+tierTimeLeft();
let beneOptions=(current().beneficiaries||[]).map(b=>`<option value="${esc(b.account)}">${esc(b.nickname||b.name)} - ${esc(b.account)}</option>`).join('');
$('modalFields').innerHTML=`<div class="field"><label>CHOOSE BENEFICIARY</label><select id="beneSelect"><option value="">-- Type account manually --</option>${beneOptions}</select></div><div class="field"><label>RECIPIENT ACCOUNT</label><input id="recipientAccount" inputmode="numeric" maxlength="10" placeholder="e.g 2012345678"></div><div class="field"><label>RECIPIENT NAME</label><input id="recipientName" readonly placeholder="Auto-fills"></div><div class="field"><label>AMOUNT (₦)</label><input id="payAmount" type="number" min="1" placeholder="e.g 5000"></div><div class="field"><label>NOTE</label><input id="payNote" placeholder="e.g For data"></div><div class="field"><label>YOUR 4-DIGIT PIN</label><input id="payPin" type="password" inputmode="numeric" maxlength="4" placeholder="****"></div><label style="display:flex;gap:8px;align-items:center;font-size:13px"><input type="checkbox" id="saveBeneCheck" style="width:auto"> ⭐ Save as Beneficiary</label>`;
$('continue').textContent='Send payment';$('continue').style.display='block';
setTimeout(()=>{const acc=$('recipientAccount');let sel=$('beneSelect');if(sel)sel.onchange=()=>{if(sel.value){acc.value=sel.value;acc.dispatchEvent(new Event('input'));}};acc.oninput=()=>{const f=findAccount(acc.value.trim());$('recipientName').value=f?f.name:'';};if(pendingBene){acc.value=pendingBene.account;acc.dispatchEvent(new Event('input'));if(sel)sel.value=pendingBene.account;pendingBene=null;}},100);
$('continue').onclick=()=>doSend();
}else if(modalMode==='addBene'){
if(getTier()<2 && current().beneficiaries.length>=3){$('modalTitle').textContent='Beneficiary Limit Reached';$('modalDesc').textContent='Tier 1 allows only 3.';$('modalFields').innerHTML=`<p class="notice">Upgrade to Tier 2 for unlimited.</p><button class="btn" style="width:100%" onclick="openModal('upgrade')">Upgrade to Tier 2 - ₦5,000 / 2 Days</button>`;$('continue').style.display='none';return;}
$('modalTitle').textContent='Add Beneficiary';$('modalDesc').textContent='Save someone you send to often.';
$('modalFields').innerHTML=`<div class="field"><label>NICKNAME</label><input id="beneNick" placeholder="e.g Mama"></div><div class="field"><label>ACCOUNT NUMBER</label><input id="beneAccount" inputmode="numeric" maxlength="10"></div><div class="field"><label>ACCOUNT NAME</label><input id="beneName" readonly></div><div class="field"><label>BANK</label><select id="beneBank"><option>T BANK</option><option>OPay</option><option>PalmPay</option><option>GTBank</option><option>Access Bank</option><option>First Bank</option><option>UBA</option><option>Zenith</option><option>Other Bank</option></select></div>`;
$('continue').textContent='Save Beneficiary';$('continue').style.display='block';
setTimeout(()=>{let acc=$('beneAccount');acc.oninput=()=>{let f=findAccount(acc.value.trim());$('beneName').value=f?f.name:'';};},50);
$('continue').onclick=()=>{let nick=$('beneNick').value.trim(),acct=$('beneAccount').value.trim(),name=$('beneName').value.trim(),bank=$('beneBank').value;if(!/^\d{10}$/.test(acct))return $('modalError').textContent='Enter valid 10-digit account.';if(!name)name=nick||'Beneficiary';if(!nick)nick=name;let users=getUsers();if(users[userEmail].beneficiaries.find(b=>b.account===acct))return $('modalError').textContent='Already saved.';users[userEmail].beneficiaries.push({name,nickname:nick,account:acct,bank});saveUsers(users);render();$('modalWrap').classList.remove('show');alert('✅ Beneficiary saved!');};
}else if(modalMode==='receive'){
$('modalTitle').textContent='Receive payment';$('modalDesc').textContent='Share your account number.';
$('modalFields').innerHTML=`<div class="field"><label>YOUR ACCOUNT NUMBER</label><input value="${current().accountNumber}" readonly></div><div class="field"><label>YOUR NAME</label><input value="${esc(current().name)}" readonly></div><div class="field"><label>YOUR BALANCE</label><input value="${balanceText(current().balance)}" readonly></div>`;$('continue').textContent='Done';$('continue').style.display='block';$('continue').onclick=()=>$('modalWrap').classList.remove('show');
}else if(modalMode==='topup'){
$('modalTitle').textContent='Add Money';$('modalDesc').textContent='Demo top-up.';
$('modalFields').innerHTML=`<div class="field"><label>AMOUNT (₦)</label><input id="topAmount" type="number" min="1" placeholder="e.g 10000"></div><div class="field"><label>YOUR 4-DIGIT PIN</label><input id="topPin" type="password" inputmode="numeric" maxlength="4" placeholder="****"></div>`;$('continue').textContent='Add Money';$('continue').style.display='block';
$('continue').onclick=()=>{let users=getUsers(),me=users[userEmail],amt=Number($('topAmount').value),pin=$('topPin').value.trim();if(!amt||amt<1)return $('modalError').textContent='Enter valid amount.';if(pin!==me.txPin)return $('modalError').textContent='Wrong PIN.';if(me.frozen)return $('modalError').textContent='Account is frozen. Chat Admin 09046283315.';me.balance+=amt;let ref='TB'+Math.floor(100000+Math.random()*900000);let r={id:Date.now().toString(),type:'Top Up',amount:amt,status:'SUCCESS',reference:ref,date:new Date().toLocaleString(),counterparty:'Self',note:'Top up',senderName:me.name,senderAccount:me.accountNumber,receiverName:me.name,receiverAccount:me.accountNumber};me.records.push(r);saveUsers(users);render();receiptRecord=r;modalMode='receipt';renderModal();playPaymentSound('received');};
}else if(modalMode==='password'){
$('modalTitle').textContent='Change login password';$('modalDesc').textContent='Enter new password (8+ chars).';
$('modalFields').innerHTML=`<div class="field"><label>NEW PASSWORD</label><input id="newPassword" type="password"></div><div class="field"><label>CONFIRM PASSWORD</label><input id="confirmPassword" type="password"></div>`;$('continue').textContent='Save password';$('continue').style.display='block';
$('continue').onclick=()=>{let a=$('newPassword').value,b=$('confirmPassword').value;if(a.length<8||a!==b)return $('modalError').textContent='Passwords must match.';let users=getUsers();users[userEmail].password=a;saveUsers(users);$('modalWrap').classList.remove('show');};
}else if(modalMode==='pin'){
$('modalTitle').textContent='Change transaction PIN';$('modalDesc').textContent='Enter new 4-digit PIN.';
$('modalFields').innerHTML=`<div class="field"><label>NEW PIN</label><input id="newPin" type="password" inputmode="numeric" maxlength="4"></div><div class="field"><label>CONFIRM PIN</label><input id="confirmPin" type="password" inputmode="numeric" maxlength="4"></div>`;$('continue').textContent='Save PIN';$('continue').style.display='block';
$('continue').onclick=()=>{let a=$('newPin').value,b=$('confirmPin').value;if(!/^\d{4}$/.test(a)||a!==b)return $('modalError').textContent='PIN must be 4 digits.';let users=getUsers();users[userEmail].txPin=a;saveUsers(users);$('modalWrap').classList.remove('show');};
}else if(modalMode==='loginHistory'){
$('modalTitle').textContent='Login History';$('modalDesc').textContent='Recent logins.';
$('modalFields').innerHTML=`<div class="rowline"><div><b>Today • This device</b><div class="txsub">Lagos • iPhone • Success</div></div><span class="pill">Current</span></div>`;$('continue').textContent='Close';$('continue').style.display='block';$('continue').onclick=()=>$('modalWrap').classList.remove('show');
}else if(modalMode==='deleteAccount'){
$('modalTitle').textContent='Delete Account?';$('modalDesc').textContent='This go delete your profile.';
$('modalFields').innerHTML=`<div class="field"><label>TYPE DELETE</label><input id="deleteConfirm" placeholder="Type DELETE"></div>`;$('continue').textContent='Delete My Account';$('continue').style.display='block';
$('continue').onclick=()=>{if($('deleteConfirm').value!=='DELETE')return $('modalError').textContent='Type DELETE exactly.';let users=getUsers();delete users[userEmail];saveUsers(users);userEmail=null;$('modalWrap').classList.remove('show');$('app').classList.add('hidden');$('auth').classList.remove('hidden');alert('Account deleted.');};
}else if(modalMode==='editStatus'){
let r=receiptRecord;
$('modalTitle').textContent='Edit Transaction Status';$('modalDesc').textContent='Change status for '+esc(r.type)+' • '+esc(r.reference);
$('modalFields').innerHTML=`<div class="field"><label>CURRENT STATUS</label><input value="${esc(r.status)}" readonly></div><div class="field"><label>NEW STATUS</label><select id="newStatusSelect"><option value="SUCCESS" ${r.status==='SUCCESS'?'selected':''}>✅ SUCCESSFUL</option><option value="Pending" ${r.status==='Pending'?'selected':''}>⏳ PENDING</option><option value="Failed" ${r.status==='Failed'?'selected':''}>❌ FAILED</option></select></div>`;
$('continue').textContent='Save Status';$('continue').style.display='block';
$('continue').onclick=()=>{let ns=$('newStatusSelect').value;applyStatusChange(r.id,ns);};
}else if(modalMode==='receipt'){
let r=receiptRecord;let p=getParties(r);
let icon = r.status==='SUCCESS'?'✓':r.status==='Pending'?'⏳':'✕';
let iconClass = r.status==='SUCCESS'?'success':r.status==='Pending'?'success pending':'success failed';
$('modalTitle').textContent='Payment Receipt';$('modalDesc').textContent='T BANK - '+tierName(getTier());
$('modalFields').innerHTML=`<div class="receipt"><div class="${iconClass}">${icon}</div><h3 style="text-align:center;margin:8px 0">Payment ${esc(r.status)}</h3><div style="text-align:center;font-size:22px;font-weight:800;margin:10px 0">${fmt(r.amount)}</div>
<div class="receiptBox"><h4>👤 SENDER</h4><div class="receiptline"><span>Sender Name</span><b>${esc(p.senderName)}</b></div><div class="receiptline"><span>Sender Account</span><b>${esc(p.senderAcct)}</b></div></div>
<div class="receiptBox"><h4>👤 RECEIVER</h4><div class="receiptline"><span>Receiver Name</span><b>${esc(p.receiverName)}</b></div><div class="receiptline"><span>Receiver Account</span><b>${esc(p.receiverAcct)}</b></div></div>
<div class="receiptline"><span>Reference</span><b>${esc(r.reference)}</b></div><div class="receiptline"><span>Type</span><b>${esc(r.type)}</b></div><div class="receiptline"><span>Status</span><b>${esc(r.status)}</b></div><div class="receiptline"><span>Date</span><b>${esc(r.date)}</b></div><div class="receiptline"><span>Note</span><b>${esc(r.note||'-')}</b></div></div>
${isTier2()?`<div class="field" style="margin-top:16px"><label>CHANGE STATUS (TIER 2)</label><select id="receiptStatusSelect"><option value="SUCCESS" ${r.status==='SUCCESS'?'selected':''}>✅ SUCCESSFUL</option><option value="Pending" ${r.status==='Pending'?'selected':''}>⏳ PENDING</option><option value="Failed" ${r.status==='Failed'?'selected':''}>❌ FAILED</option></select></div><button class="btn secondary" style="width:100%" onclick="applyStatusChange('${r.id}', document.getElementById('receiptStatusSelect').value)">Update Status</button>`:`<button class="btn secondary" style="width:100%;margin-top:12px" onclick="openModal('upgrade')">🔒 Edit Status - Tier 2</button>`}`;
$('continue').style.display='none';$('saveRow').classList.remove('hidden');
$('saveReceiptBtn').onclick=()=>saveReceiptToPhone();$('printReceiptBtn').onclick=()=>{$('printArea').innerHTML=$('modalFields').innerHTML;window.print();};
}
}
function saveReceiptToPhone(){
let r=receiptRecord;if(!r)return;let p=getParties(r);
try{let c=document.createElement('canvas');c.width=760;c.height=860;let x=c.getContext('2d');x.fillStyle='#ffffff';x.fillRect(0,0,760,860);x.fillStyle='#d9b45e';x.fillRect(0,0,760,10);x.fillStyle='#111';x.font='900 34px Arial';x.textAlign='center';x.fillText('T BANK',380,70);x.font='14px Arial';x.fillStyle='#888';x.fillText('PAYMENT RECEIPT',380,95);x.fillStyle=r.status==='SUCCESS'?'#188650':r.status==='Pending'?'#b7791f':'#c0392b';x.font='bold 60px Arial';x.fillText(r.status==='SUCCESS'?'✓':r.status==='Pending'?'⏳':'✕',380,165);x.fillStyle='#111';x.font='bold 24px Arial';x.fillText('Payment '+r.status,380,210);x.font='bold 22px Arial';x.fillText(fmt(r.amount),380,245);x.font='16px Arial';x.textAlign='left';let rows=[['SENDER NAME',p.senderName],['SENDER ACCOUNT',String(p.senderAcct)],['RECEIVER NAME',p.receiverName],['RECEIVER ACCOUNT',String(p.receiverAcct)],['Reference',r.reference],['Type',r.type],['Status',r.status],['Date',r.date],['Note',r.note||'-']];let y=295;rows.forEach(row=>{x.fillStyle='#666';x.fillText(row[0],60,y);x.fillStyle='#111';x.font='bold 15px Arial';x.fillText(String(row[1]).slice(0,36),380,y);x.font='16px Arial';x.fillStyle='#ddd';x.fillRect(60,y+12,640,1);y+=42;});x.textAlign='center';x.fillStyle='#888';x.font='13px Arial';x.fillText('T BANK • Thank you',380,830);let a=document.createElement('a');a.download='T-BANK-Receipt-'+r.reference+'.png';a.href=c.toDataURL('image/png');document.body.appendChild(a);a.click();a.remove();$('saveMsg').textContent='✅ Receipt saved.';}catch(e){$('saveMsg').textContent='If download no show, tap Print / Save as PDF.';}
}
function doSend(){
let users=getUsers(),me=users[userEmail];
if(me.frozen) return $('modalError').textContent='Account is frozen. Chat Admin 09046283315 to get unfreeze code.';
let acc=$('recipientAccount').value.trim(),amt=Number($('payAmount').value),pin=$('payPin').value.trim(),note=$('payNote').value.trim();
if(!/^\d{10}$/.test(acc))return $('modalError').textContent='Enter valid 10-digit account.';
let found=findAccount(acc);if(!found)return $('modalError').textContent='Account not found.';
if(found.email===userEmail)return $('modalError').textContent='You cannot send to yourself.';
if(!amt||amt<1)return $('modalError').textContent='Enter valid amount.';
let limit=Math.min(me.dailyLimit||tierLimit(getTier()),tierLimit(getTier())); if(amt>limit) return $('modalError').textContent='Exceeds Tier limit ₦'+limit.toLocaleString()+'.';
if(amt>me.balance)return $('modalError').textContent='Insufficient balance. You have '+fmt(me.balance);
if(pin!==me.txPin)return $('modalError').textContent='Wrong PIN.';
let ref='TB'+Math.floor(100000+Math.random()*900000);let date=new Date().toLocaleString();
me.balance-=amt;users[found.email].balance=(users[found.email].balance||0)+amt;
let out={id:Date.now().toString(),type:'Sent payment',amount:amt,status:'SUCCESS',reference:ref,date,counterparty:found.name,note,senderName:me.name,senderAccount:me.accountNumber,receiverName:found.name,receiverAccount:found.accountNumber};
let inn={id:Date.now().toString()+'-in',type:'Received payment',amount:amt,status:'SUCCESS',reference:ref,date,counterparty:me.name,note,senderName:me.name,senderAccount:me.accountNumber,receiverName:found.name,receiverAccount:found.accountNumber};
me.records.push(out);users[found.email].records.push(inn);
let saveChk=$('saveBeneCheck');if(saveChk&&saveChk.checked){if(!me.beneficiaries)me.beneficiaries=[];if(!me.beneficiaries.find(b=>b.account===found.accountNumber)){if(getTier()>=2||me.beneficiaries.length<3) me.beneficiaries.push({name:found.name,nickname:found.name,account:found.accountNumber,bank:'T BANK'});}}
saveUsers(users);render();
receiptRecord=out;modalMode='receipt';renderModal();playPaymentSound('sent');setTimeout(()=>{receiptRecord=inn;playPaymentSound('received');},800);
}
function viewReceipt(id){let u=current();receiptRecord=u.records.find(r=>r.id===id);if(!receiptRecord)return;modalMode='receipt';$('modalWrap').classList.add('show');$('modalError').textContent='';$('saveRow').classList.add('hidden');renderModal();}
document.querySelectorAll('[data-open]').forEach(b=>b.onclick=()=>openModal(b.dataset.open));
updateSoundUI();
// Check expiry every minute while app is open
setInterval(()=>{ if(userEmail && getTier()===1 && current() && current().tierExpiresAt===null){} if(userEmail){ let wasTier2 = current() && current().tier===2; if(wasTier2 && checkTierExpiry()){ render(); alert('⏳ Your Tier 2 expired after 2 days. Back to Free Plan. Pay ₦5,000 again to renew.'); } } },60000);
</script>
</body>
</html>
