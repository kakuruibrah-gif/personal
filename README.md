# ibrahk.dev — Administration Guide

Your portfolio is a single self-contained `index.html` plus a `photos/` folder (and an optional `videos/` folder). No databases, no server code, nothing to patch — administering it is editing files and re-uploading.

---

## 1. The 2-minute setup before going live

Open `index.html` in any text editor, search for `CONTACT CONFIG`, and fill in:

```js
var CONFIG={
  email:'you@example.com',     // your real inbox
  whatsapp:'2547XXXXXXXX',     // digits only, no + or spaces
  linkedin:'your-handle',      // linkedin.com/in/<this>
  github:'your-username',      // github.com/<this>
  x:'your-handle',             // optional — leave '' to hide the link
  tz:3                         // your UTC offset (number) or '' to hide the clock
};
```

Everything on the site — the WhatsApp bubble, contact rows, footer links, form delivery, the "Copy email" command, the downloadable contact card — is generated from this block.

## 2. How messages reach you (no admin panel needed)

| Channel | Where the message arrives |
| --- | --- |
| Contact form → WhatsApp | Your WhatsApp, as a normal chat, pre-filled with sender + topic |
| Contact form → Email | Your inbox (opens the visitor's mail app, addressed to you) |
| Copy message | Visitor pastes it into any channel |
| WhatsApp bubble / rows | Direct chat with you |

**Check them like any personal account**: your WhatsApp app and your email inbox. There is nothing else to log into. Optional upgrade: if you host on **Netlify**, you can also enable Netlify Forms (free tier, 100 submissions/month) for an in-dashboard inbox — add `name="contact" method="POST" data-netlify="true"` to the `<form>` tag and remove the JavaScript `submit` handler, then redeploy.

## 3. Updating content

- **Photos** — replace files in `photos/` keeping the same names (`family-dinner.jpg`, …). To add or retitle entries, edit the `PHOTOS` list near the bottom of the script.
- **Videos** — create a `videos/` folder next to `index.html` with `demo-reel.mp4`, `project-walkthrough.mp4`, `security-talk.mp4` (each under ~25 MB). Cards auto-detect the files. Or paste a YouTube ID into `embed:` to stream instead.
- **Projects, testimonials, FAQ, blog teasers** — plain text in the HTML/`PROJECTS` array; edit, save, re-upload.
- After editing, re-upload the whole folder (step 4). Test locally by double-clicking `index.html` first.

## 4. Deploying (free hosting — pick one)

| Host | Cost | How | Best for |
| --- | --- | --- | --- |
| **Netlify** | Free | Drag the folder onto app.netlify.com/drop | Fastest first deploy, instant HTTPS + subdomain |
| **GitHub Pages** | Free | Push to a repo → Settings → Pages → deploy from `main` | Permanent portfolio + version history (recommended) |
| **Cloudflare Pages** | Free | Connect a Git repo (or direct upload) | Fastest global CDN + free privacy-friendly analytics |
| **Vercel** | Free (hobby) | Connect a Git repo | Also excellent; hobby tier is for personal sites |

**Recommended: GitHub Pages** for a portfolio you'll keep (every change is versioned in git, one `git push` redeploys), with **Netlify Drop** as the 60-second option when you want it live right now.

After the first deploy, note the URL and put it into:
- `<link rel="canonical">` (add it in `<head>`) and the `url` field of the JSON-LD block,
- a social preview image: add `<meta property="og:image" content="https://your-url/og-cover.jpg">` (a 1200×630 jpg in the site folder).

## 5. Ongoing administration checklist

1. **Weekly (1 min)** — open the live site on your phone; confirm WhatsApp bubble works and the local-time clock ticks.
2. **Analytics (free)** — Cloudflare Pages has built-in Web Analytics. On GitHub Pages/Netlify, add [GoatCounter](https://www.goatcounter.com) (free for non-commercial) or Cloudflare Analytics with a small script tag — it respects privacy and needs no cookie banner.
3. **Uptime (free)** — [UptimeRobot](https://uptimerobot.com) free monitor on your URL; emails you if the site is ever down.
4. **Backups** — the copy in this `download/` folder is your master. If you use GitHub, the repo *is* the backup. Otherwise zip the folder monthly.
5. **Search engines** — submit your URL in Google Search Console (free) once live; the site already ships schema.org structured data, meta description and Open Graph tags.
6. **Trust maintenance** — the page is static: no passwords to rotate, no plugins to update, nothing to be exploited server-side. Your only job is keeping content current.

## 6. Troubleshooting

- **A link shows a "not configured" toast** — a `CONFIG` field is still `''`. Fill it in.
- **Video card shows a number instead of playing** — the file isn't in `videos/` or the name doesn't match.
- **Photo tiles show placeholders** — images missing from `photos/` or renamed.
- **Theme looks wrong for someone** — it auto-follows their system preference; the toggle overrides it, and the choice is remembered.
- **Everything else** — press Ctrl+K (or /) on the site to jump anywhere; the command palette lists every section and action.
