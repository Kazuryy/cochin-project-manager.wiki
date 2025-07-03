# 🏛️ Architecture technique

Vue d'ensemble de l'architecture du Cochin Project Manager - structure, technologies, et patterns utilisés.

## 🎯 Vue d'ensemble

Le Cochin Project Manager suit une **architecture moderne en microservices** avec une séparation claire entre frontend et backend, orchestrée par Docker.

### Stack technologique

**Backend** :
- **Django 5.0+** - Framework web Python
- **Django REST Framework** - API REST
- **SQLite** - Base de données (PostgreSQL supporté)
- **Gunicorn** - Serveur WSGI
- **Celery** - Tâches asynchrones (optionnel)

**Frontend** :
- **React 18+** - Interface utilisateur
- **Vite** - Build tool et dev server
- **TailwindCSS + DaisyUI** - Styling
- **React Router** - Navigation

**Infrastructure** :
- **Docker + Docker Compose** - Conteneurisation
- **Nginx** - Reverse proxy et serveur statique
- **GitHub Actions** - CI/CD

---

## 🏗️ Architecture générale

```mermaid
graph TB
    User[👤 Utilisateur] --> Nginx[🌐 Nginx Reverse Proxy]
    
    Nginx --> Frontend[⚛️ Frontend React]
    Nginx --> Backend[🐍 Backend Django]
    
    Frontend --> API[🔌 API REST]
    API --> Database[(🗄️ SQLite/PostgreSQL)]
    
    Backend --> Storage[📁 File Storage]
    Backend --> Backup[💾 Backup System]
    
    subgraph "🐳 Docker Environment"
        Frontend
        Backend
        Database
        Storage
        Backup
    end
```

---

## 🎛️ Architecture des services

### Frontend (React)

```
frontend/
├── src/
│   ├── components/          # Composants réutilisables
│   │   ├── auth/           # Authentification
│   │   ├── tables/         # Tables dynamiques
│   │   ├── devis/          # Gestion devis
│   │   ├── pdf/            # Gestion PDF
│   │   └── ui/             # Composants UI de base
│   ├── pages/              # Pages principales
│   ├── hooks/              # Hooks React personnalisés
│   ├── services/           # Services API
│   └── contexts/           # Contextes React
```

#### Patterns Frontend

**Hooks personnalisés** :
- `useAuth()` - Gestion authentification
- `useToast()` - Notifications
- `useAdvancedFilters()` - Filtres complexes
- `useDynamicTables()` - Tables dynamiques

**Services API** :
- Couche d'abstraction pour les appels API
- Gestion centralisée des erreurs
- Cache et optimisations

### Backend (Django)

```
backend/
├── app/                    # Configuration Django
├── authentication/        # Module auth JWT
├── database/              # Tables dynamiques
├── backup_manager/        # Système sauvegarde
├── conditional_fields/    # Champs conditionnels
├── services/              # Services métier
└── static/               # Fichiers statiques
```

#### Modules principaux

**Authentication** :
- JWT + Sessions Django
- Permissions granulaires
- API d'authentification

**Database (Tables dynamiques)** :
- Modèles EAV (Entity-Attribute-Value)
- API CRUD générique
- Système de permissions

**Backup Manager** :
- Sauvegardes automatiques
- Chiffrement AES-256
- Rotation et nettoyage

---

## 🗄️ Modèle de données

### Schema principal

```mermaid
erDiagram
    User ||--o{ DynamicRecord : creates
    DynamicTable ||--o{ DynamicField : has
    DynamicTable ||--o{ DynamicRecord : contains
    DynamicRecord ||--o{ DynamicValue : has
    DynamicField ||--o{ DynamicValue : defines
    DynamicRecord ||--o{ ProjectPdfFile : has
    
    User {
        int id PK
        string username
        string email
        boolean is_staff
        boolean is_active
    }
    
    DynamicTable {
        int id PK
        string name
        string slug
        string description
        json permissions
    }
    
    DynamicField {
        int id PK
        int table_id FK
        string name
        string field_type
        json options
        json conditions
    }
    
    DynamicRecord {
        int id PK
        int table_id FK
        int created_by FK
        datetime created_at
        datetime updated_at
    }
    
    DynamicValue {
        int id PK
        int record_id FK
        int field_id FK
        text value
    }
```

### Modèle EAV (Entity-Attribute-Value)

Le système utilise un **modèle EAV flexible** permettant de créer des structures de données dynamiques :

```python
# Exemple : Projet avec champs dynamiques
{
    "record_id": 1,
    "table": "projets",
    "values": [
        {"field": "nom", "value": "Site E-commerce"},
        {"field": "budget", "value": "15000"},
        {"field": "statut", "value": "en_cours"},
        {"field": "date_debut", "value": "2025-01-15"}
    ]
}
```

---

## 🔌 API Architecture

### Structure RESTful

