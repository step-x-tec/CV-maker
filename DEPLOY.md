# eProfilio — Guide de déploiement

Suivez les étapes dans l'ordre. Comptez 30 à 45 minutes la première fois.

## 0. Prérequis

- Un projet Supabase (celui déjà utilisé pendant le développement, ou un nouveau).
- Un compte CinetPay actif (dashboard.cinetpay.com) si vous activez les paiements.
- Le CLI Supabase installé : `npm install -g supabase`
- Un hébergeur pour les fichiers statiques : Netlify ou Vercel (configs déjà incluses), ou n'importe quel hébergeur qui sert du HTML.

## 1. Clés à régénérer AVANT tout déploiement public

Le prompt de développement d'origine contenait une clé GROQ et une clé `service_role` Supabase en clair. Si ces clés n'ont pas déjà été régénérées :

1. Supabase → Settings → API → **Reset service_role secret**
2. groq.com → régénérer/révoquer la clé existante
3. Ne remettez plus jamais ces clés dans un fichier HTML/JS — c'est justement ce que les Edge Functions de ce dossier évitent.

## 2. Base de données (`supabase/migrations/`)

Dans Supabase → SQL Editor, exécutez **dans l'ordre** :

1. `20260101000000_base_schema.sql` — tables, RLS de base, triggers, fonctions (votre schéma d'origine, inchangé)
2. `20260928000100_security_hardening.sql` — corrige 5 failles trouvées dans le schéma d'origine (voir le détail en tête du fichier : élévation de privilège possible, récursion RLS, fonctions qui faisaient confiance à l'ID envoyé par le client, tables sans RLS, messages de support usurpables)

3. `20261015000000_testimonials.sql` — avis publics des visiteurs, validés par un admin avant publication
4. `20261015000100_feature_interest.sql` — liste « Me prévenir » des prochaines fonctionnalités
5. `20261009000000_public_cv_view_counter.sql` — compteur de vues des liens publics de CV
6. `20261015000200_documents.sql` — lettres de motivation et demandes d'emploi / de stage, synchronisées par compte (chaque utilisateur ne voit que les siens)
7. `20261015000200_guest_tracking.sql` — suivi des visiteurs sans compte (avec leur accord) visible dans l'admin
8. `20261017000000_admin_suite.sql` — **espace admin complet** : rôles (lecture seule / modérateur / admin / super-admin), statistiques, gestion des utilisateurs, CV, paiements, support, notes internes, journal d'audit, mode maintenance et bandeau d'annonce. Toutes les fonctions vérifient le rôle en base ; relançable sans risque.

Si vous aviez déjà exécuté l'ancien `SQL_STEP2_CREATE.sql` sur ce projet, exécutez seulement le fichier n°2 : il est conçu pour s'appliquer par-dessus (toutes les commandes utilisent `CREATE OR REPLACE` / `DROP POLICY IF EXISTS`).

## 3. Authentification (Supabase Dashboard → Authentication)

- **Providers → Email** : activé (déjà par défaut)
- **Providers → Google** : activez-le, renseignez le Client ID / Secret Google, et ajoutez l'URL de redirection affichée par Supabase dans votre config Google Cloud Console
- **Providers → Phone** : activez-le et configurez un fournisseur SMS (Twilio, Vonage…) si vous voulez garder la connexion par OTP. Sans ça, l'onglet "Téléphone" du formulaire échouera proprement (l'email/mot de passe et Google continueront de fonctionner).
- **URL Configuration** : renseignez votre **Site URL** finale (ex. `https://eprofilio.exemple.com`) et ajoutez-la aux **Redirect URLs**

## 4. Edge Functions (`supabase/functions/`)

```bash
supabase login
supabase link --project-ref VOTRE_REF_PROJET

# Secrets (jamais dans le code)
supabase secrets set SITE_URL=https://votre-domaine.com
supabase secrets set CINETPAY_APIKEY=xxx CINETPAY_SITE_ID=xxx CINETPAY_CHANNELS=MOBILE_MONEY
# Optionnel — seulement si vous activez l'IA hébergée en plus du moteur local :
supabase secrets set GROQ_API_KEY=xxx

supabase functions deploy create-payment
supabase functions deploy cinetpay-webhook   # verify_jwt=false est déjà dans supabase/config.toml
supabase functions deploy ai-chat            # optionnel
```

