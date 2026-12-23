[index (1).html](https://github.com/user-attachments/files/36764293/index.1.html)
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Ruang Kuliah</title>
<style>
:root{--green:#146c47;--board:#123d2e;--mint:#d9f2e3;--lime:#c8f169;--yellow:#ffe978;--paper:#fffdf6;--ink:#17261f;--muted:#64736b;--coral:#c93f35;--hand:"Segoe Print","Bradley Hand","Comic Sans MS","Comic Neue",cursive}
*{box-sizing:border-box}
body{margin:0;color:var(--ink);font:15px/1.55 ui-rounded,"SF Pro Rounded",Nunito,"Segoe UI",system-ui,sans-serif;background:var(--paper) radial-gradient(#146c4724 1.3px,transparent 1.4px) 0 0/22px 22px;min-height:100vh}
button,input,textarea,select{font:inherit}
button{cursor:pointer;border:2px solid var(--ink);border-radius:14px;padding:11px 16px;background:var(--lime);color:var(--ink);font-weight:800;box-shadow:3px 3px 0 var(--ink);transition:transform .12s,box-shadow .12s}
button:hover{transform:translate(-1px,-1px);box-shadow:5px 5px 0 var(--ink)}button:active{transform:translate(3px,3px);box-shadow:0 0 0 var(--ink)}
button:focus-visible,input:focus,textarea:focus,select:focus{outline:3px solid #2bb673;outline-offset:2px}
button.secondary{background:#fff}button.outline{background:var(--yellow)}button.danger{background:#ffd5d1;color:#8c1d16}
.wrap{max-width:980px;margin:auto;padding:22px 16px 130px}
.card{position:relative;background:#fff;border:2px solid var(--ink);border-radius:20px;padding:20px;margin:18px 0;box-shadow:6px 6px 0 #146c4730}
h1,h2,h3,p{margin-top:0}h1{font-size:30px;line-height:1.15;letter-spacing:-.02em}h2{font-size:20px}h3{font-size:16px}
.muted{color:var(--muted);font-size:13px}.hidden{display:none!important}
input,textarea,select{width:100%;border:2px solid #b9cbc0;border-radius:12px;padding:11px 12px;margin:5px 0 13px;background:#fff;color:var(--ink)}
textarea{min-height:90px;resize:vertical}label{font-weight:800;font-size:13px}
input[type=file]{border-style:dashed;border-color:var(--green);background:var(--mint);padding:22px 12px}
.row{display:flex;gap:12px;align-items:center;flex-wrap:wrap}.between{justify-content:space-between}.grow{flex:1}
.error{color:var(--coral);font-size:13px;min-height:1em;font-weight:700}
.notice{padding:13px 15px;border:2px dashed var(--green);border-radius:14px;background:var(--mint);margin:12px 0;color:#0f4d32}

/* login & daftar: papan tulis */
.login{max-width:430px;margin:3vh auto;overflow:hidden;background:#fff}
.login::before{content:"Halo, pejuang SKS!\A belajar · kumpulkan · lulus";white-space:pre;display:block;margin:-20px -20px 20px;padding:30px 22px 34px;text-align:center;color:#f4fff8;font:700 19px/1.7 var(--hand);background:var(--board) radial-gradient(#ffffff14 1px,transparent 1px) 0 0/9px 9px;border-bottom:10px solid #b9854f}
.login h1{margin-bottom:4px;text-align:center}.login>.muted{text-align:center}

/* kepala halaman */
main>.row.between:first-child{background:var(--board);color:#fff;border:8px solid #b9854f;border-radius:18px;padding:18px 20px;box-shadow:0 8px 0 #146c4722}
main>.row.between:first-child h1{margin:0;font-family:var(--hand)}main>.row.between:first-child .muted{color:#bfe6cf}
.pill{display:inline-block;border:2px solid var(--ink);border-radius:30px;padding:2px 11px;background:#fff;color:var(--ink);font-size:12px;font-weight:800}
#rolePill{background:var(--lime);transform:rotate(4deg)}

/* beranda: kertas bergaris */
#homePage .card:first-child{background:var(--mint)}
#homePage .card:first-child .grow{background:#fff;border:2px solid var(--ink);border-radius:16px;padding:12px 16px;transform:rotate(-1.2deg)}
#homePage .card:first-child .grow:last-child{background:var(--yellow);transform:rotate(1.4deg)}
#homePage .card:first-child b{font-size:42px;line-height:1.1;font-family:var(--hand)}
#homePage .card+.card{background:repeating-linear-gradient(#fff 0 31px,#cfe0f0 31px 32px);border-left:8px double var(--coral)}
.card+.card>h2:first-child::before,#homePage h2::before{content:"✦ ";color:var(--green)}

/* tugas: catatan tempel */
#tasksPage>.row h2{font-family:var(--hand);font-size:25px;margin:18px 0 0}
.task{display:grid;grid-template-columns:118px 1fr;gap:18px;align-items:stretch;background:transparent;border:0;box-shadow:none;padding:0;margin:28px 0}
.taskgo{background:var(--green);color:#fff;display:grid;place-content:center;gap:8px;border-radius:18px;text-align:center;min-height:120px;font-size:13px}
.taskgo::before{content:"➜";font-size:30px;line-height:1}
.taskinfo{position:relative;background:var(--yellow);padding:22px 18px 16px;border-radius:4px 4px 30px 4px;box-shadow:4px 8px 16px #5c4a0030;transform:rotate(.7deg);overflow-wrap:anywhere}
.task:nth-child(even) .taskinfo{transform:rotate(-.8deg)}
.taskinfo::before{content:"";position:absolute;top:-10px;left:50%;width:86px;height:22px;margin-left:-43px;background:#ffffffaa;border:1px solid #0000000f;transform:rotate(-3deg)}
.taskinfo b{font-size:17px}

/* nilai: stempel */
#taskGrade{border:4px double var(--coral);color:var(--coral);background:#fff;text-align:center;font:700 17px/1.7 var(--hand);transform:rotate(-2deg);max-width:340px;margin:18px auto;overflow-wrap:anywhere}
#gradingList .card{box-shadow:4px 4px 0 var(--yellow)}
#gradeContent p{border-left:6px solid var(--lime);padding-left:12px;color:var(--ink);font-size:15px}
table{border-collapse:collapse;width:100%;font-size:13px}td,th{padding:10px;border-bottom:2px dashed #cbdad0;text-align:left}th{background:var(--mint)}

/* navigasi mengambang */
nav{position:fixed;bottom:12px;left:50%;transform:translateX(-50%);width:min(520px,calc(100% - 20px));display:flex;gap:4px;padding:7px;background:var(--board);border:2px solid var(--ink);border-radius:26px;box-shadow:0 10px 30px #0b2a1e55;z-index:5}
nav button{flex:1;background:transparent;color:#cfeadb;border:0;box-shadow:none;border-radius:19px;padding:8px 2px;font-size:12px}
nav button:hover,nav button:active{box-shadow:none;transform:none;background:#ffffff18}
nav button.active,nav button.active:hover{background:var(--lime);color:var(--ink)}
nav svg{width:23px;height:23px;display:block;margin:0 auto 2px;fill:none;stroke:currentColor;stroke-width:2.2;stroke-linecap:round;stroke-linejoin:round}

.modal{position:fixed;inset:0;background:#0b2a1ecc;display:grid;place-items:center;padding:18px;z-index:10;overflow:auto}
.modalbox{background:var(--paper);border:2px solid var(--ink);border-radius:22px;padding:24px;width:min(420px,100%);box-shadow:8px 8px 0 var(--lime)}
.confetti{position:fixed;top:-12px;width:9px;height:14px;z-index:20;pointer-events:none;animation:jatuh 1.8s ease-in forwards}
@keyframes jatuh{to{transform:translateY(105vh) rotate(720deg)}}
section:not(.hidden){animation:masuk .3s ease-out}@keyframes masuk{from{opacity:0;transform:translateY(12px)}}
@media(max-width:560px){.wrap{padding:14px 12px 120px}.task{grid-template-columns:84px 1fr;gap:12px}.card{padding:16px}.login::before{margin:-16px -16px 18px}.taskgo{font-size:11px;padding:8px 4px}h1{font-size:25px}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style></head>
<body>
<div id="loginView" class="wrap">
 <form class="card login" onsubmit="event.preventDefault();loginStudent()">
  <h1>Ruang Kuliah</h1><p class="muted">Portal tugas, absensi, dan nilai perkuliahan</p>
  <div id="loginNotice" class="notice hidden" role="status"></div>
  <label for="loginId">NIM</label><input id="loginId" placeholder="Masukkan NIM" autocomplete="username">
  <label for="loginPass">Password</label><input id="loginPass" type="password" placeholder="Masukkan password" autocomplete="current-password">
  <p id="loginError" class="error" role="alert"></p>
  <button type="submit" style="width:100%">Masuk sebagai Mahasiswa</button>
  <button type="button" class="secondary" style="width:100%;margin-top:9px" onclick="showLecturerGate()">Masuk sebagai Dosen</button>
  <button type="button" class="outline" style="width:100%;margin-top:9px" onclick="showRegister()">Buat Akun</button>
 </form>
</div>
<div id="registerView" class="wrap hidden">
 <form class="card login" onsubmit="event.preventDefault();register()">
  <h1>Buat Akun Mahasiswa</h1><p class="muted">Daftar sekali, lalu masuk dengan NIM dan password Anda.</p>
  <label for="regName">Nama lengkap</label><input id="regName" autocomplete="name">
  <label for="regNim">NIM</label><input id="regNim" autocomplete="username">
  <label for="regPass">Password (minimal 6 karakter)</label><input id="regPass" type="password" autocomplete="new-password">
  <label for="regPass2">Konfirmasi password</label><input id="regPass2" type="password" autocomplete="new-password">
  <p id="registerError" class="error" role="alert"></p>
  <button type="submit" style="width:100%">Daftar</button>
  <button type="button" class="secondary" style="width:100%;margin-top:9px" onclick="showLogin()">Kembali ke Login</button>
 </form>
</div>
<div id="appView" class="hidden">
 <main class="wrap">
  <div class="row between"><div><h1 id="pageTitle">Beranda</h1><div id="welcome" class="muted"></div></div><span class="pill" id="rolePill"></span></div>
  <section id="homePage">
   <div class="card"><h2>Ringkasan perkuliahan</h2><p class="muted">Pantau aktivitas mata kuliah dari satu tempat.</p><div class="row"><div class="grow"><b id="taskCount">0</b><div class="muted">Tugas tersedia</div></div><div class="grow"><b id="attendanceCount">0</b><div class="muted">Riwayat absensi</div></div></div></div>
   <div class="card"><h2>Tugas terbaru</h2><div id="homeTasks"></div></div>
   <div class="card"><h2>Histori absensi</h2><div id="homeAttendance"></div></div>
  </section>
  <section id="tasksPage" class="hidden"><div class="row between"><h2>Daftar tugas</h2><button id="addTaskBtn" class="hidden" onclick="openCreateTask()">+ Buat tugas</button></div><div id="taskList"></div></section>
  <section id="submitPage" class="hidden"><button class="secondary" onclick="showPage('tasks')">← Kembali ke tugas</button><div class="card"><h2 id="submitTitle"></h2><p id="submitDescription"></p><p class="muted" id="submitDeadline"></p><div id="submitForm"><label>Unggah berkas tugas</label><input id="taskFile" type="file" accept=".pdf,.doc,.docx,.ppt,.pptx,.xls,.xlsx,.zip,.jpg,.png"><p class="muted">Pilih berkas dari perangkat. Pada versi demo ini, berkas tidak dikirim ke server.</p><button onclick="submitTask()">Kumpulkan tugas</button></div><div id="submissionStatus" class="notice hidden"></div><div id="taskGrade" class="notice hidden"></div><div id="gradingPanel" class="hidden"><h3>Penilaian tugas</h3><div id="gradingList"></div></div></div></section>
  <section id="attendancePage" class="hidden"><div class="card"><h2>Absensi perkuliahan</h2><p id="attendanceSession" class="muted"></p><div id="studentAttendance"><label>Status kehadiran</label><select id="attendanceChoice"><option>Hadir</option><option>Izin</option><option>Sakit</option></select><button onclick="markAttendance()">Kirim absensi</button></div><div id="lecturerAttendance" class="hidden"><button onclick="toggleSession()" id="sessionBtn">Buka sesi absensi</button><h3 style="margin-top:18px">Rekap absensi</h3><div id="attendanceTable"></div></div></div></section>
  <section id="accountPage" class="hidden"><div class="card"><h2>Informasi akun</h2><p><b>Nama / ID:</b> <span id="accountName"></span></p><p><b>Peran:</b> <span id="accountRole"></span></p><p><b>Mata kuliah:</b> Pengantar Perkuliahan</p><button class="secondary" onclick="logout()">Keluar dari akun</button></div>
   <div class="card" id="gradeCard"><h2>Riwayat nilai</h2><div id="gradeContent" class="muted">Belum ada nilai yang diinput.</div></div>
   <div class="card hidden" id="lecturerTools"><h2>Pengelolaan nilai mahasiswa</h2><label for="gradeStudent">Mahasiswa terdaftar</label><select id="gradeStudent"></select><label>Nilai (0–100)</label><input id="gradeValue" type="number" min="0" max="100"><button onclick="saveGrade()">Simpan nilai</button><div id="gradeTable"></div></div>
  </section>
 </main>
 <nav><button id="nav-home" class="active" onclick="showPage('home')"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 11 12 3l9 8v10h-6v-6H9v6H3z"/></svg>Beranda</button><button id="nav-tasks" onclick="showPage('tasks')"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M9 3h6v4H9zM9 5H5v16h14V5h-4M8 14l3 3 5-6"/></svg>Tugas</button><button id="nav-attendance" onclick="showPage('attendance')"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="5" width="18" height="16" rx="3"/><path d="M3 10h18M8 3v4M16 3v4M8 15l3 3 5-5"/></svg>Absen</button><button id="nav-account" onclick="showPage('account')"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 4-6 8-6s8 2 8 6"/></svg>Akun</button></nav>
</div>
<div id="lecturerModal" class="modal hidden"><div class="modalbox"><h2>Akses dosen</h2><p class="muted">Masukkan password akses dosen.</p><input id="lecturerPassword" type="password" placeholder="Password dosen"><div class="row"><button onclick="verifyLecturer()">Lanjutkan</button><button class="secondary" onclick="closeLecturerGate()">Batal</button></div><p id="gateError" class="muted"></p></div></div>
<div id="taskModal" class="modal hidden"><div class="modalbox"><h2>Buat tugas baru</h2><label>Judul tugas</label><input id="newTitle"><label>Deskripsi / instruksi</label><textarea id="newDescription"></textarea><label>Batas pengumpulan</label><input id="newDeadline" type="datetime-local"><div class="row"><button onclick="createTask()">Simpan tugas</button><button class="secondary" onclick="closeCreateTask()">Batal</button></div></div></div>
<script>
const KEY='ruangKuliahDemo_v1';
function load(){let d=null;try{d=JSON.parse(localStorage.getItem(KEY))}catch(e){}
 d=d||(typeof data==='object'&&data)||{tasks:[{id:1,title:'Tugas 1 - Pengantar',description:'Buat rangkuman materi pertemuan pertama.',deadline:'2027-01-10T23:59',submissions:{}}],attendance:[],grades:{},sessionOpen:false};
 d.accounts=d.accounts||{};return d}
var data;data=load();
let user=null,currentTask=null;
function persist(){localStorage.setItem(KEY,JSON.stringify(data))}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function showLecturerGate(){document.getElementById('lecturerModal').classList.remove('hidden')}
function closeLecturerGate(){document.getElementById('lecturerModal').classList.add('hidden')}
function verifyLecturer(){if($('lecturerPassword').value==='dosen123'){closeLecturerGate();enter({id:'DOSEN',name:'Dosen',role:'dosen'})}else $('gateError').textContent='Password dosen salah.'}
const $=id=>document.getElementById(id);
const normNim=v=>v.trim().toUpperCase();
const findAccount=nim=>Object.prototype.hasOwnProperty.call(data.accounts,nim)?data.accounts[nim]:null;
const studentName=nim=>findAccount(nim)?findAccount(nim).name+' ('+nim+')':nim;
async function hashPassword(pass,salt){const text=salt+':'+pass;
 if(window.crypto&&crypto.subtle){const buf=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(text));return Array.from(new Uint8Array(buf),b=>b.toString(16).padStart(2,'0')).join('')}
 let h=2166136261;for(const c of text)h=Math.imul(h^c.codePointAt(0),16777619);return 'f'+(h>>>0).toString(16)}
function showView(v){['loginView','registerView','appView'].forEach(x=>$(x).classList.toggle('hidden',x!==v))}
function showRegister(){['regName','regNim','regPass','regPass2'].forEach(x=>$(x).value='');$('registerError').textContent='';showView('registerView')}
function showLogin(nim,message){$('loginId').value=nim||'';$('loginPass').value='';$('loginError').textContent='';$('loginNotice').textContent=message||'';$('loginNotice').classList.toggle('hidden',!message);showView('loginView')}
async function register(){const name=$('regName').value.trim(),nim=normNim($('regNim').value),pass=$('regPass').value,pass2=$('regPass2').value,fail=m=>$('registerError').textContent=m;
 if(!name||!nim||!pass||!pass2)return fail('Semua kolom wajib diisi.');
 if(!/^(?=.*[0-9])[A-Z0-9.-]{4,20}$/.test(nim))return fail('NIM harus 4-20 karakter, berisi angka (boleh huruf, titik, atau strip).');
 if(pass.length<6)return fail('Password minimal 6 karakter.');
 if(pass!==pass2)return fail('Konfirmasi password tidak sama.');
 const salt=Date.now().toString(36)+Math.random().toString(36).slice(2);const hash=await hashPassword(pass,salt);
 data=load();
 if(findAccount(nim))return fail('NIM sudah terdaftar. Silakan login.');
 data.accounts[nim]={name,salt,hash};
 try{persist()}catch(e){delete data.accounts[nim];return fail('Akun gagal disimpan. Penyimpanan browser tidak tersedia.')}
 showLogin(nim,'Akun berhasil dibuat. Silakan login.')}
async function loginStudent(){const nim=normNim($('loginId').value),pass=$('loginPass').value,fail=m=>{$('loginNotice').classList.add('hidden');$('loginError').textContent=m};
 if(!nim||!pass)return fail('Isi NIM dan password terlebih dahulu.');
 data=load();const account=findAccount(nim);
 if(!account)return fail('NIM belum terdaftar. Silakan buat akun terlebih dahulu.');
 if(await hashPassword(pass,account.salt)!==account.hash)return fail('Password salah.');
 enter({id:nim,name:account.name,role:'mahasiswa'})}
function enter(u){user=u;const d=u.role==='dosen';showView('appView');$('welcome').textContent='Halo, '+u.name;$('rolePill').textContent=u.role.toUpperCase();$('accountName').textContent=d?u.name:u.name+' / '+u.id;$('accountRole').textContent=u.role;$('addTaskBtn').classList.toggle('hidden',!d);$('studentAttendance').classList.toggle('hidden',d);$('lecturerAttendance').classList.toggle('hidden',!d);$('lecturerTools').classList.toggle('hidden',!d);$('gradeCard').classList.toggle('hidden',d);$('gradeTable').innerHTML='';$('attendanceTable').innerHTML='';render();showPage('home')}
function logout(){user=null;$('taskFile').value='';showLogin()}
function showPage(p){['home','tasks','submit','attendance','account'].forEach(x=>document.getElementById(x+'Page').classList.toggle('hidden',x!==p));['home','tasks','attendance','account'].forEach(x=>document.getElementById('nav-'+x).classList.toggle('active',x===p));document.getElementById('pageTitle').textContent=({home:'Beranda',tasks:'Tugas',submit:'Pengumpulan Tugas',attendance:'Absensi',account:'Akun'})[p];if(p==='tasks')renderTasks();if(p==='attendance')renderAttendance();if(p==='account')renderGrades()}
function render(){document.getElementById('taskCount').textContent=data.tasks.length;document.getElementById('attendanceCount').textContent=data.attendance.filter(a=>user.role==='dosen'||a.student===user.id).length;document.getElementById('homeTasks').innerHTML=data.tasks.slice().reverse().slice(0,3).map(t=>`<p><b>${esc(t.title)}</b><br><span class="muted">Batas: ${esc(t.deadline||'Belum ditentukan')}</span></p>`).join('')||'<p class="muted">Belum ada tugas.</p>';let a=data.attendance.filter(x=>user.role==='dosen'||x.student===user.id).slice(-5).reverse();document.getElementById('homeAttendance').innerHTML=a.map(x=>`<p>${esc(studentName(x.student))} — ${esc(x.status)} <span class="muted">${esc(x.date)}</span></p>`).join('')||'<p class="muted">Belum ada histori absensi.</p>';renderTasks();renderAttendance()}
function renderTasks(){document.getElementById('taskList').innerHTML=data.tasks.map(t=>{let sub=t.submissions[user.id],g=gradeOf(t,user.id);return `<div class="task card"><button class="taskgo" onclick="openTask(${t.id})">${user.role==='dosen'?'LIHAT &amp; NILAI':'UNGGAH / LIHAT'}</button><div class="taskinfo"><b>${esc(t.title)}</b><p>${esc(t.description)}</p><small>Batas: ${esc(t.deadline||'Tidak ditentukan')}</small><br><span class="pill">${user.role==='dosen'?Object.keys(t.submissions).length+' mengumpulkan · '+Object.keys(t.grades||{}).length+' dinilai':g?'Sudah dinilai: '+g.value:sub?'Sudah dikumpulkan':'Belum dikumpulkan'}</span>${user.role==='dosen'?`<button class="danger" style="margin:8px 0 0" onclick="deleteTask(${t.id})">Hapus tugas</button>`:''}</div></div>`}).join('')||'<div class="card muted">Belum ada tugas.</div>'}
function openTask(id){currentTask=data.tasks.find(t=>t.id===id);if(!currentTask)return;document.getElementById('submitTitle').textContent=currentTask.title;document.getElementById('submitDescription').textContent=currentTask.description;document.getElementById('submitDeadline').textContent='Batas pengumpulan: '+(currentTask.deadline||'Tidak ditentukan');let sub=currentTask.submissions[user.id];document.getElementById('submitForm').classList.toggle('hidden',user.role==='dosen'||!!sub||!!gradeOf(currentTask,user.id));let status=document.getElementById('submissionStatus');status.classList.toggle('hidden',!sub);status.textContent=sub?'Tugas telah dikumpulkan. Nama berkas: '+sub.file+' | Waktu: '+sub.date:'';renderTaskGrade();showPage('submit')}
const gradeOf=(t,nim)=>t.grades&&Object.prototype.hasOwnProperty.call(t.grades,nim)?t.grades[nim]:null;
function renderTaskGrade(){const d=user.role==='dosen',g=d?null:gradeOf(currentTask,user.id),box=$('taskGrade');box.classList.toggle('hidden',!g);box.innerHTML=g?`<b>Nilai tugas: ${esc(g.value)}</b><br>${esc(g.comment||'Tanpa komentar.')}`:'';
 $('gradingPanel').classList.toggle('hidden',!d);if(!d){$('gradingList').innerHTML='';return}
 $('gradingList').innerHTML=Object.keys(data.accounts).map(n=>{const sub=currentTask.submissions[n],v=gradeOf(currentTask,n);return `<div class="card" data-nim="${esc(n)}"><b>${esc(studentName(n))}</b><p class="muted">${sub?'Berkas: '+esc(sub.file)+' | '+esc(sub.date):'Belum mengumpulkan'}</p><label>Nilai (0–100)</label><input class="tg-value" type="number" min="0" max="100" value="${v?esc(v.value):''}"><label>Komentar (opsional)</label><input class="tg-comment" value="${v?esc(v.comment):''}"><button onclick="saveTaskGrade(this)">Simpan nilai</button> <span class="muted tg-msg" role="status">${v?'Sudah dinilai':''}</span></div>`}).join('')||'<p class="muted">Belum ada mahasiswa yang membuat akun.</p>'}
function saveTaskGrade(btn){const card=btn.closest('[data-nim]'),raw=card.querySelector('.tg-value').value,value=Number(raw);if(raw===''||!Number.isFinite(value)||value<0||value>100){alert('Isi nilai 0–100.');return}
 currentTask.grades=currentTask.grades||{};currentTask.grades[card.dataset.nim]={value,comment:card.querySelector('.tg-comment').value.trim()};persist();card.querySelector('.tg-msg').textContent='Nilai tersimpan';renderTasks()}
function rayakan(){const w=['#146c47','#c8f169','#ffe978','#c93f35','#2bb673'];for(let i=0;i<60;i++){const c=document.createElement('i');c.className='confetti';c.style.cssText=`left:${Math.random()*100}vw;background:${w[i%5]};animation-delay:${Math.random()*.5}s`;document.body.appendChild(c);setTimeout(()=>c.remove(),2600)}}
function submitTask(){let f=document.getElementById('taskFile').files[0];if(!f){alert('Pilih berkas terlebih dahulu.');return}currentTask.submissions[user.id]={file:f.name,date:new Date().toLocaleString('id-ID')};persist();openTask(currentTask.id);render();rayakan()}
function openCreateTask(){document.getElementById('taskModal').classList.remove('hidden')}function closeCreateTask(){document.getElementById('taskModal').classList.add('hidden')}
function createTask(){let title=document.getElementById('newTitle').value.trim(),description=document.getElementById('newDescription').value.trim();if(!title){alert('Judul tugas wajib diisi.');return}data.tasks.push({id:Date.now(),title,description,deadline:document.getElementById('newDeadline').value,submissions:{}});persist();closeCreateTask();render()}
function deleteTask(id){if(confirm('Hapus tugas ini?')){data.tasks=data.tasks.filter(t=>t.id!==id);persist();render()}}
function toggleSession(){data.sessionOpen=!data.sessionOpen;persist();renderAttendance()}
function renderAttendance(){document.getElementById('attendanceSession').textContent=data.sessionOpen?'Sesi absensi sedang dibuka oleh dosen.':'Sesi absensi sedang ditutup.';let b=document.getElementById('sessionBtn');if(b)b.textContent=data.sessionOpen?'Tutup sesi absensi':'Buka sesi absensi';let rows=data.attendance.map(a=>`<tr><td>${esc(studentName(a.student))}</td><td>${esc(a.status)}</td><td>${esc(a.date)}</td></tr>`).join('');let table=document.getElementById('attendanceTable');if(table)table.innerHTML=`<table><tr><th>Mahasiswa</th><th>Status</th><th>Tanggal</th></tr>${rows}</table>`}
function markAttendance(){if(!data.sessionOpen){alert('Sesi absensi belum dibuka dosen.');return}let today=new Date().toLocaleDateString('id-ID');if(data.attendance.some(a=>a.student===user.id&&a.date===today)){alert('Absensi hari ini sudah tercatat.');return}data.attendance.push({student:user.id,status:document.getElementById('attendanceChoice').value,date:today});persist();render();alert('Absensi berhasil dicatat.')}
function saveGrade(){let student=document.getElementById('gradeStudent').value,raw=document.getElementById('gradeValue').value,value=Number(raw);if(!student||raw===''||!Number.isFinite(value)||value<0||value>100){alert('Pilih mahasiswa dan isi nilai 0–100.');return}data.grades[student]=value;persist();renderGrades();alert('Nilai tersimpan.')}
function renderGrades(){document.getElementById('gradeStudent').innerHTML=Object.keys(data.accounts).map(n=>`<option value="${esc(n)}">${esc(studentName(n))}</option>`).join('')||'<option value="">Belum ada mahasiswa terdaftar</option>';let mine=data.grades[user.id];document.getElementById('gradeContent').innerHTML=data.tasks.filter(t=>gradeOf(t,user.id)).map(t=>`<p><b>${esc(t.title)}: ${esc(gradeOf(t,user.id).value)}</b><br>${esc(gradeOf(t,user.id).comment)}</p>`).join('')+(mine===undefined?'':'<p><b>Nilai mata kuliah: '+esc(mine)+'</b></p>')||'Belum ada nilai yang diinput.';let gt=document.getElementById('gradeTable');if(gt)gt.innerHTML='<h3>Nilai tersimpan</h3><table><tr><th>Mahasiswa</th><th>Nilai</th></tr>'+Object.entries(data.grades).map(([k,v])=>`<tr><td>${esc(studentName(k))}</td><td>${v}</td></tr>`).join('')+'</table>'}
</script></body></html>
