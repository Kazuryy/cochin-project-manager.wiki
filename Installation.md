# 📦 Installation du Cochin Project Manager

Guide complet d'installation du Cochin Project Manager avec différentes méthodes selon vos besoins.

## 🎯 Méthodes d'installation

- **🐳 [Docker (Recommandée)](#-docker-recommandée)** - Installation rapide et isolée
- **🔧 [Installation manuelle](#-installation-manuelle)** - Pour le développement
- **☁️ [Déploiement production](#️-déploiement-production)** - Configuration serveur

---

## 🐳 Docker (Recommandée)

### Prérequis

- **Docker** 20.0+ et **Docker Compose** 2.0+
- **Git** pour cloner le projet
- **4GB RAM minimum** (8GB recommandés)
- **10GB d'espace disque**

### 🚀 Installation rapide

```bash
# 1. Cloner le projet
git clone https://github.com/votre-username/cochin-project-manager.git
cd cochin-project-manager

# 2. Lancer avec le script helper (recommandé)
./docker-helper.sh dev

# Ou avec docker-compose classique
docker-compose -f docker/compose/docker-compose.local.yml up --build
```

### 🎛️ Options de démarrage

```bash
# Développement local (port 1337)
./docker-helper.sh dev

# Production avec images (port 80)
./docker-helper.sh prod

# Déploiement minimal
./docker-helper.sh minimal

# Arrêter tous les conteneurs
./docker-helper.sh stop

# Voir les logs en temps réel
./docker-helper.sh logs -f
```

### 🌐 Accès à l'application

Une fois démarré :
- **Frontend** : http://localhost:1337
- **API Backend** : http://localhost:8000
- **Base de données** : SQLite (dans `./data/db/`)

### ⚙️ Premier démarrage

1. **Créer un superutilisateur** :
```bash
./docker-helper.sh exec backend python manage.py createsuperuser
```

2. **Accéder à l'admin Django** : http://localhost:8000/admin

3. **Se connecter au frontend** : http://localhost:1337

---

## 🔧 Installation manuelle

Pour le développement ou si vous préférez ne pas utiliser Docker.

### Prérequis

- **Python 3.11+** avec pip
- **Node.js 18+** avec npm
- **Git**

### 🐍 Backend Django

```bash
# 1. Cloner et préparer l'environnement
git clone https://github.com/votre-username/cochin-project-manager.git
cd cochin-project-manager

# 2. Créer un environnement virtuel Python
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# ou sur Windows: venv\Scripts\activate

# 3. Installer les dépendances Python
cd backend
pip install -r requirements.txt

# 4. Préparer la base de données
python manage.py migrate
python manage.py createsuperuser
python manage.py collectstatic --noinput

# 5. Démarrer le serveur Django
python manage.py runserver 0.0.0.0:8000
```

### ⚛️ Frontend React

```bash
# Dans un nouveau terminal
cd frontend

# 1. Installer les dépendances Node.js
npm install

# 2. Démarrer le serveur de développement
npm run dev
```

### 🌐 Accès (installation manuelle)

- **Frontend** : http://localhost:5173 (Vite dev server)
- **Backend** : http://localhost:8000

---

## ☁️ Déploiement production

### 🐳 Docker Production

```bash
# 1. Préparer les variables d'environnement
cp .env.example .env
# Éditer .env avec vos paramètres de production

# 2. Build et déployer
./docker-helper.sh prod

# Ou manuellement
docker-compose -f docker/compose/docker-compose.prod.yml up -d
```

### 🌐 Serveur dédié

Pour un déploiement sur serveur Linux :

```bash
# 1. Prérequis serveur
sudo apt update
sudo apt install -y docker.io docker-compose-plugin nginx certbot

# 2. Configuration SSL (optionnel)
sudo certbot --nginx -d votre-domaine.com

# 3. Déploiement
git clone https://github.com/votre-username/cochin-project-manager.git
cd cochin-project-manager
./docker/scripts/deploy-prod.sh
```

---

## 🔧 Configuration

### Variables d'environnement

Créez un fichier `.env` à la racine :

```env
# Base de données
DATABASE_URL=sqlite:///data/db/cochin.db

# Sécurité Django
SECRET_KEY=votre-clé-secrète-très-longue-et-aléatoire
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1,votre-domaine.com

# Notifications Discord (optionnel)
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...

# Email (optionnel)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=votre-email@gmail.com
EMAIL_HOST_PASSWORD=votre-mot-de-passe
```

### Volumes Docker

Les données sont persistées dans :
- `./data/db/` - Base de données SQLite
- `./data/media/` - Fichiers uploadés
- `./data/backups/` - Sauvegardes automatiques
- `./data/logs/` - Logs de l'application

---

## ✅ Vérification de l'installation

### Tests de fonctionnement

```bash
# Vérifier que les services répondent
curl http://localhost:1337  # Frontend
curl http://localhost:8000/api/auth/check/  # Backend

# Vérifier les logs
./docker-helper.sh logs backend
./docker-helper.sh logs frontend
```

### Points de contrôle

- [ ] ✅ Frontend accessible sur http://localhost:1337
- [ ] ✅ Backend API répond sur http://localhost:8000
- [ ] ✅ Page de connexion s'affiche
- [ ] ✅ Connexion admin fonctionne
- [ ] ✅ Création d'un projet test
- [ ] ✅ Upload d'un fichier PDF

---

## 🛠️ Dépannage installation

### Problèmes courants

**Port déjà utilisé** :
```bash
# Changer les ports dans docker-compose.yml
# ou arrêter les services conflictuels
sudo lsof -i :1337
sudo lsof -i :8000
```

**Erreurs de permissions** :
```bash
# Réparer les permissions des volumes
sudo chown -R $USER:$USER ./data
```

**Problèmes de build Docker** :
```bash
# Nettoyer et rebuilder
docker system prune -a
./docker-helper.sh dev --build
```

### Logs de débogage

```bash
# Logs détaillés
./docker-helper.sh logs -f

# Logs spécifiques
./docker-helper.sh logs backend
./docker-helper.sh logs frontend
./docker-helper.sh logs nginx
```

---

## 📚 Prochaines étapes

Après l'installation réussie :

1. 📖 Consultez le **[Guide utilisateur](Guide-utilisateur)** pour vos premiers pas
2. 🛠️ Configurez l'**[Administration](Administration)** pour la gestion
3. 🔒 Mettez en place les **[Sauvegardes](Sauvegarde-Restauration)**

---

**💡 Conseil :** Pour une installation production, utilisez toujours Docker avec des volumes persistants et une configuration SSL.

**❓ Problème d'installation ?** Consultez les **[Problèmes courants](Problemes-courants)** ou créez une [issue GitHub](https://github.com/votre-username/cochin-project-manager/issues). 