# NSE/BSE Earnings Screener + PEAD Signal

A live earnings screener for Indian equities (NSE + BSE) with YoY/QoQ comparison and PEAD signal analysis. Built with React + Vite frontend and Vercel serverless API routes.

---

## What this does

- Fetches **today's earnings announcers** from NSE, BSE, Trendlyne, and Moneycontrol (server-side, no CORS issues)
- Shows **last 7 days** of results with a date picker
- On-demand **quarterly financials** per stock (Revenue, PAT, EBITDA, EPS) with YoY and QoQ % change
- **PEAD signal**: STRONG BUY / BUY DRIFT / NEUTRAL / FADE / STRONG FADE derived from PAT trends
- Auto **fallback to Claude AI** when live sources are unavailable
- **Refresh button** + **Beat/Miss/Pending filters** + **search + sort**

---

## Step 1 — Get an Anthropic API Key (for Claude fallback)

1. Go to https://console.anthropic.com
2. Sign up / log in → click **API Keys** in the sidebar
3. Click **Create Key** → copy it (starts with `sk-ant-...`)
4. Keep it safe — you'll paste it in Vercel in Step 3

> The Claude API is used ONLY when NSE/BSE/Trendlyne return no data (fallback). Usage will be minimal.

---

## Step 2 — Deploy to Vercel

### Option A: Drag and drop (easiest, no GitHub needed)

1. Go to https://vercel.com and sign up with your email (free)
2. From the Vercel dashboard, click **Add New → Project**
3. Click **"Import from your computer"** or look for **"Deploy without Git"**
4. Extract this ZIP file on your computer
5. Drag the entire `earnings-screener` folder into the Vercel upload area
6. Click **Deploy** — Vercel auto-detects Vite/React

### Option B: Via GitHub (recommended for updates)

1. Create a free GitHub account at https://github.com
2. Create a new repository (click **+** → New repository → name it `earnings-screener`)
3. Extract this ZIP, open a terminal in the folder, run:
   ```bash
   git init
   git add .
   git commit -m "Initial deploy"
   git remote add origin https://github.com/YOUR_USERNAME/earnings-screener.git
   git push -u origin main
   ```
4. Go to https://vercel.com → **Add New → Project**
5. Click **Import Git Repository** → select `earnings-screener`
6. Click **Deploy**

---

## Step 3 — Add your Anthropic API Key to Vercel

1. In your Vercel project dashboard, go to **Settings → Environment Variables**
2. Click **Add New**:
   - **Key**: `ANTHROPIC_API_KEY`
   - **Value**: paste your key (`sk-ant-...`)
   - **Environments**: check Production, Preview, Development
3. Click **Save**
4. Go to **Deployments** → click the three dots on your latest deploy → **Redeploy**

Your app is now live at something like: `https://earnings-screener-xyz.vercel.app`

---

## Step 4 — Embed in WordPress

1. Log in to your WordPress admin panel (`yoursite.com/wp-admin`)
2. Go to **Pages → Add New** (or edit an existing page)
3. Click the **+** button to add a block → search for **"Custom HTML"** → click it
4. Paste this into the HTML block:

```html
<iframe
  src="https://YOUR-VERCEL-URL.vercel.app"
  width="100%"
  height="900px"
  style="border: none; border-radius: 8px; display: block;"
  loading="lazy"
  title="NSE BSE Earnings Screener">
</iframe>
```

5. Replace `YOUR-VERCEL-URL` with your actual Vercel URL
6. Click **Publish** or **Update**

### Making it full-width in WordPress

If your theme has a narrow content column, add this to the same Custom HTML block above the iframe:

```html
<style>
  .entry-content { max-width: 100% !important; padding: 0 !important; }
  .wp-block-group { max-width: 100% !important; }
</style>
```

Or set the page template to **"Full Width"** (available in most themes under Page Attributes).

---

## Step 5 — Test it

1. Visit your WordPress page
2. The screener should load and show today's announcements
3. Click **LOAD ALL** or individual rows to fetch financials
4. Use the date tabs to browse the last 7 days

---

## Updating the app

If you used GitHub (Option B):
- Edit files locally → `git add . && git commit -m "update" && git push`
- Vercel auto-redeploys in ~60 seconds

If you used drag-and-drop (Option A):
- Make changes to the files → go to Vercel → **Add New → Project** → re-upload the folder

---

## Data sources (priority order)

| Source        | Data                              | Method            |
|---------------|-----------------------------------|-------------------|
| NSE           | Announcement list + financials    | Official API      |
| BSE           | Announcement list + financials    | Official API      |
| Trendlyne     | Results calendar                  | API               |
| Moneycontrol  | Results calendar                  | Internal API      |
| Claude AI     | Fallback for all above            | Anthropic API     |

---

## Troubleshooting

**Screener shows no announcements**
- It may be a weekend, market holiday, or outside results season (Jan-Feb, Apr-May, Jul-Aug, Oct-Nov)
- Try selecting a weekday from the last 7 days tabs

**"AI ESTIMATE" badge on financials**
- NSE/BSE APIs returned no data for that stock — Claude filled in based on knowledge
- Verify numbers on nseindia.com or bseindia.com before acting on them

**Vercel build fails**
- Make sure you uploaded the entire extracted folder (not the ZIP itself)
- Check Build Logs in Vercel → Settings → Deployments for the error message

**iframe not showing in WordPress**
- Some security plugins (Wordfence, etc.) block iframes — add Vercel domain to whitelist
- Try the plugin "Advanced iFrame" from WordPress plugin directory for more control

---

## Project structure

```
earnings-screener/
├── api/
│   ├── announcements.js    ← serverless: fetches today's result announcers
│   └── financials.js       ← serverless: fetches quarterly financials per stock
├── src/
│   ├── main.jsx            ← React entry point
│   ├── App.jsx             ← App shell
│   └── EarningsScreener.jsx ← Main UI component
├── index.html
├── vite.config.js
├── vercel.json             ← routing config
├── package.json
└── README.md
```

---

*For research purposes only. Not investment advice.*
