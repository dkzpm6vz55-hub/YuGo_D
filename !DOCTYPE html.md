<!DOCTYPE html>  
<html lang="fr">  
<head>  
<meta charset="UTF-8" />  
<meta name="viewport" content="width=device-width, initial-scale=1.0" />  
<title>YuGo Director – L'art de donner vie à votre vision</title>  
<meta name="description" content="YuGo Director – Agence créative spécialisée en design graphique, montage vidéo, motion design, branding et production audiovisuelle. Nous transformons vos idées en expériences visuelles mémorables." />  
<meta name="keywords" content="agence créative, design graphique, motion design, montage vidéo, branding, production audiovisuelle, réseaux sociaux" />  
<meta property="og:title" content="YuGo Director – L'art de donner vie à votre vision" />  
<meta property="og:description" content="Agence créative premium – Design, Vidéo, Motion, Branding" />  
<meta property="og:type" content="website" />  
<link rel="preconnect" href="https://fonts.googleapis.com" />  
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />  
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />  
<style>  
  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }  
  
  :root {  
    --black: #000000;  
    --deep: #0A0A0F;  
    --surface: #0F0F1A;  
    --card: #141420;  
    --border: rgba(0, 102, 255, 0.2);  
    --blue: #0066FF;  
    --blue-light: #00AAFF;  
    --blue-glow: rgba(0, 102, 255, 0.35);  
    --white: #FFFFFF;  
    --white-80: rgba(255,255,255,0.8);  
    --white-40: rgba(255,255,255,0.4);  
    --white-15: rgba(255,255,255,0.05);  
    --glass: rgba(255,255,255,0.04);  
    --glass-border: rgba(255,255,255,0.1);  
  }  
  
  html { scroll-behavior: smooth; }  
  
  body {  
    font-family: 'Inter', sans-serif;  
    background: var(--black);  
    color: var(--white);  
    overflow-x: hidden;  
    cursor: none;  
  }  
  
  /* ── CURSOR ── */  
  .cursor {  
    width: 10px; height: 10px;  
    background: var(--blue);  
    border-radius: 50%;  
    position: fixed;  
    pointer-events: none;  
    z-index: 9999;  
    transform: translate(-50%, -50%);  
    transition: transform 0.1s, width 0.2s, height 0.2s, background 0.2s;  
  }  
  .cursor-ring {  
    width: 36px; height: 36px;  
    border: 1.5px solid rgba(0,102,255,0.6);  
    border-radius: 50%;  
    position: fixed;  
    pointer-events: none;  
    z-index: 9998;  
    transform: translate(-50%, -50%);  
    transition: transform 0.15s ease, width 0.3s, height 0.3s, opacity 0.3s;  
  }  
  body:has(a:hover) .cursor, body:has(button:hover) .cursor { width: 16px; height: 16px; background: var(--blue-light); }  
  body:has(a:hover) .cursor-ring, body:has(button:hover) .cursor-ring { width: 56px; height: 56px; opacity: 0.5; }  
  
  /* ── SCROLLBAR ── */  
  ::-webkit-scrollbar { width: 4px; }  
  ::-webkit-scrollbar-track { background: var(--deep); }  
  ::-webkit-scrollbar-thumb { background: var(--blue); border-radius: 2px; }  
  
  /* ── NOISE OVERLAY ── */  
  body::before {  
    content: '';  
    position: fixed; inset: 0;  
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");  
    pointer-events: none;  
    z-index: 1;  
    opacity: 0.5;  
  }  
  
  /* ── NAV ── */  
  nav {  
    position: fixed; top: 0; left: 0; right: 0;  
    z-index: 1000;  
    padding: 20px 5%;  
    display: flex; align-items: center; justify-content: space-between;  
    transition: background 0.4s, backdrop-filter 0.4s, border-color 0.4s;  
    border-bottom: 1px solid transparent;  
  }  
  nav.scrolled {  
    background: rgba(10,10,15,0.85);  
    backdrop-filter: blur(20px);  
    border-color: var(--border);  
  }  
  .logo {  
    font-family: 'Space Grotesk', sans-serif;  
    font-size: 1.5rem; font-weight: 700;  
    letter-spacing: -0.02em;  
    text-decoration: none; color: var(--white);  
    display: flex; align-items: center; gap: 10px;  
  }  
  .logo-mark {  
    width: 32px; height: 32px;  
    background: var(--blue);  
    clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);  
    display: flex; align-items: center; justify-content: center;  
    animation: spin-slow 8s linear infinite;  
  }  
  @keyframes spin-slow { to { transform: rotate(360deg); } }  
  .nav-links { display: flex; gap: 2.5rem; list-style: none; }  
  .nav-links a {  
    text-decoration: none; color: var(--white-80);  
    font-size: 0.9rem; font-weight: 500; letter-spacing: 0.02em;  
    position: relative; transition: color 0.2s;  
  }  
  .nav-links a::after {  
    content: ''; position: absolute; bottom: -4px; left: 0; right: 0;  
    height: 1px; background: var(--blue);  
    transform: scaleX(0); transform-origin: right;  
    transition: transform 0.3s ease;  
  }  
  .nav-links a:hover { color: var(--white); }  
  .nav-links a:hover::after { transform: scaleX(1); transform-origin: left; }  
  .nav-cta {  
    background: var(--blue); color: var(--white);  
    padding: 0.6rem 1.5rem; border-radius: 4px;  
    font-size: 0.875rem; font-weight: 600;  
    text-decoration: none; transition: background 0.2s, box-shadow 0.2s;  
  }  
  .nav-cta:hover { background: var(--blue-light); box-shadow: 0 0 24px var(--blue-glow); }  
  .hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; background: none; border: none; }  
  .hamburger span { display: block; width: 24px; height: 2px; background: var(--white); border-radius: 2px; transition: all 0.3s; }  
  .mobile-menu {  
    display: none; position: fixed; inset: 0; background: rgba(10,10,15,0.98);  
    backdrop-filter: blur(24px); z-index: 999;  
    flex-direction: column; align-items: center; justify-content: center; gap: 2rem;  
  }  
  .mobile-menu.open { display: flex; }  
  .mobile-menu a { font-family: 'Space Grotesk', sans-serif; font-size: 2rem; font-weight: 700; color: var(--white); text-decoration: none; transition: color 0.2s; }  
  .mobile-menu a:hover { color: var(--blue); }  
  
  /* ── HERO ── */  
  #hero {  
    min-height: 100vh;  
    position: relative;  
    display: flex; flex-direction: column;  
    align-items: center; justify-content: center;  
    overflow: hidden;  
    text-align: center;  
    padding: 120px 5% 80px;  
  }  
  .hero-bg {  
    position: absolute; inset: 0;  
    background: radial-gradient(ellipse 80% 60% at 50% 40%, rgba(0,102,255,0.12) 0%, transparent 70%),  
                radial-gradient(ellipse 40% 40% at 80% 70%, rgba(0,170,255,0.06) 0%, transparent 60%),  
                var(--black);  
  }  
  .hero-grid {  
    position: absolute; inset: 0;  
    background-image:  
      linear-gradient(rgba(0,102,255,0.05) 1px, transparent 1px),  
      linear-gradient(90deg, rgba(0,102,255,0.05) 1px, transparent 1px);  
    background-size: 80px 80px;  
    mask-image: radial-gradient(ellipse 70% 70% at 50% 50%, black 30%, transparent 100%);  
  }  
  .hero-orb {  
    position: absolute;  
    border-radius: 50%;  
    filter: blur(80px);  
    pointer-events: none;  
  }  
  .orb-1 { width: 600px; height: 600px; background: rgba(0,102,255,0.08); top: -100px; left: -100px; animation: float1 12s ease-in-out infinite; }  
  .orb-2 { width: 400px; height: 400px; background: rgba(0,170,255,0.06); bottom: -50px; right: -50px; animation: float2 15s ease-in-out infinite; }  
  @keyframes float1 { 0%,100%{transform:translate(0,0)} 50%{transform:translate(40px,30px)} }  
  @keyframes float2 { 0%,100%{transform:translate(0,0)} 50%{transform:translate(-30px,-40px)} }  
  
  .hero-eyebrow {  
    font-size: 0.78rem; font-weight: 600; letter-spacing: 0.2em;  
    text-transform: uppercase; color: var(--blue-light);  
    margin-bottom: 1.5rem; position: relative; z-index: 2;  
    display: flex; align-items: center; gap: 0.75rem;  
  }  
  .hero-eyebrow::before, .hero-eyebrow::after {  
    content: ''; flex: 1; max-width: 60px; height: 1px; background: var(--blue-light); opacity: 0.5;  
  }  
  
  .hero-title {  
    font-family: 'Space Grotesk', sans-serif;  
    font-size: clamp(2.8rem, 7vw, 6rem);  
    font-weight: 700;  
    line-height: 1.05;  
    letter-spacing: -0.03em;  
    position: relative; z-index: 2;  
    margin-bottom: 1.5rem;  
  }  
  .hero-title .line { display: block; overflow: hidden; }  
  .hero-title .line span { display: block; animation: slide-up 0.8s cubic-bezier(0.16,1,0.3,1) forwards; opacity: 0; transform: translateY(100%); }  
  .hero-title .line:nth-child(2) span { animation-delay: 0.15s; }  
  .hero-title .line:nth-child(3) span { animation-delay: 0.3s; }  
  @keyframes slide-up { to { opacity: 1; transform: translateY(0); } }  
  
  .hero-title .accent {  
    background: linear-gradient(90deg, var(--blue), var(--blue-light));  
    -webkit-background-clip: text;  
    -webkit-text-fill-color: transparent;  
    background-clip: text;  
    position: relative;  
  }  
  .hero-title .accent::after {  
    content: attr(data-text);  
    position: absolute; left: 3px; top: 0;  
    background: linear-gradient(90deg, rgba(255,0,128,0.3), rgba(0,255,255,0.3));  
    -webkit-background-clip: text;  
    -webkit-text-fill-color: transparent;  
    background-clip: text;  
    animation: chromatic 4s ease-in-out infinite alternate;  
    pointer-events: none;  
  }  
  @keyframes chromatic {  
    0% { transform: translate(0,0); opacity: 0; }  
    30% { opacity: 0.4; }  
    60% { transform: translate(-4px, 2px); opacity: 0; }  
    80% { transform: translate(2px, -1px); opacity: 0.3; }  
    100% { transform: translate(0,0); opacity: 0; }  
  }  
  
  .hero-sub {  
    font-size: 1.1rem; color: var(--white-80); max-width: 560px;  
    line-height: 1.7; position: relative; z-index: 2;  
    margin-bottom: 2.5rem;  
    animation: fade-up 0.8s 0.5s both;  
  }  
  @keyframes fade-up { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }  
  
  .hero-buttons {  
    display: flex; gap: 1rem; flex-wrap: wrap; justify-content: center;  
    position: relative; z-index: 2;  
    margin-bottom: 5rem;  
    animation: fade-up 0.8s 0.7s both;  
  }  
  .btn-primary {  
    background: var(--blue);  
    color: var(--white);  
    padding: 0.9rem 2.2rem;  
    border-radius: 4px;  
    font-weight: 600; font-size: 0.95rem;  
    text-decoration: none;  
    border: none; cursor: none;  
    transition: background 0.2s, box-shadow 0.3s, transform 0.2s;  
    display: inline-flex; align-items: center; gap: 0.5rem;  
  }  
  .btn-primary:hover { background: var(--blue-light); box-shadow: 0 0 40px rgba(0,102,255,0.6); transform: translateY(-2px); }  
  .btn-secondary {  
    background: transparent;  
    color: var(--white);  
    padding: 0.9rem 2.2rem;  
    border-radius: 4px;  
    font-weight: 600; font-size: 0.95rem;  
    text-decoration: none;  
    border: 1px solid var(--glass-border);  
    cursor: none;  
    transition: border-color 0.2s, background 0.2s, transform 0.2s;  
    display: inline-flex; align-items: center; gap: 0.5rem;  
  }  
  .btn-secondary:hover { border-color: var(--blue); background: var(--blue-glow); transform: translateY(-2px); }  
  
  .hero-stats {  
    display: flex; gap: 4rem; justify-content: center; flex-wrap: wrap;  
    position: relative; z-index: 2;  
    animation: fade-up 0.8s 0.9s both;  
  }  
  .stat { text-align: center; }  
  .stat-num {  
    font-family: 'Space Grotesk', sans-serif;  
    font-size: 2.6rem; font-weight: 700;  
    color: var(--white);  
    line-height: 1;  
    display: flex; align-items: baseline; gap: 2px;  
  }  
  .stat-num .plus { color: var(--blue); font-size: 1.8rem; }  
  .stat-label { font-size: 0.8rem; color: var(--white-40); text-transform: uppercase; letter-spacing: 0.1em; margin-top: 4px; }  
  
  .scroll-hint {  
    position: absolute; bottom: 36px; left: 50%;  
    transform: translateX(-50%);  
    display: flex; flex-direction: column; align-items: center; gap: 8px;  
    color: var(--white-40); font-size: 0.75rem; letter-spacing: 0.15em; text-transform: uppercase;  
    animation: fade-up 1s 1.2s both;  
    z-index: 2;  
  }  
  .scroll-line {  
    width: 1px; height: 48px;  
    background: linear-gradient(to bottom, var(--blue), transparent);  
    animation: scroll-pulse 1.8s ease-in-out infinite;  
  }  
  @keyframes scroll-pulse { 0%,100%{opacity:0.3;height:48px} 50%{opacity:1;height:64px} }  
  
  /* ── SECTIONS COMMON ── */  
  section { position: relative; z-index: 2; }  
  .section-wrap { max-width: 1280px; margin: 0 auto; padding: 0 5%; }  
  .section-pad { padding-top: 120px; padding-bottom: 120px; }  
  
  .section-eyebrow {  
    font-size: 0.75rem; font-weight: 600; letter-spacing: 0.2em;  
    text-transform: uppercase; color: var(--blue-light);  
    margin-bottom: 1rem;  
    display: flex; align-items: center; gap: 0.75rem;  
  }  
  .section-eyebrow::before { content: ''; width: 32px; height: 1px; background: var(--blue-light); opacity: 0.6; }  
  .section-title {  
    font-family: 'Space Grotesk', sans-serif;  
    font-size: clamp(2rem, 4vw, 3.2rem);  
    font-weight: 700; letter-spacing: -0.03em;  
    line-height: 1.1;  
    margin-bottom: 1rem;  
  }  
  .section-sub { font-size: 1.05rem; color: var(--white-80); line-height: 1.7; max-width: 560px; }  
  .blue-word { color: var(--blue); }  
  .divider { width: 60px; height: 3px; background: linear-gradient(90deg, var(--blue), var(--blue-light)); border-radius: 2px; margin-bottom: 1.5rem; }  
  
  /* ── ABOUT ── */  
  #about { background: var(--deep); }  
  #about::before {  
    content: '';  
    position: absolute; inset: 0;  
    background: linear-gradient(135deg, rgba(0,102,255,0.04) 0%, transparent 60%);  
  }  
  .about-grid {  
    display: grid; grid-template-columns: 1fr 1fr; gap: 80px;  
    align-items: center;  
  }  
  .about-visual {  
    position: relative; aspect-ratio: 4/5;  
    border-radius: 12px; overflow: hidden;  
  }  
  .about-visual-inner {  
    width: 100%; height: 100%;  
    background: var(--card);  
    display: flex; flex-direction: column; align-items: center; justify-content: center;  
    position: relative; overflow: hidden;  
    border: 1px solid var(--glass-border);  
  }  
  .about-visual-inner::before {  
    content: '';  
    position: absolute; inset: 0;  
    background: linear-gradient(135deg, rgba(0,102,255,0.12), transparent 60%, rgba(0,170,255,0.06));  
  }  
  .about-letters {  
    font-family: 'Space Grotesk', sans-serif;  
    font-size: 9rem; font-weight: 700;  
    line-height: 0.85;  
    background: linear-gradient(135deg, rgba(0,102,255,0.5), rgba(0,170,255,0.3));  
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;  
    background-clip: text;  
    position: relative; z-index: 1;  
    letter-spacing: -0.05em;  
    text-align: center;  
  }  
  .about-badge {  
    position: absolute; bottom: 28px; right: 28px;  
    background: var(--blue);  
    padding: 14px 20px; border-radius: 8px;  
    font-family: 'Space Grotesk', sans-serif;  
    text-align: center; z-index: 2;  
  }  
  .about-badge-num { font-size: 2rem; font-weight: 700; line-height: 1; }  
  .about-badge-label { font-size: 0.7rem; opacity: 0.85; text-transform: uppercase; letter-spacing: 0.1em; }  
  .about-corner {  
    position: absolute; top: 28px; left: 28px;  
    border-top: 2px solid var(--blue); border-left: 2px solid var(--blue);  
    width: 36px; height: 36px; z-index: 2;  
  }  
  .values-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-top: 2.5rem; }  
  .value-card {  
    background: var(--glass);  
    border: 1px solid var(--glass-border);  
    border-radius: 8px; padding: 1.2rem;  
    transition: border-color 0.2s, background 0.2s;  
  }  
  .value-card:hover { border-color: var(--blue); background: rgba(0,102,255,0.06); }  
  .value-icon { font-size: 1.4rem; margin-bottom: 0.5rem; }  
  .value-title { font-family: 'Space Grotesk', sans-serif; font-weight: 600; font-size: 0.9rem; margin-bottom: 0.25rem; }  
  .value-desc { font-size: 0.8rem; color: var(--white-40); line-height: 1.5; }  
  
  /* ── SERVICES ── */  
  #services { background: var(--black); }  
  .services-header { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 4rem; flex-wrap: wrap; gap: 2rem; }  
  .services-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5px; background: var(--border); border: 1px solid var(--border); border-radius: 12px; overflow: hidden; }  
  .service-card {  
    background: var(--deep);  
    padding: 2.5rem;  
    transition: background 0.3s;  
    position: relative; overflow: hidden;  
    cursor: default;  
  }  
  .service-card::before {  
    content: '';  
    position: absolute; inset: 0;  
    background: linear-gradient(135deg, rgba(0,102,255,0.08), transparent 60%);  
    opacity: 0; transition: opacity 0.3s;  
  }  
  .service-card:hover { background: var(--surface); }  
  .service-card:hover::before { opacity: 1; }  
  .service-card:hover .service-icon { color: var(--blue-light); transform: scale(1.1); }  
  .service-num {  
    font-family: 'Space Grotesk', sans-serif;  
    font-size: 0.75rem; font-weight: 700; color: var(--blue);  
    letter-spacing: 0.1em; margin-bottom: 1.5rem;  
  }  
  .service-icon {  
    font-size: 2.2rem; margin-bottom: 1rem;  
    display: block; transition: transform 0.3s, color 0.3s;  
    filter: drop-shadow(0 0 8px rgba(0,102,255,0));  
    transition: all 0.3s;  
  }  
  .service-card:hover .service-icon { filter: drop-shadow(0 0 12px rgba(0,170,255,0.5)); }  
  .service-title { font-family: 'Space Grotesk', sans-serif; font-size: 1.25rem; font-weight: 700; margin-bottom: 0.75rem; letter-spacing: -0.02em; }  
  .service-desc { font-size: 0.875rem; color: var(--white-40); line-height: 1.6; margin-bottom: 1.5rem; }  
  .service-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; }  
  .tag {  
    font-size: 0.7rem; padding: 0.25rem 0.6rem;  
    border-radius: 3px; border: 1px solid rgba(0,102,255,0.3);  
    color: var(--blue-light); background: rgba(0,102,255,0.06);  
    font-weight: 500;  
  }  
  
  /* ── PORTFOLIO ── */  
  #portfolio { background: var(--deep); }  
  .portfolio-filters { display: flex; gap: 0.75rem; flex-wrap: wrap; margin-bottom: 3rem; }  
  .filter-btn {  
    padding: 0.5rem 1.2rem; border-radius: 100px;  
    border: 1px solid var(--glass-border);  
    background: transparent; color: var(--white-80);  
    font-size: 0.85rem; font-weight: 500;  
    cursor: none; transition: all 0.2s;  
  }  
  .filter-btn:hover, .filter-btn.active { background: var(--blue); border-color: var(--blue); color: var(--white); }  
  .portfolio-grid {  
    display: grid;  
    grid-template-columns: repeat(3, 1fr);  
    gap: 1.5px;  
    background: var(--border);  
    border: 1px solid var(--border);  
    border-radius: 12px; overflow: hidden;  
  }  
  .portfolio-item {  
    aspect-ratio: 4/3; position: relative; overflow: hidden;  
    background: var(--card); cursor: none;  
  }  
  .portfolio-item:nth-child(1) { grid-column: span 2; }  
  .portfolio-item:nth-child(6) { grid-column: span 2; }  
  .portfolio-bg {  
    width: 100%; height: 100%;  
    display: flex; align-items: center; justify-content: center;  
    transition: transform 0.6s cubic-bezier(0.25,0.46,0.45,0.94);  
  }  
  .portfolio-item:hover .portfolio-bg { transform: scale(1.06); }  
  .p1 { background: linear-gradient(135deg, #001133, #0044AA, #002266); }  
  .p2 { background: linear-gradient(135deg, #110011, #440088, #001122); }  
  .p3 { background: linear-gradient(135deg, #001100, #004400, #002211); }  
  .p4 { background: linear-gradient(135deg, #110008, #880033, #220011); }  
  .p5 { background: linear-gradient(135deg, #111100, #555500, #222200); }  
  .p6 { background: linear-gradient(135deg, #001133, #0066CC, #003366); }  
  .portfolio-placeholder {  
    font-family: 'Space Grotesk', sans-serif;  
    font-size: 3rem; font-weight: 700;  
    opacity: 0.15; letter-spacing: -0.05em;  
    text-align: center; padding: 1rem;  
  }  
  .portfolio-overlay {  
    position: absolute; inset: 0;  
    background: linear-gradient(to top, rgba(0,0,0,0.9) 0%, transparent 60%);  
    display: flex; flex-direction: column; justify-content: flex-end;  
    padding: 1.75rem;  
    opacity: 0; transition: opacity 0.3s;  
  }  
  .portfolio-item:hover .portfolio-overlay { opacity: 1; }  
  .portfolio-cat { font-size: 0.7rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--blue-light); margin-bottom: 0.4rem; font-weight: 600; }  
  .portfolio-title { font-family: 'Space Grotesk', sans-serif; font-size: 1.2rem; font-weight: 700; margin-bottom: 0.75rem; }  
  .portfolio-link { font-size: 0.8rem; color: var(--blue-light); text-decoration: none; display: inline-flex; align-items: center; gap: 0.4rem; font-weight: 500; }  
  .portfolio-link:hover { color: var(--white); }  
  
  /* ── PROCESS ── */  
  #process { background: var(--black); }  
  .process-grid { display: grid; grid-template-columns: repeat(4,1fr); gap: 2rem; }  
  .process-step { position: relative; }  
  .process-step:not(:last-child)::after {  
    content: '';  
    position: absolute; top: 28px; left: calc(100% + 1rem);  
    width: calc(100% - 2rem);  
    height: 1px;  
    background: linear-gradient(to right, var(--border), transparent);  
  }  
  .process-num {  
    font-family: 'Space Grotesk', sans-serif;  
    font-size: 3rem; font-weight: 700; line-height: 1;  
    background: linear-gradient(135deg, var(--blue), var(--blue-light));  
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;  
    background-clip: text;  
    margin-bottom: 1rem;  
  }  
  .process-title { font-family: 'Space Grotesk', sans-serif; font-size: 1.1rem; font-weight: 700; margin-bottom: 0.6rem; }  
  .process-desc { font-size: 0.875rem; color: var(--white-40); line-height: 1.6; }  
  
  /* ── TESTIMONIALS ── */  
  #testimonials { background: var(--deep); }  
  .testi-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 1.5rem; }  
  .testi-card {  
    background: var(--glass);  
    border: 1px solid var(--glass-border);  
    backdrop-filter: blur(10px);  
    border-radius: 12px; padding: 2rem;  
    transition: border-color 0.3s, transform 0.3s;  
  }  
  .testi-card:hover { border-color: rgba(0,102,255,0.4); transform: translateY(-4px); }  
  .testi-stars { color: var(--blue-light); font-size: 1rem; letter-spacing: 2px; margin-bottom: 1rem; }  
  .testi-text { font-size: 0.9rem; color: var(--white-80); line-height: 1.7; margin-bottom: 1.5rem; font-style: italic; }  
  .testi-author { display: flex; align-items: center; gap: 0.875rem; }  
  .testi-avatar {  
    width: 44px; height: 44px; border-radius: 50%;  
    background: linear-gradient(135deg, var(--blue), var(--blue-light));  
    display: flex; align-items: center; justify-content: center;  
    font-family: 'Space Grotesk', sans-serif; font-weight: 700; font-size: 1rem;  
    flex-shrink: 0;  
  }  
  .testi-name { font-family: 'Space Grotesk', sans-serif; font-weight: 600; font-size: 0.9rem; }  
  .testi-role { font-size: 0.75rem; color: var(--white-40); margin-top: 2px; }  
  
  /* ── CTA BAND ── */  
  #cta-band {  
    background: var(--blue);  
    padding: 80px 5%;  
    text-align: center;  
    position: relative; overflow: hidden;  
  }  
  #cta-band::before {  
    content: '';  
    position: absolute; inset: 0;  
    background: radial-gradient(ellipse 60% 80% at 50% 50%, rgba(0,170,255,0.3), transparent 70%);  
  }  
  #cta-band::after {  
    content: 'YuGo';  
    font-family: 'Space Grotesk', sans-serif;  
    font-size: 18vw; font-weight: 700;  
    position: absolute; left: 50%; top: 50%;  
    transform: translate(-50%,-50%);  
    opacity: 0.07; white-space: nowrap;  
    pointer-events: none; letter-spacing: -0.05em;  
  }  
  #cta-band .section-title { position: relative; z-index: 2; }  
  #cta-band p { position: relative; z-index: 2; font-size: 1.1rem; opacity: 0.9; margin: 1rem auto 2.5rem; max-width: 520px; line-height: 1.6; }  
  .btn-white { background: var(--white); color: var(--blue); padding: 0.9rem 2.2rem; border-radius: 4px; font-weight: 700; font-size: 0.95rem; text-decoration: none; display: inline-flex; align-items: center; gap: 0.5rem; transition: transform 0.2s, box-shadow 0.2s; position: relative; z-index: 2; cursor: none; }  
  .btn-white:hover { transform: translateY(-2px); box-shadow: 0 12px 40px rgba(0,0,0,0.3); }  
  
  /* ── CONTACT ── */  
  #contact { background: var(--black); }  
  .contact-grid { display: grid; grid-template-columns: 1fr 1.4fr; gap: 80px; align-items: start; }  
  .contact-info-items { display: flex; flex-direction: column; gap: 1.25rem; margin-top: 2rem; }  
  .contact-item {  
    display: flex; align-items: center; gap: 1rem;  
    padding: 1.2rem; border-radius: 8px;  
    border: 1px solid var(--glass-border); background: var(--glass);  
    transition: border-color 0.2s, background 0.2s;  
    text-decoration: none; color: var(--white);  
  }  
  .contact-item:hover { border-color: var(--blue); background: rgba(0,102,255,0.06); }  
  .contact-icon { width: 42px; height: 42px; background: var(--blue); border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 1.1rem; flex-shrink: 0; }  
  .contact-item-label { font-size: 0.7rem; color: var(--white-40); text-transform: uppercase; letter-spacing: 0.1em; margin-bottom: 2px; }  
  .contact-item-val { font-weight: 600; font-size: 0.9rem; }  
  .social-links { display: flex; gap: 0.75rem; margin-top: 2rem; flex-wrap: wrap; }  
  .social-btn {  
    width: 44px; height: 44px; border-radius: 8px;  
    border: 1px solid var(--glass-border); background: var(--glass);  
    display: flex; align-items: center; justify-content: center;  
    font-size: 1.1rem; text-decoration: none; color: var(--white);  
    transition: border-color 0.2s, background 0.2s, transform 0.2s;  
    cursor: none;  
  }  
  .social-btn:hover { border-color: var(--blue); background: rgba(0,102,255,0.15); transform: translateY(-3px); }  
  
  /* MAP */  
  .map-placeholder {  
    width: 100%; height: 220px;  
    border-radius: 10px;  
    border: 1px solid var(--glass-border);  
    overflow: hidden;  
    background: var(--card);  
    margin-top: 1.5rem;  
    position: relative;  
    display: flex; align-items: center; justify-content: center;  
  }  
  .map-placeholder iframe { width: 100%; height: 100%; border: none; filter: invert(0.9) hue-rotate(180deg) saturate(0.5); }  
  
  /* FORM */  
  .contact-form { display: flex; flex-direction: column; gap: 1.25rem; }  
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1.25rem; }  
  .form-group { display: flex; flex-direction: column; gap: 0.5rem; }  
  .form-label { font-size: 0.8rem; color: var(--white-80); font-weight: 500; }  
  .form-input, .form-select, .form-textarea {  
    background: var(--glass); border: 1px solid var(--glass-border);  
    border-radius: 6px; padding: 0.875rem 1rem;  
    color: var(--white); font-family: 'Inter', sans-serif; font-size: 0.9rem;  
    transition: border-color 0.2s, background 0.2s;  
    outline: none; width: 100%;  
  }  
  .form-input:focus, .form-select:focus, .form-textarea:focus { border-color: var(--blue); background: rgba(0,102,255,0.06); }  
  .form-input::placeholder, .form-textarea::placeholder { color: var(--white-40); }  
  .form-select { cursor: none; }  
  .form-select option { background: var(--deep); }  
  .form-textarea { min-height: 140px; resize: vertical; }  
  .form-submit {  
    background: var(--blue); color: var(--white);  
    padding: 1rem 2rem; border-radius: 6px;  
    font-weight: 600; font-size: 0.95rem; font-family: 'Inter', sans-serif;  
    border: none; cursor: none;  
    transition: background 0.2s, box-shadow 0.3s, transform 0.2s;  
    display: inline-flex; align-items: center; gap: 0.5rem; justify-content: center;  
    width: 100%;  
  }  
  .form-submit:hover { background: var(--blue-light); box-shadow: 0 0 40px rgba(0,102,255,0.5); transform: translateY(-2px); }  
  
  /* ── FOOTER ── */  
  footer {  
    background: var(--deep);  
    border-top: 1px solid var(--glass-border);  
    padding: 60px 5% 32px;  
  }  
  .footer-top {  
    display: grid; grid-template-columns: 2fr 1fr 1fr 1fr;  
    gap: 3rem; margin-bottom: 3rem;  
  }  
  .footer-brand p { font-size: 0.875rem; color: var(--white-40); line-height: 1.7; margin-top: 1rem; max-width: 280px; }  
  .footer-col h4 { font-family: 'Space Grotesk', sans-serif; font-weight: 700; font-size: 0.85rem; text-transform: uppercase; letter-spacing: 0.1em; color: var(--white-40); margin-bottom: 1rem; }  
  .footer-col ul { list-style: none; display: flex; flex-direction: column; gap: 0.6rem; }  
  .footer-col a { text-decoration: none; color: var(--white-80); font-size: 0.875rem; transition: color 0.2s; }  
  .footer-col a:hover { color: var(--blue-light); }  
  .footer-bottom { border-top: 1px solid var(--glass-border); padding-top: 1.5rem; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem; }  
  .footer-copy { font-size: 0.8rem; color: var(--white-40); }  
  .footer-slogan { font-size: 0.8rem; color: var(--blue-light); font-style: italic; }  
  
  /* ── WHATSAPP ── */  
  .whatsapp-btn {  
    position: fixed; bottom: 28px; right: 28px; z-index: 900;  
    width: 58px; height: 58px; border-radius: 50%;  
    background: #25D366;  
    display: flex; align-items: center; justify-content: center;  
    font-size: 1.6rem; text-decoration: none; color: var(--white);  
    box-shadow: 0 4px 24px rgba(37,211,102,0.4);  
    transition: transform 0.2s, box-shadow 0.2s;  
    animation: wa-pulse 3s ease-in-out infinite;  
  }  
  .whatsapp-btn:hover { transform: scale(1.1); box-shadow: 0 6px 32px rgba(37,211,102,0.6); }  
  @keyframes wa-pulse {  
    0%,100%{box-shadow:0 4px 24px rgba(37,211,102,0.4)}  
    50%{box-shadow:0 4px 36px rgba(37,211,102,0.7),0 0 0 8px rgba(37,211,102,0.1)}  
  }  
  
  /* ── REVEAL ANIMATION ── */  
  .reveal { opacity: 0; transform: translateY(32px); transition: opacity 0.7s cubic-bezier(0.16,1,0.3,1), transform 0.7s cubic-bezier(0.16,1,0.3,1); }  
  .reveal.visible { opacity: 1; transform: translateY(0); }  
  .reveal-delay-1 { transition-delay: 0.1s; }  
  .reveal-delay-2 { transition-delay: 0.2s; }  
  .reveal-delay-3 { transition-delay: 0.3s; }  
  .reveal-delay-4 { transition-delay: 0.4s; }  
  
  /* ── RESPONSIVE ── */  
  @media (max-width: 1024px) {  
    .services-grid { grid-template-columns: repeat(2,1fr); }  
    .process-grid { grid-template-columns: repeat(2,1fr); }  
    .process-step:not(:last-child)::after { display: none; }  
    .testi-grid { grid-template-columns: repeat(2,1fr); }  
    .about-grid { grid-template-columns: 1fr; gap: 3rem; }  
    .about-visual { max-width: 480px; aspect-ratio: 3/2; }  
    .contact-grid { grid-template-columns: 1fr; gap: 3rem; }  
    .footer-top { grid-template-columns: 1fr 1fr; }  
  }  
  @media (max-width: 768px) {  
    .nav-links, .nav-cta { display: none; }  
    .hamburger { display: flex; }  
    .services-grid, .testi-grid { grid-template-columns: 1fr; }  
    .portfolio-grid { grid-template-columns: 1fr; }  
    .portfolio-item:nth-child(1), .portfolio-item:nth-child(6) { grid-column: span 1; }  
    .form-row { grid-template-columns: 1fr; }  
    .footer-top { grid-template-columns: 1fr; }  
    .hero-stats { gap: 2rem; }  
    .process-grid { grid-template-columns: 1fr; }  
  }  
  @media (prefers-reduced-motion: reduce) {  
    *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }  
  }  
</style>  
</head>  
<body>  
  
<!-- CUSTOM CURSOR -->  
<div class="cursor" id="cursor"></div>  
<div class="cursor-ring" id="cursorRing"></div>  
  
<!-- NAV -->  
<nav id="navbar">  
  <a href="#hero" class="logo">  
    <div class="logo-mark"></div>  
    YuGo Director  
  </a>  
  <ul class="nav-links">  
    <li><a href="#about">À propos</a></li>  
    <li><a href="#services">Services</a></li>  
    <li><a href="#portfolio">Portfolio</a></li>  
    <li><a href="#testimonials">Avis</a></li>  
    <li><a href="#contact">Contact</a></li>  
  </ul>  
  <a href="#contact" class="nav-cta">Devis gratuit</a>  
  <button class="hamburger" id="hamburger" aria-label="Menu">  
    <span></span><span></span><span></span>  
  </button>  
</nav>  
  
<!-- MOBILE MENU -->  
<div class="mobile-menu" id="mobileMenu">  
  <a href="#about" onclick="closeMobile()">À propos</a>  
  <a href="#services" onclick="closeMobile()">Services</a>  
  <a href="#portfolio" onclick="closeMobile()">Portfolio</a>  
  <a href="#testimonials" onclick="closeMobile()">Avis</a>  
  <a href="#contact" onclick="closeMobile()">Contact</a>  
  <a href="#contact" class="btn-primary" onclick="closeMobile()">Devis gratuit</a>  
</div>  
  
<!-- HERO -->  
<section id="hero">  
  <div class="hero-bg"></div>  
  <div class="hero-grid"></div>  
  <div class="hero-orb orb-1"></div>  
  <div class="hero-orb orb-2"></div>  
  
  <p class="hero-eyebrow">Agence Créative Internationale</p>  
  
  <h1 class="hero-title">  
    <span class="line"><span>Nous transformons</span></span>  
    <span class="line"><span>vos idées en <span class="accent" data-text="expériences">expériences</span></span></span>  
    <span class="line"><span>visuelles mémorables</span></span>  
  </h1>  
  
  <p class="hero-sub">Design, Vidéo, Motion, Branding — YuGo Director crée des univers visuels uniques qui font vibrer votre audience et propulsent votre marque.</p>  
  
  <div class="hero-buttons">  
    <a href="#contact" class="btn-primary">  
      ✦ Demander un devis  
    </a>  
    <a href="#portfolio" class="btn-secondary">  
      Voir nos projets →  
    </a>  
  </div>  
  
  <div class="hero-stats">  
    <div class="stat">  
      <div class="stat-num"><span class="counter" data-target="120">0</span><span class="plus">+</span></div>  
      <div class="stat-label">Clients satisfaits</div>  
    </div>  
    <div class="stat">  
      <div class="stat-num"><span class="counter" data-target="350">0</span><span class="plus">+</span></div>  
      <div class="stat-label">Projets livrés</div>  
    </div>  
    <div class="stat">  
      <div class="stat-num"><span class="counter" data-target="8">0</span><span class="plus">+</span></div>  
      <div class="stat-label">Années d'expérience</div>  
    </div>  
    <div class="stat">  
      <div class="stat-num"><span class="counter" data-target="15">0</span><span class="plus">+</span></div>  
      <div class="stat-label">Prix & distinctions</div>  
    </div>  
  </div>  
  
  <div class="scroll-hint">  
    <div class="scroll-line"></div>  
    Défiler  
  </div>  
</section>  
  
<!-- ABOUT -->  
<section id="about">  
  <div class="section-wrap section-pad">  
    <div class="about-grid">  
      <div class="about-visual">  
        <div class="about-visual-inner">  
          <div class="about-corner"></div>  
          <div class="about-letters">YG</div>  
          <div class="about-badge">  
            <div class="about-badge-num">2016</div>  
            <div class="about-badge-label">Fondée</div>  
          </div>  
        </div>  
      </div>  
      <div>  
        <p class="section-eyebrow reveal">Notre histoire</p>  
        <div class="divider reveal reveal-delay-1"></div>  
        <h2 class="section-title reveal reveal-delay-2">L'agence qui <span class="blue-word">redéfinit</span> la création visuelle</h2>  
        <p class="section-sub reveal reveal-delay-3">YuGo Director est née d'une passion commune : donner vie aux idées les plus audacieuses. Depuis 2016, nous accompagnons les marques ambitieuses dans leur transformation visuelle, avec une approche mêlant rigueur artistique et innovation technologique.</p>  
        <div class="values-grid reveal reveal-delay-4">  
          <div class="value-card">  
            <div class="value-icon">🎯</div>  
            <div class="value-title">Mission</div>  
            <div class="value-desc">Transformer chaque concept en une expérience visuelle qui marque les esprits.</div>  
          </div>  
          <div class="value-card">  
            <div class="value-icon">🔭</div>  
            <div class="value-title">Vision</div>  
            <div class="value-desc">Être l'agence créative de référence pour les marques qui veulent dominer leur secteur.</div>  
          </div>  
          <div class="value-card">  
            <div class="value-icon">💎</div>  
            <div class="value-title">Excellence</div>  
            <div class="value-desc">Chaque projet reçoit notre engagement total, sans compromis sur la qualité.</div>  
          </div>  
          <div class="value-card">  
            <div class="value-icon">⚡</div>  
            <div class="value-title">Innovation</div>  
            <div class="value-desc">Nous repoussons constamment les frontières du design et de la narration visuelle.</div>  
          </div>  
        </div>  
      </div>  
    </div>  
  </div>  
</section>  
  
<!-- SERVICES -->  
<section id="services">  
  <div class="section-wrap section-pad">  
    <div class="services-header">  
      <div>  
        <p class="section-eyebrow reveal">Ce que nous faisons</p>  
        <div class="divider reveal reveal-delay-1"></div>  
        <h2 class="section-title reveal reveal-delay-2">Nos <span class="blue-word">expertises</span></h2>  
      </div>  
      <p class="section-sub reveal" style="font-size:0.95rem;">Des solutions créatives complètes pour propulser votre identité visuelle.</p>  
    </div>  
    <div class="services-grid reveal">  
      <div class="service-card">  
        <div class="service-num">01</div>  
        <span class="service-icon">🎨</span>  
        <h3 class="service-title">Design Graphique</h3>  
        <p class="service-desc">Affiches, flyers, supports print et digitaux conçus avec une attention méticuleuse au détail et à l'impact visuel.</p>  
        <div class="service-tags"><span class="tag">Print</span><span class="tag">Digital</span><span class="tag">Affiches</span></div>  
      </div>  
      <div class="service-card">  
        <div class="service-num">02</div>  
        <span class="service-icon">✦</span>  
        <h3 class="service-title">Création de Logos</h3>  
        <p class="service-desc">Des identités visuelles uniques et mémorables qui incarnent l'essence de votre marque et résistent à l'épreuve du temps.</p>  
        <div class="service-tags"><span class="tag">Logo</span><span class="tag">Charte</span><span class="tag">Brand</span></div>  
      </div>  
      <div class="service-card">  
        <div class="service-num">03</div>  
        <span class="service-icon">🎬</span>  
        <h3 class="service-title">Montage Vidéo</h3>  
        <p class="service-desc">Post-production professionnelle, étalonnage cinématographique, effets sonores et narration visuelle percutante.</p>  
        <div class="service-tags"><span class="tag">Post-prod</span><span class="tag">Color</span><span class="tag">Son</span></div>  
      </div>  
      <div class="service-card">  
        <div class="service-num">04</div>  
        <span class="service-icon">⚙️</span>  
        <h3 class="service-title">Motion Design</h3>  
        <p class="service-desc">Animations 2D/3D, motion graphics, intros et génériques animés qui donnent vie à votre univers de marque.</p>  
        <div class="service-tags"><span class="tag">2D/3D</span><span class="tag">After Effects</span><span class="tag">Animation</span></div>  
      </div>  
      <div class="service-card">  
        <div class="service-num">05</div>  
        <span class="service-icon">📽️</span>  
        <h3 class="service-title">Production Audiovisuelle</h3>  
        <p class="service-desc">Tournage, direction artistique et production complète de spots publicitaires, clips et contenus corporate.</p>  
        <div class="service-tags"><span class="tag">Tournage</span><span class="tag">Régie</span><span class="tag">Pub</span></div>  
      </div>  
      <div class="service-card">  
        <div class="service-num">06</div>  
        <span class="service-icon">📱</span>  
        <h3 class="service-title">Réseaux Sociaux</h3>  
        <p class="service-desc">Stratégie éditoriale, création de contenu visuel et gestion de vos pages Instagram, TikTok, Facebook et YouTube.</p>  
        <div class="service-tags"><span class="tag">Instagram</span><span class="tag">TikTok</span><span class="tag">YouTube</span></div>  
      </div>  
    </div>  
  </div>  
</section>  
  
<!-- PORTFOLIO -->  
<section id="portfolio">  
  <div class="section-wrap section-pad">  
    <div style="text-align:center;margin-bottom:3rem;">  
      <p class="section-eyebrow reveal" style="justify-content:center;">Nos réalisations</p>  
      <div class="divider reveal reveal-delay-1" style="margin:0 auto 1rem;"></div>  
      <h2 class="section-title reveal reveal-delay-2">Notre <span class="blue-word">portfolio</span></h2>  
      <p class="section-sub reveal reveal-delay-3" style="margin:0 auto;">Explorez une sélection de projets qui illustrent notre savoir-faire.</p>  
    </div>  
    <div class="portfolio-filters reveal">  
      <button class="filter-btn active" onclick="filterPortfolio(this,'all')">Tous</button>  
      <button class="filter-btn" onclick="filterPortfolio(this,'branding')">Branding</button>  
      <button class="filter-btn" onclick="filterPortfolio(this,'video')">Vidéo</button>  
      <button class="filter-btn" onclick="filterPortfolio(this,'motion')">Motion</button>  
      <button class="filter-btn" onclick="filterPortfolio(this,'social')">Social</button>  
    </div>  
    <div class="portfolio-grid reveal reveal-delay-1">  
      <div class="portfolio-item" data-cat="branding">  
        <div class="portfolio-bg p1"><div class="portfolio-placeholder">NOVA<br>BRAND</div></div>  
        <div class="portfolio-overlay">  
          <div class="portfolio-cat">Branding</div>  
          <div class="portfolio-title">Nova Corp – Identité complète</div>  
          <a href="#portfolio" class="portfolio-link">Voir le projet →</a>  
        </div>  
      </div>  
      <div class="portfolio-item" data-cat="motion">  
        <div class="portfolio-bg p2"><div class="portfolio-placeholder">MOTION<br>X</div></div>  
        <div class="portfolio-overlay">  
          <div class="portfolio-cat">Motion Design</div>  
          <div class="portfolio-title">Intro animée 3D – EventMax</div>  
          <a href="#portfolio" class="portfolio-link">Voir le projet →</a>  
        </div>  
      </div>  
      <div class="portfolio-item" data-cat="video">  
        <div class="portfolio-bg p3"><div class="portfolio-placeholder">SPOT<br>PUB</div></div>  
        <div class="portfolio-overlay">  
          <div class="portfolio-cat">Vidéo</div>  
          <div class="portfolio-title">Spot publicitaire – GreenLife</div>  
          <a href="#portfolio" class="portfolio-link">Voir le projet →</a>  
        </div>  
      </div>  
      <div class="portfolio-item" data-cat="social">  
        <div class="portfolio-bg p4"><div class="portfolio-placeholder">SOCIAL<br>MEDIA</div></div>  
        <div class="portfolio-overlay">  
          <div class="portfolio-cat">Réseaux Sociaux</div>  
          <div class="portfolio-title">Contenu Instagram – LuxeMode</div>  
          <a href="#portfolio" class="portfolio-link">Voir le projet →</a>  
        </div>  
      </div>  
      <div class="portfolio-item" data-cat="branding">  
        <div class="portfolio-bg p5"><div class="portfolio-placeholder">VISUAL<br>ID</div></div>  
        <div class="portfolio-overlay">  
          <div class="portfolio-cat">Design</div>  
          <div class="portfolio-title">Rebranding – TechStart Dakar</div>  
          <a href="#portfolio" class="portfolio-link">Voir le projet →</a>  
        </div>  
      </div>  
      <div class="portfolio-item" data-cat="video">  
        <div class="portfolio-bg p6"><div class="portfolio-placeholder">CINÉMA<br>TIQUE</div></div>  
        <div class="portfolio-overlay">  
          <div class="portfolio-cat">Audiovisuel</div>  
          <div class="portfolio-title">Film corporate – InvestSen</div>  
          <a href="#portfolio" class="portfolio-link">Voir le projet →</a>  
        </div>  
      </div>  
    </div>  
  </div>  
</section>  
  
<!-- PROCESS -->  
<section id="process">  
  <div class="section-wrap section-pad">  
    <div style="text-align:center;margin-bottom:4rem;">  
      <p class="section-eyebrow reveal" style="justify-content:center;">Notre méthode</p>  
      <div class="divider reveal reveal-delay-1" style="margin:0 auto 1rem;"></div>  
      <h2 class="section-title reveal reveal-delay-2">Comment nous <span class="blue-word">travaillons</span></h2>  
    </div>  
    <div class="process-grid">  
      <div class="process-step reveal">  
        <div class="process-num">01</div>  
        <div class="process-title">Brief & Découverte</div>  
        <div class="process-desc">Nous plongeons dans votre univers, comprenons vos objectifs et définissons ensemble la vision du projet.</div>  
      </div>  
      <div class="process-step reveal reveal-delay-1">  
        <div class="process-num">02</div>  
        <div class="process-title">Stratégie Créative</div>  
        <div class="process-desc">Moodboards, concepts et directions artistiques : nous construisons le fil conducteur de votre identité.</div>  
      </div>  
      <div class="process-step reveal reveal-delay-2">  
        <div class="process-num">03</div>  
        <div class="process-title">Production</div>  
        <div class="process-desc">Notre équipe donne vie au projet avec excellence, en vous impliquant à chaque étape clé.</div>  
      </div>  
      <div class="process-step reveal reveal-delay-3">  
        <div class="process-num">04</div>  
        <div class="process-title">Livraison & Suivi</div>  
        <div class="process-desc">Fichiers finaux, formats adaptés et accompagnement post-livraison pour garantir votre succès.</div>  
      </div>  
    </div>  
  </div>  
</section>  
  
<!-- TESTIMONIALS -->  
<section id="testimonials">  
  <div class="section-wrap section-pad">  
    <div style="text-align:center;margin-bottom:3.5rem;">  
      <p class="section-eyebrow reveal" style="justify-content:center;">Ce qu'ils disent</p>  
      <div class="divider reveal reveal-delay-1" style="margin:0 auto 1rem;"></div>  
      <h2 class="section-title reveal reveal-delay-2">Avis de nos <span class="blue-word">clients</span></h2>  
    </div>  
    <div class="testi-grid">  
      <div class="testi-card reveal">  
        <div class="testi-stars">★★★★★</div>  
        <p class="testi-text">« YuGo Director a transformé notre image de marque du tout au tout. Le résultat dépasse largement nos attentes — professionnel, moderne, et parfaitement aligné avec notre vision. »</p>  
        <div class="testi-author">  
          <div class="testi-avatar">AM</div>  
          <div>  
            <div class="testi-name">Aminata Mbaye</div>  
            <div class="testi-role">CEO, LuxeMode Dakar</div>  
          </div>  
        </div>  
      </div>  
      <div class="testi-card reveal reveal-delay-1">  
        <div class="testi-stars">★★★★★</div>  
        <p class="testi-text">« Le spot publicitaire qu'ils ont réalisé pour notre lancement a généré 3× plus d'engagement que nos précédentes campagnes. Une équipe créative exceptionnelle. »</p>  
        <div class="testi-author">  
          <div class="testi-avatar">OD</div>  
          <div>  
            <div class="testi-name">Oumar Diallo</div>  
            <div class="testi-role">Directeur Marketing, TechStart</div>  
          </div>  
        </div>  
      </div>  
      <div class="testi-card reveal reveal-delay-2">  
        <div class="testi-stars">★★★★★</div>  
        <p class="testi-text">« Leur maîtrise du motion design est bluffante. Notre intro vidéo est devenue notre signature. Réactifs, talentueux, et passionnés par leur métier — je recommande vivement. »</p>  
        <div class="testi-author">  
          <div class="testi-avatar">FN</div>  
          <div>  
            <div class="testi-name">Fatou Ndiaye</div>  
            <div class="testi-role">Fondatrice, GreenLife Sénégal</div>  
          </div>  
        </div>  
      </div>  
    </div>  
  </div>  
</section>  
  
<!-- CTA BAND -->  
<section id="cta-band">  
  <h2 class="section-title">Prêt à faire la différence ?</h2>  
  <p>Votre prochain projet mérite l'excellence créative. Parlons-en dès aujourd'hui.</p>  
  <a href="#contact" class="btn-white">✦ Démarrer mon projet</a>  
</section>  
  
<!-- CONTACT -->  
<section id="contact">  
  <div class="section-wrap section-pad">  
    <div class="contact-grid">  
      <div>  
        <p class="section-eyebrow reveal">Travaillons ensemble</p>  
        <div class="divider reveal reveal-delay-1"></div>  
        <h2 class="section-title reveal reveal-delay-2">Contactez<br><span class="blue-word">YuGo Director</span></h2>  
        <div class="contact-info-items reveal reveal-delay-3">  
          <a href="tel:+221771234567" class="contact-item">  
            <div class="contact-icon">📞</div>  
            <div>  
              <div class="contact-item-label">Téléphone</div>  
              <div class="contact-item-val">+221 77 123 45 67</div>  
            </div>  
          </a>  
          <a href="mailto:contact@yugodirector.com" class="contact-item">  
            <div class="contact-icon">✉️</div>  
            <div>  
              <div class="contact-item-label">Email</div>  
              <div class="contact-item-val">contact@yugodirector.com</div>  
            </div>  
          </a>  
          <a href="https://wa.me/221771234567" class="contact-item">  
            <div class="contact-icon">💬</div>  
            <div>  
              <div class="contact-item-label">WhatsApp</div>  
              <div class="contact-item-val">+221 77 123 45 67</div>  
            </div>  
          </a>  
        </div>  
        <div class="social-links reveal reveal-delay-4">  
          <a href="#" class="social-btn" title="Instagram">📸</a>  
          <a href="#" class="social-btn" title="Facebook">📘</a>  
          <a href="#" class="social-btn" title="TikTok">🎵</a>  
          <a href="#" class="social-btn" title="YouTube">▶️</a>  
        </div>  
        <div class="map-placeholder reveal" style="margin-top:1.5rem;">  
          <iframe  
            src="https://www.openstreetmap.org/export/embed.html?bbox=-17.45,14.65,-17.40,14.70&layer=mapnik"  
            title="Localisation YuGo Director"  
          ></iframe>  
        </div>  
      </div>  
      <div class="reveal reveal-delay-1">  
        <form class="contact-form" onsubmit="submitForm(event)">  
          <div class="form-row">  
            <div class="form-group">  
              <label class="form-label">Prénom *</label>  
              <input type="text" class="form-input" placeholder="Votre prénom" required />  
            </div>  
            <div class="form-group">  
              <label class="form-label">Nom *</label>  
              <input type="text" class="form-input" placeholder="Votre nom" required />  
            </div>  
          </div>  
          <div class="form-group">  
            <label class="form-label">Email *</label>  
            <input type="email" class="form-input" placeholder="votre@email.com" required />  
          </div>  
          <div class="form-group">  
            <label class="form-label">Téléphone</label>  
            <input type="tel" class="form-input" placeholder="+221 77 000 00 00" />  
          </div>  
          <div class="form-group">  
            <label class="form-label">Service souhaité</label>  
            <select class="form-select">  
              <option value="">Choisir un service</option>  
              <option>Design Graphique</option>  
              <option>Création de Logo</option>  
              <option>Montage Vidéo</option>  
              <option>Motion Design</option>  
              <option>Production Audiovisuelle</option>  
              <option>Réseaux Sociaux</option>  
              <option>Branding Complet</option>  
            </select>  
          </div>  
          <div class="form-group">  
            <label class="form-label">Votre message *</label>  
            <textarea class="form-textarea" placeholder="Décrivez votre projet, vos besoins, votre budget…" required></textarea>  
          </div>  
          <button type="submit" class="form-submit">  
            ✦ Envoyer ma demande  
          </button>  
        </form>  
      </div>  
    </div>  
  </div>  
</section>  
  
<!-- FOOTER -->  
<footer>  
  <div class="footer-top">  
    <div class="footer-brand">  
      <a href="#hero" class="logo">  
        <div class="logo-mark" style="animation:none;"></div>  
        YuGo Director  
      </a>  
      <p>L'agence créative qui transforme vos idées en expériences visuelles mémorables. Design, Vidéo, Branding — au service de votre ambition.</p>  
    </div>  
    <div class="footer-col">  
      <h4>Services</h4>  
      <ul>  
        <li><a href="#services">Design Graphique</a></li>  
        <li><a href="#services">Motion Design</a></li>  
        <li><a href="#services">Montage Vidéo</a></li>  
        <li><a href="#services">Branding</a></li>  
        <li><a href="#services">Réseaux Sociaux</a></li>  
      </ul>  
    </div>  
    <div class="footer-col">  
      <h4>Agence</h4>  
      <ul>  
        <li><a href="#about">À propos</a></li>  
        <li><a href="#portfolio">Portfolio</a></li>  
        <li><a href="#testimonials">Témoignages</a></li>  
        <li><a href="#process">Notre méthode</a></li>  
      </ul>  
    </div>  
    <div class="footer-col">  
      <h4>Contact</h4>  
      <ul>  
        <li><a href="tel:+221771234567">+221 77 123 45 67</a></li>  
        <li><a href="mailto:contact@yugodirector.com">contact@yugodirector.com</a></li>  
        <li><a href="#">Instagram</a></li>  
        <li><a href="#">TikTok</a></li>  
        <li><a href="#">YouTube</a></li>  
      </ul>  
    </div>  
  </div>  
  <div class="footer-bottom">  
    <div class="footer-copy">© 2024 YuGo Director. Tous droits réservés.</div>  
    <div class="footer-slogan">YuGo Director – L'art de donner vie à votre vision.</div>  
  </div>  
</footer>  
  
<!-- WHATSAPP BUTTON -->  
<a href="https://wa.me/221771234567" class="whatsapp-btn" target="_blank" title="WhatsApp" rel="noopener">💬</a>  
  
<script>  
  // CURSOR  
  const cursor = document.getElementById('cursor');  
  const ring = document.getElementById('cursorRing');  
  let mx = 0, my = 0, rx = 0, ry = 0;  
  document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; });  
  function animateCursor() {  
    cursor.style.left = mx + 'px'; cursor.style.top = my + 'px';  
    rx += (mx - rx) * 0.12; ry += (my - ry) * 0.12;  
    ring.style.left = rx + 'px'; ring.style.top = ry + 'px';  
    requestAnimationFrame(animateCursor);  
  }  
  animateCursor();  
  
  // NAV SCROLL  
  const nav = document.getElementById('navbar');  
  window.addEventListener('scroll', () => {  
    nav.classList.toggle('scrolled', window.scrollY > 40);  
  });  
  
  // HAMBURGER  
  const ham = document.getElementById('hamburger');  
  const mob = document.getElementById('mobileMenu');  
  ham.addEventListener('click', () => mob.classList.toggle('open'));  
  function closeMobile() { mob.classList.remove('open'); }  
  
  // COUNTER ANIMATION  
  function animateCounter(el) {  
    const target = parseInt(el.dataset.target);  
    const duration = 1800;  
    const start = performance.now();  
    function step(now) {  
      const elapsed = now - start;  
      const progress = Math.min(elapsed / duration, 1);  
      const ease = 1 - Math.pow(1 - progress, 3);  
      el.textContent = Math.floor(ease * target);  
      if (progress < 1) requestAnimationFrame(step);  
      else el.textContent = target;  
    }  
    requestAnimationFrame(step);  
  }  
  
  // REVEAL ON SCROLL  
  const revealEls = document.querySelectorAll('.reveal');  
  const counters = document.querySelectorAll('.counter');  
  let countersStarted = false;  
  
  const obs = new IntersectionObserver((entries) => {  
    entries.forEach(e => {  
      if (e.isIntersecting) { e.target.classList.add('visible'); obs.unobserve(e.target); }  
    });  
  }, { threshold: 0.12 });  
  
  revealEls.forEach(el => obs.observe(el));  
  
  const counterObs = new IntersectionObserver((entries) => {  
    entries.forEach(e => {  
      if (e.isIntersecting && !countersStarted) {  
        countersStarted = true;  
        counters.forEach(c => animateCounter(c));  
      }  
    });  
  }, { threshold: 0.5 });  
  
  const statsSection = document.querySelector('.hero-stats');  
  if (statsSection) counterObs.observe(statsSection);  
  
  // PORTFOLIO FILTER  
  function filterPortfolio(btn, cat) {  
    document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));  
    btn.classList.add('active');  
    document.querySelectorAll('.portfolio-item').forEach(item => {  
      const show = cat === 'all' || item.dataset.cat === cat;  
      item.style.opacity = show ? '1' : '0.2';  
      item.style.transform = show ? 'scale(1)' : 'scale(0.97)';  
      item.style.transition = 'opacity 0.3s, transform 0.3s';  
    });  
  }  
  
  // FORM SUBMIT  
  function submitForm(e) {  
    e.preventDefault();  
    const btn = e.target.querySelector('.form-submit');  
    btn.textContent = '✓ Message envoyé !';  
    btn.style.background = '#00AA55';  
    setTimeout(() => {  
      btn.innerHTML = '✦ Envoyer ma demande';  
      btn.style.background = '';  
      e.target.reset();  
    }, 3500);  
  }  
  
  // PARALLAX HERO GRID  
  window.addEventListener('scroll', () => {  
    const scrollY = window.scrollY;  
    const grid = document.querySelector('.hero-grid');  
    if (grid) grid.style.transform = `translateY(${scrollY * 0.3}px)`;  
  });  
</script>  
</body>  
</html>  
