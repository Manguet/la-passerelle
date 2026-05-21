# La Passerelle — Plan d'implémentation POC

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** POC visuel complet — site public 6 pages + admin 3 pôles (Suivi social, Épicerie, Sorties pédagogiques) — Astro 5, données JSON fictives, SVG custom, zéro emoji.

**Architecture:** Astro 5 SSG, CSS custom avec design tokens, JSON statiques. Admin shell propre (AdminLayout) sans Nav/Footer du site, DemoBanner fixe + switcher de pôle + sidebar dynamique par pôle actif.

**Tech Stack:** Astro 5, CSS custom, JSON, Netlify, Google Fonts (Cormorant Garamond + Instrument Sans)

---

## Structure de fichiers

```
src/
  styles/global.css
  data/
    activites.json         # 12 activités par pôle
    agenda.json            # 20 événements mai-juin 2026
    actualites.json        # 5 articles fictifs
    beneficiaires-social.json   # 20 bénéficiaires
    rdv-social.json        # 15 RDV
    produits-epicerie.json # 25 produits
    passages-epicerie.json # 30 passages
    beneficiaires-epicerie.json # 15 bénéficiaires
    sorties.json           # 8 sorties
    inscriptions.json      # 40 inscriptions
  components/
    layout/Nav.astro, Footer.astro, DemoBanner.astro
    ui/Badge.astro, StatCard.astro, PoleTag.astro, SvgIcon.astro
    home/Hero.astro, ThreePoles.astro, Stats.astro, Actualites.astro, EpicerieCta.astro
    admin/AdminLayout.astro, PoleSwitcher.astro, Sidebar.astro
  layouts/Layout.astro
  pages/
    index.astro, nos-actions.astro, epicerie.astro, agenda.astro
    nous-rejoindre.astro, contact.astro
    mentions-legales.astro, politique-de-confidentialite.astro
    admin/index.astro, admin/login.astro
    admin/social/index.astro
    admin/social/beneficiaires/index.astro
    admin/social/beneficiaires/[id].astro
    admin/social/agenda.astro
    admin/epicerie/index.astro, admin/epicerie/stock.astro
    admin/epicerie/passages.astro, admin/epicerie/beneficiaires.astro
    admin/sorties/index.astro
    admin/sorties/[id]/inscriptions.astro
    admin/sorties/[id]/bilan.astro
```

---

### Task 1 : Init Astro 5 + configuration

**Files:**
- Create: `astro.config.mjs`, `netlify.toml`, `src/pages/index.astro` (placeholder)

- [ ] **Step 1 : Initialiser Astro 5 dans le dossier existant**

```bash
cd /var/www/la-passerelle
npm create astro@latest . -- --template minimal --install --no-git --yes
```

- [ ] **Step 2 : Écrire `astro.config.mjs`**

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  output: 'static',
  site: 'https://la-passerelle.netlify.app',
});
```

- [ ] **Step 3 : Écrire `netlify.toml`**

```toml
[build]
  command = "npm run build"
  publish = "dist"

[build.environment]
  NODE_VERSION = "20"
```

- [ ] **Step 4 : Vérifier**

```bash
npm run dev
```
Expected : serveur démarre sur http://localhost:4321, page blanche sans erreur console.

```bash
npm run build
```
Expected : `dist/` généré, aucune erreur.

- [ ] **Step 5 : Commit**

```bash
git add astro.config.mjs netlify.toml package.json package-lock.json src/
git commit -m "feat: init Astro 5"
```

---

### Task 2 : Design tokens + styles globaux

**Files:**
- Create: `src/styles/global.css`

- [ ] **Step 1 : Créer `src/styles/global.css`**

```css
/* Fonts */
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400;1,600&family=Instrument+Sans:wght@400;500;600&display=swap');

/* Tokens */
:root {
  --cream: #FAFAF5;
  --white: #FFFFFF;
  --navy: #0C1F3F;
  --blue: #1A56DB;
  --gold: #D97706;
  --green: #2D8A4E;
  --blue-l: #EFF4FF;
  --gold-l: #FEF3C7;
  --green-l: #DCFCE7;
  --text: #1A1A2E;
  --text-muted: #6B7280;
  --border: #E5E7EB;

  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 40px;
  --space-2xl: 64px;
  --space-3xl: 96px;

  --radius-sm: 6px;
  --radius: 10px;
  --radius-lg: 16px;
  --radius-full: 9999px;

  --shadow-sm: 0 1px 3px rgba(0,0,0,.06);
  --shadow: 0 4px 16px rgba(0,0,0,.08);
  --shadow-lg: 0 8px 32px rgba(0,0,0,.12);

  --font-display: 'Cormorant Garamond', Georgia, serif;
  --font-body: 'Instrument Sans', system-ui, sans-serif;
}

/* Reset */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  font-family: var(--font-body);
  background: var(--cream);
  color: var(--text);
  line-height: 1.6;
}
img { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; }

/* Typography helpers */
.font-display { font-family: var(--font-display); }
h1, h2, h3 { font-family: var(--font-display); line-height: 1.15; }

/* Container */
.container { max-width: 1160px; margin: 0 auto; padding: 0 var(--space-lg); }

/* Section spacing */
.section { padding: var(--space-3xl) 0; }
.section--sm { padding: var(--space-2xl) 0; }
```

- [ ] **Step 2 : Vérifier que les tokens sont disponibles**

```bash
npm run dev
```
Expected : page sans erreur, `--blue` résolu à `#1A56DB` dans DevTools.

- [ ] **Step 3 : Commit**

```bash
git add src/styles/global.css
git commit -m "feat: design tokens + styles globaux"
```

---

### Task 3 : Données JSON (10 fichiers)

**Files:** tous dans `src/data/`

- [ ] **Step 1 : Créer `src/data/activites.json`**

```json
[
  { "id": 1, "titre": "Atelier de français", "pole": "social", "description": "Cours de français langue étrangère pour adultes migrants.", "recurrence": "Chaque mardi 14h–16h", "lieu": "Salle polyvalente" },
  { "id": 2, "titre": "Permanence sociale", "pole": "social", "description": "Accompagnement administratif, accès aux droits, orientation.", "recurrence": "Lundi et jeudi 9h–12h", "lieu": "Bureau d'accueil" },
  { "id": 3, "titre": "Atelier numérique", "pole": "social", "description": "Initiation à l'informatique et aux démarches en ligne.", "recurrence": "Chaque mercredi 10h–12h", "lieu": "Espace informatique" },
  { "id": 4, "titre": "Groupe de parole", "pole": "social", "description": "Espace d'échange et de soutien entre bénéficiaires.", "recurrence": "1er vendredi du mois 15h", "lieu": "Salle convivialité" },
  { "id": 5, "titre": "Distribution épicerie", "pole": "epicerie", "description": "Retrait des courses mensuelles sur rendez-vous.", "recurrence": "Sur rendez-vous", "lieu": "Local épicerie" },
  { "id": 6, "titre": "Permanence épicerie", "pole": "epicerie", "description": "Accueil, inscription et suivi des bénéficiaires.", "recurrence": "Mardi et vendredi 9h–12h", "lieu": "Local épicerie" },
  { "id": 7, "titre": "Collecte alimentaire", "pole": "epicerie", "description": "Collecte de denrées auprès des partenaires locaux.", "recurrence": "Mensuelle", "lieu": "Extérieur" },
  { "id": 8, "titre": "Sortie Arcachon", "pole": "sorties", "description": "Journée à la plage et visite du bassin d'Arcachon.", "recurrence": "Ponctuelle — 14 juin 2026", "lieu": "Arcachon" },
  { "id": 9, "titre": "Visite du Château de Roquetaillade", "pole": "sorties", "description": "Découverte du patrimoine girondin en famille.", "recurrence": "Ponctuelle — 5 juillet 2026", "lieu": "Mazères (33)" },
  { "id": 10, "titre": "Atelier jardin partagé", "pole": "sorties", "description": "Jardinage collectif et sensibilisation à l'environnement.", "recurrence": "Chaque samedi matin", "lieu": "Jardin municipal Blanquefort" },
  { "id": 11, "titre": "Sortie cinéma", "pole": "sorties", "description": "Séance en groupe au cinéma de Mérignac.", "recurrence": "Bimestrielle", "lieu": "CGR Mérignac" },
  { "id": 12, "titre": "Fête de fin d'année", "pole": "social", "description": "Repas partagé et animations pour tous les adhérents.", "recurrence": "Annuelle — décembre", "lieu": "Salle des fêtes Blanquefort" }
]
```

- [ ] **Step 2 : Créer `src/data/agenda.json`**

```json
[
  { "id": 1, "titre": "Atelier de français", "pole": "social", "date": "2026-05-27", "heure_debut": "14:00", "heure_fin": "16:00", "lieu": "Salle polyvalente", "description": "Cours hebdomadaire de FLE." },
  { "id": 2, "titre": "Permanence sociale", "pole": "social", "date": "2026-05-28", "heure_debut": "09:00", "heure_fin": "12:00", "lieu": "Bureau d'accueil", "description": "Accompagnement administratif." },
  { "id": 3, "titre": "Distribution épicerie", "pole": "epicerie", "date": "2026-05-28", "heure_debut": "09:00", "heure_fin": "12:00", "lieu": "Local épicerie", "description": "Retrait mensuel — familles A–M." },
  { "id": 4, "titre": "Atelier numérique", "pole": "social", "date": "2026-05-29", "heure_debut": "10:00", "heure_fin": "12:00", "lieu": "Espace informatique", "description": "Initiation démarches en ligne." },
  { "id": 5, "titre": "Distribution épicerie", "pole": "epicerie", "date": "2026-05-29", "heure_debut": "14:00", "heure_fin": "17:00", "lieu": "Local épicerie", "description": "Retrait mensuel — familles N–Z." },
  { "id": 6, "titre": "Atelier de français", "pole": "social", "date": "2026-06-03", "heure_debut": "14:00", "heure_fin": "16:00", "lieu": "Salle polyvalente", "description": "Cours hebdomadaire de FLE." },
  { "id": 7, "titre": "Permanence épicerie", "pole": "epicerie", "date": "2026-06-05", "heure_debut": "09:00", "heure_fin": "12:00", "lieu": "Local épicerie", "description": "Accueil nouveaux bénéficiaires." },
  { "id": 8, "titre": "Groupe de parole", "pole": "social", "date": "2026-06-05", "heure_debut": "15:00", "heure_fin": "17:00", "lieu": "Salle convivialité", "description": "1er vendredi du mois." },
  { "id": 9, "titre": "Atelier jardin", "pole": "sorties", "date": "2026-06-07", "heure_debut": "09:00", "heure_fin": "12:00", "lieu": "Jardin municipal", "description": "Jardinage collectif." },
  { "id": 10, "titre": "Atelier de français", "pole": "social", "date": "2026-06-10", "heure_debut": "14:00", "heure_fin": "16:00", "lieu": "Salle polyvalente", "description": "Cours hebdomadaire de FLE." },
  { "id": 11, "titre": "Permanence sociale", "pole": "social", "date": "2026-06-11", "heure_debut": "09:00", "heure_fin": "12:00", "lieu": "Bureau d'accueil", "description": "Accompagnement administratif." },
  { "id": 12, "titre": "Collecte alimentaire", "pole": "epicerie", "date": "2026-06-12", "heure_debut": "08:00", "heure_fin": "12:00", "lieu": "Intermarché Blanquefort", "description": "Collecte mensuelle partenaires." },
  { "id": 13, "titre": "Sortie Arcachon", "pole": "sorties", "date": "2026-06-14", "heure_debut": "08:30", "heure_fin": "18:30", "lieu": "Arcachon", "description": "Journée plage — départ parking mairie." },
  { "id": 14, "titre": "Atelier de français", "pole": "social", "date": "2026-06-17", "heure_debut": "14:00", "heure_fin": "16:00", "lieu": "Salle polyvalente", "description": "Cours hebdomadaire de FLE." },
  { "id": 15, "titre": "Distribution épicerie", "pole": "epicerie", "date": "2026-06-19", "heure_debut": "09:00", "heure_fin": "12:00", "lieu": "Local épicerie", "description": "Retrait mensuel — familles A–M." },
  { "id": 16, "titre": "Atelier numérique", "pole": "social", "date": "2026-06-19", "heure_debut": "10:00", "heure_fin": "12:00", "lieu": "Espace informatique", "description": "Initiation démarches en ligne." },
  { "id": 17, "titre": "Atelier jardin", "pole": "sorties", "date": "2026-06-21", "heure_debut": "09:00", "heure_fin": "12:00", "lieu": "Jardin municipal", "description": "Jardinage collectif." },
  { "id": 18, "titre": "Atelier de français", "pole": "social", "date": "2026-06-24", "heure_debut": "14:00", "heure_fin": "16:00", "lieu": "Salle polyvalente", "description": "Cours hebdomadaire de FLE." },
  { "id": 19, "titre": "Permanence sociale", "pole": "social", "date": "2026-06-25", "heure_debut": "09:00", "heure_fin": "12:00", "lieu": "Bureau d'accueil", "description": "Accompagnement administratif." },
  { "id": 20, "titre": "Visite Château de Roquetaillade", "pole": "sorties", "date": "2026-07-05", "heure_debut": "09:00", "heure_fin": "18:00", "lieu": "Mazères (33)", "description": "Découverte patrimoine girondin." }
]
```

- [ ] **Step 3 : Créer `src/data/actualites.json`**

```json
[
  { "id": 1, "titre": "Nouveaux horaires de l'épicerie sociale à partir de juin", "date": "2026-05-15", "extrait": "Suite à l'agrandissement de notre local, l'épicerie sociale étend ses horaires d'ouverture dès le 1er juin.", "pole": "epicerie" },
  { "id": 2, "titre": "Bilan de la collecte de printemps : 840 kg récoltés !", "date": "2026-05-08", "extrait": "Grâce à la mobilisation de nos partenaires et bénévoles, la collecte d'avril a dépassé tous les records.", "pole": "epicerie" },
  { "id": 3, "titre": "Retour sur la sortie au Médoc : un beau moment partagé", "date": "2026-04-28", "extrait": "Vingt-deux participants ont profité d'une journée ensoleillée dans les vignobles du Médoc le 26 avril.", "pole": "sorties" },
  { "id": 4, "titre": "Nouveaux ateliers de français dès septembre", "date": "2026-04-20", "extrait": "Nous ouvrons deux nouveaux créneaux d'ateliers de français pour répondre à la demande croissante.", "pole": "social" },
  { "id": 5, "titre": "La Passerelle recrute des bénévoles pour l'été", "date": "2026-04-10", "extrait": "Vous avez du temps libre cet été ? Rejoignez notre équipe pour accompagner nos bénéficiaires.", "pole": "social" }
]
```

- [ ] **Step 4 : Créer `src/data/beneficiaires-social.json`**

```json
[
  { "id": 1, "prenom": "Amira", "nom": "Benali", "situation": "Famille", "nb_enfants": 3, "referent": "Sophie Marchand", "dernier_contact": "2026-05-14", "statut": "Actif", "adresse": "12 rue des Acacias, Blanquefort" },
  { "id": 2, "prenom": "Driss", "nom": "El Ouafi", "situation": "Célibataire", "nb_enfants": 0, "referent": "Jean-Pierre Aumont", "dernier_contact": "2026-05-18", "statut": "Actif", "adresse": "5 allée des Pins, Blanquefort" },
  { "id": 3, "prenom": "Maria", "nom": "Da Silva", "situation": "En couple", "nb_enfants": 1, "referent": "Sophie Marchand", "dernier_contact": "2026-05-10", "statut": "Actif", "adresse": "8 rue Gambetta, Blanquefort" },
  { "id": 4, "prenom": "Youssef", "nom": "Hamdaoui", "situation": "Famille", "nb_enfants": 4, "referent": "Claire Dubois", "dernier_contact": "2026-04-30", "statut": "Actif", "adresse": "3 impasse du Moulin, Blanquefort" },
  { "id": 5, "prenom": "Fatou", "nom": "Diallo", "situation": "Famille monoparentale", "nb_enfants": 2, "referent": "Jean-Pierre Aumont", "dernier_contact": "2026-05-19", "statut": "Actif", "adresse": "27 avenue de la République, Blanquefort" },
  { "id": 6, "prenom": "Ionut", "nom": "Gheorghe", "situation": "En couple", "nb_enfants": 2, "referent": "Claire Dubois", "dernier_contact": "2026-03-22", "statut": "En veille", "adresse": "14 rue de la Paix, Blanquefort" },
  { "id": 7, "prenom": "Nadia", "nom": "Cherif", "situation": "Célibataire", "nb_enfants": 0, "referent": "Sophie Marchand", "dernier_contact": "2026-05-16", "statut": "Actif", "adresse": "9 chemin des Vignes, Blanquefort" },
  { "id": 8, "prenom": "Abdoul", "nom": "Kouyaté", "situation": "Famille", "nb_enfants": 5, "referent": "Jean-Pierre Aumont", "dernier_contact": "2026-05-12", "statut": "Actif", "adresse": "2 rue Pasteur, Blanquefort" },
  { "id": 9, "prenom": "Svetlana", "nom": "Petrović", "situation": "En couple", "nb_enfants": 1, "referent": "Claire Dubois", "dernier_contact": "2026-04-08", "statut": "En veille", "adresse": "18 allée des Roses, Blanquefort" },
  { "id": 10, "prenom": "Ahmed", "nom": "Mansouri", "situation": "Célibataire", "nb_enfants": 0, "referent": "Sophie Marchand", "dernier_contact": "2026-05-20", "statut": "Actif", "adresse": "33 rue du Stade, Blanquefort" },
  { "id": 11, "prenom": "Lena", "nom": "Ivanova", "situation": "Famille monoparentale", "nb_enfants": 1, "referent": "Claire Dubois", "dernier_contact": "2026-05-07", "statut": "Actif", "adresse": "6 rue Victor Hugo, Blanquefort" },
  { "id": 12, "prenom": "Moussa", "nom": "Camara", "situation": "Célibataire", "nb_enfants": 0, "referent": "Jean-Pierre Aumont", "dernier_contact": "2026-05-15", "statut": "Actif", "adresse": "22 avenue du 8 mai, Blanquefort" },
  { "id": 13, "prenom": "Rabia", "nom": "Touil", "situation": "Famille", "nb_enfants": 3, "referent": "Sophie Marchand", "dernier_contact": "2026-04-25", "statut": "Actif", "adresse": "11 rue de la Fontaine, Blanquefort" },
  { "id": 14, "prenom": "Bogdan", "nom": "Munteanu", "situation": "En couple", "nb_enfants": 0, "referent": "Claire Dubois", "dernier_contact": "2026-02-14", "statut": "En veille", "adresse": "7 chemin du Bois, Blanquefort" },
  { "id": 15, "prenom": "Khadija", "nom": "Oulad Ali", "situation": "Famille", "nb_enfants": 2, "referent": "Jean-Pierre Aumont", "dernier_contact": "2026-05-21", "statut": "Actif", "adresse": "19 rue Jean Jaurès, Blanquefort" },
  { "id": 16, "prenom": "Pavel", "nom": "Novák", "situation": "Célibataire", "nb_enfants": 0, "referent": "Sophie Marchand", "dernier_contact": "2026-05-09", "statut": "Actif", "adresse": "4 allée des Platanes, Blanquefort" },
  { "id": 17, "prenom": "Aminata", "nom": "Sylla", "situation": "Famille monoparentale", "nb_enfants": 2, "referent": "Claire Dubois", "dernier_contact": "2026-05-18", "statut": "Actif", "adresse": "30 rue du Commerce, Blanquefort" },
  { "id": 18, "prenom": "Omar", "nom": "Saadouni", "situation": "Famille", "nb_enfants": 4, "referent": "Jean-Pierre Aumont", "dernier_contact": "2026-05-13", "statut": "Actif", "adresse": "16 rue de la Mairie, Blanquefort" },
  { "id": 19, "prenom": "Irina", "nom": "Popescu", "situation": "En couple", "nb_enfants": 1, "referent": "Sophie Marchand", "dernier_contact": "2026-03-30", "statut": "En veille", "adresse": "25 avenue de la Gare, Blanquefort" },
  { "id": 20, "prenom": "Ismaël", "nom": "Traoré", "situation": "Célibataire", "nb_enfants": 0, "referent": "Claire Dubois", "dernier_contact": "2026-05-20", "statut": "Actif", "adresse": "1 rue des Lilas, Blanquefort" }
]
```