```
/api/
├── auth/                   # Authentification
│   ├── login/
│   ├── logout/
│   ├── check/
│   └── refresh/
├── database/               # Tables dynamiques
│   ├── tables/
│   ├── fields/
│   ├── records/
│   └── values/
├── backup/                 # Sauvegardes
└── admin/                 # Administration
```

### Patterns API

**Authentification** :
- JWT pour API mobile/externe
- Sessions Django pour webapp
- Middleware d'authentification unifié

**Pagination** :
```json
{
    "count": 150,
    "next": "/api/records/?page=2",
    "previous": null,
    "results": [...]
}
```

**Filtrage avancé** :
```
GET /api/records/?filters={"nom__icontains":"test","budget__gte":1000}
```

**Réponses standardisées** :
```json
{
    "success": true,
    "data": {...},
    "message": "Opération réussie",
    "errors": null
}
```

---

## 📊 Gestion des champs conditionnels

### Engine de conditions

Le système supporte des **champs conditionnels complexes** :

```json
{
    "field_name": "date_fin",
    "condition": {
        "field": "statut",
        "operator": "equals",
        "value": "actif",
        "logic": "AND"
    },
    "nested_conditions": [
        {
            "field": "type",
            "operator": "in",
            "value": ["projet", "devis"]
        }
    ]
}
```

### Moteur d'évaluation

```python
class ConditionalFieldEngine:
    def evaluate_condition(self, condition, record_data):
        """Évalue si une condition est remplie"""
        
    def get_visible_fields(self, table, record_data):
        """Retourne les champs visibles selon les conditions"""
        
    def validate_required_fields(self, table, data):
        """Valide les champs obligatoires conditionnels"""
```

---

## 🔐 Sécurité

### Architecture de sécurité

**Authentification multi-niveaux** :
1. **Session Django** pour webapp
2. **JWT tokens** pour API
3. **Permissions granulaires** par table/action

**Protection CSRF** :
- Tokens CSRF automatiques
- Headers sécurisés
- Validation côté serveur

**Validation des données** :
```python
class DynamicRecordSerializer(serializers.ModelSerializer):
    def validate(self, data):
        # Validation des champs conditionnels
        # Validation des permissions
        # Validation métier
        return data
```

**Chiffrement** :
- Sauvegardes chiffrées AES-256
- Secrets en variables d'environnement
- Communications HTTPS

---

## 🚀 Performance et scalabilité

### Optimisations actuelles

**Base de données** :
- Index sur champs fréquents
- Requêtes optimisées avec `select_related`
- Pagination efficace

**Cache** :
- Cache Redis (optionnel)
- Cache Django pour sessions
- Cache navigateur pour assets

**Frontend** :
- Code splitting automatique (Vite)
- Lazy loading des composants
- Optimisation des bundles

### Scalabilité horizontale

**Options d'extension** :
```yaml
# docker-compose.scale.yml
services:
  backend:
    deploy:
      replicas: 3
  
  redis:
    image: redis:7-alpine
    
  postgres:
    image: postgres:15
```

**Load balancing** :
```nginx
upstream backend {
    server backend1:8000;
    server backend2:8000;
    server backend3:8000;
}
```

---

## 🔧 DevOps et déploiement

### Pipeline CI/CD

```yaml
# .github/workflows/ci-cd.yml
Build → Test → Security Scan → Deploy
  ↓       ↓         ↓           ↓
Docker  Unit     OWASP       Production
Images  Tests    ZAP         Deployment
```

### Monitoring

**Métriques collectées** :
- Performance applicative
- Utilisation ressources
- Logs structurés
- Erreurs et exceptions

**Outils recommandés** :
- **Prometheus** + **Grafana** : Métriques
- **ELK Stack** : Logs centralisés
- **Sentry** : Tracking d'erreurs

---

## 🔮 Architecture future

### Évolutions prévues

**Microservices** :
- Séparation service de backup
- Service de notifications dédié
- Service de génération de rapports

**Event-driven architecture** :
```python
# Événements système
UserCreated → SendWelcomeEmail
RecordUpdated → UpdateCache
BackupCompleted → NotifyAdmin
```

**GraphQL API** :
- Alternative à REST pour requêtes complexes
- Réduction du sur-fetch
- Schema typé automatique

---

## 📚 Ressources techniques

### Standards suivis

- **REST API Design** : Conventions RESTful
- **12-Factor App** : Méthodologie cloud-native
- **Clean Architecture** : Séparation des responsabilités
- **SOLID Principles** : Design patterns objet

### Documentation développeur

- **[API Documentation](API-Documentation)** : Endpoints détaillés
- **[Base de données](Base-de-donnees)** : Schémas et migrations
- **[Frontend React](Frontend-React)** : Composants et hooks

---

**🎯 Vision :** Une architecture moderne, maintenable et scalable qui s'adapte aux besoins futurs tout en restant simple à déployer et gérer.

**🔧 Contribution :** Consultez le [Guide de contribution](Guide-de-contribution) pour participer au développement de l'architecture.