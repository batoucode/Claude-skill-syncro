# Pack Premium — delta sur le Pack Business

**Inclut : tout le Pack Business + blog + design premium + Google Business Profile + maintenance
prioritaire 1 an.**

- Pages : 10+ (au lieu de 3-5)
- Blog / Actualités intégré
- Design sur mesure premium
- SEO renforcé + Google Business Profile
- Maintenance & mises à jour prioritaires

## Structure (10+ pages)

### Accueil (`/`)
- Header + Hero Section
- Services rapides (4-6)
- Pourquoi nous (4 raisons)
- Galerie photo (12-24 images) avec lien « Voir tous »
- Avis clients (6-10) avec lien « Tous les avis »
- Blog : 3 derniers articles avec lien « Lire le blog »
- Localisation (Google Maps)
- CTA Contact
- Footer

### Pages métier
- `/services` — Listing 4-6 services
- `/services/[slug]` — Détail service (titre, description 500+ caractères, photos spécifiques,
  CTA devis)
- `/galerie` — Galerie complète 12-24 images, filtrage catégories (optionnel), lightbox
- `/blog` — Listing articles avec pagination
- `/blog/[slug]` — Détail article (titre, date, auteur, catégorie, contenu, image, articles liés)
- `/a-propos` — Présentation entreprise, équipe (photos), valeurs, certifications
- `/contact` — Formulaire sécurisé + carte Google + horaires

### Pages légales
- `/mentions-legales` — complet
- `/politique-confidentialite` — complet
- `/cgv` — Conditions générales de vente/service (obligatoire B2C)

### Pages bonus (optionnel, inclus dans le « 10+ »)
- `/expertise` ou `/ressources` — articles/guides approfondis
- `/faq` — questions fréquentes
- `/blog/categorie/[categorie]` — archive par catégorie

## Arborescence additionnelle (par rapport à `pack-business.md`)

```
app/
  services/[slug]/page.tsx        → Détail service

  blog/
    page.tsx                      → Listing articles
    [slug]/page.tsx                → Détail article
    categorie/[categorie]/page.tsx (optionnel)

  cgv/page.tsx

  api/
    blog/search/route.ts           (optionnel : recherche articles)

components/
  sections/BlogPreviewSection.tsx
  ui/BlogCard.tsx

lib/
  blog.ts                          (si articles statiques : parsing frontmatter)

public/
  images/blog/                     (images articles)
  images/about/                    (photos équipe)

content/
  blog/                            (si articles en Markdown)
    article-01.md
    article-02.md
    ...
```

## Sécurité & conformité spécifiques

Voir sections « Spécificités Pack Premium » dans `securite.md` (blog statique ou base de données
sans injection, modération commentaires, pas d'upload non validé) et `conformite.md` (contenu
blog original, CGV obligatoires).

## Checklist de livraison — Pack Premium

### ✅ Fonctionnel
- [ ] 10+ pages complètes, navigation cohérente
- [ ] Services + galerie + blog + pages légales + CGV
- [ ] Articles blog : 5+ démo avec catégories, dates, auteurs
- [ ] Galerie : 12-24 images, lightbox zoom
- [ ] Recherche blog (optionnel mais conseillée)
- [ ] Google Maps embed fonctionnel
- [ ] Header sticky, burger accessible
- [ ] Métadata SEO + OpenGraph + JSON-LD `LocalBusiness` + `BlogPosting`
- [ ] `npm run build` sans erreur ni warning TS

### 🔐 Sécurité
- [ ] Tous les contrôles du Pack Business (voir `securite.md`)
- [ ] Articles blog : aucune injection possible (pas de `eval`, requête paramétrée si DB)
- [ ] Aucun upload utilisateur non validé
- [ ] Commentaires blog (si présents) : modération avant affichage
- [ ] Recherche blog : indexée statiquement OU requête sécurisée

### ⚖️ Légal
- [ ] Checklist commune + Business (voir `conformite.md`)
- [ ] Articles blog : 100% originaux ou libres de droits (CC mentionné)
- [ ] Galerie + images blog : **100% autorisées**
- [ ] Mentions légales + Politique de confidentialité + **CGV** complètes
- [ ] Auteurs blog indiqués + dates

## Interdictions absolues additionnelles

8. Contenu blog copié d'un tiers
9. Injection SQL ou requête non paramétrée
10. Upload utilisateur non validé

## Inclusions Premium (rappel commercial)

✅ Design sur mesure (3 couleurs + animations fluides)
✅ Blog/Actualités intégré (5+ articles, catégories, dates)
✅ Pages légales complètes (CGV + Confidentialité + Mentions)
✅ Google Business Profile optimisé
✅ SEO renforcé (sitemap.xml, robots.txt, structured data, rich snippets)
✅ Maintenance & mises à jour prioritaires **1 an**
✅ Support technique préférentiel
✅ Animations & micro-interactions fluides
