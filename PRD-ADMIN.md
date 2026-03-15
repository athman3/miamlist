# PRD-ADMIN — MiamList Dashboard

> Tableau de bord administrateur — application externe et séparée du site principal MiamList.
> Lire aussi `PRD.md` pour comprendre le contexte global du produit.

## Changelog

| Date | Version | Description |
|------|---------|-------------|
| 2026-03-15 | 0.1 | Version initiale — fonctionnel uniquement |

---

## 1. Résumé

Le tableau de bord MiamList Admin est une interface réservée aux administrateurs du site. Il est hébergé et accessible séparément du site principal, avec une authentification distincte. Son rôle est de permettre la gestion complète du contenu, des utilisateurs et de surveiller la santé de la plateforme.

**Accès :** Réservé aux comptes avec rôle `admin` — aucun utilisateur standard ne peut y accéder.

---

## 2. Rôles administrateurs

| Rôle | Permissions |
|------|-------------|
| `super-admin` | Accès complet à toutes les sections, peut créer d'autres admins |
| `moderateur` | Gestion des signalements, modération des recettes et avis, pas d'accès aux stats avancées ni à la gestion des admins |

---

## 3. Fonctionnalités

### 3.1 Tableau de bord principal (Vue d'ensemble)

Page d'accueil de l'admin avec les indicateurs clés en temps réel.

