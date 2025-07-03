# 🛠️ Guide d'administration

Guide complet pour les administrateurs du Cochin Project Manager - configuration, gestion des utilisateurs, maintenance et optimisation.

## 🎯 Responsabilités de l'administrateur

En tant qu'administrateur, vous êtes responsable de :
- **👥 Gestion des utilisateurs** et permissions
- **⚙️ Configuration système** et paramètres
- **💾 Sauvegardes** et restauration
- **🔧 Maintenance** et monitoring
- **🔒 Sécurité** de l'application

---

## 🚀 Premier démarrage

### Accès administrateur

1. **Connectez-vous avec votre compte superutilisateur**
2. **Accédez à l'interface d'administration** : http://localhost:8000/admin
3. **Configurez les paramètres de base**

### Configuration initiale

#### 1. Paramètres Django Admin

```python
# Via l'interface admin Django
Site administration > Sites > example.com
- Domain name: votre-domaine.com
- Display name: Cochin Project Manager
```

#### 2. Variables d'environnement

Créez/modifiez le fichier `.env` :

```env
# Production settings
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1,votre-domaine.com

# Sécurité
SECRET_KEY=génére-une-clé-secrète-longue-et-aléatoire

# Base de données (optionnel, SQLite par défaut)
DATABASE_URL=sqlite:///data/db/cochin.db

# Email notifications (optionnel)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=admin@votre-domaine.com
EMAIL_HOST_PASSWORD=votre-mot-de-passe-app

# Discord notifications (optionnel)
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...
```

#### 3. Redémarrer l'application

```bash
# Avec Docker
./docker-helper.sh restart

# Ou manuellement
docker-compose down && docker-compose up -d
```

---

## 👥 Gestion des utilisateurs

### Créer un utilisateur

#### Via l'interface Django Admin

1. **Administration > Utilisateurs > Ajouter**
2. **Remplissez les informations** :
   - Nom d'utilisateur (obligatoire)
   - Email
   - Prénom/Nom
   - Mot de passe
3. **Définissez les permissions** :
   - **Actif** : utilisateur peut se connecter
   - **Staff** : accès à l'admin Django
   - **Superuser** : tous les droits

#### Via la ligne de commande

```bash
# Créer un superutilisateur
./docker-helper.sh exec backend python manage.py createsuperuser

# Créer un utilisateur standard
./docker-helper.sh exec backend python manage.py shell
>>> from django.contrib.auth.models import User
>>> user = User.objects.create_user('username', 'email@example.com', 'password')
>>> user.first_name = 'Prénom'
>>> user.last_name = 'Nom'
>>> user.save()
```

### Gérer les permissions

#### Groupes d'utilisateurs

Créez des groupes pour organiser les permissions :

1. **Administration > Groupes > Ajouter**
2. **Nommez le groupe** (ex: "Managers", "Utilisateurs")
3. **Sélectionnez les permissions** appropriées
4. **Assignez les utilisateurs** aux groupes

#### Permissions recommandées

**Groupe "Managers"** :
- Toutes les permissions sur les tables dynamiques
- Lecture/écriture sur les projets
- Gestion des utilisateurs de leur équipe

**Groupe "Utilisateurs"** :
- Lecture/écriture sur leurs projets
- Création/modification d'enregistrements
- Upload de documents PDF

### Réinitialiser un mot de passe

```bash
# Via la ligne de commande
./docker-helper.sh exec backend python manage.py changepassword username

# Via l'interface admin
Administration > Utilisateurs > [Utilisateur] > Changer le mot de passe
```

---

## 📊 Gestion des tables dynamiques

### Créer une nouvelle table

1. **Administration > Tables dynamiques > Ajouter**
2. **Configurez la table** :
   - **Nom** : nom affiché
   - **Nom technique** : slug pour l'API
   - **Description** : explication de l'usage
   - **Permissions** : qui peut y accéder

### Gérer les champs

#### Types de champs disponibles

