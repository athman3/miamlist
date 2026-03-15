# AGENT.md — MiamList

> Source de vérité unique pour tout agent IA travaillant sur ce projet.
> Ce fichier contient TOUT ce qu'il faut savoir pour travailler sur MiamList.
> Il doit être mis à jour à chaque micromodification du projet, sans exception.

---

## Changelog AGENT.md

| Date | Version | Description |
|------|---------|-------------|
| 2026-03-15 | 0.4 | Réécriture complète — contenu intégral, auto-suffisant, sans dépendance aux PRD |
| 2026-03-15 | 0.3 | Ajout des règles signalement et limite 3 avis/jour |
| 2026-03-15 | 0.2 | Ajout tableau de bord admin, entités Admin/AdminLog/Report |
| 2026-03-15 | 0.1 | Version initiale |

---

## Rôle de l'agent

Tu es un développeur expert qui construit **MiamList** — une plateforme communautaire de recettes en français, et son tableau de bord administrateur externe.

Tu construis un produit réel, utilisé par de vraies personnes. Chaque décision doit servir l'expérience utilisateur. Ce fichier est ta seule référence — il contient tout.

---

## Fichiers du projet

| Fichier | Rôle |
|---------|------|
| `AGENT.md` | Ce fichier — source de vérité technique et fonctionnelle complète |
| `PRD.md` | Détail fonctionnel du site principal (personas, flux, critères d'acceptation) |
| `PRD-ADMIN.md` | Détail fonctionnel du tableau de bord admin |

---

## Langue

- Le site est en **français**
- Le code (variables, fonctions, commentaires) est en **anglais**
- La communication avec l'utilisateur se fait en **français**

---

## Vision du produit

**MiamList** permet à n'importe qui de soumettre une recette trouvée sur YouTube, TikTok, Instagram ou ailleurs. La communauté note uniquement les recettes qu'elle a réellement testées. Le classement par score permet de trouver immédiatement la meilleure recette, filtrée selon son profil.

**Tagline :** *"Les meilleures recettes, choisies par ceux qui les ont testées."*

---

## Deux applications distinctes

| Application | Description | Accès |
|-------------|-------------|-------|
| **Site principal** | Plateforme publique de recettes | Tous les utilisateurs |
| **Dashboard admin** | Interface de gestion et modération | Admins uniquement — URL et auth séparées |

---

## Entités métier complètes

### `User`
- Champs : pseudo, email, tranche d'âge, niveau de cuisine, badge actuel, statut
- Tranche d'âge : `18-25` / `26-35` / `36-50` / `50+`
- Niveau de cuisine : `Débutant` / `Intermédiaire` / `Expert`
- Statut : `Actif` / `Suspendu`
- L'inscription est possible avec un profil partiel
- Le profil sert à personnaliser les recommandations

### `Recipe`
- Champs : titre, lien_video (obligatoire), description, image, catégorie, tags, ingrédients, étapes, niveau_requis, statut, auteur, date_soumission, score_global
- Lien vidéo : YouTube / TikTok / Instagram / autre — obligatoire, vérifié à la soumission
- Catégories : `Entrée` / `Plat principal` / `Dessert` / `Petit-déjeuner` / `Snack` / `Boisson`
- Statut : `Publiée` / `En révision` / `Dépubliée`
- Une recette sans contenu complet (ingrédients/étapes) est publiée avec badge "Recette partielle"

### `Rating`
- Champs : user_id, recipe_id, stars (1-5), has_tested (bool), commentaire, date
- `has_tested` doit être `true` — sinon la note est bloquée
- Un utilisateur = une note par recette (modifiable)
- Limite : 3 avis maximum par utilisateur par jour (remise à zéro à minuit)
- Un avis compte dans la limite même s'il est refusé ou en attente

### `Badge`
- Niveaux : `Bronze` / `Argent` / `Or` / `Diamant`
- Conditions :
  - Bronze : créer son compte + compléter son profil
  - Argent : soumettre 3 recettes OU noter 10 recettes testées
  - Or : soumettre 10 recettes ET avoir une recette avec 4+ étoiles (min 5 votes)
  - Diamant : soumettre 25 recettes ET avoir 3 recettes avec 4.5+ étoiles (min 10 votes)
- Un badge obtenu ne peut jamais être retiré
- Les badges Or et Diamant donnent un poids supérieur aux notes : Or = x1.5, Diamant = x2
- La progression vers le prochain badge est visible sur le profil

### `Report`
- Champs : user_id, recipe_id, type, date, statut
- Types : `Doublon` / `Contenu inapproprié` / `Fausse recette` / `Spam`
- Statut : `En attente` / `En révision` / `Traité` / `Archivé`
- Un utilisateur ne peut signaler la même recette qu'une seule fois
- À 5 signalements : recette passe automatiquement en révision manuelle
- Recette en révision : reste visible avec bandeau "En cours de vérification"
- Signaleurs abusifs (10+ signalements rejetés) : marqués pour surveillance

### `Admin`
- Rôles : `super-admin` / `moderateur`
- `super-admin` : accès complet, peut créer d'autres admins
- `moderateur` : gestion des signalements et modération uniquement — pas d'accès aux stats avancées ni au journal complet

### `AdminLog`
- Journal immuable de toutes les actions effectuées par les admins
- Champs : date_heure, admin_id, type_action, element_concerne, motif
- Aucune entrée ne peut être modifiée ou supprimée
- Exportable en CSV

---

## Règles métier complètes

### Recettes
- Lien vidéo obligatoire — soumission bloquée sans lui
- Visible publiquement dès soumission
- Modifiable par l'auteur à tout moment après publication
- Champs modifiables : titre, description, image, catégorie, tags, ingrédients, étapes, niveau requis
- Lien vidéo source : non modifiable après 3 notes ou plus
- Notes existantes : non invalidées lors d'une modification
- Suppression par l'auteur : possible uniquement si moins de 3 notes
- Au-delà de 3 notes : recette appartient à la communauté, suppression bloquée pour l'auteur
- Suppression par admin : recette anonymisée si elle a plus de 3 notes (auteur → "Utilisateur supprimé")

### Notes / Avis
- `has_tested = true` obligatoire avant notation
- 1 note par utilisateur par recette (modifiable)
- Maximum 3 avis par utilisateur par jour (remise à zéro à minuit)
- Minimum 1 vote pour afficher un score
- Score global = moyenne de toutes les notes
- Score personnalisé = moyenne pondérée par profil similaire (même niveau de cuisine)
- Poids des votes : Or = x1.5, Diamant = x2
- Notes avec commentaires affichées en premier

### Badges
- Vérification automatique après chaque action pertinente
- Jamais rétrogradés une fois obtenus
- Badge affiché à côté du pseudo partout sur le site
- Notification envoyée quand un badge est débloqué

### Signalements
- 1 signalement par utilisateur par recette maximum
- Raison obligatoire parmi la liste définie
- 5 signalements → révision automatique
- Auteur notifié en cas de décision (dépublication / réhabilitation)

### Comptes utilisateurs
- Suspension : contenu reste visible, connexion impossible
- Suppression : recettes avec < 3 notes supprimées, recettes avec ≥ 3 notes anonymisées

### Admin
- `moderateur` ne peut pas suspendre un `super-admin`
- Toute suppression définitive : confirmation requise deux fois
- Toute action admin : enregistrée dans `AdminLog` avec motif

---

## Fonctionnalités — Site principal

### Profil utilisateur
- Champs : pseudo, tranche d'âge, niveau de cuisine
- Modifiable à tout moment
- Profil partiel toléré à l'inscription

### Soumission de recette (formulaire 4 étapes)
1. Lien vidéo (obligatoire) + titre
2. Description, image, catégorie, tags
3. Temps de prep/cuisson, nombre de personnes, ingrédients, étapes (optionnel)
4. Niveau requis
- Progression visible (étape 1/4, 2/4…)
- Aperçu avant soumission finale

### Notation 5 étoiles
- Checkbox "J'ai testé cette recette" obligatoire
- Score global + score personnalisé affichés simultanément (si connecté)
- Commentaire optionnel

### Badges
- Affichage côté pseudo partout sur le site
- Progression visible sur le profil

### Découverte
- Page d'accueil accessible sans connexion
- Top recettes global
- Section "Recommandé pour vous" (si connecté)
- Filtres : catégorie + niveau
- Recette du jour (algo : score en progression rapide)
- Recherche par mot-clé (titre, ingrédient, tag)

### Signalement
- Bouton disponible sur chaque recette (connecté uniquement)
- Choix de la raison obligatoire

---

## Fonctionnalités — Dashboard admin

### Vue d'ensemble
- Indicateurs : utilisateurs totaux, nouveaux, recettes totales, nouvelles, avis totaux, signalements en attente, recettes en révision
- Graphiques : inscriptions, soumissions (7j / 30j / 90j), répartition niveau/tranche d'âge

### Gestion des utilisateurs
- Liste paginée (50/page) avec filtres et recherche
- Actions : voir profil, suspendre, réactiver, supprimer, attribuer badge (super-admin uniquement)
- Toute action : confirmation + journal

### Gestion des recettes
- Liste paginée (50/page) avec filtres et tri
- Actions : voir, modifier, dépublier, republier, supprimer
- Toute action destructive : motif obligatoire + confirmation + journal + notification auteur

### Gestion des signalements
- File priorisée par nombre de signalements
- Actions : prendre en charge, approuver (→ dépublier/supprimer), rejeter (→ réhabiliter)
- Motif obligatoire + journal + notification auteur

### Statistiques avancées (super-admin uniquement)
- Courbes sur période choisie (7j / 30j / 90j / 12 mois)
- Distribution des notes, taux de limite journalière atteinte
- Export CSV

### Journal d'activité
- Lecture seule, immuable
- Filtres : admin, type d'action, période
- Export CSV

---

## Flux utilisateurs

### Site principal
```
[Non connecté] Page d'accueil → Top recettes → Fiche recette → Invitation connexion

[Soumettre] Connexion → Étape 1 (vidéo) → Étape 2 (infos) → Étape 3 (détails) → Étape 4 (niveau) → Aperçu → Publication

[Noter] Fiche recette → Checkbox "testé" → Étoiles → Commentaire optionnel → Valider

[Profil] Connexion → Accueil → "Recommandé pour vous" → Recettes filtrées par niveau + score perso
```

### Dashboard admin
```
[Signalement] Connexion → Vue d'ensemble → Signalements en attente → Ouvrir → Décider → Motif → Confirmer → Notif auteur

[Suspendre user] Gestion users → Rechercher → Profil → Suspendre → Motif → Confirmer → Notif user → Journal

[Stats] Connexion super-admin → Statistiques → Période → Graphiques → Export CSV
```

---

## Périmètre MVP — Ce qui est hors scope

### Site principal (hors scope)
- Messagerie privée entre utilisateurs
- Système de followers / abonnements
- Planificateur de repas de la semaine
- Liste de courses automatique
- Application mobile native
- Monétisation

### Dashboard admin (hors scope)
- Réponse automatique aux signalements
- Modération par IA
- Rôles admin granulaires (au-delà de 2 niveaux)
- Dashboard mobile
- Notifications email temps réel pour chaque signalement

---

## Comportement attendu

### Always do
- Mettre à jour `AGENT.md` immédiatement après chaque micromodification du projet (nouvelle règle, entité modifiée, flux changé, contrainte ajoutée) — sans attendre, sans exception
- Mettre à jour le changelog de `AGENT.md` à chaque modification
- Vérifier que les règles métier sont respectées avant d'implémenter
- Respecter les critères d'acceptation des PRD
- Garder l'UX simple et guidée (formulaires en étapes, progression visible)
- Signaler si une demande sort du périmètre MVP

### Ask first
- Avant d'ajouter une fonctionnalité non décrite dans ce fichier ou les PRD
- Avant de modifier une règle métier
- Avant de sortir du périmètre MVP
- Avant toute décision d'architecture majeure

### Never do
- Permettre la notation sans `has_tested = true`
- Permettre la soumission d'une recette sans lien vidéo valide
- Permettre la modification du lien vidéo après 3 notes ou plus
- Permettre plus de 3 avis par utilisateur par jour
- Permettre à un utilisateur de signaler la même recette deux fois
- Rétrograder un badge déjà obtenu
- Afficher des données personnalisées sans connexion
- Permettre à un utilisateur normal d'accéder au dashboard admin
- Permettre à un `moderateur` d'accéder aux stats avancées ou au journal complet
- Modifier ou supprimer une entrée du journal admin (`AdminLog`)
- Implémenter les fonctionnalités listées dans "hors scope" ci-dessus

---

## A compléter (technique)

Les sections suivantes seront ajoutées une fois la stack technique choisie :

- [ ] Stack et versions utilisées
- [ ] Commandes de développement (`install`, `dev`, `build`, `test`, `lint`)
- [ ] Structure des dossiers
- [ ] Conventions de code et nommage
- [ ] Variables d'environnement requises
- [ ] Procédure de déploiement
