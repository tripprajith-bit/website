!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hoodie Fit — Streetwear for the Bold</title>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Anton&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
 
    :root {
      --black: #0a0a0a;
      --black-2: #111111;
      --black-3: #1a1a1a;
      --gold: #c9a84c;
      --gold-light: #e8c96a;
      --gold-dim: #7a6228;
      --white: #f0ede6;
      --gray: #888;
      --font-display: 'Bebas Neue', 'Anton', sans-serif;
      --font-body: 'Inter', sans-serif;
    }
 
    html { scroll-behavior: smooth; }
 
    body {
      background: var(--black);
      color: var(--white);
      font-family: var(--font-body);
      overflow-x: hidden;
    }
 
    /* ── SCROLLBAR ── */
    ::-webkit-scrollbar { width: 4px; }
    ::-webkit-scrollbar-track { background: var(--black); }
    ::-webkit-scrollbar-thumb { background: var(--gold-dim); border-radius: 2px; }
 
    /* ── NAV ── */
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px 40px;
      background: linear-gradient(to bottom, rgba(10,10,10,0.95), transparent);
      backdrop-filter: blur(6px);
    }
 
    .nav-logo {
      font-family: var(--font-display);
      font-size: 26px;
      letter-spacing: 4px;
      color: var(--gold);
      text-decoration: none;
    }
 
    .nav-links {
      display: flex;
      gap: 32px;
      list-style: none;
    }
 
    .nav-links a {
      color: var(--white);
      text-decoration: none;
      font-size: 11px;
      letter-spacing: 2px;
      text-transform: uppercase;
      font-weight: 500;
      opacity: 0.7;
      transition: opacity 0.2s, color 0.2s;
    }
 
    .nav-links a:hover { opacity: 1; color: var(--gold); }
 
    .nav-cta {
      background: var(--gold);
      color: var(--black) !important;
      padding: 8px 20px;
      opacity: 1 !important;
      font-weight: 600 !important;
      transition: background 0.2s !important;
    }
 
    .nav-cta:hover { background: var(--gold-light) !important; }
 
    /* ── HERO ── */
    #hero {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: flex-start;
      padding: 120px 40px 60px;
      position: relative;
      overflow: hidden;
    }
 
    .hero-bg-text {
      position: absolute;
      top: 50%;
      left: -20px;
      transform: translateY(-50%);
      font-family: var(--font-display);
      font-size: clamp(120px, 22vw, 320px);
      color: transparent;
      -webkit-text-stroke: 1px rgba(201,168,76,0.08);
      white-space: nowrap;
      pointer-events: none;
      user-select: none;
      letter-spacing: -4px;
    }
 
    .hero-tag {
      font-size: 10px;
      letter-spacing: 4px;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 20px;
      font-weight: 500;
    }
 
    .hero-title {
      font-family: var(--font-display);
      font-size: clamp(64px, 12vw, 160px);
      line-height: 0.9;
      letter-spacing: 2px;
      color: var(--white);
      margin-bottom: 8px;
    }
 
    .hero-title span {
      color: var(--gold);
      display: block;
    }
 
    .hero-sub {
      font-size: 13px;
      letter-spacing: 1.5px;
      color: var(--gray);
      margin-top: 24px;
      max-width: 340px;
      line-height: 1.7;
    }
 
    .hero-actions {
      display: flex;
      gap: 16px;
      margin-top: 40px;
      flex-wrap: wrap;
    }
 
    .btn-primary {
      background: var(--gold);
      color: var(--black);
      padding: 14px 36px;
      font-family: var(--font-display);
      font-size: 16px;
      letter-spacing: 3px;
      text-decoration: none;
      display: inline-block;
      transition: background 0.2s, transform 0.1s;
    }
 
    .btn-primary:hover { background: var(--gold-light); transform: translateY(-1px); }
 
    .btn-outline {
      border: 1px solid var(--gold-dim);
      color: var(--gold);
      padding: 14px 36px;
      font-family: var(--font-display);
      font-size: 16px;
      letter-spacing: 3px;
      text-decoration: none;
      display: inline-block;
      transition: border-color 0.2s, color 0.2s;
    }
 
    .btn-outline:hover { border-color: var(--gold); color: var(--gold-light); }
 
    .hero-scroll {
      position: absolute;
      bottom: 40px;
      right: 40px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      opacity: 0.4;
    }
 
    .hero-scroll span {
      font-size: 9px;
      letter-spacing: 3px;
      text-transform: uppercase;
      writing-mode: vertical-rl;
    }
 
    .scroll-line {
      width: 1px;
      height: 60px;
      background: linear-gradient(to bottom, var(--gold), transparent);
      animation: scrollPulse 1.8s ease-in-out infinite;
    }
 
    @keyframes scrollPulse {
      0%, 100% { opacity: 0.3; }
      50% { opacity: 1; }
    }
 
    /* ── MARQUEE ── */
    .marquee-wrap {
      background: var(--gold);
      padding: 12px 0;
      overflow: hidden;
      white-space: nowrap;
    }
 
    .marquee-inner {
      display: inline-block;
      animation: marquee 18s linear infinite;
    }
 
    .marquee-inner span {
      font-family: var(--font-display);
      font-size: 13px;
      letter-spacing: 4px;
      color: var(--black);
      padding: 0 32px;
    }
 
    @keyframes marquee {
      from { transform: translateX(0); }
      to { transform: translateX(-50%); }
    }
 
    /* ── SECTION COMMON ── */
    section { padding: 100px 40px; }
 
    .section-tag {
      font-size: 10px;
      letter-spacing: 4px;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 16px;
      font-weight: 500;
    }
 
    .section-title {
      font-family: var(--font-display);
      font-size: clamp(40px, 7vw, 88px);
      line-height: 0.95;
      letter-spacing: 1px;
      margin-bottom: 48px;
    }
 
    /* ── PRODUCTS ── */
    #products { background: var(--black-2); }
 
    .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 2px;
    }
 
    .product-card {
      background: var(--black-3);
      position: relative;
      overflow: hidden;
      cursor: pointer;
      transition: transform 0.3s;
    }
 
    .product-card:hover { transform: scale(1.01); }
 
    .product-card:hover .product-overlay { opacity: 1; }
 
    .product-img {
      width: 100%;
      aspect-ratio: 3/4;
      background: var(--black-3);
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
    }
 
    .product-img-placeholder {
      font-family: var(--font-display);
      font-size: clamp(32px, 5vw, 56px);
      letter-spacing: 2px;
      color: var(--gold-dim);
      text-align: center;
      padding: 20px;
      line-height: 1.1;
    }
 
    .product-img::after {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, rgba(10,10,10,0.8) 0%, transparent 50%);
    }
 
    .product-overlay {
      position: absolute;
      inset: 0;
      background: rgba(201,168,76,0.08);
      opacity: 0;
      transition: opacity 0.3s;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 2;
    }
 
    .product-overlay a {
      background: var(--gold);
      color: var(--black);
      font-family: var(--font-display);
      font-size: 14px;
      letter-spacing: 3px;
      padding: 12px 28px;
      text-decoration: none;
      font-weight: 600;
    }
 
    .product-info {
      padding: 20px;
      position: relative;
      z-index: 1;
    }
 
    .product-badge {
      position: absolute;
      top: 16px;
      right: 16px;
      background: var(--gold);
      color: var(--black);
      font-size: 9px;
      letter-spacing: 2px;
      padding: 4px 10px;
      font-weight: 600;
      text-transform: uppercase;
      z-index: 3;
    }
 
    .product-type {
      font-size: 9px;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--gold-dim);
      margin-bottom: 6px;
    }
 
    .product-name {
      font-family: var(--font-display);
      font-size: 22px;
      letter-spacing: 1px;
      color: var(--white);
      margin-bottom: 8px;
    }
 
    .product-price {
      font-size: 14px;
      color: var(--gold);
      font-weight: 600;
      letter-spacing: 1px;
    }
 
    /* ── ABOUT ── */
    #about {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 80px;
      align-items: center;
    }
 
    .about-visual {
      aspect-ratio: 1;
      background: var(--black-3);
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
    }
 
    .about-visual-text {
      font-family: var(--font-display);
      font-size: clamp(60px, 10vw, 130px);
      color: transparent;
      -webkit-text-stroke: 1px var(--gold-dim);
      letter-spacing: 4px;
      line-height: 1;
      text-align: center;
    }
 
    .about-visual::before {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(ellipse at center, rgba(201,168,76,0.06) 0%, transparent 70%);
    }
 
    .about-content { padding: 20px 0; }
 
    .about-desc {
      font-size: 15px;
      line-height: 1.8;
      color: rgba(240,237,230,0.65);
      margin-bottom: 32px;
    }
 
    .about-stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
      margin-top: 48px;
      padding-top: 40px;
      border-top: 1px solid rgba(201,168,76,0.15);
    }
 
    .stat-num {
      font-family: var(--font-display);
      font-size: 40px;
      color: var(--gold);
      letter-spacing: 1px;
    }
 
    .stat-label {
      font-size: 10px;
      letter-spacing: 2px;
      text-transform: uppercase;
      color: var(--gray);
      margin-top: 4px;
    }
 
    /* ── ORDER / CTA ── */
    #order {
      background: var(--black-3);
      text-align: center;
      padding: 120px 40px;
    }
 
    #order .section-title { margin-bottom: 20px; }
 
    .order-sub {
      font-size: 14px;
      color: var(--gray);
      letter-spacing: 1.5px;
      margin-bottom: 48px;
      line-height: 1.7;
    }
 
    .order-buttons {
      display: flex;
      justify-content: center;
      gap: 20px;
      flex-wrap: wrap;
    }
 
    .btn-whatsapp {
      background: #25D366;
      color: #fff;
      padding: 16px 40px;
      font-family: var(--font-display);
      font-size: 18px;
      letter-spacing: 3px;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 10px;
      transition: background 0.2s, transform 0.1s;
    }
 
    .btn-whatsapp:hover { background: #1ebe5e; transform: translateY(-2px); }
 
    .btn-instagram {
      background: linear-gradient(135deg, #405DE6, #5851DB, #833AB4, #C13584, #E1306C, #FD1D1D);
      color: #fff;
      padding: 16px 40px;
      font-family: var(--font-display);
      font-size: 18px;
      letter-spacing: 3px;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 10px;
      transition: opacity 0.2s, transform 0.1s;
    }
 
    .btn-instagram:hover { opacity: 0.9; transform: translateY(-2px); }
 
    /* ── FOOTER ── */
    footer {
      background: var(--black);
      padding: 60px 40px 30px;
      border-top: 1px solid rgba(201,168,76,0.1);
    }
 
    .footer-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 48px;
      flex-wrap: wrap;
      gap: 32px;
    }
 
    .footer-brand .nav-logo { font-size: 32px; }
 
    .footer-brand p {
      font-size: 11px;
      color: var(--gray);
      letter-spacing: 1px;
      margin-top: 8px;
    }
 
    .footer-links h4 {
      font-size: 10px;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 16px;
    }
 
    .footer-links ul { list-style: none; }
 
    .footer-links li { margin-bottom: 10px; }
 
    .footer-links a {
      font-size: 12px;
      color: var(--gray);
      text-decoration: none;
      letter-spacing: 1px;
      transition: color 0.2s;
    }
 
    .footer-links a:hover { color: var(--white); }
 
    .footer-bottom {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-top: 24px;
      border-top: 1px solid rgba(255,255,255,0.05);
      flex-wrap: wrap;
      gap: 12px;
    }
 
    .footer-bottom p {
      font-size: 11px;
      color: rgba(136,136,136,0.5);
      letter-spacing: 1px;
    }
 
    .footer-bottom span { color: var(--gold-dim); }
 
    /* ── MOBILE ── */
    @media (max-width: 768px) {
      nav { padding: 16px 20px; }
      .nav-links { display: none; }
 
      #hero { padding: 100px 20px 60px; }
      .hero-scroll { display: none; }
 
      section { padding: 72px 20px; }
 
      #about {
        grid-template-columns: 1fr;
        gap: 40px;
      }
 
      .about-visual { aspect-ratio: 16/9; }
 
      .footer-top { flex-direction: column; }
      .footer-bottom { flex-direction: column; text-align: center; }
 
      #order { padding: 80px 20px; }
    }
 
    /* ── FADE IN ANIMATION ── */
    .fade-in {
      opacity: 0;
      transform: translateY(24px);
      transition: opacity 0.7s ease, transform 0.7s ease;
    }
 
    .fade-in.visible {
      opacity: 1;
      transform: translateY(0);
    }
  </style>