- **Texte** : texte court ou long
- **Nombre** : entiers ou décimaux
- **Date** : date seule ou date/heure
- **Booléen** : vrai/faux, oui/non
- **Sélection** : liste de choix prédéfinis
- **Fichier** : upload de documents

#### Champs conditionnels

Configurez des **champs qui apparaissent selon d'autres valeurs** :

```json
{
  "condition_field": "statut",
  "condition_value": "actif",
  "condition_operator": "equals"
}
```

### Exemple de configuration

**Table "Équipements"** :
```
Champs :
- nom (texte, obligatoire)
- type (sélection: ["Ordinateur", "Téléphone", "Tablette"])
- prix (nombre, décimal)
- date_achat (date)
- en_service (booléen)
- garantie_fin (date, conditionnel si en_service=true)
```

---

## 💾 Système de sauvegarde

### Configuration des sauvegardes

#### Fréquences disponibles

- **Quotidienne** : 4h du matin
- **Hebdomadaire** : Dimanche 5h
- **Mensuelle** : 1er du mois 6h

#### Via l'interface admin

1. **Administration > Backup Manager > Configurations**
2. **Créez une configuration** :
   - **Type** : Complète ou Incrementale
   - **Fréquence** : Quotidienne/Hebdomadaire/Mensuelle
   - **Rétention** : Nombre de sauvegardes à conserver
   - **Chiffrement** : Activé (recommandé)

#### Commandes manuelles

```bash
# Sauvegarde manuelle complète
./docker-helper.sh exec backend python manage.py run_backup --frequency=manual

# Vérifier l'état du système de sauvegarde
./docker-helper.sh exec backend python manage.py check_backup_system

# Nettoyer les anciennes sauvegardes
./docker-helper.sh exec backend python manage.py cleanup_external_uploads
```

### Restauration

#### Lister les sauvegardes

```bash
./docker-helper.sh exec backend python manage.py list_backups
```

#### Restaurer une sauvegarde

```bash
# ATTENTION: Opération critique, testez d'abord
./docker-helper.sh exec backend python manage.py restore_backup --backup-id=ID_BACKUP
```

---

## 🔧 Maintenance

### Tâches automatiques (Cron)

Le système exécute automatiquement :

```bash
# Vérification des notifications devis (8h quotidien)
0 8 * * * check_devis_notifications

# Sauvegarde quotidienne (4h)
0 4 * * * run_backup --frequency=daily

# Nettoyage des fichiers temporaires (2h)
0 2 * * * cleanup_temp_files --auto

# Nettoyage des logs (3h quotidien)
0 3 * * * cleanup_logs --compress-days=7

# Réparation des chemins de sauvegarde (3h dimanche)
0 3 * * 0 rebuild_backup_paths --force
```

### Maintenance manuelle

#### Nettoyage du système

```bash
# Nettoyer les fichiers temporaires
./docker-helper.sh exec backend python manage.py cleanup_temp_files --age-hours=24

# Nettoyer les opérations bloquées
./docker-helper.sh exec backend python manage.py cleanup_stuck_operations --hours=6

# Compresser les anciens logs
./docker-helper.sh exec backend python manage.py cleanup_logs --compress-days=7
```

#### Optimisation de la base de données

```bash
# Analyser et optimiser la base SQLite
./docker-helper.sh exec backend python manage.py dbshell
sqlite> VACUUM;
sqlite> ANALYZE;
sqlite> .quit
```

### Monitoring

#### Vérifier l'état du système

```bash
# Status général
./docker-helper.sh status

# Logs en temps réel
./docker-helper.sh logs -f

# Espace disque
./docker-helper.sh exec backend df -h

# Processus actifs
./docker-helper.sh exec backend ps aux
```

#### Métriques importantes

Surveillez :
- **Espace disque** : volumes Docker
- **Mémoire** : utilisation containers
- **CPU** : charge système
- **Logs d'erreur** : problèmes récurrents

