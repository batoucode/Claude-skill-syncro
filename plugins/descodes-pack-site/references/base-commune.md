# Base commune — présente dans les 3 packs (Starter, Business, Premium)

Cette base est **identique quel que soit le pack**. Le Pack Starter s'arrête ici ; Business et
Premium y ajoutent des pages (voir `pack-business.md` / `pack-premium.md`).

## Stack & structure fichiers (socle)

```
<nom-site>/
├── README.md
├── STRUCTURE.txt
├── .github/workflows/deploy.yml          (optionnel : CD Vercel)
├── .vscode/settings.json
│
├── app/
│   ├── layout.tsx                        (next/font, metadata, lang="fr")
│   ├── globals.css                       (Tailwind v4 + @theme)
│   ├── page.tsx                          (accueil)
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
├── package.json                          (dépendances : 10 max, liste blanche)
├── package-lock.json                     (commité)
└── .prettierrc                           (optionnel)
```

Business et Premium **ajoutent** des pages/composants à cette arborescence — voir leur fichier
respectif pour le détail exact.

## Pages & sections communes

### Accueil (`/`) — `app/page.tsx`

Sections dans l'ordre de scroll (présentes dans les 3 packs ; Business/Premium insèrent leurs
propres sections additionnelles autour de celles-ci) :

1. **Header (sticky)** : Logo, Nav, burger menu mobile (accessible clavier, `aria-expanded`,
   Échap ferme, focus piégé)
2. **HeroSection** (`#hero`) : titre principal, sous-titre/baseline, CTA primaire (`tel:` avec
   `PHONE_E164`), CTA secondaire (ancre ou lien `#contact`), image/illustration
3. **ServicesSection** (`#services`) : titre "Nos services", grille 3-4 cartes (icône, titre,
   description courte) — en Business/Premium, lien "En savoir plus" vers `/services`
4. **WhyUsSection** (`#pourquoi-nous`) : titre "Pourquoi nous", 3-4 cartes (icône, titre argument,
   description réassurance) — arguments **vérifiables**, pas d'allégation sans preuve
5. **TestimonialsSection** (`#avis`) : voir règle stricte "zéro avis fictif" dans `conformite.md`
6. **ContactSection** (`#contact`) : formulaire sécurisé (nom, email, message, honeypot caché
   `company`, timestamp caché `ts`, widget Turnstile, checkbox consentement RGPD non pré-cochée)
   + coordonnées en parallèle (phone + email)
7. **Footer** : liens légaux (Mentions, Confidentialité, CGV si Premium), crédit DesCodes (voir
   logo exact ci-dessous), liens sociaux (optionnel), coordonnées

## Footer — crédit DesCodes (obligatoire, toujours identique)

Ne jamais afficher un texte brut "Site par DesCodes". Le rendu est **toujours** celui-ci, sans
exception : le logo `</>` en orange, "DES" en bleu, "CODES" en orange.

```html
<a href={DESCODES_URL} target="_blank" rel="noopener noreferrer"
   className="inline-flex items-center gap-1.5 text-[11px] text-zinc-400 hover:text-zinc-600 transition-colors tracking-wide">
  Site réalisé par
  <span className="logo"><span className="orange">&lt;</span><span className="bleu">/</span><span className="orange">&gt;</span><span className="bleu">DES</span><span className="orange">CODES</span></span>
</a>
```

```css
.logo { font-weight: 700; }
.logo .orange { color: #ff6b35; }
.logo .bleu   { color: #2B99D6; }
```

Jamais d'autre icône, d'autre couleur, ou de texte brut à la place — y compris sur les pages
légales générées par la skill `legal-pages` (même footer, même lien, même logo).

### Mentions légales (`/mentions-legales`)

Contenu obligatoire (LCEN art. 6-III) — détail complet dans `conformite.md`.

### Politique de confidentialité (`/politique-confidentialite`)

Contenu obligatoire (RGPD art. 13) — détail complet dans `conformite.md`.

## Exemples de composants

### HeroSection

```tsx
export default function HeroSection() {
  return (
    <section id="hero" className="min-h-screen flex items-center justify-center bg-gradient">
      <div className="container">
        <h1 className="text-5xl md:text-7xl font-bold text-primary">{HERO_TITLE}</h1>
        <p className="text-xl text-gray mt-4">{HERO_SUBTITLE}</p>
        <div className="flex gap-4 mt-8">
          <Button href={`tel:${PHONE_E164}`} variant="primary">Appeler maintenant</Button>
          <Button href="#contact" variant="secondary">Demander un devis</Button>
        </div>
      </div>
    </section>
  );
}
```

### ContactSection

```tsx
export default function ContactSection() {
  return (
    <section id="contact" className="py-20 bg-light">
      <h2 className="text-3xl font-bold mb-12">Nous contacter</h2>
      <form action="/api/contact" method="POST" className="max-w-xl">
        <Field label="Nom" name="name" required />
        <Field label="Email" name="email" type="email" required />
        <Field label="Message" name="message" as="textarea" required />

        {/* Honeypot - hidden */}
        <input name="company" type="text" className="hidden" tabIndex={-1} autoComplete="off" />

        {/* Timestamp - hidden */}
        <input name="ts" type="hidden" value={Date.now()} />

        {/* Turnstile - anti-spam */}
        <Turnstile siteKey={NEXT_PUBLIC_TURNSTILE_SITE_KEY} />

        {/* Consent - visible, non pré-coché */}
        <label className="flex items-center gap-2 mt-4">
          <input type="checkbox" name="consent" required />
          <span className="text-sm">
            J'accepte que mes données soient utilisées pour traiter ma demande.
            <a href="/politique-confidentialite" className="text-primary underline">
              Politique de confidentialité
            </a>
          </span>
        </label>

        <Button type="submit" variant="primary" className="mt-6">Envoyer</Button>
      </form>
    </section>
  );
}
```

## Responsive

Breakpoints Tailwind : mobile (0-639px défaut), tablet `md:` (640px+), desktop `lg:` (1024px+),
large `xl:` (1280px+). Toutes les sections adaptent colonnes, tailles de texte, padding/margin,
menu (burger sur mobile) — dans les 3 packs.

## Données

Toutes les données client viennent de `lib/constants.ts` :

```typescript
export const HERO_TITLE = "Plomberie de qualité";
export const SERVICES = [
  { id: 1, icon: "🔧", title: "Dépannage", description: "..." },
];
export const TESTIMONIALS = [
  { name: "Jean", text: "Excellent service", city: "Tours" },
];
```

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
