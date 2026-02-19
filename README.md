# JustAskGen

Single-page site for [JustAskGen](https://github.com/orgs/JustAskGen) — personalized OpenClaw agents, hosted securely and privately. GenX-coded assistance for the agentic revolution.

## Local preview

Open `index.html` in a browser, or serve the folder locally:

```bash
# Python
python3 -m http.server 8000

# Node (npx)
npx serve .
```

Then visit `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a new repo under the [JustAskGen org](https://github.com/orgs/JustAskGen) named **`JustAskGen.github.io`** (so the site is available at `https://justaskgen.github.io`).
2. Push this folder to the default branch (e.g. `main`).
3. In the repo: **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` (or your default) → Root → Save.
4. After a few minutes, the site will be live at `https://justaskgen.github.io`.

## Custom domains (justaskgen.com & justaskgen.ai)

GitHub Pages allows **one custom domain per site**. This repo is set up to use **justaskgen.com** as the primary domain. You can then point **justaskgen.ai** to the same site by redirecting it to justaskgen.com at your DNS provider.

### 1. GitHub: set the custom domain

1. In the repo: **Settings → Pages**.
2. Under **Custom domain**, enter: `justaskgen.com`
3. Click **Save**. (GitHub will use the existing `CNAME` file or create one.)
4. When DNS is correct, enable **Enforce HTTPS** (may take up to 24 hours to appear).

If you prefer **justaskgen.ai** as the primary URL, change the **Custom domain** to `justaskgen.ai` and replace the contents of the `CNAME` file with `justaskgen.ai` only. Then use the DNS steps below for .ai as apex and redirect .com → .ai instead.

### 2. DNS for justaskgen.com (apex)

At the registrar or DNS provider for **justaskgen.com**, add these records so the root domain points to GitHub Pages:

**A records** (apex `justaskgen.com`):

| Type | Name/Host | Value |
|------|-----------|--------|
| A    | `@`       | `185.199.108.153` |
| A    | `@`       | `185.199.109.153` |
| A    | `@`       | `185.199.110.153` |
| A    | `@`       | `185.199.111.153` |

**Optional — www subdomain** (so `www.justaskgen.com` works and redirects):

| Type  | Name/Host | Value                |
|-------|-----------|----------------------|
| CNAME | `www`     | `JustAskGen.github.io` |

Remove any other A or CNAME records for `@` that might conflict (e.g. default parking page).

### 3. DNS for justaskgen.ai (redirect to justaskgen.com)

You want **justaskgen.ai** and **www.justaskgen.ai** to send visitors to **https://justaskgen.com**.

- **Option A — Redirect at DNS provider**  
  Many registrars (GoDaddy, Namecheap, Google Domains, Cloudflare, etc.) offer “URL redirect,” “forwarding,” or “redirect” for the domain. Add a **permanent (301) redirect** from `justaskgen.ai` → `https://justaskgen.com` (and optionally `www.justaskgen.ai` → `https://justaskgen.com`).

- **Option B — Use the same GitHub Pages site for both**  
  GitHub’s CNAME file only supports one custom domain. You cannot have both apex domains served by the same repo. So the standard approach is: one domain in CNAME (justaskgen.com), the other redirects.

After DNS propagates (often 5–60 minutes, up to 24 hours), open `https://justaskgen.com` to confirm. Then test `https://justaskgen.ai` and ensure it redirects to `https://justaskgen.com`.

### 4. Verify

- **Apex:** `dig justaskgen.com +noall +answer -t A` should list the four GitHub IPs above.
- **www:** `dig www.justaskgen.com +noall +answer` should show a CNAME to `JustAskGen.github.io`.

## Waiting list & mailing list

The “Get on the Waiting List” form collects emails and an optional “Stay up to date” checkbox (mailing list). It’s wired to [Formspree](https://formspree.io) so it works on static hosting.

1. Sign up at [formspree.io](https://formspree.io) and create a new form.
2. Copy your form ID (e.g. `abcxyzqw` from `https://formspree.io/f/abcxyzqw`).
3. In `index.html`, replace `YOUR_FORM_ID` in the form `action` with your form ID:
   `action="https://formspree.io/f/YOUR_FORM_ID"` → `action="https://formspree.io/f/abcxyzqw"`.

Submissions will appear in your Formspree dashboard and can be exported (e.g. to a spreadsheet or mailing tool). The “Stay up to date” checkbox is sent as `stay_up_to_date: yes` when checked so you can filter mailing-list signups.

## Project rules

Project-level context for JustAskGen is in `.cursor/rules/justaskgen-business.mdc` so Cursor chats keep the business and product context in mind.