- [ ] **Step 5 : Créer `src/data/rdv-social.json`**

```json
[
  { "id": 1, "beneficiaire_id": 1, "prenom": "Amira", "nom": "Benali", "motif": "Renouvellement dossier CAF", "date": "2026-05-27", "heure": "09:30", "statut": "Confirmé", "referent": "Sophie Marchand" },
  { "id": 2, "beneficiaire_id": 5, "prenom": "Fatou", "nom": "Diallo", "motif": "Point situation logement", "date": "2026-05-27", "heure": "10:30", "statut": "Confirmé", "referent": "Jean-Pierre Aumont" },
  { "id": 3, "beneficiaire_id": 10, "prenom": "Ahmed", "nom": "Mansouri", "motif": "Demande d'emploi — accompagnement CV", "date": "2026-05-28", "heure": "09:00", "statut": "En attente", "referent": "Sophie Marchand" },
  { "id": 4, "beneficiaire_id": 3, "prenom": "Maria", "nom": "Da Silva", "motif": "Bilan trimestriel", "date": "2026-05-28", "heure": "11:00", "statut": "Confirmé", "referent": "Sophie Marchand" },
  { "id": 5, "beneficiaire_id": 8, "prenom": "Abdoul", "nom": "Kouyaté", "motif": "Accès aux soins — orientation médecin", "date": "2026-05-29", "heure": "10:00", "statut": "Confirmé", "referent": "Jean-Pierre Aumont" },
  { "id": 6, "beneficiaire_id": 15, "prenom": "Khadija", "nom": "Oulad Ali", "motif": "Inscription ateliers de français", "date": "2026-06-02", "heure": "09:30", "statut": "Confirmé", "referent": "Claire Dubois" },
  { "id": 7, "beneficiaire_id": 12, "prenom": "Moussa", "nom": "Camara", "motif": "Demande aide alimentaire urgence", "date": "2026-06-02", "heure": "14:00", "statut": "En attente", "referent": "Jean-Pierre Aumont" },
  { "id": 8, "beneficiaire_id": 7, "prenom": "Nadia", "nom": "Cherif", "motif": "Point parcours insertion", "date": "2026-06-03", "heure": "10:00", "statut": "Confirmé", "referent": "Sophie Marchand" },
  { "id": 9, "beneficiaire_id": 17, "prenom": "Aminata", "nom": "Sylla", "motif": "Renouvellement droits épicerie", "date": "2026-06-04", "heure": "09:00", "statut": "Confirmé", "referent": "Claire Dubois" },
  { "id": 10, "beneficiaire_id": 2, "prenom": "Driss", "nom": "El Ouafi", "motif": "Demande hébergement d'urgence", "date": "2026-06-04", "heure": "11:30", "statut": "Annulé", "referent": "Jean-Pierre Aumont" },
  { "id": 11, "beneficiaire_id": 20, "prenom": "Ismaël", "nom": "Traoré", "motif": "Premier contact — orientation", "date": "2026-06-09", "heure": "09:00", "statut": "Confirmé", "referent": "Claire Dubois" },
  { "id": 12, "beneficiaire_id": 11, "prenom": "Lena", "nom": "Ivanova", "motif": "Bilan situation famille", "date": "2026-06-09", "heure": "10:30", "statut": "En attente", "referent": "Sophie Marchand" },
  { "id": 13, "beneficiaire_id": 4, "prenom": "Youssef", "nom": "Hamdaoui", "motif": "Dossier scolarisation enfants", "date": "2026-06-10", "heure": "14:00", "statut": "Confirmé", "referent": "Jean-Pierre Aumont" },
  { "id": 14, "beneficiaire_id": 13, "prenom": "Rabia", "nom": "Touil", "motif": "Aide démarches administratives", "date": "2026-06-11", "heure": "09:30", "statut": "Confirmé", "referent": "Claire Dubois" },
  { "id": 15, "beneficiaire_id": 16, "prenom": "Pavel", "nom": "Novák", "motif": "Accès formation professionnelle", "date": "2026-06-16", "heure": "10:00", "statut": "Confirmé", "referent": "Sophie Marchand" }
]
```

- [ ] **Step 6 : Créer `src/data/produits-epicerie.json`**

```json
[
  { "id": 1, "nom": "Pommes Golden", "categorie": "Fruits & légumes", "quantite": 45, "unite": "kg", "seuil_alerte": 10 },
  { "id": 2, "nom": "Carottes", "categorie": "Fruits & légumes", "quantite": 32, "unite": "kg", "seuil_alerte": 8 },
  { "id": 3, "nom": "Tomates", "categorie": "Fruits & légumes", "quantite": 6, "unite": "kg", "seuil_alerte": 8 },
  { "id": 4, "nom": "Courgettes", "categorie": "Fruits & légumes", "quantite": 18, "unite": "kg", "seuil_alerte": 5 },
  { "id": 5, "nom": "Bananes", "categorie": "Fruits & légumes", "quantite": 22, "unite": "kg", "seuil_alerte": 8 },
  { "id": 6, "nom": "Riz long grain", "categorie": "Épicerie sèche", "quantite": 120, "unite": "kg", "seuil_alerte": 20 },
  { "id": 7, "nom": "Pâtes spaghetti", "categorie": "Épicerie sèche", "quantite": 85, "unite": "kg", "seuil_alerte": 15 },
  { "id": 8, "nom": "Lentilles", "categorie": "Épicerie sèche", "quantite": 40, "unite": "kg", "seuil_alerte": 10 },
  { "id": 9, "nom": "Huile de tournesol", "categorie": "Épicerie sèche", "quantite": 24, "unite": "L", "seuil_alerte": 6 },
  { "id": 10, "nom": "Farine T55", "categorie": "Épicerie sèche", "quantite": 3, "unite": "kg", "seuil_alerte": 10 },
  { "id": 11, "nom": "Sucre", "categorie": "Épicerie sèche", "quantite": 30, "unite": "kg", "seuil_alerte": 8 },
  { "id": 12, "nom": "Conserves de tomates", "categorie": "Épicerie sèche", "quantite": 96, "unite": "unités", "seuil_alerte": 20 },
  { "id": 13, "nom": "Thon en boîte", "categorie": "Épicerie sèche", "quantite": 48, "unite": "unités", "seuil_alerte": 12 },
  { "id": 14, "nom": "Lait UHT", "categorie": "Produits frais", "quantite": 60, "unite": "L", "seuil_alerte": 15 },
  { "id": 15, "nom": "Yaourts nature", "categorie": "Produits frais", "quantite": 4, "unite": "unités", "seuil_alerte": 10 },
  { "id": 16, "nom": "Fromage râpé", "categorie": "Produits frais", "quantite": 12, "unite": "kg", "seuil_alerte": 3 },
  { "id": 17, "nom": "Œufs", "categorie": "Produits frais", "quantite": 240, "unite": "unités", "seuil_alerte": 60 },
  { "id": 18, "nom": "Poulet entier", "categorie": "Produits frais", "quantite": 8, "unite": "unités", "seuil_alerte": 4 },
  { "id": 19, "nom": "Shampooing", "categorie": "Hygiène", "quantite": 18, "unite": "unités", "seuil_alerte": 6 },
  { "id": 20, "nom": "Savon de Marseille", "categorie": "Hygiène", "quantite": 24, "unite": "unités", "seuil_alerte": 8 },
  { "id": 21, "nom": "Dentifrice", "categorie": "Hygiène", "quantite": 3, "unite": "unités", "seuil_alerte": 8 },
  { "id": 22, "nom": "Papier toilette (lot 6)", "categorie": "Hygiène", "quantite": 15, "unite": "lots", "seuil_alerte": 5 },
  { "id": 23, "nom": "Lessive liquide", "categorie": "Hygiène", "quantite": 10, "unite": "L", "seuil_alerte": 4 },
  { "id": 24, "nom": "Couscous", "categorie": "Épicerie sèche", "quantite": 55, "unite": "kg", "seuil_alerte": 10 },
  { "id": 25, "nom": "Haricots blancs", "categorie": "Épicerie sèche", "quantite": 28, "unite": "kg", "seuil_alerte": 8 }
]
```

- [ ] **Step 7 : Créer `src/data/passages-epicerie.json`**

30 passages fictifs — structure :
```json
[
  {
    "id": 1,
    "date": "2026-05-06",
    "beneficiaire_id": 1,
    "prenom": "Amira",
    "nom": "Benali",
    "produits": [
      { "nom": "Riz long grain", "quantite": 3, "unite": "kg" },
      { "nom": "Pommes Golden", "quantite": 2, "unite": "kg" },
      { "nom": "Lait UHT", "quantite": 4, "unite": "L" }
    ],
    "benevole": "Marie-Claire Pont",
    "valeur_estimee": 12.50
  }
]
```
Créer 30 entrées avec des bénéficiaires variés (ids 1–15), des dates entre mars et mai 2026, et des produits plausibles (2–5 produits par passage).

- [ ] **Step 8 : Créer `src/data/beneficiaires-epicerie.json`**

```json
[
  { "id": 1, "prenom": "Amira", "nom": "Benali", "quota_mensuel": 3, "passages_ce_mois": 1, "prochain_rdv": "2026-06-03", "statut": "Actif" },
  { "id": 2, "prenom": "Fatou", "nom": "Diallo", "quota_mensuel": 2, "passages_ce_mois": 1, "prochain_rdv": "2026-06-05", "statut": "Actif" },
  { "id": 3, "prenom": "Youssef", "nom": "Hamdaoui", "quota_mensuel": 4, "passages_ce_mois": 0, "prochain_rdv": "2026-05-28", "statut": "Actif" },
  { "id": 4, "prenom": "Khadija", "nom": "Oulad Ali", "quota_mensuel": 2, "passages_ce_mois": 1, "prochain_rdv": "2026-06-12", "statut": "Actif" },
  { "id": 5, "prenom": "Abdoul", "nom": "Kouyaté", "quota_mensuel": 4, "passages_ce_mois": 2, "prochain_rdv": "2026-05-30", "statut": "Actif" },
  { "id": 6, "prenom": "Aminata", "nom": "Sylla", "quota_mensuel": 2, "passages_ce_mois": 0, "prochain_rdv": "2026-06-04", "statut": "En attente" },
  { "id": 7, "prenom": "Moussa", "nom": "Camara", "quota_mensuel": 1, "passages_ce_mois": 1, "prochain_rdv": "2026-06-19", "statut": "Actif" },
  { "id": 8, "prenom": "Rabia", "nom": "Touil", "quota_mensuel": 3, "passages_ce_mois": 1, "prochain_rdv": "2026-06-10", "statut": "Actif" },
  { "id": 9, "prenom": "Omar", "nom": "Saadouni", "quota_mensuel": 4, "passages_ce_mois": 2, "prochain_rdv": "2026-05-29", "statut": "Actif" },
  { "id": 10, "prenom": "Maria", "nom": "Da Silva", "quota_mensuel": 1, "passages_ce_mois": 0, "prochain_rdv": "2026-06-17", "statut": "Actif" },
  { "id": 11, "prenom": "Nadia", "nom": "Cherif", "quota_mensuel": 1, "passages_ce_mois": 1, "prochain_rdv": "2026-06-24", "statut": "Actif" },
  { "id": 12, "prenom": "Ismaël", "nom": "Traoré", "quota_mensuel": 1, "passages_ce_mois": 0, "prochain_rdv": null, "statut": "En attente" },
  { "id": 13, "prenom": "Ahmed", "nom": "Mansouri", "quota_mensuel": 1, "passages_ce_mois": 1, "prochain_rdv": "2026-06-19", "statut": "Actif" },
  { "id": 14, "prenom": "Pavel", "nom": "Novák", "quota_mensuel": 1, "passages_ce_mois": 0, "prochain_rdv": null, "statut": "Suspendu" },
  { "id": 15, "prenom": "Lena", "nom": "Ivanova", "quota_mensuel": 2, "passages_ce_mois": 1, "prochain_rdv": "2026-06-11", "statut": "Actif" }
]
```

- [ ] **Step 9 : Créer `src/data/sorties.json`**

```json
[
  { "id": 1, "titre": "Journée à Arcachon", "destination": "Arcachon (33)", "date": "2026-06-14", "places_total": 30, "inscrits": 30, "statut": "Complet", "description": "Plage, promenade et pique-nique au bord du bassin.", "tarif_normal": 15, "tarif_solidaire": 5, "transport": "Bus affrété" },
  { "id": 2, "titre": "Château de Roquetaillade", "destination": "Mazères, Gironde", "date": "2026-07-05", "places_total": 25, "inscrits": 18, "statut": "À venir", "description": "Visite guidée d'un château médiéval girondin, idéale en famille.", "tarif_normal": 12, "tarif_solidaire": 4, "transport": "Bus affrété" },
  { "id": 3, "titre": "Festival des Nuits Atypiques", "destination": "Langon (33)", "date": "2026-07-25", "places_total": 20, "inscrits": 7, "statut": "À venir", "description": "Concert de musiques du monde en plein air.", "tarif_normal": 10, "tarif_solidaire": 3, "transport": "Covoiturage" },
  { "id": 4, "titre": "Cité du Vin", "destination": "Bordeaux", "date": "2026-04-19", "places_total": 25, "inscrits": 25, "statut": "Terminé", "description": "Découverte interactive de la culture du vin et des vignobles.", "tarif_normal": 18, "tarif_solidaire": 6, "transport": "Bus affrété" },
  { "id": 5, "titre": "Visite du Musée d'Aquitaine", "destination": "Bordeaux", "date": "2026-03-14", "places_total": 20, "inscrits": 17, "statut": "Terminé", "description": "Histoire et cultures de l'Aquitaine de la préhistoire à nos jours.", "tarif_normal": 0, "tarif_solidaire": 0, "transport": "Tram + marche" },
  { "id": 6, "titre": "Médoc à vélo", "destination": "Margaux – Pauillac", "date": "2026-05-16", "places_total": 15, "inscrits": 15, "statut": "Terminé", "description": "Balade vélo entre châteaux et vignes sur la piste des châteaux.", "tarif_normal": 8, "tarif_solidaire": 2, "transport": "Bus + vélos prêtés" },
  { "id": 7, "titre": "Dune du Pilat", "destination": "La Teste-de-Buch (33)", "date": "2026-08-22", "places_total": 35, "inscrits": 12, "statut": "À venir", "description": "Ascension de la plus grande dune d'Europe, baignade possible.", "tarif_normal": 15, "tarif_solidaire": 5, "transport": "Bus affrété" },
  { "id": 8, "titre": "Cinéma en plein air annulé — pluie", "destination": "Blanquefort", "date": "2026-04-05", "places_total": 40, "inscrits": 22, "statut": "Annulé", "description": "Séance annulée en raison des conditions météo défavorables.", "tarif_normal": 0, "tarif_solidaire": 0, "transport": "Sur place" }
]
```

- [ ] **Step 10 : Créer `src/data/inscriptions.json`**

40 inscriptions réparties sur les sorties ids 1–8. Structure :
```json
[
  { "id": 1, "sortie_id": 1, "prenom": "Amira", "nom": "Benali", "type": "Adulte", "tarif": "solidaire", "transport": "Oui", "statut_paiement": "Payé" },
  { "id": 2, "sortie_id": 1, "prenom": "Fatou", "nom": "Diallo", "type": "Adulte", "tarif": "solidaire", "transport": "Oui", "statut_paiement": "Payé" }
]
```
Créer 40 entrées en répartissant les participants sur les 8 sorties (priorité aux sorties 1, 4, 5, 6 qui sont "Terminé" ou "Complet").

- [ ] **Step 11 : Vérifier les imports JSON dans une page test**

Dans `src/pages/index.astro` (temporaire) :
```astro
---
import activites from '../data/activites.json';
console.log(activites.length); // doit afficher 12
---
<html><body><p>{activites.length} activités</p></body></html>
```
Run: `npm run dev` → page affiche "12 activités"

- [ ] **Step 12 : Commit**

```bash
git add src/data/
git commit -m "feat: données JSON fictives (10 fichiers)"
```

---

### Task 4 : Composant SvgIcon

**Files:**
- Create: `src/components/ui/SvgIcon.astro`

- [ ] **Step 1 : Créer `src/components/ui/SvgIcon.astro`**

```astro
---
interface Props {
  name: string;
  size?: number;
  class?: string;
}
const { name, size = 24, class: className = '' } = Astro.props;

const svgs: Record<string, { viewBox: string; path: string }> = {
  users: {
    viewBox: '0 0 24 24',
    path: '<circle cx="9" cy="7" r="4" fill="none" stroke="currentColor" stroke-width="2"/><path d="M3 21v-2a4 4 0 0 1 4-4h4a4 4 0 0 1 4 4v2" fill="none" stroke="currentColor" stroke-width="2"/><path d="M16 3.13a4 4 0 0 1 0 7.75M21 21v-2a4 4 0 0 0-3-3.85" fill="none" stroke="currentColor" stroke-width="2"/>',
  },
  basket: {
    viewBox: '0 0 24 24',
    path: '<path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z" fill="none" stroke="currentColor" stroke-width="2"/><line x1="3" y1="6" x2="21" y2="6" stroke="currentColor" stroke-width="2"/><path d="M16 10a4 4 0 0 1-8 0" fill="none" stroke="currentColor" stroke-width="2"/>',
  },
  bus: {
    viewBox: '0 0 24 24',
    path: '<rect x="2" y="4" width="20" height="14" rx="2" fill="none" stroke="currentColor" stroke-width="2"/><path d="M2 8h20M7 18v2M17 18v2" stroke="currentColor" stroke-width="2"/><circle cx="7.5" cy="13" r="1.5" fill="currentColor"/><circle cx="16.5" cy="13" r="1.5" fill="currentColor"/>',
  },
  calendar: {
    viewBox: '0 0 24 24',
    path: '<rect x="3" y="4" width="18" height="18" rx="2" fill="none" stroke="currentColor" stroke-width="2"/><line x1="16" y1="2" x2="16" y2="6" stroke="currentColor" stroke-width="2"/><line x1="8" y1="2" x2="8" y2="6" stroke="currentColor" stroke-width="2"/><line x1="3" y1="10" x2="21" y2="10" stroke="currentColor" stroke-width="2"/>',
  },
  chart: {
    viewBox: '0 0 24 24',
    path: '<line x1="18" y1="20" x2="18" y2="10" stroke="currentColor" stroke-width="2" stroke-linecap="round"/><line x1="12" y1="20" x2="12" y2="4" stroke="currentColor" stroke-width="2" stroke-linecap="round"/><line x1="6" y1="20" x2="6" y2="14" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>',
  },
  heart: {
    viewBox: '0 0 24 24',
    path: '<path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" fill="none" stroke="currentColor" stroke-width="2"/>',
  },
  'arrow-right': {
    viewBox: '0 0 24 24',
    path: '<line x1="5" y1="12" x2="19" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/><polyline points="12 5 19 12 12 19" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>',
  },
  check: {
    viewBox: '0 0 24 24',
    path: '<polyline points="20 6 9 17 4 12" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>',
  },
  alert: {
    viewBox: '0 0 24 24',
    path: '<path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z" fill="none" stroke="currentColor" stroke-width="2"/><line x1="12" y1="9" x2="12" y2="13" stroke="currentColor" stroke-width="2"/><line x1="12" y1="17" x2="12.01" y2="17" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>',
  },
  star: {
    viewBox: '0 0 24 24',
    path: '<polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2" fill="none" stroke="currentColor" stroke-width="2"/>',
  },
  map: {
    viewBox: '0 0 24 24',
    path: '<polygon points="1 6 1 22 8 18 16 22 23 18 23 2 16 6 8 2 1 6" fill="none" stroke="currentColor" stroke-width="2"/><line x1="8" y1="2" x2="8" y2="18" stroke="currentColor" stroke-width="2"/><line x1="16" y1="6" x2="16" y2="22" stroke="currentColor" stroke-width="2"/>',
  },
  pin: {
    viewBox: '0 0 24 24',
    path: '<path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" fill="none" stroke="currentColor" stroke-width="2"/><circle cx="12" cy="10" r="3" fill="none" stroke="currentColor" stroke-width="2"/>',
  },
  clock: {
    viewBox: '0 0 24 24',
    path: '<circle cx="12" cy="12" r="10" fill="none" stroke="currentColor" stroke-width="2"/><polyline points="12 6 12 12 16 14" fill="none" stroke="currentColor" stroke-width="2"/>',
  },
};

const icon = svgs[name] ?? svgs['star'];
---

<svg
  width={size}
  height={size}
  viewBox={icon.viewBox}
  xmlns="http://www.w3.org/2000/svg"
  class={className}
  aria-hidden="true"
  set:html={icon.path}
/>
```