## 5. CinetPay

Dashboard CinetPay → Intégration :
- Copiez **API Key** et **Site ID** → ce sont les secrets `CINETPAY_APIKEY` / `CINETPAY_SITE_ID` ci-dessus
- Renseignez l'URL de notification si demandée : `https://VOTRE-PROJET.supabase.co/functions/v1/cinetpay-webhook`
- Activez les canaux de paiement voulus (Mobile Money par défaut ; ajoutez la carte bancaire via `CINETPAY_CHANNELS=ALL` si votre compte y est éligible)

## 6. Premier compte administrateur

1. Inscrivez-vous normalement sur le site avec l'email qui doit être admin.
2. Dans Supabase → SQL Editor, ouvrez `supabase/seed/create_first_admin.sql`, remplacez l'email, exécutez.
3. Connectez-vous sur `/admin.html` avec ce compte.

## 7. Déploiement du site — avec Git (recommandé)

Le dossier `public/` contient 3 pages autonomes (aucune étape de build requise) :
- `index.html` — landing page
- `app.html` — l'éditeur de CV
- `admin.html` — le tableau de bord admin

Ce dossier est déjà un dépôt Git initialisé avec un premier commit. Il ne vous reste qu'à le pousser sur GitHub, puis brancher votre hébergeur dessus — chaque `git push` republiera automatiquement le site.

### 7.1 Créer le dépôt GitHub et pousser

```bash
cd eprofilio-deploy
# Créez d'abord un dépôt VIDE sur github.com (sans README ni licence), puis :
git remote add origin https://github.com/VOTRE-COMPTE/eprofilio.git
git branch -M main
git push -u origin main
```


### 7.2 Brancher l'hébergeur sur le dépôt (déploiement continu)

**Netlify** : app.netlify.com → *Add new site → Import an existing project* → autorisez GitHub → sélectionnez le dépôt. Build command : *(laisser vide)*. Publish directory : `public`. Le fichier `netlify.toml` du dépôt configure déjà les routes `/app/` → `app.html` et `/admin/` → `admin.html`.

**Vercel** : vercel.com → *Add New → Project* → importez le dépôt GitHub. Root Directory : `.` (racine). Le fichier `vercel.json` est détecté automatiquement.

Dans les deux cas, chaque `git push` sur `main` republie le site en quelques secondes — plus besoin de glisser-déposer de fichiers.

### 7.3 (Optionnel) Déployer les Edge Functions automatiquement via GitHub Actions

Un workflow est déjà inclus dans `.github/workflows/deploy-functions.yml` : il redéploie les 3 Edge Functions à chaque push qui touche `supabase/functions/`. Pour l'activer, ajoutez ces deux secrets dans GitHub → *Settings → Secrets and variables → Actions* :
- `SUPABASE_ACCESS_TOKEN` (Supabase → icône de compte → Access Tokens → *Generate new token*)
- `SUPABASE_PROJECT_REF` (Supabase → Settings → General → *Reference ID*)

Sans ces secrets configurés, le workflow échoue simplement sans rien casser — vous pouvez continuer à déployer les fonctions à la main (§4) si vous préférez.

### 7.4 Alternative sans Git

Si vous préférez ne pas utiliser Git : glissez le dossier `public/` sur app.netlify.com/drop, ou `netlify deploy --prod` / `vercel --prod` en local depuis ce dossier. Ça fonctionne aussi très bien, simplement sans redéploiement automatique à chaque changement.

### 7.5 Configuration Supabase différente

