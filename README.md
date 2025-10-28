# Flowbuilt Business Tools – $0 Starter

Deploy a multi‑page store with a help chatbot, powered by Cloudflare Pages (free) and a Cloudflare Worker proxying OpenAI. Product delivery is handled by Lemon Squeezy/Gumroad links (free to start).

## Quick Start (≈15 minutes)

1) **Host the site**
- Create a GitHub repo and upload this folder’s contents.
- In Cloudflare Pages, “Connect to Git”, select the repo, and deploy (no build needed).
  _Or_: Drag‑and‑drop this folder in Pages “Upload Assets”.

2) **Enable the help chatbot (Worker)**
- In Cloudflare Dashboard → Workers → Create → “flowbuilt-help”. Paste `worker/worker.js`.
- Add secret: `OPENAI_API_KEY`.
- Deploy. Copy your Worker URL (e.g., `https://flowbuilt-help.yourname.workers.dev`).
- In `/assets/app.js`, replace `<your-workers-subdomain>` with your value and redeploy Pages.

3) **Payments & delivery (no monthly cost)**
- Use Lemon Squeezy or Gumroad to host files and create product “Buy” links.
- Replace each `pay_button_html` in `assets/products.json` with your buy URL.
- Customers will receive a **secure download email** after purchase.

> Want to self‑host gated downloads? Use Stripe Checkout + a webhook to Resend email + Supabase Storage (all have free tiers).

4) **Customize products**
- Edit `assets/products.json` (names, prices in cents, features, images).
- Add more pages or sections as needed. Tailwind is already loaded via CDN.

5) **Ship your tools**
- Each tool should include: an n8n `.json`, a “Build with AI” prompt, and a `README.md` checklist. Put the ZIP in your seller platform.

## Security note
Do **not** expose your OpenAI key on the client. Always call it via the Worker proxy. If you self‑host files, only generate signed download URLs after verified payment on the server side.

---

© Flowbuilt Business Tools
