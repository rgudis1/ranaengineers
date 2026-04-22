# Rana Engineers — Static Website

Plain HTML / CSS / JS rebuild of ranaengineers.com, ready to deploy on **AWS Amplify** with the existing Route 53 domain.

## Structure

```
.
├── index.html              Home
├── services.html
├── projects.html           [contains TODO placeholders]
├── about.html              [contains TODO placeholders]
├── contact.html            [contains TODO placeholders + form access key]
├── blog/
│   ├── index.html
│   ├── top-construction-trends.html
│   ├── budgeting-101.html
│   ├── planning-guide.html
│   └── plan-and-budget.html
├── css/styles.css
├── js/main.js
├── images/                 14 images recovered from the live WordPress server
└── amplify.yml             AWS Amplify build spec
```

## Before you deploy — fill in placeholders

Search each HTML file for `TODO` or the string `(000) 000-0000`. You'll find:

1. **Contact info** (email / phone / address) — appears in the footer of every page and in `contact.html`
2. **About Us** — team bio paragraph is a placeholder in `about.html`
3. **Projects** — 6 placeholder project cards in `projects.html` need real titles, locations, and descriptions
4. **Contact form access key** — `contact.html` has `value="YOUR_ACCESS_KEY"` near the `<form>`. Get a free key from <https://web3forms.com/> (250 submissions/month free) and paste it in — the form will start emailing you submissions. Alternative: use [Formspree](https://formspree.io/).

The site will look and function fine without these filled in — but those TODOs are what makes it "yours."

## Deploy to AWS Amplify — two options

### Option A: Drag-and-drop (fastest, no Git needed)

1. Zip the entire project folder (everything inside `ranaengineers-site/`, including `index.html` at the root of the zip).
2. Go to <https://console.aws.amazon.com/amplify/> → **New app** → **Deploy without Git provider**.
3. App name: `rana-engineers`. Environment name: `production`. Drag your zip file in.
4. Amplify uploads and deploys. You get a URL like `https://production.d1xxxx.amplifyapp.com` in ~1 minute.

### Option B: Connect a Git repo (recommended — auto-deploys on every commit)

1. Create a Git repo on GitHub (or CodeCommit / GitLab / Bitbucket) and push this folder to it.
2. Amplify console → **New app** → **Host web app** → pick your Git provider → authorize → choose the repo + branch.
3. On the build-settings step, Amplify will auto-detect `amplify.yml`. Leave defaults, click **Next → Save and deploy**.
4. Every `git push` now triggers a new deploy.

## Connect your domain (ranaengineers.com on Route 53)

After the site is live on the `*.amplifyapp.com` URL:

1. In Amplify console → your app → **Hosting → Custom domains** → **Add domain**.
2. Type `ranaengineers.com`. Because your domain is already in Route 53 **in the same AWS account**, Amplify will **auto-create the DNS records** for you — just click confirm.
3. Amplify provisions a free ACM SSL certificate. This takes 5–30 minutes to validate.
4. Once verified, `https://ranaengineers.com` and `https://www.ranaengineers.com` both serve this site.

**Important:** this replaces the current `ranaengineers.com` → iPage redirect. You do **not** need to change your nameservers — Route 53 is already authoritative. You just need to update the records (which Amplify does for you). The old iPage site will stop resolving once the DNS change propagates.

## Local preview

To see the site locally before deploying:

```bash
cd ranaengineers-site
python3 -m http.server 8000
# then open http://localhost:8000
```

## What content was recovered vs. what wasn't

**Recovered from the broken WordPress site:**
- Full homepage copy and hero imagery
- Full services-page content (all 12 services + Traffic Engineering sub-sections + achievements + foundation inspection)
- All 4 blog posts with full body text
- 14 images (logo, hero building, project photos, stock photography)

**Could not be recovered (was only in the broken WP database):**
- About Us page body — a generic placeholder is in `about.html`
- Projects page — 6 generic placeholder cards are in `projects.html`
- Specific contact info (email / phone / address)
- Exact team / bio content

## Notes

- Everything here is plain HTML — no build step, no Node, no bundler. You can edit any `.html` or `.css` file with any text editor.
- The header and footer are duplicated across pages. If you change one (e.g., add a nav item), update all of them. A `grep -rn "nav class=" *.html blog/*.html` will find every copy.
