# 🚀 Guide de démarrage

Bienvenue dans Cochin Project Manager ! Ce guide vous accompagne dans vos premiers pas avec l'application.

## 📋 Sommaire

- [Première connexion](#première-connexion)
- [Interface principale](#interface-principale)
- [Créer votre premier projet](#créer-votre-premier-projet)
- [Comprendre les tables dynamiques](#comprendre-les-tables-dynamiques)
- [Navigation et raccourcis](#navigation-et-raccourcis)
- [Conseils pour bien commencer](#conseils-pour-bien-commencer)

## 🔐 Première connexion

### Accès à l'application

1. **Ouvrez votre navigateur** et rendez-vous à l'adresse fournie par votre administrateur
2. **Page de connexion** : Saisissez vos identifiants
   - Nom d'utilisateur (fourni par l'administrateur)
   - Mot de passe (vous devrez peut-être le changer lors de la première connexion)

### Premier changement de mot de passe

Si c'est votre première connexion, vous serez invité à :
- ✅ Saisir votre ancien mot de passe
- ✅ Créer un nouveau mot de passe sécurisé
- ✅ Confirmer le nouveau mot de passe

**Conseils pour un mot de passe sécurisé :**
- Au moins 8 caractères
- Mélange de lettres, chiffres et symboles
- Évitez les informations personnelles évidentes

## 🏠 Interface principale

### Dashboard principal

Après connexion, vous arrivez sur le **Dashboard** qui affiche :

```
📊 Tableau de bord
├── 📈 Statistiques générales
├── 📋 Projets récents
├── 🎯 Actions rapides
└── 📊 Aperçu des données
```

### Barre de navigation

La navigation principale vous donne accès à :

| Section | Description | Icône |
|---------|-------------|-------|
| **Tableau de bord** | Vue d'ensemble et statistiques | 📊 |
| **Projets** | Gestion de vos projets | 📋 |
| **Tables** | Structures de données personnalisées | 🗃️ |
| **Administration** | Paramètres (si autorisé) | ⚙️ |

### Interface utilisateur

L'interface utilise **DaisyUI** pour une expérience moderne :
- 🎨 **Thème adaptatif** (clair/sombre)
- 📱 **Design responsive** (mobile-friendly)
- ⚡ **Navigation intuitive**
- 🔔 **Notifications en temps réel**

## 📋 Créer votre premier projet

### Étape 1 : Accéder à la création

1. Cliquez sur **"Projets"** dans la navigation
2. Puis sur **"➕ Nouveau projet"**

### Étape 2 : Remplir les informations

**Informations obligatoires :**
- **Nom du projet** : Titre descriptif
- **Description** : Objectifs et contexte
- **Date de début** : Planning prévisionnel

**Informations optionnelles :**
- **Date de fin estimée**
- **Budget prévisionnel**
- **Responsable du projet**
- **Statut initial**

### Étape 3 : Configuration initiale

Une fois créé, votre projet dispose automatiquement de :
- 📊 **Espace de données** personnalisé
- 💰 **Section devis** intégrée
- 📄 **Gestionnaire de documents PDF**
- 🏷️ **Système de tags et catégories**

### Exemple de premier projet

```
Nom : Site web entreprise
Description : Refonte complète du site corporate
Date début : 2024-01-15
Budget : 15 000 €
Responsable : Jean Dupont
Statut : En préparation
```

## 🗃️ Comprendre les tables dynamiques

### Qu'est-ce qu'une table dynamique ?

Les tables dynamiques permettent de créer des **structures de données personnalisées** selon vos besoins spécifiques.

### Types de données disponibles

| Type | Usage | Exemple |
|------|-------|---------|
| **Texte court** | Noms, titres | "Nom du client" |
| **Texte long** | Descriptions | "Commentaires détaillés" |
| **Nombre** | Quantités, prix | 1500, 42.5 |
| **Date** | Échéances | 2024-12-31 |
| **Oui/Non** | Statuts binaires | Validé ✅ |
| **Liste déroulante** | Choix prédéfinis | Priorité : Haute/Moyenne/Basse |

### Utilisation pratique

**Exemple : Table "Tâches"**
```
📋 Table : Gestion des tâches
├── 📝 Titre (Texte court)
├── 📄 Description (Texte long)
├── 👤 Assigné à (Liste déroulante)
├── 📅 Date d'échéance (Date)
├── ✅ Terminé (Oui/Non)
└── 🎯 Priorité (Liste déroulante)
```

### Champs conditionnels

Les **champs conditionnels** permettent d'afficher certains champs seulement si une condition est remplie :

```
Si "Statut" = "En cours"
└── Alors afficher : "Date de début", "Responsable", "Pourcentage d'avancement"

Si "Statut" = "Terminé"  
└── Alors afficher : "Date de fin", "Rapport final"
```

## 🧭 Navigation et raccourcis

### Raccourcis clavier

| Raccourci | Action |
|-----------|--------|
| `Ctrl + N` | Nouveau projet |
| `Ctrl + S` | Sauvegarder |
| `Ctrl + F` | Rechercher |
| `Esc` | Fermer modal |

### Navigation rapide

- **Fil d'Ariane** : Toujours visible en haut
- **Menu contextuel** : Clic droit sur les éléments
- **Filtres rapides** : Barre latérale sur les listes
- **Recherche globale** : Barre de recherche en haut

### Indicateurs visuels

L'interface utilise des codes couleur :
- 🟢 **Vert** : Validé, terminé, actif
- 🟡 **Jaune** : En cours, attention
- 🔴 **Rouge** : Erreur, urgent, désactivé
- 🔵 **Bleu** : Information, lien
- ⚪ **Gris** : Inactif, désactivé

## 💡 Conseils pour bien commencer

### Organisation recommandée

1. **Commencez simple**
   - Créez 1-2 projets tests
   - Utilisez les tables prédéfinies
   - Ajoutez progressivement des données

2. **Explorez les fonctionnalités**
   - Testez les filtres et tris
   - Essayez l'export de données
   - Découvrez les graphiques

3. **Personnalisez selon vos besoins**
   - Créez vos propres tables
   - Configurez des champs conditionnels
   - Organisez vos workflows

### Bonnes pratiques

**📋 Gestion des projets :**
- Noms explicites et cohérents
- Descriptions détaillées
- Mise à jour régulière des statuts

**🗃️ Structure des données :**
- Réfléchissez avant de créer une table
- Utilisez des noms de champs clairs
- Testez sur quelques entrées avant de généraliser

**👥 Collaboration :**
- Communiquez les changements importants
- Documentez vos processus personnalisés
- Respectez les conventions d'équipe

### Aide et support

**En cas de difficulté :**
1. 📖 Consultez la [FAQ](FAQ.md)
2. 👥 Contactez votre administrateur
3. 📧 Utilisez le système de support interne

**Ressources utiles :**
- [Gestion des projets](Gestion-projets.md)
- [Tables dynamiques](Tables-dynamiques.md)
- [Système de devis](Gestion-devis.md)
- [Documents PDF](Documents-PDF.md)

---

## 🎯 Prochaines étapes

Maintenant que vous connaissez les bases :

1. ✅ **Créez votre premier projet**
2. ✅ **Explorez les tables existantes**
3. ✅ **Ajoutez quelques données de test**
4. ✅ **Découvrez les fonctionnalités de filtrage**
5. ✅ **Consultez les guides spécialisés**

**Bon démarrage avec Cochin Project Manager ! 🚀**

---

*Dernière mise à jour : Juillet 2024*