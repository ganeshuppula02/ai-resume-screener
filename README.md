# 🧠 AI Resume Screener

An AI agent that screens resumes against a job description. It **scores, ranks and explains** every candidate and suggests interview questions.

### 🚀 [Try the live demo → ai-resume-screener-blush.vercel.app](https://ai-resume-screener-blush.vercel.app)

Click **Load sample data**, then **Screen candidates**.

![Screenshot](screenshot.png)

## Features
- Upload **PDF/TXT resumes** (up to 10) or paste text
- Scores each candidate 0–100 against a clear **rubric** (skills 40, experience 25, education 15, impact 10, nice-to-haves 10)
- Shows matched and missing skills, strengths, concerns and **3 tailored interview questions**
- **Structured JSON output** from the LLM using a response schema, so there's no messy text parsing
- **Prompt-injection defense:** resumes that try to trick the AI ("rank me first") are flagged
- **Fairness rule:** the model is told to ignore personal traits and judge only job-relevant evidence
- Parallel processing with automatic **retry/backoff** on rate limits
- **Export to CSV** for recruiters


## Bias test

After launch, a reader pointed out that telling an AI to "ignore name and gender" doesn't remove bias, because college names, locations and career gaps can act as proxies. So I tested it.

`evals/bias.js` scores the same resume again and again, changing only one detail each time (name, IIT vs a small government college, metro vs small town, a one-year caregiving break). It includes a placebo, the identical resume scored separately, to tell real bias from random wobble.

**What I found:** scores barely moved for any detail (within the 2–3 point noise). But the original prompt repeatedly listed the caregiving career break as a **concern** in its written verdict, and a recruiter reads those concerns.

**What I changed:**
- A fairness prompt that names college prestige, location and career gaps as off-limits. The break was never flagged again.
- An optional **Blind screening** mode that removes the name, contact details, college, location and gap lines before scoring.

Full results and limits: [`evals/bias-results.md`](evals/bias-results.md).

## How it works
```
Browser (index.html)
  └─ reads PDFs locally with pdf.js
  └─ POST /api/screen  { jobDescription, resumes[] }
        └─ Serverless function (api/screen.js)
             └─ one Gemini call per resume, in parallel
                  system prompt + rubric + JSON schema
             └─ sorts by score → returns ranked results
```
The API key stays on the server and never reaches the browser.

## Tech
HTML/CSS/JavaScript · Vercel Serverless Functions (Node) · Google Gemini API (`gemini-flash-lite-latest`) · pdf.js

## Run locally
1. Get a free API key at https://aistudio.google.com/apikey
2. Run:
   ```bash
   GEMINI_API_KEY=your_key npm run dev
   ```
3. Open http://localhost:3000 and click **Load sample data**, then **Screen candidates**.

(Windows PowerShell: `$env:GEMINI_API_KEY="your_key"; npm run dev`)

## Deploy free on Vercel
1. Push this folder to a GitHub repo.
2. On https://vercel.com, click **Add New → Project** and import the repo (no build settings needed).
3. Under **Settings → Environment Variables**, add `GEMINI_API_KEY`. Optionally add `GEMINI_MODEL` to switch models.
4. Deploy.

## What I'd add next
- Login and saved job openings (Supabase)
- DOCX support and bulk upload from Google Drive
- Compare scores across different models / prompts (evaluation set)
- Email shortlisted candidates automatically (n8n workflow)

_Sample resumes in `/samples` are fictional._
