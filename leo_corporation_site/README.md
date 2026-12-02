# Leo Corporation Website

A responsive, static frontend for Leo Corporation with the supplied logo.

## Included
- Three navigation pages: Legal AI, Constitution, About Leo
- Demo legal chat (clearly marked; no live AI connection)
- Fine/ticket checklist (demo only; no legal conclusion)
- Constitution explorer with explicitly marked placeholder content
- Founder cards for the four co-founders
- Contact form demo (does not send or store messages)
- Responsive white, brown, and gold/orange styling

## Run locally
Open `index.html` in a browser, or use a local static server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy
This is a static site and can be deployed to GitHub Pages, Netlify, or Vercel.

### GitHub Pages
1. Create a new GitHub repository.
2. Upload all files in this folder (keep `assets/leo-logo.webp`).
3. In repository Settings → Pages, select deploy from the `main` branch and `/ (root)`.
4. Save and wait for GitHub Pages to publish.

## Before public launch
- Replace the sample constitutional article placeholders with verified official Georgian legal text and source links.
- Connect a secure AI backend (for example, Supabase Edge Functions) before claiming the AI is live.
- Add actual contact details and verified founder roles/biographies.
- Add a privacy policy and terms of use.
- Do not publish fabricated company metrics or legal claims.

## Logo
The supplied logo is located at `assets/leo-logo.webp` and is used in the navigation, hero, and footer.
