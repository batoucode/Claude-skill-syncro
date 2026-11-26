# Pack Business — delta sur la base commune

**Inclut : toute la base commune (Starter) + pages séparées + galerie + Google Maps.**

- Pages : 3 à 5 (au lieu de 1)
- Galerie photo : 6-12 images
- Google Maps intégré
- SEO local optimisé

## Structure (3-5 pages)

### Page 1 : ACCUEIL (`/`)
- Header + Hero Section
- Services rapides (4-6 services avec lien « En savoir plus » → `/services`)
- Pourquoi nous (4 raisons clés **vérifiables**)
- Avis clients (voir règle stricte dans `conformite.md`)
- Localisation (embed Google Maps)
- CTA Contact fort
- Footer

### Page 2 : SERVICES (`/services`)
- Listing complet des services (4-6)
- Chaque service = card cliquable
- Description courte + icône
- CTA « Demander un devis »

### Page 3 : GALERIE (`/galerie`) — différenciation Business
- 6-12 photos de chantiers/réalisations **réelles et autorisées**
- Grille (3 colonnes min)
- Lightbox zoom intégré
- Métadonnées images (alt text SEO)
- Dossier : `public/images/gallery/` — convention : `chantier-01.jpg`, etc.

### Page 4 : CONTACT (`/contact`)
- Formulaire sécurisé (identique au socle commun)
- Coordonnées directes en parallèle
- Embed Google Maps
- Horaires d'ouverture (optionnel)
- Liens sociaux (optionnel, `rel="noopener noreferrer"`)

### Page 5 [OPTIONNEL] : À PROPOS (`/a-propos`)
- Présentation courte entreprise
- Équipe (photos sous licence commerciale autorisées)
- Valeurs / engagement

### Pages légales
Identiques au socle commun (`/mentions-legales`, `/politique-confidentialite`).

## Arborescence additionnelle (par rapport à `base-commune.md`)

```
app/
  services/page.tsx                 → Listing services
  galerie/page.tsx                  → Galerie 6-12 images
  contact/page.tsx                  → Formulaire + carte
  a-propos/page.tsx                 → optionnel

components/
  Navigation.tsx
  sections/MapSection.tsx, GallerySection.tsx
  ui/GalleryGrid.tsx

public/
  images/gallery/
    chantier-01.jpg
    chantier-02.jpg
    ... (6-12 images)
```

## Sécurité & conformité spécifiques

Voir sections « Spécificités Pack Business » dans `securite.md` et `conformite.md` (remotePatterns
strict pour la galerie, vérification de l'embed Google Maps officiel, images 100% autorisées).

## Checklist de livraison — Pack Business

### ✅ Fonctionnel
- [ ] 3-5 pages + 2 pages légales, navigation cohérente
- [ ] Accueil + Services + Galerie + Contact (+ À Propos optionnel)
- [ ] Galerie : 6-12 images réelles, grille 3 col min, lightbox zoom
- [ ] Google Maps embed fonctionnel (vérif : pas de lien web direct)
- [ ] Header sticky, burger accessible (Échap, focus piégé)
- [ ] Toutes les données dans `constants.ts`
- [ ] Polices `next/font` auto-hébergées
- [ ] Metadata SEO + OpenGraph + JSON-LD `LocalBusiness` échappé
- [ ] `npm run build` sans erreur ni warning TS

### 🔐 Sécurité
- [ ] Tous les contrôles communs (en-têtes, CSP, formulaire, secrets) — voir `securite.md`
- [ ] Images galerie : `remotePatterns` vide OU local uniquement
- [ ] Google Maps embed : vérif URL officielle (pas de lien web)

### ⚖️ Légal
- [ ] Checklist commune (voir `conformite.md`)
- [ ] Galerie photo : **100% images autorisées** (client ou licence commerciale)
- [ ] Alt text descriptif sur chaque image galerie

## Interdictions absolues additionnelles

6. Photos de chantiers tiers non autorisés
7. Google Maps : embed non officiel ou lien web direct à la place d'embed
8. Modifier une image client sans consentement explicite
