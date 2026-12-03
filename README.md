<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Jaydeep Tank | Full Stack Developer</title>
<meta name="description" content="Jaydeep Tank is a full stack developer with 2 years of experience building production web applications with React, Node.js, Express and PostgreSQL.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@700;800&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{--cream:#f5efe2;--ink:#17140d;--teal:#12b3a4;--coral:#ff5b57;--mustard:#ffc531;--violet:#6b5be6;--sky:#3aa0ff;--muted:#4a4538}
*{box-sizing:border-box}
body{margin:0;background:var(--cream);color:var(--ink);font:400 17px/1.55 'DM Sans',sans-serif;overflow-x:hidden}
a{color:inherit;text-decoration:none}
a:focus-visible{outline:3px solid var(--violet);outline-offset:3px}
.disp{font-family:'Bricolage Grotesque','DM Sans',sans-serif;letter-spacing:-.02em}
.wrap{max-width:1160px;margin:0 auto;padding:0 40px;position:relative;z-index:2}
.btn{display:inline-flex;align-items:center;padding:15px 28px;border-radius:14px;border:3px solid var(--ink);box-shadow:8px 8px 0 var(--ink);font:700 17px 'DM Sans',sans-serif;color:var(--ink);transition:transform .12s,box-shadow .12s}
.btn:hover{transform:translate(5px,5px);box-shadow:3px 3px 0 var(--ink)}
.coral{background:var(--coral)}.teal{background:var(--teal)}.mus{background:var(--mustard)}.vio{background:var(--violet);color:#fff}.sky{background:var(--sky)}.white{background:#fff}
.pill{display:inline-block;padding:7px 16px;border-radius:999px;border:3px solid var(--ink);box-shadow:5px 5px 0 var(--ink);background:var(--violet);color:#fff;font:700 14px 'DM Sans',sans-serif;letter-spacing:.05em;text-transform:uppercase}
.dot{display:inline-block;width:10px;height:10px;border-radius:50%;background:var(--mustard);border:2px solid var(--ink);margin-right:9px}
h1{font-size:72px;line-height:.98;font-weight:800;margin:26px 0 0;letter-spacing:-2.4px}
h2{font-size:44px;line-height:1.05;font-weight:800;margin:22px 0 0;letter-spacing:-1.4px}
h3{margin:0 0 8px;font-size:24px;font-weight:700;line-height:1.1}
.hl{position:relative;display:inline-block;z-index:0}
.hl::before{content:"";position:absolute;left:-6px;right:-6px;bottom:6px;height:24px;z-index:-1;transform:rotate(-1.5deg)}
.hl.m::before{background:var(--mustard)}.hl.t::before{background:var(--teal)}
.lead{font-size:19px;color:var(--muted);max-width:540px;margin:26px 0 0}
.top{padding-top:34px;padding-bottom:12px;display:flex;align-items:center;gap:12px;font-weight:800;font-size:24px}
.tile{width:42px;height:42px;border-radius:12px;background:var(--mustard);border:3px solid var(--ink);box-shadow:5px 5px 0 var(--ink);display:flex;align-items:center;justify-content:center;font-size:20px}
.hero{display:grid;grid-template-columns:1.05fr .95fr;gap:56px;align-items:center;padding-top:30px;padding-bottom:96px}
.ctas{display:flex;flex-wrap:wrap;gap:22px;margin-top:36px}
.mock{transform:rotate(-2deg);background:#fff;border:3px solid var(--ink);border-radius:22px;box-shadow:8px 8px 0 var(--ink);overflow:hidden}
.bar{display:flex;align-items:center;gap:8px;padding:13px 18px;background:var(--cream);border-bottom:3px solid var(--ink);font-weight:700;font-size:15px}
.bar i{width:14px;height:14px;border-radius:50%;border:2px solid var(--ink)}
.mb{padding:26px}
.chips{display:flex;flex-wrap:wrap;gap:9px}
.chips b{padding:5px 14px;border:2.5px solid var(--ink);border-radius:999px;font-size:15px;font-weight:700}
.strip{background:var(--ink);padding:26px 0;position:relative;z-index:2}
.strip .wrap{display:flex;align-items:center;justify-content:space-between;gap:30px;flex-wrap:wrap}
.strip small{color:var(--mustard);font-weight:700;font-size:14px;letter-spacing:.16em;text-transform:uppercase}
.marks{display:flex;gap:44px;flex-wrap:wrap;color:var(--cream);font-weight:700;font-size:22px;opacity:.88}
section.s{padding:100px 0 0}
.head{text-align:center}.head h2{max-width:760px;margin-left:auto;margin-right:auto}
.about{margin-top:56px;font-size:21px;line-height:1.5;max-width:860px;margin-left:auto;margin-right:auto}
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:36px;margin-top:56px}
.card{position:relative;overflow:hidden;background:#fff;border:3px solid var(--ink);border-radius:22px;box-shadow:8px 8px 0 var(--ink);padding:30px}
.card p{margin:0;color:var(--muted);font-size:15.5px}
.corner{position:absolute;right:-50px;bottom:-50px;width:160px;height:160px;border-radius:50%;opacity:.22}
.chip{width:62px;height:62px;border-radius:16px;border:3px solid var(--ink);box-shadow:5px 5px 0 var(--ink);display:flex;align-items:center;justify-content:center;margin-bottom:22px}
.stack{display:grid;gap:30px;margin-top:56px}
.srow{display:grid;grid-template-columns:200px 1fr;gap:24px;align-items:center;padding:24px 30px}
.srow h3{margin:0;font-size:22px}
.big{margin-top:110px;background:var(--coral);border:3px solid var(--ink);border-radius:28px;box-shadow:8px 8px 0 var(--ink);padding:60px 40px;text-align:center;position:relative;z-index:2}
.big h2{margin-top:0}
.big p{max-width:540px;margin:16px auto 0;font-size:19px}
.big .ctas{justify-content:center}
footer{padding:48px 0 40px;font-size:15px;font-weight:500;position:relative;z-index:2;text-align:center}
.cf{position:absolute;pointer-events:none;z-index:0}
.drift{animation:drift 9s ease-in-out infinite}.spin{animation:spin 26s linear infinite}.bob{animation:bob 5s ease-in-out infinite}.sway{animation:sway 6s ease-in-out infinite;transform-origin:50% 0}
@keyframes drift{0%,100%{transform:translate(0,0) rotate(0)}50%{transform:translate(14px,-22px) rotate(14deg)}}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes bob{0%,100%{transform:translateY(0)}50%{transform:translateY(-18px)}}
@keyframes sway{0%,100%{transform:rotate(-8deg)}50%{transform:rotate(8deg)}}
@media(prefers-reduced-motion:reduce){.drift,.spin,.bob,.sway{animation:none}}
@media(max-width:960px){.wrap{padding:0 22px}.hero{grid-template-columns:1fr;padding-bottom:64px}h1{font-size:48px}h2{font-size:34px}.grid3{grid-template-columns:1fr}.srow{grid-template-columns:1fr;gap:12px}section.s{padding-top:72px}.big{padding:44px 22px}.hm{display:none}.about{font-size:18px}}
</style>
</head>
<body>

<div style="position:absolute;top:0;left:0;right:0;height:880px;overflow:hidden;pointer-events:none" aria-hidden="true">
<svg class="cf drift" style="top:130px;left:3%" width="90" height="80" viewBox="0 0 90 80"><polygon points="45,8 84,72 6,72" fill="#ff5b57" stroke="#17140d" stroke-width="5" stroke-linejoin="round"/></svg>
<svg class="cf bob hm" style="top:600px;left:1.5%" width="110" height="110" viewBox="0 0 110 110"><path d="M6 104 L6 6 A98 98 0 0 1 104 104 Z" fill="#12b3a4" stroke="#17140d" stroke-width="5" stroke-linejoin="round"/></svg>
<svg class="cf spin" style="top:90px;left:47%" width="92" height="92" viewBox="0 0 92 92"><circle cx="46" cy="46" r="40" fill="#ffc531" stroke="#17140d" stroke-width="5"/><circle cx="46" cy="46" r="26" fill="none" stroke="#17140d" stroke-width="6" stroke-dasharray="1 10" stroke-linecap="round"/></svg>
<svg class="cf spin hm" style="top:590px;left:46%" width="80" height="80" viewBox="0 0 80 80"><polygon points="28,6 52,6 52,28 74,28 74,52 52,52 52,74 28,74 28,52 6,52 6,28 28,28" fill="#6b5be6" stroke="#17140d" stroke-width="5" stroke-linejoin="round"/></svg>
<svg class="cf sway hm" style="top:430px;right:2.5%" width="130" height="60" viewBox="0 0 130 60"><path d="M8 30 q 14 -28 28 0 t 28 0 t 28 0 t 28 0" fill="none" stroke="#17140d" stroke-width="8" stroke-linecap="round"/></svg>
<svg class="cf bob" style="top:750px;right:7%" width="120" height="66" viewBox="0 0 120 66"><path d="M6 60 A54 54 0 0 1 114 60 Z" fill="#ffc531" stroke="#17140d" stroke-width="5" stroke-linejoin="round"/></svg>
<svg class="cf bob" style="top:30px;right:5%" width="110" height="50" viewBox="0 0 110 50"><polyline points="8,40 30,10 52,40 74,10 96,40" fill="none" stroke="#17140d" stroke-width="15" stroke-linejoin="round" stroke-linecap="round"/><polyline points="8,40 30,10 52,40 74,10 96,40" fill="none" stroke="#3aa0ff" stroke-width="7" stroke-linejoin="round" stroke-linecap="round"/></svg>
<svg class="cf spin hm" style="top:760px;left:29%" width="84" height="84" viewBox="0 0 84 84"><defs><pattern id="stp" width="12" height="12" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><rect width="12" height="12" fill="#ff5b57"/><rect width="5" height="12" fill="#17140d"/></pattern></defs><circle cx="42" cy="42" r="37" fill="url(#stp)" stroke="#17140d" stroke-width="5"/></svg>
</div>

<div class="wrap">
<div class="top disp"><span class="tile" aria-hidden="true">J</span>Jaydeep</div>
<header class="hero">
<div>
<span class="pill"><span class="dot"></span>Full Stack Developer</span>
<h1 class="disp">Hi, I’m Jaydeep. I build web apps that <span class="hl m">actually</span> <span class="hl t">work.</span></h1>
<p class="lead">Two years of building production web applications: React on the front end, Node.js and Express APIs behind it, PostgreSQL for data, Linux for deployment.</p>
<div class="ctas">
<a class="btn coral" href="#connect">Say hello</a>
<a class="btn white" href="https://github.com/jaydeeptank28" target="_blank" rel="noopener">My GitHub</a>
</div>
</div>
<div class="mock">
<div class="bar"><i style="background:#ff5b57"></i><i style="background:#ffc531"></i><i style="background:#12b3a4"></i><span style="margin-left:10px">jaydeeptank28 / README.md</span></div>
<div class="mb">
<div class="disp" style="font-size:26px;font-weight:700;line-height:1.1">Jaydeep Tank</div>
<div style="color:var(--muted);font-weight:500;margin:4px 0 18px">Full Stack Developer, 2 years of experience</div>
<div class="chips"><b style="background:var(--mustard)">React</b><b style="background:var(--coral)">Node.js</b><b style="background:var(--violet);color:#fff">Express</b><b style="background:var(--teal)">PostgreSQL</b><b style="background:var(--sky)">Linux</b></div>
</div>
</div>
</header>
</div>

<div class="strip"><div class="wrap">
<small>Main stack</small>
<div class="marks disp"><span>React</span><span>Node.js</span><span>Express</span><span>PostgreSQL</span><span>Linux</span></div>
</div></div>

<main>
<section class="s wrap">
<div class="head"><span class="pill">About</span><h2 class="disp">One developer, the whole stack.</h2></div>
<p class="about">I’m a full stack developer with 2 years of experience building production web applications. I work across the whole stack: React on the front end, Node.js and Express APIs behind it, PostgreSQL for data, and Linux for deployment.</p>
</section>

<section class="s wrap">
<div class="head"><span class="pill">What I build</span><h2 class="disp">Six kinds of things I ship.</h2></div>
<div class="grid3">
<div class="card"><div class="chip coral"><svg width="30" height="30" viewBox="0 0 30 30" aria-hidden="true"><rect x="5" y="5" width="8" height="8" rx="2" fill="none" stroke="#fff" stroke-width="3"/><rect x="17" y="5" width="8" height="8" rx="2" fill="none" stroke="#fff" stroke-width="3"/><rect x="5" y="17" width="20" height="8" rx="2" fill="none" stroke="#fff" stroke-width="3"/></svg></div>
<h3 class="disp">CRM and business modules</h3><p>Leads, tasks, attendance, leaves and expenses, with role-based access control.</p><span class="corner coral"></span></div>
<div class="card"><div class="chip teal"><svg width="30" height="30" viewBox="0 0 30 30" aria-hidden="true"><path d="M5 11h16l-4-4M25 19H9l4 4" fill="none" stroke="#fff" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
<h3 class="disp">Workflow automation</h3><p>Triggers, conditions, recurring tasks, scheduling, reminders and notifications.</p><span class="corner teal"></span></div>
<div class="card"><div class="chip vio"><svg width="30" height="30" viewBox="0 0 30 30" aria-hidden="true"><path d="M4 7h22v14H14l-6 5v-5H4z" fill="none" stroke="#fff" stroke-width="3" stroke-linejoin="round"/></svg></div>
<h3 class="disp">Communication tools</h3><p>Email, SMS, WhatsApp, RCS and AI-powered calling, with campaigns and follow-ups.</p><span class="corner vio"></span></div>
<div class="card"><div class="chip sky"><svg width="30" height="30" viewBox="0 0 30 30" aria-hidden="true"><path d="M9 9 3 15l6 6M21 9l6 6-6 6M17 6l-4 18" fill="none" stroke="#fff" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
<h3 class="disp">Integrations</h3><p>Google Calendar, AWS S3, e-signature providers, IMAP/SMTP and external REST APIs.</p><span class="corner sky"></span></div>
<div class="card"><div class="chip mus"><svg width="30" height="30" viewBox="0 0 30 30" aria-hidden="true"><ellipse cx="15" cy="8" rx="9" ry="4" fill="none" stroke="#17140d" stroke-width="3"/><path d="M6 8v14c0 2.2 4 4 9 4s9-1.8 9-4V8M6 15c0 2.2 4 4 9 4s9-1.8 9-4" fill="none" stroke="#17140d" stroke-width="3"/></svg></div>
<h3 class="disp">Data tools</h3><p>Automated scraping with proxy rotation for lead generation.</p><span class="corner mus"></span></div>
<div class="card"><div class="chip coral"><svg width="30" height="30" viewBox="0 0 30 30" aria-hidden="true"><rect x="3" y="5" width="24" height="20" rx="3" fill="none" stroke="#fff" stroke-width="3"/><path d="M3 11h24" stroke="#fff" stroke-width="3"/></svg></div>
<h3 class="disp">Business websites</h3><p>Responsive, SEO-ready sites with analytics and deployment.</p><span class="corner coral"></span></div>
</div>
</section>

<section class="s wrap">
<div class="head"><span class="pill">Tech stack</span><h2 class="disp">What I work with.</h2></div>
<div class="stack">
<div class="card srow"><h3 class="disp">Frontend</h3><div class="chips"><b style="background:var(--mustard)">React</b><b style="background:var(--mustard)">Vite</b><b style="background:var(--mustard)">HTML5</b><b style="background:var(--mustard)">CSS3</b><b style="background:var(--mustard)">Tailwind CSS</b><b style="background:var(--mustard)">Bootstrap</b><b style="background:var(--mustard)">MUI</b></div></div>
<div class="card srow"><h3 class="disp">Backend</h3><div class="chips"><b style="background:var(--coral)">JavaScript</b><b style="background:var(--coral)">Node.js</b><b style="background:var(--coral)">Express.js</b><b style="background:var(--coral)">Socket.io</b></div></div>
<div class="card srow"><h3 class="disp">Database</h3><div class="chips"><b style="background:var(--teal)">PostgreSQL</b><b style="background:var(--teal)">MongoDB</b></div></div>
<div class="card srow"><h3 class="disp">Cloud and DevOps</h3><div class="chips"><b style="background:var(--sky)">AWS S3</b><b style="background:var(--sky)">Linux</b><b style="background:var(--sky)">Apache</b><b style="background:var(--sky)">Netlify</b></div></div>
<div class="card srow"><h3 class="disp">Tools</h3><div class="chips"><b style="background:var(--violet);color:#fff">Git</b><b style="background:var(--violet);color:#fff">GitHub</b><b style="background:var(--violet);color:#fff">Postman</b><b style="background:var(--violet);color:#fff">npm</b></div></div>
</div>
</section>

<section class="wrap" id="connect">
<div class="big">
<h2 class="disp">Let’s connect.</h2>
<p>Got a project, a role or a question about something I’ve built? Pick whichever channel suits you.</p>
<div class="ctas">
<a class="btn white" href="mailto:jaydeeptank61@gmail.com">Email</a>
<a class="btn teal" href="https://linkedin.com/in/jaydeep-tank" target="_blank" rel="noopener">LinkedIn</a>
<a class="btn vio" href="https://github.com/jaydeeptank28" target="_blank" rel="noopener">GitHub</a>
<a class="btn mus" href="https://x.com/Jaydeep2628" target="_blank" rel="noopener">X</a>
</div>
</div>
</section>
</main>

<footer>© 2026 Jaydeep Tank</footer>
</body>
</html>
