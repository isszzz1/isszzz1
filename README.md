<!doctype html>
<html lang="en" data-theme="dark">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>README preview - isszzz1</title>
<link id="gh-css" rel="stylesheet" href="gh-md-dark.css">
<script>
(function () {
  var p = new URLSearchParams(location.search);
  var theme = p.get('theme');
  if (theme !== 'dark' && theme !== 'light') {
    theme = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
  }
  window.__theme = theme;
  var root = document.documentElement;
  root.setAttribute('data-theme', theme);
  if (p.get('bar') === '0') root.setAttribute('data-bar', '0');
  document.getElementById('gh-css').setAttribute('href', theme === 'dark' ? 'gh-md-dark.css' : 'gh-md-light.css');
  document.addEventListener('DOMContentLoaded', function () {
    // Make <picture> follow the preview theme (instead of the OS media query)
    var pics = document.querySelectorAll('picture');
    for (var i = 0; i < pics.length; i++) {
      var src = pics[i].querySelector('source[media*="dark"]');
      if (src) src.setAttribute('media', theme === 'dark' ? 'all' : 'not all');
    }
    var toggle = document.getElementById('theme-toggle');
    if (toggle) {
      var next = theme === 'dark' ? 'light' : 'dark';
      toggle.textContent = next === 'light' ? 'Light mode' : 'Dark mode';
      toggle.setAttribute('href', '?theme=' + next + (p.get('bar') === '0' ? '&bar=0' : ''));
    }
  });
})();
</script>
<style>
  html, body { margin: 0; padding: 0; }
  html[data-theme="dark"]  { background: #0d1117; }
  html[data-theme="light"] { background: #ffffff; }
  body { padding: 36px 24px 80px; }
  .markdown-body { max-width: 1012px; margin: 0 auto; }
  themed-picture { display: inline-block; max-width: 100%; vertical-align: top; }
  .markdown-body picture img { display: block; }
  .markdown-body pre.mermaid { margin: 0; padding: 0; background: transparent; border: 0; overflow: visible; }
  .markdown-body pre.mermaid svg { max-width: 100%; height: auto; }
  .mermaid-wrap { display: flex; justify-content: center; margin: 20px 0 24px; }

  .preview-bar {
    position: fixed; right: 18px; bottom: 18px; z-index: 50;
    display: flex; align-items: center; gap: 10px;
    font: 600 11px/1 ui-monospace, "Cascadia Code", Consolas, monospace;
    letter-spacing: .12em; text-transform: uppercase;
    background: #0c1204; color: #f4f1e9;
    border: 1px solid rgba(201, 247, 91, .45); border-radius: 999px;
    padding: 8px 9px 8px 16px; box-shadow: 0 14px 34px rgba(0, 0, 0, .38);
  }
  .preview-bar a {
    background: #c9f75b; color: #0c1204; text-decoration: none;
    border-radius: 999px; padding: 7px 12px;
  }
  html[data-bar="0"] .preview-bar { display: none; }
</style>
</head>
<body>
<article class="markdown-body">

<p align="center" dir="auto">
  <a href="https://isszzz1.github.io/" rel="nofollow">
    <themed-picture data-catalyst-inline="true"><picture>
      <source media="(prefers-color-scheme: dark)" srcset="../assets/hero-dark.svg">
      <img src="../assets/hero-light.svg" width="1200" alt="Muhammad Iskandar Zulkarnain (isz) — Computer networks and security student at Universiti Teknologi Malaysia. A terminal prompt asks: What happens after I press Enter?">
    </picture></themed-picture>
  </a>
</p>
<p align="center" dir="auto">
  <a target="_blank" rel="noopener noreferrer" href="../assets/ticker.svg"><img src="../assets/ticker.svg" width="1200" alt="Ticker: Java, C++, HTML, CSS, JavaScript, Networks, Security, Git and GitHub, VS Code, Explore, Design, Build, Reflect" style="max-width: 100%;"></a>
</p>
<p align="center" dir="auto">
  <a href="#about"><img src="https://img.shields.io/badge/01-ABOUT-C9F75B?style=for-the-badge&amp;labelColor=0C1204" alt="Jump to About" style="max-width: 100%;"></a>
  <a href="#toolkit"><img src="https://img.shields.io/badge/02-TOOLKIT-C9F75B?style=for-the-badge&amp;labelColor=0C1204" alt="Jump to Toolkit" style="max-width: 100%;"></a>
  <a href="#projects"><img src="https://img.shields.io/badge/03-PROJECTS-C9F75B?style=for-the-badge&amp;labelColor=0C1204" alt="Jump to Projects" style="max-width: 100%;"></a>
  <a href="#journey"><img src="https://img.shields.io/badge/04-JOURNEY-C9F75B?style=for-the-badge&amp;labelColor=0C1204" alt="Jump to Journey" style="max-width: 100%;"></a>
  <a href="#contact"><img src="https://img.shields.io/badge/05-CONTACT-C9F75B?style=for-the-badge&amp;labelColor=0C1204" alt="Jump to Contact" style="max-width: 100%;"></a>
</p>
<hr>
<p dir="auto"><a id="about"></a></p>
<p align="center" dir="auto">
  <themed-picture data-catalyst-inline="true"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/kicker-01-dark.svg">
    <img src="../assets/kicker-01-light.svg" width="320" alt="01 — About me">
  </picture></themed-picture>
</p>
<h2 align="center" dir="auto">Learning the system.<br><em>Securing the future.</em></h2>
<p align="center" dir="auto">
  <themed-picture data-catalyst-inline="true"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/profile-dark.svg">
    <img src="../assets/profile-light.svg" width="1200" alt="Profile card for Muhammad Iskandar Zulkarnain (isz): currently BCS (Hons) Year 1 in Computer Networks and Security at Universiti Teknologi Malaysia; focus on networks, security, systems, cloud and data; fuelled by curiosity, coffee, chess and UI sketching.">
  </picture></themed-picture>
</p>
<p dir="auto">Hi, I'm <strong>isz</strong> — a first-year <strong>Computer Networks and Security</strong> student at <strong>Universiti Teknologi Malaysia</strong> in Johor. I came to computer science through physical science, and I'm now practising programming in <strong>Java</strong> and <strong>C++</strong> while learning how networks, systems and security fit together.</p>
<p dir="auto">I'd like to take what I'm learning about networks into hands-on projects and work toward professional certifications in the field. When I'm not in a lecture or a lab, I'm usually sketching interface ideas, playing chess or exploring open-source tools — and documenting the journey at <a href="https://isszzz1.github.io/" rel="nofollow">isz.dev</a>.</p>
<blockquote>
<p dir="auto">Professional growth starts with curiosity — and gets stronger every time I turn what I learn into something real.</p>
</blockquote>
<hr>
<p dir="auto"><a id="toolkit"></a></p>
<p align="center" dir="auto">
  <themed-picture data-catalyst-inline="true"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/kicker-02-dark.svg">
    <img src="../assets/kicker-02-light.svg" width="320" alt="02 — Toolkit">
  </picture></themed-picture>
</p>
<h2 align="center" dir="auto">Skills I'm growing<br><em>&amp; tools I use.</em></h2>
<markdown-accessiblity-table><table role="table">
<thead>
<tr>
<th align="left">Toolkit</th>
<th align="left">What I use it for</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><a target="_blank" rel="noopener noreferrer nofollow" href="https://camo.githubusercontent.com/e16448e38c27a64961ac329066097186952be49369e3bc55dd4653a54e974348/68747470733a2f2f736b696c6c69636f6e732e6465762f69636f6e733f693d6a6176612c637070267468656d653d6461726b"><img src="https://skillicons.dev/icons?i=java,cpp&amp;theme=dark" height="34" alt="Java and C++" style="max-width: 100%; height: auto; max-height: 34px;"></a></td>
<td align="left"><strong>Java and C++</strong> for practising programming fundamentals and problem-solving.</td>
</tr>
<tr>
<td align="left"><a target="_blank" rel="noopener noreferrer nofollow" href="https://camo.githubusercontent.com/1ca9cea1479db68c54cdbb78d90116fd3e1af715fee2137c59e533506429bbc6/68747470733a2f2f736b696c6c69636f6e732e6465762f69636f6e733f693d68746d6c2c6373732c6a73267468656d653d6461726b"><img src="https://skillicons.dev/icons?i=html,css,js&amp;theme=dark" height="34" alt="HTML, CSS and JavaScript" style="max-width: 100%; height: auto; max-height: 34px;"></a></td>
<td align="left"><strong>HTML, CSS and JavaScript</strong> for structure, responsive layout, light &amp; dark themes and mobile navigation of my portfolio.</td>
</tr>
<tr>
<td align="left"><a target="_blank" rel="noopener noreferrer nofollow" href="https://camo.githubusercontent.com/3dbfd84ab053f4d789bd0f0dc4c05c46a29d2d86d85508157f1945b4643dffc0/68747470733a2f2f736b696c6c69636f6e732e6465762f69636f6e733f693d7673636f64652c676974687562267468656d653d6461726b"><img src="https://skillicons.dev/icons?i=vscode,github&amp;theme=dark" height="34" alt="Visual Studio Code and GitHub" style="max-width: 100%; height: auto; max-height: 34px;"></a></td>
<td align="left"><strong>Visual Studio Code and GitHub</strong> for editing, managing and sharing my work.</td>
</tr>
</tbody>
</table></markdown-accessiblity-table>
<p align="center" dir="auto"><sub><strong>ON THE WORKBENCH</strong>  ·  networking fundamentals  ·  Linux &amp; security basics  ·  cloud computing fundamentals</sub></p>
<hr>
<p dir="auto"><a id="projects"></a></p>
<p align="center" dir="auto">
  <themed-picture data-catalyst-inline="true"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/kicker-03-dark.svg">
    <img src="../assets/kicker-03-light.svg" width="320" alt="03 — Project vault">
  </picture></themed-picture>
</p>
<h2 align="center" dir="auto">Learning artefacts<br><em>&amp; things I've built.</em></h2>
<h3 dir="auto"><a href="https://isszzz1.github.io/" rel="nofollow">Professional Development Portfolio</a></h3>
<p dir="auto">My single-page portfolio brings together my education timeline, the tools I use, and what I want to learn next.</p>
<p align="center" dir="auto">
  <a href="https://isszzz1.github.io/" rel="nofollow">
    <img src="../assets/portfolio-preview.jpg" width="1200" alt="Preview of the isz.dev portfolio homepage: dark background, lime accents, the headline 'Computer networks &amp; security student.' and a tilted isz.js code card." style="max-width: 100%;">
  </a>
</p>
<p dir="auto"><strong>Stack</strong>   HTML · CSS · JavaScript · GitHub Pages</p>
<p dir="auto"><strong>Inside the build</strong>  ·  On small screens, a few lines of JavaScript close the navigation after a visitor picks a section. The menu button also tells screen readers whether it's expanded. <a href="https://github.com/isszzz1/isszzz1.github.io/blob/main/app.js">Read the menu code</a></p>
<p dir="auto"><a href="https://isszzz1.github.io/" rel="nofollow">Visit the live site</a>  ·  <a href="https://github.com/isszzz1/isszzz1.github.io">Browse the repository</a></p>
<p align="center" dir="auto"><sub><em>More builds are on the workbench — this vault grows as the degree does.</em></sub></p>
<hr>
<p dir="auto"><a id="research-interests"></a></p>
<p align="center" dir="auto">
  <themed-picture data-catalyst-inline="true"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/kicker-s1-dark.svg">
    <img src="../assets/kicker-s1-light.svg" width="320" alt="Research interests">
  </picture></themed-picture>
</p>
<h2 align="center" dir="auto">So, what happens<br><em>after I press Enter?</em></h2>
<p dir="auto">Opening my portfolio in a browser brings together two questions I want to explore:</p>
<div class="mermaid-wrap"><pre class="mermaid">flowchart LR
    browser[&quot;Browser&quot;] --&gt;|DNS lookup| dns[&quot;DNS resolver&quot;]
    browser --&gt;|HTTPS connection| site[&quot;Portfolio server&quot;]
    classDef endpoint fill:#10141C,stroke:#3A4558,color:#F4F1E9,stroke-width:1px
    classDef client fill:#C9F75B,stroke:#C9F75B,color:#0C1204,stroke-width:1px
    class browser client
    class dns,site endpoint
</pre></div>

<ul dir="auto">
<li><strong>Computer networks</strong> — Once the browser has an IP address for the site, how do routers guide its packets to the server?</li>
<li><strong>Cybersecurity</strong> — How does the browser verify the server's identity and keep the data they exchange private?</li>
</ul>
<hr>
<p dir="auto"><a id="github-signal"></a></p>
<p align="center" dir="auto">
  <themed-picture data-catalyst-inline="true"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/kicker-s2-dark.svg">
    <img src="../assets/kicker-s2-light.svg" width="320" alt="GitHub signal">
  </picture></themed-picture>
</p>
<h2 align="center" dir="auto">Early numbers,<br><em>real momentum.</em></h2>
<p align="center" dir="auto">
  <a href="https://github.com/isszzz1?tab=overview"><img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=isszzz1&amp;theme=github_dark&amp;bg_color=07090D&amp;title_color=C9F75B&amp;text_color=F4F1E9&amp;icon_color=A78BFA&amp;border_color=2E3646" width="320" alt="Public GitHub contribution statistics for isszzz1" style="max-width: 100%;"></a>
  <a href="https://github.com/isszzz1?tab=overview"><img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=isszzz1&amp;theme=github_dark&amp;bg_color=07090D&amp;title_color=C9F75B&amp;text_color=F4F1E9&amp;icon_color=A78BFA&amp;border_color=2E3646" width="660" alt="Contribution activity over the last year for isszzz1" style="max-width: 100%;"></a>
</p>
<p align="center" dir="auto">
  <a href="https://github.com/isszzz1?tab=overview">Contribution history</a>  ·  <a href="https://github.com/isszzz1?tab=repositories">Public repositories</a>
</p>
<hr>
<p dir="auto"><a id="journey"></a></p>
<p align="center" dir="auto">
  <themed-picture data-catalyst-inline="true"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/kicker-04-dark.svg">
    <img src="../assets/kicker-04-light.svg" width="320" alt="04 — The journey">
  </picture></themed-picture>
</p>
<h2 align="center" dir="auto">First year,<br><em>chapter by chapter.</em></h2>
<p dir="auto">Every project here started with a question and a lab. I'm keeping this timeline honest — the wins, the bugs and everything in between.</p>
<markdown-accessiblity-table><table role="table">
<thead>
<tr>
<th align="left">When</th>
<th align="left">Milestone</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><strong>May 2026</strong></td>
<td align="left">Completed the <strong>Physical Science</strong> stream at <strong>Johor Matriculation College</strong>.</td>
</tr>
<tr>
<td align="left"><strong>October 2026</strong></td>
<td align="left">Began the <strong>Bachelor of Computer Science (Computer Networks and Security) with Honours</strong> at Universiti Teknologi Malaysia.</td>
</tr>
<tr>
<td align="left"><strong>November 2026</strong></td>
<td align="left">Designed, built and published <strong><a href="https://isszzz1.github.io/" rel="nofollow">isz.dev</a></strong> — my professional development portfolio for SECP1513 Technology and Information System.</td>
</tr>
</tbody>
</table></markdown-accessiblity-table>
<hr>
<p dir="auto"><a id="contact"></a></p>
<p align="center" dir="auto">
  <themed-picture data-catalyst-inline="true"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/kicker-05-dark.svg">
    <img src="../assets/kicker-05-light.svg" width="320" alt="05 — Contact">
  </picture></themed-picture>
</p>
<h2 align="center" dir="auto">Let's connect.<br><em>Grow together.</em></h2>
<p dir="auto">If you're learning about networks or security too, I'd be glad to compare notes. Email is the fastest way to reach me — or find me on LinkedIn and GitHub.</p>
<p align="center" dir="auto">
  <a href="mailto:zulkarnain07@graduate.utm.my"><img src="https://img.shields.io/badge/EMAIL_ME-ZULKARNAIN07@GRADUATE.UTM.MY-C9F75B?style=for-the-badge&amp;labelColor=0C1204&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI%2BPHBhdGggZD0iTTMyIDEwYzEuNyAxMi44IDkuMiAyMC4zIDIyIDIyLTEyLjggMS43LTIwLjMgOS4yLTIyIDIyLTEuNy0xMi44LTkuMi0yMC4zLTIyLTIyIDEyLjgtMS43IDIwLjMtOS4yIDIyLTIyWiIgZmlsbD0iI2ZmZmZmZiIvPjwvc3ZnPg%3D%3D" alt="Email me at zulkarnain07@graduate.utm.my" style="max-width: 100%;"></a>
</p>
<p align="center" dir="auto">
  <a href="https://www.linkedin.com/in/iskandarzulkarnain1" rel="nofollow"><img src="https://img.shields.io/badge/LINKEDIN-ISKANDARZULKARNAIN1-1C2330?style=for-the-badge&amp;labelColor=11141B&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI%2BPHBhdGggZmlsbD0iI2ZmZmZmZiIgZD0iTTggMjRoMTB2MzJIOHpNMTMgOGE2IDYgMCAxIDEgMCAxMiA2IDYgMCAwIDEgMC0xMnpNMjYgMjRoOS42djQuNGguMmMxLjMtMi41IDQuNi01LjIgOS41LTUuMiAxMC4yIDAgMTIuMSA2LjcgMTIuMSAxNS40VjU2SDQ3LjRWNDAuNGMwLTMuNy0uMS04LjUtNS4yLTguNS01LjIgMC02IDQtNiA4LjJWNTZIMjZ6Ii8%2BPC9zdmc%2B" alt="Connect on LinkedIn" style="max-width: 100%;"></a>
  <a href="https://github.com/isszzz1"><img src="https://img.shields.io/badge/GITHUB-ISSZZZ1-1C2330?style=for-the-badge&amp;labelColor=11141B&amp;logo=github" alt="Follow isszzz1 on GitHub" style="max-width: 100%;"></a>
  <a href="https://isszzz1.github.io/" rel="nofollow"><img src="https://img.shields.io/badge/PORTFOLIO-ISSZZZ1.GITHUB.IO-1C2330?style=for-the-badge&amp;labelColor=11141B&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI%2BPHBhdGggZD0iTTMyIDEwYzEuNyAxMi44IDkuMiAyMC4zIDIyIDIyLTEyLjggMS43LTIwLjMgOS4yLTIyIDIyLTEuNy0xMi44LTkuMi0yMC4zLTIyLTIyIDEyLjgtMS43IDIwLjMtOS4yIDIyLTIyWiIgZmlsbD0iI2ZmZmZmZiIvPjwvc3ZnPg%3D%3D" alt="Visit isz.dev" style="max-width: 100%;"></a>
</p>
<hr>
<p align="center" dir="auto"><sub>Crafted with curiosity by <strong>isz</strong>  ·  © 2026 Muhammad Iskandar Zulkarnain  ·  <a href="https://isszzz1.github.io/" rel="nofollow">isz.dev</a></sub></p>
</article>

<div class="preview-bar" role="note">
  <span>README preview</span>
  <a id="theme-toggle" href="?theme=light">Light mode</a>
</div>

<script src="https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js"></script>
<script>
(function () {
  if (!window.mermaid) { document.documentElement.setAttribute('data-mermaid', 'missing'); return; }
  var dark = window.__theme === 'dark';
  var vars = dark ? {
    background: 'transparent', primaryColor: '#161b22', primaryTextColor: '#e6edf3',
    primaryBorderColor: '#6e7681', lineColor: '#8b949e', secondaryColor: '#1f242c',
    tertiaryColor: '#0d1117', edgeLabelBackground: '#0d1117', clusterBkg: '#161b22',
    fontSize: '15px'
  } : {
    background: 'transparent', primaryColor: '#f6f8fa', primaryTextColor: '#1f2328',
    primaryBorderColor: '#d0d7de', lineColor: '#57606a', secondaryColor: '#eaeef2',
    tertiaryColor: '#ffffff', edgeLabelBackground: '#ffffff', clusterBkg: '#f6f8fa',
    fontSize: '15px'
  };
  window.mermaid.initialize({
    startOnLoad: false, theme: 'base', themeVariables: vars,
    flowchart: { curve: 'basis', htmlLabels: true, padding: 14 }
  });
  var nodes = document.querySelectorAll('pre.mermaid');
  var chain = Promise.resolve();
  for (var i = 0; i < nodes.length; i++) {
    (function (el, idx) {
      chain = chain.then(function () {
        return window.mermaid.render('readme-mermaid-' + idx, el.textContent).then(function (out) {
          el.innerHTML = out.svg;
          if (out.bindFunctions) out.bindFunctions(el);
        });
      }).catch(function (err) { console.error('mermaid render failed', err); });
    })(nodes[i], i);
  }
  chain.then(function () { document.documentElement.setAttribute('data-mermaid', 'done'); });
})();
</script>
</body>
</html>