**Configuration obligatoire :** ouvrez `public/config.js` et renseignez `SUPABASE_URL` et `SUPABASE_ANON_KEY` (Supabase → Project Settings → API ; clé *anon public* uniquement, jamais la `service_role`). Aucune valeur n'est codée en dur dans les pages. Renseignez aussi `CONTACT_EMAIL` (adresse publique affichée dans le pied de page et la page `confidentialite.html` ; laissez vide pour la masquer). Les erreurs techniques ne sont jamais montrées aux visiteurs : elles restent dans la console du navigateur. Les secrets serveur (CinetPay, service_role) se déclarent dans Supabase (`supabase secrets set`) et dans `.env` en local, jamais dans `public/`.

## 8. Checklist avant l'ouverture au public

- [ ] Étape 1 (clés) faite
- [ ] Les cinq migrations exécutées sans erreur, dans l'ordre
- [ ] `SELECT tablename FROM pg_tables WHERE schemaname='public' AND NOT rowsecurity;` ne renvoie **aucune** ligne
- [ ] Inscription + connexion email/mot de passe fonctionnent
- [ ] Connexion Google fonctionne (si activée)
- [ ] Créer un CV → se déconnecter → se reconnecter → le CV est bien retrouvé
- [ ] Un paiement CinetPay de test active bien le plan (vérifiez la ligne dans `payments` et `profiles.plan`)
- [ ] Un ticket de support créé côté app apparaît côté `/admin.html`
- [ ] Le compte admin peut se connecter sur `/admin.html` ; un compte normal ne le peut pas
- [ ] `robots.txt` / meta noindex sur `/admin.html` (déjà inclus) pour ne pas l'indexer sur Google

## 9. Ce qui reste volontairement hors-périmètre

- **Assistant IA hébergé (GROQ)** : désactivé par défaut, l'app utilise son moteur local. La fonction `ai-chat` est prête si vous changez d'avis (voir DEPLOY.md §4).
- **Vérification manuelle des paiements par carte** : selon votre compte CinetPay, la validation de certains moyens de paiement peut prendre plus de temps ; le webhook gère ça automatiquement (statut `pending` → `success`/`failed`).
- **Sauvegardes de la base** : activez les sauvegardes automatiques dans Supabase → Settings → Database (Point-in-time recovery recommandé au-delà de la phase de test).

## Suivi du parcours (nouveau)

Exécutez aussi `supabase/migrations/20261020000000_funnel_events.sql`. Elle enregistre, sans aucune donnée personnelle, les étapes : visite, clic sur « Créer mon CV », ouverture de l'éditeur, inscription, import, comparaison à une offre, export PDF.

Pour voir les chiffres (connecté en admin) dans l'éditeur SQL de Supabase :
`select * from admin_funnel(30);` (30 derniers jours, par campagne et source).

Pour mesurer une pub, ajoutez à votre lien : `?utm_source=tiktok&utm_medium=video&utm_campaign=pub_pro`.

## Personnalisation de la mise en page (nouveau)

Dans l'aperçu du CV, le bouton « ✋ Personnaliser » permet de sélectionner n'importe quel élément et de le déplacer, le redimensionner, le réordonner (même d'une colonne à l'autre), régler les lettres (taille, espacement, interligne, police, couleur, gras, italique, alignement) ou le masquer. Les réglages sont enregistrés par modèle dans le CV (champ `lay`) et rejoués à l'identique à l'écran, en PDF et sur le lien public. Aucun changement de base de données n'est nécessaire.

---

## Publicité et utilisateurs en direct (nouveau)

Exécutez `supabase/migrations/20261027000000_ads_and_presence.sql` (après les précédentes ; relançable sans risque). Elle crée :

