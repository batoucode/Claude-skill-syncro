# Pack Starter — delta : aucun

Le Pack Starter **est** la base commune (`base-commune.md`), sans ajout. 1 page unique (one-page,
6 sections) + 2 pages légales.

- Pages : 1 + 2 (légales)
- Sections : 6 (Hero, Services, WhyUs, Testimonials, Contact, Footer)
- Composants : 8 (Header, Footer, 5 sections, 3 UI)
- Routes API : 1 (`/api/contact`)
- Dépendances : ~10 (liste blanche, voir `securite.md`)

## Checklist de livraison — Pack Starter

### ✅ Fonctionnel
- [ ] 1 page + 2 pages légales, navigation par ancres cohérente
- [ ] Header sticky, burger accessible (Échap, focus piégé)
- [ ] Toutes les données dans `lib/constants.ts`
- [ ] Polices `next/font` auto-hébergées
- [ ] Metadata SEO + OpenGraph de base
- [ ] `npm run build` sans erreur ni warning TS

### 🔐 Sécurité
Voir checklist commune dans `securite.md` (S1-S7 intégralement, rien de spécifique Starter).

### ⚖️ Légal
Voir checklist commune dans `conformite.md` (rien de spécifique Starter).