</head>
<body>
 
  <!-- NAV -->
  <nav>
    <a href="#hero" class="nav-logo">HOODIE FIT</a>
    <ul class="nav-links">
      <li><a href="#products">Shop</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#order">Order</a></li>
      <li><a href="https://instagram.com/hoodie_.fit" target="_blank">Instagram</a></li>
      <li><a href="https://wa.me/919999999999?text=Hey%20Hoodie%20Fit%2C%20I%20want%20to%20place%20an%20order!" target="_blank" class="nav-cta">Order Now</a></li>
    </ul>
  </nav>
 
  <!-- HERO -->
  <section id="hero">
    <div class="hero-bg-text">HOODIE FIT</div>
    <p class="hero-tag">Zedro · Gen Z Streetwear · Kerala</p>
    <h1 class="hero-title">
      WEAR
      <span>THE STREET</span>
    </h1>
    <p class="hero-sub">Bold graphics. Raw energy. Streetwear built for those who don't follow trends — they start them.</p>
    <div class="hero-actions">
      <a href="#products" class="btn-primary">Shop Now</a>
      <a href="https://instagram.com/hoodie_.fit" target="_blank" class="btn-outline">@hoodie_.fit</a>
    </div>
    <div class="hero-scroll">
      <div class="scroll-line"></div>
      <span>Scroll</span>
    </div>
  </section>
 
  <!-- MARQUEE -->
  <div class="marquee-wrap">
    <div class="marquee-inner">
      <span>HOODIE FIT</span><span>·</span>
      <span>STREETWEAR</span><span>·</span>
      <span>GRAPHIC TEES</span><span>·</span>
      <span>HOODIES</span><span>·</span>
      <span>GEN Z</span><span>·</span>
      <span>BOLD BY DESIGN</span><span>·</span>
      <span>HOODIE FIT</span><span>·</span>
      <span>STREETWEAR</span><span>·</span>
      <span>GRAPHIC TEES</span><span>·</span>
      <span>HOODIES</span><span>·</span>
      <span>GEN Z</span><span>·</span>
      <span>BOLD BY DESIGN</span><span>·</span>
    </div>
  </div>
 
  <!-- PRODUCTS -->
  <section id="products">
    <p class="section-tag fade-in">The Collection</p>
    <h2 class="section-title fade-in">DROP 01</h2>
    <div class="products-grid">
 
      <div class="product-card fade-in">
        <div class="product-badge">New</div>
        <div class="product-img">
          <div class="product-img-placeholder">VENOM<br>SIGNATURE</div>
        </div>
        <div class="product-overlay">
          <a href="https://wa.me/919999999999?text=I%20want%20to%20order%20Venom%20Signature!" target="_blank">Order Now</a>
        </div>
        <div class="product-info">
          <p class="product-type">Graphic Tee</p>
          <p class="product-name">Venom Signature</p>
          <p class="product-price">₹449</p>
        </div>
      </div>
 
      <div class="product-card fade-in">
        <div class="product-img">
          <div class="product-img-placeholder">KRATOS<br>LEGACY</div>
        </div>
        <div class="product-overlay">
          <a href="https://wa.me/919999999999?text=I%20want%20to%20order%20Kratos%20Legacy!" target="_blank">Order Now</a>
        </div>
        <div class="product-info">
          <p class="product-type">Hoodie</p>
          <p class="product-name">Kratos Legacy</p>
          <p class="product-price">₹999</p>
        </div>
      </div>
 
      <div class="product-card fade-in">
        <div class="product-badge">Trending</div>
        <div class="product-img">
          <div class="product-img-placeholder">MILES<br>MORALES</div>
        </div>
        <div class="product-overlay">
          <a href="https://wa.me/919999999999?text=I%20want%20to%20order%20Miles%20Morales!" target="_blank">Order Now</a>
        </div>
        <div class="product-info">
          <p class="product-type">Graphic Tee</p>
          <p class="product-name">Miles Morales</p>
          <p class="product-price">₹449</p>
        </div>
      </div>
 
      <div class="product-card fade-in">
        <div class="product-img">
          <div class="product-img-placeholder">PORSCHE<br>911</div>
        </div>
        <div class="product-overlay">
          <a href="https://wa.me/919999999999?text=I%20want%20to%20order%20Porsche%20911!" target="_blank">Order Now</a>
        </div>
        <div class="product-info">
          <p class="product-type">Graphic Tee</p>
          <p class="product-name">Porsche 911</p>
          <p class="product-price">₹449</p>
        </div>
      </div>
 
      <div class="product-card fade-in">
        <div class="product-img">
          <div class="product-img-placeholder">DARKSIDE<br>SILENCE</div>
        </div>
        <div class="product-overlay">
          <a href="https://wa.me/919999999999?text=I%20want%20to%20order%20Darkside%20Silence!" target="_blank">Order Now</a>
        </div>
        <div class="product-info">
          <p class="product-type">Hoodie</p>
          <p class="product-name">Darkside Silence</p>
          <p class="product-price">₹999</p>
        </div>
      </div>
 
      <div class="product-card fade-in">
        <div class="product-img">
          <div class="product-img-placeholder">LION<br>PRIDE</div>
        </div>
        <div class="product-overlay">
          <a href="https://wa.me/919999999999?text=I%20want%20to%20order%20Lion%20Pride!" target="_blank">Order Now</a>
        </div>
        <div class="product-info">
          <p class="product-type">Graphic Tee</p>
          <p class="product-name">Lion Pride</p>
          <p class="product-price">₹449</p>
        </div>
      </div>
 
      <div class="product-card fade-in">
        <div class="product-img">
          <div class="product-img-placeholder">AKUMA<br>SPIRIT</div>
        </div>
        <div class="product-overlay">
          <a href="https://wa.me/919999999999?text=I%20want%20to%20order%20Akuma%20Spirit!" target="_blank">Order Now</a>
        </div>
        <div class="product-info">
          <p class="product-type">Graphic Tee</p>
          <p class="product-name">Akuma Spirit</p>
          <p class="product-price">₹449</p>
        </div>
      </div>
 
      <div class="product-card fade-in">
        <div class="product-badge">Limited</div>
        <div class="product-img">
          <div class="product-img-placeholder">IRON<br>WILL</div>
        </div>
        <div class="product-overlay">
          <a href="https://wa.me/919999999999?text=I%20want%20to%20order%20Iron%20Will!" target="_blank">Order Now</a>
        </div>
        <div class="product-info">
          <p class="product-type">Hoodie</p>
          <p class="product-name">Iron Will</p>
          <p class="product-price">₹999</p>
        </div>
      </div>
 
    </div>
  </section>
 
  <!-- ABOUT -->
  <section id="about">
    <div class="about-visual fade-in">
      <div class="about-visual-text">HF</div>
    </div>
    <div class="about-content">
      <p class="section-tag fade-in">About the Brand</p>
      <h2 class="section-title fade-in">BUILT<br>DIFFERENT</h2>
      <p class="about-desc fade-in">
        Hoodie Fit is a Gen Z streetwear brand under Zedro — born in Kerala, made for the bold. We don't chase hype, we build it. Every piece we drop is a statement, not just a shirt.
      </p>
      <p class="about-desc fade-in">
        Graphic tees and hoodies in the ₹449–₹999 range. No nonsense pricing. Maximum impact. Find us online and offline — DM to order, or walk up and cop.
      </p>
      <div class="about-stats fade-in">
        <div>
          <div class="stat-num">8+</div>
          <div class="stat-label">Designs</div>
        </div>
        <div>
          <div class="stat-num">₹449</div>
          <div class="stat-label">Starts At</div>
        </div>
        <div>
          <div class="stat-num">100%</div>
          <div class="stat-label">Street Ready</div>
        </div>
      </div>
    </div>
  </section>
 
  <!-- ORDER CTA -->
  <section id="order">
    <p class="section-tag fade-in">Ready to Cop?</p>
    <h2 class="section-title fade-in">ORDER<br>NOW</h2>
    <p class="order-sub fade-in">DM us on Instagram or hit us on WhatsApp to place your order.<br>Fast delivery · COD available · 100% legit streetwear.</p>
    <div class="order-buttons fade-in">
      <a href="https://wa.me/919999999999?text=Hey%20Hoodie%20Fit%2C%20I%20want%20to%20place%20an%20order!" target="_blank" class="btn-whatsapp">
        <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
        WhatsApp Order
      </a>
      <a href="https://instagram.com/hoodie_.fit" target="_blank" class="btn-instagram">
        <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>
        Instagram
      </a>
    </div>
  </section>
 
  <!-- FOOTER -->
  <footer>
    <div class="footer-top">
      <div class="footer-brand">
        <a href="#hero" class="nav-logo">HOODIE FIT</a>
        <p>A Zedro Brand · Kerala, India</p>
      </div>
      <div class="footer-links">
        <h4>Shop</h4>
        <ul>
          <li><a href="#products">Graphic Tees</a></li>
          <li><a href="#products">Hoodies</a></li>
          <li><a href="#order">Place Order</a></li>
        </ul>
      </div>
      <div class="footer-links">
        <h4>Connect</h4>
        <ul>
          <li><a href="https://instagram.com/hoodie_.fit" target="_blank">@hoodie_.fit</a></li>
          <li><a href="https://wa.me/919999999999" target="_blank">WhatsApp</a></li>
        </ul>
      </div>
      <div class="footer-links">
        <h4>Info</h4>
        <ul>
          <li><a href="#about">About</a></li>
          <li><a href="#order">Delivery Info</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <p>© 2026 Hoodie Fit. Part of <span>Zedro</span>.</p>
      <p>Made with 🖤 in Kerala</p>
    </div>
  </footer>
 
  <script>
    // Fade in on scroll
    const obs = new IntersectionObserver((entries) => {
      entries.forEach(e => {
        if (e.isIntersecting) {
          e.target.classList.add('visible');
          obs.unobserve(e.target);
        }
      });
    }, { threshold: 0.1 });
 
    document.querySelectorAll('.fade-in').forEach(el => obs.observe(el));
 
    // Duplicate marquee for seamless loop
    const mi = document.querySelector('.marquee-inner');
    mi.innerHTML += mi.innerHTML;
  </script>
</body>
</html>
 
