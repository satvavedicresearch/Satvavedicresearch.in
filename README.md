# Satvavedicresearch.in

Static website for Satva Vedic Research Vedic astrology consultations.

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Satva Vedic Research — Vedic Astrology Consultations</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@500;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #0f0e13;
      --surface: #181620;
      --surface-alt: #211e2b;
      --border: rgba(212, 175, 55, 0.22);
      --gold: #d4af37;
      --gold-soft: #e6cc7a;
      --text: #f5f2eb;
      --muted: #b8b1a3;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }

    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
    }

    h1, h2, h3, .brand {
      font-family: 'Cormorant Garamond', serif;
      letter-spacing: 0.02em;
    }

    a { color: inherit; text-decoration: none; }

    .container {
      width: 100%;
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 20px;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(15, 14, 19, 0.92);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .nav-wrap {
      display: flex;
      justify-content: space-between;
      align-items: center;
      height: 68px;
    }

    .brand {
      font-size: 1.55rem;
      font-weight: 700;
      color: var(--gold-soft);
    }

    nav {
      display: flex;
      align-items: center;
      gap: 24px;
      font-size: 0.9rem;
      color: var(--muted);
    }

    nav a:hover { color: var(--gold-soft); }

    @media (max-width: 640px) {
      nav a.hide-mobile { display: none; }
    }

    .btn {
      display: inline-block;
      padding: 12px 26px;
      border-radius: 6px;
      font-size: 0.92rem;
      font-weight: 500;
      cursor: pointer;
      transition: all 0.2s ease;
      border: 1px solid transparent;
    }

    .btn-gold { background: var(--gold); color: #121016; }
    .btn-gold:hover { background: var(--gold-soft); transform: translateY(-1px); }
    .btn-outline { border-color: var(--border); color: var(--text); background: transparent; }
    .btn-outline:hover { border-color: var(--gold); color: var(--gold-soft); }

    .hero {
      padding: 84px 0 64px;
      text-align: center;
      background: radial-gradient(circle at top, rgba(212, 175, 55, 0.1), transparent 60%);
    }

    .eyebrow {
      display: inline-block;
      font-size: 0.78rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--gold);
      border: 1px solid var(--border);
      padding: 6px 14px;
      border-radius: 999px;
      margin-bottom: 20px;
    }

    .hero h1 {
      font-size: clamp(2.4rem, 5.5vw, 3.9rem);
      line-height: 1.1;
      max-width: 780px;
      margin: 0 auto 18px;
      font-weight: 600;
    }

    .hero p {
      color: var(--muted);
      max-width: 640px;
      margin: 0 auto 30px;
      font-size: 1.02rem;
    }

    .stats {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 28px;
      margin: 0 auto 32px;
      font-size: 0.9rem;
      color: var(--gold-soft);
    }

    .stats span {
      padding: 6px 14px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 8px;
    }

    .hero-actions {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 14px;
    }

    section { padding: 68px 0; }

    .section-head {
      text-align: center;
      max-width: 680px;
      margin: 0 auto 42px;
    }

    .section-head h2 {
      font-size: clamp(1.9rem, 3.6vw, 2.7rem);
      margin-bottom: 10px;
      color: var(--gold-soft);
    }

    .section-head p { color: var(--muted); font-size: 0.96rem; }

    .category-label {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.55rem;
      color: var(--gold-soft);
      margin: 38px 0 18px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--border);
    }

    .currency-toggle {
      display: inline-flex;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 4px;
      margin-top: 22px;
    }

    .currency-toggle button {
      border: none;
      background: transparent;
      color: var(--muted);
      padding: 8px 18px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 500;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .currency-toggle button.active { background: var(--gold); color: #121016; }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 22px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 26px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: border-color 0.2s ease, transform 0.2s ease;
    }

    .card:hover { border-color: var(--gold); transform: translateY(-2px); }

    .card .tag {
      font-size: 0.72rem;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--gold);
      margin-bottom: 8px;
      display: block;
    }

    .card h3 { font-size: 1.5rem; margin-bottom: 10px; }
    .card p { color: var(--muted); font-size: 0.91rem; margin-bottom: 18px; }

    .card .features {
      list-style: none;
      margin-bottom: 20px;
      font-size: 0.86rem;
      color: #d6d0c4;
    }

    .card .features li { padding: 4px 0; }
    .card .features li::before { content: "✦ "; color: var(--gold); }

    .delivery-meta {
      font-size: 0.8rem;
      color: var(--gold-soft);
      background: rgba(212, 175, 55, 0.08);
      border: 1px solid rgba(212, 175, 55, 0.18);
      padding: 8px 12px;
      border-radius: 6px;
      margin-bottom: 18px;
    }

    .card-footer {
      border-top: 1px solid rgba(255, 255, 255, 0.08);
      padding-top: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    .price { font-size: 1.35rem; font-weight: 600; color: var(--gold-soft); }

    .quote-card {
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 24px;
    }

    .quote-card p { font-size: 0.93rem; color: #e6e0d4; font-style: italic; margin-bottom: 14px; }
    .quote-meta { font-size: 0.82rem; color: var(--gold-soft); font-weight: 500; }
    .quote-meta span { display: block; color: var(--muted); font-weight: 400; font-size: 0.78rem; }

    .booking-box {
      max-width: 740px;
      margin: 0 auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 34px;
    }

    .form-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 18px;
    }

    @media (max-width: 640px) {
      .form-grid { grid-template-columns: 1fr; }
      .booking-box { padding: 24px; }
    }

    .field { display: flex; flex-direction: column; gap: 6px; }
    .field.full { grid-column: 1 / -1; }
    label { font-size: 0.82rem; color: var(--muted); letter-spacing: 0.03em; }

    input, select, textarea {
      width: 100%;
      padding: 12px 14px;
      border-radius: 8px;
      border: 1px solid rgba(255, 255, 255, 0.14);
      background: var(--bg);
      color: var(--text);
      font-family: inherit;
      font-size: 0.93rem;
    }

    input:focus, select:focus, textarea:focus { outline: none; border-color: var(--gold); }
    textarea { min-height: 105px; resize: vertical; }

    .submit-btn {
      width: 100%;
      margin-top: 22px;
      padding: 14px;
      font-size: 0.98rem;
      font-weight: 600;
      border-radius: 8px;
      border: none;
      background: var(--gold);
      color: #121016;
      cursor: pointer;
      transition: background 0.2s ease;
    }

    .submit-btn:hover { background: var(--gold-soft); }
    .form-note { font-size: 0.82rem; color: var(--muted); margin-top: 14px; text-align: center; }

    footer {
      border-top: 1px solid var(--border);
      padding: 36px 0;
      text-align: center;
      color: var(--muted);
      font-size: 0.85rem;
    }

    .socials {
      display: flex;
      justify-content: center;
      gap: 20px;
      margin-bottom: 14px;
      flex-wrap: wrap;
    }

    .socials a { color: var(--gold-soft); }
    .socials a:hover { text-decoration: underline; }
  </style>
</head>
<body>

  <header>
    <div class="container nav-wrap">
      <a href="#" class="brand">Satva Vedic Research</a>
      <nav>
        <a href="#offerings" class="hide-mobile">Offerings</a>
        <a href="#testimonials" class="hide-mobile">Reviews</a>
        <a href="#booking" class="btn btn-gold" style="padding: 8px 18px; font-size: 0.85rem;">Book Reading</a>
      </nav>
    </div>
  </header>

  <section class="hero">
    <div class="container">
      <span class="eyebrow">Panchang • Lagna • Navamsha (D9) • Dashamsha (D10)</span>
      <h1>Clear, Rooted Vedic Astrology for Life’s Turning Points</h1>
      <p>
        Personalized chart analysis by Rohit Jain, delivered digitally worldwide. Grounded in classical Jyotish, divisional charts, and practical clarity.
      </p>
      <div class="stats">
        <span>3+ Years Experience</span>
        <span>3,000+ Charts Analyzed</span>
        <span>India &amp; Worldwide</span>
      </div>
      <div class="hero-actions">
        <a href="#booking" class="btn btn-gold">Book a Consultation</a>
        <a href="#offerings" class="btn btn-outline">View Offerings</a>
      </div>
    </div>
  </section>

  <section id="offerings">
    <div class="container">
      <div class="section-head">
        <h2>Consultation Offerings</h2>
        <p>Select your currency below. After submitting your birth details, your slot is confirmed directly on WhatsApp.</p>
        <div class="currency-toggle" role="group" aria-label="Currency selector">
          <button type="button" id="btn-inr" class="active" onclick="setCurrency('INR')">🇮🇳 India (INR)</button>
          <button type="button" id="btn-usd" onclick="setCurrency('USD')">🌐 International (USD)</button>
        </div>
      </div>

      <!-- Written Q&A Readings -->
      <h3 class="category-label">Individual Written Readings</h3>
      <div class="grid">
        <div class="card">
          <div>
            <span class="tag">Written Report</span>
            <h3>1-Question Reading</h3>
            <p>Focused analysis and practical timing for a single pressing question on career, marriage, finances, or life direction.</p>
            <ul class="features">
              <li>Panchang, Lagna &amp; divisional chart analysis</li>
              <li>Active dasha &amp; transit timing</li>
              <li>Delivered digitally as PDF</li>
            </ul>
            <div class="delivery-meta" data-inr="Standard: 3 days • Urgent (24 hrs): +₹500" data-usd="Standard: 3 days • Urgent (24 hrs): +$10">
              Standard: 3 days • Urgent (24 hrs): +₹500
            </div>
          </div>
          <div class="card-footer">
            <span class="price" data-inr="₹1,000" data-usd="$20">₹1,000</span>
            <button class="btn btn-outline" style="padding: 8px 16px;" onclick="selectService('1-Question Written Reading')">Select</button>
          </div>
        </div>

        <div class="card">
          <div>
            <span class="tag">Written Report</span>
            <h3>2-Question Reading</h3>
            <p>Detailed guidance covering two related or separate areas of your chart with clear timing windows.</p>
            <ul class="features">
              <li>Panchang, Lagna &amp; divisional chart analysis</li>
              <li>Active dasha &amp; transit timing</li>
              <li>Delivered digitally as PDF</li>
            </ul>
            <div class="delivery-meta" data-inr="Standard: 3 days • Urgent (24 hrs): +₹500" data-usd="Standard: 3 days • Urgent (24 hrs): +$10">
              Standard: 3 days • Urgent (24 hrs): +₹500
            </div>
          </div>
          <div class="card-footer">
            <span class="price" data-inr="₹1,500" data-usd="$30">₹1,500</span>
            <button class="btn btn-outline" style="padding: 8px 16px;" onclick="selectService('2-Question Written Reading')">Select</button>
          </div>
        </div>

        <div class="card">
          <div>
            <span class="tag">Written Report</span>
            <h3>3-Question Reading</h3>
            <p>Comprehensive written report addressing up to three specific life questions in depth.</p>
            <ul class="features">
              <li>Panchang, Lagna &amp; divisional chart analysis</li>
              <li>Active dasha &amp; transit timing</li>
              <li>Delivered digitally as PDF</li>
            </ul>
            <div class="delivery-meta" data-inr="Standard: 3 days • Urgent (24 hrs): +₹500" data-usd="Standard: 3 days • Urgent (24 hrs): +$10">
              Standard: 3 days • Urgent (24 hrs): +₹500
            </div>
          </div>
          <div class="card-footer">
            <span class="price" data-inr="₹2,000" data-usd="$40">₹2,000</span>
            <button class="btn btn-outline" style="padding: 8px 16px;" onclick="selectService('3-Question Written Reading')">Select</button>
          </div>
        </div>
      </div>

      <!-- Relationship & Live Sessions -->
      <h3 class="category-label">Relationship &amp; Live Consultations</h3>
      <div class="grid">
        <div class="card">
          <div>
            <span class="tag">Compatibility</span>
            <h3>Quick Relationship Synastry</h3>
            <p>Essential compatibility check comparing both birth charts for emotional alignment and relationship dynamics.</p>
            <ul class="features">
              <li>Both Lagna (D1) &amp; Navamsha (D9) charts</li>
              <li>Core strengths &amp; friction points</li>
              <li>Delivered digitally as PDF</li>
            </ul>
            <div class="delivery-meta" data-inr="Standard: 5 days • Urgent (3 days): +₹1,000" data-usd="Standard: 5 days • Urgent (3 days): +$15">
              Standard: 5 days • Urgent (3 days): +₹1,000
            </div>
          </div>
          <div class="card-footer">
            <span class="price" data-inr="₹2,500" data-usd="$45">₹2,500</span>
            <button class="btn btn-outline" style="padding: 8px 16px;" onclick="selectService('Quick Relationship Synastry')">Select</button>
          </div>
        </div>

        <div class="card">
          <div>
            <span class="tag">Comprehensive Compatibility</span>
            <h3>In-Depth Relationship Check</h3>
            <p>Full marriage and partnership analysis covering chart synergy, partner Panchang matching, and timing.</p>
            <ul class="features">
              <li>Partner Panchang matching &amp; D1/D9 analysis</li>
              <li>Marriage Muhurat &amp; dasha alignment</li>
              <li>Detailed written PDF report</li>
            </ul>
            <div class="delivery-meta" data-inr="Standard: 5 days • Urgent (3 days): +₹1,000" data-usd="Standard: 5 days • Urgent (3 days): +$15">
              Standard: 5 days • Urgent (3 days): +₹1,000
            </div>
          </div>
          <div class="card-footer">
            <span class="price" data-inr="₹5,000" data-usd="$85">₹5,000</span>
            <button class="btn btn-outline" style="padding: 8px 16px;" onclick="selectService('In-Depth Relationship Check')">Select</button>
          </div>
        </div>

        <div class="card">
          <div>
            <span class="tag">Live 1-on-1</span>
            <h3>Voice-Call Consultation</h3>
            <p>Direct conversational session walking through your chart, current dashas, transits, and upcoming turning points.</p>
            <ul class="features">
              <li>Dedicated live voice call</li>
              <li>Career (D10), relationships &amp; timing</li>
              <li>Live Q&amp;A included</li>
            </ul>
            <div class="delivery-meta" data-inr="Standard: 5–7 days • Urgent (3 days): +₹1,000" data-usd="Standard: 5–7 days • Urgent (3 days): +$15">
              Standard: 5–7 days • Urgent (3 days): +₹1,000
            </div>
          </div>
          <div class="card-footer">
            <span class="price" data-inr="₹3,000" data-usd="$55">₹3,000</span>
            <button class="btn btn-outline" style="padding: 8px 16px;" onclick="selectService('Voice-Call Consultation')">Select</button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="testimonials">
    <div class="container">
      <div class="section-head">
        <h2>Client Reflections</h2>
        <p>Replace these placeholders with your real client feedback or screenshots.</p>
      </div>
      <div class="grid">
        <div class="quote-card">
          <p>“The career timing and dasha breakdown were spot-on and gave me real clarity during a stressful transition.”</p>
          <div class="quote-meta">Client Name <span>Hyderabad, India • Voice-Call Consultation</span></div>
        </div>
        <div class="quote-card">
          <p>“Very thoughtful and honest analysis. Instead of vague predictions, I got practical insight into my chart.”</p>
          <div class="quote-meta">Client Name <span>Mumbai, India • Written Reading</span></div>
        </div>
        <div class="quote-card">
          <p>“The synastry report helped us understand our communication patterns and strengths with complete honesty.”</p>
          <div class="quote-meta">Client Name <span>USA • Relationship Synastry</span></div>
        </div>
      </div>
    </div>
  </section>

  <section id="booking">
    <div class="container">
      <div class="section-head">
        <h2>Request a Consultation</h2>
        <p>Fill in your birth details below. Clicking the button opens WhatsApp with your details pre-filled so we can confirm your slot and share payment details.</p>
      </div>

      <div class="booking-box">
        <form id="booking-form" onsubmit="sendToWhatsApp(event)">
          <div class="form-grid">
            <div class="field">
              <label for="name">Full Name *</label>
              <input type="text" id="name" required placeholder="Your full name" />
            </div>

            <div class="field">
              <label for="service">Select Reading *</label>
              <select id="service" required>
                <option value="1-Question Written Reading">1-Question Written Reading</option>
                <option value="2-Question Written Reading">2-Question Written Reading</option>
                <option value="3-Question Written Reading">3-Question Written Reading</option>
                <option value="Quick Relationship Synastry">Quick Relationship Synastry</option>
                <option value="In-Depth Relationship Check">In-Depth Relationship Check</option>
                <option value="Voice-Call Consultation">Voice-Call Consultation</option>
              </select>
            </div>

            <div class="field">
              <label for="speed">Delivery Speed *</label>
              <select id="speed" required>
                <option value="Standard">Standard Delivery</option>
                <option value="Urgent Add-on">Urgent Delivery (Priority Add-on)</option>
              </select>
            </div>

            <div class="field">
              <label for="dob">Date of Birth *</label>
              <input type="date" id="dob" required />
            </d
