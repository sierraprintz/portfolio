
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Can a Team of Trees Beat One Tree? — a Business Analytics project by Sierra Printz.">
  <title>Can a Team of Trees Beat One Tree? | Sierra Printz</title>
  <style>
    :root {
      --ink: #172b35;
      --muted: #61727a;
      --accent: #2d6a68;
      --accent-dark: #214f50;
      --paper: #f5f7f6;
      --surface: #ffffff;
      --line: #e1e8e5;
      --soft: #eaf1ee;
      --shadow: 0 18px 50px rgba(23, 43, 53, 0.08);
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      background: var(--paper);
      color: var(--ink);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.65;
    }

    a {
      color: inherit;
    }

    .shell {
      width: min(1080px, calc(100% - 48px));
      margin: 0 auto;
    }

    .site-header {
      padding: 26px 0 18px;
    }

    .topline {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
      color: var(--muted);
      font-size: .82rem;
      letter-spacing: .08em;
      text-transform: uppercase;
    }

    .topline a {
      color: var(--accent-dark);
      text-decoration: none;
      font-weight: 700;
      transition: color .2s ease;
    }

    .topline a:hover {
      color: var(--accent);
    }

    .hero {
      padding: 76px 0 70px;
    }

    .eyebrow {
      color: var(--accent);
      font-size: .78rem;
      font-weight: 750;
      letter-spacing: .16em;
      text-transform: uppercase;
      margin: 0 0 14px;
    }

    h1 {
      font-size: clamp(2.8rem, 7vw, 5rem);
      letter-spacing: -.065em;
      line-height: 1.02;
      margin: 0;
      font-weight: 760;
      max-width: 850px;
    }

    .hero-description {
      color: var(--muted);
      font-size: clamp(1.05rem, 2vw, 1.3rem);
      margin: 22px 0 0;
      max-width: 650px;
    }

    main {
      padding-bottom: 70px;
    }

    section {
      padding: 42px 0 54px;
      border-top: 1px solid var(--line);
    }

    .section-heading {
      display: flex;
      align-items: baseline;
      gap: 18px;
      margin-bottom: 28px;
    }

    .section-number {
      color: var(--accent);
      font-size: .78rem;
      font-weight: 750;
      letter-spacing: .12em;
    }

    h2 {
      margin: 0;
      font-size: clamp(1.65rem, 3vw, 2.15rem);
      letter-spacing: -.04em;
      line-height: 1.2;
    }

    .project-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 18px;
    }

    .project-card {
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: 16px;
      box-shadow: 0 8px 28px rgba(23, 43, 53, .035);
      padding: 28px;
      min-height: 190px;
    }

    .project-card h3 {
      margin: 0 0 14px;
      font-size: 1.2rem;
      letter-spacing: -.02em;
    }

    .project-card p {
      color: #506169;
      margin: 0;
      font-size: 1.02rem;
    }

    .project-card.highlight {
      background: #e9f0ed;
      border-color: #d5e2dc;
    }

    .project-card.highlight h3 {
      color: var(--accent-dark);
    }

    .tools-list {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 4px;
    }

    .tool-tag {
      display: inline-flex;
      align-items: center;
      padding: 9px 15px;
      border: 1px solid #d3e0da;
      border-radius: 999px;
      background: #edf3f0;
      color: #315653;
      font-size: .91rem;
      font-weight: 620;
    }

    footer {
      padding: 24px 0 34px;
      color: #7a898d;
      font-size: .82rem;
      border-top: 1px solid var(--line);
    }

    @media (max-width: 700px) {
      .shell {
        width: min(100% - 36px, 560px);
      }

      .topline {
        font-size: .72rem;
      }

      .hero {
        padding: 56px 0 52px;
      }

      section {
        padding: 36px 0 42px;
      }

      .project-grid {
        grid-template-columns: 1fr;
      }

      .project-card {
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
        transition-duration: .01ms !important;
      }
    }
  </style>
</head>

<body>
  <div class="shell">
    <header class="site-header">
      <div class="topline">
        <a href="../index.html">← Back to my portfolio</a>
        <span>Project 02</span>
      </div>

      <div class="hero">
        <p class="eyebrow">Business Analytics Project</p>
        <h1>Can a Team of Trees Beat One Tree?</h1>
        <p class="hero-description">
          The business question: Can we predict customer churn more accurately than with a single decision tree?
        </p>
      </div>
    </header>

    <main>
      <section>
        <div class="section-heading">
          <span class="section-number">01</span>
          <h2>Project Overview</h2>
        </div>

        <div class="project-grid">
          <article class="project-card">
            <h3>The Business Question</h3>
            <p>Can we predict customer churn more accurately than with a single decision tree?</p>
          </article>

          <article class="project-card">
            <h3>What I Did</h3>
            <p>I trained a random forest: hundreds of decision trees that each vote, and the majority wins.</p>
          </article>

          <article class="project-card highlight">
            <h3>What I Found</h3>
            <p>The forest was more accurate on new customers than one tree, because the trees' mistakes cancel out.</p>
          </article>

          <article class="project-card">
            <h3>Why It Matters</h3>
            <p>Better predictions mean the company calls the right customers and wastes less money.</p>
          </article>

          <article class="project-card">
            <h3>Tools</h3>
            <div class="tools-list">
              <span class="tool-tag">Python</span>
              <span class="tool-tag">scikit-learn</span>
              <span class="tool-tag">RandomForestClassifier</span>
            </div>
          </article>
        </div>
      </section>
    </main>

    <footer>
      <a href="../index.html">← Back to my portfolio</a>
    </footer>
  </div>
</body>
</html>