**Indicateurs affichés :**
- Nombre total d'utilisateurs inscrits
- Nouveaux utilisateurs (aujourd'hui / cette semaine / ce mois)
- Nombre total de recettes publiées
- Nouvelles recettes soumises (aujourd'hui / cette semaine)
- Nombre total d'avis soumis
- Signalements en attente de révision (chiffre mis en avant si > 0)
- Recettes actuellement en révision (bandeau "En cours de vérification")

**Graphiques :**
- Courbe d'inscriptions sur les 30 derniers jours
- Courbe de soumissions de recettes sur les 30 derniers jours
- Répartition des utilisateurs par niveau de cuisine (camembert)
- Répartition des utilisateurs par tranche d'âge (camembert)

**Critères d'acceptation :**
- [ ] Les indicateurs se rafraîchissent sans recharger la page
- [ ] Les chiffres critiques (signalements en attente) sont mis en évidence visuellement
- [ ] L'admin peut choisir la période des graphiques : 7j / 30j / 90j

---

### 3.2 Gestion des utilisateurs

Liste complète de tous les utilisateurs inscrits sur MiamList.

**Vue liste — colonnes affichées :**
- Pseudo
- Email
- Tranche d'âge
- Niveau de cuisine
- Badge actuel (Bronze / Argent / Or / Diamant)
- Nombre de recettes soumises
- Nombre d'avis soumis
- Date d'inscription
- Statut : Actif / Suspendu

**Filtres disponibles :**
- Par statut (Actif / Suspendu)
- Par badge
- Par niveau de cuisine
- Par tranche d'âge
- Par date d'inscription (période)

**Recherche :** par pseudo ou email

**Actions sur un utilisateur :**
- Voir le profil détaillé (toutes ses recettes, tous ses avis)
- Suspendre le compte (l'utilisateur ne peut plus se connecter, son contenu reste visible)
- Réactiver un compte suspendu
- Supprimer le compte (supprime aussi ses recettes si elles ont moins de 3 notes — sinon les recettes restent anonymisées)
- Attribuer un badge manuellement (super-admin uniquement)

**Critères d'acceptation :**
- [ ] La liste est paginée (50 utilisateurs par page)
- [ ] L'admin voit le nombre total d'utilisateurs correspondant aux filtres actifs
- [ ] Toute action (suspension, suppression) demande une confirmation avant exécution
- [ ] Un journal d'action est enregistré (qui a fait quoi, quand)

---

### 3.3 Gestion des recettes

Liste complète de toutes les recettes publiées sur MiamList.

**Vue liste — colonnes affichées :**
- Titre de la recette
- Auteur (pseudo)
- Catégorie
- Score moyen (étoiles)
- Nombre de votes
- Nombre de signalements reçus
- Date de soumission
- Statut : Publiée / En révision / Dépubliée

**Filtres disponibles :**
- Par statut
- Par catégorie
- Par niveau requis
- Par score (ex: recettes avec score < 2)
- Par nombre de signalements (ex: recettes avec 3+ signalements)

**Recherche :** par titre ou nom d'auteur

**Actions sur une recette :**
- Voir la fiche complète (avec lien vidéo, ingrédients, avis)
- Modifier le contenu (titre, description, catégorie, tags, niveau)
- Dépublier la recette (retirée du site sans suppression — l'auteur est notifié)
- Republier une recette dépubliée
- Supprimer définitivement la recette

**Critères d'acceptation :**
- [ ] La liste est paginée (50 recettes par page)
- [ ] L'admin peut trier par score, date, nombre de signalements
- [ ] Toute action destructive demande une confirmation avec motif obligatoire
- [ ] L'auteur reçoit une notification quand sa recette est dépubliée ou supprimée
- [ ] Le motif de dépublication est conservé dans le journal

---

### 3.4 Gestion des signalements

Espace dédié au traitement des recettes signalées par la communauté.

**Vue liste des signalements — colonnes affichées :**
- Recette concernée (titre + lien)
- Type de signalement : Doublon / Contenu inapproprié / Fausse recette / Spam
- Nombre de signalements reçus pour cette recette
- Date du premier signalement
- Statut : En attente / En révision / Traité / Archivé

**Priorité d'affichage :** les signalements avec le plus de rapports apparaissent en premier.

**Actions sur un signalement :**
- Marquer comme "En révision" (l'admin prend en charge)
- Approuver le signalement → dépublier ou supprimer la recette
- Rejeter le signalement → recette réhabilitée, signalements archivés
- Voir tous les détails du signalement (qui a signalé, quand, commentaire libre)

**Critères d'acceptation :**
- [ ] Seuls les signalements avec statut "En attente" ou "En révision" sont affichés par défaut
- [ ] L'admin peut filtrer par type de signalement
- [ ] Chaque décision (approbation / rejet) est enregistrée dans le journal avec le motif
- [ ] L'auteur de la recette est notifié de la décision finale
- [ ] Les signaleurs abusifs (plus de 10 signalements rejetés) sont marqués pour surveillance

---

### 3.5 Statistiques avancées

Section réservée au `super-admin`. Données approfondies sur l'usage de la plateforme.

**Statistiques utilisateurs :**
- Évolution du nombre d'inscriptions (courbe sur période choisie)
- Taux d'utilisateurs actifs (au moins 1 action dans les 30 derniers jours)
- Répartition par badge (Bronze / Argent / Or / Diamant)
- Répartition par tranche d'âge et niveau de cuisine

**Statistiques recettes :**
- Nombre de recettes soumises par période
- Répartition par catégorie
- Top 10 des recettes les mieux notées
- Top 10 des recettes les plus signalées
- Taux de recettes avec lien vidéo uniquement vs contenu complet

**Statistiques avis :**
- Nombre d'avis soumis par période
- Taux de notes accompagnées d'un commentaire
- Distribution des notes (1 étoile, 2 étoiles… 5 étoiles)
- Taux de la limite journalière atteinte (combien d'utilisateurs touchent les 3 avis/jour)

**Critères d'acceptation :**
- [ ] L'admin peut exporter les données en CSV
- [ ] Les graphiques sont interactifs (survol pour voir les valeurs précises)
- [ ] La période est sélectionnable : 7j / 30j / 90j / 12 mois

---

### 3.6 Journal d'activité admin

Historique complet de toutes les actions effectuées par les administrateurs.

**Colonnes affichées :**
- Date et heure
- Admin ayant effectué l'action
- Type d'action (suspension, suppression, dépublication, badge manuel…)
- Élément concerné (utilisateur ou recette)
- Motif renseigné

**Critères d'acceptation :**
- [ ] Le journal est en lecture seule — aucune entrée ne peut être modifiée ou supprimée
- [ ] Filtrable par admin, par type d'action, par période
- [ ] Exportable en CSV

---

## 4. Règles métier admin

- Un `moderateur` ne peut pas suspendre un `super-admin`
- Un `moderateur` ne peut pas accéder aux statistiques avancées ni au journal d'activité complet
- Toute suppression définitive (utilisateur ou recette) est irréversible et doit être confirmée deux fois
- Un compte suspendu conserve son contenu visible (recettes et avis) sauf décision explicite de suppression
- Quand une recette est supprimée et qu'elle a plus de 3 notes, elle est anonymisée (auteur remplacé par "Utilisateur supprimé") plutôt que vraiment effacée

---

## 5. Flux administrateur principaux

### Flux 1 — Traiter un signalement
```
Connexion admin → Tableau de bord → Voir signalements en attente → Ouvrir le signalement → Consulter la recette → Décider (approuver / rejeter) → Renseigner un motif → Confirmer → Notification envoyée à l'auteur
```

### Flux 2 — Suspendre un utilisateur
```
Gestion utilisateurs → Rechercher l'utilisateur → Ouvrir le profil → Voir son activité → Cliquer "Suspendre" → Renseigner le motif → Confirmer → Utilisateur notifié → Action journalisée
```

### Flux 3 — Consulter les stats du mois
```
Connexion super-admin → Statistiques avancées → Sélectionner période 30j → Consulter les courbes → Exporter en CSV si besoin
```

---

## 6. Ce qui est hors périmètre (admin MVP)

- Système de réponse automatique aux signalements
- Modération par intelligence artificielle
- Gestion des rôles granulaire (au-delà de super-admin / modérateur)
- Tableau de bord mobile
- Notifications en temps réel par email pour chaque signalement entrant
