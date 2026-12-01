<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nandita Saha | Student Profile</title>
  <style>
    :root {
      --gradient-bg: linear-gradient(135deg, #ff6b6b 0%, #feca57 35%, #48dbfb 70%, #5f27cd 100%);
      --card-bg: rgba(255, 255, 255, 0.94);
      --text-main: #1e272e;
      --text-muted: #576574;
      --primary: #5f27cd;
      --secondary: #ff6b6b;
      --accent: #00d2d3;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
    }

    body {
      min-height: 100vh;
      background: var(--gradient-bg);
      background-size: 300% 300%;
      animation: gradientShift 12s ease infinite;
      color: var(--text-main);
      padding: 2.5rem 1rem;
      display: flex;
      justify-content: center;
      align-items: flex-start;
    }

    @keyframes gradientShift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    .profile-wrapper {
      width: 100%;
      max-width: 780px;
      background: var(--card-bg);
      border-radius: 24px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.2);
      overflow: hidden;
      backdrop-filter: blur(10px);
    }

    /* Vibrant Top Banner */
    .banner {
      height: 150px;
      background: linear-gradient(90deg, #ff9ff3, #feca57, #48dbfb);
      position: relative;
    }

    /* Header & Picture */
    .profile-header {
      text-align: center;
      padding: 0 2rem 2rem;
      margin-top: -75px;
      position: relative;
    }

    .pic-ring {
      width: 150px;
      height: 150px;
      border-radius: 50%;
      padding: 6px;
      background: linear-gradient(45deg, #ff6b6b, #feca57, #1dd1a1, #5f27cd);
      margin: 0 auto 1rem;
      box-shadow: 0 10px 25px rgba(95, 39, 205, 0.3);
    }

    .profile-pic {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      object-fit: cover;
      background: #fff;
      display: block;
    }

    h1 {
      font-size: 2.1rem;
      font-weight: 800;
      background: linear-gradient(90deg, #5f27cd, #ff6b6b);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 0.25rem;
    }

    .subtitle {
      font-size: 1.05rem;
      font-weight: 600;
      color: var(--text-muted);
      margin-bottom: 1rem;
    }

    .badge-row {
      display: flex;
      justify-content: center;
      gap: 0.6rem;
      flex-wrap: wrap;
    }

    .badge {
      padding: 0.4rem 1rem;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 700;
      color: #fff;
    }

    .badge-purple { background: #5f27cd; }
    .badge-coral  { background: #ff6b6b; }
    .badge-teal   { background: #10ac84; }

    /* Content Body */
    .content {
      padding: 0 2rem 2.5rem;
    }

    .section-title {
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--primary);
      margin: 1.75rem 0 1rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .section-title::after {
      content: "";
      flex: 1;
      height: 2px;
      background: linear-gradient(90deg, #5f27cd44, transparent);
    }

    /* Info Cards Grid */
    .info-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 1rem;
    }

    .info-box {
      background: #fff;
      border-radius: 14px;
      padding: 1rem 1.25rem;
      border-left: 5px solid var(--primary);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
      transition: transform 0.2s ease;
    }

    .info-box:nth-child(2) { border-left-color: #ff6b6b; }
    .info-box:nth-child(3) { border-left-color: #ff9f43; }
    .info-box:nth-child(4) { border-left-color: #10ac84; }
    .info-box:nth-child(5) { border-left-color: #2e86de; }
    .info-box:nth-child(6) { border-left-color: #f368e0; }

    .info-box:hover {
      transform: translateY(-3px);
    }

    .info-label {
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
      font-weight: 700;
      margin-bottom: 0.2rem;
    }

    .info-value {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--text-main);
    }

    /* About Box */
    .about-card {
      background: linear-gradient(135deg, #f8f9fa, #eef2ff);
      border-radius: 14px;
      padding: 1.25rem 1.5rem;
      color: var(--text-main);
      line-height: 1.65;
      border: 1px solid #e0e7ff;
    }

    /* Hobbies & Skills Pills */
    .pill-group {
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
    }

    .pill {
      padding: 0.45rem 1rem;
      border-radius: 12px;
      font-weight: 600;
      font-size: 0.9rem;
      background: #fff;
      border: 2px solid #e2e8f0;
      color: var(--text-main);
      transition: 0.2s ease;
    }

    .pill:hover {
      border-color: var(--secondary);
      color: var(--secondary);
      transform: scale(1.04);
    }

    /* Footer */
    .footer {
      text-align: center;
      padding: 1.25rem;
      background: #f1f2f6;
      color: var(--text-muted);
      font-size: 0.85rem;
      font-weight: 500;
    }
  </style>
</head>
<body>

  <div class="profile-wrapper">
    <!-- Top Colorful Banner -->
    <div class="banner"></div>

    <!-- Profile Picture & Name -->
    <div class="profile-header">
      <div class="pic-ring">
        <!-- Replace the src link below with your own photo file (e.g., "photo.jpg") -->
        <img
          src="https://api.dicebear.com/9.x/avataaars/svg?seed=Nandita&backgroundColor=b6e3f4"
          alt="Nandita Saha Profile Picture"
          class="profile-pic"
        />
      </div>
      <h1>Nandita Saha</h1>
      <p class="subtitle">Student &bull; Creative Thinker &bull; Tech Enthusiast</p>
      <div class="badge-row">
        <span class="badge badge-purple">Class: 10 (Science)</span>
        <span class="badge badge-coral">Roll No: 01</span>
        <span class="badge badge-teal">Session: 2026</span>
      </div>
    </div>

    <div class="content">
      <!-- Academic & Personal Details -->
      <h2 class="section-title">Student Information</h2>
      <div class="info-grid">
        <div class="info-box">
          <div class="info-label">Full Name</div>
          <div class="info-value">Nandita Saha</div>
        </div>
        <div class="info-box">
          <div class="info-label">Class &amp; Group</div>
          <div class="info-value">Class 10 &mdash; Science</div>
        </div>
        <div class="info-box">
          <div class="info-label">Class Roll</div>
          <div class="info-value">01</div>
        </div>
        <div class="info-box">
          <div class="info-label">Section</div>
          <div class="info-value">Section A</div>
        </div>
        <div class="info-box">
          <div class="info-label">Institution</div>
          <div class="info-value">Your School / College Name</div>
        </div>
        <div class="info-box">
          <div class="info-label">Location</div>
          <div class="info-value">Rajshahi, Bangladesh</div>
        </div>
      </div>

      <!-- About Me -->
      <h2 class="section-title">About Me</h2>
      <div class="about-card">
        Hello! I am <strong>Nandita Saha</strong>. I love learning new technologies, designing creative web pages, and participating in science fairs and cultural activities. Always curious and excited to build new projects!
      </div>

      <!-- Skills & Interests -->
      <h2 class="section-title">Skills &amp; Hobbies</h2>
      <div class="pill-group">
        <span class="pill">HTML &amp; CSS</span>
        <span class="pill">Mathematics</span>
        <span class="pill">Drawing &amp; Art</span>
        <span class="pill">Debate &amp; Public Speaking</span>
        <span class="pill">Reading Books</span>
        <span class="pill">Photography</span>
      </div>
    </div>

    <div class="footer">
      &copy; 2026 Nandita Saha &bull; Personal Profile Page
    </div>
  </div>

</body>
</html>
