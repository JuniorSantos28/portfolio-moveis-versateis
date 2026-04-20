[index.html](https://github.com/user-attachments/files/26899281/index.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Móveis Versáteis — Portfólio Designer 3D</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet" />
  <style>
    /* ── RESET & TOKENS ─────────────────────────────────── */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --cream:      #F5F0E8;
      --dark:       #1A1A18;
      --warm-brown: #6B4C3B;
      --gold:       #C8A96E;
      --rust:       #B5593A;
      --mid:        #7A7570;
      --light:      #E8E4DE;
      --ff-display: 'Cormorant Garamond', Georgia, serif;
      --ff-body:    'DM Sans', sans-serif;
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--cream);
      color: var(--dark);
      font-family: var(--ff-body);
      font-weight: 300;
      overflow-x: hidden;
      cursor: none;
    }

    /* custom cursor */
    .cursor {
      position: fixed; top: 0; left: 0; z-index: 9999;
      width: 10px; height: 10px;
      background: var(--gold);
      border-radius: 50%;
      pointer-events: none;
      transform: translate(-50%,-50%);
      transition: transform .15s ease, width .2s ease, height .2s ease;
      mix-blend-mode: multiply;
    }
    .cursor-ring {
      position: fixed; top: 0; left: 0; z-index: 9998;
      width: 36px; height: 36px;
      border: 1px solid var(--gold);
      border-radius: 50%;
      pointer-events: none;
      transform: translate(-50%,-50%);
      transition: transform .38s cubic-bezier(.16,1,.3,1), opacity .3s;
      opacity: 0.6;
    }
    body:hover .cursor { opacity: 1; }

    /* ── NAV ────────────────────────────────────────────── */
    nav {
      position: fixed; top: 0; width: 100%; z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 1.4rem 4rem;
      background: transparent;
      transition: background .4s ease, backdrop-filter .4s;
    }
    nav.scrolled {
      background: rgba(26,26,24,.88);
      backdrop-filter: blur(12px);
    }
    .nav-logo {
      font-family: var(--ff-display);
      font-size: 1.15rem;
      font-weight: 600;
      color: var(--cream);
      letter-spacing: .08em;
      text-decoration: none;
    }
    .nav-links { display: flex; gap: 2.4rem; list-style: none; }
    .nav-links a {
      font-size: .75rem; letter-spacing: .15em; text-transform: uppercase;
      color: var(--light); text-decoration: none;
      position: relative; padding-bottom: 2px;
    }
    .nav-links a::after {
      content: ''; position: absolute; bottom: 0; left: 0;
      width: 0; height: 1px; background: var(--gold);
      transition: width .3s ease;
    }
    .nav-links a:hover::after { width: 100%; }

    /* ── HERO ───────────────────────────────────────────── */
    .hero {
      position: relative; height: 100vh; overflow: hidden;
      display: flex; align-items: flex-end;
    }
    .hero-bg {
      position: absolute; inset: 0;
      background-image: url('images/moveis_versateis_dicas_1.jpg');
      background-size: cover; background-position: center;
      transform: scale(1.06);
      transition: transform 8s ease-out;
    }
    .hero-bg.loaded { transform: scale(1); }
    .hero-overlay {
      position: absolute; inset: 0;
      background: linear-gradient(
        to top,
        rgba(26,26,24,.92) 0%,
        rgba(26,26,24,.45) 50%,
        rgba(26,26,24,.15) 100%
      );
    }
    .hero-content {
      position: relative; z-index: 2;
      padding: 0 4rem 6rem;
      max-width: 780px;
    }
    .hero-label {
      font-size: .7rem; letter-spacing: .25em; text-transform: uppercase;
      color: var(--gold); margin-bottom: 1.4rem;
      opacity: 0; transform: translateY(20px);
      animation: fadeUp .8s .3s forwards;
    }
    .hero-title {
      font-family: var(--ff-display);
      font-size: clamp(3.2rem, 7vw, 6rem);
      font-weight: 300; line-height: 1.05;
      color: var(--cream);
      opacity: 0; transform: translateY(30px);
      animation: fadeUp .9s .5s forwards;
    }
    .hero-title em { font-style: italic; color: var(--gold); }
    .hero-sub {
      margin-top: 1.4rem;
      font-size: 1rem; color: var(--light); line-height: 1.7;
      opacity: 0; transform: translateY(20px);
      animation: fadeUp .8s .75s forwards;
      max-width: 480px;
    }
    .hero-cta {
      display: inline-flex; align-items: center; gap: .7rem;
      margin-top: 2.4rem;
      padding: .85rem 2rem;
      border: 1px solid var(--gold);
      color: var(--gold); text-decoration: none;
      font-size: .78rem; letter-spacing: .15em; text-transform: uppercase;
      transition: background .3s, color .3s;
      opacity: 0; animation: fadeUp .8s 1s forwards;
    }
    .hero-cta:hover { background: var(--gold); color: var(--dark); }
    .hero-scroll {
      position: absolute; right: 3rem; bottom: 3.5rem;
      display: flex; flex-direction: column; align-items: center; gap: .5rem;
      font-size: .65rem; letter-spacing: .2em; text-transform: uppercase;
      color: var(--mid); z-index: 2;
    }
    .hero-scroll::after {
      content: ''; display: block; width: 1px; height: 50px;
      background: var(--gold);
      animation: scrollLine 1.6s ease infinite;
    }
    @keyframes scrollLine {
      0%   { transform: scaleY(0); transform-origin: top; opacity: 1; }
      50%  { transform: scaleY(1); transform-origin: top; opacity: 1; }
      100% { transform: scaleY(1); transform-origin: bottom; opacity: 0; }
    }

    /* ── ABOUT STRIP ────────────────────────────────────── */
    .about-strip {
      background: var(--dark);
      padding: 5rem 4rem;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 4rem;
      align-items: center;
    }
    .about-text h2 {
      font-family: var(--ff-display);
      font-size: clamp(2rem, 4vw, 3.2rem);
      font-weight: 300;
      color: var(--cream);
      line-height: 1.2;
      margin-bottom: 1.2rem;
    }
    .about-text h2 span { color: var(--gold); }
    .about-text p {
      color: var(--mid); font-size: .92rem; line-height: 1.85;
      margin-bottom: 1rem;
    }
    .stats {
      display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5rem;
    }
    .stat-box {
      border: 1px solid rgba(200,169,110,.25);
      padding: 1.8rem 1rem;
      text-align: center;
      transition: border-color .3s;
    }
    .stat-box:hover { border-color: var(--gold); }
    .stat-num {
      font-family: var(--ff-display);
      font-size: 2.8rem; font-weight: 300;
      color: var(--gold); line-height: 1;
      margin-bottom: .4rem;
    }
    .stat-label {
      font-size: .7rem; letter-spacing: .15em;
      text-transform: uppercase; color: var(--mid);
    }

    /* ── SECTION HEADER ─────────────────────────────────── */
    .section-header {
      padding: 5rem 4rem 2.5rem;
    }
    .section-tag {
      font-size: .7rem; letter-spacing: .25em;
      text-transform: uppercase; color: var(--rust);
      margin-bottom: .8rem;
    }
    .section-title {
      font-family: var(--ff-display);
      font-size: clamp(2rem, 4vw, 3rem);
      font-weight: 300; line-height: 1.15;
      color: var(--dark);
    }
    .section-title span { font-style: italic; color: var(--warm-brown); }
    .section-rule {
      width: 60px; height: 1px; background: var(--gold);
      margin-top: 1.2rem;
    }

    /* ── GALLERY GRID ───────────────────────────────────── */
    .gallery {
      padding: 0 4rem 6rem;
      display: grid;
      gap: 1.5rem;
    }
    /* Row 1: big left + small right */
    .gallery-row-1 {
      grid-template-columns: 1.6fr 1fr;
    }
    /* Row 2: small left + big right */
    .gallery-row-2 {
      grid-template-columns: 1fr 1.6fr;
      margin-top: 0;
    }

    .gallery-item {
      position: relative; overflow: hidden;
      background: var(--dark);
    }
    .gallery-item img {
      width: 100%; height: 100%;
      object-fit: cover; display: block;
      transition: transform .7s cubic-bezier(.16,1,.3,1), filter .5s;
      filter: brightness(.95) saturate(1.05);
    }
    .gallery-item:hover img {
      transform: scale(1.04);
      filter: brightness(1) saturate(1.1);
    }
    .gallery-item .overlay {
      position: absolute; inset: 0;
      background: linear-gradient(to top, rgba(26,26,24,.75) 0%, transparent 55%);
      opacity: 0; transition: opacity .4s;
    }
    .gallery-item:hover .overlay { opacity: 1; }
    .gallery-item .item-info {
      position: absolute; bottom: 0; left: 0; right: 0;
      padding: 1.8rem;
      transform: translateY(8px); opacity: 0;
      transition: transform .4s ease, opacity .4s ease;
    }
    .gallery-item:hover .item-info { transform: translateY(0); opacity: 1; }
    .item-tag {
      font-size: .65rem; letter-spacing: .2em; text-transform: uppercase;
      color: var(--gold); margin-bottom: .3rem;
    }
    .item-title {
      font-family: var(--ff-display); font-size: 1.5rem;
      font-weight: 400; color: var(--cream);
    }
    .item-desc {
      font-size: .8rem; color: var(--light);
      margin-top: .4rem; line-height: 1.6;
    }

    /* tall items */
    .gallery-item.tall { aspect-ratio: 3/4; }
    .gallery-item.wide { aspect-ratio: 16/9; }
    .gallery-item.square { aspect-ratio: 1/1; }

    /* ── FULL WIDTH FEATURE ─────────────────────────────── */
    .feature-full {
      position: relative; height: 70vh; overflow: hidden;
      margin: 0 4rem 6rem;
    }
    .feature-full img {
      width: 100%; height: 100%;
      object-fit: cover; object-position: center 30%;
      filter: brightness(.85) saturate(1.1);
    }
    .feature-caption {
      position: absolute; bottom: 0; right: 0;
      background: var(--dark); padding: 2.5rem 3rem;
      max-width: 380px;
    }
    .feature-caption h3 {
      font-family: var(--ff-display); font-size: 1.8rem;
      font-weight: 300; color: var(--cream); margin-bottom: .6rem;
    }
    .feature-caption p {
      font-size: .85rem; color: var(--mid); line-height: 1.7;
    }
    .feature-caption .gold-rule {
      width: 40px; height: 1px; background: var(--gold);
      margin-bottom: 1rem;
    }

    /* ── CONTACT ────────────────────────────────────────── */
    .contact {
      background: var(--dark);
      padding: 7rem 4rem;
      text-align: center;
    }
    .contact h2 {
      font-family: var(--ff-display);
      font-size: clamp(2.4rem, 5vw, 4rem);
      font-weight: 300; color: var(--cream);
      margin-bottom: 1rem;
    }
    .contact h2 em { font-style: italic; color: var(--gold); }
    .contact p {
      color: var(--mid); font-size: .95rem;
      max-width: 500px; margin: 0 auto 2.5rem;
      line-height: 1.8;
    }
    .contact-btn {
      display: inline-block;
      padding: 1rem 2.8rem;
      background: var(--gold); color: var(--dark);
      text-decoration: none;
      font-size: .8rem; letter-spacing: .15em; text-transform: uppercase;
      font-weight: 500;
      transition: background .3s, transform .2s;
    }
    .contact-btn:hover { background: var(--rust); color: var(--cream); transform: translateY(-2px); }

    /* ── FOOTER ─────────────────────────────────────────── */
    footer {
      background: var(--dark);
      border-top: 1px solid rgba(200,169,110,.15);
      padding: 2rem 4rem;
      display: flex; align-items: center; justify-content: space-between;
    }
    footer .logo {
      font-family: var(--ff-display); font-size: 1rem;
      font-weight: 600; color: var(--gold);
    }
    footer p {
      font-size: .72rem; color: var(--mid);
      letter-spacing: .08em;
    }

    /* ── SCROLL REVEAL ──────────────────────────────────── */
    .reveal {
      opacity: 0; transform: translateY(32px);
      transition: opacity .7s ease, transform .7s ease;
    }
    .reveal.visible { opacity: 1; transform: none; }

    /* ── KEYFRAMES ──────────────────────────────────────── */
    @keyframes fadeUp {
      to { opacity: 1; transform: translateY(0); }
    }

    /* ── RESPONSIVE ─────────────────────────────────────── */
    @media (max-width: 768px) {
      nav { padding: 1.2rem 1.5rem; }
      .nav-links { display: none; }
      .hero-content { padding: 0 1.5rem 5rem; }
      .about-strip, .gallery-row-1, .gallery-row-2 {
        grid-template-columns: 1fr;
      }
      .section-header, .gallery, .feature-full { padding-left: 1.5rem; padding-right: 1.5rem; }
      .contact { padding: 5rem 1.5rem; }
      footer { flex-direction: column; gap: 1rem; text-align: center; }
      .feature-full { margin: 0 1.5rem 4rem; }
      .feature-caption { position: static; max-width: 100%; }
    }
  </style>
