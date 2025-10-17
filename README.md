<html lang="en" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mehock Gaming</title>

  <!-- خط عربي عصري -->
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@500;700&display=swap" rel="stylesheet" />

  <!-- Font Awesome لأيقونات السوشيال -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Cairo', sans-serif;
      color: #fff;
      overflow: hidden;
      position: relative;
      height: 100vh;
    }

    /* الخلفية المتحركة */
    .bg {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      z-index: -2;
    }

    .bg-overlay {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.6);
      z-index: -1;
    }

    .content {
      position: relative;
      z-index: 1;
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 20px;
    }

    h1 {
      font-size: 48px;
      opacity: 0;
      animation: fadeInUp 1s ease-out forwards;
    }

    h1 i {
      color: #8a2be2;
      margin-left: 8px;
    }

    p {
      font-size: 22px;
      margin-top: 10px;
      opacity: 0;
      animation: fadeInUp 1s ease-out forwards;
      animation-delay: 0.5s;
    }

    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(30px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* ✅ تنسيق الأيقونات */
    .social-icons {
      display: flex;
      justify-content: center;
      align-items: center;
      flex-wrap: wrap;
      gap: 20px;
      margin-top: 30px;
      opacity: 0;
      animation: fadeInUp 1s ease-out forwards;
      animation-delay: 1s;
    }

    .social-icons a {
      width: 60px;
      height: 60px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 50%;
      font-size: 26px;
      text-decoration: none;
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    .social-icons a:hover {
      transform: scale(1.15);
      box-shadow: 0 0 15px rgba(255, 255, 255, 0.3);
    }

    /* ألوان المنصات */
    .instagram { background: #C13584; color: white; }
    .messenger { background: #0084FF; color: white; }
    .tiktok { background: #000; color: white; }
    .snapchat { background: #FFFC00; color: black; }
    .discord { background: #5865F2; color: white; }
    .whatsapp { background: #25D366; color: white; }

    @media (max-width: 600px) {
      h1 { font-size: 32px; }
      p { font-size: 18px; }
      .social-icons a {
        width: 50px;
        height: 50px;
        font-size: 22px;
      }
    }

    /* اللوغو MG */
    .logo {
      position: fixed;
      bottom: 20px;
      left: 20px;
      font-size: 30px;
      color: #fff;
      opacity: 0.8;
      z-index: 2;
      animation: logoFloat 3s ease-in-out infinite;
    }

    @keyframes logoFloat {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
  </style>
</head>

<body>
  <!-- الخلفية -->
  <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExeGEzOTNiMnd4MGl3ZzgzYTJoaXV5MndnbHF0bXJydW1rdGN0ZmQweiZlcD12MV9naWZzX3NlYXJjaCZjdD1n/o4FQwsg7CmI6SjE49c/giphy.gif" class="bg" alt="Gaming Background">

  <div class="bg-overlay"></div>

  <div class="content">
    <h1>Hello, I'm Mehock Gaming <i class="fa-solid fa-gamepad"></i></h1>
    <p>I'm a streamer and game content creator</p>

    <div class="social-icons">
      <a href="https://instagram.com/aissa.213_s" class="instagram" title="Instagram" target="_blank"><i class="fab fa-instagram"></i></a>
      <a href="https://m.me/Sahraoui Aissa" class="messenger" title="Messenger" target="_blank"><i class="fab fa-facebook-messenger"></i></a>
      <a href="https://www.tiktok.com/@mehock_gaming" class="tiktok" title="TikTok" target="_blank"><i class="fab fa-tiktok"></i></a>
      <a href="https://www.snapchat.com/add/aissas_213" class="snapchat" title="Snapchat" target="_blank"><i class="fab fa-snapchat-ghost"></i></a>
      <a href="https://discord.com/users/784113199565242399" class="discord" title="Discord" target="_blank"><i class="fab fa-discord"></i></a>
      <a href="https://wa.me/213657470921" class="whatsapp" title="WhatsApp" target="_blank"><i class="fab fa-whatsapp"></i></a>
    </div>
  </div>

  <div class="logo">MG</div>
</body>
</html>
