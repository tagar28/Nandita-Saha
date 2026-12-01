<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nandita Saha | Class XI Student Profile</title>
  <style>
    :root {
      --bg-vibrant: linear-gradient(125deg, #ff3cac 0%, #784ba0 35%, #2b86c5 70%, #00f5d4 100%);
      --card-bg: rgba(255, 255, 255, 0.96);
      --text-main: #18181b;
      --text-muted: #52525b;
      --purple: #7c3aed;
      --pink: #ec4899;
      --cyan: #06b6d4;
      --amber: #f59e0b;
      --emerald: #10b981;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
    }

    body {
      min-height: 100vh;
      background: var(--bg-vibrant);
      background-size: 320% 320%;
      animation: auroraMove 11s ease infinite;
      color: var(--text-main);
      padding: 2.5rem 1rem;
      display: flex;
      justify-content: center;
      align-items: flex-start;
    }

    @keyframes auroraMove {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    .profile-wrapper {
      width: 100%;
      max-width: 800px;
      background: var(--card-bg);
      border-radius: 26px;
      box-shadow: 0 24px 60px rgba(15, 23, 42, 0.28);
      overflow: hidden;
    }

    .banner {
      height: 165px;
      background: linear-gradient(90deg, #ff6b6b, #feca57, #48dbfb, #a55eea);
      background-size: 200% 200%;
      animation: auroraMove 9s ease infinite;
    }

    .profile-header {
      text-align: center;
      padding: 0 2rem 2rem;
      margin-top: -82px;
    }

    .pic-ring {
      width: 164px;
      height: 164px;
      border-radius: 50%;
      padding: 6px;
      background: conic-gradient(#ff3cac, #feca57, #10b981, #3b82f6, #ff3cac);
      margin: 0 auto 1rem;
      box-shadow: 0 12px 28px rgba(124, 58, 237, 0.32);
    }

    .profile-pic {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      object-fit: cover;
      object-position: center;
      background: #ffffff;
      display: block;
    }

    h1 {
      font-size: 2.25rem;
      font-weight: 800;
      background: linear-gradient(90deg, #7c3aed, #ec4899, #f59e0b);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 0.3rem;
    }

    .subtitle {
      font-size: 1.05rem;
      font-weight: 600;
      color: var(--text-muted);
      margin-bottom: 1.1rem;
    }

    .badge-row {
      display: flex;
      justify-content: center;
      gap: 0.65rem;
      flex-wrap: wrap;
    }

    .badge {
      padding: 0.42rem 1.05rem;
      border-radius: 999px;
      font-size: 0.86rem;
      font-weight: 700;
      color: #fff;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    }

    .badge-class { background: linear-gradient(135deg, #7c3aed, #6366f1); }
    .badge-roll { background: linear-gradient(135deg, #ec4899, #f43f5e); }
    .badge-section { background: linear-gradient(135deg, #06b6d4, #10b981); }

    .content {
      padding: 0 2rem 2.5rem;
    }

    .section-title {
      font-size: 1.2rem;
      font-weight: 800;
      color: var(--purple);
      margin: 1.8rem 0 1rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .section-title::after {
      content: "";
      flex: 1;
      height: 2px;
      background: linear-gradient(90deg, rgba(124, 58, 237, 0.35), transparent);
    }

    .info-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1rem;
    }

    .info-box {
      background: #ffffff;
      border-radius: 16px;
      padding: 1.05rem 1.25rem;
      border-left: 5px solid var(--purple);
      box-shadow: 0 6px 16px rgba(15, 23, 42, 0.06);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .info-box:nth-child(2) { border-left-color: var(--pink); }
    .info-box:nth-child(3) { border-left-color: var(--amber); }
    .info-box:nth-child(4) { border-left-color: var(--emerald); }
    .info-box:nth-child(5) { border-left-color: var(--cyan); }
    .info-box:nth-child(6) { border-left-color: #8b5cf6; }

    .info-box:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 22px rgba(15, 23, 42, 0.1);
    }

    .info-label {
      font-size: 0.76rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--text-muted);
      font-weight: 700;
      margin-bottom: 0.25rem;
    }

    .info-value {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--text-main);
    }

    .about-card {
      background: linear-gradient(135deg, #fdf2f8, #eef2ff, #ecfeff);
      border-radius: 16px;
      padding: 1.25rem 1.5rem;
      color: var(--text-main);
      line-height: 1.7;
      border: 1px solid #e0e7ff;
    }

    .pill-group {
      display: flex;
      flex-wrap: wrap;
      gap: 0.65rem;
    }

    .pill {
      padding: 0.5rem 1rem;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.88rem;
      background: #ffffff;
      border: 2px solid #e2e8f0;
      color: var(--text-main);
      transition: all 0.2s ease;
    }

    .pill:hover {
      border-color: var(--pink);
      color: var(--pink);
      transform: translateY(-2px);
    }

    .footer {
      text-align: center;
      padding: 1.25rem;
      background: #f8fafc;
      color: var(--text-muted);
      font-size: 0.85rem;
      font-weight: 600;
      border-top: 1px solid #e2e8f0;
    }
  </style>
</head>
<body>
  <div class="profile-wrapper">
    <div class="banner"></div>

    <div class="profile-header">
      <div class="pic-ring">
        <img
          src="profile.jpg"
          onerror="this.onerror=null; this.src='https://api.dicebear.com/9.x/avataaars/svg?seed=Nandita&backgroundColor=b6e3f4';"
          alt="Nandita Saha Profile Picture"
          class="profile-pic"
        />
      </div>
      <h1>Nandita Saha</h1>
      <p class="subtitle">Class XI Science Student &bull; Section Tagar</p>
      <div class="badge-row">
        <span class="badge badge-class">Class XI</span>
        <span class="badge badge-roll">Roll: 309</span>
        <span class="badge badge-section">Section: Tagar</span>
      </div>
    </div>

    <div class="content">
      <h2 class="section-title">Student Details</h2>
      <div class="info-grid">
        <div class="info-box">
          <div class="info-label">Name</div>
          <div class="info-value">Nandita Saha</div>
        </div>
        <div class="info-box">
          <div class="info-label">Class</div>
          <div class="info-value">Class XI</div>
        </div>
        <div class="info-box">
          <div class="info-label">Roll</div>
          <div class="info-value">309</div>
        </div>
        <div class="info-box">
          <div class="info-label">Section</div>
          <div class="info-value">Tagar</div>
        </div>
        <div class="info-box">
          <div class="info-label">Subject</div>
          <div class="info-value">Science</div>
        </div>
        <div class="info-box">
          <div class="info-label">College</div>
          <div class="info-value">Rajshahi Cantonment Public School and College</div>
        </div>
      </div>

      <h2 class="section-title">About &amp; Interests</h2>
      <div class="about-card">
        Hi! I am <strong>Nandita Saha</strong>, a <strong>Science</strong> student of <strong>Class XI</strong> (Roll <strong>309</strong>, Section <strong>Tagar</strong>) at <strong>Rajshahi Cantonment Public School and College</strong>. I enjoy exploring science, creating colorful web pages, and taking on new creative challenges.
      </div>

      <h2 class="section-title">Subjects &amp; Highlights</h2>
      <div class="pill-group">
        <span class="pill">Science Group</span>
        <span class="pill">Physics &amp; Math</span>
        <span class="pill">Chemistry &amp; Biology</span>
        <span class="pill">Web Design</span>
        <span class="pill">Creative Projects</span>
        <span class="pill">Campus Activities</span>
      </div>
    </div>

    <div class="footer">
      &copy; 2026 Nandita Saha &bull; Rajshahi Cantonment Public School and College
    </div>
  </div>
</body>
</html>

</body>
</html>
