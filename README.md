# Vishal Sharma Portfolio (React + Vite + Framer Motion + EmailJS)

```bash
npm install
cp .env.example .env     # Windows: copy .env.example .env
npm run dev              # http://localhost:5173
```

## EmailJS (receive contact messages by email)
1. https://dashboard.emailjs.com -> Email Services -> add Gmail -> copy **Service ID**.
2. Email Templates -> Create. Set **To Email** to your address, **Reply-To** to `{{from_email}}`.
   Subject: `Portfolio: {{subject}}`. Body can use:
   `{{from_name}}`, `{{first_name}}`, `{{last_name}}`, `{{from_email}}`, `{{subject}}`, `{{message}}`.
   Copy the **Template ID**.
3. Account -> General -> copy the **Public Key**.
4. Fill all three in `.env`, restart `npm run dev`.
5. Account -> Security: allow only your Netlify domain.

## Edit content
All text, projects, skills and links are in `src/data.js` (look for TODO comments).

## Deploy (Netlify)
Build command `npm run build`, publish directory `dist`. Add the three `VITE_EMAILJS_*`
variables in Site settings -> Environment variables. `public/_redirects` handles page routes.
