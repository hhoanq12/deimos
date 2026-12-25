<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Roblox Style Menu</title>
  <style>
    @import url('https://fonts.cdnfonts.com/css/highway-gothic');
    @import url('https://fonts.cdnfonts.com/css/gotham');

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Highway Gothic', 'HWYGOTH', 'Arial Narrow', sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 16px;
      background-color: #161426;
    }

    .menu-wrapper {
      position: relative;
      width: 100%;
      max-width: 820px;
      padding-top: 32px;
    }

    .menu-frame {
      position: relative;
      min-height: 440px;
      border-radius: 12px;
      padding: 4px;
      background: linear-gradient(180deg, #fffdf0 0%, #f5e278 55%, #e8d04a 100%);
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.55);
    }

    .menu-inner {
      width: 100%;
      min-height: 432px;
      border-radius: 9px;
      background-color: #5c1f35;
      background-image:
        linear-gradient(45deg, #4f182c 25%, transparent 25%),
        linear-gradient(-45deg, #4f182c 25%, transparent 25%),
        linear-gradient(45deg, transparent 75%, #4f182c 75%),
        linear-gradient(-45deg, transparent 75%, #4f182c 75%);
      background-size: 48px 48px;
      background-position: 0 0, 0 24px, 24px -24px, -24px 0;
      padding: 54px 20px 24px;
      display: flex;
      flex-direction: column;
    }

    .menu-tabs {
      position: absolute;
      top: 0;
      left: 16px;
      right: 16px;
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 10px;
      z-index: 2;
    }

    .tab-box {
      min-width: 0;
      height: 68px;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 4px 6px;
      text-align: center;
      line-height: 1.1;
      overflow-wrap: break-word;
      background: linear-gradient(180deg, #4a1526 0%, #2f0c18 100%);
      border: 2px solid #d47b93;
      border-radius: 7px;
      color: #fff8e7;
      font-size: clamp(0.85rem, 3.2vw, 1.35rem);
      letter-spacing: 0.4px;
      font-weight: 700;
      text-shadow: 0 2px 4px rgba(0, 0, 0, 0.7);
      cursor: pointer;
      transition: transform 0.12s ease, border-color 0.15s ease, box-shadow 0.15s ease;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.35);
      user-select: none;
    }

    .tab-box:hover {
      border-color: #f5b8c7;
      transform: translateY(-2px);
    }

    .tab-box.active {
      background: linear-gradient(180deg, #3a0f1c 0%, #220810 100%);
      border: 3px solid #fff8e7;
      color: #fff4b8;
      box-shadow: 0 0 12px rgba(255, 245, 200, 0.35), 0 4px 10px rgba(0, 0, 0, 0.45);
    }

    .menu-content {
      flex: 1;
      width: 100%;
      color: #fff8e7;
    }

    .tab-page {
      display: none;
    }

    .tab-page.active {
      display: block;
    }

    /* --- About me layout --- */
    .profile-heading {
      text-align: center;
      font-size: clamp(1.3rem, 4vw, 1.85rem);
      font-weight: 700;
      letter-spacing: 0.8px;
      color: #fff8e7;
      text-shadow: 0 2px 5px rgba(0, 0, 0, 0.65);
      margin-bottom: 16px;
    }

    .profile-name {
      color: #ffd97d;
    }

    .profile-grid {
      display: grid;
      grid-template-columns: 240px 1fr;
      gap: 16px;
      align-items: stretch;
    }

    .profile-avatar-box {
      width: 100%;
      min-height: 280px;
      background-color: #3a1120;
      border: 3px solid #f08ca6;
      border-radius: 6px;
      overflow: hidden;
      display: flex;
      justify-content: center;
      align-items: center;
      box-shadow: inset 0 0 12px rgba(0, 0, 0, 0.4);
    }

    .profile-avatar-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .profile-info-box {
      width: 100%;
      min-height: 280px;
      background: linear-gradient(180deg, rgba(162, 58, 96, 0.72) 0%, rgba(124, 38, 70, 0.82) 100%);
      border: 3px solid #f08ca6;
      border-radius: 6px;
      padding: 20px 22px;
      box-shadow: inset 0 0 14px rgba(0, 0, 0, 0.25);
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    /* Aligned directly beneath Info + BYF in column 2 */
    .interests-box {
      grid-column: 2;
      min-height: 280px;
    }

    .info-title {
      text-align: center;
      font-size: clamp(1.25rem, 3.6vw, 1.6rem);
      font-weight: 700;
      letter-spacing: 0.8px;
      color: #ffd97d;
      text-shadow: 0 2px 4px rgba(0, 0, 0, 0.6);
      padding-bottom: 8px;
      border-bottom: 2px solid rgba(255, 217, 125, 0.35);
    }

    .info-body {
      font-size: clamp(1rem, 2.8vw, 1.2rem);
      line-height: 1.55;
      color: #fff8e7;
      text-shadow: 0 1px 3px rgba(0, 0, 0, 0.55);
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .info-body s {
      color: #f3c8d4;
      text-decoration-thickness: 2px;
    }

    /* Styled bullet list for Interests */
    .interests-list {
      list-style: disc;
      padding-left: 24px;
      font-size: clamp(1rem, 2.8vw, 1.2rem);
      line-height: 1.6;
      color: #fff8e7;
      text-shadow: 0 1px 3px rgba(0, 0, 0, 0.55);
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .interests-list li::marker {
      color: #ffd97d;
      font-size: 1.1em;
    }

    /* Hyperlink style for Eternal Towers of Hell */
    .etoh-link {
      text-decoration: underline;
      text-decoration-color: #ffd97d;
      text-underline-offset: 3px;
      cursor: pointer;
      transition: opacity 0.15s ease;
    }

    .etoh-link:hover {
      opacity: 0.8;
    }

    /* --- Tower Profile Page (linked from Eternal Towers of Hell) --- */
    .tower-back-row {
      display: flex;
      justify-content: flex-start;
      margin-bottom: 10px;
    }

    .tower-back-btn {
      background: linear-gradient(180deg, #4a1526 0%, #2f0c18 100%);
      border: 2px solid #d47b93;
      border-radius: 6px;
      color: #fff8e7;
      font-size: 1rem;
      font-weight: 700;
      padding: 6px 14px;
      cursor: pointer;
      text-shadow: 0 1px 3px rgba(0, 0, 0, 0.65);
      transition: border-color 0.15s ease, transform 0.12s ease;
    }

    .tower-back-btn:hover {
      border-color: #fff8e7;
      transform: translateY(-1px);
    }

    .tower-stats-box {
      justify-content: center;
      gap: 10px;
      font-size: clamp(1rem, 3vw, 1.35rem);
      line-height: 1.45;
      text-shadow: 0 2px 4px rgba(0, 0, 0, 0.6);
    }

    .tower-stat-highlight {
      color: #4d7cff;
      font-weight: 700;
    }

    /* Specific color for CoHaD */
    .cohad-color {
      color: #19222D;
      font-weight: 700;
      text-shadow: 0 1px 2px rgba(255, 255, 255, 0.25);
    }

    /* Hover tooltip styled after the main menu frame with a darker background */
    .tower-tooltip {
      position: relative;
      display: inline-block;
      cursor: help;
    }

    .tower-tooltip::after {
      content: attr(data-tooltip);
      position: absolute;
      bottom: calc(100% + 10px);
      left: 50%;
      transform: translateX(-50%) translateY(4px);
      background: linear-gradient(180deg, #2d0b17 0%, #1c060e 100%);
      border: 2px solid #f5e278;
      border-radius: 7px;
      color: #fff8e7;
      font-size: 0.95rem;
      font-weight: 700;
      letter-spacing: 0.3px;
      line-height: 1.25;
      padding: 7px 12px;
      white-space: nowrap;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.6);
      text-shadow: 0 1px 3px rgba(0, 0, 0, 0.7);
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
      transition: opacity 0.15s ease, transform 0.15s ease;
      z-index: 20;
    }

    .tower-tooltip:hover::after,
    .tower-tooltip:focus::after {
      opacity: 1;
      visibility: visible;
      transform: translateX(-50%) translateY(0);
    }

    /* Gotham Black strictly for "Phighting!" */
    .gotham-black {
      font-family: 'Gotham Black', 'Gotham', sans-serif !important;
      font-weight: 900;
      letter-spacing: -0.2px;
    }

    /* Gradient for "Punch" and "Coil" */
    .coil-gradient {
      background: linear-gradient(90deg, #54999e 0%, #FF8B35 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      text-shadow: none;
      font-weight: 700;
    }

    /* Solid red for "blade" and "Sword" */
    .sword-color {
      color: #ff5959;
      font-weight: 700;
    }

    @media (max-width: 560px) {
      .profile-grid {
        grid-template-columns: 1fr;
      }

      .profile-avatar-box {
        max-width: 260px;
        min-height: 260px;
        margin: 0 auto;
      }

      .profile-info-box {
        min-height: 200px;
      }

      .interests-box {
        grid-column: 1;
        min-height: auto;
      }
    }

    @media (max-width: 520px) {
      .menu-wrapper {
        padding-top: 26px;
      }

      .menu-tabs {
        left: 10px;
        right: 10px;
        gap: 6px;
      }

      .tab-box {
        height: 56px;
        padding: 4px;
        letter-spacing: 0px;
      }

      .menu-inner {
        padding: 42px 14px 18px;
      }
    }
  </style>
</head>
<body>

  <div class="menu-wrapper">
    <nav class="menu-tabs">
      <div class="tab-box active" data-tab="about">About Me</div>
      <div class="tab-box" data-tab="socials">Socials</div>
      <div class="tab-box" data-tab="gimmick">Gimmicks</div>
      <div class="tab-box" data-tab="images">Image dump</div>
    </nav>

    <div class="menu-frame">
      <div class="menu-inner">
        <div class="menu-content">
          <!-- Page 1: About me -->
          <div class="tab-page active" id="about">
            <h2 class="profile-heading">
              <span class="profile-name">Deimos</span>'s Profile
            </h2>

            <div class="profile-grid">
              <!-- Image Box -->
              <div class="profile-avatar-box">
                <!-- CHANGE YOUR IMAGE HERE: replace "your-image.png" with your file name or image URL -->
                <img src="https://raw.githubusercontent.com/hhoanq12/deimos/refs/heads/main/HYOhEUMXAAAKkKS%7E2.jpg" alt="Deimos avatar">
              </div>

              <!-- Info Box -->
              <div class="profile-info-box">
                <h3 class="info-title">Info + BYF</h3>
                <div class="info-body">
                  <b><p style="font-size: 21px;">19 years old - He/Him - Cis male</p></b>
                  <p>Really cool and friendly person!</p>
                  <p>I'm a huge <span class="coil-gradient">Punch</span><span class="sword-color">blade</span> (<span class="sword-color">Sword</span> x <span class="coil-gradient">Coil</span>) fan.</p>
                  <p><s>Suspected of Autism, ADHD, Depression, BPD</s></p>
                </div>
              </div>

              <!-- Interests Box (same width/column as Info + BYF on horizontal view) -->
              <div class="profile-info-box interests-box">
                <h3 class="info-title">Interests</h3>
                <ul class="interests-list">
                  <li><span class="gotham-black">Phighting!</span></li>
                  <li>
                    <a href="#etoh-profile" class="etoh-link" id="openEtOH">
                      <span style="color: #f80000;">Eternal</span>
                      <span style="color: #ffb92b;">Towers</span>
                      <span style="color: #27d72e;">of</span>
                      <span style="color: #15a3ff;">Hell</span>
                    </a>
                  </li>
                  <li>Roblox ARGs</li>
                  <li>Geometry Dash</li>
                  <li>OMORI</li>
                  <li>In Stars and Time</li>
                  <li>Salmon Run (Splatoon)</li>
                </ul>
              </div>
            </div>
          </div>

          <!-- Hidden Page: Eternal Towers of Hell Profile -->
          <div class="tab-page" id="etoh-profile">
            <div class="tower-back-row">
              <button type="button" class="tower-back-btn" id="backToAbout">&larr; Back</button>
            </div>

            <h2 class="profile-heading">
              <span class="profile-name">Deimos</span>'s Profile
            </h2>

            <div class="profile-grid">
              <!-- Same Profile Image kept on this page -->
              <div class="profile-avatar-box">
                <img src="HYOhEUMXAAAKkKS~2.jpg" alt="Deimos avatar">
              </div>

              <!-- Tower Profile Box matching the image -->
              <div class="profile-info-box tower-stats-box">
                <p>Towers Completed: 336</p>
                <p>Hardest Completion: <span class="tower-stat-highlight tower-tooltip" data-tooltip="Tower of Astral Eclipse [9.00]">ToAE</span></p>
                <p style="font-size: 0.9em;">Total Tower Playtime: ~300h 00m 00s</p>
                <p>Favorite Tower: <span class="cohad-color tower-tooltip" data-tooltip="Citadel of Height and Depth [6.13]">CoHaD</span></p>
                <p style="font-size: 0.9em;">Favorite Area: Zone 8</p>
                <p>Status: This game is a mental health ruiner</p>
              </div>
            </div>
          </div>

          <!-- Page 2: Socials -->
          <div class="tab-page" id="socials">
            <!-- Add your Socials content here -->
          </div>

          <!-- Page 3: Gimmick -->
          <div class="tab-page" id="gimmick">
            <!-- Add your Gimmick content here -->
          </div>

          <!-- Page 4: Image dump -->
          <div class="tab-page" id="images">
            <!-- Add your Image dump content here -->
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const tabs = document.querySelectorAll('.tab-box');
    const pages = document.querySelectorAll('.tab-page');
    const openEtOH = document.getElementById('openEtOH');
    const backToAbout = document.getElementById('backToAbout');

    tabs.forEach(tab => {
      tab.addEventListener('click', () => {
        tabs.forEach(t => t.classList.remove('active'));
        pages.forEach(p => p.classList.remove('active'));

        tab.classList.add('active');
        document.getElementById(tab.dataset.tab).classList.add('active');
      });
    });

    openEtOH.addEventListener('click', (e) => {
      e.preventDefault();
      pages.forEach(p => p.classList.remove('active'));
      document.getElementById('etoh-profile').classList.add('active');
    });

    backToAbout.addEventListener('click', () => {
      pages.forEach(p => p.classList.remove('active'));
      document.getElementById('about').classList.add('active');
    });
  </script>

</body>
</html>