</head>
<body>

  <!-- Custom cursor -->
  <div class="cursor" id="cursor"></div>
  <div class="cursor-ring" id="cursorRing"></div>

  <!-- NAV -->
  <nav id="nav">
    <a class="nav-logo" href="#">MV Studio</a>
    <ul class="nav-links">
      <li><a href="#colecao">Coleção</a></li>
      <li><a href="#sobre">Sobre</a></li>
      <li><a href="#contato">Contato</a></li>
    </ul>
  </nav>

  <!-- HERO -->
  <section class="hero">
    <div class="hero-bg" id="heroBg"></div>
    <div class="hero-overlay"></div>
    <div class="hero-content">
      <p class="hero-label">Portfólio · Designer 3D · Coleção 2025</p>
      <h1 class="hero-title">Móveis<br><em>Versáteis</em></h1>
      <p class="hero-sub">
        Design inteligente para cada ambiente. Peças que unem função, 
        beleza e adaptabilidade — do quarto infantil à sala de jantar.
      </p>
      <a href="#colecao" class="hero-cta">Ver Coleção ↓</a>
    </div>
    <div class="hero-scroll">scroll</div>
  </section>

  <!-- ABOUT STRIP -->
  <section class="about-strip" id="sobre">
    <div class="about-text reveal">
      <h2>Versatilidade com<br><span>Personalidade</span></h2>
      <p>
        A coleção nasce da crença de que bons móveis devem acompanhar a vida real:
        adaptando-se a espaços diferentes, servindo a múltiplos propósitos e
        mantendo a beleza ao longo do tempo.
      </p>
      <p>
        Cada peça combina madeira natural, metal e acabamentos contemporâneos
        que conversam com qualquer estilo de decoração.
      </p>
    </div>
    <div class="stats reveal">
      <div class="stat-box">
        <div class="stat-num">5</div>
        <div class="stat-label">Ambientes</div>
      </div>
      <div class="stat-box">
        <div class="stat-num">12+</div>
        <div class="stat-label">Peças</div>
      </div>
      <div class="stat-box">
        <div class="stat-num">3</div>
        <div class="stat-label">Estilos</div>
      </div>
    </div>
  </section>

  <!-- GALLERY -->
  <div id="colecao">
    <div class="section-header reveal">
      <p class="section-tag">Coleção Completa</p>
      <h2 class="section-title">Cada ambiente,<br><span>um conceito</span></h2>
      <div class="section-rule"></div>
    </div>

    <!-- Row 1 -->
    <div class="gallery gallery-row-1">
      <div class="gallery-item tall reveal">
        <img src="images/moveis_versateis_estante_cantina_1.jpg" alt="Estante Cantina" loading="lazy" />
        <div class="overlay"></div>
        <div class="item-info">
          <p class="item-tag">Cantina · Cozinha</p>
          <h3 class="item-title">Estante Cantina</h3>
          <p class="item-desc">Tampo em madeira natural e estrutura metálica. Prateleiras abertas para organização com charme.</p>
        </div>
      </div>
      <div class="gallery-item square reveal">
        <img src="images/moveis_versateis_estante_cantina_2.jpg" alt="Quarto Infantil" loading="lazy" />
        <div class="overlay"></div>
        <div class="item-info">
          <p class="item-tag">Quarto Infantil</p>
          <h3 class="item-title">Estante Lúdica</h3>
          <p class="item-desc">Cestos coloridos e objetos criativos transformam a peça num focal point do quarto.</p>
        </div>
      </div>
    </div>

    <!-- Row 2 -->
    <div class="gallery gallery-row-2" style="margin-top: -1.5px;">
      <div class="gallery-item square reveal">
        <img src="images/moveis_versateis_estante_cantina_3.jpg" alt="Home Office" loading="lazy" />
        <div class="overlay"></div>
        <div class="item-info">
          <p class="item-tag">Home Office · Sala</p>
          <h3 class="item-title">Verde Urbano</h3>
          <p class="item-desc">Prateleiras metálicas e plantas criam um jardim vertical funcional em qualquer canto.</p>
        </div>
      </div>
      <div class="gallery-item wide reveal">
        <img src="images/moveis_versateis_dicas_1.jpg" alt="Aparador Nórdico" loading="lazy" />
        <div class="overlay"></div>
        <div class="item-info">
          <p class="item-tag">Sala de Jantar · Hall</p>
          <h3 class="item-title">Aparador Nórdico</h3>
          <p class="item-desc">Base em madeira escura e portas brancas. Estilo escandinavo com alma brasileira.</p>
        </div>
      </div>
    </div>
  </div>

  <!-- FULL-WIDTH FEATURE -->
  <div class="feature-full reveal">
    <img src="images/moveis_versateis_estante_sala_de_jantar.jpg" alt="Sala de Jantar Industrial" />
    <div class="feature-caption">
      <div class="gold-rule"></div>
      <h3>Conjunto Sala de Jantar</h3>
      <p>
        Mesa, cadeiras e estante em metal preto formam uma composição 
        industrial refinada. O aparador em chevron adiciona calor ao conjunto,
        criando um ambiente completo e intencional.
      </p>
    </div>
  </div>

  <!-- CONTACT -->
  <section class="contact" id="contato">
    <h2 class="reveal">Vamos criar<br><em>juntos?</em></h2>
    <p class="reveal">
      Estou disponível para projetos de design 3D, visualização de ambientes e 
      desenvolvimento de coleções. Entre em contato para conversarmos.
    </p>
    <a href="mailto:seuemail@email.com" class="contact-btn reveal">Entrar em Contato</a>
  </section>

  <!-- FOOTER -->
  <footer>
    <span class="logo">MV Studio</span>
    <p>Portfólio Designer 3D · Coleção Móveis Versáteis 2025</p>
  </footer>

  <script>
    // Custom cursor
    const cursor = document.getElementById('cursor');
    const ring   = document.getElementById('cursorRing');
    document.addEventListener('mousemove', e => {
      cursor.style.left = e.clientX + 'px';
      cursor.style.top  = e.clientY + 'px';
      ring.style.left   = e.clientX + 'px';
      ring.style.top    = e.clientY + 'px';
    });

    // Nav scroll style
    const nav = document.getElementById('nav');
    window.addEventListener('scroll', () => {
      nav.classList.toggle('scrolled', window.scrollY > 60);
    });

    // Hero bg zoom on load
    window.addEventListener('load', () => {
      document.getElementById('heroBg').classList.add('loaded');
    });

    // Scroll reveal
    const reveals = document.querySelectorAll('.reveal');
    const obs = new IntersectionObserver(entries => {
      entries.forEach(e => {
        if (e.isIntersecting) {
          e.target.classList.add('visible');
          obs.unobserve(e.target);
        }
      });
    }, { threshold: 0.12 });
    reveals.forEach(el => obs.observe(el));
  </script>
</body>
</html>


