# PRD — MiamList

> Document vivant — toujours lire avant de développer une fonctionnalité.

## Changelog

| Date | Version | Description |
|------|---------|-------------|
| 2026-03-15 | 0.5 | Ajout du tableau de bord administrateur externe (référence vers PRD-ADMIN.md) |
| 2026-03-15 | 0.4 | Signalement enrichi + limite de 3 avis par jour |
| 2026-03-15 | 0.3 | Clarification des règles de modification de recette après publication |
| 2026-03-15 | 0.2 | Suppression des champs Budget et Régime alimentaire du profil utilisateur |
| 2026-03-15 | 0.1 | Version initiale — brainstorming fondateur |

---

## 1. Résumé exécutif

**MiamList** est une plateforme communautaire de recettes où n'importe qui peut soumettre une recette trouvée sur YouTube, TikTok, Instagram ou ailleurs. La communauté note les recettes qu'elle a réellement testées, ce qui permet à chaque utilisateur de trouver immédiatement la meilleure recette disponible, filtrée selon son propre profil.

**Tagline :** *"Les meilleures recettes, choisies par ceux qui les ont testées."*

**Objectif principal :** Éliminer la frustration de devoir chercher parmi des dizaines de recettes pour trouver celle qui fonctionne vraiment — en laissant la communauté faire ce travail de tri.

---

## 2. Problème

Quand on cherche une recette (tarte au citron, poulet rôti, tiramisu…), on se retrouve avec :
- Des dizaines de vidéos YouTube sans savoir laquelle est vraiment bonne
- Des blogs qui s'optimisent pour le SEO, pas pour la qualité
- Aucune validation réelle par des gens qui ont essayé la recette
- Aucun filtre selon son niveau ou ses préférences de cuisine

MiamList résout ce problème en centralisant les meilleures sources et en les classant par des notes authentiques — réservées aux personnes qui ont réellement cuisiné la recette.

---

## 3. Personas

### 3.1 Le Curieux (18-25 ans)
- Suit des créateurs culinaires sur TikTok et YouTube
- Veut tester des recettes tendance rapidement
- Cuisine peu, cherche des recettes simples et visuelles
- Motivation principale : partager ses réalisations

### 3.2 Le Parent pressé (30-45 ans)
- Cuisine pour la famille, cherche des recettes validées
- Critères prioritaires : temps de préparation, budget, simplicité
- N'a pas le temps de se tromper de recette
- Motivation principale : fiabilité et efficacité

### 3.3 Le Passionné (tout âge)
- Cuisine régulièrement, aime expérimenter
- Soumet ses propres recettes, note et commente abondamment
- Veut être reconnu dans la communauté (badges)
- Motivation principale : partage et reconnaissance

### 3.4 Le Novice curieux (tout âge)
- Débutant en cuisine, intimidé par les recettes complexes
- Cherche des recettes simples avec un niveau clairement indiqué
- A besoin d'être rassuré sur la difficulté avant de se lancer
- Motivation principale : progresser en cuisine sans se décourager

---

## 4. Fonctionnalités

### 4.1 Profil utilisateur

L'utilisateur crée un compte et renseigne son profil lors de l'inscription. Ces informations servent à personnaliser son expérience.

**Champs du profil :**
- Prénom / pseudo
- Tranche d'âge : 18-25 / 26-35 / 36-50 / 50+
- Niveau de cuisine : Débutant / Intermédiaire / Expert

**Critères d'acceptation :**
- [ ] L'utilisateur peut modifier son profil à tout moment
- [ ] Le profil est utilisé pour personnaliser les recommandations
- [ ] L'inscription est possible sans remplir le profil complet (profil partiel toléré)

---

### 4.2 Soumission de recette

Formulaire guidé en plusieurs étapes pour éviter les soumissions incomplètes ou de mauvaise qualité.