---

## 🔒 Sécurité

### Configuration SSL/HTTPS

#### Avec Certbot (recommandé)

```bash
# Installation sur le serveur
sudo apt install certbot python3-certbot-nginx

# Obtenir un certificat
sudo certbot --nginx -d votre-domaine.com

# Renouvellement automatique
sudo crontab -e
0 12 * * * /usr/bin/certbot renew --quiet
```

#### Configuration manuelle

Modifiez `docker/config/nginx.conf` :

```nginx
server {
    listen 443 ssl http2;
    server_name votre-domaine.com;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    # Configuration SSL moderne
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512;
}
```

### Pare-feu et accès

```bash
# UFW (Ubuntu)
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# Fail2ban pour protection SSH
sudo apt install fail2ban
```

### Audit de sécurité

```bash
# Vérifier les dépendances Python
./docker-helper.sh exec backend pip audit

# Scanner les vulnérabilités
./scripts/check_security_vulnerabilities.sh
```

---

## 📈 Optimisation des performances

### Configuration base de données

Pour une charge importante, considérez PostgreSQL :

```yaml
# docker-compose.prod.yml
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: cochin
      POSTGRES_USER: cochin
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
```

### Cache et optimisations

```python
# settings.py pour production
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.redis.RedisCache',
        'LOCATION': 'redis://redis:6379/1',
    }
}

# Sessions en cache
SESSION_ENGINE = 'django.contrib.sessions.backends.cache'
```

### Limite de ressources

```yaml
# docker-compose.yml
services:
  backend:
    deploy:
      resources:
        limits:
          memory: 1G
          cpus: '0.5'
```

---

## 📊 Rapports et analytics

### Métriques système

#### Via Django Admin

- **Nombre d'utilisateurs actifs**
- **Projets créés par mois**
- **Utilisation stockage**
- **Erreurs récentes**

#### Commandes de reporting

```bash
# Statistiques d'utilisation
./docker-helper.sh exec backend python manage.py stats_report

# Rapport de santé système
./docker-helper.sh exec backend python manage.py health_check
```

### Logs structurés

Les logs sont organisés dans `./data/logs/` :
- `django.log` : Application Django
- `nginx.log` : Serveur web
- `backup.log` : Système de sauvegarde
- `cron.log` : Tâches automatiques

---

## 🆘 Dépannage avancé

### Problèmes de démarrage

```bash
# Vérifier la configuration
./docker-helper.sh config

# Rebuilder complètement
docker system prune -a
./docker-helper.sh dev --build

# Logs détaillés
./docker-helper.sh logs --tail=100
```

### Migration de données

```bash
# Sauvegarder avant migration
./docker-helper.sh exec backend python manage.py dumpdata > backup.json

# Appliquer nouvelles migrations
./docker-helper.sh exec backend python manage.py migrate

# En cas de problème, restaurer
./docker-helper.sh exec backend python manage.py loaddata backup.json
```

### Performance lente

1. **Vérifiez l'espace disque** : `df -h`
2. **Analysez les logs** pour les erreurs
3. **Optimisez la base** : `VACUUM`
4. **Redémarrez les services**

---

## 📚 Ressources pour administrateurs

### Documentation technique

- **[Architecture](Architecture)** : Structure du système
- **[API Documentation](API-Documentation)** : Endpoints admin
- **[Base de données](Base-de-donnees)** : Schéma détaillé

### Outils recommandés

- **Portainer** : Interface Docker web
- **Grafana** : Monitoring avancé  
- **Sentry** : Tracking d'erreurs
- **GitLab CI/CD** : Déploiement automatisé

---

**🎯 Mission :** En tant qu'administrateur, votre rôle est crucial pour maintenir un système stable, sécurisé et performant pour tous les utilisateurs.

**📞 Support :** Pour les questions techniques avancées, consultez les [Issues GitHub](https://github.com/votre-username/cochin-project-manager/issues) ou la communauté.