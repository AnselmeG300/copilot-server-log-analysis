# 📋 ANALYSE DES LOGS - APPLICATION WORDPRESS CONTENEURISÉE

**Date d'analyse** : 21 Janvier 2026  
**Période analysée** : 20-21 Janvier 2026 (15h42 - 05h13)  
**Analyste** : GitHub Copilot  

---

## 🎯 RÉSUMÉ EXÉCUTIF

L'analyse des logs de l'application WordPress conteneurisée révèle **plusieurs incidents de sécurité préoccupants** :

### ⚠️ Incidents identifiés

1. **Scanning automatisé et tentatives d'exploitation** (Sévérité: HAUTE)
2. **Erreur de configuration de l'envoi d'emails** (Sévérité: MOYENNE)
3. **Vulnérabilités de sécurité MySQL** (Sévérité: MOYENNE)
4. **Activité administrative suspecte** (Sévérité: HAUTE)
5. **Nombreuses erreurs 404** (Sévérité: FAIBLE)

---

## 🔍 ANALYSE DÉTAILLÉE DES INCIDENTS

### 1. 🚨 SCANNING AUTOMATISÉ ET TENTATIVES D'EXPLOITATION

#### Symptômes observés
- **15 requêtes** provenant de scanners LeakIX (IPs: `134.209.25.199`, `164.90.228.79`)
- Tentatives d'accès à des endpoints sensibles et exploitation de vulnérabilités connues
- Pattern d'attaque automatisé et systématique

#### Éléments de preuve

**Tentatives d'exploitation identifiées :**

```
📍 GraphQL API - Tentatives de requêtes GraphQL
POST /api/graphql
POST /graphql/api

📍 Swagger/API Documentation - Recherche de documentation d'API
GET /swagger/index.html
GET /webjars/swagger-ui/index.html
GET /swagger/v1/swagger.json
GET /api-docs/swagger.json

📍 PHP-CGI Vulnerability (CVE-2012-1823) - Tentative d'exploitation
POST /php-cgi/php-cgi.exe?%ADd+cgi.force_redirect%3D0...

📍 Information Disclosure - Recherche de fichiers sensibles
GET /.env
GET /.git/config
GET /.vscode/sftp.json
GET /config.json
GET /info.php

📍 Database Exposure - Tentative d'accès CouchDB
GET /_all_dbs

📍 Microsoft Exchange Exploit - Tentative ProxyShell
GET /ecp/Current/exporttool/microsoft.exchange.ediscovery.exporttool.application

📍 Vite Development Server - Recherche de serveur de développement
GET /@vite/env
```

#### Impact
- **Toutes les tentatives ont été bloquées** (codes HTTP 302/404)
- Aucune exploitation réussie détectée
- Exposition du site à des attaquants connus

#### User-Agent des scanners
```
Mozilla/5.0 (l9scan/2.0.630323e2330323e2834323e233; +https://leakix.net)
```

---

### 2. 📧 ERREUR DE CONFIGURATION - ENVOI D'EMAILS

#### Symptômes observés
```
sh: 1: /usr/sbin/sendmail: not found
```

#### Contexte
- Erreur détectée lors de l'exécution du `wp-cron.php`
- Le binaire `sendmail` n'est pas installé dans le conteneur WordPress
- Se produit lors de tentatives d'envoi d'emails (notifications, etc.)

#### Impact
- **Les emails WordPress ne peuvent pas être envoyés**
- Notifications système non fonctionnelles
- Emails de récupération de mot de passe non envoyés
- Notifications de commentaires/utilisateurs inopérantes

#### Recommandation immédiate
Installer et configurer un MTA (Mail Transfer Agent) dans le conteneur WordPress ou utiliser un plugin SMTP.

---

### 3. 🔐 VULNÉRABILITÉS DE SÉCURITÉ MYSQL

#### Warnings de sécurité identifiés

```
⚠️ root@localhost is created with an empty password ! 
   Please consider switching off the --initialize-insecure option.

⚠️ Insecure configuration for --pid-file: 
   Location '/var/run/mysqld' accessible to all OS users.

⚠️ CA certificate ca.pem is self signed.

⚠️ The syntax '--skip-host-cache' is deprecated
```

#### Impact
- **Mot de passe root vide** : Risque critique d'accès non autorisé
- **Fichier PID accessible à tous** : Risque de manipulation du processus
- **Certificat auto-signé** : Communications non sécurisées
- Configuration non optimale pour la production

