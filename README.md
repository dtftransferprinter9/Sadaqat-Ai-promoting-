<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>SADAQAT AI — Craft Smarter. Prompt Better.</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700;900&family=Sora:wght@300;400;500;600&display=swap" rel="stylesheet"/>
<style>
:root{
  --bg:#0A0E27;
  --cyan:#00F0FF;
  --violet:#7B2FFF;
  --text:#F0F4FF;
  --surface:rgba(18,22,46,0.85);
  --glass:rgba(255,255,255,0.04);
  --border:rgba(0,240,255,0.15);
  --shadow:0 8px 32px rgba(0,0,0,0.5);
  --glow:0 0 20px rgba(0,240,255,0.4);
  --violet-glow:0 0 20px rgba(123,47,255,0.4);
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  font-family:'Sora',sans-serif;
  background:var(--bg);
  color:var(--text);
  min-height:100vh;
  overflow-x:hidden;
}
/* ─── PARTICLES ─── */
#particles{position:fixed;top:0;left:0;width:100%;height:100%;pointer-events:none;z-index:0;overflow:hidden}
.particle{
  position:absolute;
  border-radius:50%;
  animation:float linear infinite;
  opacity:0;
}
@keyframes float{
  0%{transform:translateY(110vh) translateX(0);opacity:0}
  10%{opacity:1}
  90%{opacity:0.6}
  100%{transform:translateY(-10vh) translateX(var(--drift));opacity:0}
}
/* ─── MESH GRADIENT ─── */
.mesh{
  position:fixed;top:0;left:0;width:100%;height:100%;
  background:
    radial-gradient(ellipse 60% 40% at 20% 20%,rgba(123,47,255,0.12) 0%,transparent 70%),
    radial-gradient(ellipse 40% 60% at 80% 80%,rgba(0,240,255,0.08) 0%,transparent 70%),
    radial-gradient(ellipse 50% 30% at 60% 10%,rgba(0,240,255,0.06) 0%,transparent 60%);
  pointer-events:none;z-index:0;animation:meshShift 15s ease-in-out infinite alternate;
}
@keyframes meshShift{
  0%{filter:hue-rotate(0deg)}
  100%{filter:hue-rotate(20deg)}
}
/* ─── LAYOUT ─── */
.page{display:none;position:relative;z-index:1;min-height:100vh}
.page.active{display:block}
/* ─── NAV ─── */
nav{
  position:fixed;top:0;left:0;right:0;z-index:1000;
  background:rgba(10,14,39,0.9);
  border-bottom:1px solid var(--border);
  backdrop-filter:blur(20px);
  padding:0 2rem;
  height:70px;
  display:flex;align-items:center;justify-content:space-between;
}
.nav-logo{
  font-family:'Orbitron',sans-serif;
  font-size:1.4rem;font-weight:900;
  background:linear-gradient(90deg,var(--cyan),var(--violet));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;
  letter-spacing:2px;cursor:pointer;
  text-shadow:none;
  position:relative;
}
.nav-logo::after{
  content:'AI';
  font-size:0.65rem;
  background:linear-gradient(90deg,var(--violet),var(--cyan));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;
  margin-left:2px;vertical-align:super;
}
.nav-links{display:flex;gap:0.2rem;align-items:center}
.nav-link{
  padding:0.45rem 0.9rem;
  border-radius:8px;
  cursor:pointer;
  font-size:0.82rem;
  font-weight:500;
  color:rgba(240,244,255,0.65);
  transition:all 0.25s;
  letter-spacing:0.5px;
  border:1px solid transparent;
}
.nav-link:hover,.nav-link.active-link{
  color:var(--cyan);
  background:rgba(0,240,255,0.07);
  border-color:var(--border);
}
.theme-toggle{
  width:38px;height:38px;border-radius:10px;
  background:var(--glass);border:1px solid var(--border);
  display:flex;align-items:center;justify-content:center;
  cursor:pointer;font-size:1rem;transition:all 0.25s;
  backdrop-filter:blur(10px);
}
.theme-toggle:hover{border-color:var(--cyan);box-shadow:var(--glow)}
/* ─── GLOW BUTTON ─── */
.btn-glow{
  display:inline-flex;align-items:center;gap:0.5rem;
  padding:0.8rem 2rem;
  background:linear-gradient(135deg,var(--cyan),var(--violet));
  color:#0A0E27;font-weight:700;font-size:0.9rem;
  border:none;border-radius:12px;cursor:pointer;
  font-family:'Sora',sans-serif;letter-spacing:0.5px;
  transition:all 0.3s;position:relative;overflow:hidden;
  box-shadow:0 4px 20px rgba(0,240,255,0.35);
}
.btn-glow::before{
  content:'';position:absolute;inset:-2px;
  background:linear-gradient(135deg,var(--cyan),var(--violet),var(--cyan));
  border-radius:14px;z-index:-1;
  animation:rotateBorder 3s linear infinite;
  opacity:0;transition:opacity 0.3s;
}
.btn-glow:hover::before{opacity:1}
.btn-glow:hover{transform:translateY(-2px);box-shadow:0 8px 30px rgba(0,240,255,0.5)}
@keyframes rotateBorder{0%{background-position:0%}100%{background-position:200%}}
.btn-outline{
  display:inline-flex;align-items:center;gap:0.5rem;
  padding:0.7rem 1.4rem;
  background:transparent;
  color:var(--cyan);font-weight:600;font-size:0.85rem;
  border:1px solid var(--border);border-radius:10px;cursor:pointer;
  font-family:'Sora',sans-serif;
  transition:all 0.25s;
}
.btn-outline:hover{background:rgba(0,240,255,0.08);border-color:var(--cyan);box-shadow:var(--glow)}
.btn-sm{
  padding:0.4rem 0.9rem;font-size:0.78rem;border-radius:8px;
  background:var(--glass);border:1px solid var(--border);
  color:var(--text);cursor:pointer;font-family:'Sora',sans-serif;
  transition:all 0.2s;display:inline-flex;align-items:center;gap:0.3rem;
}
.btn-sm:hover{border-color:var(--cyan);color:var(--cyan)}
/* ─── GLASS CARD ─── */
.card{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:16px;
  backdrop-filter:blur(20px);
  padding:1.5rem;
}
.card-glow:hover{
  border-color:rgba(0,240,255,0.3);
  box-shadow:0 0 30px rgba(0,240,255,0.1);
  transform:translateY(-3px);
  transition:all 0.3s;
}
/* ─── BADGE ─── */
.badge{
  display:inline-flex;align-items:center;gap:0.3rem;
  padding:0.2rem 0.65rem;border-radius:20px;font-size:0.7rem;font-weight:600;
  letter-spacing:0.5px;
}
.badge-cyan{background:rgba(0,240,255,0.12);color:var(--cyan);border:1px solid rgba(0,240,255,0.2)}
.badge-violet{background:rgba(123,47,255,0.15);color:#b06eff;border:1px solid rgba(123,47,255,0.25)}
.badge-green{background:rgba(0,255,150,0.12);color:#00ff96;border:1px solid rgba(0,255,150,0.2)}
/* ────────────────────────────────────
   HOME PAGE
──────────────────────────────────── */
#home{padding-top:70px}
.hero{
  min-height:calc(100vh - 70px);
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  text-align:center;padding:4rem 2rem;
  position:relative;
}
.hero-eyebrow{
  display:inline-flex;align-items:center;gap:0.5rem;
  background:rgba(0,240,255,0.06);
  border:1px solid rgba(0,240,255,0.2);
  border-radius:20px;padding:0.35rem 1rem;
  font-size:0.78rem;font-weight:500;color:var(--cyan);
  letter-spacing:1.5px;text-transform:uppercase;
  margin-bottom:2rem;
  animation:fadeInUp 0.8s ease both;
}
.hero-eyebrow::before{content:'⚡';font-size:0.8rem}
.hero-title{
  font-family:'Orbitron',sans-serif;
  font-size:clamp(3rem,8vw,7rem);
  font-weight:900;
  line-height:1;
  letter-spacing:-1px;
  margin-bottom:0.5rem;
  animation:fadeInUp 0.8s 0.1s ease both;
}
.hero-title .s{
  background:linear-gradient(135deg,var(--cyan) 0%,#00a8ff 50%,var(--violet) 100%);
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;
  display:inline-block;
  filter:drop-shadow(0 0 30px rgba(0,240,255,0.5));
  animation:titlePulse 3s ease-in-out infinite;
}
@keyframes titlePulse{
  0%,100%{filter:drop-shadow(0 0 20px rgba(0,240,255,0.4))}
  50%{filter:drop-shadow(0 0 50px rgba(0,240,255,0.7))}
}
.hero-ai{
  font-size:clamp(1.5rem,4vw,3.5rem);
  color:rgba(240,244,255,0.3);
  font-weight:400;letter-spacing:8px;
  display:block;
}
.hero-tagline{
  font-size:clamp(1rem,2vw,1.4rem);
  color:rgba(240,244,255,0.6);
  margin:1.5rem 0 0.5rem;
  animation:fadeInUp 0.8s 0.2s ease both;
  font-weight:300;
  letter-spacing:2px;
}
.hero-tagline span{color:var(--cyan);font-weight:600}
.hero-desc{
  max-width:600px;margin:0 auto 2.5rem;
  color:rgba(240,244,255,0.5);
  font-size:1rem;line-height:1.7;
  animation:fadeInUp 0.8s 0.3s ease both;
}
.hero-cta{animation:fadeInUp 0.8s 0.4s ease both}
.hero-stats{
  display:flex;gap:3rem;margin-top:4rem;
  animation:fadeInUp 0.8s 0.5s ease both;
}
.stat{text-align:center}
.stat-num{
  font-family:'Orbitron',sans-serif;
  font-size:1.8rem;font-weight:900;
  background:linear-gradient(90deg,var(--cyan),var(--violet));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;
}
.stat-label{font-size:0.75rem;color:rgba(240,244,255,0.4);margin-top:0.2rem;letter-spacing:1px}
.features-section{padding:6rem 2rem;max-width:1100px;margin:0 auto}
.section-header{text-align:center;margin-bottom:3.5rem}
.section-title{
  font-family:'Orbitron',sans-serif;
  font-size:clamp(1.5rem,3vw,2.2rem);
  font-weight:700;margin-bottom:0.75rem;
}
.section-title .accent{color:var(--cyan)}
.section-sub{color:rgba(240,244,255,0.5);font-size:0.95rem;max-width:500px;margin:0 auto}
.features-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:1.5rem}
.feature-card{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:20px;
  padding:2rem;
  backdrop-filter:blur(20px);
  transition:all 0.35s;
  position:relative;overflow:hidden;
}
.feature-card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:2px;
  background:linear-gradient(90deg,transparent,var(--cyan),transparent);
  opacity:0;transition:opacity 0.3s;
}
.feature-card:hover{transform:translateY(-6px);border-color:rgba(0,240,255,0.25);box-shadow:0 20px 50px rgba(0,0,0,0.4)}
.feature-card:hover::before{opacity:1}
.feature-icon{
  width:52px;height:52px;border-radius:14px;
  display:flex;align-items:center;justify-content:center;
  font-size:1.4rem;margin-bottom:1.25rem;
}
.fi-cyan{background:rgba(0,240,255,0.1);border:1px solid rgba(0,240,255,0.2)}
.fi-violet{background:rgba(123,47,255,0.12);border:1px solid rgba(123,47,255,0.2)}
.fi-green{background:rgba(0,255,150,0.1);border:1px solid rgba(0,255,150,0.2)}
.feature-title{font-weight:700;font-size:1.05rem;margin-bottom:0.6rem;font-family:'Orbitron',sans-serif;font-size:0.95rem;letter-spacing:0.5px}
.feature-desc{color:rgba(240,244,255,0.5);font-size:0.875rem;line-height:1.65}
@keyframes fadeInUp{
  from{opacity:0;transform:translateY(24px)}
  to{opacity:1;transform:translateY(0)}
}
/* ────────────────────────────────────
   DASHBOARD PAGE
──────────────────────────────────── */
#dashboard{padding-top:70px}
.dash-layout{
  display:grid;
  grid-template-columns:240px 1fr 360px;
  min-height:calc(100vh - 70px);
  gap:0;
}
/* Sidebar */
.sidebar{
  background:rgba(10,14,39,0.95);
  border-right:1px solid var(--border);
  padding:1.5rem 1rem;
  position:sticky;top:70px;height:calc(100vh - 70px);
  overflow-y:auto;
}
.sidebar-section-title{
  font-size:0.65rem;font-weight:600;letter-spacing:2px;
  color:rgba(240,244,255,0.3);text-transform:uppercase;
  padding:0 0.5rem;margin-bottom:0.75rem;margin-top:1.25rem;
}
.sidebar-section-title:first-child{margin-top:0}
.cat-item{
  display:flex;align-items:center;gap:0.7rem;
  padding:0.6rem 0.75rem;border-radius:10px;
  cursor:pointer;font-size:0.83rem;
  color:rgba(240,244,255,0.6);
  transition:all 0.2s;margin-bottom:2px;
}
.cat-item:hover,.cat-item.active{
  background:rgba(0,240,255,0.07);
  color:var(--cyan);
}
.cat-item.active{border-left:2px solid var(--cyan);padding-left:calc(0.75rem - 2px)}
.cat-icon{font-size:1rem;width:20px;text-align:center}
/* Center panel */
.center-panel{padding:1.5rem;overflow-y:auto;min-height:calc(100vh-70px)}
.panel-title{
  font-family:'Orbitron',sans-serif;font-size:1rem;font-weight:700;
  letter-spacing:1px;margin-bottom:1.5rem;
  display:flex;align-items:center;gap:0.75rem;
}
.panel-title::before{
  content:'';width:4px;height:20px;border-radius:2px;
  background:linear-gradient(180deg,var(--cyan),var(--violet));
}
.step-label{
  font-size:0.72rem;font-weight:600;letter-spacing:1.5px;
  text-transform:uppercase;color:var(--cyan);margin-bottom:0.5rem;
  display:flex;align-items:center;gap:0.5rem;
}
.step-label::before{
  content:attr(data-step);
  width:20px;height:20px;border-radius:6px;
  background:rgba(0,240,255,0.15);
  border:1px solid rgba(0,240,255,0.3);
  display:flex;align-items:center;justify-content:center;
  font-size:0.65rem;font-weight:700;
}
.form-group{margin-bottom:1.25rem}
select,textarea,input[type=text]{
  width:100%;
  background:rgba(18,22,46,0.8);
  border:1px solid var(--border);
  border-radius:10px;
  color:var(--text);
  font-family:'Sora',sans-serif;
  font-size:0.875rem;
  padding:0.7rem 1rem;
  outline:none;
  transition:border-color 0.25s,box-shadow 0.25s;
  appearance:none;
}
select:focus,textarea:focus,input[type=text]:focus{
  border-color:var(--cyan);
  box-shadow:0 0 0 3px rgba(0,240,255,0.08);
}
textarea{resize:vertical;min-height:90px;line-height:1.6}
select{background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%2300F0FF' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:right 12px center;padding-right:2.5rem;cursor:pointer}
select option{background:#0A0E27}
.tone-grid,.format-grid,.complexity-grid{display:flex;flex-wrap:wrap;gap:0.5rem}
.chip{
  padding:0.4rem 0.9rem;border-radius:20px;
  background:var(--glass);border:1px solid var(--border);
  font-size:0.78rem;cursor:pointer;
  color:rgba(240,244,255,0.6);
  transition:all 0.2s;font-family:'Sora',sans-serif;
}
.chip:hover,.chip.active{
  background:rgba(0,240,255,0.1);
  border-color:var(--cyan);color:var(--cyan);
}
.generate-btn{
  width:100%;padding:1rem;margin-top:0.75rem;
  background:linear-gradient(135deg,var(--cyan),var(--violet));
  border:none;border-radius:12px;
  color:#0A0E27;font-weight:800;font-size:0.95rem;
  font-family:'Orbitron',sans-serif;letter-spacing:1.5px;
  cursor:pointer;
  transition:all 0.3s;
  box-shadow:0 4px 25px rgba(0,240,255,0.3);
  position:relative;overflow:hidden;
}
.generate-btn::after{
  content:'';position:absolute;top:-50%;left:-60%;
  width:40%;height:200%;
  background:rgba(255,255,255,0.15);
  transform:skewX(-20deg);
  transition:left 0.5s;
}
.generate-btn:hover::after{left:120%}
.generate-btn:hover{transform:translateY(-2px);box-shadow:0 8px 35px rgba(0,240,255,0.5)}
.generate-btn:disabled{opacity:0.6;cursor:not-allowed;transform:none}
/* Right panel */
.right-panel{
  background:rgba(10,14,39,0.9);
  border-left:1px solid var(--border);
  padding:1.5rem;
  position:sticky;top:70px;height:calc(100vh - 70px);
  overflow-y:auto;display:flex;flex-direction:column;gap:1.25rem;
}
.output-box{
  background:rgba(0,0,0,0.4);
  border:1px solid var(--border);
  border-radius:12px;
  padding:1.25rem;
  font-family:'Courier New',monospace;
  font-size:0.8rem;
  line-height:1.8;
  color:rgba(240,244,255,0.85);
  min-height:300px;
  flex:1;
  overflow-y:auto;
  white-space:pre-wrap;
  word-break:break-word;
  transition:all 0.3s;
  position:relative;
}
.output-placeholder{
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  height:100%;min-height:260px;
  color:rgba(240,244,255,0.2);
  text-align:center;gap:0.75rem;
}
.output-placeholder .icon{font-size:3rem;opacity:0.3}
.output-placeholder p{font-size:0.82rem;font-family:'Sora',sans-serif}
.output-actions{display:flex;gap:0.5rem;flex-wrap:wrap}
.score-bar{
  background:rgba(0,0,0,0.3);
  border:1px solid var(--border);
  border-radius:10px;padding:1rem;
}
.score-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:0.75rem}
.score-title{font-size:0.75rem;font-weight:600;letter-spacing:1px;text-transform:uppercase;color:rgba(240,244,255,0.5)}
.score-value{font-family:'Orbitron',sans-serif;font-size:1.1rem;font-weight:700;color:var(--cyan)}
.score-track{
  height:6px;border-radius:3px;
  background:rgba(255,255,255,0.06);overflow:hidden;
}
.score-fill{
  height:100%;border-radius:3px;
  background:linear-gradient(90deg,var(--cyan),var(--violet));
  transition:width 1s cubic-bezier(0.4,0,0.2,1);
  width:0%;box-shadow:0 0 10px rgba(0,240,255,0.5);
}
.output-tags{display:flex;gap:0.5rem;flex-wrap:wrap}
/* ────────────────────────────────────
   LIBRARY PAGE
──────────────────────────────────── */
#library{padding:calc(70px + 2rem) 2rem 2rem;max-width:1200px;margin:0 auto}
.lib-search{
  display:flex;gap:1rem;margin-bottom:2rem;
  flex-wrap:wrap;align-items:center;
}
.search-input-wrap{
  flex:1;min-width:250px;position:relative;
}
.search-input-wrap::before{
  content:'🔍';position:absolute;left:12px;top:50%;transform:translateY(-50%);
  font-size:0.85rem;
}
.search-input-wrap input{padding-left:2.5rem}
.filter-chips{display:flex;gap:0.5rem;flex-wrap:wrap}
.lib-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:1.25rem}
.lib-card{
  background:var(--surface);border:1px solid var(--border);
  border-radius:14px;padding:1.25rem;
  backdrop-filter:blur(20px);transition:all 0.3s;
  display:flex;flex-direction:column;gap:0.75rem;cursor:pointer;
}
.lib-card:hover{transform:translateY(-4px);border-color:rgba(0,240,255,0.25);box-shadow:0 15px 40px rgba(0,0,0,0.4)}
.lib-card-title{font-weight:700;font-size:0.9rem;font-family:'Orbitron',sans-serif;letter-spacing:0.5px}
.lib-card-preview{
  font-size:0.78rem;color:rgba(240,244,255,0.5);line-height:1.6;
  display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden;
  font-family:'Courier New',monospace;
}
.lib-card-footer{display:flex;justify-content:space-between;align-items:center;margin-top:auto}
.featured-section{margin-bottom:3rem}
.featured-header{
  display:flex;align-items:center;gap:0.75rem;
  font-family:'Orbitron',sans-serif;font-size:0.85rem;font-weight:700;
  letter-spacing:1px;margin-bottom:1.25rem;
}
.featured-header::before{content:'⭐';font-size:1rem}
.featured-scroll{
  display:flex;gap:1rem;overflow-x:auto;padding-bottom:0.75rem;
}
.featured-scroll::-webkit-scrollbar{height:4px}
.featured-scroll::-webkit-scrollbar-track{background:rgba(255,255,255,0.05);border-radius:2px}
.featured-scroll::-webkit-scrollbar-thumb{background:var(--cyan);border-radius:2px}
/* ────────────────────────────────────
   PROMPT LAB
──────────────────────────────────── */
#lab{padding:calc(70px + 2rem) 2rem 2rem;max-width:1100px;margin:0 auto}
.lab-layout{display:grid;grid-template-columns:1fr 1fr;gap:1.5rem}
.lab-card{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:1.5rem;backdrop-filter:blur(20px)}
.lab-field{margin-bottom:1.1rem}
.lab-label{
  font-size:0.72rem;font-weight:600;letter-spacing:1.5px;
  text-transform:uppercase;color:rgba(240,244,255,0.5);
  margin-bottom:0.4rem;display:block;
}
.model-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:0.5rem;margin-top:0.5rem}
.model-chip{
  padding:0.5rem 0.4rem;border-radius:8px;
  background:var(--glass);border:1px solid var(--border);
  font-size:0.73rem;cursor:pointer;
  color:rgba(240,244,255,0.6);text-align:center;
  transition:all 0.2s;
}
.model-chip:hover,.model-chip.active{
  background:rgba(123,47,255,0.12);
  border-color:rgba(123,47,255,0.4);color:#b06eff;
}
.chain-step{
  background:rgba(0,0,0,0.2);border:1px solid var(--border);
  border-radius:10px;padding:1rem;margin-bottom:0.75rem;
  position:relative;
}
.chain-step-num{
  position:absolute;top:-8px;left:12px;
  background:var(--bg);padding:0 0.4rem;
  font-size:0.65rem;font-weight:700;color:var(--cyan);
  letter-spacing:1px;font-family:'Orbitron',sans-serif;
}
.chain-add{
  width:100%;padding:0.6rem;border-radius:8px;
  background:transparent;border:1px dashed rgba(0,240,255,0.2);
  color:rgba(0,240,255,0.5);cursor:pointer;font-size:0.82rem;
  font-family:'Sora',sans-serif;transition:all 0.2s;
}
.chain-add:hover{border-color:var(--cyan);color:var(--cyan);background:rgba(0,240,255,0.05)}
.live-preview{
  background:rgba(0,0,0,0.4);border:1px solid var(--border);
  border-radius:12px;padding:1.25rem;
  font-family:'Courier New',monospace;font-size:0.8rem;
  line-height:1.8;color:rgba(240,244,255,0.75);
  min-height:400px;white-space:pre-wrap;overflow-y:auto;
}
/* ────────────────────────────────────
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>SADAQAT AI — Craft Smarter. Prompt Better.</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700;900&family=Sora:wght@300;400;500;600&display=swap" rel="stylesheet"/>
<style>
:root{
  --bg:#0A0E27;
  --cyan:#00F0FF;
  --violet:#7B2FFF;
  --text:#F0F4FF;
  --surface:rgba(18,22,46,0.85);
  --glass:rgba(255,255,255,0.04);
  --border:rgba(0,240,255,0.15);
  --shadow:0 8px 32px rgba(0,0,0,0.5);
  --glow:0 0 20px rgba(0,240,255,0.4);
  --violet-glow:0 0 20px rgba(123,47,255,0.4);
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  font-family:'Sora',sans-serif;
  background:var(--bg);
  color:var(--text);
  min-height:100vh;
  overflow-x:hidden;
}
/* ─── PARTICLES ─── */
#particles{position:fixed;top:0;left:0;width:100%;height:100%;pointer-events:none;z-index:0;overflow:hidden}
.particle{
  position:absolute;
  border-radius:50%;
  animation:float linear infinite;
  opacity:0;
}
@keyframes float{
  0%{transform:translateY(110vh) translateX(0);opacity:0}
  10%{opacity:1}
  90%{opacity:0.6}
  100%{transform:translateY(-10vh) translateX(var(--drift));opacity:0}
}
/* ─── MESH GRADIENT ─── */
.mesh{
  position:fixed;top:0;left:0;width:100%;height:100%;
  background:
    radial-gradient(ellipse 60% 40% at 20% 20%,rgba(123,47,255,0.12) 0%,transparent 70%),
    radial-gradient(ellipse 40% 60% at 80% 80%,rgba(0,240,255,0.08) 0%,transparent 70%),
    radial-gradient(ellipse 50% 30% at 60% 10%,rgba(0,240,255,0.06) 0%,transparent 60%);
  pointer-events:none;z-index:0;animation:meshShift 15s ease-in-out infinite alternate;
}
@keyframes meshShift{
  0%{filter:hue-rotate(0deg)}
  100%{filter:hue-rotate(20deg)}
}
/* ─── LAYOUT ─── */
.page{display:none;position:relative;z-index:1;min-height:100vh}
.page.active{display:block}
/* ─── NAV ─── */
nav{
  position:fixed;top:0;left:0;right:0;z-index:1000;
  background:rgba(10,14,39,0.9);
  border-bottom:1px solid var(--border);
  backdrop-filter:blur(20px);
  padding:0 2rem;
  height:70px;
  display:flex;align-items:center;justify-content:space-between;
}
.nav-logo{
  font-family:'Orbitron',sans-serif;
  font-size:1.4rem;font-weight:900;
  background:linear-gradient(90deg,var(--cyan),var(--violet));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;
  letter-spacing:2px;cursor:pointer;
  text-shadow:none;
  position:relative;
}
.nav-logo::after{
  content:'AI';
  font-size:0.65rem;
  background:linear-gradient(90deg,var(--violet),var(--cyan));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;
  margin-left:2px;vertical-align:super;
}
.nav-links{display:flex;gap:0.2rem;align-items:center}
.nav-link{
  padding:0.45rem 0.9rem;
  border-radius:8px;
  cursor:pointer;
  font-size:0.82rem;
  font-weight:500;
  color:rgba(240,244,255,0.65);
  transition:all 0.25s;
  letter-spacing:0.5px;
  border:1px solid transparent;
}
.nav-link:hover,.nav-link.active-link{
  color:var(--cyan);
  background:rgba(0,240,255,0.07);
  border-color:var(--border);
}
.theme-toggle{
  width:38px;height:38px;border-radius:10px;
  background:var(--glass);border:1px solid var(--border);
  display:flex;align-items:center;justify-content:center;
  cursor:pointer;font-size:1rem;transition:all 0.25s;
  backdrop-filter:blur(10px);
}
.theme-toggle:hover{border-color:var(--cyan);box-shadow:var(--glow)}
/* ─── GLOW BUTTON ─── */
.btn-glow{
  display:inline-flex;align-items:center;gap:0.5rem;
  padding:0.8rem 2rem;
  background:linear-gradient(135deg,var(--cyan),var(--violet));
  color:#0A0E27;font-weight:700;font-size:0.9rem;
  border:none;border-radius:12px;cursor:pointer;
  font-family:'Sora',sans-serif;letter-spacing:0.5px;
  transition:all 0.3s;position:relative;overflow:hidden;
  box-shadow:0 4px 20px rgba(0,240,255,0.35);
}
.btn-glow::before{
  content:'';position:absolute;inset:-2px;
  background:linear-gradient(135deg,var(--cyan),var(--violet),var(--cyan));
  border-radius:14px;z-index:-1;
  animation:rotateBorder 3s linear infinite;
  opacity:0;transition:opacity 0.3s;
}
.btn-glow:hover::before{opacity:1}
.btn-glow:hover{transform:translateY(-2px);box-shadow:0 8px 30px rgba(0,240,255,0.5)}
@keyframes rotateBorder{0%{background-position:0%}100%{background-position:200%}}
.btn-outline{
  display:inline-flex;align-items:center;gap:0.5rem;
  padding:0.7rem 1.4rem;
  background:transparent;
  color:var(--cyan);font-weight:600;font-size:0.85rem;
  border:1px solid var(--border);border-radius:10px;cursor:pointer;
  font-family:'Sora',sans-serif;
  transition:all 0.25s;
}
.btn-outline:hover{background:rgba(0,240,255,0.08);border-color:var(--cyan);box-shadow:var(--glow)}
.btn-sm{
  padding:0.4rem 0.9rem;font-size:0.78rem;border-radius:8px;
  background:var(--glass);border:1px solid var(--border);
  color:var(--text);cursor:pointer;font-family:'Sora',sans-serif;
  transition:all 0.2s;display:inline-flex;align-items:center;gap:0.3rem;
}
.btn-sm:hover{border-color:var(--cyan);color:var(--cyan)}
/* ─── GLASS CARD ─── */
.card{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:16px;
  backdrop-filter:blur(20px);
  padding:1.5rem;
}
.card-glow:hover{
  border-color:rgba(0,240,255,0.3);
  box-shadow:0 0 30px rgba(0,240,255,0.1);
  transform:translateY(-3px);
  transition:all 0.3s;
}
/* ─── BADGE ─── */
.badge{
  display:inline-flex;align-items:center;gap:0.3rem;
  padding:0.2rem 0.65rem;border-radius:20px;font-size:0.7rem;font-weight:600;
  letter-spacing:0.5px;
}
.badge-cyan{background:rgba(0,240,255,0.12);color:var(--cyan);border:1px solid rgba(0,240,255,0.2)}
.badge-violet{background:rgba(123,47,255,0.15);color:#b06eff;border:1px solid rgba(123,47,255,0.25)}
.badge-green{background:rgba(0,255,150,0.12);color:#00ff96;border:1px solid rgba(0,255,150,0.2)}
/* ────────────────────────────────────
   HOME PAGE
──────────────────────────────────── */
#home{padding-top:70px}
.hero{
  min-height:calc(100vh - 70px);
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  text-align:center;padding:4rem 2rem;
  position:relative;
}
.hero-eyebrow{
  display:inline-flex;align-items:center;gap:0.5rem;
  background:rgba(0,240,255,0.06);
  border:1px solid rgba(0,240,255,0.2);
  border-radius:20px;padding:0.35rem 1rem;
  font-size:0.78rem;font-weight:500;color:var(--cyan);
  letter-spacing:1.5px;text-transform:uppercase;
  margin-bottom:2rem;
  animation:fadeInUp 0.8s ease both;
}
.hero-eyebrow::before{content:'⚡';font-size:0.8rem}
.hero-title{
  font-family:'Orbitron',sans-serif;
  font-size:clamp(3rem,8vw,7rem);
  font-weight:900;
  line-height:1;
  letter-spacing:-1px;
  margin-bottom:0.5rem;
  animation:fadeInUp 0.8s 0.1s ease both;
}
.hero-title .s{
  background:linear-gradient(135deg,var(--cyan) 0%,#00a8ff 50%,var(--violet) 100%);
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;
  display:inline-block;
  filter:drop-shadow(0 0 30px rgba(0,240,255,0.5));
  animation:titlePulse 3s ease-in-out infinite;
}
@keyframes titlePulse{
  0%,100%{filter:drop-shadow(0 0 20px rgba(0,240,255,0.4))}
  50%{filter:drop-shadow(0 0 50px rgba(0,240,255,0.7))}
}
.hero-ai{
  font-size:clamp(1.5rem,4vw,3.5rem);
  color:rgba(240,244,255,0.3);
  font-weight:400;letter-spacing:8px;
  display:block;
}
.hero-tagline{
  font-size:clamp(1rem,2vw,1.4rem);
  color:rgba(240,244,255,0.6);
  margin:1.5rem 0 0.5rem;
  animation:fadeInUp 0.8s 0.2s ease both;
  font-weight:300;
  letter-spacing:2px;
}
.hero-tagline span{color:var(--cyan);font-weight:600}
.hero-desc{
  max-width:600px;margin:0 auto 2.5rem;
  color:rgba(240,244,255,0.5);
  font-size:1rem;line-height:1.7;
  animation:fadeInUp 0.8s 0.3s ease both;
}
.hero-cta{animation:fadeInUp 0.8s 0.4s ease both}
.hero-stats{
  display:flex;gap:3rem;margin-top:4rem;
  animation:fadeInUp 0.8s 0.5s ease both;
}
.stat{text-align:center}
.stat-num{
  font-family:'Orbitron',sans-serif;
  font-size:1.8rem;font-weight:900;
  background:linear-gradient(90deg,var(--cyan),var(--violet));
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;
}
.stat-label{font-size:0.75rem;color:rgba(240,244,255,0.4);margin-top:0.2rem;letter-spacing:1px}
.features-section{padding:6rem 2rem;max-width:1100px;margin:0 auto}
.section-header{text-align:center;margin-bottom:3.5rem}
.section-title{
  font-family:'Orbitron',sans-serif;
  font-size:clamp(1.5rem,3vw,2.2rem);
  font-weight:700;margin-bottom:0.75rem;
}
.section-title .accent{color:var(--cyan)}
.section-sub{color:rgba(240,244,255,0.5);font-size:0.95rem;max-width:500px;margin:0 auto}
.features-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:1.5rem}
.feature-card{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:20px;
  padding:2rem;
  backdrop-filter:blur(20px);
  transition:all 0.35s;
  position:relative;overflow:hidden;
}
.feature-card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:2px;
  background:linear-gradient(90deg,transparent,var(--cyan),transparent);
  opacity:0;transition:opacity 0.3s;
}
.feature-card:hover{transform:translateY(-6px);border-color:rgba(0,240,255,0.25);box-shadow:0 20px 50px rgba(0,0,0,0.4)}
.feature-card:hover::before{opacity:1}
.feature-icon{
  width:52px;height:52px;border-radius:14px;
  display:flex;align-items:center;justify-content:center;
  font-size:1.4rem;margin-bottom:1.25rem;
}
.fi-cyan{background:rgba(0,240,255,0.1);border:1px solid rgba(0,240,255,0.2)}
.fi-violet{background:rgba(123,47,255,0.12);border:1px solid rgba(123,47,255,0.2)}
.fi-green{background:rgba(0,255,150,0.1);border:1px solid rgba(0,255,150,0.2)}
.feature-title{font-weight:700;font-size:1.05rem;margin-bottom:0.6rem;font-family:'Orbitron',sans-serif;font-size:0.95rem;letter-spacing:0.5px}
.feature-desc{color:rgba(240,244,255,0.5);font-size:0.875rem;line-height:1.65}
@keyframes fadeInUp{
  from{opacity:0;transform:translateY(24px)}
  to{opacity:1;transform:translateY(0)}
}
/* ────────────────────────────────────
   DASHBOARD PAGE
──────────────────────────────────── */
#dashboard{padding-top:70px}
.dash-layout{
  display:grid;
  grid-template-columns:240px 1fr 360px;
  min-height:calc(100vh - 70px);
  gap:0;
}
/* Sidebar */
.sidebar{
  background:rgba(10,14,39,0.95);
  border-right:1px solid var(--border);
  padding:1.5rem 1rem;
  position:sticky;top:70px;height:calc(100vh - 70px);
  overflow-y:auto;
}
.sidebar-section-title{
  font-size:0.65rem;font-weight:600;letter-spacing:2px;
  color:rgba(240,244,255,0.3);text-transform:uppercase;
  padding:0 0.5rem;margin-bottom:0.75rem;margin-top:1.25rem;
}
.sidebar-section-title:first-child{margin-top:0}
.cat-item{
  display:flex;align-items:center;gap:0.7rem;
  padding:0.6rem 0.75rem;border-radius:10px;
  cursor:pointer;font-size:0.83rem;
  color:rgba(240,244,255,0.6);
  transition:all 0.2s;margin-bottom:2px;
}
.cat-item:hover,.cat-item.active{
  background:rgba(0,240,255,0.07);
  color:var(--cyan);
}
.cat-item.active{border-left:2px solid var(--cyan);padding-left:calc(0.75rem - 2px)}
.cat-icon{font-size:1rem;width:20px;text-align:center}
/* Center panel */
.center-panel{padding:1.5rem;overflow-y:auto;min-height:calc(100vh-70px)}
.panel-title{
  font-family:'Orbitron',sans-serif;font-size:1rem;font-weight:700;
  letter-spacing:1px;margin-bottom:1.5rem;
  display:flex;align-items:center;gap:0.75rem;
}
.panel-title::before{
  content:'';width:4px;height:20px;border-radius:2px;
  background:linear-gradient(180deg,var(--cyan),var(--violet));
}
.step-label{
  font-size:0.72rem;font-weight:600;letter-spacing:1.5px;
  text-transform:uppercase;color:var(--cyan);margin-bottom:0.5rem;
  display:flex;align-items:center;gap:0.5rem;
}
.step-label::before{
  content:attr(data-step);
  width:20px;height:20px;border-radius:6px;
  background:rgba(0,240,255,0.15);
  border:1px solid rgba(0,240,255,0.3);
  display:flex;align-items:center;justify-content:center;
  font-size:0.65rem;font-weight:700;
}
.form-group{margin-bottom:1.25rem}
select,textarea,input[type=text]{
  width:100%;
  background:rgba(18,22,46,0.8);
  border:1px solid var(--border);
  border-radius:10px;
  color:var(--text);
  font-family:'Sora',sans-serif;
  font-size:0.875rem;
  padding:0.7rem 1rem;
  outline:none;
  transition:border-color 0.25s,box-shadow 0.25s;
  appearance:none;
}
select:focus,textarea:focus,input[type=text]:focus{
  border-color:var(--cyan);
  box-shadow:0 0 0 3px rgba(0,240,255,0.08);
}
textarea{resize:vertical;min-height:90px;line-height:1.6}
select{background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%2300F0FF' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:right 12px center;padding-right:2.5rem;cursor:pointer}
select option{background:#0A0E27}
.tone-grid,.format-grid,.complexity-grid{display:flex;flex-wrap:wrap;gap:0.5rem}
.chip{
  padding:0.4rem 0.9rem;border-radius:20px;
  background:var(--glass);border:1px solid var(--border);
  font-size:0.78rem;cursor:pointer;
  color:rgba(240,244,255,0.6);
  transition:all 0.2s;font-family:'Sora',sans-serif;
}
.chip:hover,.chip.active{
  background:rgba(0,240,255,0.1);
  border-color:var(--cyan);color:var(--cyan);
}
.generate-btn{
  width:100%;padding:1rem;margin-top:0.75rem;
  background:linear-gradient(135deg,var(--cyan),var(--violet));
  border:none;border-radius:12px;
  color:#0A0E27;font-weight:800;font-size:0.95rem;
  font-family:'Orbitron',sans-serif;letter-spacing:1.5px;
  cursor:pointer;
  transition:all 0.3s;
  box-shadow:0 4px 25px rgba(0,240,255,0.3);
  position:relative;overflow:hidden;
}
.generate-btn::after{
  content:'';position:absolute;top:-50%;left:-60%;
  width:40%;height:200%;
  background:rgba(255,255,255,0.15);
  transform:skewX(-20deg);
  transition:left 0.5s;
}
.generate-btn:hover::after{left:120%}
.generate-btn:hover{transform:translateY(-2px);box-shadow:0 8px 35px rgba(0,240,255,0.5)}
.generate-btn:disabled{opacity:0.6;cursor:not-allowed;transform:none}
/* Right panel */
.right-panel{
  background:rgba(10,14,39,0.9);
  border-left:1px solid var(--border);
  padding:1.5rem;
  position:sticky;top:70px;height:calc(100vh - 70px);
  overflow-y:auto;display:flex;flex-direction:column;gap:1.25rem;
}
.output-box{
  background:rgba(0,0,0,0.4);
  border:1px solid var(--border);
  border-radius:12px;
  padding:1.25rem;
  font-family:'Courier New',monospace;
  font-size:0.8rem;
  line-height:1.8;
  color:rgba(240,244,255,0.85);
  min-height:300px;
  flex:1;
  overflow-y:auto;
  white-space:pre-wrap;
  word-break:break-word;
  transition:all 0.3s;
  position:relative;
}
.output-placeholder{
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  height:100%;min-height:260px;
  color:rgba(240,244,255,0.2);
  text-align:center;gap:0.75rem;
}
.output-placeholder .icon{font-size:3rem;opacity:0.3}
.output-placeholder p{font-size:0.82rem;font-family:'Sora',sans-serif}
.output-actions{display:flex;gap:0.5rem;flex-wrap:wrap}
.score-bar{
  background:rgba(0,0,0,0.3);
  border:1px solid var(--border);
  border-radius:10px;padding:1rem;
}
.score-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:0.75rem}
.score-title{font-size:0.75rem;font-weight:600;letter-spacing:1px;text-transform:uppercase;color:rgba(240,244,255,0.5)}
.score-value{font-family:'Orbitron',sans-serif;font-size:1.1rem;font-weight:700;color:var(--cyan)}
.score-track{
  height:6px;border-radius:3px;
  background:rgba(255,255,255,0.06);overflow:hidden;
}
.score-fill{
  height:100%;border-radius:3px;
  background:linear-gradient(90deg,var(--cyan),var(--violet));
  transition:width 1s cubic-bezier(0.4,0,0.2,1);
  width:0%;box-shadow:0 0 10px rgba(0,240,255,0.5);
}
.output-tags{display:flex;gap:0.5rem;flex-wrap:wrap}
/* ────────────────────────────────────
   LIBRARY PAGE
──────────────────────────────────── */
#library{padding:calc(70px + 2rem) 2rem 2rem;max-width:1200px;margin:0 auto}
.lib-search{
  display:flex;gap:1rem;margin-bottom:2rem;
  flex-wrap:wrap;align-items:center;
}
.search-input-wrap{
  flex:1;min-width:250px;position:relative;
}
.search-input-wrap::before{
  content:'🔍';position:absolute;left:12px;top:50%;transform:translateY(-50%);
  font-size:0.85rem;
}
.search-input-wrap input{padding-left:2.5rem}
.filter-chips{display:flex;gap:0.5rem;flex-wrap:wrap}
.lib-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:1.25rem}
.lib-card{
  background:var(--surface);border:1px solid var(--border);
  border-radius:14px;padding:1.25rem;
  backdrop-filter:blur(20px);transition:all 0.3s;
  display:flex;flex-direction:column;gap:0.75rem;cursor:pointer;
}
.lib-card:hover{transform:translateY(-4px);border-color:rgba(0,240,255,0.25);box-shadow:0 15px 40px rgba(0,0,0,0.4)}
.lib-card-title{font-weight:700;font-size:0.9rem;font-family:'Orbitron',sans-serif;letter-spacing:0.5px}
.lib-card-preview{
  font-size:0.78rem;color:rgba(240,244,255,0.5);line-height:1.6;
  display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden;
  font-family:'Courier New',monospace;
}
.lib-card-footer{display:flex;justify-content:space-between;align-items:center;margin-top:auto}
.featured-section{margin-bottom:3rem}
.featured-header{
  display:flex;align-items:center;gap:0.75rem;
  font-family:'Orbitron',sans-serif;font-size:0.85rem;font-weight:700;
  letter-spacing:1px;margin-bottom:1.25rem;
}
.featured-header::before{content:'⭐';font-size:1rem}
.featured-scroll{
  display:flex;gap:1rem;overflow-x:auto;padding-bottom:0.75rem;
}
.featured-scroll::-webkit-scrollbar{height:4px}
.featured-scroll::-webkit-scrollbar-track{background:rgba(255,255,255,0.05);border-radius:2px}
.featured-scroll::-webkit-scrollbar-thumb{background:var(--cyan);border-radius:2px}
/* ────────────────────────────────────
   PROMPT LAB
──────────────────────────────────── */
#lab{padding:calc(70px + 2rem) 2rem 2rem;max-width:1100px;margin:0 auto}
.lab-layout{display:grid;grid-template-columns:1fr 1fr;gap:1.5rem}
.lab-card{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:1.5rem;backdrop-filter:blur(20px)}
.lab-field{margin-bottom:1.1rem}
.lab-label{
  font-size:0.72rem;font-weight:600;letter-spacing:1.5px;
  text-transform:uppercase;color:rgba(240,244,255,0.5);
  margin-bottom:0.4rem;display:block;
}
.model-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:0.5rem;margin-top:0.5rem}
.model-chip{
  padding:0.5rem 0.4rem;border-radius:8px;
  background:var(--glass);border:1px solid var(--border);
  font-size:0.73rem;cursor:pointer;
  color:rgba(240,244,255,0.6);text-align:center;
  transition:all 0.2s;
}
.model-chip:hover,.model-chip.active{
  background:rgba(123,47,255,0.12);
  border-color:rgba(123,47,255,0.4);color:#b06eff;
}
.chain-step{
  background:rgba(0,0,0,0.2);border:1px solid var(--border);
  border-radius:10px;padding:1rem;margin-bottom:0.75rem;
  position:relative;
}
.chain-step-num{
  position:absolute;top:-8px;left:12px;
  background:var(--bg);padding:0 0.4rem;
  font-size:0.65rem;font-weight:700;color:var(--cyan);
  letter-spacing:1px;font-family:'Orbitron',sans-serif;
}
.chain-add{
  width:100%;padding:0.6rem;border-radius:8px;
  background:transparent;border:1px dashed rgba(0,240,255,0.2);
  color:rgba(0,240,255,0.5);cursor:pointer;font-size:0.82rem;
  font-family:'Sora',sans-serif;transition:all 0.2s;
}
.chain-add:hover{border-color:var(--cyan);color:var(--cyan);background:rgba(0,240,255,0.05)}
.live-preview{
  background:rgba(0,0,0,0.4);border:1px solid var(--border);
  border-radius:12px;padding:1.25rem;
  font-family:'Courier New',monospace;font-size:0.8rem;
  line-height:1.8;color:rgba(240,244,255,0.75);
  min-height:400px;white-space:pre-wrap;overflow-y:auto;
}
/* ────────────────────────────────────
