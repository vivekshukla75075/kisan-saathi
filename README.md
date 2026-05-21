# 🌾 Kisan Saathi — Deployment Guide

## Project Structure
```
kisan-saathi/
├── index.html        ← Main app (frontend)
├── vercel.json       ← Vercel configuration
├── api/
│   └── chat.js       ← Secure AI backend (API key yahan hai)
└── README.md
```

---

## Step-by-Step Deployment

### STEP 1 — GitHub Par Upload Karo

1. GitHub.com open karo → Login karo
2. "New Repository" click karo
3. Name: `kisan-saathi`
4. Public rakho → "Create Repository"
5. "uploading an existing file" click karo
6. Teen files upload karo:
   - `index.html`
   - `vercel.json`
   - `api/chat.js` (pehle `api` folder banao)
7. "Commit changes" click karo

---

### STEP 2 — Vercel Account Banao

1. vercel.com open karo
2. "Sign Up" → "Continue with GitHub"
3. GitHub account se connect ho jaayega

---

### STEP 3 — Project Deploy Karo

1. Vercel dashboard mein "Add New Project"
2. GitHub se `kisan-saathi` repo select karo
3. "Deploy" click karo
4. 2-3 minute mein deploy ho jaayega

---

### STEP 4 — API Key Add Karo (IMPORTANT)

1. Vercel Dashboard → Aapka project
2. "Settings" tab → "Environment Variables"
3. Yeh add karo:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** `sk-ant-...` (aapki key)
4. "Save" click karo
5. "Deployments" tab → "Redeploy" karo

---

### STEP 5 — Live URL Milega

```
https://kisan-saathi.vercel.app
```

Yeh URL share karo kisanon ke saath! 🎉

---

## API Key Kahan Se Milegi?

1. console.anthropic.com open karo
2. Login karo (ya account banao)
3. "API Keys" → "Create Key"
4. Key copy karo → Vercel mein paste karo

---

## Security ✅

- API key sirf Vercel server pe hai
- Browser ko kabhi nahi dikhegi
- Koi bhi misuse nahi kar sakta