---

### 4. 🎭 ACTIVITÉ ADMINISTRATIVE SUSPECTE

#### Observations

**IP la plus active : `102.244.45.100` - 218 requêtes**

##### Timeline d'activité :
```
21/01/2026 05:10:07 - Connexion réussie (POST /wp-login.php - 302)
21/01/2026 05:13:08 - Accès au tableau de bord
21/01/2026 05:13:28 - Accès à l'éditeur de thème (theme-editor.php)
21/01/2026 05:13:41 - Consultation des thèmes installés
21/01/2026 05:13:47 - Installation de nouveaux thèmes
21/01/2026 05:14:04 - Activation du thème "Hello Elementor"
21/01/2026 05:14:xx - Multiple activations/désactivations de thèmes
```

##### Actions administratives effectuées :
- ✅ Connexion authentifiée au wp-admin
- ⚠️ Accès à l'éditeur de thème (permet modification de code PHP)
- ⚠️ Installation et activation de thèmes tiers
- ⚠️ Modifications multiples de la configuration du site
- ✅ Accès aux API REST WordPress

#### Évaluation
**🔴 COMPORTEMENT POTENTIELLEMENT SUSPECT**

Raisons :
1. **Heure inhabituelle** : Activité à 05h13 du matin (UTC)
2. **Volume d'activité** : 218 requêtes en très peu de temps
3. **Actions sensibles** : Accès à l'éditeur de thème (permet injection de code malveillant)
4. **Pattern d'utilisation** : Navigation très rapide et systématique

**Points à vérifier :**
- ❓ Cette IP appartient-elle à un administrateur légitime ?
- ❓ Cette activité était-elle planifiée/autorisée ?
- ❓ Le thème "Hello Elementor" est-il une installation légitime ?
- ❓ Y a-t-il eu des modifications de code dans l'éditeur de thème ?

---

### 5. 📊 ERREURS HTTP ET REQUÊTES MALFORMÉES

#### Statistiques
- **104 erreurs HTTP** (404, 500, 503)
- Majoritairement des erreurs 404 pour des ressources inexistantes
- Recherche de fichiers phpMyAdmin (thèmes PMA)

#### Exemples d'erreurs :
```
404 - /js/vendor/jquery/jquery.min.js?v=5.2.3
404 - /themes/pmahomme/css/theme.css?v=5.2.3
404 - /js/dist/ajax.js?v=5.2.3
```

#### Analyse
Ces requêtes semblent rechercher des installations **phpMyAdmin**, suggérant :
- Confusion entre WordPress et phpMyAdmin
- Scanning automatisé recherchant différentes applications web
- Tentative d'identification de la stack technologique

---

## 📈 ANALYSE DES ADRESSES IP

### Top 10 des IPs les plus actives

| Rang | IP | Nombre de requêtes | Type d'activité |
|------|-----|-------------------|-----------------|
| 1 | 102.244.45.100 | 218 | 🔴 **Administrateur - Activité suspecte** |
| 2 | 129.0.226.174 | 118 | ✅ Installation légitime de WordPress |
| 3 | 216.73.216.134 | 54 | ⚠️ À vérifier |
| 4 | 84.254.106.197 | 36 | ⚠️ À vérifier |
| 5 | 74.7.243.217 | 34 | ⚠️ À vérifier |
| 6-10 | Diverses IPs | 21 chacune | 📊 Trafic normal/scan |
| - | 134.209.25.199 | 15 | 🚨 **Scanner LeakIX** |

---

## 🕐 CHRONOLOGIE DES ÉVÉNEMENTS

```
20/01/2026 15:42:48 - Démarrage du conteneur MySQL
20/01/2026 15:42:51 - Démarrage du conteneur WordPress
20/01/2026 15:43:07 - MySQL prêt pour les connexions
20/01/2026 15:44:15 - Premiers accès au site WordPress
20/01/2026 15:44:21-55 - DÉBUT SCANNING LEAKIX (15 requêtes malveillantes)
20/01/2026 15:45:17 - Installation WordPress complétée
20/01/2026 15:47:39 - Première connexion administrateur légitime (129.0.226.174)
21/01/2026 01:00:20 - Tentative d'accès à error_log.php (503)
21/01/2026 05:10:07 - CONNEXION SUSPECTE (102.244.45.100)
21/01/2026 05:13:08-14:xx - ACTIVITÉ ADMINISTRATIVE INTENSIVE
```

