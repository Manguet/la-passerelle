# La Passerelle — Spec design POC

## Contexte

**Client :** Association La Passerelle, Blanquefort (33)
**Nature :** POC pré-livraison, 100 % visuel, données fictives JSON
**Objectif :** Convaincre les parties prenantes de financer le projet final (Symfony back + React front)
**Utilisateurs admin :** Bénévoles non-techniques (secrétaire, référents de pôle)

---

## Stack technique (POC)

- **Framework :** Astro 5 (SSG)
- **Styles :** CSS custom, design tokens, pas de framework UI
- **Données :** JSON statiques (fake data)
- **Déploiement :** Netlify
- **Icônes :** SVG custom — aucun emoji dans l'interface
- **Police display :** Cormorant Garamond (Google Fonts)
- **Police body :** Instrument Sans (Google Fonts)

---

## Design system

### Palette

| Token | Valeur | Usage |
|---|---|---|
| `--cream` | `#FAFAF5` | Fond global (light-first) |
| `--white` | `#FFFFFF` | Cards, formulaires |
| `--navy` | `#0C1F3F` | Sections de mise en avant uniquement (hero band, CTA dark) |
| `--blue` | `#1A56DB` | CTAs, liens, pôle Suivi social |
| `--gold` | `#D97706` | Pôle Épicerie, arc logo |
| `--green` | `#2D8A4E` | Pôle Sorties pédagogiques |
| `--blue-l` | `#EFF4FF` | Badges, fonds clairs Suivi social |
| `--gold-l` | `#FEF3C7` | Fonds clairs Épicerie |
| `--green-l` | `#DCFCE7` | Fonds clairs Sorties |
| `--text` | `#1A1A2E` | Corps de texte |
| `--text-muted` | `#6B7280` | Texte secondaire |
| `--border` | `#E5E7EB` | Séparateurs, bordures |

### Typographie

- **Titres (h1–h3) :** Cormorant Garamond, serif, italic pour les accroches
- **Corps, UI :** Instrument Sans, sans-serif
- **Chiffres clés :** Cormorant Garamond 56–72px
- **Échelle :** 12 / 14 / 16 / 18 / 24 / 32 / 48 / 72px

### Principes visuels

