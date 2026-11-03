<!DOCTYPE html>
<html lang="id">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Nifaru Bot Official Store - Sewa bot WhatsApp dengan fitur lengkap, harga murah, dan pelayanan terbaik dari Nita Dev's.">
  <meta name="theme-color" content="#16a34a">

  <title>NIFARU BOT | Nita Dev's Official Store</title>

  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">

  <style>
    :root {
      --main-gradient: linear-gradient(135deg, #065f46 0%, #16a34a 35%, #86efac 70%, #ffffff 100%);
      --button-gradient: linear-gradient(120deg, #047857, #22c55e, #bbf7d0);
      --bg-gradient: linear-gradient(160deg, #f0fdf4, #dcfce7, #ffffff, #bbf7d0);
      --card-bg: rgba(255, 255, 255, 0.92);
      --text-dark: #064e3b;
      --text-dim: #475569;
      --accent-green: #16a34a;
      --glow-green: rgba(34, 197, 94, 0.3);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: 'Poppins', sans-serif;
      background: var(--bg-gradient);
      background-attachment: fixed;
      color: var(--text-dark);
      padding-bottom: 100px;
      min-height: 100vh;
    }

    nav {
      background: rgba(255, 255, 255, 0.88);
      padding: 15px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 100;
      backdrop-filter: blur(15px);
      border-bottom: 1px solid rgba(22, 163, 74, 0.25);
      box-shadow: 0 4px 20px rgba(22, 163, 74, 0.08);
    }

    nav h1 {
      font-size: 21px;
      color: #047857;
      font-weight: 800;
      display: flex;
      align-items: center;
      gap: 9px;
    }

    nav h1 i {
      color: #16a34a;
      font-size: 23px;
    }

    .store-badge {
      font-size: 11px;
      background: var(--button-gradient);
      color: white;
      padding: 7px 13px;
      border-radius: 40px;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 3px 12px var(--glow-green);
    }

    .hero {
      background: linear-gradient(145deg, #064e3b, #059669, #4ade80, #dcfce7);
      border-radius: 30px;
      margin: 20px auto 28px;
      padding: 28px 24px;
      position: relative;
      overflow: hidden;
      border: 2px solid rgba(255, 255, 255, 0.65);
      box-shadow: 0 15px 35px rgba(5, 150, 105, 0.25);
      max-width: 440px;
      color: white;
    }

    .hero::before {
      content: '';
      position: absolute;
      top: -90px;
      right: -90px;
      width: 260px;
      height: 260px;
      background: radial-gradient(circle, rgba(255,255,255,0.35), transparent 70%);
      border-radius: 50%;
    }

    .hero-profile {
      display: flex;
      align-items: center;
      gap: 17px;
      margin-bottom: 22px;
      position: relative;
      z-index: 2;
    }

    .avatar-frame {
      background: linear-gradient(135deg, #ffffff, #86efac, #16a34a);
      padding: 4px;
      border-radius: 50%;
      flex-shrink: 0;
      animation: pulseGlow 2.5s infinite;
    }

    .avatar {
      width: 78px;
      height: 78px;
      background: #dcfce7;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .avatar img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 50%;
    }

    @keyframes pulseGlow {
      0% {
        box-shadow: 0 0 0 0 rgba(255,255,255,0.5);
      }

      70% {
        box-shadow: 0 0 0 10px rgba(255,255,255,0);
      }

      100% {
        box-shadow: 0 0 0 0 rgba(255,255,255,0);
      }
    }

    .hero-name h2 {
      font-size: 25px;
      font-weight: 800;
      color: white;
      letter-spacing: -0.5px;
      text-shadow: 0 2px 8px rgba(0,0,0,0.12);
    }

    .developer {
      font-size: 13px;
      color: #ecfdf5;
      font-weight: 600;
      margin-bottom: 9px;
      letter-spacing: 1px;
    }

    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: rgba(255,255,255,0.2);
      padding: 5px 12px;
      border-radius: 30px;
      font-size: 10px;
      font-weight: 600;
      color: white;
      border: 1px solid rgba(255,255,255,0.5);
    }

    .hero-desc {
      position: relative;
      z-index: 2;
    }

    .hero-desc p {
      color: #f0fdf4;
      line-height: 1.8;
      font-size: 13px;
      margin-bottom: 20px;
      font-weight: 500;
    }

    .hero-stats {
      display: flex;
      gap: 9px;
      flex-wrap: wrap;
    }

    .stat-item {
      display: flex;
      align-items: center;
      gap: 7px;
      font-size: 11px;
      background: rgba(255,255,255,0.17);
      padding: 8px 12px;
      border-radius: 30px;
      border: 1px solid rgba(255,255,255,0.2);
    }

    .stat-item i {
      color: #ffffff;
    }

    .stat-item span {
      color: #ffffff;
      font-weight: 800;
    }

    .container {
      padding: 0 18px;
      max-width: 480px;
      margin: 0 auto;
    }

    .promo-box {
      background: linear-gradient(125deg, #ffffff, #dcfce7, #bbf7d0);
      padding: 22px 18px;
      border-radius: 25px;
      margin-bottom: 28px;
      border: 1px solid #86efac;
      display: flex;
      align-items: center;
      gap: 14px;
      box-shadow: 0 8px 25px rgba(22,163,74,0.12);
    }

    .promo-box i {
      font-size: 28px;
      color: #16a34a;
      filter: drop-shadow(0 0 5px rgba(34,197,94,0.3));
    }

    .promo-box p {
      font-size: 12px;
      line-height: 1.7;
      color: #166534;
      font-weight: 500;
      flex: 1;
    }

    .promo-box strong {
      color: #047857;
      font-weight: 800;
    }

    .section-title {
      color: #047857;
      font-size: 14px;
      font-weight: 800;
      margin: 30px 0 15px;
      text-transform: uppercase;
      letter-spacing: 1px;
      border-left: 4px solid #22c55e;
      padding-left: 12px;
      display: flex;
      align-items: center;
      gap: 9px;
    }

    .section-title i {
      color: #16a34a;
      font-size: 17px;
    }

    .advantage-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-bottom: 15px;
    }

    .adv-item {
      background: linear-gradient(135deg, #ffffff, #f0fdf4, #dcfce7);
      padding: 17px 9px;
      border-radius: 18px;
      text-align: center;
      font-size: 11px;
      font-weight: 600;
      border: 1px solid #bbf7d0;
      color: #166534;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      box-shadow: 0 5px 15px rgba(22,163,74,0.07);
    }

    .adv-item i {
      font-size: 16px;
      color: #16a34a;
    }

    .card {
      background: var(--card-bg);
      border-radius: 25px;
      padding: 21px;
      margin-bottom: 19px;
      border: 1px solid #bbf7d0;
      position: relative;
      overflow: hidden;
      transition: 0.2s ease;
      box-shadow: 0 8px 22px rgba(5,150,105,0.1);
    }

    .card::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 5px;
      height: 100%;
      background: linear-gradient(to bottom, #047857, #22c55e, #bbf7d0);
    }

    .card-title {
      font-size: 16px;
      font-weight: 800;
      color: #047857;
      margin-bottom: 8px;
      display: flex;
      align-items: center;
      gap: 9px;
    }

    .card-title i {
      font-size: 18px;
      color: #22c55e;
    }

    .card-price {
      font-size: 27px;
      font-weight: 800;
      color: #064e3b;
      margin-bottom: 13px;
      display: flex;
      align-items: baseline;
      gap: 6px;
      flex-wrap: wrap;
    }

    .card-price span {
      font-size: 12px;
      color: #64748b;
      font-weight: 500;
    }

    .features {
      list-style: none;
      padding: 0;
      margin: 0 0 19px 0;
    }

    .features li {
      font-size: 12px;
      margin-bottom: 10px;
      color: #475569;
      display: flex;
      align-items: center;
      gap: 10px;
      line-height: 1.5;
    }

    .features li i {
      width: 20px;
      font-size: 13px;
      color: #16a34a;
      text-align: center;
      flex-shrink: 0;
    }

    .btn-buy {
      width: 100%;
      padding: 15px;
      border-radius: 40px;
      border: 1px solid #86efac;
      background: var(--button-gradient);
      color: #ffffff;
      font-weight: 800;
      font-size: 13px;
      cursor: pointer;
      transition: 0.2s;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 9px;
      letter-spacing: 0.5px;
      font-family: 'Poppins', sans-serif;
      text-decoration: none;
      box-shadow: 0 6px 16px rgba(22,163,74,0.22);
    }

    .btn-buy i {
      font-size: 17px;
    }

    .btn-buy:active {
      transform: scale(0.97);
    }

    .card:active {
      transform: scale(0.99);
    }

    .card[data-vip="true"] {
      border: 2px solid #22c55e;
      background: linear-gradient(135deg, #ffffff, #ecfdf5);
      box-shadow: 0 0 20px rgba(34,197,94,0.18);
    }

    .vip-badge {
      background: linear-gradient(120deg, #047857, #22c55e);
      color: white;
      font-size: 10px;
      font-weight: 800;
      padding: 5px 11px;
      border-radius: 20px;
      display: inline-block;
      margin-bottom: 12px;
    }

    .contact-box {
      background: linear-gradient(135deg, #065f46, #16a34a, #86efac);
      border-radius: 25px;
      padding: 25px 20px;
      text-align: center;
      color: white;
      margin-top: 30px;
      box-shadow: 0 10px 25px rgba(22,163,74,0.2);
    }

    .contact-box h3 {
      font-size: 19px;
      margin-bottom: 10px;
      font-weight: 800;
    }

    .contact-box p {
      font-size: 12px;
      line-height: 1.7;
      margin-bottom: 18px;
    }

    .contact-btn {
      background: white;
      color: #047857;
      padding: 13px;
      border-radius: 30px;
      text-decoration: none;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 9px;
      font-size: 13px;
      font-weight: 800;
      transition: 0.2s;
    }

    .contact-btn:active {
      transform: scale(0.97);
    }

    footer {
      text-align: center;
      padding: 17px 20px;
      font-size: 11px;
      color: #047857;
      background: rgba(255,255,255,0.94);
      backdrop-filter: blur(10px);
      position: fixed;
      bottom: 0;
      width: 100%;
      border-top: 1px solid #bbf7d0;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 9px;
      z-index: 99;
      font-weight: 600;
    }

    footer i {
      color: #16a34a;
    }

    @media (max-width: 450px) {
      .container {
        padding: 0 16px;
      }

      .hero {
        margin: 16px 16px 24px;
        padding: 22px 18px;
      }

      .hero-name h2 {
        font-size: 22px;
      }

      .avatar {
        width: 72px;
        height: 72px;
      }

      .adv-item {
        font-size: 10px;
        padding: 13px 7px;
      }

      .card-price {
        font-size: 25px;
      }

      .hero-stats {
        gap: 7px;
      }

      .stat-item {
        font-size: 10px;
        padding: 6px 10px;
      }
    }
  </style>
</head>

<body>

  <!-- NAVBAR -->
  <nav>
    <h1>
      <i class="fas fa-robot"></i>
      NIFARU BOT
    </h1>

    <div class="store-badge">
      <i class="fas fa-store"></i>
      STORE
    </div>
  </nav>

  <!-- PROFILE -->
  <div class="hero">

    <div class="hero-profile">

      <div class="avatar-frame">
        <div class="avatar">
          <img src="https://ai-bot-ashy-pi.vercel.app/ai-bot.jpg" alt="Nifaru Bot Profile">
        </div>
      </div>

      <div class="hero-name">
        <h2>NIFARU BOT</h2>

        <div class="developer">
          ✦ Nita Dev's ✦
        </div>

        <div class="hero-badge">
          <i class="fas fa-check-circle"></i>
          Official Creator
        </div>
      </div>

    </div>

    <div class="hero-desc">

      <p>
        <i class="fas fa-quote-left" style="color:#dcfce7; margin-right:6px;"></i>

        Hai! Selamat datang di
        <strong>NIFARU BOT</strong>,
        layanan bot WhatsApp yang dikelola oleh
        <strong>Nita Dev's</strong>.

        Hadir dengan berbagai fitur menarik,
        mulai dari management group,
        downloader, game, sticker,
        hingga fitur premium lainnya.

        Yuk, buat grup WhatsApp kamu
        jadi lebih seru bersama Nifaru Bot!
      </p>

      <div class="hero-stats">

        <div class="stat-item">
          <i class="fas fa-bolt"></i>
          <span>Fast</span> Respon
        </div>

        <div class="stat-item">
          <i class="fas fa-clock"></i>
          <span>24/7</span> Ready
        </div>

        <div class="stat-item">
          <i class="fas fa-shield-alt"></i>
          <span>Free</span> Garansi
        </div>

      </div>
    </div>
  </div>

  <div class="container">

    <!-- PROMOSI -->
    <div class="promo-box">

      <i class="fas fa-gift"></i>

      <p>
        <strong>Grup WhatsApp kamu sepi?</strong>
        NIFARU BOT solusinya!

        Nikmati berbagai fitur seru,
        game bersama teman,
        downloader, dan management group.

        Harga ramah di kantong,
        pelayanan fast respon,
        serta bot ready 24 jam!
      </p>

    </div>

    <!-- KELEBIHAN -->
    <div class="section-title">
      <i class="fas fa-bolt"></i>
      Kelebihan Nifaru Bot
    </div>

    <div class="advantage-grid">

      <div class="adv-item">
        <i class="fas fa-users-gear"></i>
        Group Management
      </div>

      <div class="adv-item">
        <i class="fas fa-download"></i>
        All Downloader
      </div>

      <div class="adv-item">
        <i class="fas fa-brain"></i>
        Smart AI
      </div>

      <div class="adv-item">
        <i class="fas fa-gamepad"></i>
        Game With Friends
      </div>

      <div class="adv-item">
        <i class="fas fa-palette"></i>
        Canvas & Sticker
      </div>

      <div class="adv-item">
        <i class="fas fa-dice-d6"></i>
        Menu Random
      </div>

      <div class="adv-item">
        <i class="fas fa-clock"></i>
        Ready 24 Jam
      </div>

      <div class="adv-item">
        <i class="fas fa-shield-alt"></i>
        Free Garansi
      </div>

    </div>

    <!-- DAFTAR HARGA -->
    <div class="section-title">
      <i class="fas fa-tags"></i>
      Daftar Harga Layanan
    </div>

    <!-- BASIC OFF GAME -->
    <div class="card">

      <div class="card-title">
        <i class="fas fa-shield-alt"></i>
        Basic Off-Game
      </div>

      <div class="card-price">
        Rp6.000
        <span>/ bulan</span>
      </div>

      <ul class="features">
        <li>
          <i class="fas fa-robot"></i>
          Management Group
        </li>

        <li>
          <i class="fas fa-bolt"></i>
          Fitur Fast & Respon Kilat
        </li>
      </ul>

      <a href="https://wa.me/628656024020?text=Halo%20Admin%20Nifaru%20Bot%2C%20saya%20ingin%20beli%20paket%20Basic%20Off-Game%20Rp6.000" class="btn-buy">
        <i class="fab fa-whatsapp"></i>
        BELI SEKARANG
      </a>

    </div>

    <!-- BASIC ON GAME -->
    <div class="card">

      <div class="card-title">
        <i class="fas fa-gamepad"></i>
        Basic On-Game
      </div>

      <div class="card-price">
        Rp10.000
        <span>/ bulan</span>
      </div>

      <ul class="features">
        <li>
          <i class="fas fa-user-plus"></i>
          Member Bebas Main Game
        </li>

        <li>
          <i class="fas fa-music"></i>
          Fitur Hiburan Lengkap & Seru
        </li>
      </ul>

      <a href="https://wa.me/628656024020?text=Halo%20Admin%20Nifaru%20Bot%2C%20saya%20ingin%20beli%20paket%20Basic%20On-Game%20Rp10.000" class="btn-buy">
        <i class="fab fa-whatsapp"></i>
        BELI SEKARANG
      </a>

    </div>

    <!-- STANDAR PACK -->
    <div class="card">

      <div class="card-title">
        <i class="fas fa-crown"></i>
        Standar Pack
      </div>

      <div class="card-price">
        Rp15.000
        <span>/ bulan</span>
      </div>

      <ul class="features">
        <li>
          <i class="fas fa-gem"></i>
          Free Premium Bagi Penyewa
        </li>

        <li>
          <i class="fas fa-layer-group"></i>
          Fitur Game + Group Lengkap
        </li>
      </ul>

      <a href="https://wa.me/628656024020?text=Halo%20Admin%20Nifaru%20Bot%2C%20saya%20ingin%20beli%20paket%20Standar%20Pack%20Rp15.000" class="btn-buy">
        <i class="fab fa-whatsapp"></i>
        BELI SEKARANG
      </a>

    </div>

    <!-- PREMIUM 3 ADMIN -->
    <div class="card">

      <div class="card-title">
        <i class="fas fa-user-tie"></i>
        Premium (3 Admin)
      </div>

      <div class="card-price">
        Rp25.000
        <span>/ bulan</span>
      </div>

      <ul class="features">
        <li>
          <i class="fas fa-comment-dots"></i>
          3 Admin Bebas Chat Bot di Private Chat
        </li>

        <li>
          <i class="fas fa-infinity"></i>
          Berbagai Fitur Menarik Dapat Diakses Member
        </li>
      </ul>

      <a href="https://wa.me/628656024020?text=Halo%20Admin%20Nifaru%20Bot%2C%20saya%20ingin%20beli%20paket%20Premium%203%20Admin%20Rp25.000" class="btn-buy">
        <i class="fab fa-whatsapp"></i>
        BELI SEKARANG
      </a>

    </div>

    <!-- PREMIUM GROUP VIP -->
    <div class="card" data-vip="true">

      <div class="vip-badge">
        <i class="fas fa-crown"></i>
        VIP PACKAGE
      </div>

      <div class="card-title">
        <i class="fas fa-star"></i>
        Premium Group (VIP)
      </div>

      <div class="card-price">
        Rp35.000
        <span>/ bulan</span>
      </div>

      <ul class="features">
        <li>
          <i class="fas fa-users"></i>
          Semua Member Bebas Akses Fitur Premium
        </li>

        <li>
          <i class="fas fa-layer-group"></i>
          Khusus Penggunaan Dalam Group
        </li>
      </ul>

      <a href="https://wa.me/628656024020?text=Halo%20Admin%20Nifaru%20Bot%2C%20saya%20ingin%20beli%20paket%20Premium%20Group%20VIP%20Rp35.000" class="btn-buy">
        <i class="fab fa-whatsapp"></i>
        BELI SEKARANG
      </a>

    </div>

    <!-- UP CHANNEL -->
    <div class="card">

      <div class="card-title">
        <i class="fas fa-headphones"></i>
        Up Channel Audio
      </div>

      <div class="card-price">
        Rp13.000
        <span>/ bulan</span>
      </div>

      <ul class="features">
        <li>
          <i class="fas fa-upload"></i>
          Up Audio ke Saluran WhatsApp
        </li>

        <li>
          <i class="fas fa-bolt"></i>
          Proses Instan & Fitur Lengkap
        </li>
      </ul>

      <a href="https://wa.me/628656024020?text=Halo%20Admin%20Nifaru%20Bot%2C%20saya%20ingin%20beli%20paket%20Up%20Channel%20Audio%20Rp13.000" class="btn-buy">
        <i class="fab fa-whatsapp"></i>
        BELI SEKARANG
      </a>

    </div>

    <!-- PREMIUM USER -->
    <div class="card">

      <div class="card-title">
        <i class="fas fa-user-astronaut"></i>
        Premium User
      </div>

      <div class="card-price">
        Rp10.000
        <span>/ bulan</span>
      </div>

      <ul class="features">
        <li>
          <i class="fas fa-feather-alt"></i>
          Bebas Confess & Semua Fitur Terbuka
        </li>

        <li>
          <i class="fas fa-unlock-alt"></i>
          Akses Full Fitur Tanpa Batas
        </li>
      </ul>

      <a href="https://wa.me/628656024020?text=Halo%20Admin%20Nifaru%20Bot%2C%20saya%20ingin%20beli%20paket%20Premium%20User%20Rp10.000" class="btn-buy">
        <i class="fab fa-whatsapp"></i>
        BELI SEKARANG
      </a>

    </div>

    <!-- CONTACT ADMIN -->
    <div class="contact-box">

      <h3>
        <i class="fas fa-heart"></i>
        NIFARU BOT STORE
      </h3>

      <p>
        Terima kasih sudah berkunjung!

        Mau sewa bot atau tanya-tanya
        seputar layanan Nifaru Bot?

        Hubungi admin melalui WhatsApp.

        Kami siap melayani kamu!
      </p>

      <a href="https://wa.me/628656024020?text=Halo%20Nita%20Dev%27s%2C%20saya%20ingin%20bertanya%20tentang%20Nifaru%20Bot" class="contact-btn">
        <i class="fab fa-whatsapp"></i>
        CHAT ADMIN - 08656024020
      </a>

    </div>

  </div>

  <!-- FOOTER -->
  <footer>
    <i class="far fa-copyright"></i>
    2024 - 2026 Nita Dev's | Nifaru Bot
    <i class="fas fa-heart"></i>
  </footer>

</body>
</html>