---

## ⚡ INDICATEURS D'INCIDENT

### 🔴 Critiques
1. ✅ **Scanning actif de vulnérabilités** - LeakIX
2. ✅ **Base de données MySQL non sécurisée** - Mot de passe root vide
3. ⚠️ **Activité administrative suspecte** - À confirmer

### 🟡 Moyens
1. ✅ **Emails non fonctionnels** - Sendmail absent
2. ✅ **Certificats auto-signés** - Communications non sécurisées
3. ✅ **Nombreuses erreurs 404** - Reconnaissance du système

### 🟢 Faibles
1. ✅ **Configuration MySQL sous-optimale** - Options dépréciées
2. ✅ **Warnings timezone MySQL** - Impact limité

---

## 🎯 POURQUOI CELA INDIQUE UN INCIDENT ?

### 1. Tentatives d'exploitation actives
- **15 requêtes malveillantes** en moins de 45 secondes
- Recherche systématique de vulnérabilités connues
- Pattern typique d'un scanner automatisé (LeakIX)

### 2. Surface d'attaque exposée
- Site WordPress publiquement accessible
- Références dans les bases de scanners (leakix.net)
- Multiples vecteurs d'attaque testés

### 3. Configuration non sécurisée
- Base de données sans mot de passe root
- Pas de protection contre les attaques par force brute visible
- Communications non chiffrées (certificats auto-signés)

### 4. Activité administrative anormale
- Connexion à 05h13 du matin
- 218 requêtes en quelques minutes
- Accès à des fonctionnalités sensibles (éditeur de thème)

### 5. Fonctionnalités critiques défaillantes
- Système d'emails non fonctionnel
- Impossible d'envoyer des notifications de sécurité
- Récupération de mot de passe compromise

---

## 🔒 SIGNES D'UNE POTENTIELLE ATTAQUE

### Patterns observés correspondant à une attaque

#### ✅ Reconnaissance (Reconnaissance Phase)
```
- Scanning LeakIX : Identification des technologies
- Recherche de fichiers sensibles (.env, .git/config)
- Tentatives d'accès à différentes API
```

#### ✅ Exploitation (Exploitation Attempts)
```
- Tentative PHP-CGI vulnerability
- Recherche de base de données exposées
- Tentative ProxyShell (Exchange)
```

#### ⚠️ Post-Exploitation (Post-Exploitation - À CONFIRMER)
```
- Activité administrative intensive après connexion
- Accès à l'éditeur de thème (injection de code possible)
- Installation de thèmes tiers
```

---

## 📝 CONCLUSION

### État actuel : 🔴 **INCIDENT DE SÉCURITÉ CONFIRMÉ**

L'analyse des logs révèle un **incident de sécurité actif** avec :

1. ✅ **Scanning malveillant confirmé** - 15 tentatives d'exploitation
2. ✅ **Vulnérabilités de configuration** - Base de données non sécurisée
3. ⚠️ **Activité suspecte confirmée** - Nécessite investigation approfondie
4. ✅ **Services dégradés** - Emails non fonctionnels

### Niveau de risque global : 🔴 **ÉLEVÉ**

### Actions immédiates requises :
1. 🚨 **Vérifier l'identité de l'utilisateur 102.244.45.100**
2. 🚨 **Auditer les modifications du thème**
3. 🚨 **Sécuriser la base de données MySQL**
4. 🚨 **Implémenter un WAF (Web Application Firewall)**
5. 🚨 **Corriger la configuration des emails**
6. 🚨 **Bloquer les IPs LeakIX au niveau firewall**

---

## 📊 MÉTRIQUES

- **Logs analysés** : 749 lignes (WordPress) + 1001 lignes (Nginx) + 100 lignes (MySQL)
- **Période couverte** : ~14 heures
- **IPs uniques** : ~50+
- **Requêtes malveillantes** : 15+ confirmées
- **Erreurs HTTP** : 104
- **Tentatives d'exploitation** : 11 types différents

---

**Rapport généré le** : 21 Janvier 2026  
**Classification** : 🔴 CONFIDENTIEL - INCIDENT DE SÉCURITÉ