- Fond crème (#FAFAF5) par défaut — jamais de fond sombre en global
- Sections navy réservées aux CTA forts (hero band, épicerie feature)
- Cards blanches sur fond crème = profondeur par contraste léger
- Couleur de pôle utilisée comme accent : bordure, badge, icône SVG, sidebar admin
- Aucun emoji — SVG custom dans chaque contexte

---

## Architecture — Site public

### Page Accueil

1. **Nav** — logo SVG La Passerelle + liens + bouton "Nous rejoindre" (bleu)
2. **Hero** — fond crème, titre Cormorant grand format, sous-titre Instrument Sans, arc SVG décoratif doré, 2 boutons CTA
3. **Trois pôles** — 3 cards blanches avec icône SVG propre à chaque pôle, couleur de bordure pôle, texte court
4. **Chiffres clés** — 4 stats (bénéficiaires, bénévoles, passages épicerie/an, sorties/an) en Cormorant 56px
5. **Actualités** — 3 cards d'articles fictifs
6. **CTA Épicerie** — section dark navy/gold : "Vous avez besoin de l'épicerie sociale ?" + bouton ambre
7. **Footer** — adresse, liens rapides, mentions légales

### Page Nos actions

- Présentation narrative des 3 pôles avec illustration SVG et liste des activités concrètes
- Sections alternées (texte gauche / SVG droite, puis inversé)
- CTA "En savoir plus" vers chaque section pôle

### Page Épicerie sociale

- Comment ça marche (étapes SVG)
- Conditions d'accès (liste)
- Produits disponibles (grille fake : fruits, légumes, épicerie sèche)
- Section dark gold : "Demander l'accès à l'épicerie"
- FAQ courte (3–4 questions)

### Page Agenda

- Sélecteur de mois (navigation prev/next)
- Filtres par pôle (Suivi social / Épicerie / Sorties / Tous)
- Timeline ou grille semaine avec événements colorés par pôle
- Chaque événement : titre, date/heure, lieu, pôle, bouton "En savoir plus"

### Page Nous rejoindre

- Présentation du bénévolat (3 types de missions, une par pôle)
- Formulaire d'inscription bénévole (désactivé + notice demo)
- Témoignages fictifs de bénévoles

### Page Contact

- Infos pratiques (adresse, horaires, téléphone fictif)
- Map SVG stylisée (quartier Blanquefort schématisé)
- Formulaire de contact (désactivé + notice demo)

---

## Architecture — Admin back-office

### Principes admin

- Shell propre : aucune Nav ni Footer du site public
- DemoBanner fixe en haut (fond navy, lien "Voir le site")
- Identifiants fictifs affichés sur l'écran de connexion
- Sidebar + switcher de pôle persistants

### Écran de connexion (`/admin/login`)

- Fond crème, card blanche centrée
- Logo association
- Champs email/mot de passe fictifs pré-remplis
- Notice demo visible

### Dashboard global (`/admin`)

- KPIs par pôle : 3 blocs colorés (bleu / or / vert) avec chiffres clés
- Prochains événements (agenda des 7 prochains jours)
- Alertes : ruptures stock épicerie, RDV à confirmer
- Activité récente (fil fictif)

### Switcher de pôle

Bandeau horizontal persistant sous la DemoBanner :

```
[ Suivi social (bleu) ] [ Épicerie (or) ] [ Sorties pédagogiques (vert) ]
```

- Pôle actif : fond coloré pôle, texte blanc
- Pôles inactifs : fond blanc, texte muted
- La sidebar change entièrement selon le pôle sélectionné

---

### Pôle Suivi social (accent bleu #1A56DB)

**Sidebar :**
- Tableau de bord
- Bénéficiaires
- Agenda / RDV
- Rapports

**Page Bénéficiaires** (`/admin/social/beneficiaires`)
- Barre de recherche + filtres (situation, référent, date dernier contact)
- Table : nom, situation familiale, référent, dernier contact, statut, actions
- 20 entrées fictives

**Fiche bénéficiaire** (`/admin/social/beneficiaires/[id]`)
- En-tête : nom, photo avatar SVG, référent assigné, statut
- Tabs : Situation / Historique / Notes / Documents
- Situation : composition familiale, revenus, logement (tous fictifs)
- Historique : timeline des passages et RDV (8–10 entrées)
- Notes : zone texte fictive avec date + auteur
- Documents : liste fictive (non téléchargeables)

**Agenda RDV** (`/admin/social/agenda`)
- Vue semaine (comme admin cabinet-leroux)
- Créneaux colorés bleu, libellés nom + motif
- Bouton "Nouveau RDV" (modal fake)

---

### Pôle Épicerie (accent or #D97706)

**Sidebar :**
- Tableau de bord
- Stock
- Passages
- Bénéficiaires

**Page Stock** (`/admin/epicerie/stock`)
- Grille produits : photo SVG + nom + quantité + unité + seuil alerte
- Badge rouge si stock < seuil
- Filtres par catégorie (fruits/légumes, épicerie sèche, produits frais, hygiène)
- 25 produits fictifs

**Page Passages** (`/admin/epicerie/passages`)
- Table : date, bénéficiaire, produits emportés (résumé), valeur fictive, bénévole
- 30 passages fictifs
- Filtre par semaine / mois

**Page Bénéficiaires épicerie** (`/admin/epicerie/beneficiaires`)
- Table : nom, quota mensuel, passages ce mois, prochain RDV, statut
- Statut : Actif / En attente / Suspendu (badges colorés)

---

### Pôle Sorties pédagogiques (accent vert #2D8A4E)

**Sidebar :**
- Tableau de bord
- Sorties
- Inscriptions
- Bilans

**Page Sorties** (`/admin/sorties`)
- Cards : photo SVG destination + titre + date + nb inscrits / places + statut
- Statuts : À venir / Complet / Terminé / Annulé
- 8 sorties fictives

**Page Inscriptions** (`/admin/sorties/[id]/inscriptions`)
- Table : participant, adulte/enfant, tarif solidaire ou normal, transport, statut paiement
- Résumé financier fake en haut (total collecté / total places)

**Page Bilan** (`/admin/sorties/[id]/bilan`)
- Résumé texte fictif
- Galerie photos (placeholders SVG)
- Participants présents vs inscrits
- Notes bénévole

---

## Pages légales

- `/mentions-legales` — contenu fictif adapté associations loi 1901
- `/politique-de-confidentialite` — contenu fictif RGPD

---

## Données fictives (JSON)

| Fichier | Contenu |
|---|---|
| `activites.json` | 12 activités (titre, pôle, description, récurrence) |
| `agenda.json` | 20 événements sur 2 mois |
| `actualites.json` | 5 articles fictifs |
| `beneficiaires-social.json` | 20 bénéficiaires suivi social |
| `rdv-social.json` | 15 RDV agenda social |
| `produits-epicerie.json` | 25 produits avec stock |
| `passages-epicerie.json` | 30 passages |
| `beneficiaires-epicerie.json` | 15 bénéficiaires épicerie |
| `sorties.json` | 8 sorties pédagogiques |
| `inscriptions.json` | 40 inscriptions |

---

## Conventions de code

- Tous les styles scoped sauf éléments JS dynamiques (`is:global`)
- Composants Astro réutilisables : `Badge`, `StatCard`, `DataTable`, `PoleTag`, `SvgIcon`
- `SvgIcon` reçoit un `name` prop et charge le SVG correspondant (pas d'emoji)
- Admin shell : `AdminLayout.astro` (DemoBanner + switcher pôle + sidebar dynamique)
- Chaque pôle expose ses propres variables CSS (`--pole-color`, `--pole-light`) injectées par `AdminLayout`
