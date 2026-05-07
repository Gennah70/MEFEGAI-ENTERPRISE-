# MEFEGAI-ENTERPRISE-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mefegai Enterprise Ltd</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Barlow:wght@300;400;600;700&family=Barlow+Condensed:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --gold: #c9a84c;
    --gold-light: #e8c87a;
    --dark: #0a0a0f;
    --dark-mid: #12131a;
    --dark-panel: #1a1b26;
    --slate: #2a2d3e;
    --text: #e8e8f0;
    --muted: #8890aa;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--dark);
    color: var(--text);
    font-family: 'Barlow', sans-serif;
    overflow-x: hidden;
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; width: 100%; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 1.2rem 4rem;
    background: rgba(10,10,15,0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(201,168,76,0.15);
  }
  .nav-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.6rem;
    letter-spacing: 0.12em;
    color: var(--gold);
  }
  .nav-links { display: flex; gap: 2.5rem; list-style: none; }
  .nav-links a {
    text-decoration: none;
    color: var(--muted);
    font-size: 0.8rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    transition: color 0.25s;
  }
  .nav-links a:hover { color: var(--gold); }
  .nav-cta {
    background: var(--gold);
    color: var(--dark);
    padding: 0.55rem 1.6rem;
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    text-decoration: none;
    transition: background 0.25s;
  }
  .nav-cta:hover { background: var(--gold-light); }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: flex; align-items: center;
    position: relative;
    overflow: hidden;
    padding: 8rem 4rem 4rem;
  }
  .hero-bg {
    position: absolute; inset: 0;
    background:
      linear-gradient(135deg, rgba(201,168,76,0.04) 0%, transparent 60%),
      radial-gradient(ellipse at 70% 50%, rgba(201,168,76,0.06) 0%, transparent 60%),
      var(--dark);
  }
  .hero-grid-lines {
    position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(201,168,76,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(201,168,76,0.04) 1px, transparent 1px);
    background-size: 60px 60px;
    animation: gridShift 20s linear infinite;
  }
  @keyframes gridShift { to { transform: translateY(60px); } }

  .hero-content { position: relative; z-index: 2; max-width: 800px; }
  .hero-eyebrow {
    font-size: 0.75rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 0.8s 0.2s forwards;
  }
  .hero-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(4rem, 9vw, 8rem);
    line-height: 0.92;
    letter-spacing: 0.03em;
    color: var(--text);
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 0.8s 0.4s forwards;
  }
  .hero-title span { color: var(--gold); }
  .hero-sub {
    font-size: 1.1rem;
    line-height: 1.7;
    color: var(--muted);
    max-width: 520px;
    margin-bottom: 3rem;
    font-weight: 300;
    opacity: 0;
    animation: fadeUp 0.8s 0.6s forwards;
  }
  .hero-actions {
    display: flex; gap: 1.2rem; align-items: center;
    opacity: 0;
    animation: fadeUp 0.8s 0.8s forwards;
  }
  .btn-primary {
    background: var(--gold);
    color: var(--dark);
    padding: 0.9rem 2.5rem;
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    text-decoration: none;
    display: inline-block;
    transition: background 0.25s, transform 0.2s;
  }
  .btn-primary:hover { background: var(--gold-light); transform: translateY(-2px); }
  .btn-ghost {
    color: var(--muted);
    font-size: 0.8rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    text-decoration: none;
    display: inline-flex; align-items: center; gap: 0.5rem;
    transition: color 0.25s;
  }
  .btn-ghost:hover { color: var(--gold); }
  .btn-ghost::after { content: '→'; }

  .hero-accent {
    position: absolute; right: 4rem; top: 50%;
    transform: translateY(-50%);
    width: 380px; height: 380px;
    border: 1px solid rgba(201,168,76,0.2);
    border-radius: 50%;
    animation: rotate 30s linear infinite;
    opacity: 0;
    animation: fadeIn 1.2s 1s forwards, rotate 30s 1.2s linear infinite;
  }
  .hero-accent::before {
    content: '';
    position: absolute; inset: 20px;
    border: 1px solid rgba(201,168,76,0.1);
    border-radius: 50%;
  }
  .hero-accent::after {
    content: '';
    position: absolute;
    top: -4px; left: 50%;
    width: 8px; height: 8px;
    background: var(--gold);
    border-radius: 50%;
    transform: translateX(-50%);
  }
  @keyframes rotate { to { transform: translateY(-50%) rotate(360deg); } }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeIn {
    from { opacity: 0; } to { opacity: 1; }
  }

  /* ── DIVIDER ── */
  .divider {
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
    margin: 0 4rem;
    opacity: 0.3;
  }

  /* ── STATS BAR ── */
  .stats-bar {
    background: var(--dark-panel);
    border-top: 1px solid rgba(201,168,76,0.1);
    border-bottom: 1px solid rgba(201,168,76,0.1);
    padding: 2.5rem 4rem;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1rem;
  }
  .stat { text-align: center; padding: 0.5rem; }
  .stat-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2.8rem;
    color: var(--gold);
    line-height: 1;
  }
  .stat-label {
    font-size: 0.72rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--muted);
    margin-top: 0.4rem;
  }

  /* ── SECTION ── */
  section { padding: 6rem 4rem; }
  .section-tag {
    font-size: 0.72rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1rem;
  }
  .section-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(2.5rem, 5vw, 4rem);
    letter-spacing: 0.04em;
    line-height: 1;
    margin-bottom: 1.5rem;
  }
  .section-body {
    font-size: 1rem;
    line-height: 1.8;
    color: var(--muted);
    max-width: 560px;
    font-weight: 300;
  }

  /* ── SERVICES ── */
  .services-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1.5px;
    background: rgba(201,168,76,0.1);
    border: 1px solid rgba(201,168,76,0.1);
    margin-top: 4rem;
  }
  .service-card {
    background: var(--dark-mid);
    padding: 2.8rem 2.5rem;
    position: relative;
    overflow: hidden;
    transition: background 0.3s;
    cursor: default;
  }
  .service-card::before {
    content: '';
    position: absolute; left: 0; top: 0;
    width: 3px; height: 0;
    background: var(--gold);
    transition: height 0.4s;
  }
  .service-card:hover { background: var(--dark-panel); }
  .service-card:hover::before { height: 100%; }
  .service-icon {
    width: 52px; height: 52px;
    border: 1px solid rgba(201,168,76,0.3);
    display: flex; align-items: center; justify-content: center;
    font-size: 1.5rem;
    margin-bottom: 1.5rem;
    color: var(--gold);
    transition: border-color 0.3s, background 0.3s;
  }
  .service-card:hover .service-icon {
    background: rgba(201,168,76,0.1);
    border-color: var(--gold);
  }
  .service-name {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 1.25rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    margin-bottom: 0.6rem;
    color: var(--text);
  }
  .service-sub {
    font-size: 0.85rem;
    color: var(--gold);
    letter-spacing: 0.05em;
    margin-bottom: 1rem;
  }
  .service-desc {
    font-size: 0.9rem;
    color: var(--muted);
    line-height: 1.7;
  }

  /* ── ABOUT ── */
  .about-layout {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6rem;
    align-items: center;
  }
  .about-visual {
    position: relative;
    height: 420px;
  }
  .about-box {
    position: absolute;
    background: var(--dark-panel);
    border: 1px solid rgba(201,168,76,0.15);
  }
  .about-box-1 { inset: 0 60px 60px 0; }
  .about-box-2 {
    inset: 60px 0 0 60px;
    background: var(--slate);
    border-color: rgba(201,168,76,0.25);
    display: flex; align-items: center; justify-content: center;
    flex-direction: column;
    gap: 0.5rem;
  }
  .about-box-2 span {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 4rem;
    color: var(--gold);
    line-height: 1;
  }
  .about-box-2 small {
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--muted);
  }
  .about-corner {
    position: absolute;
    width: 24px; height: 24px;
    border-top: 2px solid var(--gold);
    border-left: 2px solid var(--gold);
    top: -1px; left: -1px;
  }
  .about-values {
    margin-top: 2.5rem;
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }
  .value-row {
    display: flex; align-items: flex-start; gap: 1rem;
    padding: 1rem 1.2rem;
    border-left: 2px solid transparent;
    transition: border-color 0.25s, background 0.25s;
  }
  .value-row:hover {
    border-color: var(--gold);
    background: rgba(201,168,76,0.04);
  }
  .value-dot {
    width: 8px; height: 8px;
    background: var(--gold);
    border-radius: 50%;
    flex-shrink: 0;
    margin-top: 6px;
  }
  .value-text strong {
    display: block;
    font-size: 0.85rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--text);
    margin-bottom: 0.2rem;
  }
  .value-text span {
    font-size: 0.85rem;
    color: var(--muted);
  }

  /* ── CONTACT ── */
  #contact { background: var(--dark-mid); }
  .contact-layout {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
    align-items: start;
  }
  .contact-details { margin-top: 2.5rem; display: flex; flex-direction: column; gap: 1.5rem; }
  .contact-item {
    display: flex; gap: 1.2rem; align-items: flex-start;
  }
  .contact-icon {
    width: 42px; height: 42px;
    border: 1px solid rgba(201,168,76,0.3);
    display: flex; align-items: center; justify-content: center;
    color: var(--gold);
    font-size: 1rem;
    flex-shrink: 0;
  }
  .contact-label {
    font-size: 0.72rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 0.3rem;
  }
  .contact-val {
    font-size: 0.95rem;
    color: var(--text);
  }
  .contact-form { display: flex; flex-direction: column; gap: 1.2rem; }
  .form-group { display: flex; flex-direction: column; gap: 0.4rem; }
  .form-label {
    font-size: 0.72rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--muted);
  }
  .form-input, .form-textarea {
    background: var(--dark);
    border: 1px solid rgba(201,168,76,0.2);
    color: var(--text);
    padding: 0.85rem 1rem;
    font-family: 'Barlow', sans-serif;
    font-size: 0.9rem;
    outline: none;
    transition: border-color 0.25s;
    width: 100%;
  }
  .form-input:focus, .form-textarea:focus { border-color: var(--gold); }
  .form-textarea { resize: vertical; min-height: 120px; }
  .form-submit {
    background: var(--gold);
    color: var(--dark);
    border: none;
    padding: 1rem 2rem;
    font-family: 'Barlow', sans-serif;
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    cursor: pointer;
    transition: background 0.25s;
    align-self: flex-start;
  }
  .form-submit:hover { background: var(--gold-light); }

  /* ── FOOTER ── */
  footer {
    background: var(--dark);
    border-top: 1px solid rgba(201,168,76,0.15);
    padding: 2rem 4rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  .footer-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.2rem;
    letter-spacing: 0.12em;
    color: var(--gold);
  }
  .footer-copy {
    font-size: 0.75rem;
    color: var(--muted);
    letter-spacing: 0.05em;
  }
  .footer-links { display: flex; gap: 2rem; }
  .footer-links a {
    font-size: 0.75rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--muted);
    text-decoration: none;
    transition: color 0.25s;
  }
  .footer-links a:hover { color: var(--gold); }

  /* ── RESPONSIVE ── */
  @media (max-width: 900px) {
    nav { padding: 1rem 1.5rem; }
    .nav-links { display: none; }
    .hero { padding: 7rem 1.5rem 3rem; }
    .hero-accent { display: none; }
    .stats-bar { grid-template-columns: repeat(2,1fr); padding: 2rem 1.5rem; }
    section { padding: 4rem 1.5rem; }
    .services-grid { grid-template-columns: 1fr; }
    .about-layout, .contact-layout { grid-template-columns: 1fr; gap: 3rem; }
    .about-visual { height: 260px; }
    footer { flex-direction: column; gap: 1rem; text-align: center; padding: 2rem 1.5rem; }
    .footer-links { justify-content: center; }
    .divider { margin: 0 1.5rem; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">Mefegai Enterprise</div>
  <ul class="nav-links">
    <li><a href="#services">Services</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="#contact" class="nav-cta">Get in Touch</a>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-bg"></div>
  <div class="hero-grid-lines"></div>
  <div class="hero-content">
    <p class="hero-eyebrow">Mefegai Enterprise Ltd — Iconic Towers, Accra</p>
    <h1 class="hero-title">End-to-End<br><span>Solutions</span><br>Delivered.</h1>
    <p class="hero-sub">From roads and bridges to military logistics, heavy machinery, and furniture fit-outs — we engineer and deliver comprehensive solutions across critical industries.</p>
    <div class="hero-actions">
      <a href="#services" class="btn-primary">Our Services</a>
      <a href="#contact" class="btn-ghost">Get a Quote</a>
    </div>
  </div>
  <div class="hero-accent"></div>
</section>

<!-- STATS -->
<div class="stats-bar">
  <div class="stat">
    <div class="stat-num">4+</div>
    <div class="stat-label">Core Sectors</div>
  </div>
  <div class="stat">
    <div class="stat-num">100%</div>
    <div class="stat-label">End-to-End Delivery</div>
  </div>
  <div class="stat">
    <div class="stat-num">24/7</div>
    <div class="stat-label">Client Support</div>
  </div>
  <div class="stat">
    <div class="stat-num">GH</div>
    <div class="stat-label">Based in Ghana</div>
  </div>
</div>

<!-- SERVICES -->
<section id="services">
  <p class="section-tag">What We Do</p>
  <h2 class="section-title">Our Core<br>Service Areas</h2>
  <p class="section-body">We deliver integrated, end-to-end solutions across four critical sectors — combining deep expertise with reliable execution.</p>

  <div class="services-grid">
    <div class="service-card">
      <div class="service-icon">🏗️</div>
      <div class="service-name">Construction &amp; Infrastructure</div>
      <div class="service-sub">Roads, Bridges &amp; Development</div>
      <p class="service-desc">We plan, supply, and deliver large-scale infrastructure projects — roads, bridges, and civil development — from initial design through to final handover.</p>
    </div>
    <div class="service-card">
      <div class="service-icon">🚜</div>
      <div class="service-name">Heavy Machinery &amp; Automine Cars</div>
      <div class="service-sub">Specialized Vehicles &amp; Supplies</div>
      <p class="service-desc">Sourcing and supplying specialized heavy-duty vehicles and machinery for mining, construction, and industrial applications across West Africa.</p>
    </div>
    <div class="service-card">
      <div class="service-icon">🪖</div>
      <div class="service-name">Military &amp; Defence</div>
      <div class="service-sub">Gears, Equipment &amp; Logistics</div>
      <p class="service-desc">Providing defence-grade gear, tactical equipment, and full logistical support to security agencies and government bodies.</p>
    </div>
    <div class="service-card">
      <div class="service-icon">🛋️</div>
      <div class="service-name">Furniture &amp; Fit-Outs</div>
      <div class="service-sub">Manufacturing &amp; Supplies</div>
      <p class="service-desc">Custom furniture manufacturing and full interior fit-out services for corporate offices, commercial spaces, and institutional buildings.</p>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ABOUT -->
<section id="about">
  <div class="about-layout">
    <div class="about-visual">
      <div class="about-box about-box-1"></div>
      <div class="about-box about-box-2">
        <div class="about-corner"></div>
        <span>MEL</span>
        <small>Trusted Delivery</small>
      </div>
    </div>
    <div>
      <p class="section-tag">Who We Are</p>
      <h2 class="section-title">Built on Trust,<br>Driven by Results</h2>
      <p class="section-body">Mefegai Enterprise Ltd is a multi-sector solutions company headquartered at Iconic Towers, Accra. We combine industry expertise with a commitment to delivering quality outcomes across construction, defence, machinery, and interiors.</p>
      <div class="about-values">
        <div class="value-row">
          <div class="value-dot"></div>
          <div class="value-text">
            <strong>Integrity</strong>
            <span>Transparent operations and honest partnerships in every engagement.</span>
          </div>
        </div>
        <div class="value-row">
          <div class="value-dot"></div>
          <div class="value-text">
            <strong>Reliability</strong>
            <span>On-time, on-spec delivery — no matter the scale or complexity.</span>
          </div>
        </div>
        <div class="value-row">
          <div class="value-dot"></div>
          <div class="value-text">
            <strong>Innovation</strong>
            <span>Modern solutions and equipment to stay ahead in every sector we serve.</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- CONTACT -->
<section id="contact">
  <div class="contact-layout">
    <div>
      <p class="section-tag">Reach Us</p>
      <h2 class="section-title">Let's Work<br>Together</h2>
      <p class="section-body">Ready to discuss your project? Our team is available to provide solutions tailored to your specific needs.</p>
      <div class="contact-details">
        <div class="contact-item">
          <div class="contact-icon">📞</div>
          <div>
            <div class="contact-label">Phone</div>
            <div class="contact-val">024 562 6290 / 024 562 6288</div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon">✉️</div>
          <div>
            <div class="contact-label">Email</div>
            <div class="contact-val">mefegei.hh@gmail.com</div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon">📍</div>
          <div>
            <div class="contact-label">Address</div>
            <div class="contact-val">Iconic Towers, First Floor<br>Accra, Ghana</div>
          </div>
        </div>
      </div>
    </div>
    <div class="contact-form">
      <div class="form-group">
        <label class="form-label">Full Name</label>
        <input type="text" class="form-input" placeholder="Your name">
      </div>
      <div class="form-group">
        <label class="form-label">Email Address</label>
        <input type="email" class="form-input" placeholder="your@email.com">
      </div>
      <div class="form-group">
        <label class="form-label">Service Interest</label>
        <input type="text" class="form-input" placeholder="e.g. Construction, Heavy Machinery…">
      </div>
      <div class="form-group">
        <label class="form-label">Message</label>
        <textarea class="form-textarea" placeholder="Tell us about your project…"></textarea>
      </div>
      <button class="form-submit" onclick="alert('Thank you! We will be in touch shortly.')">Send Message →</button>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">Mefegai Enterprise Ltd</div>
  <div class="footer-copy">© 2026 Mefegai Enterprise Ltd. All rights reserved.</div>
  <div class="footer-links">
    <a href="#home">Home</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
  </div>
</footer>

</body>
</html>
