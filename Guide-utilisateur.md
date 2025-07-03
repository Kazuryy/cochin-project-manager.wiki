# 👤 Guide utilisateur

Guide complet pour utiliser le Cochin Project Manager - de vos premiers pas à la maîtrise complète de l'application.

## 🚀 Premiers pas

### Se connecter à l'application

1. **Accédez à l'application** : http://localhost:1337
2. **Saisissez vos identifiants** fournis par votre administrateur
3. **Cliquez sur "Se connecter"**

### Interface principale

Une fois connecté, vous arrivez sur le **tableau de bord** qui affiche :
- 📊 **Vue d'ensemble** de vos projets
- 📈 **Statistiques** récentes
- 🔔 **Notifications** importantes
- 🚀 **Actions rapides**

---

## 📋 Gestion des projets

### Créer un nouveau projet

1. **Cliquez sur "Créer un projet"** depuis le tableau de bord
2. **Remplissez les informations** :
   - **Nom du projet** (obligatoire)
   - **Description**
   - **Date de début/fin**
   - **Statut initial**
3. **Sauvegardez** pour créer le projet

### Consulter un projet

- **Depuis le tableau de bord** : cliquez sur le nom du projet
- **Navigation** : utilisez le menu latéral pour parcourir vos projets

### Modifier un projet

1. **Accédez au projet** à modifier
2. **Cliquez sur "Modifier"** (icône crayon)
3. **Modifiez les informations** souhaitées
4. **Sauvegardez** les changements

---

## 📊 Tables dynamiques

Les tables dynamiques vous permettent de créer des structures de données personnalisées selon vos besoins.

### Comprendre les tables

Chaque projet peut contenir plusieurs **tables dynamiques** :
- **Projets** : table principale contenant vos projets
- **Devis** : gestion des devis et facturations
- **Tâches** : suivi des tâches et sous-tâches
- **Contacts** : gestion des clients et fournisseurs
- **Équipements** : inventaire des ressources

### Naviguer dans une table

1. **Sélectionnez une table** dans le menu latéral
2. **Consultez les enregistrements** dans la vue liste
3. **Utilisez les filtres** pour affiner la recherche
4. **Triez les colonnes** en cliquant sur les en-têtes

### Créer un enregistrement

1. **Cliquez sur "Ajouter"** dans la table souhaitée
2. **Remplissez le formulaire** :
   - Champs **obligatoires** marqués d'un astérisque (*)
   - **Champs conditionnels** qui apparaissent selon vos choix
3. **Sauvegardez** l'enregistrement

### Modifier un enregistrement

1. **Cliquez sur l'icône "Modifier"** (crayon) de la ligne
2. **Modifiez les données** dans le formulaire
3. **Sauvegardez** les modifications

### Supprimer un enregistrement

1. **Cliquez sur l'icône "Supprimer"** (poubelle)
2. **Confirmez la suppression** dans la popup
3. L'enregistrement est **définitivement supprimé**

---

## 🔍 Filtres et recherche

### Filtres rapides

Utilisez les **filtres en haut de chaque table** pour :
- **Recherche textuelle** : tapez dans la barre de recherche
- **Filtres par statut** : sélectionnez un statut spécifique
- **Filtres par date** : choisissez une période

### Filtres avancés

1. **Cliquez sur "Filtres avancés"**
2. **Ajoutez des critères** :
   - **Champs texte** : contient, commence par, égal à
   - **Champs numériques** : égal, supérieur, inférieur, entre
   - **Champs dates** : avant, après, entre deux dates
   - **Champs booléens** : oui/non, activé/désactivé
3. **Combinez plusieurs critères** avec ET/OU
4. **Appliquez les filtres**

### Sauvegarder des filtres

- **Créez des filtres personnalisés** que vous utilisez souvent
- **Nommez vos filtres** pour les retrouver facilement
- **Partagez vos filtres** avec votre équipe

---

## 💰 Système de devis

### Créer un devis

1. **Accédez à un projet**
2. **Cliquez sur "Ajouter un devis"**
3. **Remplissez les informations** :
   - **Numéro de devis** (obligatoire)
   - **Montant** en euros
   - **Statut** : OFF/ON
   - **Dates** (si activé)
   - **Agent responsable** (si activé)

### États d'un devis