- **La présence** : l'application enregistre l'activité des connectés toutes les 2 minutes. Avant cette migration, les compteurs « actifs 24 h / 7 j » restaient à zéro. Admin → *Utilisateurs en direct* (en ligne maintenant, actifs, nouveaux, heures, pays).
- **Les campagnes** : Admin → *Publicité → Campagnes*. Image ou mini-vidéo, titre, texte, bouton, lien (clic = redirection vers la source, l'annonce reste jusqu'à la croix), croix active après N secondes (0 à 30), fermeture automatique, 5 formats (pop-up, plein écran, volet bas, bannière, coin), couleurs / arrondi / animation, ciblage (formules, pays, appareil, ancienneté, a déjà téléchargé), emplacements (ouverture, Mes CV, après téléchargement), fréquence, plafonds (vues totales, par utilisateur, par jour, clics), planning, priorité, UTM, statistiques et export CSV.
- **Le stockage** `ad-media` (bucket public, 25 Mo, images et MP4/WebM). Si le script ne peut pas le créer, créez-le à la main dans Supabase → Storage.

Par défaut, les comptes administrateurs ne voient pas les annonces : cochez « Afficher aussi aux comptes administrateurs » pour tester sur votre compte.

---

## Correctif « Vous n'avez pas l'autorisation… » sur l'accueil

Exécutez `supabase/migrations/20261028000000_fix_anon_is_admin.sql` : elle rend aux visiteurs non connectés le droit d'exécuter `is_admin()` / `admin_rank()`, que les règles d'accès évaluent. Sans elle, « Me prévenir » et l'envoi/lecture des avis échouent pour les visiteurs.

---

## E-mails d'authentification

Modèles français prêts à coller dans `supabase/templates/` (guide : `supabase/templates/LISEZ-MOI.md`, aperçu : `preview.html`). Pensez aussi au SMTP personnalisé : l'envoi intégré de Supabase est très limité.

## Version anglaise du CV (traduction)

