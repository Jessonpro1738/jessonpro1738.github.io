## TheRealJasonTV
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dev Command Center</title>
  <style>
    :root {
      --bg: #050507;
      --panel: #0d080a;
      --panel-alt: #14090d;
      --border: #3b0d16;
      --accent: #ff1e42;
      --accent-soft: rgba(255, 30, 66, 0.16);
      --text: #f5f5f7;
      --muted: #a1a1aa;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: grid;
      grid-template-columns: 260px 1fr;
    }

    aside {
      background: var(--panel);
      border-right: 1px solid var(--border);
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .brand {
      font-weight: 700;
      letter-spacing: 0.08em;
      color: var(--accent);
      font-size: 1rem;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--border);
    }

    .nav-btn {
      width: 100%;
      text-align: left;
      background: transparent;
      color: var(--text);
      border: 1px solid transparent;
      border-radius: 10px;
      padding: 10px 12px;
      cursor: pointer;
      font-size: 0.92rem;
      transition: 0.15s ease;
    }

    .nav-btn:hover {
      background: var(--panel-alt);
      border-color: var(--border);
    }

    .nav-btn.active {
      background: var(--accent-soft);
      border-color: var(--accent);
      color: #fff;
    }

    main {
      padding: 28px;
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .panel {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px;
      box-shadow: 0 0 24px rgba(255, 30, 66, 0.06);
    }

    h1 {
      font-size: 1.4rem;
      margin-bottom: 6px;
    }

    p {
      color: var(--muted);
      line-height: 1.5;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 14px;
      margin-top: 14px;
    }

    .card {
      background: var(--panel-alt);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
    }

    .card-title {
      font-weight: 600;
      color: var(--accent);
      margin-bottom: 6px;
      font-size: 0.95rem;
    }

    @media (max-width: 768px) {
      body {
        grid-template-columns: 1fr;
      }
      aside {
        border-right: none;
        border-bottom: 1px solid var(--border);
      }
    }
  </style>
</head>
<body>
  <aside id="nav"></aside>
  <main>
    <div class="panel">
      <h1 id="section-title">Dashboard</h1>
      <p id="section-desc">Select a workspace section from the sidebar.</p>
      <div class="grid" id="section-cards"></div>
    </div>
  </main>

  <script>
    const sections = {
      "Dashboard": {
        desc: "System overview, active modules, and quick developer shortcuts.",
        cards: [
          ["System Status", "Online — Ready for engineering workflows"],
          ["Quick Actions", "Code generation, debugging, refactoring, and architecture planning"],
          ["Release", "v1.0 Standard Developer Interface"]
        ]
      },
      "Command Directory": {
        desc: "Common developer workflow commands for structuring prompts and tasks.",
        cards: [
          ["/code & /build", "Generate implementations, components, or project scaffolds"],
          ["/debug & /review", "Trace errors, inspect edge cases, and improve code quality"],
          ["/explain & /optimize", "Break down complex logic or improve runtime/memory efficiency"]
        ]
      },
      "Code Lab": {
        desc: "Supported languages and application stacks.",
        cards: [
          ["Web & Scripting", "JavaScript, HTML/CSS, Python, Lua"],
          ["App & Game Dev", "C#, Unity, Android development"],
          ["Systems & Backend", "API development and project architecture"]
        ]
      },
      "Developer Tools": {
        desc: "Utilities for planning, analyzing, and documenting software.",
        cards: [
          ["Code & UI", "Code generator and UI architect"],
          ["Analysis", "Bug analyzer and performance analyzer"],
          ["Organization", "File planner and documentation writer"]
        ]
      },
      "Security Center": {
        desc: "Defensive engineering and application hardening practices.",
        cards: [
          ["Code Hardening", "Secure coding and strict input validation"],
          ["Access & Supply Chain", "Permission reviews and dependency auditing"],
          ["Privacy & Testing", "Data privacy protection and authorized security testing"]
        ]
      },
      "Terms & Settings": {
        desc: "Usage guidelines, localization, and interface preferences.",
        cards: [
          ["Responsible Use", "Follow applicable laws, licenses, and authorization rules"],
          ["Languages", "English, Arabic (العربي), Spanish (Español), French (Français)"],
          ["Theme", "High-contrast dark mode with crimson accents"]
        ]
      }
    };

    const nav = document.getElementById("nav");
    const titleEl = document.getElementById("section-title");
    const descEl = document.getElementById("section-desc");
    const cardsEl = document.getElementById("section-cards");

    const brand = document.createElement("div");
    brand.className = "brand";
    brand.textContent = "DEV COMMAND CENTER";
    nav.appendChild(brand);

    function renderSection(name) {
      document.querySelectorAll(".nav-btn").forEach((btn) => {
        btn.classList.toggle("active", btn.dataset.name === name);
      });
      const data = sections[name];
      titleEl.textContent = name;
      descEl.textContent = data.desc;
      cardsEl.innerHTML = data.cards
        .map(
          ([t, d]) =>
            `<div class="card"><div class="card-title">${t}</div><p>${d}</p></div>`
        )
        .join("");
    }

    Object.keys(sections).forEach((name, idx) => {
      const btn = document.createElement("button");
      btn.className = "nav-btn" + (idx === 0 ? " active" : "");
      btn.dataset.name = name;
      btn.textContent = name;
      btn.addEventListener("click", () => renderSection(name));
      nav.appendChild(btn);
    });

    renderSection("Dashboard");
  </script>
</body>
</html>
