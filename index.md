---
title: Kannan Krishnan | Connectivity & Network Engineer
description: Portfolio of Kannan Krishnan, a technology professional working across telecom, networking, cloud, GIS, and software engineering.
permalink: /
---
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Kannan Krishnan's work across telecom, networking, cloud, GIS, and software engineering.">
  <meta name="theme-color" content="#111a24">
  <title>Kannan Krishnan — Connectivity &amp; Network Engineer</title>
  <style>
    :root {
      color-scheme: dark;
      --ink: #edf2f2;
      --muted: #a9b5b8;
      --surface: #17232d;
      --surface-light: #1d2c37;
      --line: #30414c;
      --accent: #f0a66a;
      --accent-soft: #ffd1a8;
      --background: #111a24;
      --content-width: 1080px;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      background:
        radial-gradient(ellipse at 82% 4%, rgba(52, 94, 103, 0.26), transparent 34rem),
        var(--background);
      color: var(--ink);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      font-size: 16px;
      line-height: 1.7;
    }

    a {
      color: var(--accent-soft);
      text-decoration-thickness: 1px;
      text-underline-offset: 4px;
    }

    a:hover {
      color: #fff;
    }

    a:focus-visible {
      outline: 2px solid var(--accent);
      outline-offset: 4px;
      border-radius: 2px;
    }

    .wrap {
      width: min(var(--content-width), calc(100% - 48px));
      margin: 0 auto;
    }

    .site-header {
      border-bottom: 1px solid rgba(169, 181, 184, 0.15);
    }

    .nav {
      min-height: 76px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
    }

    .brand {
      color: var(--ink);
      font-size: 0.98rem;
      font-weight: 750;
      letter-spacing: 0.02em;
      text-decoration: none;
    }

    .nav-links {
      display: flex;
      flex-wrap: wrap;
      gap: 24px;
      font-size: 0.9rem;
    }

    .nav-links a {
      color: var(--muted);
      text-decoration: none;
    }

    .nav-links a:hover {
      color: var(--ink);
    }

    .hero {
      padding: 104px 0 96px;
    }

    .eyebrow {
      margin: 0 0 18px;
      color: var(--accent);
      font-size: 0.78rem;
      font-weight: 750;
      letter-spacing: 0.17em;
      text-transform: uppercase;
    }

    h1,
    h2,
    h3,
    p {
      margin-top: 0;
    }

    h1 {
      max-width: 780px;
      margin-bottom: 20px;
      font-size: clamp(2.8rem, 8vw, 5.6rem);
      letter-spacing: -0.065em;
      line-height: 1.02;
    }

    .hero h1 span {
      color: var(--accent);
    }

    .hero-copy {
      max-width: 670px;
      margin-bottom: 32px;
      color: var(--muted);
      font-size: clamp(1.05rem, 2vw, 1.2rem);
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .button {
      display: inline-flex;
      min-height: 46px;
      align-items: center;
      justify-content: center;
      padding: 10px 18px;
      border: 1px solid var(--line);
      border-radius: 5px;
      color: var(--ink);
      font-size: 0.92rem;
      font-weight: 650;
      text-decoration: none;
      transition: background-color 140ms ease, border-color 140ms ease, transform 140ms ease;
    }

    .button:hover {
      transform: translateY(-2px);
      border-color: var(--accent);
      color: var(--ink);
    }

    .button.primary {
      border-color: var(--accent);
      background: var(--accent);
      color: #17212a;
    }

    .button.primary:hover {
      background: var(--accent-soft);
    }

    section {
      padding: 70px 0;
      border-top: 1px solid rgba(169, 181, 184, 0.15);
      scroll-margin-top: 24px;
    }

    .section-heading {
      display: grid;
      grid-template-columns: minmax(150px, 0.7fr) 2fr;
      gap: 32px;
      margin-bottom: 34px;
    }

    .section-heading h2 {
      margin: 0;
      font-size: clamp(1.7rem, 4vw, 2.45rem);
      letter-spacing: -0.04em;
      line-height: 1.2;
    }

    .section-heading p {
      max-width: 650px;
      margin: 0;
      color: var(--muted);
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 16px;
    }

    .card {
      padding: 24px;
      border: 1px solid var(--line);
      border-radius: 8px;
      background: linear-gradient(145deg, rgba(29, 44, 55, 0.92), rgba(23, 35, 45, 0.92));
    }

    .card h3 {
      margin-bottom: 10px;
      font-size: 1.1rem;
      letter-spacing: -0.015em;
    }

    .card p {
      margin-bottom: 0;
      color: var(--muted);
      font-size: 0.95rem;
    }

    .card .project-link {
      display: inline-block;
      margin-top: 16px;
      font-size: 0.9rem;
      font-weight: 650;
    }

    .experience {
      display: grid;
      grid-template-columns: minmax(150px, 0.7fr) 2fr;
      gap: 32px;
    }

    .experience-label {
      color: var(--accent);
      font-size: 0.78rem;
      font-weight: 750;
      letter-spacing: 0.14em;
      text-transform: uppercase;
    }

    .experience-content h3 {
      margin-bottom: 12px;
      font-size: 1.25rem;
    }

    .experience-content p {
      max-width: 700px;
      margin-bottom: 0;
      color: var(--muted);
    }

    .skill-list {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin: 0;
      padding: 0;
      list-style: none;
    }

    .skill-list li {
      padding: 7px 12px;
      border: 1px solid var(--line);
      border-radius: 999px;
      background: var(--surface);
      color: #d3dddf;
      font-size: 0.9rem;
    }

    .contact-panel {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 32px;
      padding: 32px;
      border: 1px solid var(--line);
      border-radius: 8px;
      background: var(--surface);
    }

    .contact-panel h2 {
      margin-bottom: 8px;
      font-size: clamp(1.6rem, 4vw, 2.2rem);
      letter-spacing: -0.04em;
    }

    .contact-panel p {
      margin-bottom: 0;
      color: var(--muted);
    }

    footer {
      padding: 24px 0 36px;
      color: var(--muted);
      font-size: 0.86rem;
    }

    @media (max-width: 700px) {
      .wrap {
        width: min(100% - 36px, var(--content-width));
      }

      .nav {
        align-items: flex-start;
        flex-direction: column;
        justify-content: center;
        gap: 8px;
        padding: 16px 0;
      }

      .nav-links {
        gap: 16px;
      }

      .hero {
        padding: 76px 0 68px;
      }

      section {
        padding: 54px 0;
      }

      .section-heading,
      .experience {
        grid-template-columns: 1fr;
        gap: 12px;
      }

      .cards {
        grid-template-columns: 1fr;
      }

      .contact-panel {
        align-items: flex-start;
        flex-direction: column;
        padding: 24px;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }

      *,
      *::before,
      *::after {
        transition-duration: 0.01ms !important;
      }
    }
  </style>
</head>
<body>
  <header class="site-header">
    <nav class="wrap nav" aria-label="Main navigation">
      <a class="brand" href="#home">Kannan Krishnan</a>
      <div class="nav-links">
        <a href="#work">Work</a>
        <a href="#experience">Experience</a>
        <a href="#skills">Skills</a>
        <a href="#contact">Contact</a>
      </div>
    </nav>
  </header>

  <main id="home">
    <div class="wrap">
      <section class="hero" aria-labelledby="intro-title">
        <p class="eyebrow">Telecom · Networks · Software</p>
        <h1 id="intro-title">Building connections between <span>systems and people.</span></h1>
        <p class="hero-copy">
          I’m Kannan, a technology professional working across telecom, networking,
          cloud, GIS, and enterprise software. I enjoy turning complex infrastructure
          challenges into practical, dependable solutions.
        </p>
        <div class="actions">
          <a class="button primary" href="#work">Explore my work</a>
          <a class="button" href="mailto:kanskuk@gmail.com">Get in touch</a>
        </div>
      </section>

      <section id="work" aria-labelledby="work-title">
        <div class="section-heading">
          <h2 id="work-title">Selected work</h2>
          <p>
            A few examples of hands-on work in mobile networks, connected devices,
            and the systems that support them.
          </p>
        </div>
        <div class="cards">
          <article class="card">
            <h3>5G and OpenAirInterface</h3>
            <p>
              Deployed and validated OpenAirInterface 4G/5G components with Docker,
              configuring EPC and eNB elements and testing end-to-end interoperability
              with USRP B200 hardware and mobile devices.
            </p>
            <a class="project-link" href="https://medium.com/@vkskans81/open-air-interface-oai-for-4g-5g-using-docker-platform-c1adb4e2cbb0?sharedUserId=vkskans81" target="_blank" rel="noopener noreferrer">Read the project notes <span aria-hidden="true">↗</span></a>
          </article>
          <article class="card">
            <h3>IoT platform simulator</h3>
            <p>
              Designed an IoT platform simulator for user equipment, supporting
              SIM registration and authentication flows for key generation and retrieval.
            </p>
            <a class="project-link" href="https://medium.com/@vkskans81/sim-register-key-generation-flow-using-akav1-with-milenage-algorithm-21617a697ef3" target="_blank" rel="noopener noreferrer">Read the project notes <span aria-hidden="true">↗</span></a>
          </article>
          <article class="card">
            <h3>Enterprise and network systems</h3>
            <p>
              Built and maintained solutions across telecom BSS/OSS, Network Management
              Systems, application management, system integration, and enterprise platforms.
            </p>
          </article>
          <article class="card">
            <h3>GIS and web applications</h3>
            <p>
              Developed GIS services and web applications using ArcGIS, Oracle,
              Java, and J2EE technologies, with an emphasis on reliable data and
              accessible interfaces.
            </p>
          </article>
        </div>
      </section>

      <section id="experience" aria-labelledby="experience-title">
        <div class="experience">
          <div class="experience-label">Background</div>
          <div class="experience-content">
            <h2 id="experience-title">Connecting technology domains</h2>
            <p>
              My experience spans telecom and GIS development, network and application
              management, cloud and virtualization, and software integration. I’ve worked
              with teams to design, develop, enhance, and maintain systems from APIs and
              services to container-based platforms and CI/CD pipelines.
            </p>
          </div>
        </div>
      </section>

      <section id="skills" aria-labelledby="skills-title">
        <div class="section-heading">
          <h2 id="skills-title">Tools &amp; technologies</h2>
          <p>
            A broad toolkit built through practical work across infrastructure,
            development, testing, and delivery.
          </p>
        </div>
        <ul class="skill-list" aria-label="Technology skills">
          <li>Telecom BSS/OSS</li>
          <li>5G / OpenAirInterface</li>
          <li>Docker</li>
          <li>AWS</li>
          <li>OpenStack</li>
          <li>GIS / ArcGIS</li>
          <li>Java</li>
          <li>Python</li>
          <li>REST APIs</li>
          <li>Microservices</li>
          <li>Jenkins / CI/CD</li>
          <li>Playwright</li>
          <li>Oracle / SQL</li>
          <li>Node.js</li>
        </ul>
      </section>

      <section id="contact" aria-labelledby="contact-title">
        <div class="contact-panel">
          <div>
            <p class="eyebrow">Let’s connect</p>
            <h2 id="contact-title">Have a project in mind?</h2>
            <p>Reach out or find me on GitHub, LinkedIn, and Medium.</p>
          </div>
          <div class="actions">
            <a class="button primary" href="mailto:kanskuk@gmail.com">Email me</a>
            <a class="button" href="https://github.com/vkskannan81" target="_blank" rel="noopener noreferrer">GitHub</a>
            <a class="button" href="https://www.linkedin.com/in/kannan-krishnan-94854b18/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
            <a class="button" href="https://medium.com/@vkskans81" target="_blank" rel="noopener noreferrer">Medium</a>
          </div>
        </div>
      </section>
    </div>
  </main>

  <footer class="wrap">
    <p>© Kannan Krishnan · Built with Jekyll and hosted on GitHub Pages.</p>
  </footer>
</body>
</html>
