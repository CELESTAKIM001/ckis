# CKIS Prototype — Christ the King Igembe Boys' Senior School

A **static prototype website** to share with the Chief Principal for review and planning.
Nothing here collects data or needs a backend — it is a pure front-end preview that runs
anywhere.

## Contents

| File | What it is |
|------|------------|
| `index.html` | The responsive prototype site (marked `noindex` so search engines skip it). |
| `CKIS-Uniform-Requirements-SAMPLE.pdf` | Sample uniform requirements sheet — crest, checklist, sample photo, watermarked **PROTOTYPE / NOT AN OFFICIAL DOCUMENT**. |
| `vercel.json` | Static config: clean URLs + basic security headers. |

## Deploy to Vercel (2 minutes, no account cost)

**Option A — drag & drop (fastest)**
1. Go to https://vercel.com/new
2. Drag this whole `ckis-prototype` folder onto the page (or zip it and upload).
3. Click **Deploy**. You get a link like `https://ckis-prototype.vercel.app` to send to the principal.

**Option B — Vercel CLI**
```bash
npm i -g vercel
cd ckis-prototype
vercel          # follow prompts; choose "static"
vercel --prod   # publish the production URL
```

**Option C — GitHub + Vercel (for later edits)**
1. Push this folder to a GitHub repo (e.g. on your `GEOPRAMTECHNOLOGIES` account).
2. In Vercel, **Add New → Project → Import** that repo. It auto-detects a static site.

After deploy the uniform sheet is reachable at:
`https://<your-app>.vercel.app/CKIS-Uniform-Requirements-SAMPLE.pdf`

## Notes
- This is a **draft for discussion**, not the school's live site. All content (contacts,
  uniform list, photos) are placeholders to be confirmed with the school office.
- No visitor data is collected. If the school later wants real analytics or an
  "express interest" form, that must be built **openly**, with a visible privacy notice
  and consent, in line with Kenya's Data Protection Act (2019). See the handover note.

_Prepared by GEOPRAM Technologies._
