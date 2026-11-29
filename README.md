# Yuvraj Awade — Software Engineer Portfolio

> Python · Backend · AI — I build the systems businesses run on.

**Live site:** https://your-site-name.netlify.app  <!-- replace with your real link after deploying -->

[![LinkedIn](https://img.shields.io/badge/LinkedIn-yuvraj--awade-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yuvraj-awade/)
[![GitHub](https://img.shields.io/badge/GitHub-AwadeYuvraj-181717?logo=github&logoColor=white)](https://github.com/AwadeYuvraj)

A hand-coded personal portfolio: a single HTML file with a custom WebGL particle engine, scroll-driven storytelling and an interactive terminal. No frameworks and no build step.

---

## ✨ Highlights

- **WebGL particle engine.** About 8,000 particles change shape as you scroll: a sphere in the hero, a DNA-style helix behind the About section, and the word **HELLO** at the end. They react to the cursor, and clicking scatters them.
- **Boot-sequence loader** that counts from 000 to 100 instead of showing a spinner.
- **Stacking case-study cards** that scale and dim as the next one slides over.
- **Interactive system architecture diagram** with animated data packets. Hover any component to see its role.
- **Skill × project matrix.** Hover a row or column to see which skills each project used.
- **Working terminal.** Try `help`, `projects`, `open hrms` or `sudo hire yuvraj`.
- **Details:** a blend-mode cursor, magnetic buttons, letters that react to the cursor, a scroll-speed marquee and film grain.
- **Responsive and accessible.** Works on phones and touch screens, and respects `prefers-reduced-motion`.

## 🧠 Featured work

| Project | What it does | Impact |
|---|---|---|
| Enterprise HRMS Platform | Full employee lifecycle for a multi-brand group, built on my own from start to finish | 25,000+ employees · 15 brands |
| AI Interview Platform | LLM + RAG interviewer that writes role-specific questions and scores answers | AI-driven hiring |
| Payroll Automation Engine | Validated batch payroll with pre-disbursal rule checks | 10–12k employees / cycle |
| Document OCR & KYC Verification | OCR + identity checks during onboarding | Automated verification |
| Heavy-Lift Logistics Platform | Multi-modal transport for heavy ship parts, India + abroad | −70% scheduling errors |
| Nationwide Shipping + AI Tracking | 3-branch shipping system with ETA predictions | +30% backend speed |
| ERP → Power BI Integration | REST data pipelines into live dashboards | −50% report latency |
| Business Process Automation | Server actions, scheduled jobs, Python scripts | −40% ops overhead |

## 🛠️ Tech stack

**This site:** HTML · CSS · vanilla JavaScript · raw WebGL (GLSL shaders) · Lenis (optional smooth scroll)

**My stack:** Python · Django · Flask · REST APIs · PostgreSQL · MongoDB · MySQL · PyTorch · TensorFlow · scikit-learn · OCR · LLMs · RAG · JavaScript · TypeScript · Power BI · Git · Linux

## 📁 Project structure

```
yuvraj-portfolio/
├── index.html                    # the whole site: HTML, CSS and JS
├── assets/
│   └── Yuvraj-Awade-Resume.pdf   # résumé download
└── README.md
```

## 🚀 Run locally

No install needed. Open `index.html` in a browser, or serve the folder:

```bash
# Python
python -m http.server 8000
# then open http://localhost:8000
```

## 🌐 Deploy (free)

**Netlify Drop**
1. Go to https://app.netlify.com/drop and sign in.
2. Drag the `yuvraj-portfolio` folder onto the page.
3. Rename the site under *Site configuration → Change site name*.

**GitHub Pages**
1. Push this folder to a public repository.
2. Go to *Settings → Pages → Deploy from a branch → `main` / root*.
3. The site goes live at `https://awadeyuvraj.github.io/<repo-name>/`.

## ✏️ Customize

Everything editable is at the top of the `<script>` in `index.html`:

- `CONFIG`: email, LinkedIn, GitHub and résumé path
- `PROJECTS`: case studies (`flag: true` puts a project in the stacked cards)
- `SKILL_ROWS` / `SKILL_ALSO`: the skill matrix
- `FIT`: the software-engineering role-fit tiles

## 📬 Contact

- **Email:** awadeyuvraj27@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/yuvraj-awade/
- **GitHub:** https://github.com/AwadeYuvraj

---

© 2026 Yuvraj Awade. Designed and built by hand.
