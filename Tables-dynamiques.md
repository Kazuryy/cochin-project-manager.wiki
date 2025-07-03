# 📊 Tables dynamiques

Guide complet pour créer et utiliser des structures de données personnalisées dans Cochin Project Manager.

## 📋 Sommaire

- [Concept des tables dynamiques](#concept-des-tables-dynamiques)
- [Types de champs disponibles](#types-de-champs-disponibles)
- [Créer une table dynamique](#créer-une-table-dynamique)
- [Champs conditionnels](#champs-conditionnels)
- [Gestion des données](#gestion-des-données)
- [Fonctionnalités avancées](#fonctionnalités-avancées)
- [Exemples pratiques](#exemples-pratiques)
- [Bonnes pratiques](#bonnes-pratiques)

## 🎯 Concept des tables dynamiques

### Qu'est-ce qu'une table dynamique ?

Une **table dynamique** est une structure de données personnalisable qui permet de créer des formulaires et bases de données adaptés à vos besoins spécifiques, sans programmation.

### Avantages des tables dynamiques

```
🚀 Flexibilité maximale
├── 📝 Champs personnalisables
├── 🔄 Modifications en temps réel
├── 📊 Types de données variés
└── 🎛️ Logique conditionnelle

⚡ Facilité d'utilisation
├── 🖱️ Interface graphique intuitive
├── 📋 Formulaires automatiques
├── 🔍 Filtres et recherches
└── 📈 Rapports générés

🔗 Intégration complète
├── 💰 Liaison avec les devis
├── 📄 Association aux documents
├── 👥 Gestion des permissions
└── 📊 Tableaux de bord
```

### Cas d'usage typiques

| Domaine | Exemple de table | Utilité |
|---------|------------------|---------|
| **Gestion de projet** | Tâches, Jalons, Ressources | Suivi d'avancement |
| **CRM** | Clients, Contacts, Prospects | Gestion commerciale |
| **RH** | Employés, Formations, Évaluations | Administration du personnel |
| **Inventaire** | Produits, Stock, Fournisseurs | Gestion des ressources |
| **Événementiel** | Participants, Planning, Budget | Organisation d'événements |

## 🛠️ Types de champs disponibles

### Champs de texte

#### 📝 Texte court
- **Usage** : Noms, titres, identifiants
- **Limite** : 255 caractères
- **Validations** : Format email, URL, numérique
- **Exemple** : Nom du client, Référence produit

```
Configuration :
├── 📝 Nom du champ : "Nom du client"
├── 📄 Description : "Nom de l'entreprise cliente"
├── ✅ Obligatoire : Oui
├── 🔤 Format : Texte libre
└── 📏 Longueur max : 100 caractères
```

#### 📄 Texte long
- **Usage** : Descriptions, commentaires, notes
- **Limite** : Illimitée
- **Formatage** : Support Markdown
- **Exemple** : Description du projet, Compte-rendu de réunion

### Champs numériques

#### 🔢 Nombre entier
- **Usage** : Quantités, compteurs, âges
- **Plage** : -2^31 à 2^31-1
- **Validations** : Min/Max
- **Exemple** : Nombre d'heures, Quantité en stock

#### 💰 Nombre décimal
- **Usage** : Prix, pourcentages, mesures
- **Précision** : Jusqu'à 10 décimales
- **Format** : Séparateurs de milliers
- **Exemple** : Prix unitaire, Taux de TVA

```
Configuration nombre décimal :
├── 🔢 Type : Décimal
├── 📏 Décimales : 2
├── 💰 Devise : € (optionnel)
├── 📊 Min/Max : 0 / 999999
└── 📈 Affichage : 1 234,56 €
```

### Champs de date et temps

#### 📅 Date
- **Format** : JJ/MM/AAAA
- **Validations** : Plage de dates
- **Interface** : Sélecteur calendrier
- **Exemple** : Date d'échéance, Date de naissance

#### ⏰ Date et heure
- **Format** : JJ/MM/AAAA HH:MM
- **Fuseau horaire** : Automatique
- **Calculs** : Durées automatiques
- **Exemple** : Début de réunion, Timestamp

### Champs de sélection

#### 📋 Liste déroulante (choix unique)
- **Options** : Définies par l'administrateur
- **Modification** : Ajout/suppression d'options
- **Valeur par défaut** : Configurable
- **Exemple** : Statut, Priorité, Catégorie

```
Exemple - Statut de tâche :
├── 🎯 Option 1 : "À faire" (défaut)
├── ⚡ Option 2 : "En cours"
├── ✅ Option 3 : "Terminé"
├── ❌ Option 4 : "Annulé"
└── ⏸️ Option 5 : "En pause"
```

#### ☑️ Cases à cocher (choix multiples)
- **Sélection** : Multiple
- **Stockage** : Liste de valeurs
- **Affichage** : Tags colorés
- **Exemple** : Compétences, Technologies, Tags

#### 🔘 Boutons radio (choix exclusif)
- **Sélection** : Unique obligatoire
- **Visibilité** : Toutes les options affichées
- **Rapidité** : Sélection en un clic
- **Exemple** : Genre, Type de contrat

### Champs logiques

#### ✅ Oui/Non (Boolean)
- **Valeurs** : Vrai/Faux
- **Interface** : Toggle switch
- **Logique** : Base des champs conditionnels
- **Exemple** : Actif, Validé, Terminé

### Champs de référence

#### 🔗 Référence vers une autre table
- **Liaison** : Entre tables dynamiques
- **Affichage** : Liste déroulante
- **Intégrité** : Contraintes référentielles
- **Exemple** : Client → Projets, Projet → Tâches

#### 📄 Référence vers document PDF
- **Association** : Fichiers uploadés
- **Téléchargement** : Direct depuis la fiche
- **Métadonnées** : Nom, taille, date
- **Exemple** : Contrat, Facture, Rapport

## ➕ Créer une table dynamique

### Processus de création

#### Étape 1 : Planification
1. **Définir l'objectif** : À quoi va servir cette table ?
2. **Lister les données** : Quelles informations stocker ?
3. **Identifier les relations** : Liens avec d'autres tables ?
4. **Prévoir l'évolution** : Besoins futurs ?

#### Étape 2 : Configuration de base

```
📋 Nouvelle table : "Gestion des tâches"
├── 📝 Nom : "Tâches"
├── 📄 Description : "Suivi des tâches du projet"
├── 🏷️ Catégorie : "Gestion de projet"
├── 👥 Permissions : Équipe projet
└── 🎨 Icône : 📋
```

#### Étape 3 : Définition des champs

**Interface de création :**
1. **Ajouter un champ** : Bouton "➕ Nouveau champ"
2. **Choisir le type** : Liste des types disponibles
3. **Configurer** : Propriétés spécifiques
4. **Tester** : Aperçu en temps réel
5. **Sauvegarder** : Validation des paramètres

### Configuration détaillée des champs

#### Propriétés communes

| Propriété | Description | Obligatoire |
|-----------|-------------|-------------|
| **Nom** | Libellé affiché | ✅ |
| **Nom technique** | Identifiant unique | ✅ |
| **Description** | Aide contextuelle | ❌ |
| **Obligatoire** | Champ requis | ❌ |
| **Valeur par défaut** | Pré-remplissage | ❌ |
| **Ordre d'affichage** | Position dans le formulaire | ✅ |

#### Propriétés spécifiques par type

**📝 Texte court :**
- Longueur maximale
- Expressions régulières de validation
- Transformation automatique (majuscules, etc.)

**🔢 Nombre :**
- Valeurs min/max
- Nombre de décimales
- Unité d'affichage

**📅 Date :**
- Date minimale/maximale
- Format d'affichage
- Calculs automatiques

**📋 Liste déroulante :**
- Liste des options
- Autoriser "Autre" avec saisie libre
- Ordre des options

## 🔀 Champs conditionnels

### Principe de fonctionnement

Les **champs conditionnels** permettent d'afficher ou masquer des champs selon la valeur d'autres champs, créant des formulaires dynamiques et intelligents.

### Types de conditions

#### Conditions simples
```
Si "Statut" = "En cours"
└── Alors afficher : "Date de début", "Assigné à", "Progression"

Si "Type de projet" = "Développement"  
└── Alors afficher : "Technologies", "Framework", "Version"

Si "Urgent" = Oui
└── Alors afficher : "Contact urgence", "Deadline"
```

#### Conditions multiples
```
Si "Statut" = "Terminé" ET "Type" = "Livrable"
└── Alors afficher : "Date de livraison", "Validation client"

Si "Budget" > 10000 OU "Priorité" = "Haute"
└── Alors afficher : "Responsable commercial", "Suivi particulier"
```

#### Conditions en cascade
```
1. Si "Type client" = "Entreprise"
   └── Afficher : "Secteur d'activité"
   
2. Si "Secteur d'activité" = "Technologie" 
   └── Afficher : "Technologies utilisées"
   
3. Si "Technologies utilisées" contient "Web"
   └── Afficher : "Framework web", "CMS"
```

### Configuration des conditions

#### Interface de configuration
1. **Champ déclencheur** : Champ dont la valeur est testée
2. **Opérateur** : =, ≠, >, <, contient, etc.
3. **Valeur de référence** : Valeur à comparer
4. **Champs cibles** : Champs à afficher/masquer
5. **Action** : Afficher, masquer, rendre obligatoire

#### Exemple pratique
```
📋 Gestion des devis

Champ : "Type de prestation"
Options : Développement | Design | Consulting

Conditions :
├── Si "Type" = "Développement"
│   └── Afficher : "Technologies", "Délai dev", "Équipe tech"
├── Si "Type" = "Design"  
│   └── Afficher : "Style graphique", "Nombre d'écrans", "Équipe créa"
└── Si "Type" = "Consulting"
    └── Afficher : "Domaine expertise", "Durée mission", "Consultant"
```

## 📊 Gestion des données

### Interface de saisie

#### Formulaires automatiques
- **Génération** : Automatique selon les champs définis
- **Mise en page** : Colonnes multiples, sections
- **Validation** : Contrôles en temps réel
- **Aide** : Tooltips et descriptions

#### Saisie en masse
- **Import CSV** : Données externes
- **Copie-coller** : Depuis Excel/Sheets
- **Duplication** : Création rapide d'enregistrements similaires
- **Templates** : Modèles préremplis

### Affichage des données

#### Vues tabulaires
```
📊 Table des tâches
┌─────────────┬────────────┬───────────┬──────────┐
│ Titre       │ Assigné à  │ Échéance  │ Statut   │
├─────────────┼────────────┼───────────┼──────────┤
│ Design UI   │ Marie      │ 15/03     │ En cours │
│ Base données│ Pierre     │ 20/03     │ À faire  │
│ Tests       │ Julie      │ 25/03     │ À faire  │
└─────────────┴────────────┴───────────┴──────────┘
```

#### Vues détaillées
- **Fiche complète** : Tous les champs
- **Mode édition** : Modification directe
- **Historique** : Suivi des changements
- **Commentaires** : Discussions sur l'enregistrement

#### Vues personnalisées
- **Filtres sauvegardés** : Critères prédéfinis
- **Colonnes sélectionnées** : Affichage personnalisé
- **Tri complexe** : Plusieurs critères
- **Groupement** : Regroupement par catégories

## 🔍 Fonctionnalités avancées

### Filtres et recherches

#### Filtres simples
```
🔍 Filtres disponibles :
├── 📝 Par texte : Recherche libre
├── 📅 Par date : Plage de dates
├── 👤 Par utilisateur : Assigné à
├── 🎯 Par statut : États multiples
└── 🔢 Par nombre : Min/Max
```

#### Filtres avancés
- **Combinaisons ET/OU** : Logique booléenne
- **Filtres imbriqués** : Conditions complexes
- **Filtres relationnels** : Sur tables liées
- **Filtres calculés** : Champs dérivés

#### Recherche globale
- **Full-text** : Dans tous les champs texte
- **Recherche floue** : Tolérance aux fautes
- **Historique** : Recherches récentes
- **Suggestions** : Auto-complétion

### Import/Export

#### Formats supportés
| Format | Import | Export | Usage |
|--------|--------|--------|--------|
| **CSV** | ✅ | ✅ | Échange de données |
| **Excel** | ✅ | ✅ | Analyses avancées |
| **JSON** | ✅ | ✅ | Intégrations API |
| **PDF** | ❌ | ✅ | Rapports imprimables |

#### Configuration d'import
1. **Mapping des colonnes** : Correspondance champs
2. **Validation** : Contrôle des données
3. **Gestion des erreurs** : Lignes rejetées
4. **Aperçu** : Vérification avant import

### API et intégrations

#### API REST
- **Endpoints automatiques** : Pour chaque table
- **Authentification** : Tokens sécurisés
- **Documentation** : Swagger/OpenAPI
- **Webhooks** : Notifications en temps réel

#### Intégrations natives
- **Zapier** : Automatisations
- **Microsoft Power BI** : Analyses
- **Google Sheets** : Synchronisation
- **Slack** : Notifications

## 📚 Exemples pratiques

### Exemple 1 : Gestion de projet agile

```
📋 Table "User Stories"
├── 📝 Titre (texte court, obligatoire)
├── 📄 Description (texte long)
├── 👤 Product Owner (liste : équipe)
├── 🎯 Priorité (liste : Haute/Moyenne/Basse)
├── 📊 Story Points (nombre : 1-21)
├── 🏷️ Epic (référence vers table "Epics")
├── ✅ Statut (liste : Backlog/Sprint/Done)
└── 📅 Sprint (référence vers table "Sprints")

Champs conditionnels :
├── Si "Statut" = "Sprint" → Afficher "Sprint assigné"
├── Si "Story Points" > 13 → Afficher "Justification complexité"
└── Si "Priorité" = "Haute" → Rendre obligatoire "Product Owner"
```

### Exemple 2 : CRM simple

```
📋 Table "Contacts"
├── 👤 Prénom (texte court, obligatoire)
├── 👤 Nom (texte court, obligatoire)  
├── 🏢 Entreprise (référence vers table "Entreprises")
├── 📧 Email (texte court, format email)
├── 📱 Téléphone (texte court)
├── 💼 Poste (texte court)
├── 🎯 Statut lead (liste : Prospect/Qualifié/Client)
├── 📅 Dernière interaction (date)
├── 📝 Notes (texte long)
└── ✅ Newsletter (oui/non)

Champs conditionnels :
├── Si "Statut lead" = "Client" → Afficher "Date signature"
├── Si "Newsletter" = Oui → Afficher "Préférences communication"
└── Si "Entreprise" sélectionnée → Pré-remplir "Secteur d'activité"
```

### Exemple 3 : Gestion d'inventaire

```
📋 Table "Produits"
├── 📦 Référence SKU (texte court, unique)
├── 📝 Nom produit (texte court, obligatoire)
├── 📄 Description (texte long)
├── 🏷️ Catégorie (liste déroulante)
├── 💰 Prix unitaire (décimal, obligatoire)
├── 📊 Stock actuel (nombre entier)
├── 📊 Stock minimum (nombre entier)
├── 📅 Date création (date, auto)
├── ✅ Actif (oui/non, défaut : oui)
└── 🏭 Fournisseur (référence vers table "Fournisseurs")

Champs conditionnels :
├── Si "Stock actuel" < "Stock minimum" → Alerte stock
├── Si "Catégorie" = "Périssable" → Afficher "Date expiration"
└── Si "Actif" = Non → Masquer dans les ventes
```

## 💡 Bonnes pratiques

### Conception de tables

#### Principes de base
1. **Une table, un objectif** : Focus sur un concept précis
2. **Noms explicites** : Éviter les abréviations
3. **Éviter la redondance** : Utiliser les références
4. **Prévoir l'évolution** : Flexibilité future

#### Structure recommandée
```
📋 Bonnes pratiques :
├── 🆔 Identifiant unique automatique
├── 📝 Champs métier (données utiles)
├── 📅 Timestamps (création, modification)
├── 👤 Traçabilité (créé par, modifié par)
└── 🔗 Relations (vers autres tables)
```

### Performance et optimisation

#### Recommandations
- **Limiter les champs** : Maximum 20-25 par table
- **Index intelligent** : Sur les champs de recherche fréquente
- **Archivage** : Déplacer les anciennes données
- **Pagination** : Limiter les résultats affichés

#### Surveillance
- **Temps de réponse** : < 2 secondes pour l'affichage
- **Utilisation mémoire** : Monitoring régulier
- **Croissance des données** : Projection de l'évolution

### Gouvernance des données

#### Droits d'accès
```
👥 Niveaux de permission :
├── 👁️ Lecture seule : Consultation
├── ✏️ Contributeur : Ajout/modification
├── 🗑️ Éditeur : Suppression
└── ⚙️ Administrateur : Configuration
```

#### Documentation
- **Description des tables** : Objectif et usage
- **Guide des champs** : Signification et format
- **Processus métier** : Workflows associés
- **Maintenance** : Procédures de nettoyage

---

## 🚀 Pour aller plus loin

### Fonctionnalités avancées
- [Champs calculés](Advanced-computed-fields.md)
- [Workflows automatisés](Automated-workflows.md)
- [Intégrations API](API-integrations.md)
- [Rapports personnalisés](Custom-reports.md)

### Cas d'usage sectoriels
- [Tables pour l'industrie](Industry-tables.md)
- [CRM et ventes](CRM-tables.md)
- [Gestion RH](HR-tables.md)
- [Logistique](Logistics-tables.md)

---

**Navigation rapide :**
- ← [Gestion des projets](Gestion-projets.md)
- → [Gestion des devis](Gestion-devis.md)
- ← [Guide de démarrage](Guide-demarrage.md)

---

*Dernière mise à jour : Juillet 2024*