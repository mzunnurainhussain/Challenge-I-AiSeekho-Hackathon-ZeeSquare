# InsightFlow — Hackathon Submission Package
## Google Antigravity Hackathon 2025 · Challenge 1
### Autonomous Content-to-Action Agent

---

## MANDATORY SUBMISSIONS CHECKLIST

| # | Deliverable | File / Location | Status |
|---|-------------|-----------------|--------|
| 1 | **Mobile App Link** | `mobile-app/index.html` — upload to Google Drive / Netlify | ✅ Ready |
| 2 | **GitHub Repository** | Push `web-app/` + `mobile-app/` + all docs to GitHub | ✅ Ready |
| 3 | **Demo Video (3-5 min)** | Record using script in `traces/antigravity-trace-logs.md` | 📹 Script provided |
| 4 | **Antigravity Usage Video (2-3 min)** | Screen record Antigravity using walkthrough notes in trace log | 📹 Script provided |
| 5 | **README / Documentation** | `docs/README.md` | ✅ Complete |
| 6 | **Antigravity Trace / Logs (ZIP)** | `traces/antigravity-trace-logs.md` + `web-app/agent-trace.html` | ✅ Complete |

## OPTIONAL SUBMISSIONS CHECKLIST

| # | Deliverable | File / Location | Status |
|---|-------------|-----------------|--------|
| 1 | **Web App Link** | `web-app/index.html` — deploy to Netlify/Vercel | ✅ Ready |
| 2 | **Additional File** | `docs/InsightFlow-Presentation.pptx` | ✅ Complete |

---

## FOLDER STRUCTURE

```
InsightFlow-Submission/
│
├── mobile-app/
│   └── index.html              ← MANDATORY: Mobile app (upload link required)
│
├── web-app/
│   ├── index.html              ← OPTIONAL: Web app (deploy + share link)
│   └── agent-trace.html        ← Agent trace visual document
│
├── docs/
│   ├── README.md               ← MANDATORY: Full documentation
│   └── InsightFlow-Presentation.pptx  ← OPTIONAL: Additional file
│
└── traces/
    └── antigravity-trace-logs.md  ← MANDATORY: Compressed trace logs
```

---

## HOW TO DEPLOY

### Mobile App (Mandatory)
1. Upload `mobile-app/index.html` to Google Drive
2. Right-click → Share → "Anyone with the link can view"
3. Copy the link and submit

OR deploy to Netlify:
1. Go to app.netlify.com → "Deploy manually"
2. Drag `mobile-app/` folder
3. Copy the generated URL

### Web App (Optional)
Same steps as above but with `web-app/index.html`

### GitHub Repository
```bash
git init
git add .
git commit -m "InsightFlow — Antigravity Hackathon Challenge 1"
git remote add origin https://github.com/YOUR_USERNAME/insightflow
git push -u origin main
```
Make sure repository is **public**.

### ZIP for Trace Logs
```bash
zip -r InsightFlow-Traces.zip traces/ web-app/agent-trace.html
```

---

## QUICK DEMO FLOW (for judges)

1. Open `mobile-app/index.html` in browser
2. Click **"Sales Decline"** chip to load sample
3. Click **"Run Agent Pipeline"**
4. Watch pipeline animate (6 steps)
5. Review Results tab: Insights → Impact → Actions → Simulation → Metrics
6. Switch to Trace tab to see Antigravity decision log
7. Repeat with different samples to show domain flexibility

---

## SOLUTION SUMMARY

**InsightFlow** is a fully agentic AI system that:

- **Ingests** any unstructured content (text, report, article, memo)
- **Extracts** non-trivial insights with severity scoring
- **Analyzes** business impact with timeframe estimation
- **Generates** ranked, domain-relevant actions
- **Simulates** execution via mock APIs with terminal logs
- **Measures** outcomes with before/after state and 4 metrics

All orchestrated by **Google Antigravity** as the central reasoning and execution layer.

---

*InsightFlow · Google Antigravity Hackathon 2025 · Challenge 1 · Team InsightFlow*