- [ ] **Step 2 : Vérifier**

Dans `src/pages/index.astro` :
```astro
---
import SvgIcon from '../components/ui/SvgIcon.astro';
---
<html><body>
  <SvgIcon name="users" size={32} />
  <SvgIcon name="basket" size={32} />
  <SvgIcon name="bus" size={32} />
</body></html>
```
Run: `npm run dev` → 3 icônes SVG affichées

- [ ] **Step 3 : Commit**

```bash
git add src/components/ui/SvgIcon.astro
git commit -m "feat: composant SvgIcon (13 icônes)"
```

---

### Task 5 : Composants UI + Layout public

**Files:**
- Create: `src/components/ui/Badge.astro`
- Create: `src/components/ui/StatCard.astro`
- Create: `src/components/ui/PoleTag.astro`
- Create: `src/components/layout/DemoBanner.astro`
- Create: `src/components/layout/Nav.astro`
- Create: `src/components/layout/Footer.astro`
- Create: `src/layouts/Layout.astro`

- [ ] **Step 1 : Créer `src/components/ui/Badge.astro`**

```astro
---
interface Props {
  label: string;
  variant?: 'blue' | 'gold' | 'green' | 'gray' | 'red';
}
const { label, variant = 'gray' } = Astro.props;
---
<span class={`badge badge--${variant}`}>{label}</span>

<style>
  .badge {
    display: inline-block;
    font-family: var(--font-body);
    font-size: 11px;
    font-weight: 600;
    padding: 2px 10px;
    border-radius: var(--radius-full);
    white-space: nowrap;
  }
  .badge--blue  { background: var(--blue-l); color: var(--blue); }
  .badge--gold  { background: var(--gold-l); color: #92400E; }
  .badge--green { background: var(--green-l); color: #166534; }
  .badge--gray  { background: #F3F4F6; color: var(--text-muted); }
  .badge--red   { background: #FEE2E2; color: #991B1B; }
</style>
```

- [ ] **Step 2 : Créer `src/components/ui/StatCard.astro`**

```astro
---
interface Props {
  value: string;
  label: string;
  pole?: 'social' | 'epicerie' | 'sorties' | 'neutral';
}
const { value, label, pole = 'neutral' } = Astro.props;
---
<div class={`stat-card stat-card--${pole}`}>
  <div class="stat-card__value">{value}</div>
  <div class="stat-card__label">{label}</div>
</div>

<style>
  .stat-card {
    background: var(--white);
    border-radius: var(--radius-lg);
    padding: var(--space-xl) var(--space-lg);
    box-shadow: var(--shadow-sm);
    border-bottom: 4px solid var(--border);
    text-align: center;
  }
  .stat-card--social   { border-bottom-color: var(--blue); }
  .stat-card--epicerie { border-bottom-color: var(--gold); }
  .stat-card--sorties  { border-bottom-color: var(--green); }
  .stat-card--neutral  { border-bottom-color: var(--navy); }

  .stat-card__value {
    font-family: var(--font-display);
    font-size: 56px;
    font-weight: 700;
    line-height: 1;
    color: var(--text);
    margin-bottom: var(--space-sm);
  }
  .stat-card__label {
    font-size: 14px;
    color: var(--text-muted);
    line-height: 1.4;
  }
</style>
```

- [ ] **Step 3 : Créer `src/components/ui/PoleTag.astro`**

```astro
---
import SvgIcon from './SvgIcon.astro';
interface Props {
  pole: 'social' | 'epicerie' | 'sorties';
}
const { pole } = Astro.props;
const config = {
  social:   { label: 'Suivi social',         icon: 'users',  class: 'tag--social'   },
  epicerie: { label: 'Épicerie',              icon: 'basket', class: 'tag--epicerie' },
  sorties:  { label: 'Sorties pédagogiques', icon: 'bus',    class: 'tag--sorties'  },
};
const c = config[pole];
---
<span class={`pole-tag ${c.class}`}>
  <SvgIcon name={c.icon} size={13} />
  {c.label}
</span>

<style>
  .pole-tag {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    font-size: 11px;
    font-weight: 600;
    padding: 3px 10px;
    border-radius: var(--radius-full);
  }
  .tag--social   { background: var(--blue-l);  color: var(--blue);  }
  .tag--epicerie { background: var(--gold-l);  color: #92400E; }
  .tag--sorties  { background: var(--green-l); color: #166534; }
</style>
```

- [ ] **Step 4 : Créer `src/components/layout/DemoBanner.astro`**

```astro
---
---
<div class="demo-bar">
  <span class="demo-bar__label">Site de démonstration — La Passerelle</span>
  <a href="/admin" class="demo-bar__btn">Voir l'administration</a>
</div>

<style is:global>
  body { padding-top: 36px; }
  .site-nav { top: 36px !important; }
</style>

<style>
  .demo-bar {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 400;
    background: #1e3a5f;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 24px;
    padding: 8px 16px;
    font-family: 'Instrument Sans', system-ui, sans-serif;
    font-size: 12px;
  }
  .demo-bar__label { color: #a8c4e0; }
  .demo-bar__btn {
    background: var(--blue);
    color: #fff;
    padding: 4px 14px;
    border-radius: 4px;
    font-weight: 600;
    font-size: 11px;
  }
</style>
```

- [ ] **Step 5 : Créer `src/components/layout/Nav.astro`**

```astro
---
const links = [
  { href: '/nos-actions', label: 'Nos actions' },
  { href: '/epicerie', label: 'Épicerie sociale' },
  { href: '/agenda', label: 'Agenda' },
  { href: '/nous-rejoindre', label: 'Nous rejoindre' },
  { href: '/contact', label: 'Contact' },
];
const current = Astro.url.pathname;
---
<nav class="site-nav">
  <div class="nav-inner container">
    <a href="/" class="nav-logo">
      <img src="/images/logo-passerelle.jpg" alt="La Passerelle" height="40" />
    </a>
    <ul class="nav-links">
      {links.map(l => (
        <li><a href={l.href} class={current === l.href ? 'active' : ''}>{l.label}</a></li>
      ))}
    </ul>
    <a href="/nous-rejoindre" class="nav-cta">Devenir bénévole</a>
  </div>
</nav>

<style>
  .site-nav {
    position: sticky;
    top: 0;
    z-index: 300;
    background: var(--white);
    border-bottom: 1px solid var(--border);
    box-shadow: var(--shadow-sm);
  }
  .nav-inner {
    display: flex;
    align-items: center;
    gap: var(--space-xl);
    height: 64px;
  }
  .nav-logo img { height: 40px; width: auto; object-fit: contain; }
  .nav-links {
    display: flex;
    list-style: none;
    gap: var(--space-lg);
    margin: 0;
    flex: 1;
  }
  .nav-links a {
    font-size: 14px;
    font-weight: 500;
    color: var(--text-muted);
    transition: color .15s;
  }
  .nav-links a:hover, .nav-links a.active { color: var(--blue); }
  .nav-cta {
    background: var(--blue);
    color: #fff;
    padding: 8px 18px;
    border-radius: var(--radius-full);
    font-size: 13px;
    font-weight: 600;
    white-space: nowrap;
  }
</style>
```

- [ ] **Step 6 : Créer `src/components/layout/Footer.astro`**

```astro
---
---
<footer class="site-footer">
  <div class="container footer-grid">
    <div class="footer-brand">
      <img src="/images/logo-passerelle.jpg" alt="La Passerelle" height="36" class="footer-logo" />
      <p>Espace de vie sociale ouvert à tous les habitants de Blanquefort et alentours.</p>
    </div>
    <div class="footer-col">
      <h4>Nos actions</h4>
      <ul>
        <li><a href="/nos-actions">Suivi social</a></li>
        <li><a href="/epicerie">Épicerie sociale</a></li>
        <li><a href="/nos-actions">Sorties pédagogiques</a></li>
        <li><a href="/agenda">Agenda</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>L'association</h4>
      <ul>
        <li><a href="/nous-rejoindre">Devenir bénévole</a></li>
        <li><a href="/contact">Nous contacter</a></li>
        <li><a href="/mentions-legales">Mentions légales</a></li>
        <li><a href="/politique-de-confidentialite">Confidentialité</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Contact</h4>
      <p>14 rue de la Fraternité<br/>33290 Blanquefort</p>
      <p>05 56 00 00 00</p>
      <p>contact@lapasserelle-blanquefort.fr</p>
    </div>
  </div>
  <div class="footer-bottom container">
    <span>© 2026 La Passerelle — Association loi 1901</span>
  </div>
</footer>

<style>
  .site-footer { background: var(--navy); color: rgba(255,255,255,.75); padding: var(--space-2xl) 0 0; margin-top: var(--space-3xl); }
  .footer-logo { filter: brightness(0) invert(1); opacity: .85; margin-bottom: var(--space-md); }
  .footer-grid { display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: var(--space-2xl); padding-bottom: var(--space-2xl); }
  .footer-brand p { font-size: 13px; line-height: 1.6; opacity: .7; }
  .footer-col h4 { font-family: var(--font-display); font-size: 16px; color: #fff; margin-bottom: var(--space-md); }
  .footer-col ul { list-style: none; display: flex; flex-direction: column; gap: 8px; }
  .footer-col a { font-size: 13px; opacity: .7; transition: opacity .15s; }
  .footer-col a:hover { opacity: 1; }
  .footer-col p { font-size: 13px; opacity: .7; margin-bottom: 6px; }
  .footer-bottom { border-top: 1px solid rgba(255,255,255,.1); padding: var(--space-md) 0; font-size: 12px; opacity: .5; }
</style>
```

- [ ] **Step 7 : Créer `src/layouts/Layout.astro`**

```astro
---
import '../styles/global.css';
import DemoBanner from '../components/layout/DemoBanner.astro';
import Nav from '../components/layout/Nav.astro';
import Footer from '../components/layout/Footer.astro';

interface Props {
  title: string;
  description?: string;
}
const { title, description = "La Passerelle — Espace de vie sociale, Blanquefort" } = Astro.props;
---
<!doctype html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content={description} />
  <title>{title} — La Passerelle</title>
  <link rel="icon" type="image/jpeg" href="/images/logo-passerelle.jpg" />
</head>
<body>
  <DemoBanner />
  <Nav />
  <main>
    <slot />
  </main>
  <Footer />
</body>
</html>
```

