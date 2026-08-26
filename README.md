[index.html.html](https://github.com/user-attachments/files/31442902/index.html.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Darwin Tapales — Property & STR Operations</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600;700&family=Source+Serif+4:opsz,wght@8..60,400;8..60,500;8..60,600;8..60,700&display=swap" rel="stylesheet">
<style>
  :root{
    --paper: #DCE5D3;
    --paper-deep: #CBD7BE;
    --card: #EEF2E7;
    --ink: #2E3527;
    --ink-soft: #5C6752;
    --accent: #5E7350;
    --accent-deep: #435434;
    --accent-tint: rgba(94,115,80,0.14);
    --sage: #7A6248;
    --sage-tint: rgba(122,98,72,0.14);
    --line: #B9C7A9;
    --mono: 'IBM Plex Mono', ui-monospace, monospace;
    --serif: 'Source Serif 4', Georgia, serif;
    --radius: 4px;
    --maxw: 920px;
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--paper);
    color:var(--ink);
    font-family:var(--serif);
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }
  a{color:inherit;}
  ::selection{background:var(--accent); color:#fff;}
  :focus-visible{outline:2px solid var(--accent-deep); outline-offset:3px;}

  .wrap{max-width:var(--maxw); margin:0 auto; padding:0 24px;}

  /* ---------- Top status bar ---------- */
  header.topbar{
    position:sticky; top:0; z-index:50;
    background:rgba(220,229,211,0.9);
    backdrop-filter:blur(6px);
    border-bottom:1px solid var(--line);
  }
  .topbar-inner{
    max-width:var(--maxw); margin:0 auto; padding:14px 24px;
    display:flex; align-items:center; justify-content:space-between;
    font-family:var(--mono); font-size:12px; letter-spacing:0.04em;
  }
  .brand{font-weight:600; color:var(--ink); text-decoration:none; font-size:13px;}
  .status-pill{
    display:inline-flex; align-items:center; gap:8px;
    padding:5px 10px; border:1px solid rgba(116,136,106,0.45);
    background:var(--sage-tint);
    border-radius:20px; color:var(--sage); text-transform:uppercase;
  }
  .dot{width:7px;height:7px;border-radius:50%;background:var(--sage); box-shadow:0 0 0 0 rgba(116,136,106,0.6); animation:pulse 2.4s infinite;}
  @keyframes pulse{
    0%{box-shadow:0 0 0 0 rgba(116,136,106,0.55);}
    70%{box-shadow:0 0 0 7px rgba(116,136,106,0);}
    100%{box-shadow:0 0 0 0 rgba(116,136,106,0);}
  }
  nav.toplinks{display:none;}
  @media(min-width:640px){
    nav.toplinks{display:flex; gap:20px;}
    nav.toplinks a{text-decoration:none; color:var(--ink-soft); transition:color .15s;}
    nav.toplinks a:hover{color:var(--accent-deep);}
  }

  /* ---------- Hero ---------- */
  .hero{padding:72px 0 56px;}

  .eyebrow{
    font-family:var(--mono); font-size:12px; letter-spacing:0.12em;
    color:var(--accent-deep); text-transform:uppercase; margin:0 0 16px;
  }
  h1.headline{
    font-family:var(--mono); font-weight:700;
    font-size:clamp(28px, 4.8vw, 48px);
    line-height:1.1; letter-spacing:-0.01em;
    margin:0 0 20px; color:var(--ink);
  }
  h1.headline .accent{color:var(--accent);}
  .hero-lede{
    font-family:var(--serif); font-size:18px; color:var(--ink-soft);
    max-width:600px; margin:0 0 32px;
  }
  .hero-meta{
    display:flex; flex-wrap:wrap; gap:10px 26px;
    font-family:var(--mono); font-size:12.5px; color:var(--ink-soft);
  }
  .hero-meta span{white-space:nowrap;}
  .hero-meta strong{color:var(--ink); font-weight:600;}

  /* ---------- Divider ---------- */
  .divider{
    display:flex; align-items:center; gap:14px;
    max-width:var(--maxw); margin:0 auto; padding:0 24px;
  }
  .divider::before, .divider::after{
    content:''; flex:1; height:1px; background:var(--line);
  }
  .divider-mark{
    font-family:var(--mono); font-size:11px; letter-spacing:0.18em;
    color:var(--accent); text-transform:uppercase;
    display:flex; align-items:center; gap:8px;
  }
  .divider-mark .diamond{
    width:6px; height:6px; background:var(--accent); transform:rotate(45deg);
  }

  /* ---------- Section shell ---------- */
  section{padding:52px 0;}
  .section-head{margin-bottom:30px;}
  .section-tag{
    font-family:var(--mono); font-size:11.5px; letter-spacing:0.14em;
    color:var(--accent-deep); text-transform:uppercase; margin:0 0 8px;
  }
  h2.section-title{
    font-family:var(--mono); font-size:clamp(20px,3vw,27px);
    color:var(--ink); margin:0; font-weight:600;
  }

  /* ---------- Tag badges ---------- */
  .tags{display:flex; flex-wrap:wrap; gap:9px;}
  .tag{
    font-family:var(--mono); font-size:12px; padding:6px 11px;
    border:1px solid var(--line); border-radius:20px;
    color:var(--ink-soft); background:var(--card);
  }
  .tag.tool{color:var(--accent-deep); border-color:rgba(86,107,75,0.35); background:var(--accent-tint);}

  /* ---------- Ticket cards (experience) ---------- */
  .ticket{
    background:var(--card);
    border:1px solid var(--line);
    border-left:3px solid var(--accent);
    border-radius:var(--radius);
    padding:24px 26px;
    margin-bottom:18px;
    box-shadow:0 1px 3px rgba(46,53,39,0.10);
    opacity:0; transform:translateY(14px);
    transition:opacity .5s ease, transform .5s ease, border-color .2s ease, box-shadow .2s ease;
  }
  .ticket.in-view{opacity:1; transform:translateY(0);}
  .ticket:hover{border-color:var(--accent-deep); box-shadow:0 8px 22px rgba(46,53,39,0.16);}
  .ticket-top{
    display:flex; flex-wrap:wrap; align-items:baseline; justify-content:space-between;
    gap:8px 16px; margin-bottom:6px;
  }
  .ticket-id{font-family:var(--mono); font-size:11.5px; color:var(--ink-soft); letter-spacing:0.06em;}
  .ticket-status{
    font-family:var(--mono); font-size:10.5px; letter-spacing:0.08em;
    color:var(--sage); border:1px solid rgba(116,136,106,0.4);
    background:var(--sage-tint);
    padding:3px 9px; border-radius:12px; text-transform:uppercase;
  }
  h3.ticket-title{
    font-family:var(--serif); font-weight:600; font-size:19px;
    color:var(--ink); margin:2px 0 2px;
  }
  .ticket-org{font-family:var(--mono); font-size:12.5px; color:var(--accent-deep); margin:0 0 4px;}
  .ticket-dates{font-family:var(--mono); font-size:11.5px; color:var(--ink-soft); margin:0 0 14px;}
  .ticket ul{margin:0 0 16px; padding-left:20px;}
  .ticket li{margin-bottom:6px; color:var(--ink); font-size:15.5px;}
  .ticket li::marker{color:var(--accent);}

  /* ---------- Case studies ---------- */
  .case-grid{display:grid; grid-template-columns:1fr; gap:16px;}
  @media(min-width:720px){ .case-grid{grid-template-columns:1fr 1fr;} }
  .case{
    background:var(--card); border:1px solid var(--line);
    border-radius:var(--radius); padding:20px 22px;
    box-shadow:0 1px 3px rgba(46,53,39,0.10);
  }
  .case-tag{
    font-family:var(--mono); font-size:10.5px; letter-spacing:0.08em;
    text-transform:uppercase; color:var(--accent-deep); margin:0 0 10px;
    display:inline-block; border:1px solid rgba(86,107,75,0.35);
    background:var(--accent-tint);
    padding:3px 9px; border-radius:12px;
  }
  .case p.msg{
    font-family:var(--mono); font-size:13px; color:var(--ink-soft);
    background:var(--paper-deep); padding:12px 14px; border-radius:4px;
    border-left:2px solid var(--accent); margin:0 0 14px;
  }
  .case p.resolve{font-size:15px; margin:0; color:var(--ink);}
  .case p.resolve strong{color:var(--sage); font-family:var(--mono); font-size:11px; letter-spacing:0.06em; display:block; margin-bottom:6px; text-transform:uppercase;}

  /* ---------- Earlier roles log ---------- */
  .log{font-family:var(--mono); font-size:13.5px;}
  .log-row{
    display:flex; flex-wrap:wrap; justify-content:space-between; gap:6px 16px;
    padding:12px 0; border-bottom:1px dashed var(--line);
    color:var(--ink-soft);
  }
  .log-row:last-child{border-bottom:none;}
  .log-role{color:var(--ink);}
  .log-note{
    font-family:var(--serif); font-size:14.5px; color:var(--ink-soft);
    margin-top:14px; padding-top:14px; border-top:1px solid var(--line);
  }

  /* ---------- Contact ---------- */
  .contact-card{
    background:linear-gradient(135deg, var(--accent-tint), var(--sage-tint));
    border:1px solid rgba(86,107,75,0.3);
    border-radius:var(--radius); padding:36px 30px;
    text-align:left;
  }
  .contact-ticket{font-family:var(--mono); font-size:12px; color:var(--accent-deep); letter-spacing:0.08em; margin:0 0 10px; text-transform:uppercase;}
  .contact-card h2{font-family:var(--mono); font-size:23px; color:var(--ink); margin:0 0 14px;}
  .contact-links{display:flex; flex-wrap:wrap; gap:14px 28px; font-family:var(--mono); font-size:14px; margin-top:18px;}
  .contact-links a{text-decoration:none; color:var(--ink); border-bottom:1px solid var(--accent); padding-bottom:2px;}
  .contact-links a:hover{color:var(--accent-deep);}

  footer{padding:30px 0 50px; font-family:var(--mono); font-size:11.5px; color:var(--ink-soft); text-align:center;}

  @media (prefers-reduced-motion: reduce){
    *{animation-duration:0.001ms !important; transition-duration:0.001ms !important;}
    .ticket{opacity:1; transform:none;}
  }
</style>
</head>
<body>

<header class="topbar">
  <div class="topbar-inner">
    <a href="#top" class="brand">D. TAPALES</a>
    <nav class="toplinks">
      <a href="#experience">Property Ops</a>
      <a href="#bpo">BPO Career</a>
      <a href="#tools">Tools</a>
      <a href="#contribute">What I Bring</a>
      <a href="#contact">Contact</a>
    </nav>
    <span class="status-pill"><span class="dot"></span>Open to work</span>
  </div>
</header>

<main id="top">

  <section class="hero wrap">
    <p class="eyebrow">Technical & Customer Support · Quality Assurance · Property & STR Operations</p>
    <h1 class="headline">Twenty years on the front line of support —<br>eight of them making sure it was <span class="accent">done right.</span></h1>
    <p class="hero-lede">
      I'm Darwin Tapales. My career started in technical and customer support — troubleshooting,
      billing, and account issues for telecom and gaming customers across Australia and New Zealand —
      before I moved into short-term rental support for a global platform. That path eventually led
      to eight years as a Quality Assurance Analyst, where I evaluated performance, coached agents,
      and helped fix the processes behind the calls, not just the calls themselves. More recently,
      I've carried that same eye for detail and follow-through into property management, coordinating
      vendors, dispatch, and guest operations directly.
    </p>
    <div class="hero-meta">
      <span>📍 <strong>Antipolo City, Philippines</strong></span>
      <span>✆ <strong>+63 968 475 7156</strong></span>
      <span>✉ <strong>doletapales@gmail.com</strong></span>
    </div>
  </section>

  <div class="divider"><span class="divider-mark"><span class="diamond"></span>Competencies<span class="diamond"></span></span></div>

  <section class="wrap">
    <div class="section-head">
      <p class="section-tag">Core Competencies</p>
      <h2 class="section-title">What I actually do</h2>
    </div>
    <div class="tags">
      <span class="tag">Guest & Vendor Liaison</span>
      <span class="tag">Listing Optimization</span>
      <span class="tag">Maintenance Coordination</span>
      <span class="tag">Process Automation</span>
      <span class="tag">Process Improvement</span>
      <span class="tag">Root Cause Analysis</span>
      <span class="tag">Coaching & Calibration</span>
      <span class="tag">Escalation Handling</span>
      <span class="tag">Trust & Safety Enforcement</span>
      <span class="tag">Technical Troubleshooting</span>
    </div>
  </section>

  <div class="divider"><span class="divider-mark"><span class="diamond"></span>Tools<span class="diamond"></span></span></div>

  <section class="wrap" id="tools">
    <div class="section-head">
      <p class="section-tag">Systems I Run On</p>
      <h2 class="section-title">Platforms & tools</h2>
    </div>
    <div class="tags">
      <span class="tag tool">Airbnb</span>
      <span class="tag tool">VRBO</span>
      <span class="tag tool">Guesty</span>
      <span class="tag tool">AppFolio</span>
      <span class="tag tool">Z Inspector</span>
      <span class="tag tool">RentVine</span>
      <span class="tag tool">LeadSimple</span>
      <span class="tag tool">Aptly</span>
      <span class="tag tool">Jobber</span>
      <span class="tag tool">Salesforce</span>
      <span class="tag tool">Zendesk</span>
      <span class="tag tool">Slack</span>
    </div>
  </section>

  <div class="divider"><span class="divider-mark"><span class="diamond"></span>Chapter One<span class="diamond"></span></span></div>

  <section class="wrap" id="experience">
    <div class="section-head">
      <p class="section-tag">Property & STR Operations</p>
      <h2 class="section-title">The recent chapter</h2>
    </div>

    <article class="ticket">
      <div class="ticket-top">
        <span class="ticket-id">TCK-001</span>
        <span class="ticket-status">Resolved</span>
      </div>
      <h3 class="ticket-title">Assistant Property Manager — Work Order Specialist</h3>
      <p class="ticket-org">Property management firm (US portfolio)</p>
      <p class="ticket-dates">Jan 2025 – May 2026</p>
      <ul>
        <li>Coordinated with internal maintenance and dispatch teams to drive timely resolution of property issues.</li>
        <li>Managed end-to-end communication and negotiation with external vendors and independent contractors.</li>
      </ul>
      <div class="tags">
        <span class="tag tool">AppFolio</span><span class="tag tool">Z Inspector</span>
        <span class="tag tool">RentVine</span><span class="tag tool">LeadSimple</span>
        <span class="tag tool">Aptly</span><span class="tag tool">Jobber</span>
      </div>
    </article>

    <article class="ticket">
      <div class="ticket-top">
        <span class="ticket-id">TCK-002</span>
        <span class="ticket-status">Resolved</span>
      </div>
      <h3 class="ticket-title">Assistant Property Manager / STR Specialist — Freelance</h3>
      <p class="ticket-org">Independent contractor, multiple property accounts</p>
      <p class="ticket-dates">Jun 2021 – Dec 2024</p>
      <ul>
        <li>Administered and optimized guest communications and property operations across multiple accounts.</li>
        <li>Dispatched and scheduled the maintenance team to ensure repairs were completed on time.</li>
        <li>Handled end-to-end listing creation and OTA integrations.</li>
        <li>Served as primary liaison between property owners, clients, and maintenance vendors.</li>
      </ul>
      <div class="tags">
        <span class="tag tool">Airbnb</span><span class="tag tool">VRBO</span>
        <span class="tag tool">Guesty</span><span class="tag tool">Slack</span>
      </div>
    </article>
  </section>

  <div class="divider"><span class="divider-mark"><span class="diamond"></span>Chapter Two<span class="diamond"></span></span></div>

  <section class="wrap" id="bpo">
    <div class="section-head">
      <p class="section-tag">Technical & Customer Support → Quality Assurance</p>
      <h2 class="section-title">Where it all started — 20 years of support, 8 as a QA Analyst</h2>
      <p style="font-family:var(--serif); color:var(--ink-soft); font-size:15.5px; margin-top:10px; max-width:640px;">
        I've handled multiple accounts across US, Australian, and New Zealand clients,
        working across a range of industries throughout my BPO career.
      </p>
    </div>

    <article class="ticket">
      <div class="ticket-top">
        <span class="ticket-id">TCK-003</span>
        <span class="ticket-status">Resolved</span>
      </div>
      <h3 class="ticket-title">Quality Assurance Analyst — Airbnb Account</h3>
      <p class="ticket-org">Global BPO, STR/Airbnb line of business</p>
      <p class="ticket-dates">Jun 2018 – Aug 2025 · 8 years</p>
      <ul>
        <li>Evaluated agent performance against organizational quality standards and service objectives.</li>
        <li>Conducted root cause analyses to drive process improvements; led coaching and calibration sessions.</li>
        <li>Implemented behavior-modification strategies to strengthen agent knowledge and service quality.</li>
      </ul>
    </article>

    <article class="ticket">
      <div class="ticket-top">
        <span class="ticket-id">TCK-004</span>
        <span class="ticket-status">Resolved</span>
      </div>
      <h3 class="ticket-title">STR Specialist / Case Manager — Airbnb Account</h3>
      <p class="ticket-org">Global BPO, STR/Airbnb line of business</p>
      <p class="ticket-dates">Apr 2015 – May 2018</p>
      <ul>
        <li>Delivered omnichannel support (phone, chat, email), navigating Airbnb policy for guests and hosts worldwide.</li>
        <li>Investigated and resolved high-stakes complaints, disputes, and escalations through cross-functional collaboration.</li>
        <li>Handled technical troubleshooting and account verification while enforcing trust, safety, and community standards.</li>
        <li>Documented every interaction accurately to feed continuous system and process improvement.</li>
      </ul>
    </article>

    <article class="ticket">
      <div class="ticket-top">
        <span class="ticket-id">TCK-005</span>
        <span class="ticket-status">Resolved</span>
      </div>
      <h3 class="ticket-title">Customer Service Associate / TSR — Mobile Account, Australia</h3>
      <p class="ticket-org">BPO / telecom support</p>
      <p class="ticket-dates">Sep 2012 – Feb 2014</p>
      <ul>
        <li>Provided direct billing and account support to Australian mobile customers over phone and chat.</li>
        <li>Consistently met AHT, CSAT, FCR, and QA targets in a fast-paced contact center environment.</li>
      </ul>
    </article>

    <article class="ticket">
      <div class="ticket-top">
        <span class="ticket-id">TCK-006</span>
        <span class="ticket-status">Resolved</span>
      </div>
      <h3 class="ticket-title">Technical Support Representative — Telecom Account, Australia</h3>
      <p class="ticket-org">BPO / telecom support</p>
      <p class="ticket-dates">Nov 2008 – Mar 2011</p>
      <ul>
        <li>Delivered technical troubleshooting and CRM-documented support to Australian telecom customers.</li>
        <li>Handled high call volumes while maintaining service quality and resolution standards.</li>
      </ul>
    </article>

    <article class="ticket">
      <div class="ticket-top">
        <span class="ticket-id">TCK-007</span>
        <span class="ticket-status">Resolved</span>
      </div>
      <h3 class="ticket-title">Technical Support Associate — Gaming Account, ANZ</h3>
      <p class="ticket-org">BPO / gaming support</p>
      <p class="ticket-dates">Mar 2007 – Sep 2008</p>
      <ul>
        <li>Provided technical troubleshooting support for gaming console customers across Australia and New Zealand.</li>
      </ul>
    </article>

    <article class="ticket">
      <div class="ticket-top">
        <span class="ticket-id">TCK-008</span>
        <span class="ticket-status">Resolved</span>
      </div>
      <h3 class="ticket-title">Customer Support & TSR — Staffing Services</h3>
      <p class="ticket-org">Contact center support</p>
      <p class="ticket-dates">Aug 2005 – Jun 2007</p>
      <ul>
        <li>Delivered early-career customer support and technical troubleshooting, building the foundation for the BPO career that followed.</li>
      </ul>
    </article>
  </section>

  <div class="divider"><span class="divider-mark"><span class="diamond"></span>What I Bring<span class="diamond"></span></span></div>

  <section class="wrap" id="contribute">
    <div class="section-head">
      <p class="section-tag">Contribution</p>
      <h2 class="section-title">What I can do for your team</h2>
    </div>
    <p style="font-size:16px; margin-bottom:18px;">
      Twenty years across support and operations has taught me that most "problems" are really
      just communication gaps — a guest who doesn't have an update, a vendor who wasn't followed
      up with, an owner who found out too late. I close those gaps. Whether I'm on the phone with
      a frustrated customer or coordinating three vendors on a single work order, I stay calm,
      take ownership immediately, and follow through until the issue is actually resolved — not
      just marked closed.
    </p>
    <p style="font-size:16px; margin-bottom:18px;">
      My quality assurance background means I don't just handle cases — I know how to evaluate
      them. I can spot where a process is breaking down, coach a team through fixing it, and
      measure whether the fix actually worked. That combination of hands-on support experience
      and QA-level process thinking is what let me move fluidly between customer service, technical
      troubleshooting, and property operations without losing consistency in any of them.
    </p>
    <p style="font-size:16px;">
      I bring dependability that doesn't waver under pressure, clear and honest communication with
      everyone in the loop — guests, vendors, owners, or teammates — and a genuine bias toward
      finishing what I start. If you need someone who can be handed a queue, a client relationship,
      or a messy process and be trusted to run with it, that's the role I've played for two decades.
    </p>
  </section>

  <div class="divider"><span class="divider-mark"><span class="diamond"></span>Earlier Roles<span class="diamond"></span></span></div>

  <section class="wrap">
    <div class="section-head">
      <p class="section-tag">System Log</p>
      <h2 class="section-title">Before the BPO career</h2>
    </div>
    <div class="log">
      <div class="log-row"><span class="log-role">Architectural Draftsman — Engineering & Architectural Services</span><span>Jun 2011 – Mar 2015</span></div>
      <div class="log-row"><span class="log-role">Projectionist — Cinema</span><span>Sep 2003 – Jul 2005</span></div>
      <div class="log-row"><span class="log-role">Cake Decorator — Bakeshop</span><span>Dec 2002 – May 2003</span></div>
      <div class="log-row"><span class="log-role">Room Attendant — Hotel</span><span>May 2001 – Nov 2001</span></div>
      <div class="log-row"><span class="log-role">Architectural Draftsman — City Hall, School Facilities Maintenance</span><span>Jul 2000 – Jan 2001</span></div>
    </div>
  </section>

  <div class="divider"><span class="divider-mark"><span class="diamond"></span>Education<span class="diamond"></span></span></div>

  <section class="wrap">
    <div class="section-head">
      <p class="section-tag">Education</p>
      <h2 class="section-title">Background</h2>
    </div>
    <p style="font-size:16px; color:var(--ink);">BS Architecture (Undergraduate) — Far Eastern University</p>
  </section>

  <div class="divider"><span class="divider-mark"><span class="diamond"></span>Contact<span class="diamond"></span></span></div>

  <section class="wrap" id="contact">
    <div class="contact-card">
      <p class="contact-ticket">Open a new ticket</p>
      <h2>Let's talk about your property, your queue, or your next hire.</h2>
      <p style="color:var(--ink-soft); font-size:15.5px; max-width:520px;">
        Whether it's guest operations, quality assurance, or vendor coordination —
        I respond fast and I follow through until it's actually closed.
      </p>
      <div class="contact-links">
        <a href="mailto:doletapales@gmail.com">doletapales@gmail.com</a>
        <a href="tel:+639684757156">+63 968 475 7156</a>
        <span style="color:var(--ink-soft); border-bottom:none;">Antipolo City, Philippines</span>
      </div>
    </div>
  </section>

</main>

<footer>
  DARWIN O. TAPALES — PROPERTY & STR OPERATIONS · BUILT 2026
</footer>

<script>
  const tickets = document.querySelectorAll('.ticket');
  const io = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('in-view');
        io.unobserve(e.target);
      }
    });
  }, { threshold: 0.15 });
  tickets.forEach(t => io.observe(t));
</script>

</body>
</html>
