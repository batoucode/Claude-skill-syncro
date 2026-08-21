# Pages & Sections — Pack Starter

Pack Starter = **1 page unique** (one-page) + 2 pages légales.

La page d'accueil (`app/page.tsx`) assemble 6 sections scrollables + header sticky + footer.

## Accueil (`/`) — `app/page.tsx`

Sections dans l'ordre de scroll :

1. **Header (sticky)** : Logo, Nav (Services, Pourquoi nous, Avis, Contact), burger menu mobile (accessible clavier, `aria-expanded`, Échap ferme, focus piégé)

2. **HeroSection** (`#hero`) : titre principal, sous-titre/baseline, CTA primaire (`tel:` avec `PHONE_E164`), CTA secondaire (ancre `#contact`), image/illustration

3. **ServicesSection** (`#services`) : titre "Nos services", grille 3-4 cartes (icône, titre, description courte)

4. **WhyUsSection** (`#pourquoi-nous`) : titre "Pourquoi nous", 3 cartes (icône, titre argument, description réassurance) — arguments **vérifiables**, pas d'allégation sans preuve

5. **TestimonialsSection** (`#avis`) : voir règle stricte "zéro avis fictif" dans `conformite.md`. Si avis réels : texte/citation, nom client, métier/ville, note (optionnel)

6. **ContactSection** (`#contact`) : formulaire sécurisé (nom, email, message, honeypot caché `company`, timestamp caché `ts`, widget Turnstile, checkbox consentement RGPD non pré-cochée) + coordonnées en parallèle (phone + email)

7. **Footer** : liens légaux (Mentions, Confidentialité), crédit "DesCodes", liens sociaux (optionnel), coordonnées

## Mentions légales (`/mentions-legales`)

Contenu obligatoire (LCEN art. 6-III) — détail complet dans `conformite.md`.

## Politique de confidentialité (`/politique-confidentialite`)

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

### ServicesSection

```tsx
export default function ServicesSection() {
  return (
    <section id="services" className="py-20">
      <h2 className="text-3xl font-bold mb-12">Nos services</h2>
      <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
        {SERVICES.map((service) => (
          <Card key={service.id}>
            <div className="text-4xl mb-4">{service.icon}</div>
            <h3 className="text-xl font-bold">{service.title}</h3>
            <p className="text-gray mt-2">{service.description}</p>
          </Card>
        ))}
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

Breakpoints Tailwind : mobile (0-639px défaut), tablet `md:` (640px+), desktop `lg:` (1024px+), large `xl:` (1280px+). Toutes les sections adaptent colonnes, tailles de texte, padding/margin, menu (burger sur mobile).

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
