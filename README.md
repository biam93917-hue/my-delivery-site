
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>SwiftDrop — Delivery, Reimagined</title>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@300;400;500;700&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --black: #0a0a0a;
      --white: #f5f2eb;
      --orange: #ff5c1a;
      --orange-light: #ff7a3f;
      --gray: #1c1c1c;
      --muted: #888;
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--black);
      color: var(--white);
      font-family: 'DM Sans', sans-serif;
      overflow-x: hidden;
    }

    /* ── NAV ── */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 22px 48px;
      background: rgba(10,10,10,0.85);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(255,92,26,0.15);
    }
    .logo {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 2rem; letter-spacing: 2px;
      color: var(--orange);
    }
    .logo span { color: var(--white); }
    .nav-links { display: flex; gap: 36px; list-style: none; }
    .nav-links a {
      text-decoration: none; color: var(--muted);
      font-size: .9rem; font-weight: 500; letter-spacing: .5px;
      transition: color .2s;
    }
    .nav-links a:hover { color: var(--white); }
    .nav-cta {
      background: var(--orange); color: var(--black);
      border: none; padding: 10px 24px; border-radius: 40px;
      font-family: 'DM Sans', sans-serif; font-weight: 700; font-size: .9rem;
      cursor: pointer; transition: transform .2s, background .2s;
    }
    .nav-cta:hover { background: var(--orange-light); transform: scale(1.04); }

    /* ── HERO ── */
    .hero {
      min-height: 100vh;
      display: grid; grid-template-columns: 1fr 1fr;
      align-items: center;
      padding: 120px 48px 80px;
      gap: 48px;
      position: relative; overflow: hidden;
    }
    .hero::before {
      content: '';
      position: absolute; top: -200px; right: -200px;
      width: 700px; height: 700px; border-radius: 50%;
      background: radial-gradient(circle, rgba(255,92,26,.18) 0%, transparent 70%);
      pointer-events: none;
    }
    .hero-badge {
      display: inline-flex; align-items: center; gap: 8px;
      background: rgba(255,92,26,.12); border: 1px solid rgba(255,92,26,.3);
      color: var(--orange); font-size: .8rem; font-weight: 600; letter-spacing: 1px;
      padding: 6px 16px; border-radius: 40px; margin-bottom: 28px;
      text-transform: uppercase;
      animation: fadeUp .6s ease both;
    }
    .hero-badge::before { content: '⚡'; font-size: 1em; }
    .hero h1 {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(4rem, 7vw, 7rem);
      line-height: .95; letter-spacing: 1px;
      animation: fadeUp .7s .1s ease both;
    }
    .hero h1 .accent { color: var(--orange); }
    .hero-sub {
      margin-top: 24px; max-width: 440px;
      color: #aaa; font-size: 1.05rem; line-height: 1.7;
      animation: fadeUp .7s .2s ease both;
    }
    .hero-actions {
      margin-top: 40px; display: flex; gap: 16px; align-items: center;
      animation: fadeUp .7s .3s ease both;
    }
    .btn-primary {
      background: var(--orange); color: var(--black);
      border: none; padding: 15px 36px; border-radius: 50px;
      font-family: 'DM Sans', sans-serif; font-weight: 700; font-size: 1rem;
      cursor: pointer; transition: transform .2s, box-shadow .2s;
    }
    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 36px rgba(255,92,26,.4);
    }
    .btn-ghost {
      background: none; color: var(--white);
      border: 1.5px solid rgba(255,255,255,.25); padding: 14px 32px;
      border-radius: 50px; font-family: 'DM Sans', sans-serif;
      font-weight: 500; font-size: 1rem; cursor: pointer;
      transition: border-color .2s, color .2s;
    }
    .btn-ghost:hover { border-color: var(--orange); color: var(--orange); }

    .hero-stats {
      display: flex; gap: 40px; margin-top: 56px;
      animation: fadeUp .7s .4s ease both;
    }
    .stat-num {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 2.6rem; color: var(--orange); line-height: 1;
    }
    .stat-label { font-size: .8rem; color: var(--muted); margin-top: 4px; letter-spacing: .5px; }

    .hero-visual {
      position: relative; display: flex; justify-content: center;
      animation: fadeIn .9s .2s ease both;
    }
    .delivery-card {
      background: var(--gray); border: 1px solid rgba(255,255,255,.07);
      border-radius: 24px; padding: 32px; width: 340px;
      box-shadow: 0 40px 80px rgba(0,0,0,.5);
      animation: float 4s ease-in-out infinite;
    }
    .card-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
    .card-title { font-weight: 600; font-size: 1rem; }
    .status-badge {
      background: rgba(255,92,26,.15); color: var(--orange);
      border: 1px solid rgba(255,92,26,.3);
      padding: 4px 12px; border-radius: 20px; font-size: .75rem; font-weight: 600;
    }
    .progress-track { background: rgba(255,255,255,.07); border-radius: 10px; height: 6px; margin-bottom: 10px; }
    .progress-fill { background: var(--orange); height: 100%; border-radius: 10px; width: 65%; box-shadow: 0 0 12px rgba(255,92,26,.5); }
    .progress-label { font-size: .78rem; color: var(--muted); text-align: right; margin-bottom: 24px; }
    .steps { display: flex; flex-direction: column; gap: 14px; }
    .step { display: flex; align-items: center; gap: 14px; }
    .step-dot { width: 28px; height: 28px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: .8rem; flex-shrink: 0; }
    .step-dot.done { background: var(--orange); color: var(--black); font-weight: 700; }
    .step-dot.active { background: rgba(255,92,26,.2); border: 2px solid var(--orange); color: var(--orange); }
    .step-dot.pending { background: rgba(255,255,255,.06); color: var(--muted); }
    .step-text { font-size: .88rem; }
    .step-text.done { color: var(--white); }
    .step-text.active { color: var(--white); font-weight: 600; }
    .step-text.pending { color: var(--muted); }

    .floating-chip {
      position: absolute;
      background: var(--gray); border: 1px solid rgba(255,255,255,.1);
      border-radius: 16px; padding: 12px 18px;
      font-size: .82rem; display: flex; align-items: center; gap: 10px;
      box-shadow: 0 8px 24px rgba(0,0,0,.4);
    }
    .chip-1 { top: -20px; left: -40px; animation: float 4s 1s ease-in-out infinite; }
    .chip-2 { bottom: 20px; right: -30px; animation: float 4s 2s ease-in-out infinite; }
    .chip-icon { font-size: 1.3rem; }

    /* ── HOW IT WORKS ── */
    .section { padding: 100px 48px; }
    .section-label { font-size: .8rem; letter-spacing: 3px; text-transform: uppercase; color: var(--orange); font-weight: 600; margin-bottom: 16px; }
    .section-title { font-family: 'Bebas Neue', sans-serif; font-size: clamp(2.5rem, 5vw, 4.5rem); line-height: 1; letter-spacing: 1px; }

    .how-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 2px; margin-top: 64px; border: 1px solid rgba(255,255,255,.06); border-radius: 20px; overflow: hidden; }
    .how-card { background: var(--gray); padding: 44px 36px; position: relative; overflow: hidden; transition: background .3s; }
    .how-card:hover { background: #222; }
    .how-card::after { content: attr(data-num); position: absolute; bottom: -20px; right: -10px; font-family: 'Bebas Neue', sans-serif; font-size: 8rem; color: rgba(255,255,255,.03); line-height: 1; pointer-events: none; }
    .how-icon { width: 52px; height: 52px; background: rgba(255,92,26,.12); border: 1px solid rgba(255,92,26,.25); border-radius: 14px; display: flex; align-items: center; justify-content: center; font-size: 1.5rem; margin-bottom: 24px; }
    .how-card h3 { font-size: 1.15rem; font-weight: 700; margin-bottom: 12px; }
    .how-card p { font-size: .9rem; color: var(--muted); line-height: 1.7; }

    /* ── SERVICES ── */
    .services { padding: 100px 48px; background: var(--gray); }
    .services-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 20px; margin-top: 60px; }
    .service-card { background: var(--black); border: 1px solid rgba(255,255,255,.06); border-radius: 20px; padding: 36px; display: flex; gap: 24px; transition: border-color .3s, transform .3s; }
    .service-card:hover { border-color: rgba(255,92,26,.4); transform: translateY(-3px); }
    .service-card.featured { grid-column: span 2; flex-direction: row; align-items: center; background: linear-gradient(120deg, rgba(255,92,26,.1), rgba(255,92,26,.03)); border-color: rgba(255,92,26,.25); }
    .service-icon { font-size: 2.5rem; flex-shrink: 0; }
    .service-card h3 { font-size: 1.1rem; font-weight: 700; margin-bottom: 8px; }
    .service-card p { font-size: .88rem; color: var(--muted); line-height: 1.65; }
    .service-tag { display: inline-block; background: rgba(255,92,26,.15); color: var(--orange); font-size: .72rem; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; padding: 4px 10px; border-radius: 6px; margin-top: 14px; }

    /* ── ORDER FORM ── */
    .order-section { padding: 100px 48px; }
    .order-wrap { display: grid; grid-template-columns: 1fr 1fr; gap: 64px; align-items: start; }
    .order-form { background: var(--gray); border: 1px solid rgba(255,255,255,.07); border-radius: 24px; padding: 44px; }
    .form-title { font-family: 'Bebas Neue', sans-serif; font-size: 2.2rem; letter-spacing: 1px; margin-bottom: 32px; }
    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
    .field { margin-bottom: 20px; }
    .field label { display: block; font-size: .82rem; font-weight: 600; color: var(--muted); margin-bottom: 8px; letter-spacing: .5px; }
    .field input, .field select { width: 100%; background: rgba(255,255,255,.05); border: 1.5px solid rgba(255,255,255,.1); border-radius: 12px; color: var(--white); font-family: 'DM Sans', sans-serif; font-size: .95rem; padding: 13px 16px; outline: none; transition: border-color .2s; }
    .field input::placeholder { color: rgba(255,255,255,.25); }
    .field input:focus, .field select:focus { border-color: var(--orange); }
    .field select option { background: #222; }
    .submit-btn { width: 100%; background: var(--orange); color: var(--black); border: none; padding: 16px; border-radius: 50px; font-family: 'DM Sans', sans-serif; font-weight: 700; font-size: 1rem; cursor: pointer; margin-top: 8px; transition: transform .2s, box-shadow .2s; }
    .submit-btn:hover { transform: translateY(-2px); box-shadow: 0 12px 36px rgba(255,92,26,.4); }

    .order-info { padding-top: 8px; }
    .order-info h2 { font-family: 'Bebas Neue', sans-serif; font-size: 3.2rem; letter-spacing: 1px; margin-bottom: 20px; }
    .order-info p { color: var(--muted); font-size: .95rem; line-height: 1.75; margin-bottom: 36px; }
    .promise-list { list-style: none; display: flex; flex-direction: column; gap: 16px; }
    .promise-list li { display: flex; align-items: center; gap: 14px; font-size: .92rem; }
    .promise-list li::before { content: '✓'; width: 26px; height: 26px; background: rgba(255,92,26,.15); border: 1px solid rgba(255,92,26,.3); color: var(--orange); border-radius: 50%; display: flex; align-items: center; justify-content: center; flex-shrink: 0; font-size: .8rem; font-weight: 700; }

    /* ── FOOTER ── */
    footer { background: var(--gray); border-top: 1px solid rgba(255,255,255,.07); padding: 60px 48px 32px; }
    .footer-top { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 48px; }
    .footer-brand p { color: var(--muted); font-size: .88rem; max-width: 260px; margin-top: 12px; line-height: 1.65; }
    .footer-links { display: flex; gap: 64px; }
    .footer-col h4 { font-size: .82rem; font-weight: 700; letter-spacing: 2px; text-transform: uppercase; color: var(--muted); margin-bottom: 20px; }
    .footer-col a { display: block; text-decoration: none; color: rgba(255,255,255,.6); font-size: .88rem; margin-bottom: 12px; transition: color .2s; }
    .footer-col a:hover { color: var(--orange); }
    .footer-bottom { border-top: 1px solid rgba(255,255,255,.06); padding-top: 24px; display: flex; justify-content: space-between; color: var(--muted); font-size: .82rem; }

    /* ── KEYFRAMES ── */
    @keyframes fadeUp { from { opacity:0; transform:translateY(24px); } to { opacity:1; transform:translateY(0); } }
    @keyframes fadeIn { from { opacity:0; } to { opacity:1; } }
    @keyframes float { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-10px); } }

    /* ── RESPONSIVE ── */
    @media (max-width: 900px) {
      nav { padding: 18px 24px; }
      .nav-links { display: none; }
      .hero { grid-template-columns: 1fr; padding: 100px 24px 60px; }
      .hero-visual { display: none; }
      .section, .services, .order-section { padding: 72px 24px; }
      .how-grid { grid-template-columns: 1fr; }
      .services-grid { grid-template-columns: 1fr; }
      .service-card.featured { grid-column: span 1; }
      .order-wrap { grid-template-columns: 1fr; }
      .footer-top { flex-direction: column; gap: 40px; }
      .footer-links { flex-direction: column; gap: 32px; }
      .form-row { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="logo">Swift<span>Drop</span></div>
  <ul class="nav-links">
    <li><a href="#how">How It Works</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#order">Order Now</a></li>
  </ul>
  <button class="nav-cta">Track Order</button>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-content">
    <div class="hero-badge">Now live in 50+ cities</div>
    <h1>DELIVER<br><span class="accent">ANYTHING.</span><br>ANYWHERE.</h1>
    <p class="hero-sub">From packages to groceries — SwiftDrop gets it there fast, safe, and on your schedule. Real-time tracking, every step.</p>
    <div class="hero-actions">
      <button class="btn-primary" onclick="document.getElementById('order').scrollIntoView({behavior:'smooth'})">Send a Package</button>
      <button class="btn-ghost">Track My Order →</button>
    </div>
    <div class="hero-stats">
      <div><div class="stat-num">2M+</div><div class="stat-label">Deliveries done</div></div>
      <div><div class="stat-num">98%</div><div class="stat-label">On-time rate</div></div>
      <div><div class="stat-num">45min</div><div class="stat-label">Avg. delivery</div></div>
    </div>
  </div>
  <div class="hero-visual">
    <div class="floating-chip chip-1">
      <span class="chip-icon">📍</span>
      <div><div style="font-weight:600;font-size:.85rem">Picked up</div><div style="color:var(--muted);font-size:.75rem">2 min ago</div></div>
    </div>
    <div class="delivery-card">
      <div class="card-header">
        <div class="card-title">Order #SW-4821</div>
        <div class="status-badge">In Transit</div>
      </div>
      <div class="progress-track"><div class="progress-fill"></div></div>
      <div class="progress-label">65% complete</div>
      <div class="steps">
        <div class="step"><div class="step-dot done">✓</div><div class="step-text done">Order confirmed</div></div>
        <div class="step"><div class="step-dot done">✓</div><div class="step-text done">Picked up from sender</div></div>
        <div class="step"><div class="step-dot active">→</div><div class="step-text active">Out for delivery</div></div>
        <div class="step"><div class="step-dot pending">○</div><div class="step-text pending">Delivered</div></div>
      </div>
    </div>
    <div class="floating-chip chip-2">
      <span class="chip-icon">⚡</span>
      <div><div style="font-weight:600;font-size:.85rem">ETA: 18 min</div><div style="color:var(--muted);font-size:.75rem">Driver nearby</div></div>
    </div>
  </div>
</section>

<!-- HOW IT WORKS -->
<section class="section" id="how">
  <div class="section-label">How It Works</div>
  <h2 class="section-title">THREE STEPS.<br>ZERO HASSLE.</h2>
  <div class="how-grid">
    <div class="how-card" data-num="01">
      <div class="how-icon">📦</div>
      <h3>Place Your Order</h3>
      <p>Enter pickup and drop-off addresses, select your package size, and choose a delivery speed that fits your needs.</p>
    </div>
    <div class="how-card" data-num="02">
      <div class="how-icon">🚴</div>
      <h3>We Pick It Up</h3>
      <p>A vetted SwiftDrop courier arrives at your location within minutes. No waiting, no hassle — just smooth pickup.</p>
    </div>
    <div class="how-card" data-num="03">
      <div class="how-icon">✅</div>
      <h3>Track & Receive</h3>
      <p>Follow your delivery live on the map. Get SMS updates and a photo confirmation the moment it's delivered.</p>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section class="services" id="services">
  <div class="section-label">Our Services</div>
  <h2 class="section-title">BUILT FOR<br>EVERY NEED.</h2>
  <div class="services-grid">
    <div class="service-card featured">
      <div class="service-icon">⚡</div>
      <div>
        <h3>Express Delivery</h3>
        <p>Guaranteed delivery in under 45 minutes within city limits. Priority routing and dedicated couriers.</p>
        <span class="service-tag">Most Popular</span>
      </div>
    </div>
    <div class="service-card"><div class="service-icon">🛒</div><div><h3>Grocery & Food</h3><p>Fresh groceries and takeout delivered straight to your door from 500+ local stores and restaurants.</p></div></div>
    <div class="service-card"><div class="service-icon">🏢</div><div><h3>Business Courier</h3><p>Scheduled runs, bulk deliveries, and dedicated routes for businesses. Invoicing included.</p></div></div>
    <div class="service-card"><div class="service-icon">📅</div><div><h3>Scheduled Delivery</h3><p>Book a delivery slot up to 7 days in advance. Ideal for gifts and regular runs.</p></div></div>
    <div class="service-card"><div class="service-icon">🔒</div><div><h3>Secure & Fragile</h3><p>Extra care handling for valuables and electronics. Insured up to $2,000 per delivery.</p></div></div>
  </div>
</section>

<!-- ORDER FORM -->
<section class="order-section" id="order">
  <div class="order-wrap">
    <div class="order-info">
      <div class="section-label">Get Started</div>
      <h2>SEND YOUR FIRST PACKAGE TODAY.</h2>
      <p>Fill in the details and we'll match you with the closest available courier. Transparent pricing, no hidden fees.</p>
      <ul class="promise-list">
        <li>Live GPS tracking from pickup to delivery</li>
        <li>SMS & push notifications at every step</li>
        <li>Photo confirmation on delivery</li>
        <li>24/7 customer support</li>
        <li>100% satisfaction guarantee</li>
      </ul>
    </div>
    <div class="order-form">
      <div class="form-title">NEW DELIVERY</div>
      <div class="form-row">
        <div class="field"><label>Your Name</label><input type="text" placeholder="Jane Smith"/></div>
        <div class="field"><label>Phone Number</label><input type="tel" placeholder="+1 555 000 0000"/></div>
      </div>
      <div class="field"><label>Pickup Address</label><input type="text" placeholder="123 Main St, New York, NY"/></div>
      <div class="field"><label>Drop-off Address</label><input type="text" placeholder="456 Oak Ave, Brooklyn, NY"/></div>
      <div class="form-row">
        <div class="field"><label>Package Size</label><select><option>Small (fits in a bag)</option><option>Medium (shoebox size)</option><option>Large (moving box)</option></select></div>
        <div class="field"><label>Delivery Speed</label><select><option>Express — under 45 min</option><option>Standard — 2–4 hours</option><option>Scheduled — pick a time</option></select></div>
      </div>
      <button class="submit-btn" onclick="alert('Order placed! 🚴 Your courier is on the way.')">Place Order — Get Instant Quote</button>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-top">
    <div class="footer-brand">
      <div class="logo" style="font-size:1.8rem">Swift<span>Drop</span></div>
      <p>Fast, reliable delivery for individuals and businesses. Always moving, always there.</p>
    </div>
    <div class="footer-links">
      <div class="footer-col">
        <h4>Company</h4>
        <a href="#">About Us</a><a href="#">Careers</a><a href="#">Press</a><a href="#">Blog</a>
      </div>
      <div class="footer-col">
        <h4>Services</h4>
        <a href="#">Express</a><a href="#">Business</a><a href="#">Scheduled</a><a href="#">Secure</a>
      </div>
      <div class="footer-col">
        <h4>Support</h4>
        <a href="#">Track Order</a><a href="#">Help Center</a><a href="#">Contact Us</a><a href="#">Privacy Policy</a>
      </div>
    </div>
  </div>
  <div class="footer-bottom">
    <span>© 2026 SwiftDrop Inc. All rights reserved.</span>
    <span>Made with ⚡ for fast cities</span>
  </div>
</footer>

</body>
</html>