**Étape 1 — Source vidéo (obligatoire)**
- Lien vers la vidéo source : YouTube, TikTok, Instagram, autre
- Le lien est vérifié pour être valide
- Titre de la recette (pré-rempli si détectable depuis l'URL, modifiable)

**Étape 2 — Informations générales**
- Description courte (max 300 caractères)
- Image de couverture (upload ou capture depuis la vidéo)
- Catégorie : Entrée / Plat principal / Dessert / Petit-déjeuner / Snack / Boisson
- Tags libres (ex: "rapide", "pasta", "été", "enfants")

**Étape 3 — Détails de la recette (optionnel mais encouragé)**
- Temps de préparation et de cuisson
- Nombre de personnes
- Ingrédients (liste structurée)
- Étapes de préparation (liste ordonnée)

**Étape 4 — Profil de la recette**
- Niveau requis : Débutant / Intermédiaire / Expert

**Critères d'acceptation :**
- [ ] Le lien vidéo est obligatoire — la soumission est bloquée sans lui
- [ ] L'utilisateur voit sa progression dans le formulaire (étape 1/4, 2/4…)
- [ ] Une recette incomplète (étapes 3 manquantes) est publiée avec un badge "Recette partielle"
- [ ] L'auteur peut modifier sa recette après publication
- [ ] Un aperçu est affiché avant soumission finale

---

### 4.3 Notation 5 étoiles

Système de notation basé sur l'authenticité : seuls ceux qui ont testé peuvent noter.

**Règles :**
- L'utilisateur doit cocher "J'ai testé cette recette" avant de pouvoir attribuer une note
- Note de 1 à 5 étoiles
- Un utilisateur = une note par recette (modifiable à tout moment)
- Un commentaire optionnel peut accompagner la note
- Les notes anonymes ne sont pas acceptées (connexion obligatoire)

**Calcul du score affiché :**
- Score global = moyenne de toutes les notes
- Score personnalisé = moyenne pondérée des notes des utilisateurs avec un profil similaire (même niveau)
- L'affichage montre les deux scores quand l'utilisateur est connecté

**Critères d'acceptation :**
- [ ] La checkbox "J'ai testé" est obligatoire avant d'afficher les étoiles
- [ ] Le score se met à jour en temps réel après une note
- [ ] L'utilisateur peut voir combien de personnes ont noté
- [ ] Les notes avec commentaires sont affichées en premier

---

### 4.4 Système de badges

La gamification encourage l'activité sur la plateforme. Les badges sont visibles sur le profil et à côté du pseudo de l'utilisateur partout sur le site.

**Niveaux :**

| Badge | Nom | Conditions |
|-------|-----|------------|
| 🥉 | Bronze | Créer son compte + compléter son profil |
| 🥈 | Argent | Soumettre 3 recettes OU noter 10 recettes testées |
| 🥇 | Or | Soumettre 10 recettes ET avoir une recette avec 4+ étoiles (min 5 votes) |
| 💎 | Diamant | Soumettre 25 recettes ET avoir 3 recettes avec 4.5+ étoiles (min 10 votes) |

**Règles :**
- Le badge le plus élevé atteint est affiché (pas de rétrogradation)
- La progression vers le prochain badge est visible sur le profil
- Les badges Or et Diamant donnent plus de poids à leurs notes (x1.5 et x2)

**Critères d'acceptation :**
- [ ] Le badge est affiché à côté du pseudo dans toutes les listes et commentaires
- [ ] Une notification est envoyée quand un badge est débloqué
- [ ] La page profil affiche la progression vers le prochain niveau

---

### 4.5 Découverte et classement

**Page d'accueil — Top recettes**
- Classement global des recettes les mieux notées
- Filtre rapide : catégorie, niveau
- Si l'utilisateur est connecté : section "Recommandé pour vous" basée sur son profil

**Recherche**
- Recherche par mot-clé (titre, ingrédient, tag)
- Résultats triés par score décroissant par défaut
- Filtres combinables : catégorie + niveau

**Recette du jour**
- Une recette mise en avant chaque jour
- Sélection algorithmique : recette récente avec score en progression rapide

**Critères d'acceptation :**
- [ ] La page d'accueil est accessible sans connexion
- [ ] Les filtres sont persistants pendant la session
- [ ] La recherche retourne des résultats en moins de 2 secondes

---

### 4.6 Signalement

Les utilisateurs peuvent signaler une recette pour les raisons suivantes :
- **Doublon** : une recette identique existe déjà
- **Contenu inapproprié** : contenu offensant, violent, discriminatoire ou à caractère sexuel
- **Fausse recette** : le contenu ne correspond pas à une recette réelle ou est trompeur
- **Spam** : contenu publicitaire ou lien malveillant

**Critères d'acceptation :**
- [ ] Tout utilisateur connecté peut signaler une recette
- [ ] L'utilisateur doit choisir une raison parmi la liste avant de valider le signalement
- [ ] Un utilisateur ne peut signaler une même recette qu'une seule fois
- [ ] L'auteur original est notifié en cas de signalement doublon
- [ ] Une recette avec 5 signalements ou plus passe automatiquement en révision manuelle
- [ ] Une recette en révision reste visible mais affiche un bandeau "En cours de vérification"

---

## 5. Règles métier

### Recettes
- Une recette est visible publiquement dès sa soumission
- Une recette sans lien vidéo valide ne peut pas être soumise
- L'auteur peut modifier sa recette après publication à tout moment
- Les champs modifiables après publication : titre, description, image, catégorie, tags, ingrédients, étapes, niveau requis
- Le lien vidéo source **ne peut pas être modifié** après les 3 premières notes (il définit l'identité de la recette)
- Les notes existantes ne sont pas invalidées lors d'une modification
- L'auteur peut supprimer sa recette uniquement si elle a moins de 3 notes
- Au-delà de 3 notes, la recette appartient à la communauté (suppression bloquée)

### Notes
- Minimum 1 vote pour afficher un score
- Affichage du nombre de votes à côté du score
- Les votes des membres Or et Diamant ont un poids supérieur dans le calcul
- Un utilisateur ne peut soumettre que **3 avis maximum par jour** (remise à zéro à minuit)
- Un avis en attente ou refusé compte quand même dans la limite journalière

### Badges
- Un badge obtenu ne peut pas être retiré
- Les conditions de badge sont vérifiées automatiquement après chaque action pertinente

### Contenu
- Langue du site : **français**
- Les recettes peuvent être en toute langue (la source vidéo peut être étrangère)
- Les commentaires de notation doivent être en français

---

## 6. Flux utilisateurs principaux

### Flux 1 — Découvrir une recette (non connecté)
```
Page d'accueil → Parcourir le top → Cliquer sur une recette → Voir la fiche recette (lien vidéo + détails) → Invitation à se connecter pour noter
```

### Flux 2 — Soumettre une recette (connecté)
```
Connexion → Bouton "Soumettre une recette" → Étape 1 : coller le lien vidéo → Étape 2 : infos générales → Étape 3 : détails (optionnel) → Étape 4 : profil de la recette → Aperçu → Publication
```

### Flux 3 — Noter une recette testée (connecté)
```
Fiche recette → Bouton "J'ai testé cette recette" → Checkbox cochée → Étoiles disponibles → Sélectionner 1-5 étoiles → Commentaire optionnel → Valider → Score mis à jour
```

### Flux 4 — Trouver la meilleure recette selon son profil
```
Connexion → Profil renseigné → Page d'accueil → Section "Pour vous" → Recettes filtrées par niveau + triées par score personnalisé
```

---

## 7. Métriques de succès

| Métrique | Objectif (6 mois) |
|----------|-------------------|
| Recettes soumises | 500+ |
| Utilisateurs inscrits | 1 000+ |
| Taux de notes "testées" | > 60% des notes avec checkbox cochée |
| Recettes avec 5+ votes | > 30% du catalogue |
| Utilisateurs avec badge Argent+ | > 20% des inscrits |

---

## 8. Ce qui est hors périmètre (MVP)

- Messagerie privée entre utilisateurs
- Système de followers / abonnements
- Planificateur de repas de la semaine
- Liste de courses générée automatiquement
- Application mobile native
- Monétisation (publicité, abonnement premium)

Ces fonctionnalités sont envisagées pour des versions futures mais ne font pas partie du MVP.

---

## 9. Tableau de bord administrateur

Le tableau de bord est une **application externe et séparée** du site principal MiamList. Il n'est pas accessible aux utilisateurs normaux.

Pour le détail complet des fonctionnalités, voir `PRD-ADMIN.md`.

**Périmètre résumé :**
- Gestion des utilisateurs (liste, suspension, suppression)
- Gestion des recettes (modification, dépublication, suppression)
- Gestion des signalements (révision, décision, archivage)
- Statistiques globales du site (utilisateurs, recettes, activité)
- Gestion des badges (attribution manuelle si nécessaire)