- Bouton « Traduire en anglais » de l'assistant IA, ou 🎚️ Mise en page → Langue du CV → English.
- Le CV français n'est jamais modifié : la version anglaise est une vue (champ `vl` = `en`) et une mémoire de traduction (`en`) enregistrées avec le CV (local et cloud).
- Titres de sections et valeurs courantes (niveaux, nationalité, état civil, mois, « Présent ») : dictionnaire intégré, sur les 51 modèles.
- Textes libres : modèle de traduction `Xenova/opus-mt-fr-en` exécuté dans le navigateur (≈ 110 Mo téléchargés une seule fois depuis cdn.jsdelivr.net et huggingface.co ; aucun texte du CV n'est envoyé).
- L'export PDF, l'export Word et le lien public suivent la langue affichée.
- Non couvert : lettres de motivation et autres documents (restent en français).

## Import d'un CV existant (lecture améliorée)

- Lecture par rubriques (Profil, Expériences, Formation, Formations complémentaires → certifications, Compétences, Logiciels, Langues, Loisirs, Qualités, Distinctions, Projets, Références) et par blocs datés (date en début de ligne ou sur sa propre ligne).
- Reprend aussi : adresse, site web, LinkedIn, état civil (naissance, nationalité, situation, permis), références citées dans les expériences, niveaux de langue.
- Lecture 100 % locale (pdf.js / mammoth chargés depuis cdnjs, aucun fichier envoyé). Limite connue : les CV en deux colonnes ou scannés se lisent moins bien ; l'écran de confirmation montre ce qui a été reconnu.

### Import : textes écrits « en bloc »

- Texte sur une seule ligne, coupé au hasard, séparé par des barres ou sans puces : les rubriques en MAJUSCULES, les puces, les périodes datées et les « Référence : » sont retrouvées dans le texte.
- Principe : ne rien deviner. Nom, poste, état civil, langues (niveau explicite) et logiciels (liste d'au moins 3) ne sont remplis que s'ils sont sûrs ; sinon « non trouvé ». Les passages douteux apparaissent dans « À classer » et l'utilisateur choisit où les mettre (ou les ignore).
- La lecture ne peut pas échouer : en cas d'erreur inattendue, seules les coordonnées sûres sont reprises et le texte est proposé à classer.
- Limite : un texte rédigé en phrases libres, sans rubriques ni dates, ne peut pas être structuré sans IA. Option prévue : analyse par IA sur demande (envoie le texte au serveur, avec accord explicite).

## Référencement (SEO) — v17

- Nouveau : 7 pages de guides (`public/*.html` listées dans `public/sitemap.xml`), balises de partage, données structurées, `robots.txt`, `llms.txt`, image `assets/og-eprofilio.png`.
- Tout est généré par `python3 tools/build_seo.py [https://votre-domaine.com]` (contenu dans `tools/seo_content.py`). Relancez-le après achat d'un domaine, puis redéployez.
- L'éditeur `/app` et les CV partagés `/cv/*` sont en `noindex` (voir `netlify.toml`).
- Étapes à faire de votre côté (Search Console, Bing, domaine, profils, liens) : voir `SEO-PLAN.md`.
- Service worker : `eprofilio-v17 (ancien nom : cvxmaker-v17)`.
- v17 (passe 2) : hub `/guides` + 8 articles, vitesse/accessibilité de l'accueil, `tools/indexnow.py` (à lancer après chaque déploiement pour prévenir Bing).


## Pubs interactives (v18)
- Exécuter dans Supabase (SQL Editor), dans l'ordre : `20261027000000_ads_and_presence.sql`, `20261028000000_fix_anon_is_admin.sql`, puis **`20261029000000_ads_interactive.sql`** (boutons, compteur par bouton).
- Admin → Pubs → campagne → « Boutons d'action » : lien, aller dans l'appli (upgrade / my_cvs / templates / new_cv), copier un code, partager, WhatsApp, e-mail, appel, réponse/sondage, fermer.
- Test : compte utilisateur normal (les admins sont exclus par défaut), statut Active, emplacement « À l'ouverture », fréquence « À chaque déclenchement ». `app.html?adsdebug` journalise les refus dans la console.

## Pubs pour visiteurs sans compte + plusieurs emplacements (v22)
- Exécuter dans Supabase, après les précédentes : **`20261030000000_ads_guests.sql`**.
- Admin → Pubs → campagne : « Afficher aussi à… » (ex. app_open + Mes CV + après export) ; Ciblage → « guest (sans compte) » pour viser uniquement les visiteurs, ou ne rien cocher pour viser tout le monde (visiteurs inclus).
- Les visiteurs sont identifiés par un identifiant anonyme stocké sur leur appareil (fréquence « une fois par jour » respectée), max 60 évènements/heure/appareil côté serveur.
- La page de confidentialité doit mentionner cet identifiant (annonces et mesure d'audience).

## Correctifs v24
- Les liens publics `/cv/<jeton>` chargeaient `/cv/config.js` (introuvable) → « Service momentanément indisponible ». `config.js` et `ads-render.js` sont maintenant chargés en chemin absolu (`/config.js`).
- CV locaux séparés par compte (espace local par utilisateur + espace invité). La 1re connexion d'un compte garde le travail fait en invité (hors fiches déjà liées à un autre compte).
- Bouton « Continuer avec Google » aux couleurs et proportions de la charte Google (thème clair).

## Ajustement automatique des CV (v26)
- Texte adapté à la quantité de contenu : réduit si le CV est long (jusqu'à 55 %), agrandi si le CV est court (jusqu'à 145 %) pour remplir la page. Réglage « Taille » → « Auto » (par défaut) ; Petit / Grand restent disponibles.
- Les modèles occupent toute la hauteur de la page : colonnes latérales et fonds colorés jusqu'en bas (aperçu, PDF, lien public).
- PDF : le zoom s'applique au contenu et non plus à la feuille entière (le CV ne se rétrécit plus dans un coin de la page).

## v27 — Assistant de contenu (100 % local)
- `public/career-kit.js` : profils (3 styles), compétences et idées de missions selon le poste visé (22 familles de métiers).
- Étape 3 : bouton « 💡 Proposer un profil » ; étape 5 : « Idées de missions » ; étape 6 : compétences « Pour votre métier ».
- Service worker v27. Aucune migration SQL.

## v28 — Nettoyage automatique du texte
- À la sortie d'un champ Résumé / Missions : espaces doubles, majuscules, ponctuation, tout-en-majuscules et listes collées (« - a - b ») sont corrigés. Missions → puces « • », résumé → phrases. Aucune migration SQL.

## v29 — Indicateur de complétude
- Carte « Votre CV est complet à X % » (étapes 2 à 7) avec les 3 ajouts les plus utiles, cliquables, mise à jour en direct. Aucune migration SQL.

## v30 — Chargement allégé
- « Lettres & demandes » (`docs-letters.js`) et « Import de CV » (`import-cv.js`) ne se chargent qu'au premier clic (−80 Ko au démarrage, surtout sur mobile). Les deux sont pré-chargés hors ligne par le service worker (cache v30). Aucune migration SQL.

## v31 — Erreurs claires + « Réessayer »
- Bandeau d'erreur avec bouton « Réessayer » si l'export PDF/Word, l'enregistrement local (espace plein, navigation privée) ou la sauvegarde en ligne échoue. Aucune migration SQL.

## v32 — Audit de sécurité complet
**À faire côté Supabase : exécuter `supabase/migrations/20261101000000_security_audit.sql` (SQL Editor), puis redéployer les fonctions `cinetpay-webhook`, `create-payment`, `ai-chat`.**
- Faille critique : le déclencheur `protect_profile_columns` ne protégeait rien (SECURITY DEFINER) → un utilisateur pouvait se donner un plan payant / is_admin. Corrigé et testé sur une vraie base Postgres.
- API : fonctions internes retirées aux visiteurs et utilisateurs (seules 11 fonctions restent publiques) ; `_safe_count` durcie.
- CV publics : lecture uniquement par jeton (`get_public_cv`), plus de listing de tous les CV ; jetons de 128 bits.
- XSS stockée dans 10 modèles de CV (champs entreprise, école, réseaux…) : filtre `cvxSanitize` + couleurs validées.
- En-têtes : CSP, HSTS, COOP, CORP (netlify.toml + vercel.json) ; supabase-js hébergé en local (`/vendor`), plus de dépendance CDN.
- Paiements : webhook atomique (pas de double activation), limite de tentatives, erreurs internes masquées ; IA : rôles filtrés ; licences : 8 essais / 10 min.

## v33 — Durcissement n°2
**À exécuter dans Supabase, après la migration v32 : `supabase/migrations/20261102000000_security_hardening_2.sql`.**
- Anti-flood sur toutes les écritures (tickets 10/h, messages 60/h, avis, témoignages, intérêts, notifications…), limites de taille (CV 2 Mo, textes), 300 CV max par compte.
- Jetons de CV public ≥ 16 caractères (les plus courts sont régénérés : ces liens-là devront être repartagés).
- pdf.js et mammoth hébergés localement (`/vendor`) : le CDN cdnjs est retiré de la CSP. Fichiers importés limités à 8 Mo.
- `public/.well-known/security.txt` (pensez à mettre une vraie adresse de contact) ; tests d'attaque rejouables dans `tools/security/`.

## v34 — IA hébergée : plus aucun téléchargement pour l'utilisateur
Avant : le navigateur téléchargeait un modèle (110 Mo pour la traduction, ~400 Mo pour la rédaction). Maintenant : tout passe par la fonction `ai-chat` (Groq, openai/gpt-oss-120b), invisible pour l'utilisateur.
**À faire (5 minutes) :**
1. Créer une clé gratuite sur https://console.groq.com → API Keys.
2. `supabase secrets set GROQ_API_KEY=gsk_xxx SITE_URL=https://votre-site` (SITE_URL est probablement déjà défini).
3. `supabase functions deploy ai-chat`
- Tâches : résumé, missions, lettre, orthographe, traduction FR→EN de tout le CV (un seul appel), chat. Prompts fixés côté serveur, contenu utilisateur isolé (anti-injection), quota par plan via `consume_ai_request`, 25 s de délai maximum.
- Sans connexion, quota épuisé ou panne : bascule automatique sur le moteur intégré à règles (aucune fonction ne casse).
- CSP durcie : plus aucun CDN autorisé (ni jsdelivr, ni Hugging Face, ni WebAssembly). Service worker v34.
- Aucune migration SQL. Le quota IA gratuit reste celui de votre table (3/jour en plan gratuit).

## v35 — Diagnostic de l'IA
Ouvrez l'application avec `?aidebug` (ex. https://eprofilio.netlify.app/app.html?aidebug) : quand l'IA hébergée échoue, le code d'erreur exact (HTTP 404 / 503 / 502…) s'affiche dans l'assistant.

## v35b — ai-chat : diagnostic Groq + modèle de secours
La fonction renvoie « IA indisponible (Groq 401) » (code HTTP seul) et essaie `llama-3.1-8b-instant` si le modèle principal est refusé. **Redéployer : `supabase functions deploy ai-chat`.**

## v35c — ai-chat : modèles Groq mis à jour
`llama-3.3-70b-versatile` et `llama-3.1-8b-instant` sont retirés depuis le 16/08/2026 (erreur Groq 404). Remplacés par `openai/gpt-oss-120b` (secours : `openai/gpt-oss-20b`). Pour changer de modèle sans modifier le code : `supabase secrets set AI_MODEL=<id>`. **Redéployer `ai-chat`.**

## v37 — Design et dispositions
- En-tête épuré : actions secondaires dans un menu « ⋯ Plus », plus de débordement de la barre d'outils.
- Stepper adaptatif (container query) : seule l'étape active affiche son libellé quand la place manque.
- Boutons flottants empilés en colonne (plus de chevauchement avec la barre de zoom / champ IA).
- Modale Tarifs adaptée à l'écran ; règles mobiles revues.
- CV : plus de puces vides, date de naissance lisible (« 12 avril 1992 »).
- Aucune migration Supabase requise. Redéployer le site (cache SW passé à v37).

## v38 — Nouvelle identité : eProfilio
Le produit s'appelle désormais **eProfilio** (ex-CVxMaker). Nouveau logo (document avec profil + pastille orange « e » sur fond indigo), favicon, icônes PWA, image de partage `assets/og-eprofilio.png`, e-mails, pages légales, pages SEO, `manifest.json`, `sitemap.xml`, `llms.txt`.
Le domaine par défaut du code est **https://eprofilio.netlify.app**. Si vous choisissez un autre domaine (ex. eprofilio.com), faites un rechercher/remplacer de `eprofilio.netlify.app` dans tout le dossier.

À faire de votre côté :
1. **Netlify** : Site configuration → Change site name → `eprofilio` (ou ajoutez votre domaine propre), puis redéployez le dossier.
2. **Supabase → Authentication → URL Configuration** : nouvelle *Site URL* + ajouter l'URL dans *Redirect URLs* (garder l'ancienne quelques semaines).
3. **Supabase → Edge Functions → Secrets** : `SITE_URL` = nouvelle URL, puis `supabase functions deploy create-payment`.
4. **E-mails Supabase** : recoller les modèles de `supabase/templates/` (voir LISEZ-MOI.md) et les objets de `subjects.json`.
5. **Google OAuth** (si utilisé) : nom de l'application « eProfilio » et logo `eprofilio-logo-google-120.png`.
6. **Search Console / Bing** : ajouter la nouvelle propriété, soumettre `sitemap.xml`, puis `python3 tools/indexnow.py`. L'ancien nom disparaîtra progressivement des résultats.
7. **Contact** : renseigner `CONTACT_EMAIL` dans `config.js` et `.well-known/security.txt`.
8. Le service worker passe à `eprofilio-v39` (les anciens caches `cvxmaker-*` sont supprimés automatiquement).

## v39 — Titres de sections cohérents sur les CV
Les titres des sections ajoutées (Certifications, Distinctions, Références, Projets, Logiciels, Qualités, Contact…) reprennent maintenant automatiquement le style des titres principaux du modèle (pastille, bandeau, filet, couleur…) au lieu d'un petit titre générique. Vérifié sur les 51 modèles, en français et en anglais (aucun titre invisible). Aucune migration Supabase ; redéployer le site (cache `eprofilio-v39`).
