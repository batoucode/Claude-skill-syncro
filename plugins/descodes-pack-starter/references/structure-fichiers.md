# Arborescence de fichiers — Pack Starter v2.0

```
starter-secure/
├── README.md
├── STRUCTURE.txt
├── .github/workflows/deploy.yml          (optionnel : CD Vercel)
├── .vscode/settings.json
│
├── app/
│   ├── layout.tsx                        (next/font, metadata, lang="fr")
│   ├── globals.css                       (Tailwind v4 + @theme)
│   ├── page.tsx                          (accueil : assemble les sections)
│   ├── error.tsx                         (page erreur globale, message générique)
│   ├── not-found.tsx                     (page 404)
│   ├── robots.ts
│   ├── sitemap.ts
│   ├── mentions-legales/page.tsx
│   ├── politique-confidentialite/page.tsx
│   └── api/contact/route.ts              (Zod + honeypot + rate limit + Turnstile)
│
├── components/
│   ├── Header.tsx
│   ├── Footer.tsx
│   ├── sections/
│   │   ├── HeroSection.tsx
│   │   ├── ServicesSection.tsx
│   │   ├── WhyUsSection.tsx
│   │   ├── TestimonialsSection.tsx
│   │   └── ContactSection.tsx
│   └── ui/
│       ├── Button.tsx
│       ├── Field.tsx
│       └── Card.tsx
│
├── lib/
│   ├── constants.ts                      (données client, typées, readonly)
│   ├── validation.ts                     (schémas Zod : contactSchema)
│   ├── sanitize.ts                       (stripCRLF, escapeHtml)
│   └── ratelimit.ts                      (Upstash rate limit)
│
├── doc/
│   ├── PAGES.md
│   ├── COMPONENTS.md
│   ├── SECURITY.md
│   ├── CONTACT_FORM.md
│   ├── DEPLOYMENT.md
│   ├── CONFIG.md
│   └── TROUBLESHOOTING.md
│
├── public/favicon.ico
├── styles/globals.css
│
├── .env.example
├── .env.local                            (LOCAL ONLY, jamais commité)
├── .gitignore
│
├── middleware.ts                         (CSP + nonce aléatoire)
├── next.config.ts                        (headers sécurité)
├── tsconfig.json                         ("strict": true, "noUncheckedIndexedAccess")
├── tailwind.config.ts
├── postcss.config.js
├── package.json                          (dépendances : 10 max)
├── package-lock.json                     (commité)
└── .prettierrc                           (optionnel)
```

## Stats de référence

- Pages : 1 (one-page) + 2 (légales)
- Sections : 6 (Hero, Services, WhyUs, Testimonials, Contact, Footer)
- Composants : 8 (Header, Footer, 5 sections, 3 UI)
- Routes API : 1 (`/api/contact`)
- Dépendances : ~10 (strict, voir liste blanche dans `securite.md`)

## Installation type

```bash
git clone <repo-template>
cd <projet>
npm ci
cp .env.example .env.local
# éditer .env.local avec les vraies clés (Resend, Turnstile, Upstash)
npm run dev
npm run build
```

## Déploiement Vercel

```bash
git init && git add . && git commit -m "initial commit"
git remote add origin https://github.com/descodes/<client-site>.git
git push -u origin main
# Connecter à Vercel via GitHub, configurer les variables d'environnement
# Ajouter le domaine client dans Vercel Dashboard → Domains
# Vérifier SPF/DKIM/DMARC (Resend domain verification)
```

Voir aussi la skill `vercel-deploy` pour l'automatisation du déploiement.
