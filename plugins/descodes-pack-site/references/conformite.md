# Conformité légale (France / UE) — socle commun + delta par pack

## Zéro avis fictif — règle critique (tous packs)

**Ne jamais générer de faux avis clients.** Interdit par le Code de la consommation (pratique
commerciale trompeuse, art. L121-2). Sanction : jusqu'à 300 000 € et 2 ans de prison, portée à
10% du CA.

Trois options autorisées, dans cet ordre :
1. Avis **réels** fournis par le client (prénom + initiale, ville, date, mode de collecte)
2. Widget d'avis vérifiés (Google Business Profile / Trustpilot)
3. Si aucun avis disponible : remplacer la section par "Nos engagements" / "Garanties" /
   "Zones d'intervention"

Si des placeholders sont utilisés en démo interne uniquement : bandeau visible
"⚠️ MAQUETTE — contenus fictifs" + `noindex`.

Nombre d'avis par pack : Starter sans limite stricte (quelques avis réels), Business 6-12 max,
Premium 6-10 max (davantage mis en avant via Google Business Profile).

## Pages légales — contenu obligatoire (tous packs)

### `/mentions-legales` (LCEN art. 6-III)

- Dénomination sociale
- Forme juridique + capital
- Adresse siège social
- SIRET + RCS
- TVA intra-communautaire
- Directeur de publication
- Responsable technique
- Hébergeur : Vercel Inc., 340 S Lemon Ave #4133, Walnut, CA 91789, USA
- Assurance RCP + n° contrat + étendue
- Médiateur de la consommation (B2C)
- Plateforme RLL (Règlement des Litiges en Ligne)
- Propriété intellectuelle

### `/politique-confidentialite` (RGPD art. 13)

- Responsable de traitement (nom + contact)
- Données collectées (nom, email, message, IP)
- Finalité : répondre à la demande de contact
- Base légale : intérêt légitime OU consentement
- Durée de conservation : 12 mois (exemple, à ajuster)
- Destinataires (Vercel, Resend, Cloudflare)
- Droits RGPD (accès, rectification, suppression, portabilité, opposition)
- Réclamation CNIL (contact + lien)
- Cookies utilisés (Vercel Analytics, etc.)

## Formulaire (tous packs)

- Case à cocher **non pré-cochée** : "J'accepte que mes données soient utilisées pour traiter ma
  demande." + lien vers politique
- Mention sous formulaire : finalité + durée + droits (1 phrase)
- Minimisation : nom, email, message uniquement (téléphone optionnel)

## Contenu commercial (tous packs)

- Pas d'allégation invérifiable ("n°1", "moins cher", "certifié", "garanti 10 ans") sans justificatif
- Prix TTC avec conditions ; "devis gratuit" seulement si vrai
- Images : libres de droits (Unsplash/Pexels licence commerciale) ou fournies par le client ;
  aucune photo tiers

## Checklist légale avant livraison (tous packs)

- [ ] **ZÉRO avis fictif publié** (critique)
- [ ] Mentions légales complètes (éditeur + hébergeur + RCP + médiateur)
- [ ] Politique de confidentialité complète (finalité, base légale, durée, droits, CNIL)
- [ ] Consentement non pré-coché + mention RGPD sous formulaire
- [ ] Images sous licence commerciale vérifiée
- [ ] SPF/DKIM/DMARC configurés sur domaine client

---

## Spécificités Pack Business — Galerie photo

- Aucune photo d'un chantier **tiers** ou non autorisé
- Toutes les images doivent être :
  - Fournies par le client (cas normal)
  - Libres de droits commerciaux vérifiés (Unsplash/Pexels + lien)
  - Ou génériques (illustration, pas de vraie situation)
- Alt text : descriptif + SEO keywords (ex. « Rénovation salle de bain à Tours »)
- Checklist additionnelle : [ ] Galerie 100% images autorisées, [ ] alt text descriptif sur
  chaque image, [ ] Google Maps embed vérifié officiel (pas de lien web direct)

## Spécificités Pack Premium — Blog & CGV

### Blog — contenu source autorisé

- Tous les articles doivent être originaux ou libres de droits (CC-BY-SA, etc.)
- Aucun contenu copié d'un concurrent / site tiers
- Auteur indiqué (pseudo accepté) + date de publication
- Catégories cohérentes (« Conseils », « Actualités », « Cas clients » — jamais « Spam »,
  « Link building »)
- Pas de contenu promotionnel sans mention `[Contenu sponsorisé]` ou `[Partenariat]`

### CGV obligatoires en B2C (`/cgv`)

Conditions de vente/prestation : délais, tarifs, garanties, droit de rétractation, litiges. À
fournir par Batou — ne jamais les inventer (voir `variables-client.md`).

### Checklist additionnelle Premium

- [ ] Articles blog : 100% originaux ou libres de droits (CC mentionné)
- [ ] Galerie (12-24) + images blog : 100% autorisées
- [ ] Mentions légales + Politique de confidentialité + **CGV** complètes
- [ ] Auteurs blog indiqués + dates
- [ ] Certifications présentées (Qualibat, RGE…) vérifiables, jamais inventées