- [ ] **Step 8 : Copier le logo dans public/**

```bash
mkdir -p /var/www/la-passerelle/public/images
cp /var/www/la-passerelle/logo-passerelle.jpg /var/www/la-passerelle/public/images/logo-passerelle.jpg
```

- [ ] **Step 9 : Vérifier**

```bash
npm run dev
```
Ouvrir http://localhost:4321 → DemoBanner navy en haut, Nav sticky avec logo, Footer navy en bas.
```bash
npm run build
```
Expected: build OK, aucune erreur.

- [ ] **Step 10 : Commit**

```bash
git add src/components/ src/layouts/ public/
git commit -m "feat: composants UI + layout public (Nav, Footer, DemoBanner)"
```

---

### Task 6 : Page d'accueil

**Files:**
- Create: `src/components/home/Hero.astro`
- Create: `src/components/home/ThreePoles.astro`
- Create: `src/components/home/Stats.astro`
- Create: `src/components/home/Actualites.astro`
- Create: `src/components/home/EpicerieCta.astro`
- Modify: `src/pages/index.astro`

- [ ] **Step 1 : Créer `src/components/home/Hero.astro`**

```astro
---
---
<section class="hero">
  <svg class="hero-arc" viewBox="0 0 600 300" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
    <path d="M 0 300 A 300 300 0 0 1 600 300" fill="none" stroke="#D97706" stroke-width="2" opacity="0.15"/>
    <path d="M 60 300 A 240 240 0 0 1 540 300" fill="none" stroke="#D97706" stroke-width="1.5" opacity="0.10"/>
  </svg>
  <div class="container hero-inner">
    <div class="hero-content">
      <span class="hero-label">Association loi 1901 — Blanquefort, Gironde</span>
      <h1 class="hero-title">Un espace de vie sociale<br/><em>ouvert à tous</em></h1>
      <p class="hero-sub">La Passerelle accompagne les habitants de Blanquefort à travers le suivi social, l'épicerie solidaire et des sorties pédagogiques ouvertes à toutes et à tous.</p>
      <div class="hero-actions">
        <a href="/nos-actions" class="btn-primary">Découvrir nos actions</a>
        <a href="/contact" class="btn-outline">Nous contacter</a>
      </div>
    </div>
    <div class="hero-visual" aria-hidden="true">
      <svg viewBox="0 0 300 280" xmlns="http://www.w3.org/2000/svg">
        <path d="M 30 280 A 140 140 0 0 1 270 280" fill="none" stroke="#D97706" stroke-width="3" opacity="0.4"/>
        <circle cx="150" cy="120" r="50" fill="#EFF4FF" stroke="#1A56DB" stroke-width="2"/>
        <circle cx="80" cy="210" r="35" fill="#FEF3C7" stroke="#D97706" stroke-width="2"/>
        <circle cx="220" cy="210" r="35" fill="#DCFCE7" stroke="#2D8A4E" stroke-width="2"/>
        <line x1="150" y1="170" x2="80" y2="175" stroke="#E5E7EB" stroke-width="1.5"/>
        <line x1="150" y1="170" x2="220" y2="175" stroke="#E5E7EB" stroke-width="1.5"/>
        <text x="150" y="115" text-anchor="middle" font-size="11" fill="#1A56DB" font-family="Instrument Sans, sans-serif">Suivi social</text>
        <text x="150" y="130" text-anchor="middle" font-size="11" fill="#1A56DB" font-family="Instrument Sans, sans-serif">380 bénéficiaires</text>
        <text x="80" y="208" text-anchor="middle" font-size="10" fill="#92400E" font-family="Instrument Sans, sans-serif">Épicerie</text>
        <text x="220" y="208" text-anchor="middle" font-size="10" fill="#166534" font-family="Instrument Sans, sans-serif">Sorties</text>
      </svg>
    </div>
  </div>
</section>

<style>
  .hero { position: relative; background: var(--cream); overflow: hidden; padding: var(--space-3xl) 0; }
  .hero-arc { position: absolute; bottom: -40px; right: -60px; width: 500px; pointer-events: none; }
  .hero-inner { display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-2xl); align-items: center; }
  .hero-label { display: inline-block; font-size: 12px; font-weight: 600; color: var(--blue); letter-spacing: .08em; text-transform: uppercase; margin-bottom: var(--space-md); background: var(--blue-l); padding: 4px 12px; border-radius: var(--radius-full); }
  .hero-title { font-size: clamp(36px, 4vw, 56px); font-weight: 700; color: var(--text); margin-bottom: var(--space-lg); line-height: 1.1; }
  .hero-title em { color: var(--blue); font-style: italic; }
  .hero-sub { font-size: 16px; color: var(--text-muted); line-height: 1.7; margin-bottom: var(--space-xl); max-width: 480px; }
  .hero-actions { display: flex; gap: var(--space-md); flex-wrap: wrap; }
  .btn-primary { background: var(--blue); color: #fff; padding: 12px 28px; border-radius: var(--radius-full); font-weight: 600; font-size: 14px; }
  .btn-outline { border: 2px solid var(--blue); color: var(--blue); padding: 10px 28px; border-radius: var(--radius-full); font-weight: 600; font-size: 14px; }
  .hero-visual { display: flex; justify-content: center; }
  .hero-visual svg { width: 100%; max-width: 340px; }
</style>
```

- [ ] **Step 2 : Créer `src/components/home/ThreePoles.astro`**

```astro
---
import SvgIcon from '../ui/SvgIcon.astro';
const poles = [
  { icon: 'users', title: 'Suivi social', description: "Accompagnement personnalisé des personnes en situation de précarité : accès aux droits, démarches administratives, orientation et soutien.", href: '/nos-actions#social', color: 'var(--blue)', light: 'var(--blue-l)' },
  { icon: 'basket', title: 'Épicerie sociale', description: "Accès à une alimentation équilibrée à tarif solidaire. Produits frais, épicerie sèche et hygiène disponibles sur rendez-vous.", href: '/epicerie', color: 'var(--gold)', light: 'var(--gold-l)' },
  { icon: 'bus', title: 'Sorties pédagogiques', description: "Découverte culturelle, sportive et naturelle pour rompre l'isolement et créer des liens. Tarifs solidaires accessibles à tous.", href: '/nos-actions#sorties', color: 'var(--green)', light: 'var(--green-l)' },
];
---
<section class="section poles">
  <div class="container">
    <h2 class="section-title">Trois pôles, une mission commune</h2>
    <p class="section-sub">Accompagner chaque habitant vers plus d'autonomie et de lien social.</p>
    <div class="poles-grid">
      {poles.map(p => (
        <div class="pole-card" style={`--pole: ${p.color}; --pole-l: ${p.light};`}>
          <div class="pole-card__icon"><SvgIcon name={p.icon} size={28} /></div>
          <h3>{p.title}</h3>
          <p>{p.description}</p>
          <a href={p.href} class="pole-card__link">En savoir plus <SvgIcon name="arrow-right" size={14} /></a>
        </div>
      ))}
    </div>
  </div>
</section>
<style>
  .section-title { font-size: clamp(28px, 3vw, 42px); text-align: center; margin-bottom: var(--space-sm); }
  .section-sub { text-align: center; color: var(--text-muted); font-size: 16px; margin-bottom: var(--space-2xl); }
  .poles-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: var(--space-lg); }
  .pole-card { background: var(--white); border-radius: var(--radius-lg); padding: var(--space-xl); box-shadow: var(--shadow-sm); border-top: 3px solid var(--pole); display: flex; flex-direction: column; gap: var(--space-md); }
  .pole-card__icon { width: 52px; height: 52px; background: var(--pole-l); border-radius: var(--radius); display: flex; align-items: center; justify-content: center; color: var(--pole); }
  .pole-card h3 { font-size: 22px; }
  .pole-card p { font-size: 14px; color: var(--text-muted); line-height: 1.65; flex: 1; }
  .pole-card__link { display: inline-flex; align-items: center; gap: 6px; font-size: 13px; font-weight: 600; color: var(--pole); }
</style>
```

- [ ] **Step 3 : Créer `src/components/home/Stats.astro`**

```astro
---
import StatCard from '../ui/StatCard.astro';
const stats = [
  { value: '380', label: 'personnes accompagnées\nchaque année', pole: 'social' },
  { value: '47',  label: 'bénévoles actifs\nen 2026', pole: 'neutral' },
  { value: '2 400', label: 'passages épicerie\npar an', pole: 'epicerie' },
  { value: '18',  label: 'sorties pédagogiques\norganisées', pole: 'sorties' },
];
---
<section class="section--sm stats-section">
  <div class="container">
    <div class="stats-grid">
      {stats.map(s => <StatCard value={s.value} label={s.label} pole={s.pole as any} />)}
    </div>
  </div>
</section>
<style>
  .stats-section { background: var(--cream); }
  .stats-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: var(--space-lg); }
</style>
```

- [ ] **Step 4 : Créer `src/components/home/Actualites.astro`**

```astro
---
import PoleTag from '../ui/PoleTag.astro';
import actualites from '../../data/actualites.json';
const shown = actualites.slice(0, 3);
function formatDate(iso: string) {
  return new Date(iso).toLocaleDateString('fr-FR', { day: 'numeric', month: 'long', year: 'numeric' });
}
---
<section class="section actu-section">
  <div class="container">
    <h2 class="section-title">Actualités</h2>
    <div class="actu-grid">
      {shown.map(a => (
        <article class="actu-card">
          <div class="actu-card__meta">
            <time datetime={a.date}>{formatDate(a.date)}</time>
            <PoleTag pole={a.pole as any} />
          </div>
          <h3>{a.titre}</h3>
          <p>{a.extrait}</p>
          <a href="#" class="actu-link">Lire la suite →</a>
        </article>
      ))}
    </div>
  </div>
</section>
<style>
  .actu-section { background: var(--white); }
  .actu-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: var(--space-lg); margin-top: var(--space-2xl); }
  .actu-card { background: var(--cream); border-radius: var(--radius-lg); padding: var(--space-lg); display: flex; flex-direction: column; gap: var(--space-sm); }
  .actu-card__meta { display: flex; align-items: center; gap: var(--space-sm); flex-wrap: wrap; }
  .actu-card__meta time { font-size: 12px; color: var(--text-muted); }
  .actu-card h3 { font-size: 18px; font-weight: 700; line-height: 1.3; }
  .actu-card p { font-size: 13px; color: var(--text-muted); line-height: 1.6; flex: 1; }
  .actu-link { font-size: 13px; font-weight: 600; color: var(--blue); }
</style>
```

- [ ] **Step 5 : Créer `src/components/home/EpicerieCta.astro`**

```astro
---
---
<section class="epicerie-cta">
  <svg class="epicerie-cta__arc" viewBox="0 0 400 200" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
    <path d="M -20 200 A 220 220 0 0 1 420 200" fill="none" stroke="#D97706" stroke-width="2" opacity="0.2"/>
  </svg>
  <div class="container epicerie-cta__inner">
    <div>
      <span class="epicerie-cta__label">Épicerie sociale</span>
      <h2>Vous avez besoin<br/>de l'épicerie sociale&nbsp;?</h2>
      <p>L'épicerie La Passerelle propose des produits alimentaires et d'hygiène à tarif solidaire. Sous conditions de ressources, sur rendez-vous.</p>
    </div>
    <div class="epicerie-cta__actions">
      <a href="/epicerie" class="btn-gold">En savoir plus</a>
      <a href="/contact" class="btn-ghost">Nous contacter</a>
    </div>
  </div>
</section>
<style>
  .epicerie-cta { position: relative; background: var(--navy); overflow: hidden; padding: var(--space-3xl) 0; }
  .epicerie-cta__arc { position: absolute; bottom: -30px; right: -40px; width: 400px; pointer-events: none; }
  .epicerie-cta__inner { display: flex; align-items: center; justify-content: space-between; gap: var(--space-2xl); }
  .epicerie-cta__label { display: inline-block; font-size: 11px; font-weight: 600; letter-spacing: .1em; text-transform: uppercase; color: var(--gold); margin-bottom: var(--space-md); }
  .epicerie-cta h2 { font-size: clamp(28px, 3vw, 42px); color: #fff; font-weight: 700; line-height: 1.15; margin-bottom: var(--space-md); }
  .epicerie-cta p { font-size: 15px; color: rgba(255,255,255,.65); line-height: 1.7; max-width: 480px; }
  .epicerie-cta__actions { display: flex; flex-direction: column; gap: var(--space-sm); flex-shrink: 0; }
  .btn-gold { background: var(--gold); color: var(--navy); padding: 12px 28px; border-radius: var(--radius-full); font-weight: 700; font-size: 14px; white-space: nowrap; }
  .btn-ghost { border: 1.5px solid rgba(255,255,255,.3); color: rgba(255,255,255,.8); padding: 10px 28px; border-radius: var(--radius-full); font-size: 14px; white-space: nowrap; }
</style>
```

- [ ] **Step 6 : Écrire `src/pages/index.astro`**

```astro
---
import Layout from '../layouts/Layout.astro';
import Hero from '../components/home/Hero.astro';
import ThreePoles from '../components/home/ThreePoles.astro';
import Stats from '../components/home/Stats.astro';
import Actualites from '../components/home/Actualites.astro';
import EpicerieCta from '../components/home/EpicerieCta.astro';
---
<Layout title="Accueil" description="La Passerelle — Espace de vie sociale, Blanquefort.">
  <Hero />
  <ThreePoles />
  <Stats />
  <Actualites />
  <EpicerieCta />
</Layout>
```

- [ ] **Step 7 : Vérifier**

```bash
npm run dev
```
http://localhost:4321 → Hero crème + SVG, 3 cards pôles, 4 stats, 3 actualités, CTA navy/gold.

```bash
npm run build
```
Expected: OK.

- [ ] **Step 8 : Commit**

```bash
git add src/components/home/ src/pages/index.astro
git commit -m "feat: page d'accueil (Hero, ThreePoles, Stats, Actualites, EpicerieCta)"
```

---

### Task 7 : Pages Nos actions + Épicerie + Agenda

**Files:**
- Create: `src/pages/nos-actions.astro`
- Create: `src/pages/epicerie.astro`
- Create: `src/pages/agenda.astro`

- [ ] **Step 1 : Créer `src/pages/nos-actions.astro`**

La page présente les 3 pôles en sections alternées. Importe `activites.json` et filtre par pôle. Structure :
- Hero page (fond navy) : titre "Nos actions" + chapô
- Section #social : PoleTag + h2 + texte + liste de checks (SVG check) + cards des activités filtrées
- Section #epicerie (fond blanc) : même structure, couleur gold, direction inversée
- Section #sorties : même structure, couleur green

```astro
---
import Layout from '../layouts/Layout.astro';
import SvgIcon from '../components/ui/SvgIcon.astro';
import PoleTag from '../components/ui/PoleTag.astro';
import activites from '../data/activites.json';
const social   = activites.filter(a => a.pole === 'social');
const epicerie = activites.filter(a => a.pole === 'epicerie');
const sorties  = activites.filter(a => a.pole === 'sorties');
---
<Layout title="Nos actions">
  <section class="page-hero">
    <div class="container">
      <h1>Nos actions</h1>
      <p>La Passerelle agit sur trois axes complémentaires pour accompagner chaque habitant.</p>
    </div>
  </section>

  <!-- Section Suivi social -->
  <section class="pole-section" id="social">
    <div class="container pole-grid">
      <div class="pole-text">
        <PoleTag pole="social" />
        <h2>Suivi social</h2>
        <p>Nos bénévoles formés accompagnent les personnes en situation de vulnérabilité dans leurs démarches : accès aux droits, aide administrative, orientation.</p>
        <ul class="pole-features">
          <li><SvgIcon name="check" size={16} /><span>Permanences lundi et jeudi matin</span></li>
          <li><SvgIcon name="check" size={16} /><span>Accompagnement aux démarches numériques</span></li>
          <li><SvgIcon name="check" size={16} /><span>Ateliers de français langue étrangère (FLE)</span></li>
          <li><SvgIcon name="check" size={16} /><span>Groupes de parole mensuels</span></li>
        </ul>
      </div>
      <div class="pole-activities">
        <h3>Activités</h3>
        {social.map(a => (
          <div class="activity-item">
            <div class="ai-header"><strong>{a.titre}</strong><span>{a.recurrence}</span></div>
            <p>{a.description}</p>
            <span class="ai-lieu"><SvgIcon name="pin" size={13} />{a.lieu}</span>
          </div>
        ))}
      </div>
    </div>
  </section>

  <!-- Section Épicerie -->
  <section class="pole-section pole-section--alt" id="epicerie">
    <div class="container pole-grid pole-grid--rev">
      <div class="pole-activities">
        <h3>Activités</h3>
        {epicerie.map(a => (
          <div class="activity-item activity-item--gold">
            <div class="ai-header"><strong>{a.titre}</strong><span>{a.recurrence}</span></div>
            <p>{a.description}</p>
            <span class="ai-lieu"><SvgIcon name="pin" size={13} />{a.lieu}</span>
          </div>
        ))}
      </div>
      <div class="pole-text">
        <PoleTag pole="epicerie" />
        <h2>Épicerie sociale</h2>
        <p>Accès à une alimentation équilibrée à tarif solidaire. Produits frais, épicerie sèche et hygiène sur rendez-vous, sous conditions de ressources.</p>
        <ul class="pole-features pole-features--gold">
          <li><SvgIcon name="check" size={16} /><span>Produits frais livrés chaque semaine</span></li>
          <li><SvgIcon name="check" size={16} /><span>Quota adapté à la composition du foyer</span></li>
          <li><SvgIcon name="check" size={16} /><span>Accès sur rendez-vous, confidentiel</span></li>
        </ul>
        <a href="/epicerie" class="pole-cta pole-cta--gold">En savoir plus →</a>
      </div>
    </div>
  </section>

  <!-- Section Sorties -->
  <section class="pole-section" id="sorties">
    <div class="container pole-grid">
      <div class="pole-text">
        <PoleTag pole="sorties" />
        <h2>Sorties pédagogiques</h2>
        <p>18 sorties par an pour rompre l'isolement et créer du lien. Tarification solidaire accessible à tous les budgets, transport organisé depuis Blanquefort.</p>
        <ul class="pole-features pole-features--green">
          <li><SvgIcon name="check" size={16} /><span>Sorties en famille : plage, châteaux, musées</span></li>
          <li><SvgIcon name="check" size={16} /><span>Tarif solidaire de 2 à 6 €</span></li>
          <li><SvgIcon name="check" size={16} /><span>Transport organisé depuis Blanquefort</span></li>
        </ul>
      </div>
      <div class="pole-activities">
        <h3>Activités</h3>
        {sorties.map(a => (
          <div class="activity-item activity-item--green">
            <div class="ai-header"><strong>{a.titre}</strong><span>{a.recurrence}</span></div>
            <p>{a.description}</p>
            <span class="ai-lieu"><SvgIcon name="pin" size={13} />{a.lieu}</span>
          </div>
        ))}
      </div>
    </div>
  </section>
</Layout>

<style>
  .page-hero { background: var(--navy); color: #fff; padding: var(--space-2xl) 0; margin-bottom: var(--space-3xl); }
  .page-hero h1 { font-size: clamp(32px, 4vw, 52px); margin-bottom: var(--space-md); }
  .page-hero p { font-size: 16px; color: rgba(255,255,255,.7); max-width: 560px; }
  .pole-section { padding: var(--space-3xl) 0; }
  .pole-section--alt { background: var(--white); }
  .pole-grid { display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-2xl); align-items: start; }
  .pole-grid--rev { direction: rtl; }
  .pole-grid--rev > * { direction: ltr; }
  .pole-text h2 { font-size: clamp(28px, 3vw, 42px); margin: var(--space-md) 0; }
  .pole-text p { font-size: 15px; color: var(--text-muted); line-height: 1.7; margin-bottom: var(--space-lg); }
  .pole-features { list-style: none; display: flex; flex-direction: column; gap: var(--space-sm); margin-bottom: var(--space-lg); }
  .pole-features li { display: flex; align-items: flex-start; gap: 10px; font-size: 14px; color: var(--text-muted); }
  .pole-features li svg { color: var(--blue); flex-shrink: 0; margin-top: 2px; }
  .pole-features--gold li svg { color: var(--gold); }
  .pole-features--green li svg { color: var(--green); }
  .pole-cta { display: inline-block; padding: 10px 22px; border-radius: var(--radius-full); font-weight: 600; font-size: 13px; }
  .pole-cta--gold { background: var(--gold-l); color: #92400E; }
  .pole-activities h3 { font-size: 20px; margin-bottom: var(--space-lg); }
  .activity-item { background: var(--cream); border-radius: var(--radius); padding: var(--space-md); margin-bottom: var(--space-sm); border-left: 3px solid var(--blue); }
  .activity-item--gold { border-left-color: var(--gold); }
  .activity-item--green { border-left-color: var(--green); }
  .ai-header { display: flex; justify-content: space-between; gap: var(--space-sm); margin-bottom: 4px; }
  .ai-header strong { font-size: 14px; }
  .ai-header span { font-size: 11px; color: var(--text-muted); }
  .activity-item p { font-size: 13px; color: var(--text-muted); line-height: 1.5; margin-bottom: 6px; }
  .ai-lieu { display: flex; align-items: center; gap: 5px; font-size: 12px; color: var(--text-muted); }
</style>
```

- [ ] **Step 2 : Créer `src/pages/epicerie.astro`**

Page dédiée à l'épicerie sociale. Structure :
- Hero navy avec bordure gold en bas
- Section "Comment ça marche" : 4 étapes en grid avec numéros Cormorant
- Section "Ce que vous trouverez" : 4 cards catégories (fond gold-l)
- CTA section fond gold : "Demander l'accès" → bouton navy
- FAQ : 4 questions en `<details>` natif HTML

```astro
---
import Layout from '../layouts/Layout.astro';
import SvgIcon from '../components/ui/SvgIcon.astro';
const etapes = [
  { num: '01', titre: 'Prendre contact', desc: "Appelez-nous ou venez lors d'une permanence. Nous évaluons votre situation dans le respect et la confidentialité." },
  { num: '02', titre: 'Constitution du dossier', desc: "Quelques justificatifs : avis d'imposition, justificatif de domicile, composition du foyer. Accompagnement possible." },
  { num: '03', titre: 'Ouverture des droits', desc: "Après validation, vous recevez votre carte d'accès et votre quota mensuel selon la taille de votre foyer." },
  { num: '04', titre: 'Vos passages mensuels', desc: "Venez choisir vos produits sur rendez-vous. Fruits, légumes, épicerie sèche, produits frais et hygiène disponibles." },
];
const categories = [
  { label: 'Fruits & légumes', desc: 'Produits frais livrés chaque semaine par nos partenaires maraîchers.' },
  { label: 'Épicerie sèche', desc: 'Riz, pâtes, conserves, huile, farine, légumes secs…' },
  { label: 'Produits frais', desc: 'Lait, yaourts, œufs, fromages selon les arrivages.' },
  { label: 'Hygiène & entretien', desc: 'Savon, shampooing, dentifrice, lessive, papier toilette…' },
];
const faq = [
  { q: "Qui peut bénéficier de l'épicerie ?", r: "Toute personne résidant à Blanquefort, sous conditions de ressources (QF < 700 €/mois/personne)." },
  { q: "Combien coûtent les produits ?", r: "Environ 10 à 20 % du prix du marché. Un panier famille de 4 personnes revient à 15–25 € pour 40–50 kg." },
  { q: "Peut-on s'inscrire à n'importe quel moment ?", r: "Oui, inscriptions ouvertes toute l'année. Venez lors d'une permanence ou appelez-nous." },
  { q: "Les produits sont-ils de bonne qualité ?", r: "Absolument. Nos bénévoles sélectionnent les produits avec soin, refusent tout produit périmé." },
];
---
<Layout title="Épicerie sociale">
  <section class="page-hero page-hero--gold"><div class="container"><h1>Épicerie sociale</h1><p>Des produits de qualité à tarif solidaire pour les familles en difficulté financière.</p></div></section>
  <section class="section"><div class="container"><h2 class="section-title">Comment ça marche ?</h2>
    <div class="etapes">{etapes.map(e => (<div class="etape"><div class="etape__num">{e.num}</div><h3>{e.titre}</h3><p>{e.desc}</p></div>))}</div>
  </div></section>
  <section class="section section--white"><div class="container"><h2 class="section-title">Ce que vous trouverez</h2>
    <div class="categories">{categories.map(c => (<div class="category-card"><SvgIcon name="basket" size={24} /><h3>{c.label}</h3><p>{c.desc}</p></div>))}</div>
  </div></section>
  <section class="epicerie-dark-cta"><div class="container edc-inner"><div><h2>Demander l'accès à l'épicerie</h2><p>Notre équipe vous accueille sans jugement. Contactez-nous pour un premier rendez-vous confidentiel.</p></div><a href="/contact" class="btn-navy">Prendre contact</a></div></section>
  <section class="section"><div class="container faq-wrap"><h2 class="section-title">Questions fréquentes</h2>
    <div class="faq-list">{faq.map(f => (<details class="faq-item"><summary>{f.q}</summary><p>{f.r}</p></details>))}</div>
  </div></section>
</Layout>
<style>
  .page-hero { background: var(--navy); color: #fff; padding: var(--space-2xl) 0; margin-bottom: var(--space-3xl); }
  .page-hero--gold { border-bottom: 4px solid var(--gold); }
  .page-hero h1 { font-size: clamp(32px, 4vw, 52px); margin-bottom: var(--space-md); }
  .page-hero p { font-size: 16px; color: rgba(255,255,255,.7); max-width: 560px; }
  .section-title { font-size: clamp(28px, 3vw, 40px); text-align: center; margin-bottom: var(--space-2xl); }
  .section--white { background: var(--white); }
  .etapes { display: grid; grid-template-columns: repeat(4, 1fr); gap: var(--space-lg); }
  .etape { background: var(--white); border-radius: var(--radius-lg); padding: var(--space-lg); box-shadow: var(--shadow-sm); }
  .etape__num { font-family: var(--font-display); font-size: 48px; font-weight: 700; color: var(--gold); opacity: .5; line-height: 1; margin-bottom: var(--space-sm); }
  .etape h3 { font-size: 17px; margin-bottom: var(--space-sm); }
  .etape p { font-size: 13px; color: var(--text-muted); line-height: 1.6; }
  .categories { display: grid; grid-template-columns: repeat(4, 1fr); gap: var(--space-lg); }
  .category-card { background: var(--gold-l); border-radius: var(--radius-lg); padding: var(--space-lg); }
  .category-card svg { color: var(--gold); margin-bottom: var(--space-sm); }
  .category-card h3 { font-size: 16px; margin-bottom: var(--space-sm); }
  .category-card p { font-size: 13px; color: var(--text-muted); line-height: 1.5; }
  .epicerie-dark-cta { background: var(--gold); padding: var(--space-2xl) 0; }
  .edc-inner { display: flex; align-items: center; justify-content: space-between; gap: var(--space-2xl); }
  .edc-inner h2 { font-size: clamp(24px, 2.5vw, 36px); color: var(--navy); margin-bottom: var(--space-sm); }
  .edc-inner p { font-size: 15px; color: rgba(12,31,63,.7); }
  .btn-navy { background: var(--navy); color: #fff; padding: 14px 32px; border-radius: var(--radius-full); font-weight: 700; font-size: 14px; white-space: nowrap; }
  .faq-wrap { max-width: 720px; }
  .faq-list { display: flex; flex-direction: column; gap: var(--space-sm); }
  .faq-item { background: var(--white); border-radius: var(--radius); border: 1px solid var(--border); }
  .faq-item summary { padding: var(--space-md) var(--space-lg); font-weight: 600; font-size: 15px; cursor: pointer; }
  .faq-item p { padding: 0 var(--space-lg) var(--space-md); font-size: 14px; color: var(--text-muted); line-height: 1.65; }
</style>
```

- [ ] **Step 3 : Créer `src/pages/agenda.astro`**

Page agenda avec timeline groupée par date et filtres par pôle en JavaScript.

```astro
---
import Layout from '../layouts/Layout.astro';
import PoleTag from '../components/ui/PoleTag.astro';
import SvgIcon from '../components/ui/SvgIcon.astro';
import agenda from '../data/agenda.json';

const byDate: Record<string, typeof agenda> = {};
for (const evt of agenda) {
  if (!byDate[evt.date]) byDate[evt.date] = [];
  byDate[evt.date].push(evt);
}
const dates = Object.keys(byDate).sort();

function formatDateLong(iso: string) {
  return new Date(iso + 'T00:00:00').toLocaleDateString('fr-FR', { weekday: 'long', day: 'numeric', month: 'long' });
}
const poleColors: Record<string, string> = { social: 'var(--blue)', epicerie: 'var(--gold)', sorties: 'var(--green)' };
---
<Layout title="Agenda">
  <section class="page-hero"><div class="container"><h1>Agenda</h1><p>Activités, ateliers et permanences organisés par La Passerelle.</p></div></section>
  <section class="section--sm"><div class="container">
    <div class="agenda-filters">
      <span class="filter-label">Filtrer :</span>
      <button class="filter-btn filter-btn--active" data-pole="all">Tous</button>
      <button class="filter-btn" data-pole="social">Suivi social</button>
      <button class="filter-btn" data-pole="epicerie">Épicerie</button>
      <button class="filter-btn" data-pole="sorties">Sorties</button>
    </div>
    <div class="timeline" id="timeline">
      {dates.map(date => (
        <div class="timeline-day" data-date={date}>
          <div class="timeline-date"><span>{formatDateLong(date)}</span></div>
          <div class="timeline-events">
            {byDate[date].map(evt => (
              <div class="timeline-event" data-pole={evt.pole} style={`border-left-color: ${poleColors[evt.pole]};`}>
                <div class="event-header"><strong>{evt.titre}</strong><PoleTag pole={evt.pole as any} /></div>
                <div class="event-meta">
                  <span><SvgIcon name="clock" size={13} />{evt.heure_debut} – {evt.heure_fin}</span>
                  <span><SvgIcon name="pin" size={13} />{evt.lieu}</span>
                </div>
                <p>{evt.description}</p>
              </div>
            ))}
          </div>
        </div>
      ))}
    </div>
  </div></section>
</Layout>
<style>
  .page-hero { background: var(--navy); color: #fff; padding: var(--space-2xl) 0; margin-bottom: var(--space-2xl); }
  .page-hero h1 { font-size: clamp(32px, 4vw, 52px); margin-bottom: var(--space-md); }
  .page-hero p { font-size: 16px; color: rgba(255,255,255,.7); max-width: 560px; }
  .agenda-filters { display: flex; align-items: center; gap: var(--space-sm); margin-bottom: var(--space-2xl); flex-wrap: wrap; }
  .filter-label { font-size: 13px; color: var(--text-muted); font-weight: 500; }
  .filter-btn { padding: 6px 16px; border-radius: var(--radius-full); border: 1.5px solid var(--border); background: var(--white); color: var(--text-muted); font-size: 13px; font-weight: 500; cursor: pointer; }
  .filter-btn--active { border-color: var(--blue); color: var(--blue); background: var(--blue-l); }
  .timeline { display: flex; flex-direction: column; gap: var(--space-lg); }
  .timeline-day { display: grid; grid-template-columns: 180px 1fr; gap: var(--space-lg); align-items: start; }
  .timeline-date span { font-family: var(--font-display); font-size: 18px; font-weight: 600; color: var(--text); text-transform: capitalize; position: sticky; top: 80px; }
  .timeline-events { display: flex; flex-direction: column; gap: var(--space-sm); }
  .timeline-event { background: var(--white); border-radius: var(--radius); padding: var(--space-md); border-left: 3px solid var(--blue); box-shadow: var(--shadow-sm); }
  .event-header { display: flex; justify-content: space-between; align-items: flex-start; gap: var(--space-sm); margin-bottom: var(--space-sm); }
  .event-header strong { font-size: 15px; }
  .event-meta { display: flex; gap: var(--space-md); margin-bottom: var(--space-sm); }
  .event-meta span { display: flex; align-items: center; gap: 5px; font-size: 12px; color: var(--text-muted); }
  .timeline-event p { font-size: 13px; color: var(--text-muted); line-height: 1.5; }
</style>
<script>
  const btns = document.querySelectorAll<HTMLButtonElement>('.filter-btn');
  const days = document.querySelectorAll<HTMLElement>('.timeline-day');
  btns.forEach(btn => {
    btn.addEventListener('click', () => {
      btns.forEach(b => b.classList.remove('filter-btn--active'));
      btn.classList.add('filter-btn--active');
      const pole = btn.dataset.pole;
      days.forEach(day => {
        const evts = day.querySelectorAll<HTMLElement>('.timeline-event');
        let visible = 0;
        evts.forEach(evt => { const show = pole === 'all' || evt.dataset.pole === pole; evt.style.display = show ? '' : 'none'; if (show) visible++; });
        day.style.display = visible === 0 ? 'none' : '';
      });
    });
  });
</script>
```

- [ ] **Step 4 : Créer `src/pages/nous-rejoindre.astro`**

Page bénévolat. Structure :
- Hero navy
- 3 cards missions (une par pôle) avec PoleTag + titre + description + engagement temporel
- Formulaire d'inscription désactivé avec demo-notice amber (même pattern que contact.astro)
- 2 témoignages en blockquote (texte + prénom + rôle)

```astro
---
import Layout from '../layouts/Layout.astro';
import SvgIcon from '../components/ui/SvgIcon.astro';
import PoleTag from '../components/ui/PoleTag.astro';
const missions = [
  { pole: 'social', titre: 'Bénévole suivi social', desc: "Accueillez les bénéficiaires lors des permanences, aidez aux démarches administratives, participez aux ateliers. Formation assurée.", engagement: 'À partir de 2h/semaine' },
  { pole: 'epicerie', titre: 'Bénévole épicerie', desc: "Réceptionnez les dons, aidez les bénéficiaires à constituer leur panier, gérez les stocks avec notre outil.", engagement: 'À partir de 3h/semaine' },
  { pole: 'sorties', titre: 'Accompagnateur·rice sorties', desc: "Encadrez les sorties, gérez la logistique transport et les inscriptions, animez les temps de découverte.", engagement: 'Ponctuel — 1 sortie/mois' },
];
---
<Layout title="Nous rejoindre">
  <section class="page-hero"><div class="container"><h1>Rejoignez notre équipe</h1><p>47 bénévoles s'engagent chaque semaine. Rejoignez-nous !</p></div></section>
  <section class="section"><div class="container">
    <h2 class="section-title">Nos missions bénévoles</h2>
    <div class="missions-grid">
      {missions.map(m => (
        <div class="mission-card">
          <div class="mc-header"><PoleTag pole={m.pole as any} /><span class="mc-engagement">{m.engagement}</span></div>
          <h3>{m.titre}</h3>
          <p>{m.desc}</p>
        </div>
      ))}
    </div>
  </div></section>
  <section class="section section--white"><div class="container form-wrap">
    <h2>Devenir bénévole</h2>
    <div class="demo-notice"><SvgIcon name="alert" size={16} /><span>Formulaire désactivé — site de démonstration.</span></div>
    <form class="contact-form contact-form--disabled" aria-disabled="true">
      <div class="form-row">
        <div class="form-group"><label>Prénom</label><input type="text" value="Marie" disabled /></div>
        <div class="form-group"><label>Nom</label><input type="text" value="Dupont" disabled /></div>
      </div>
      <div class="form-group"><label>Email</label><input type="email" value="marie.dupont@email.fr" disabled /></div>
      <div class="form-group"><label>Pôle souhaité</label><select disabled><option>Suivi social</option><option>Épicerie sociale</option><option>Sorties pédagogiques</option></select></div>
      <div class="form-group"><label>Motivations</label><textarea rows="4" disabled>Disponible le jeudi matin, souhait d'accompagner les bénéficiaires.</textarea></div>
      <button type="submit" disabled>Envoyer ma candidature</button>
    </form>
  </div></section>
  <section class="section"><div class="container">
    <h2 class="section-title">Ils témoignent</h2>
    <div class="temoignages">
      <blockquote class="temoignage"><p>"Je viens chaque jeudi matin. Voir les gens avancer dans leurs démarches, c'est tellement gratifiant."</p><footer><strong>Sophie</strong> — Bénévole suivi social depuis 2 ans</footer></blockquote>
      <blockquote class="temoignage"><p>"L'épicerie m'a permis de rester actif depuis ma retraite tout en rendant service. Je ne regrette pas une seconde."</p><footer><strong>Marc</strong> — Bénévole épicerie depuis 1 an</footer></blockquote>
    </div>
  </div></section>
</Layout>
<style>
  .page-hero { background: var(--navy); color: #fff; padding: var(--space-2xl) 0; margin-bottom: var(--space-3xl); }
  .page-hero h1 { font-size: clamp(32px, 4vw, 52px); margin-bottom: var(--space-md); }
  .page-hero p { font-size: 16px; color: rgba(255,255,255,.7); max-width: 560px; }
  .section-title { font-size: clamp(28px, 3vw, 40px); text-align: center; margin-bottom: var(--space-2xl); }
  .section--white { background: var(--white); }
  .missions-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: var(--space-lg); }
  .mission-card { background: var(--white); border-radius: var(--radius-lg); padding: var(--space-xl); box-shadow: var(--shadow-sm); }
  .mc-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: var(--space-md); }
  .mc-engagement { font-size: 11px; color: var(--text-muted); }
  .mission-card h3 { font-size: 20px; margin-bottom: var(--space-sm); }
  .mission-card p { font-size: 14px; color: var(--text-muted); line-height: 1.65; }
  .form-wrap { max-width: 640px; }
  .form-wrap h2 { font-size: 32px; margin-bottom: var(--space-lg); }
  .demo-notice { display: flex; align-items: flex-start; gap: 10px; background: #FEF3C7; border: 1px solid #D97706; border-radius: var(--radius); padding: var(--space-sm) var(--space-md); margin-bottom: var(--space-lg); font-size: 13px; color: #92400E; }
  .demo-notice svg { color: var(--gold); flex-shrink: 0; }
  .contact-form { display: flex; flex-direction: column; gap: var(--space-md); }
  .contact-form--disabled { opacity: .55; pointer-events: none; user-select: none; }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-md); }
  .form-group { display: flex; flex-direction: column; gap: 6px; }
  .form-group label { font-size: 13px; font-weight: 600; }
  .form-group input, .form-group select, .form-group textarea { padding: 10px 14px; border: 1.5px solid var(--border); border-radius: var(--radius-sm); font-family: var(--font-body); font-size: 14px; background: var(--cream); }
  .contact-form button { align-self: flex-start; background: var(--blue); color: #fff; padding: 12px 28px; border-radius: var(--radius-full); font-weight: 600; font-size: 14px; border: none; }
  .temoignages { display: grid; grid-template-columns: repeat(2, 1fr); gap: var(--space-lg); }
  .temoignage { background: var(--white); border-radius: var(--radius-lg); padding: var(--space-xl); box-shadow: var(--shadow-sm); border-left: 3px solid var(--blue); }
  .temoignage p { font-family: var(--font-display); font-size: 18px; font-style: italic; line-height: 1.6; margin-bottom: var(--space-md); }
  .temoignage footer { font-size: 13px; color: var(--text-muted); }
</style>
```

- [ ] **Step 5 : Créer `src/pages/contact.astro`**

```astro
---
import Layout from '../layouts/Layout.astro';
import SvgIcon from '../components/ui/SvgIcon.astro';
---
<Layout title="Contact">
  <section class="page-hero"><div class="container"><h1>Nous contacter</h1><p>Notre équipe vous répond du lundi au vendredi, 9h–17h.</p></div></section>
  <section class="section"><div class="container contact-grid">
    <div class="contact-info">
      <h2>Nos coordonnées</h2>
      <div class="info-list">
        <div class="info-item"><SvgIcon name="pin" size={20} /><div><strong>Adresse</strong><p>14 rue de la Fraternité, 33290 Blanquefort</p></div></div>
        <div class="info-item"><SvgIcon name="clock" size={20} /><div><strong>Horaires</strong><p>Lun–Ven : 9h00–12h00 / Lun et Jeu : 14h–17h</p></div></div>
        <div class="info-item"><SvgIcon name="star" size={20} /><div><strong>Téléphone</strong><p>05 56 00 00 00</p></div></div>
        <div class="info-item"><SvgIcon name="arrow-right" size={20} /><div><strong>Email</strong><p>contact@lapasserelle-blanquefort.fr</p></div></div>
      </div>
      <!-- Map SVG schématique de Blanquefort -->
      <div class="map-wrap">
        <svg viewBox="0 0 360 220" xmlns="http://www.w3.org/2000/svg" aria-label="Plan schématique">
          <rect width="360" height="220" fill="#F0F4F8" rx="10"/>
          <rect x="20" y="30" width="60" height="40" fill="#D1D9E0" rx="3"/>
          <rect x="90" y="20" width="50" height="55" fill="#D1D9E0" rx="3"/>
          <rect x="240" y="25" width="70" height="45" fill="#D1D9E0" rx="3"/>
          <rect x="270" y="85" width="55" height="40" fill="#D1D9E0" rx="3"/>
          <rect x="240" y="140" width="80" height="50" fill="#D1D9E0" rx="3"/>
          <rect x="20" y="150" width="55" height="45" fill="#D1D9E0" rx="3"/>
          <rect x="85" y="155" width="40" height="40" fill="#D1D9E0" rx="3"/>
          <rect x="0" y="120" width="360" height="16" fill="#fff" opacity=".9"/>
          <line x1="0" y1="128" x2="360" y2="128" stroke="#C8D0D8" stroke-width="1" stroke-dasharray="8,6"/>
          <rect x="155" y="0" width="14" height="220" fill="#fff" opacity=".9"/>
          <rect x="155" y="0" width="80" height="120" fill="#D4EDDA" opacity=".4"/>
          <text x="5" y="117" font-size="7" fill="#8A9AAA" font-family="sans-serif">Rue de la Fraternité</text>
          <text x="170" y="117" font-size="7" fill="#8A9AAA" font-family="sans-serif">Av. de la République</text>
          <circle cx="162" cy="128" r="14" fill="#1A56DB" opacity=".15"/>
          <circle cx="162" cy="128" r="8" fill="#1A56DB"/>
          <circle cx="162" cy="128" r="3" fill="#fff"/>
          <rect x="170" y="108" width="80" height="22" fill="white" rx="4" filter="drop-shadow(0 1px 3px rgba(0,0,0,.2))"/>
          <text x="175" y="121" font-size="9" fill="#1A2E4A" font-weight="600" font-family="sans-serif">La Passerelle</text>
        </svg>
      </div>
    </div>
    <div class="contact-form-wrap">
      <h2>Envoyer un message</h2>
      <div class="demo-notice"><SvgIcon name="alert" size={16} /><span>Formulaire désactivé — site de démonstration.</span></div>
      <form class="contact-form contact-form--disabled" aria-disabled="true">
        <div class="form-row">
          <div class="form-group"><label>Prénom</label><input type="text" value="Jean" disabled /></div>
          <div class="form-group"><label>Nom</label><input type="text" value="Martin" disabled /></div>
        </div>
        <div class="form-group"><label>Email</label><input type="email" value="jean.martin@email.fr" disabled /></div>
        <div class="form-group"><label>Objet</label><input type="text" value="Demande d'information" disabled /></div>
        <div class="form-group"><label>Message</label><textarea rows="5" disabled>Bonjour, je souhaite obtenir des informations sur l'épicerie sociale.</textarea></div>
        <button type="submit" disabled>Envoyer</button>
      </form>
    </div>
  </div></section>
</Layout>
<style>
  .page-hero { background: var(--navy); color: #fff; padding: var(--space-2xl) 0; margin-bottom: var(--space-3xl); }
  .page-hero h1 { font-size: clamp(32px, 4vw, 52px); margin-bottom: var(--space-md); }
  .page-hero p { font-size: 16px; color: rgba(255,255,255,.7); }
  .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-2xl); }
  .contact-info h2, .contact-form-wrap h2 { font-size: 28px; margin-bottom: var(--space-lg); }
  .info-list { display: flex; flex-direction: column; gap: var(--space-md); margin-bottom: var(--space-xl); }
  .info-item { display: flex; align-items: flex-start; gap: var(--space-md); }
  .info-item svg { color: var(--blue); flex-shrink: 0; margin-top: 2px; }
  .info-item strong { display: block; font-size: 13px; font-weight: 600; margin-bottom: 2px; }
  .info-item p { font-size: 14px; color: var(--text-muted); line-height: 1.5; }
  .map-wrap { border-radius: var(--radius-lg); overflow: hidden; box-shadow: var(--shadow); }
  .map-wrap svg { width: 100%; display: block; }
  .demo-notice { display: flex; align-items: flex-start; gap: 10px; background: #FEF3C7; border: 1px solid #D97706; border-radius: var(--radius); padding: var(--space-sm) var(--space-md); margin-bottom: var(--space-lg); font-size: 13px; color: #92400E; }
  .demo-notice svg { color: var(--gold); flex-shrink: 0; }
  .contact-form { display: flex; flex-direction: column; gap: var(--space-md); }
  .contact-form--disabled { opacity: .55; pointer-events: none; user-select: none; }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-md); }
  .form-group { display: flex; flex-direction: column; gap: 6px; }
  .form-group label { font-size: 13px; font-weight: 600; }
  .form-group input, .form-group textarea { padding: 10px 14px; border: 1.5px solid var(--border); border-radius: var(--radius-sm); font-family: var(--font-body); font-size: 14px; background: var(--cream); }
  .contact-form button { align-self: flex-start; background: var(--blue); color: #fff; padding: 12px 28px; border-radius: var(--radius-full); font-weight: 600; font-size: 14px; border: none; }
</style>
```

- [ ] **Step 6 : Créer `src/pages/mentions-legales.astro` et `src/pages/politique-de-confidentialite.astro`**

`mentions-legales.astro` :
```astro
---
import Layout from '../layouts/Layout.astro';
---
<Layout title="Mentions légales">
  <section class="section"><div class="container legal-wrap">
    <h1>Mentions légales</h1>
    <h2>Éditeur du site</h2>
    <p>Association La Passerelle — 14 rue de la Fraternité, 33290 Blanquefort<br/>RNA W331234567 — Tél. 05 56 00 00 00</p>
    <h2>Hébergement</h2>
    <p>Netlify, Inc., 512 2nd Street, Ste 200, San Francisco, CA 94107, USA.</p>
    <h2>Propriété intellectuelle</h2>
    <p>Tout le contenu est la propriété de l'association La Passerelle. Reproduction interdite sans autorisation.</p>
  </div></section>
</Layout>
<style>
  .legal-wrap { max-width: 720px; }
  h1 { font-size: 42px; margin-bottom: var(--space-2xl); }
  h2 { font-size: 22px; margin: var(--space-xl) 0 var(--space-sm); }
  p { font-size: 15px; color: var(--text-muted); line-height: 1.7; }
</style>
```

`politique-de-confidentialite.astro` :
```astro
---
import Layout from '../layouts/Layout.astro';
---
<Layout title="Politique de confidentialité">
  <section class="section"><div class="container legal-wrap">
    <h1>Politique de confidentialité</h1>
    <h2>Données collectées</h2>
    <p>Ce site ne collecte aucune donnée automatiquement. Les formulaires (désactivés en démo) collecteraient nom, email et message uniquement pour répondre à votre demande.</p>
    <h2>Vos droits</h2>
    <p>Conformément au RGPD : droit d'accès, rectification, suppression. Contact : contact@lapasserelle-blanquefort.fr</p>
    <h2>Cookies</h2>
    <p>Aucun cookie de traçage. Aucun outil d'analyse dans cette version de démonstration.</p>
  </div></section>
</Layout>
<style>
  .legal-wrap { max-width: 720px; }
  h1 { font-size: 42px; margin-bottom: var(--space-2xl); }
  h2 { font-size: 22px; margin: var(--space-xl) 0 var(--space-sm); }
  p { font-size: 15px; color: var(--text-muted); line-height: 1.7; }
</style>
```

- [ ] **Step 7 : Vérifier**

```bash
npm run dev
```
- http://localhost:4321/nos-actions → 3 sections pôles avec activités
- http://localhost:4321/epicerie → étapes + catégories + CTA or + FAQ
- http://localhost:4321/agenda → timeline + filtres fonctionnels
- http://localhost:4321/nous-rejoindre → missions + formulaire désactivé + témoignages
- http://localhost:4321/contact → infos + map SVG + formulaire désactivé
- http://localhost:4321/mentions-legales → page légale
- http://localhost:4321/politique-de-confidentialite → page confidentialité

```bash
npm run build
```
Expected: OK.

- [ ] **Step 8 : Commit**

```bash
git add src/pages/
git commit -m "feat: pages publiques (Nos actions, Épicerie, Agenda, Rejoindre, Contact, Légales)"
```

---

### Task 9 : Admin — Shell + Login + Dashboard

**Files:**
- Create: `src/components/admin/AdminLayout.astro`
- Create: `src/components/admin/PoleSwitcher.astro`
- Create: `src/components/admin/Sidebar.astro`
- Create: `src/pages/admin/login.astro`
- Create: `src/pages/admin/index.astro`

- [ ] **Step 1 : Créer `src/components/admin/AdminLayout.astro`**

Shell sans Nav/Footer du site. Inclut DemoBanner, PoleSwitcher, Sidebar. Variable CSS `--pole-color` et `--pole-light` injectées selon le pôle actif.

```astro
---
import '../../styles/global.css';
import DemoBanner from '../layout/DemoBanner.astro';
import PoleSwitcher from './PoleSwitcher.astro';
import Sidebar from './Sidebar.astro';

interface Props {
  title: string;
  pole?: 'social' | 'epicerie' | 'sorties' | 'global';
  section?: string;
}
const { title, pole = 'global', section = '' } = Astro.props;

const poleVars: Record<string, { color: string; light: string }> = {
  global:   { color: '#1A56DB', light: '#EFF4FF' },
  social:   { color: '#1A56DB', light: '#EFF4FF' },
  epicerie: { color: '#D97706', light: '#FEF3C7' },
  sorties:  { color: '#2D8A4E', light: '#DCFCE7' },
};
const vars = poleVars[pole];
---
<!doctype html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>{title} — Admin La Passerelle</title>
  <style>
    :root {
      --pole-color: {vars.color};
      --pole-light: {vars.light};
    }
  </style>
</head>
<body class="admin-body">
  <DemoBanner />
  <PoleSwitcher activePole={pole} />
  <div class="admin-shell">
    <Sidebar pole={pole} activeSection={section} />
    <main class="admin-main">
      <slot />
    </main>
  </div>
</body>
</html>

<style is:global>
  .admin-body { margin: 0; background: #F5F6FA; }
  .admin-shell { display: grid; grid-template-columns: 220px 1fr; min-height: calc(100vh - 36px - 48px); }
  .admin-main { padding: 24px 32px; overflow-y: auto; }
</style>
```

Note : la syntaxe `{vars.color}` dans le `<style>` Astro ne fonctionne pas — utilise plutôt un attribut `style` inline sur `<html>` ou `<body>` :

```astro
<body class="admin-body" style={`--pole-color: ${vars.color}; --pole-light: ${vars.light};`}>
```

- [ ] **Step 2 : Créer `src/components/admin/PoleSwitcher.astro`**

```astro
---
interface Props {
  activePole: string;
}
const { activePole } = Astro.props;
const poles = [
  { id: 'global',   label: 'Vue globale',         href: '/admin' },
  { id: 'social',   label: 'Suivi social',         href: '/admin/social' },
  { id: 'epicerie', label: 'Épicerie',             href: '/admin/epicerie' },
  { id: 'sorties',  label: 'Sorties pédagogiques', href: '/admin/sorties' },
];
---
<div class="pole-switcher">
  {poles.map(p => (
    <a href={p.href} class={`pole-tab ${activePole === p.id ? 'pole-tab--active' : ''}`} data-pole={p.id}>
      {p.label}
    </a>
  ))}
</div>

<style>
  .pole-switcher {
    position: sticky;
    top: 36px;
    z-index: 200;
    background: var(--white);
    border-bottom: 1px solid var(--border);
    display: flex;
    padding: 0 32px;
    gap: 4px;
    height: 48px;
    align-items: center;
  }
  .pole-tab {
    padding: 6px 18px;
    border-radius: var(--radius-full);
    font-size: 13px;
    font-weight: 500;
    color: var(--text-muted);
    transition: all .15s;
    white-space: nowrap;
  }
  .pole-tab:hover { background: var(--cream); color: var(--text); }
  .pole-tab--active { background: var(--pole-color); color: #fff; font-weight: 600; }
  .pole-tab[data-pole="social"].pole-tab--active    { background: #1A56DB; }
  .pole-tab[data-pole="epicerie"].pole-tab--active  { background: #D97706; }
  .pole-tab[data-pole="sorties"].pole-tab--active   { background: #2D8A4E; }
  .pole-tab[data-pole="global"].pole-tab--active    { background: #0C1F3F; }
</style>
```

- [ ] **Step 3 : Créer `src/components/admin/Sidebar.astro`**

```astro
---
interface Props {
  pole: string;
  activeSection: string;
}
const { pole, activeSection } = Astro.props;

const menus: Record<string, { label: string; href: string; section: string }[]> = {
  global: [
    { label: 'Dashboard', href: '/admin', section: 'dashboard' },
  ],
  social: [
    { label: 'Tableau de bord', href: '/admin/social', section: 'dashboard' },
    { label: 'Bénéficiaires', href: '/admin/social/beneficiaires', section: 'beneficiaires' },
    { label: 'Agenda / RDV', href: '/admin/social/agenda', section: 'agenda' },
  ],
  epicerie: [
    { label: 'Tableau de bord', href: '/admin/epicerie', section: 'dashboard' },
    { label: 'Stock', href: '/admin/epicerie/stock', section: 'stock' },
    { label: 'Passages', href: '/admin/epicerie/passages', section: 'passages' },
    { label: 'Bénéficiaires', href: '/admin/epicerie/beneficiaires', section: 'beneficiaires' },
  ],
  sorties: [
    { label: 'Tableau de bord', href: '/admin/sorties', section: 'dashboard' },
    { label: 'Sorties', href: '/admin/sorties', section: 'sorties' },
  ],
};

const items = menus[pole] ?? menus.global;
const poleColors: Record<string, string> = { social: '#1A56DB', epicerie: '#D97706', sorties: '#2D8A4E', global: '#0C1F3F' };
const color = poleColors[pole] ?? '#0C1F3F';
---
<aside class="sidebar" style={`--sidebar-accent: ${color};`}>
  <div class="sidebar-brand">
    <img src="/images/logo-passerelle.jpg" alt="La Passerelle" height="32" />
    <span>Administration</span>
  </div>
  <nav class="sidebar-nav">
    {items.map(item => (
      <a href={item.href} class={`sidebar-link ${activeSection === item.section ? 'sidebar-link--active' : ''}`}>
        {item.label}
      </a>
    ))}
  </nav>
  <div class="sidebar-footer">
    <a href="/" class="sidebar-link-out">← Voir le site</a>
  </div>
</aside>

<style>
  .sidebar {
    background: var(--cream);
    border-right: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    padding: 20px 0;
    min-height: 100%;
  }
  .sidebar-brand {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 0 20px 20px;
    border-bottom: 1px solid var(--border);
    margin-bottom: 12px;
  }
  .sidebar-brand img { height: 32px; width: auto; object-fit: contain; }
  .sidebar-brand span { font-size: 12px; font-weight: 600; color: var(--text-muted); text-transform: uppercase; letter-spacing: .05em; }
  .sidebar-nav { display: flex; flex-direction: column; gap: 2px; padding: 0 12px; flex: 1; }
  .sidebar-link {
    display: block;
    padding: 9px 12px;
    border-radius: var(--radius-sm);
    font-size: 13px;
    font-weight: 500;
    color: var(--text-muted);
    transition: all .15s;
  }
  .sidebar-link:hover { background: var(--white); color: var(--text); }
  .sidebar-link--active { background: var(--white); color: var(--sidebar-accent); font-weight: 600; box-shadow: var(--shadow-sm); }
  .sidebar-footer { padding: 20px 12px 0; border-top: 1px solid var(--border); margin-top: auto; }
  .sidebar-link-out { display: block; padding: 9px 12px; font-size: 13px; color: var(--text-muted); }
</style>
```

- [ ] **Step 4 : Créer `src/pages/admin/login.astro`**

```astro
---
import '../../styles/global.css';
---
<!doctype html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Connexion — Admin La Passerelle</title>
</head>
<body class="login-body">
  <div class="login-card">
    <img src="/images/logo-passerelle.jpg" alt="La Passerelle" class="login-logo" />
    <h1>Administration</h1>
    <p class="login-sub">Espace réservé aux bénévoles et administrateurs.</p>
    <div class="demo-creds">
      <strong>Identifiants de démonstration :</strong><br/>
      Email : <code>admin@lapasserelle.fr</code><br/>
      Mot de passe : <code>demo2026</code>
    </div>
    <form class="login-form" action="/admin" method="get">
      <div class="form-group">
        <label>Email</label>
        <input type="email" value="admin@lapasserelle.fr" />
      </div>
      <div class="form-group">
        <label>Mot de passe</label>
        <input type="password" value="demo2026" />
      </div>
      <button type="submit">Se connecter</button>
    </form>
    <a href="/" class="back-link">← Retour au site</a>
  </div>
</body>
</html>

<style>
  .login-body { margin: 0; min-height: 100vh; background: #F5F6FA; display: flex; align-items: center; justify-content: center; font-family: 'Instrument Sans', system-ui, sans-serif; }
  .login-card { background: #fff; border-radius: 16px; padding: 48px 40px; box-shadow: 0 8px 32px rgba(0,0,0,.1); width: 100%; max-width: 400px; text-align: center; }
  .login-logo { height: 48px; width: auto; margin: 0 auto 24px; }
  h1 { font-family: 'Cormorant Garamond', Georgia, serif; font-size: 32px; margin-bottom: 8px; color: #1A1A2E; }
  .login-sub { font-size: 14px; color: #6B7280; margin-bottom: 24px; }
  .demo-creds { background: #EFF4FF; border: 1px solid #1A56DB33; border-radius: 8px; padding: 12px 16px; font-size: 12px; color: #1A2E4A; text-align: left; margin-bottom: 24px; line-height: 1.8; }
  .demo-creds code { background: #fff; padding: 1px 6px; border-radius: 4px; font-size: 11px; }
  .login-form { display: flex; flex-direction: column; gap: 16px; text-align: left; }
  .form-group { display: flex; flex-direction: column; gap: 6px; }
  .form-group label { font-size: 13px; font-weight: 600; color: #1A1A2E; }
  .form-group input { padding: 10px 14px; border: 1.5px solid #E5E7EB; border-radius: 8px; font-size: 14px; font-family: inherit; }
  button { background: #1A56DB; color: #fff; padding: 12px; border-radius: 9999px; font-weight: 600; font-size: 14px; border: none; cursor: pointer; margin-top: 8px; }
  .back-link { display: block; margin-top: 24px; font-size: 13px; color: #6B7280; }
</style>
```

- [ ] **Step 5 : Créer `src/pages/admin/index.astro`** (Dashboard global)

```astro
---
import AdminLayout from '../../components/admin/AdminLayout.astro';
import beneficiairesSocial from '../../data/beneficiaires-social.json';
import produitsEpicerie from '../../data/produits-epicerie.json';
import sorties from '../../data/sorties.json';
import rdv from '../../data/rdv-social.json';
import agenda from '../../data/agenda.json';

const nbActifs = beneficiairesSocial.filter(b => b.statut === 'Actif').length;
const nbAlertes = produitsEpicerie.filter(p => p.quantite < p.seuil_alerte).length;
const nbSorties = sorties.filter(s => s.statut === 'À venir').length;
const nbRdvSemaine = rdv.filter(r => r.statut === 'Confirmé').length;

// Prochains événements agenda (5 premiers)
const today = '2026-05-21';
const prochains = agenda.filter(e => e.date >= today).slice(0, 5);

const poleColors: Record<string, string> = { social: '#1A56DB', epicerie: '#D97706', sorties: '#2D8A4E' };
---
<AdminLayout title="Dashboard" pole="global" section="dashboard">
  <div class="dash-header">
    <h1>Tableau de bord</h1>
    <p class="dash-date">21 mai 2026</p>
  </div>

  <!-- KPIs -->
  <div class="kpi-grid">
    <a href="/admin/social" class="kpi-card kpi-card--blue">
      <div class="kpi-label">Suivi social</div>
      <div class="kpi-value">{nbActifs}</div>
      <div class="kpi-sub">bénéficiaires actifs</div>
    </a>
    <div class="kpi-card kpi-card--gold">
      <div class="kpi-label">Épicerie</div>
      <div class="kpi-value">{nbAlertes}</div>
      <div class="kpi-sub">alertes stock</div>
    </div>
    <div class="kpi-card kpi-card--green">
      <div class="kpi-label">Sorties</div>
      <div class="kpi-value">{nbSorties}</div>
      <div class="kpi-sub">sorties à venir</div>
    </div>
    <div class="kpi-card kpi-card--navy">
      <div class="kpi-label">RDV confirmés</div>
      <div class="kpi-value">{nbRdvSemaine}</div>
      <div class="kpi-sub">cette semaine</div>
    </div>
  </div>

  <!-- Prochains événements -->
  <div class="dash-section">
    <h2>Prochains événements</h2>
    <div class="events-list">
      {prochains.map(e => (
        <div class="event-row">
          <div class="event-dot" style={`background: ${poleColors[e.pole]};`}></div>
          <div class="event-info">
            <strong>{e.titre}</strong>
            <span>{new Date(e.date + 'T00:00:00').toLocaleDateString('fr-FR', { weekday: 'short', day: 'numeric', month: 'short' })} — {e.heure_debut}</span>
          </div>
          <span class="event-lieu">{e.lieu}</span>
        </div>
      ))}
    </div>
  </div>

  <!-- Alertes stock épicerie -->
  {nbAlertes > 0 && (
    <div class="dash-section">
      <h2>Alertes stock épicerie</h2>
      <div class="alerts-list">
        {produitsEpicerie.filter(p => p.quantite < p.seuil_alerte).map(p => (
          <div class="alert-row">
            <span class="alert-badge">Rupture proche</span>
            <strong>{p.nom}</strong>
            <span>{p.quantite} {p.unite} restants (seuil : {p.seuil_alerte})</span>
            <a href="/admin/epicerie/stock" class="alert-link">Voir le stock →</a>
          </div>
        ))}
      </div>
    </div>
  )}
</AdminLayout>

<style>
  .dash-header { display: flex; align-items: baseline; justify-content: space-between; margin-bottom: 28px; }
  .dash-header h1 { font-size: 28px; }
  .dash-date { font-size: 14px; color: var(--text-muted); }

  .kpi-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; margin-bottom: 32px; }
  .kpi-card { background: var(--white); border-radius: var(--radius-lg); padding: 24px; box-shadow: var(--shadow-sm); border-top: 4px solid transparent; text-decoration: none; color: inherit; }
  .kpi-card--blue   { border-top-color: #1A56DB; }
  .kpi-card--gold   { border-top-color: #D97706; }
  .kpi-card--green  { border-top-color: #2D8A4E; }
  .kpi-card--navy   { border-top-color: #0C1F3F; }
  .kpi-label { font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: .06em; color: var(--text-muted); margin-bottom: 8px; }
  .kpi-value { font-family: var(--font-display); font-size: 48px; font-weight: 700; line-height: 1; color: var(--text); }
  .kpi-sub { font-size: 13px; color: var(--text-muted); margin-top: 4px; }

  .dash-section { background: var(--white); border-radius: var(--radius-lg); padding: 24px; box-shadow: var(--shadow-sm); margin-bottom: 20px; }
  .dash-section h2 { font-size: 18px; margin-bottom: 16px; }

  .events-list { display: flex; flex-direction: column; gap: 12px; }
  .event-row { display: flex; align-items: center; gap: 14px; padding: 10px 0; border-bottom: 1px solid var(--border); }
  .event-row:last-child { border-bottom: none; }
  .event-dot { width: 10px; height: 10px; border-radius: 50%; flex-shrink: 0; }
  .event-info { flex: 1; display: flex; flex-direction: column; gap: 2px; }
  .event-info strong { font-size: 14px; }
  .event-info span { font-size: 12px; color: var(--text-muted); }
  .event-lieu { font-size: 12px; color: var(--text-muted); white-space: nowrap; }

  .alerts-list { display: flex; flex-direction: column; gap: 10px; }
  .alert-row { display: flex; align-items: center; gap: 14px; padding: 10px 14px; background: #FEE2E2; border-radius: var(--radius-sm); }
  .alert-badge { background: #991B1B; color: #fff; font-size: 10px; font-weight: 600; padding: 2px 8px; border-radius: var(--radius-full); white-space: nowrap; }
  .alert-row strong { font-size: 14px; flex: 1; }
  .alert-row span { font-size: 13px; color: #7F1D1D; }
  .alert-link { font-size: 12px; font-weight: 600; color: #991B1B; white-space: nowrap; }
</style>
```

- [ ] **Step 6 : Vérifier**

```bash
npm run dev
```
- http://localhost:4321/admin/login → carte login centrée, identifiants pré-remplis, bouton redirige vers /admin
- http://localhost:4321/admin → dashboard avec 4 KPIs, événements, alertes stock

```bash
npm run build
```
Expected: OK.

- [ ] **Step 7 : Commit**

```bash
git add src/components/admin/ src/pages/admin/login.astro src/pages/admin/index.astro
git commit -m "feat: admin shell (AdminLayout, PoleSwitcher, Sidebar) + login + dashboard"
```

---

### Task 10 : Admin — Pôle Suivi social

**Files:**
- Create: `src/pages/admin/social/index.astro`
- Create: `src/pages/admin/social/beneficiaires/index.astro`
- Create: `src/pages/admin/social/beneficiaires/[id].astro`
- Create: `src/pages/admin/social/agenda.astro`

- [ ] **Step 1 : Créer `src/pages/admin/social/index.astro`** (Dashboard social)

```astro
---
import AdminLayout from '../../../components/admin/AdminLayout.astro';
import beneficiaires from '../../../data/beneficiaires-social.json';
import rdv from '../../../data/rdv-social.json';

const actifs  = beneficiaires.filter(b => b.statut === 'Actif').length;
const enVeille = beneficiaires.filter(b => b.statut === 'En veille').length;
const rdvSemaine = rdv.filter(r => r.statut === 'Confirmé').slice(0, 5);
---
<AdminLayout title="Suivi social" pole="social" section="dashboard">
  <h1 class="page-title">Suivi social</h1>
  <div class="kpi-row">
    <div class="kpi-card"><div class="kpi-val">{actifs}</div><div class="kpi-lbl">Bénéficiaires actifs</div></div>
    <div class="kpi-card"><div class="kpi-val">{enVeille}</div><div class="kpi-lbl">En veille</div></div>
    <div class="kpi-card"><div class="kpi-val">{rdv.length}</div><div class="kpi-lbl">RDV ce mois</div></div>
    <div class="kpi-card"><div class="kpi-val">3</div><div class="kpi-lbl">Référents actifs</div></div>
  </div>
  <div class="dash-block">
    <h2>Prochains RDV</h2>
    <table class="data-table">
      <thead><tr><th>Bénéficiaire</th><th>Motif</th><th>Date</th><th>Heure</th><th>Référent</th><th>Statut</th></tr></thead>
      <tbody>
        {rdvSemaine.map(r => (
          <tr>
            <td><a href={`/admin/social/beneficiaires/${r.beneficiaire_id}`}>{r.prenom} {r.nom}</a></td>
            <td>{r.motif}</td>
            <td>{new Date(r.date + 'T00:00:00').toLocaleDateString('fr-FR', { day: 'numeric', month: 'short' })}</td>
            <td>{r.heure}</td>
            <td>{r.referent}</td>
            <td><span class={`badge-status badge-${r.statut === 'Confirmé' ? 'green' : r.statut === 'Annulé' ? 'red' : 'gold'}`}>{r.statut}</span></td>
          </tr>
        ))}
      </tbody>
    </table>
  </div>
</AdminLayout>
<style is:global>
  .page-title { font-size: 26px; margin-bottom: 24px; }
  .kpi-row { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; margin-bottom: 24px; }
  .kpi-card { background: var(--white); border-radius: var(--radius-lg); padding: 20px 24px; box-shadow: var(--shadow-sm); border-left: 4px solid var(--pole-color, #1A56DB); }
  .kpi-val { font-family: var(--font-display); font-size: 40px; font-weight: 700; line-height: 1; color: var(--text); }
  .kpi-lbl { font-size: 12px; color: var(--text-muted); margin-top: 4px; }
  .dash-block { background: var(--white); border-radius: var(--radius-lg); padding: 24px; box-shadow: var(--shadow-sm); margin-bottom: 20px; }
  .dash-block h2 { font-size: 18px; margin-bottom: 16px; }
  .data-table { width: 100%; border-collapse: collapse; font-size: 13px; }
  .data-table th { text-align: left; font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: .05em; color: var(--text-muted); padding: 8px 12px; border-bottom: 2px solid var(--border); }
  .data-table td { padding: 10px 12px; border-bottom: 1px solid var(--border); color: var(--text); vertical-align: middle; }
  .data-table tr:last-child td { border-bottom: none; }
  .data-table a { color: var(--blue); font-weight: 500; }
  .badge-status { display: inline-block; font-size: 11px; font-weight: 600; padding: 2px 10px; border-radius: 9999px; }
  .badge-green { background: #DCFCE7; color: #166534; }
  .badge-gold  { background: #FEF3C7; color: #92400E; }
  .badge-red   { background: #FEE2E2; color: #991B1B; }
</style>
```

- [ ] **Step 2 : Créer `src/pages/admin/social/beneficiaires/index.astro`**

```astro
---
import AdminLayout from '../../../../components/admin/AdminLayout.astro';
import beneficiaires from '../../../../data/beneficiaires-social.json';
---
<AdminLayout title="Bénéficiaires — Suivi social" pole="social" section="beneficiaires">
  <div class="page-header">
    <h1 class="page-title">Bénéficiaires</h1>
    <div class="page-actions">
      <input type="text" placeholder="Rechercher…" class="search-input" />
      <select class="filter-select">
        <option>Tous les statuts</option>
        <option>Actif</option>
        <option>En veille</option>
      </select>
    </div>
  </div>
  <div class="table-wrap">
    <table class="data-table">
      <thead>
        <tr>
          <th>Nom</th>
          <th>Situation</th>
          <th>Enfants</th>
          <th>Référent</th>
          <th>Dernier contact</th>
          <th>Statut</th>
          <th></th>
        </tr>
      </thead>
      <tbody>
        {beneficiaires.map(b => (
          <tr>
            <td><strong>{b.prenom} {b.nom}</strong></td>
            <td>{b.situation}</td>
            <td>{b.nb_enfants}</td>
            <td>{b.referent}</td>
            <td>{new Date(b.dernier_contact + 'T00:00:00').toLocaleDateString('fr-FR', { day: 'numeric', month: 'short', year: 'numeric' })}</td>
            <td><span class={`badge-status ${b.statut === 'Actif' ? 'badge-green' : 'badge-gold'}`}>{b.statut}</span></td>
            <td><a href={`/admin/social/beneficiaires/${b.id}`} class="btn-view">Voir</a></td>
          </tr>
        ))}
      </tbody>
    </table>
  </div>
</AdminLayout>
<style is:global>
  .page-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 24px; gap: 16px; }
  .page-actions { display: flex; gap: 10px; }
  .search-input { padding: 8px 14px; border: 1.5px solid var(--border); border-radius: var(--radius-full); font-size: 13px; width: 200px; font-family: inherit; background: var(--white); }
  .filter-select { padding: 8px 14px; border: 1.5px solid var(--border); border-radius: var(--radius-full); font-size: 13px; font-family: inherit; background: var(--white); }
  .table-wrap { background: var(--white); border-radius: var(--radius-lg); box-shadow: var(--shadow-sm); overflow: hidden; }
  .btn-view { background: var(--blue-l); color: var(--blue); padding: 4px 12px; border-radius: var(--radius-full); font-size: 12px; font-weight: 600; }
</style>
```

- [ ] **Step 3 : Créer `src/pages/admin/social/beneficiaires/[id].astro`**

```astro
---
import AdminLayout from '../../../../components/admin/AdminLayout.astro';
import beneficiaires from '../../../../data/beneficiaires-social.json';
import rdv from '../../../../data/rdv-social.json';

export function getStaticPaths() {
  return beneficiaires.map(b => ({ params: { id: String(b.id) }, props: { beneficiaire: b } }));
}

const { beneficiaire } = Astro.props;
const rdvBenef = rdv.filter(r => r.beneficiaire_id === beneficiaire.id);
---
<AdminLayout title={`${beneficiaire.prenom} ${beneficiaire.nom}`} pole="social" section="beneficiaires">
  <a href="/admin/social/beneficiaires" class="back-link">← Retour à la liste</a>

  <div class="fiche-header">
    <div class="fiche-avatar">
      <svg viewBox="0 0 60 60" xmlns="http://www.w3.org/2000/svg" width="60" height="60">
        <circle cx="30" cy="30" r="30" fill="#EFF4FF"/>
        <circle cx="30" cy="22" r="12" fill="#1A56DB" opacity=".3"/>
        <ellipse cx="30" cy="50" rx="20" ry="14" fill="#1A56DB" opacity=".2"/>
      </svg>
    </div>
    <div>
      <h1>{beneficiaire.prenom} {beneficiaire.nom}</h1>
      <p class="fiche-sub">{beneficiaire.adresse}</p>
      <div class="fiche-tags">
        <span class={`badge-status ${beneficiaire.statut === 'Actif' ? 'badge-green' : 'badge-gold'}`}>{beneficiaire.statut}</span>
        <span class="fiche-referent">Référent : {beneficiaire.referent}</span>
      </div>
    </div>
  </div>

  <!-- Tabs simulés -->
  <div class="tabs">
    <button class="tab tab--active">Situation</button>
    <button class="tab">Historique</button>
    <button class="tab">Notes</button>
  </div>

  <!-- Situation -->
  <div class="tab-content">
    <div class="info-grid">
      <div class="info-item"><label>Situation familiale</label><span>{beneficiaire.situation}</span></div>
      <div class="info-item"><label>Nombre d'enfants</label><span>{beneficiaire.nb_enfants}</span></div>
      <div class="info-item"><label>Dernier contact</label><span>{new Date(beneficiaire.dernier_contact + 'T00:00:00').toLocaleDateString('fr-FR', { day: 'numeric', month: 'long', year: 'numeric' })}</span></div>
      <div class="info-item"><label>Référent assigné</label><span>{beneficiaire.referent}</span></div>
    </div>
  </div>

  <!-- RDV -->
  {rdvBenef.length > 0 && (
    <div class="dash-block" style="margin-top: 20px;">
      <h2>RDV planifiés</h2>
      <table class="data-table">
        <thead><tr><th>Date</th><th>Heure</th><th>Motif</th><th>Statut</th></tr></thead>
        <tbody>
          {rdvBenef.map(r => (
            <tr>
              <td>{new Date(r.date + 'T00:00:00').toLocaleDateString('fr-FR', { day: 'numeric', month: 'short' })}</td>
              <td>{r.heure}</td>
              <td>{r.motif}</td>
              <td><span class={`badge-status ${r.statut === 'Confirmé' ? 'badge-green' : r.statut === 'Annulé' ? 'badge-red' : 'badge-gold'}`}>{r.statut}</span></td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  )}
</AdminLayout>
<style is:global>
  .back-link { display: inline-block; font-size: 13px; color: var(--text-muted); margin-bottom: 20px; }
  .fiche-header { display: flex; align-items: flex-start; gap: 20px; margin-bottom: 28px; background: var(--white); border-radius: var(--radius-lg); padding: 24px; box-shadow: var(--shadow-sm); }
  .fiche-header h1 { font-size: 26px; margin-bottom: 4px; }
  .fiche-sub { font-size: 13px; color: var(--text-muted); margin-bottom: 10px; }
  .fiche-tags { display: flex; align-items: center; gap: 10px; }
  .fiche-referent { font-size: 12px; color: var(--text-muted); }
  .tabs { display: flex; gap: 4px; background: var(--cream); border-radius: var(--radius); padding: 4px; margin-bottom: 20px; width: fit-content; }
  .tab { padding: 8px 20px; border-radius: 8px; border: none; background: transparent; font-family: inherit; font-size: 13px; font-weight: 500; color: var(--text-muted); cursor: pointer; }
  .tab--active { background: var(--white); color: var(--blue); font-weight: 600; box-shadow: var(--shadow-sm); }
  .tab-content { background: var(--white); border-radius: var(--radius-lg); padding: 24px; box-shadow: var(--shadow-sm); }
  .info-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 20px; }
  .info-item { display: flex; flex-direction: column; gap: 4px; }
  .info-item label { font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: .05em; color: var(--text-muted); }
  .info-item span { font-size: 15px; color: var(--text); font-weight: 500; }
</style>
```

- [ ] **Step 4 : Créer `src/pages/admin/social/agenda.astro`**

Vue semaine avec les RDV positionnés par heure (8h–18h). 6 colonnes : heures + 5 jours de la semaine.

```astro
---
import AdminLayout from '../../../components/admin/AdminLayout.astro';
import rdv from '../../../data/rdv-social.json';

// Semaine de référence : 26–30 mai 2026
const semaine = ['2026-05-27', '2026-05-28', '2026-05-29', '2026-06-02', '2026-06-03'];
const jours = ['Mardi 27 mai', 'Mercredi 28 mai', 'Jeudi 29 mai', 'Lundi 2 juin', 'Mardi 3 juin'];
const heures = ['08:00', '09:00', '10:00', '11:00', '12:00', '13:00', '14:00', '15:00', '16:00', '17:00'];

function getRdvByDay(date: string) {
  return rdv.filter(r => r.date === date);
}
function topPercent(heure: string): number {
  const [h, m] = heure.split(':').map(Number);
  return ((h - 8) * 60 + m) / (10 * 60) * 100;
}
---
<AdminLayout title="Agenda RDV" pole="social" section="agenda">
  <div class="page-header">
    <h1 class="page-title">Agenda — Semaine du 27 mai 2026</h1>
    <div class="page-actions">
      <button class="btn-action-sm">← Semaine précédente</button>
      <button class="btn-action-sm">Semaine suivante →</button>
    </div>
  </div>
  <div class="agenda-grid">
    <!-- En-têtes -->
    <div class="ag-corner"></div>
    {jours.map(j => <div class="ag-day-header">{j}</div>)}
    <!-- Lignes horaires -->
    {heures.map(h => (
      <>
        <div class="ag-hour">{h}</div>
        {semaine.map((date, di) => (
          <div class="ag-cell">
            {getRdvByDay(date).filter(r => r.heure.startsWith(h.slice(0,2))).map(r => (
              <div class={`ag-event ag-event--${r.statut === 'Confirmé' ? 'conf' : r.statut === 'Annulé' ? 'cancel' : 'wait'}`}>
                <strong>{r.prenom} {r.nom}</strong>
                <span>{r.heure} — {r.motif}</span>
              </div>
            ))}
          </div>
        ))}
      </>
    ))}
  </div>
</AdminLayout>
<style is:global>
  .btn-action-sm { padding: 6px 14px; border: 1.5px solid var(--border); border-radius: var(--radius-full); background: var(--white); font-size: 12px; font-weight: 500; cursor: pointer; color: var(--text-muted); }
  .agenda-grid { background: var(--white); border-radius: var(--radius-lg); box-shadow: var(--shadow-sm); overflow: hidden; display: grid; grid-template-columns: 60px repeat(5, 1fr); }
  .ag-corner, .ag-day-header { padding: 10px 8px; background: var(--cream); border-bottom: 2px solid var(--border); font-size: 12px; font-weight: 600; color: var(--text); text-align: center; }
  .ag-hour { padding: 8px 6px; font-size: 11px; color: var(--text-muted); border-right: 1px solid var(--border); border-bottom: 1px solid var(--border); background: var(--cream); text-align: right; }
  .ag-cell { border-bottom: 1px solid var(--border); border-right: 1px solid var(--border); padding: 4px; min-height: 52px; background: var(--white); }
  .ag-event { border-radius: 5px; padding: 4px 6px; margin-bottom: 3px; font-size: 11px; }
  .ag-event strong { display: block; font-size: 11px; }
  .ag-event span { color: inherit; opacity: .8; font-size: 10px; }
  .ag-event--conf   { background: #EDE8F7; border-left: 3px solid #7C5CBF; color: #3D2B6B; }
  .ag-event--wait   { background: #FEF3E2; border-left: 3px solid #D97706; color: #92400E; }
  .ag-event--cancel { background: #FEE2E2; border-left: 3px solid #DC2626; color: #991B1B; }
</style>
```

- [ ] **Step 5 : Vérifier**

```bash
npm run dev
```
- http://localhost:4321/admin/social → dashboard suivi social avec KPIs + tableau RDV
- http://localhost:4321/admin/social/beneficiaires → table des 20 bénéficiaires
- http://localhost:4321/admin/social/beneficiaires/1 → fiche Amira Benali (situation + RDV)
- http://localhost:4321/admin/social/agenda → vue semaine avec créneaux colorés

```bash
npm run build
```
Expected: OK.

- [ ] **Step 6 : Commit**

```bash
git add src/pages/admin/social/
git commit -m "feat: admin pôle Suivi social (dashboard, bénéficiaires, fiche, agenda)"
```

---

### Task 11 : Admin — Pôle Épicerie

**Files:**
- Create: `src/pages/admin/epicerie/index.astro`
- Create: `src/pages/admin/epicerie/stock.astro`
- Create: `src/pages/admin/epicerie/passages.astro`
- Create: `src/pages/admin/epicerie/beneficiaires.astro`

- [ ] **Step 1 : Créer `src/pages/admin/epicerie/index.astro`** (Dashboard épicerie)

```astro
---
import AdminLayout from '../../../components/admin/AdminLayout.astro';
import produits from '../../../data/produits-epicerie.json';
import passages from '../../../data/passages-epicerie.json';
import beneficiaires from '../../../data/beneficiaires-epicerie.json';

const alertes = produits.filter(p => p.quantite < p.seuil_alerte);
const actifs = beneficiaires.filter(b => b.statut === 'Actif').length;
const passagesMois = passages.filter(p => p.date.startsWith('2026-05')).length;
---
<AdminLayout title="Épicerie" pole="epicerie" section="dashboard">
  <h1 class="page-title">Épicerie sociale</h1>
  <div class="kpi-row">
    <div class="kpi-card"><div class="kpi-val">{actifs}</div><div class="kpi-lbl">Bénéficiaires actifs</div></div>
    <div class="kpi-card"><div class="kpi-val">{passagesMois}</div><div class="kpi-lbl">Passages ce mois</div></div>
    <div class="kpi-card"><div class="kpi-val">{produits.length}</div><div class="kpi-lbl">Références en stock</div></div>
    <div class="kpi-card" style="border-left-color: #DC2626;"><div class="kpi-val" style="color:#DC2626;">{alertes.length}</div><div class="kpi-lbl">Alertes rupture</div></div>
  </div>
  {alertes.length > 0 && (
    <div class="dash-block">
      <h2>Alertes stock</h2>
      <div class="alerts-list">
        {alertes.map(p => (
          <div class="alert-row">
            <span class="alert-badge">Rupture proche</span>
            <strong>{p.nom}</strong>
            <span>{p.quantite} {p.unite} / seuil : {p.seuil_alerte}</span>
            <a href="/admin/epicerie/stock" class="alert-link">Gérer →</a>
          </div>
        ))}
      </div>
    </div>
  )}
  <div class="dash-block">
    <h2>Derniers passages</h2>
    <table class="data-table">
      <thead><tr><th>Date</th><th>Bénéficiaire</th><th>Bénévole</th><th>Valeur estimée</th></tr></thead>
      <tbody>
        {passages.slice(-5).reverse().map(p => (
          <tr>
            <td>{new Date(p.date + 'T00:00:00').toLocaleDateString('fr-FR', { day: 'numeric', month: 'short' })}</td>
            <td>{p.prenom} {p.nom}</td>
            <td>{p.benevole}</td>
            <td>{p.valeur_estimee.toFixed(2)} €</td>
          </tr>
        ))}
      </tbody>
    </table>
  </div>
</AdminLayout>
```

- [ ] **Step 2 : Créer `src/pages/admin/epicerie/stock.astro`**

```astro
---
import AdminLayout from '../../../components/admin/AdminLayout.astro';
import produits from '../../../data/produits-epicerie.json';

const categories = [...new Set(produits.map(p => p.categorie))];
---
<AdminLayout title="Stock" pole="epicerie" section="stock">
  <div class="page-header">
    <h1 class="page-title">Gestion du stock</h1>
    <div class="page-actions">
      <select class="filter-select">
        <option>Toutes les catégories</option>
        {categories.map(c => <option>{c}</option>)}
      </select>
    </div>
  </div>
  <div class="stock-grid">
    {produits.map(p => {
      const isAlert = p.quantite < p.seuil_alerte;
      return (
        <div class={`stock-card ${isAlert ? 'stock-card--alert' : ''}`}>
          <div class="stock-card__cat">{p.categorie}</div>
          <div class="stock-card__name">{p.nom}</div>
          <div class="stock-card__qty">
            <span class="qty-val">{p.quantite}</span>
            <span class="qty-unit">{p.unite}</span>
          </div>
          <div class="stock-progress">
            <div class="stock-bar" style={`width: ${Math.min(p.quantite / (p.seuil_alerte * 2) * 100, 100)}%; background: ${isAlert ? '#DC2626' : '#2D8A4E'};`}></div>
          </div>
          {isAlert && <span class="alert-tag">Rupture proche — seuil : {p.seuil_alerte} {p.unite}</span>}
        </div>
      );
    })}
  </div>
</AdminLayout>
<style is:global>
  .stock-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; }
  .stock-card { background: var(--white); border-radius: var(--radius-lg); padding: 16px; box-shadow: var(--shadow-sm); }
  .stock-card--alert { border: 1.5px solid #DC2626; background: #FEF9F9; }
  .stock-card__cat { font-size: 10px; font-weight: 600; text-transform: uppercase; color: var(--gold); letter-spacing: .06em; margin-bottom: 6px; }
  .stock-card__name { font-size: 14px; font-weight: 600; color: var(--text); margin-bottom: 10px; }
  .stock-card__qty { display: flex; align-items: baseline; gap: 4px; margin-bottom: 8px; }
  .qty-val { font-family: var(--font-display); font-size: 32px; font-weight: 700; color: var(--text); line-height: 1; }
  .qty-unit { font-size: 12px; color: var(--text-muted); }
  .stock-progress { height: 4px; background: var(--border); border-radius: 9999px; overflow: hidden; margin-bottom: 8px; }
  .stock-bar { height: 100%; border-radius: 9999px; transition: width .3s; }
  .alert-tag { font-size: 10px; color: #DC2626; font-weight: 600; }
</style>
```

- [ ] **Step 3 : Créer `src/pages/admin/epicerie/passages.astro`**

```astro
---
import AdminLayout from '../../../components/admin/AdminLayout.astro';
import passages from '../../../data/passages-epicerie.json';
---
<AdminLayout title="Passages" pole="epicerie" section="passages">
  <div class="page-header">
    <h1 class="page-title">Passages épicerie</h1>
    <div class="page-actions">
      <select class="filter-select">
        <option>Mai 2026</option>
        <option>Avril 2026</option>
        <option>Mars 2026</option>
      </select>
    </div>
  </div>
  <div class="table-wrap">
    <table class="data-table">
      <thead><tr><th>Date</th><th>Bénéficiaire</th><th>Produits emportés</th><th>Valeur est.</th><th>Bénévole</th></tr></thead>
      <tbody>
        {passages.map(p => (
          <tr>
            <td>{new Date(p.date + 'T00:00:00').toLocaleDateString('fr-FR', { day: 'numeric', month: 'short', year: 'numeric' })}</td>
            <td><strong>{p.prenom} {p.nom}</strong></td>
            <td class="produits-cell">{p.produits.map(pr => `${pr.nom} (${pr.quantite} ${pr.unite})`).join(', ')}</td>
            <td>{p.valeur_estimee.toFixed(2)} €</td>
            <td>{p.benevole}</td>
          </tr>
        ))}
      </tbody>
    </table>
  </div>
</AdminLayout>
<style is:global>
  .produits-cell { font-size: 12px; color: var(--text-muted); max-width: 280px; }
</style>
```

- [ ] **Step 4 : Créer `src/pages/admin/epicerie/beneficiaires.astro`**

```astro
---
import AdminLayout from '../../../components/admin/AdminLayout.astro';
import beneficiaires from '../../../data/beneficiaires-epicerie.json';
---
<AdminLayout title="Bénéficiaires épicerie" pole="epicerie" section="beneficiaires">
  <div class="page-header">
    <h1 class="page-title">Bénéficiaires épicerie</h1>
    <div class="page-actions">
      <select class="filter-select"><option>Tous les statuts</option><option>Actif</option><option>En attente</option><option>Suspendu</option></select>
    </div>
  </div>
  <div class="table-wrap">
    <table class="data-table">
      <thead><tr><th>Nom</th><th>Quota/mois</th><th>Passages ce mois</th><th>Prochain RDV</th><th>Statut</th></tr></thead>
      <tbody>
        {beneficiaires.map(b => (
          <tr>
            <td><strong>{b.prenom} {b.nom}</strong></td>
            <td>{b.quota_mensuel} passage{b.quota_mensuel > 1 ? 's' : ''}</td>
            <td>
              <div class="quota-bar-wrap">
                <div class="quota-bar" style={`width: ${(b.passages_ce_mois / b.quota_mensuel) * 100}%;`}></div>
              </div>
              <span style="font-size:12px;color:var(--text-muted);">{b.passages_ce_mois}/{b.quota_mensuel}</span>
            </td>
            <td>{b.prochain_rdv ? new Date(b.prochain_rdv + 'T00:00:00').toLocaleDateString('fr-FR', { day: 'numeric', month: 'short' }) : '—'}</td>
            <td><span class={`badge-status ${b.statut === 'Actif' ? 'badge-green' : b.statut === 'Suspendu' ? 'badge-red' : 'badge-gold'}`}>{b.statut}</span></td>
          </tr>
        ))}
      </tbody>
    </table>
  </div>
</AdminLayout>
<style is:global>
  .quota-bar-wrap { height: 4px; background: var(--border); border-radius: 9999px; width: 80px; margin-bottom: 3px; overflow: hidden; }
  .quota-bar { height: 100%; background: var(--gold); border-radius: 9999px; }
</style>
```

- [ ] **Step 5 : Vérifier**

```bash
npm run dev
```
- http://localhost:4321/admin/epicerie → dashboard avec KPIs + alertes stock + derniers passages
- http://localhost:4321/admin/epicerie/stock → grille 25 produits avec barres de progression + badges alertes
- http://localhost:4321/admin/epicerie/passages → table des 30 passages
- http://localhost:4321/admin/epicerie/beneficiaires → table avec barres quota

```bash
npm run build
```
Expected: OK.

- [ ] **Step 6 : Commit**

```bash
git add src/pages/admin/epicerie/
git commit -m "feat: admin pôle Épicerie (dashboard, stock, passages, bénéficiaires)"
```

---

### Task 12 : Admin — Pôle Sorties pédagogiques

**Files:**
- Create: `src/pages/admin/sorties/index.astro`
- Create: `src/pages/admin/sorties/[id]/inscriptions.astro`
- Create: `src/pages/admin/sorties/[id]/bilan.astro`

- [ ] **Step 1 : Créer `src/pages/admin/sorties/index.astro`**

```astro
---
import AdminLayout from '../../../components/admin/AdminLayout.astro';
import sorties from '../../../data/sorties.json';

const stats = {
  avenir: sorties.filter(s => s.statut === 'À venir').length,
  complet: sorties.filter(s => s.statut === 'Complet').length,
  termine: sorties.filter(s => s.statut === 'Terminé').length,
};
const statusColors: Record<string, string> = { 'À venir': 'badge-green', 'Complet': 'badge-gold', 'Terminé': 'badge-gray', 'Annulé': 'badge-red' };
---
<AdminLayout title="Sorties pédagogiques" pole="sorties" section="sorties">
  <h1 class="page-title">Sorties pédagogiques</h1>
  <div class="kpi-row">
    <div class="kpi-card"><div class="kpi-val">{stats.avenir}</div><div class="kpi-lbl">À venir</div></div>
    <div class="kpi-card"><div class="kpi-val">{stats.complet}</div><div class="kpi-lbl">Complet</div></div>
    <div class="kpi-card"><div class="kpi-val">{stats.termine}</div><div class="kpi-lbl">Terminées</div></div>
    <div class="kpi-card"><div class="kpi-val">{sorties.length}</div><div class="kpi-lbl">Total 2026</div></div>
  </div>
  <div class="sorties-grid">
    {sorties.map(s => (
      <div class="sortie-card">
        <div class="sortie-card__visual">
          <svg viewBox="0 0 200 100" xmlns="http://www.w3.org/2000/svg">
            <rect width="200" height="100" fill="#DCFCE7" rx="8"/>
            <circle cx="160" cy="30" r="20" fill="#2D8A4E" opacity=".2"/>
            <circle cx="40" cy="70" r="15" fill="#2D8A4E" opacity=".15"/>
            <text x="100" y="55" text-anchor="middle" font-size="13" fill="#166534" font-family="Cormorant Garamond, serif" font-weight="700">{s.destination}</text>
          </svg>
        </div>
        <div class="sortie-card__body">
          <div class="sortie-card__header">
            <h3>{s.titre}</h3>
            <span class={`badge-status ${statusColors[s.statut] ?? 'badge-gray'}`}>{s.statut}</span>
          </div>
          <p class="sortie-date">{new Date(s.date + 'T00:00:00').toLocaleDateString('fr-FR', { day: 'numeric', month: 'long', year: 'numeric' })}</p>
          <div class="sortie-places">
            <div class="places-bar-wrap">
              <div class="places-bar" style={`width: ${(s.inscrits / s.places_total) * 100}%;`}></div>
            </div>
            <span>{s.inscrits} / {s.places_total} inscrits</span>
          </div>
          <div class="sortie-tarifs">
            <span>Tarif normal : {s.tarif_normal} €</span>
            <span>Tarif solidaire : {s.tarif_solidaire} €</span>
          </div>
          <div class="sortie-actions">
            <a href={`/admin/sorties/${s.id}/inscriptions`} class="btn-view">Inscriptions</a>
            {s.statut === 'Terminé' && <a href={`/admin/sorties/${s.id}/bilan`} class="btn-bilan">Bilan</a>}
          </div>
        </div>
      </div>
    ))}
  </div>
</AdminLayout>
<style is:global>
  .sorties-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 20px; }
  .sortie-card { background: var(--white); border-radius: var(--radius-lg); box-shadow: var(--shadow-sm); overflow: hidden; }
  .sortie-card__visual svg { width: 100%; display: block; height: 100px; }
  .sortie-card__body { padding: 16px 20px; }
  .sortie-card__header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 6px; }
  .sortie-card__header h3 { font-size: 17px; font-weight: 700; }
  .sortie-date { font-size: 12px; color: var(--text-muted); margin-bottom: 10px; }
  .sortie-places { margin-bottom: 8px; }
  .places-bar-wrap { height: 4px; background: var(--border); border-radius: 9999px; margin-bottom: 4px; overflow: hidden; }
  .places-bar { height: 100%; background: var(--green); border-radius: 9999px; }
  .sortie-places span { font-size: 12px; color: var(--text-muted); }
  .sortie-tarifs { display: flex; gap: 16px; font-size: 12px; color: var(--text-muted); margin-bottom: 12px; }
  .sortie-actions { display: flex; gap: 8px; }
  .btn-view { background: var(--green-l); color: #166534; padding: 5px 12px; border-radius: var(--radius-full); font-size: 12px; font-weight: 600; }
  .btn-bilan { background: var(--blue-l); color: var(--blue); padding: 5px 12px; border-radius: var(--radius-full); font-size: 12px; font-weight: 600; }
  .badge-gray { background: #F3F4F6; color: var(--text-muted); }
</style>
```

- [ ] **Step 2 : Créer `src/pages/admin/sorties/[id]/inscriptions.astro`**

```astro
---
import AdminLayout from '../../../../components/admin/AdminLayout.astro';
import sorties from '../../../../data/sorties.json';
import inscriptions from '../../../../data/inscriptions.json';

export function getStaticPaths() {
  return sorties.map(s => ({ params: { id: String(s.id) }, props: { sortie: s } }));
}

const { sortie } = Astro.props;
const insc = inscriptions.filter(i => i.sortie_id === sortie.id);
const totalPaye = insc.filter(i => i.statut_paiement === 'Payé').length;
const totalAttente = insc.filter(i => i.statut_paiement === 'En attente').length;
---
<AdminLayout title={`Inscriptions — ${sortie.titre}`} pole="sorties" section="sorties">
  <a href="/admin/sorties" class="back-link">← Retour aux sorties</a>
  <div class="page-header">
    <h1 class="page-title">{sortie.titre}</h1>
    <span class="sortie-date-badge">{new Date(sortie.date + 'T00:00:00').toLocaleDateString('fr-FR', { day: 'numeric', month: 'long', year: 'numeric' })}</span>
  </div>
  <div class="kpi-row" style="margin-bottom:20px;">
    <div class="kpi-card"><div class="kpi-val">{insc.length}</div><div class="kpi-lbl">Inscrits</div></div>
    <div class="kpi-card"><div class="kpi-val">{sortie.places_total - insc.length}</div><div class="kpi-lbl">Places restantes</div></div>
    <div class="kpi-card"><div class="kpi-val">{totalPaye}</div><div class="kpi-lbl">Paiements reçus</div></div>
    <div class="kpi-card"><div class="kpi-val">{totalAttente}</div><div class="kpi-lbl">En attente de paiement</div></div>
  </div>
  {insc.length > 0 ? (
    <div class="table-wrap">
      <table class="data-table">
        <thead><tr><th>Participant</th><th>Type</th><th>Tarif</th><th>Transport</th><th>Paiement</th></tr></thead>
        <tbody>
          {insc.map(i => (
            <tr>
              <td><strong>{i.prenom} {i.nom}</strong></td>
              <td>{i.type}</td>
              <td><span class={`badge-status ${i.tarif === 'solidaire' ? 'badge-gold' : 'badge-gray'}`}>{i.tarif}</span></td>
              <td>{i.transport}</td>
              <td><span class={`badge-status ${i.statut_paiement === 'Payé' ? 'badge-green' : 'badge-gold'}`}>{i.statut_paiement}</span></td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  ) : (
    <div class="empty-state">Aucune inscription pour cette sortie.</div>
  )}
</AdminLayout>
<style is:global>
  .sortie-date-badge { font-size: 13px; color: var(--text-muted); background: var(--green-l); padding: 4px 12px; border-radius: var(--radius-full); }
  .empty-state { background: var(--white); border-radius: var(--radius-lg); padding: 40px; text-align: center; color: var(--text-muted); font-size: 15px; box-shadow: var(--shadow-sm); }
</style>
```

- [ ] **Step 3 : Créer `src/pages/admin/sorties/[id]/bilan.astro`**

```astro
---
import AdminLayout from '../../../../components/admin/AdminLayout.astro';
import sorties from '../../../../data/sorties.json';
import inscriptions from '../../../../data/inscriptions.json';

export function getStaticPaths() {
  return sorties.filter(s => s.statut === 'Terminé').map(s => ({ params: { id: String(s.id) }, props: { sortie: s } }));
}

const { sortie } = Astro.props;
const insc = inscriptions.filter(i => i.sortie_id === sortie.id);
const totalRecolte = insc.filter(i => i.statut_paiement === 'Payé').reduce((acc, i) => {
  return acc + (i.tarif === 'solidaire' ? sortie.tarif_solidaire : sortie.tarif_normal);
}, 0);
---
<AdminLayout title={`Bilan — ${sortie.titre}`} pole="sorties" section="sorties">
  <a href="/admin/sorties" class="back-link">← Retour aux sorties</a>
  <h1 class="page-title">Bilan — {sortie.titre}</h1>
  <div class="kpi-row">
    <div class="kpi-card"><div class="kpi-val">{insc.length}</div><div class="kpi-lbl">Participants</div></div>
    <div class="kpi-card"><div class="kpi-val">{totalRecolte} €</div><div class="kpi-lbl">Total collecté</div></div>
    <div class="kpi-card"><div class="kpi-val">{insc.filter(i => i.tarif === 'solidaire').length}</div><div class="kpi-lbl">Tarif solidaire</div></div>
    <div class="kpi-card"><div class="kpi-val">{insc.filter(i => i.transport === 'Oui').length}</div><div class="kpi-lbl">Transport utilisé</div></div>
  </div>
  <div class="dash-block">
    <h2>Compte rendu</h2>
    <p class="bilan-text">La sortie s'est déroulée dans d'excellentes conditions. Les participants ont particulièrement apprécié la visite guidée et le temps libre. L'organisation du transport a été fluide. Plusieurs familles ont exprimé le souhait de renouveler l'expérience l'an prochain.</p>
  </div>
  <div class="dash-block">
    <h2>Photos souvenirs</h2>
    <div class="photos-grid">
      {[1,2,3,4,5,6].map(n => (
        <div class="photo-placeholder">
          <svg viewBox="0 0 200 140" xmlns="http://www.w3.org/2000/svg">
            <rect width="200" height="140" fill="#DCFCE7" rx="8"/>
            <rect x="70" y="40" width="60" height="60" rx="4" fill="#2D8A4E" opacity=".3"/>
            <circle cx="100" cy="65" r="18" fill="#2D8A4E" opacity=".4"/>
            <text x="100" y="115" text-anchor="middle" font-size="10" fill="#166534" font-family="sans-serif">Photo {n}</text>
          </svg>
        </div>
      ))}
    </div>
  </div>
</AdminLayout>
<style is:global>
  .bilan-text { font-size: 15px; color: var(--text-muted); line-height: 1.75; }
  .photos-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-top: 16px; }
  .photo-placeholder svg { width: 100%; display: block; border-radius: 8px; }
</style>
```

- [ ] **Step 4 : Vérifier**

```bash
npm run dev
```
- http://localhost:4321/admin/sorties → grille 8 sorties avec cartes visuelles
- http://localhost:4321/admin/sorties/1/inscriptions → liste inscriptions Arcachon (30 inscrits)
- http://localhost:4321/admin/sorties/4/bilan → bilan Cité du Vin avec photos placeholder

```bash
npm run build
```
Expected: OK.

- [ ] **Step 5 : Commit**

```bash
git add src/pages/admin/sorties/
git commit -m "feat: admin pôle Sorties (liste, inscriptions, bilan)"
```

---

### Task 13 : Build final + Netlify + portfolio Velliane

**Files:**
- Modify: `/var/www/velliane/src/data/portfolio.json` (mise à jour entry La Passerelle)
- Create: screenshot `la-passerelle.webp` dans `/var/www/velliane/public/images/portfolio/`

- [ ] **Step 1 : Build final de vérification**

```bash
cd /var/www/la-passerelle
npm run build
```
Expected: `dist/` généré sans erreur. Vérifier que toutes les pages statiques sont présentes :
```bash
find dist -name "*.html" | sort
```
Expected : index.html, nos-actions/index.html, epicerie/index.html, agenda/index.html, nous-rejoindre/index.html, contact/index.html, mentions-legales/index.html, politique-de-confidentialite/index.html, admin/index.html, admin/login/index.html, admin/social/index.html, admin/social/beneficiaires/index.html, admin/social/beneficiaires/1/index.html ... 20/index.html, admin/social/agenda/index.html, admin/epicerie/index.html, admin/epicerie/stock/index.html, admin/epicerie/passages/index.html, admin/epicerie/beneficiaires/index.html, admin/sorties/index.html, admin/sorties/1/inscriptions/index.html ... bilan/index.html

- [ ] **Step 2 : Pousser sur Netlify**

Créer le repo Git et déployer sur Netlify (étapes manuelles côté utilisateur) :
1. Créer un repo sur GitHub : `la-passerelle`
2. Pousser : `git remote add origin <url> && git push -u origin main`
3. Connecter à Netlify : nouveau site depuis GitHub, build command `npm run build`, publish dir `dist`

- [ ] **Step 3 : Mettre à jour le portfolio Velliane**

Une fois l'URL Netlify obtenue, modifier `/var/www/velliane/src/data/portfolio.json` — entrée `la-passerelle` :
```json
{
  "slug": "la-passerelle",
  "titre": "La Passerelle",
  "secteur": "pme",
  "description": "POC pré-livraison pour une association de vie sociale à Blanquefort. Site vitrine 6 pages (Suivi social, Épicerie, Sorties) + back-office 3 pôles avec switcher, gestion de stock, suivi bénéficiaires et agenda.",
  "tags": ["Association", "POC", "3 pôles", "Admin", "Astro 5"],
  "image": "/images/portfolio/la-passerelle.webp",
  "lien": "<URL_NETLIFY>",
  "type_lien": "demo",
  "featured": true
}
```

- [ ] **Step 4 : Capturer le screenshot**

```bash
npm run dev -- --port 4322 &
sleep 5
wkhtmltoimage --width 1280 --height 800 http://localhost:4322 /tmp/la-passerelle.png
convert /tmp/la-passerelle.png -resize 1280x800 /tmp/la-passerelle.webp 2>/dev/null || \
  cwebp /tmp/la-passerelle.png -o /tmp/la-passerelle.webp -q 85
cp /tmp/la-passerelle.webp /var/www/velliane/public/images/portfolio/la-passerelle.webp
```

- [ ] **Step 5 : Commit Velliane**

```bash
cd /var/www/velliane
git add src/data/portfolio.json public/images/portfolio/la-passerelle.webp
git commit -m "feat: portfolio La Passerelle — POC association 3 pôles"
```

- [ ] **Step 6 : Commit final La Passerelle**

```bash
cd /var/www/la-passerelle
git add .
git commit -m "chore: plan d'implémentation complet"
```