- **🔴 OFF** : Devis inactif ou en attente
- **🟡 À venir** : Devis activé, dates futures
- **🔵 En cours** : Devis en cours d'exécution
- **🟢 Terminé** : Devis finalisé

### Suivi des devis

- **Barre de progression** : visualisation de l'avancement
- **Indicateurs colorés** : statut en un coup d'œil
- **Dates clés** : début, fin, échéances
- **Montants** : suivi financier

---

## 📄 Gestion des documents PDF

### Uploader un document

1. **Accédez à la section "Documents PDF"** d'un projet
2. **Cliquez sur "Ajouter un PDF"**
3. **Sélectionnez votre fichier** (.pdf uniquement)
4. **Donnez un nom d'affichage** explicite
5. **Ajoutez une description** (optionnel)
6. **Uploadez le document**

### Consulter un document

- **Cliquez sur l'icône "Visualiser"** (œil)
- Le document s'ouvre dans un **nouvel onglet**
- **Téléchargez** si nécessaire avec l'icône de téléchargement

### Organiser les documents

- **Nommage cohérent** : utilisez des noms explicites
- **Descriptions détaillées** : facilitent la recherche
- **Tri par date** : documents récents en premier

---

## 🎨 Personnalisation

### Thème et apparence

- **Mode sombre/clair** : basculez selon vos préférences
- **Taille du texte** : ajustez pour votre confort
- **Couleurs** : thème adaptatif selon votre système

### Préférences utilisateur

1. **Cliquez sur votre avatar** en haut à droite
2. **Accédez aux "Paramètres"**
3. **Configurez** :
   - **Langue** d'interface
   - **Format de date**
   - **Notifications**
   - **Préférences d'affichage**

---

## 📊 Export et rapports

### Exporter des données

1. **Sélectionnez une table** ou des enregistrements
2. **Cliquez sur "Exporter"**
3. **Choisissez le format** :
   - **CSV** : pour Excel, Google Sheets
   - **PDF** : pour impression ou archivage
   - **JSON** : pour intégrations techniques

### Rapports automatiques

- **Tableau de bord** : métriques en temps réel
- **Rapports de devis** : suivi financier
- **Rapports d'activité** : évolution des projets

---

## 🔔 Notifications

### Types de notifications

- **🟢 Succès** : actions réussies
- **🟡 Avertissement** : points d'attention
- **🔴 Erreur** : problèmes à résoudre
- **ℹ️ Information** : messages informatifs

### Notifications Discord (si configuré)

Le système peut envoyer des notifications Discord pour :
- **Nouveaux devis** créés
- **Changements de statut** importants
- **Échéances** approchantes

---

## 🚨 En cas de problème

### Problèmes courants

**"Session expirée"** :
- Reconnectez-vous à l'application
- Contactez l'administrateur si le problème persiste

**"Erreur de sauvegarde"** :
- Vérifiez votre connexion internet
- Vérifiez que tous les champs obligatoires sont remplis
- Rechargez la page si nécessaire

**"Fichier non supporté"** :
- Vérifiez que votre fichier est au format PDF
- Vérifiez la taille (maximum 10MB)

### Obtenir de l'aide

1. **Consultez la [FAQ](FAQ)** pour les questions fréquentes
2. **Contactez votre administrateur** pour les problèmes urgents
3. **Reportez les bugs** sur [GitHub Issues](https://github.com/votre-username/cochin-project-manager/issues)

---

## 💡 Conseils et bonnes pratiques

### Organisation des projets

- **Nommage cohérent** : utilisez une convention claire
- **Descriptions détaillées** : facilitent la recherche
- **Mise à jour régulière** : gardez les informations à jour

### Utilisation des devis

- **Numérotation logique** : ex. DEV-2025-001
- **Suivi régulier** : mettez à jour les statuts
- **Documentation** : ajoutez des notes importantes

### Gestion des documents

- **Organisation claire** : classez par type/projet
- **Noms explicites** : évitez les noms génériques
- **Sauvegarde locale** : gardez des copies importantes

---

**🎯 Objectif :** Ce guide vous donne les bases pour être productif avec le Cochin Project Manager. Explorez les fonctionnalités à votre rythme !

**📚 Ressources complémentaires :**
- **[Administration](Administration)** : pour les administrateurs
- **[FAQ](FAQ)** : questions fréquentes
- **[Problèmes courants](Problemes-courants)** : dépannage