# dchyland.com — David Hyland

Personal site for David Hyland (IEOR, Binghamton University).
Static site: one HTML file, no build step, no dependencies.

## Files
- `index.html` — the whole site (styles inline)
- `resume.pdf` — add David's resume with this exact filename; the
  "Download Résumé" button already points to it
- `CNAME` — tells GitHub Pages the custom domain (dchyland.com)

## Before publishing — fill in the TODOs
Search `index.html` for `TODO`. Main ones:
1. About paragraph in David's own words
2. Graduation year, GPA (if 3.0+)
3. Real projects (class projects count) — replace the 3 placeholders
4. Skills trimmed to what he can defend in an interview
5. Coursework actually taken
6. LinkedIn URL
7. Drop in `resume.pdf`

## Publish on GitHub Pages (free)
1. Create a repo (e.g. `dchyland.com`) under Steven's GitHub account.
2. Push these files to the repo root.
3. Repo Settings → Pages → Source: deploy from branch `main`, root `/`.
4. Settings → Pages → Custom domain: `dchyland.com` (the CNAME file
   does this too). Wait for the DNS check, then enable
   "Enforce HTTPS".

## Point Namecheap DNS at GitHub Pages
In Namecheap → Domain List → dchyland.com → Advanced DNS:
- A record, host `@`, value `185.199.108.153`
- A record, host `@`, value `185.199.109.153`
- A record, host `@`, value `185.199.110.153`
- A record, host `@`, value `185.199.111.153`
- CNAME record, host `www`, value `<github-username>.github.io`
Remove any default parking/redirect records that conflict.
DNS usually propagates within an hour; HTTPS cert can take a bit longer.

## Email forwarding (optional, free)
Namecheap → dchyland.com → Domain → Redirect Email:
`david@dchyland.com` → David's real inbox.
Note: Namecheap email forwarding and the DNS records above coexist fine.

## Ownership / transfer later
- Domain stays registered to Steven (auto-renew ON) until David wants it.
- Transfer options when ready: push domain to David's Namecheap account
  (free, instant) and/or transfer the GitHub repo to his account.
- Interim: add David as a collaborator on the repo so he can edit.

## Editing
Open `index.html` in any editor (or hand the folder to Claude Code).
Everything — text, colors, layout — is in that one file.
