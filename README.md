# Growth Lab — AI Product Intelligence Suite

Two AI-powered tools for product and growth teams, built with Next.js + Claude.

## Tools

- **User Insight Analyzer** — paste interviews or upload .txt/.pdf files, get structured insights: motivations, pain points, feature opportunities, growth messaging, themes, quotes, and recommendations.
- **Growth Experiment Lab** — describe your product and growth goal, get a prioritized backlog of acquisition, activation, and referral experiments with impact/ease/learning scores.

---

## Deploy to Vercel in 5 minutes

### 1. Clone or download this project

```bash
git init
git add .
git commit -m "Initial commit"
```

### 2. Push to GitHub

Create a new repo at github.com/new, then:

```bash
git remote add origin https://github.com/YOUR_USERNAME/growth-lab.git
git push -u origin main
```

### 3. Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and click **Add New Project**
2. Import your GitHub repo
3. In **Environment Variables**, add:
   - Key: `ANTHROPIC_API_KEY`
   - Value: your key from [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)
4. Click **Deploy**

That's it — your app will be live at `https://your-project.vercel.app`.

---

## Run locally

```bash
# 1. Install dependencies
npm install

# 2. Create your local env file
cp .env.example .env.local
# Edit .env.local and paste your ANTHROPIC_API_KEY

# 3. Start the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## Architecture

```
src/
  app/
    page.tsx              # Home — tool switcher
    layout.tsx            # Root layout + fonts
    globals.css           # Global styles
    api/
      analyze/route.ts    # POST /api/analyze  → User Insight Analyzer
      experiments/route.ts # POST /api/experiments → Growth Experiment Lab
  components/
    InsightAnalyzer.tsx   # Full insight analyzer UI
    ExperimentLab.tsx     # Full experiment lab UI
```

The API key lives exclusively on the server (Next.js API routes). It is never exposed to the browser.

---

## Customization

- **Model**: Change `claude-sonnet-4-20250514` in either API route to use a different Claude model.
- **Prompts**: Edit the `SYSTEM` constant in each API route to tune output style or add new fields.
- **Styling**: Colors are defined as CSS variables in `globals.css`.
