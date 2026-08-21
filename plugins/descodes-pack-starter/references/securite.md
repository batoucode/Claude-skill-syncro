# Sécurité — Exigences non négociables (Pack Starter)

## S1. Stack & versions

- `next@^15.5.0` minimum (correctifs CVE-2025-29927)
- `react@19`, `typescript@^5.6`
- `tsconfig.json` : `"strict": true`, `"noUncheckedIndexedAccess": true`
- **Dépendances autorisées UNIQUEMENT** :
  `next, react, react-dom, typescript, tailwindcss@4, @tailwindcss/postcss, zod, resend, @upstash/ratelimit, @upstash/redis, lucide-react`
  → Si un besoin sort de cette liste : signaler à Batou, ne pas inventer de package
- Lockfile commité. `npm audit --omit=dev` → zéro High/Critical

## S2. En-têtes HTTP (obligatoire)

`next.config.ts` doit contenir :
- `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`
- `Cross-Origin-Opener-Policy: same-origin`
- `X-DNS-Prefetch-Control: off`

`middleware.ts` avec CSP + nonce :
```
default-src 'self'
script-src 'self' 'nonce-{random}' 'strict-dynamic'
style-src 'self' 'unsafe-inline'
img-src 'self' data: blob:
font-src 'self'
connect-src 'self'
form-action 'self'
frame-ancestors 'none'
base-uri 'self'
object-src 'none'
upgrade-insecure-requests
```

## S3. Formulaire de contact (critère mandatory)

Route `app/api/contact/route.ts` (`export const runtime = 'nodejs'`) avec :
- Validation Zod côté serveur : `name` 2–80, `email` format+max120, `message` 10–2000, `consent: true`
- Honeypot : champ `company` caché (CSS, `tabIndex={-1}`) → rejet silencieux si rempli
- Time-trap : rejet si < 3s ou > 30 min depuis chargement de la page
- Turnstile Cloudflare : vérification serveur du token
- Rate limit : 3 requêtes/10min/IP (Upstash) ; 20/jour/IP
- Anti-injection d'en-têtes : suppression `\r`/`\n` de tous les champs avant usage dans sujet/reply-to
- Échappement HTML du corps du message
- Vérification d'origine : `Origin`/`Referer` doivent matcher `DOMAINE`
- Réponse générique en cas d'erreur (jamais de détail interne)
- Aucun log du contenu du message

## S4. Secrets

- `RESEND_API_KEY`, `TURNSTILE_SECRET_KEY`, `UPSTASH_*` → serveur uniquement
- Interdit : préfixe `NEXT_PUBLIC_` sur un secret, secret en dur dans le code
- Fournir `.env.example` (valeurs vides) + `.gitignore` incluant `.env*`, `!.env.example`

## S5. Rendu & données

- Interdiction de `dangerouslySetInnerHTML` (sauf JSON-LD échappé)
- Tout lien `target="_blank"` → `rel="noopener noreferrer"`
- `next/image` : `remotePatterns` explicites, jamais de wildcard `**`
- Aucune donnée personnelle en `localStorage`/`sessionStorage`
- `app/error.tsx` + `app/not-found.tsx` : messages génériques, pas de stack trace

## S6. Polices & tiers

- Polices via `next/font/google` (auto-hébergées au build) — jamais de `<link>` vers Google
- Aucun script tiers (Analytics, Maps, chat) sans instruction explicite de Batou
- Si script externe : attribut `integrity` (SRI) + `crossorigin`

## S7. Déploiement

- `robots.txt` : `Allow` en prod ; previews Vercel renvoient `X-Robots-Tag: noindex`
- HTTPS forcé, redirection www/apex cohérente, une seule canonique
- Emails : SPF + DKIM + DMARC configurés sur domaine client (Resend domain verification)

## Interdictions absolues

1. Faux avis / faux logos / fausses certifications (Qualibat, RGE…)
2. Secret en `NEXT_PUBLIC_` ou en dur dans le code
3. `eval`, `new Function`, `dangerouslySetInnerHTML` (hors JSON-LD échappé)
4. Dépendance hors liste blanche
5. Script/police/CDN tiers non listé dans la CSP
6. Endpoint API sans validation Zod + rate limit
7. Upload, base de données, ou authentification
8. Page légale avec lorem ipsum ou `[À COMPLÉTER]` non signalés

## Checklist sécurité avant livraison

- [ ] `next.config.ts` : 7 en-têtes présents (securityheaders.com ≥ A)
- [ ] CSP à nonce active, 0 erreur console
- [ ] `/api/contact` : Zod + honeypot + time-trap + Turnstile + rate limit + strip CRLF
- [ ] Vérification `Origin` sur POST
- [ ] Aucun secret dans `.next/static` (`grep -r "sk_\|re_\|API_KEY"`)
- [ ] `npm audit --omit=dev` → 0 High/Critical
- [ ] Aucune dépendance hors liste blanche
- [ ] `.env.local` non commité, `.env.example` présent
- [ ] Aucun `dangerouslySetInnerHTML` hors JSON-LD
- [ ] Tous les `target="_blank"` ont `rel="noopener noreferrer"`
- [ ] Previews `noindex`, prod indexable
