<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Votre séjour à Issy-les-Moulineaux</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;500;600&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --gold: #C4A46B;
    --gold-light: #E8D5A8;
    --gold-dark: #8B6F3A;
    --ink: #1A1814;
    --ink-soft: #3D3A34;
    --stone: #F4F1EB;
    --stone-mid: #E8E3D9;
    --stone-dark: #D4CEC0;
    --white: #FDFCF9;
    --text-muted: #7A756A;
    --radius: 2px;
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--stone);
    color: var(--ink);
    font-size: 15px;
    line-height: 1.6;
    font-weight: 300;
    -webkit-font-smoothing: antialiased;
  }

  /* HERO */
  .hero {
    background: var(--ink);
    color: var(--white);
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 3rem 2rem;
    position: relative;
    overflow: hidden;
  }

  .hero::before {
    content: '';
    position: absolute;
    inset: 0;
    background: 
      radial-gradient(ellipse 60% 50% at 20% 80%, rgba(196,164,107,0.12) 0%, transparent 60%),
      radial-gradient(ellipse 50% 40% at 80% 20%, rgba(196,164,107,0.08) 0%, transparent 60%);
  }

  .hero-eyebrow {
    font-family: 'DM Sans', sans-serif;
    font-weight: 300;
    font-size: 11px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1.5rem;
    position: relative;
  }

  .hero-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2.8rem, 8vw, 5rem);
    font-weight: 300;
    line-height: 1.1;
    letter-spacing: -0.01em;
    margin-bottom: 0.5rem;
    position: relative;
  }

  .hero-title span {
    color: var(--gold);
    font-style: italic;
  }

  .hero-sub {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(1.1rem, 3vw, 1.5rem);
    font-weight: 300;
    color: rgba(253,252,249,0.5);
    margin-bottom: 2.5rem;
    letter-spacing: 0.05em;
    position: relative;
  }

  .hero-address {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: rgba(196,164,107,0.12);
    border: 1px solid rgba(196,164,107,0.25);
    border-radius: 100px;
    padding: 8px 20px;
    font-size: 13px;
    color: var(--gold-light);
    letter-spacing: 0.08em;
    position: relative;
    margin-bottom: 3rem;
  }

  .hero-address svg { flex-shrink: 0; }

  .hero-nav {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 10px;
    position: relative;
  }

  .nav-pill {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.12);
    border-radius: 100px;
    padding: 8px 18px;
    font-size: 12px;
    color: rgba(253,252,249,0.7);
    text-decoration: none;
    letter-spacing: 0.06em;
    transition: all 0.25s ease;
    cursor: pointer;
  }

  .nav-pill:hover {
    background: rgba(196,164,107,0.15);
    border-color: rgba(196,164,107,0.4);
    color: var(--gold-light);
  }

  /* SECTIONS */
  .section {
    padding: 4rem 1.5rem;
    max-width: 680px;
    margin: 0 auto;
  }

  .section-label {
    font-size: 10px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--gold);
    font-weight: 400;
    margin-bottom: 0.5rem;
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .section-label::after {
    content: '';
    flex: 1;
    max-width: 40px;
    height: 1px;
    background: var(--gold);
    opacity: 0.4;
  }

  .section-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(1.8rem, 5vw, 2.6rem);
    font-weight: 400;
    line-height: 1.15;
    margin-bottom: 0.5rem;
    color: var(--ink);
  }

  .section-intro {
    color: var(--text-muted);
    font-size: 14px;
    margin-bottom: 2rem;
    line-height: 1.7;
  }

  /* DIVIDER */
  .divider {
    border: none;
    border-top: 1px solid var(--stone-dark);
    margin: 0;
  }

  /* PLACE CARDS */
  .place-list { display: flex; flex-direction: column; gap: 1px; }

  .place-card {
    background: var(--white);
    padding: 1.25rem 1.5rem;
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 8px;
    align-items: start;
    text-decoration: none;
    color: inherit;
    transition: background 0.2s ease;
    border-left: 2px solid transparent;
  }

  .place-card:hover {
    background: var(--stone-mid);
    border-left-color: var(--gold);
  }

  .place-card:first-child { border-radius: 2px 2px 0 0; }
  .place-card:last-child { border-radius: 0 0 2px 2px; }

  .place-name {
    font-weight: 500;
    font-size: 14px;
    margin-bottom: 2px;
    color: var(--ink);
  }

  .place-desc {
    font-size: 12.5px;
    color: var(--text-muted);
    line-height: 1.5;
  }

  .place-tag {
    font-size: 10.5px;
    letter-spacing: 0.06em;
    padding: 3px 9px;
    border-radius: 100px;
    background: var(--stone);
    color: var(--text-muted);
    white-space: nowrap;
    height: fit-content;
    font-weight: 400;
  }

  .place-tag.resto { background: #FEF3E2; color: #92601A; }
  .place-tag.cafe { background: #F0EBE3; color: #6B5240; }
  .place-tag.musee { background: #E8F0F8; color: #2B5580; }
  .place-tag.sport { background: #E8F5ED; color: #1E6B3A; }
  .place-tag.parc { background: #EBF5E8; color: #2A6B1E; }

  /* TRANSPORT GRID */
  .transport-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 10px;
  }

  .transport-card {
    background: var(--white);
    border-radius: 2px;
    padding: 1.2rem;
    border-left: 3px solid transparent;
  }

  .transport-card.metro { border-left-color: #006e92; }
  .transport-card.tram  { border-left-color: #82be00; }
  .transport-card.rer   { border-left-color: #d52b1e; }
  .transport-card.bus   { border-left-color: #f5a623; }
  .transport-card.velo  { border-left-color: #78b428; }

  .transport-mode {
    font-size: 10px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-bottom: 4px;
    font-weight: 400;
  }

  .transport-name {
    font-weight: 500;
    font-size: 14px;
    margin-bottom: 4px;
  }

  .transport-detail {
    font-size: 12px;
    color: var(--text-muted);
    line-height: 1.5;
  }

  /* BADGE PILLS */
  .badge {
    display: inline-block;
    font-size: 10px;
    letter-spacing: 0.08em;
    padding: 2px 8px;
    border-radius: 100px;
    font-weight: 400;
    margin-top: 4px;
  }
  .badge-m12 { background: #d4edf5; color: #00557a; }
  .badge-t2  { background: #e7f3d0; color: #4a7800; }
  .badge-rer { background: #fde8e8; color: #8c1a1a; }

  /* NEWSLETTER */
  .newsletter-section {
    background: var(--ink);
    padding: 4rem 2rem;
    text-align: center;
  }

  .newsletter-inner {
    max-width: 480px;
    margin: 0 auto;
  }

  .newsletter-eyebrow {
    font-size: 10px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1rem;
  }

  .newsletter-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2rem;
    font-weight: 400;
    color: var(--white);
    line-height: 1.2;
    margin-bottom: 0.75rem;
  }

  .newsletter-sub {
    font-size: 13.5px;
    color: rgba(253,252,249,0.5);
    margin-bottom: 2rem;
    line-height: 1.7;
  }

  .newsletter-form {
    display: flex;
    flex-direction: column;
    gap: 10px;
    max-width: 380px;
    margin: 0 auto;
  }

  .newsletter-input {
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.15);
    border-radius: 2px;
    padding: 14px 18px;
    color: var(--white);
    font-family: 'DM Sans', sans-serif;
    font-size: 14px;
    font-weight: 300;
    outline: none;
    transition: border-color 0.2s;
  }

  .newsletter-input::placeholder { color: rgba(255,255,255,0.3); }

  .newsletter-input:focus {
    border-color: rgba(196,164,107,0.5);
    background: rgba(196,164,107,0.06);
  }

  .newsletter-btn {
    background: var(--gold);
    color: var(--ink);
    border: none;
    border-radius: 2px;
    padding: 14px 24px;
    font-family: 'DM Sans', sans-serif;
    font-size: 13px;
    font-weight: 500;
    letter-spacing: 0.08em;
    cursor: pointer;
    transition: background 0.2s, transform 0.1s;
  }

  .newsletter-btn:hover { background: var(--gold-light); }
  .newsletter-btn:active { transform: scale(0.98); }

  .newsletter-legal {
    font-size: 11px;
    color: rgba(255,255,255,0.25);
    margin-top: 1rem;
    line-height: 1.5;
  }

  .newsletter-success {
    display: none;
    background: rgba(196,164,107,0.12);
    border: 1px solid rgba(196,164,107,0.3);
    border-radius: 2px;
    padding: 1.2rem;
    color: var(--gold-light);
    font-size: 14px;
    text-align: center;
  }

  /* FOOTER */
  footer {
    background: var(--ink);
    border-top: 1px solid rgba(255,255,255,0.06);
    padding: 1.5rem 2rem;
    text-align: center;
    font-size: 11px;
    color: rgba(255,255,255,0.2);
    letter-spacing: 0.08em;
  }

  /* QR SECTION */
  .qr-section {
    background: var(--white);
    padding: 3rem 2rem;
    text-align: center;
    border-top: 1px solid var(--stone-dark);
  }

  .qr-inner { max-width: 400px; margin: 0 auto; }
  
  .qr-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.4rem;
    font-weight: 400;
    margin-bottom: 0.5rem;
    color: var(--ink);
  }

  .qr-desc {
    font-size: 12.5px;
    color: var(--text-muted);
    margin-bottom: 1.5rem;
    line-height: 1.6;
  }

  #qr-canvas {
    border: 1px solid var(--stone-dark);
    border-radius: 4px;
    padding: 12px;
    background: white;
    display: inline-block;
  }

  .qr-url {
    margin-top: 1rem;
    font-size: 11px;
    color: var(--text-muted);
    word-break: break-all;
    background: var(--stone);
    padding: 8px 12px;
    border-radius: 2px;
  }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(18px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .animate-in {
    animation: fadeUp 0.5s ease forwards;
    opacity: 0;
  }

  .animate-in:nth-child(1) { animation-delay: 0.1s; }
  .animate-in:nth-child(2) { animation-delay: 0.2s; }
  .animate-in:nth-child(3) { animation-delay: 0.3s; }
  .animate-in:nth-child(4) { animation-delay: 0.4s; }
  .animate-in:nth-child(5) { animation-delay: 0.5s; }

  @media (max-width: 480px) {
    .transport-grid { grid-template-columns: 1fr; }
    .section { padding: 3rem 1.25rem; }
  }
</style>
</head>
<body>

<!-- HERO -->
<section class="hero">
  <p class="hero-eyebrow">Guide du quartier</p>
  <h1 class="hero-title">Issy-les-<span>Moulineaux</span></h1>
  <p class="hero-sub">Votre séjour, mode d'emploi</p>
  <div class="hero-address">
    <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>
    30 rue Benoît Malon · 92130 Issy-les-Moulineaux
  </div>
  <nav class="hero-nav">
    <a class="nav-pill" href="#adresses">Bonnes adresses</a>
    <a class="nav-pill" href="#culture">Culture</a>
    <a class="nav-pill" href="#transports">Transports</a>
    <a class="nav-pill" href="#sport">Sport & nature</a>
    <a class="nav-pill" href="#alentours">Aux alentours</a>
  </nav>
</section>

<!-- BONNES ADRESSES -->
<div id="adresses"></div>
<section class="section">
  <p class="section-label">Gastronomie</p>
  <h2 class="section-title">Bonnes adresses</h2>
  <p class="section-intro">Restaurants et cafés à découvrir à proximité de l'appartement.</p>

  <div class="place-list">
    <div class="place-card animate-in">
      <div>
        <p class="place-name">River Café</p>
        <p class="place-desc">Péniche amarrée sur les quais de Seine. Cuisine raffinée dans un cadre unique au bord de l'eau, avec terrasse avant idéale l'été.</p>
      </div>
      <span class="place-tag resto">Restaurant</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Zico</p>
        <p class="place-desc">Noté 9,4 sur TheFork, l'une des tables les plus appréciées d'Issy. À réserver.</p>
      </div>
      <span class="place-tag resto">Restaurant</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">La Locandina di Napoli</p>
        <p class="place-desc">Cuisine italienne maison, produits frais. Terrasse agréable, parfait pour un dîner entre amis.</p>
      </div>
      <span class="place-tag resto">Italien</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">L'Instant</p>
        <p class="place-desc">Brasserie française avec plats maison et produits frais. Idéal pour un after-work ou un déjeuner convivial.</p>
      </div>
      <span class="place-tag resto">Brasserie</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Daso</p>
        <p class="place-desc">Noté 9,3 — espace privatisable, cuisine soignée. L'une des adresses montantes de la ville.</p>
      </div>
      <span class="place-tag resto">Restaurant</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Triporteur Café</p>
        <p class="place-desc">Cantine de quartier à l'ambiance village. Terrasse agréable, plats simples et gourmands.</p>
      </div>
      <span class="place-tag cafe">Café</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Columbus Café & Co</p>
        <p class="place-desc">Café incontournable pour une pause, au cœur du quartier. Petits-déjeuners et déjeuners légers.</p>
      </div>
      <span class="place-tag cafe">Café</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Promenade Cœur de Ville</p>
        <p class="place-desc">Centre commercial de proximité avec restauration variée : Amorino, Poke House, KANKYZ Bar… Ouvert 7j/7 jusqu'à 23h.</p>
      </div>
      <span class="place-tag cafe">Centre commercial</span>
    </div>
  </div>
</section>

<hr class="divider">

<!-- CULTURE & MUSÉES -->
<div id="culture"></div>
<section class="section">
  <p class="section-label">Culture</p>
  <h2 class="section-title">Musées & lieux à visiter</h2>
  <p class="section-intro">Un patrimoine surprenant aux portes de Paris.</p>

  <div class="place-list">
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Musée Français de la Carte à Jouer</p>
        <p class="place-desc">Unique en France. Installé dans un bâtiment relié à l'ancien château des princes de Conti, il retrace l'histoire du jeu de cartes du XVe siècle à nos jours. Visites guidées et animations régulières.</p>
      </div>
      <span class="place-tag musee">Musée</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Parc de l'Île Saint-Germain</p>
        <p class="place-desc">21 hectares de verdure en bord de Seine. Jardins thématiques, pelouses, sculpture monumentale « La Tour aux Figures ». Parfait pour une promenade ou une sortie vélo.</p>
      </div>
      <span class="place-tag parc">Parc</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Parc Henri Barbusse</p>
        <p class="place-desc">Vestige du domaine des princes de Conti. Aires de jeux, tables de ping-pong, ferme pédagogique et skate-park.</p>
      </div>
      <span class="place-tag parc">Parc</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Espace Andrée Chedid</p>
        <p class="place-desc">Lieu polyculturel municipal : expositions, spectacles, événements. Programme sur issy.com.</p>
      </div>
      <span class="place-tag musee">Culture</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Quais de Seine & La Passerelle</p>
        <p class="place-desc">Le long du quai Stalingrad, adresses design au bord de l'eau dans un quartier en pleine renaissance urbaine.</p>
      </div>
      <span class="place-tag parc">Promenade</span>
    </div>
  </div>
</section>

<hr class="divider">

<!-- TRANSPORTS -->
<div id="transports"></div>
<section class="section">
  <p class="section-label">Mobilité</p>
  <h2 class="section-title">Transports en commun</h2>
  <p class="section-intro">Issy est excellemment desservie. Paris centre est à moins de 20 minutes.</p>

  <div class="transport-grid">
    <div class="transport-card metro">
      <p class="transport-mode">Métro</p>
      <p class="transport-name">Ligne 12</p>
      <p class="transport-detail">Terminus Mairie d'Issy · Direction Aubervilliers / Saint-Denis<br>Accès direct Montparnasse, Concorde, Madeleine</p>
      <span class="badge badge-m12">M12</span>
    </div>
    <div class="transport-card tram">
      <p class="transport-mode">Tramway</p>
      <p class="transport-name">T2</p>
      <p class="transport-detail">Issy-Val-de-Seine ↔ La Défense<br>Stations : Les Moulineaux · J.-H. Lartigue · Gare d'Issy</p>
      <span class="badge badge-t2">T2</span>
    </div>
    <div class="transport-card rer">
      <p class="transport-mode">RER</p>
      <p class="transport-name">RER C</p>
      <p class="transport-detail">Gare d'Issy · Accès direct Paris Saint-Michel, Invalides, Austerlitz</p>
      <span class="badge badge-rer">RER C</span>
    </div>
    <div class="transport-card bus">
      <p class="transport-mode">Bus</p>
      <p class="transport-name">Lignes 39, 169, 189, TUVIM</p>
      <p class="transport-detail">Bus 39 : connexion Montparnasse. TUVIM : navette intra-ville de 7h à 21h45, toutes les 30 min.</p>
    </div>
    <div class="transport-card velo">
      <p class="transport-mode">Vélo</p>
      <p class="transport-name">Vélib' & Véligo</p>
      <p class="transport-detail">11 stations Vélib' dans la ville, dont une près du métro Corentin Celton. Location VAE longue durée avec Véligo.</p>
    </div>
    <div class="transport-card bus">
      <p class="transport-mode">Scooter & auto</p>
      <p class="transport-name">Cityscoot · Free2Move</p>
      <p class="transport-detail">Autopartage et scooters électriques en libre-service. Free2Move à partir de 0,32 €/min.</p>
    </div>
  </div>
</section>

<hr class="divider">

<!-- SPORT & NATURE -->
<div id="sport"></div>
<section class="section">
  <p class="section-label">Bien-être</p>
  <h2 class="section-title">Sport & équipements</h2>
  <p class="section-intro">Issy offre l'un des parcs sportifs les plus complets de la banlieue parisienne.</p>

  <div class="place-list">
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Piscine Aquazena</p>
        <p class="place-desc">Promenade du Verger · Bassins sportifs, espace fitness & cardio, spa avec solarium intérieur et extérieur. La piscine phare d'Issy.</p>
      </div>
      <span class="place-tag sport">Piscine / Spa</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Piscine Alfred Sevestre</p>
        <p class="place-desc">70 boulevard Gallieni · Bassins sportifs et d'apprentissage, espace bien-être avec sauna et hammam, activités fitness.</p>
      </div>
      <span class="place-tag sport">Piscine</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Cité des Sports</p>
        <p class="place-desc">92 rue du Gv. Gén. Eboué · Piste d'athlétisme, terrains de football, squash, pickleball, centre sport santé. Accès sous conditions.</p>
      </div>
      <span class="place-tag sport">Multi-sports</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Palais des Sports R. Charpentier</p>
        <p class="place-desc">4/6 bd des Frères Voisin · Salles omnisports, tir à l'arc, football synthétique. Accueille de nombreuses disciplines.</p>
      </div>
      <span class="place-tag sport">Gymnase</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Skatepark (Impasse des 4 Vents)</p>
        <p class="place-desc">600 m² dédiés aux sports urbains. Accès libre. City Stades également disponibles dans plusieurs quartiers.</p>
      </div>
      <span class="place-tag sport">Skate / Urbain</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Poney Club de l'Île Saint-Germain</p>
        <p class="place-desc">170 quai de Stalingrad · Initiation et pratique équestre dès 2 ans, en bord de Seine.</p>
      </div>
      <span class="place-tag parc">Équitation</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Boulodrome d'Issy</p>
        <p class="place-desc">9 rue Rabelais · 24 pistes de pétanque et club house. Ambiance conviviale garantie.</p>
      </div>
      <span class="place-tag sport">Pétanque</span>
    </div>
  </div>
</section>

<hr class="divider">

<!-- AUX ALENTOURS -->
<div id="alentours"></div>
<section class="section">
  <p class="section-label">Escapades</p>
  <h2 class="section-title">Aux alentours</h2>
  <p class="section-intro">Issy est aux portes de Paris et de plusieurs villes d'intérêt.</p>

  <div class="place-list">
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Paris (15e & 7e arr.)</p>
        <p class="place-desc">Porte de Versailles, Tour Eiffel, Champ-de-Mars, Invalides. Accessibles en 15 min par la ligne 12 ou le RER C.</p>
      </div>
      <span class="place-tag musee">Paris</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Versailles</p>
        <p class="place-desc">Château et jardins à 30 min en RER C depuis la gare d'Issy. La plus belle promenade royale d'Île-de-France.</p>
      </div>
      <span class="place-tag musee">Excursion</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Boulogne-Billancourt</p>
        <p class="place-desc">À 2,5 km · Musée Maillol, Fondation Louis Vuitton à proximité, bords de Seine animés. Quartier tendance.</p>
      </div>
      <span class="place-tag parc">Voisin</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Parc de Saint-Cloud</p>
        <p class="place-desc">Immense domaine national de 460 ha avec vue panoramique sur Paris. Idéal pour le jogging ou les balades du week-end.</p>
      </div>
      <span class="place-tag parc">Parc</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">La Défense</p>
        <p class="place-desc">Accessible par le T2. Grande Arche, galeries, musées et restaurants. La vitrine architecturale de la région parisienne.</p>
      </div>
      <span class="place-tag musee">Culture & Business</span>
    </div>
    <div class="place-card animate-in">
      <div>
        <p class="place-name">Meudon & Bellevue</p>
        <p class="place-desc">Observatoire, forêt domaniale, vues imprenables sur la vallée de la Seine. À 15 min en train depuis la gare d'Issy.</p>
      </div>
      <span class="place-tag parc">Nature</span>
    </div>
  </div>
</section>

<!-- NEWSLETTER -->
<section class="newsletter-section">
  <div class="newsletter-inner">
    <p class="newsletter-eyebrow">Offres exclusives</p>
    <h2 class="newsletter-title">Restez informé de nos disponibilités</h2>
    <p class="newsletter-sub">Recevez en avant-première nos offres promotionnelles et les périodes de disponibilité pour réserver l'appartement au meilleur tarif.</p>

    <div class="newsletter-form" id="form-container">
      <input class="newsletter-input" type="text" id="nl-prenom" placeholder="Votre prénom" autocomplete="given-name">
      <input class="newsletter-input" type="email" id="nl-email" placeholder="Votre adresse e-mail" autocomplete="email">
      <button class="newsletter-btn" onclick="submitNewsletter()">
        Recevoir les offres →
      </button>
    </div>

    <div class="newsletter-success" id="nl-success">
      ✓ &nbsp; Merci ! Vous recevrez nos prochaines offres en priorité.
    </div>

    <p class="newsletter-legal">Vos données sont utilisées uniquement pour vous envoyer nos offres de location. Désinscription possible à tout moment.</p>
  </div>
</section>

<!-- QR CODE SECTION -->
<section class="qr-section">
  <div class="qr-inner">
    <h3 class="qr-title">Accès rapide par QR code</h3>
    <p class="qr-desc">Scannez pour ouvrir ce guide depuis votre smartphone, ou partagez le lien à vos prochains locataires.</p>
    <div id="qr-canvas"></div>
    <p class="qr-url" id="current-url"></p>
  </div>
</section>

<footer>
  © 2025 · Appartement Issy-les-Moulineaux · 30 rue Benoît Malon · 92130
</footer>

<!-- QR Code lib -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script>
  // Newsletter
  function submitNewsletter() {
    const prenom = document.getElementById('nl-prenom').value.trim();
    const email = document.getElementById('nl-email').value.trim();
    const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!email || !re.test(email)) {
      document.getElementById('nl-email').style.borderColor = 'rgba(220,80,80,0.5)';
      document.getElementById('nl-email').focus();
      return;
    }
    document.getElementById('form-container').style.display = 'none';
    document.getElementById('nl-success').style.display = 'block';
    // IRL: send to your backend here
    console.log('Lead:', prenom, email);
  }

  // QR Code
  const url = window.location.href;
  document.getElementById('current-url').textContent = url;
  new QRCode(document.getElementById('qr-canvas'), {
    text: url,
    width: 180,
    height: 180,
    colorDark: '#1A1814',
    colorLight: '#FFFFFF',
    correctLevel: QRCode.CorrectLevel.M
  });

  // Intersection observer for card animations
  const cards = document.querySelectorAll('.animate-in');
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.style.animationPlayState = 'running';
        obs.unobserve(e.target);
      }
    });
  }, { threshold: 0.1 });

  cards.forEach(c => {
    c.style.animationPlayState = 'paused';
    obs.observe(c);
  });
</script>
</body>
</html>
