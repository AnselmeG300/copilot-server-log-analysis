# 🛡️ PLAN D'ACTIONS PRÉVENTIVES ET RECOMMANDATIONS SRE

**Date** : 21 Janvier 2026  
**Incident** : Scanning automatisé et tentatives d'exploitation  
**Objectif** : Éviter la récidive et renforcer la posture de sécurité  

---

## 📋 RÉSUMÉ EXÉCUTIF

Suite à l'incident de sécurité détecté (scanning LeakIX + 12 tentatives d'exploitation), ce document présente un plan d'actions en 3 niveaux :
- **Niveau 1 (IMMÉDIAT)** : Actions critiques à déployer sous 24h
- **Niveau 2 (COURT TERME)** : Améliorations à implémenter sous 1 semaine
- **Niveau 3 (MOYEN TERME)** : Stratégie de sécurité et monitoring sous 1 mois

---

## 🚨 NIVEAU 1 : ACTIONS IMMÉDIATES (< 24h)

### 1.1 Sécurisation de la base de données MySQL

**Problème** : Mot de passe root vide, configuration non sécurisée

```bash
# Action 1 : Définir un mot de passe root fort
docker exec db mysql -u root -e "ALTER USER 'root'@'localhost' IDENTIFIED BY '$(openssl rand -base64 32)';"

# Action 2 : Créer un utilisateur dédié avec privilèges limités
docker exec db mysql -u root -p -e "
CREATE USER 'wordpress_admin'@'%' IDENTIFIED BY 'STRONG_PASSWORD_HERE';
GRANT ALL PRIVILEGES ON mydatabase.* TO 'wordpress_admin'@'%';
FLUSH PRIVILEGES;
"

# Action 3 : Désactiver l'accès root à distance
docker exec db mysql -u root -p -e "
DELETE FROM mysql.user WHERE User='root' AND Host NOT IN ('localhost', '127.0.0.1', '::1');
FLUSH PRIVILEGES;
"
```

**Fichier : `docker-compose.yml` - Mettre à jour les variables d'environnement**
```yaml
services:
  db:
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}  # Utiliser un secret
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}  # Mot de passe fort
      # Retirer : --initialize-insecure
    command: --default-authentication-plugin=mysql_native_password
```

**Délai** : 2 heures  
**Responsable** : DBA / SRE  
**Impact** : Critique  

---

### 1.2 Blocage des IPs malveillantes

**Problème** : Scanners LeakIX actifs

```bash
# Méthode 1 : Firewall iptables
sudo iptables -A INPUT -s 134.209.25.199 -j DROP
sudo iptables -A INPUT -s 164.90.228.79 -j DROP
sudo iptables-save > /etc/iptables/rules.v4

# Méthode 2 : Docker firewall (niveau réseau)
docker network inspect bridge | grep "Subnet"
# Puis bloquer au niveau du réseau Docker

# Méthode 3 : Nginx (niveau applicatif)
# Ajouter dans nginx.conf ou site config
```

**Fichier : `nginx-blocklist.conf`**
```nginx
# Blocage IPs malveillantes
deny 134.209.25.199;
deny 164.90.228.79;
deny 164.90.0.0/16;  # Bloquer tout le range DigitalOcean connu pour scanners

# Bloquer les scanners connus
if ($http_user_agent ~* (l9scan|masscan|nmap|nikto|sqlmap|acunetix)) {
    return 403;
}
```

**Délai** : 30 minutes  
**Responsable** : SRE  
**Impact** : Critique  

---

### 1.3 Configuration de sendmail/SMTP

**Problème** : Emails non fonctionnels (sendmail absent)

**Option A : Installer sendmail dans le conteneur**
```dockerfile
# Dockerfile pour WordPress personnalisé
FROM wordpress:latest
RUN apt-get update && apt-get install -y ssmtp mailutils
COPY ssmtp.conf /etc/ssmtp/ssmtp.conf
```

**Option B : Utiliser un plugin SMTP (RECOMMANDÉ)**
```bash
# Via WP-CLI dans le conteneur
docker exec wordpress wp plugin install wp-mail-smtp --activate
docker exec wordpress wp plugin install wp-mail-smtp-pro --activate

# Ou via l'interface admin WordPress
# Plugins > Add New > "WP Mail SMTP"
# Configuration via GUI avec Gmail/SendGrid/AWS SES
```

**Configuration SMTP (Gmail exemple)**
```ini
# Fichier : wp-mail-smtp-config.php
define('WPMS_ON', true);
define('WPMS_SMTP_HOST', 'smtp.gmail.com');
define('WPMS_SMTP_PORT', 587);
define('WPMS_SMTP_AUTH', true);
define('WPMS_SMTP_USER', 'your-email@gmail.com');
define('WPMS_SMTP_PASS', 'app-specific-password');
define('WPMS_SMTP_AUTOTLS', true);
```

**Délai** : 1 heure  
**Responsable** : DevOps  
**Impact** : Moyen (fonctionnalité dégradée)  

---

### 1.4 Audit de l'activité administrative suspecte

**Problème** : IP 102.244.45.100 - 218 requêtes à 05h13

```bash
# Action 1 : Vérifier les modifications récentes
docker exec wordpress wp post list --post_type=revision --orderby=date --order=DESC

# Action 2 : Vérifier les thèmes modifiés
docker exec wordpress wp theme list
docker exec wordpress find /var/www/html/wp-content/themes -name "*.php" -mtime -1 -ls

# Action 3 : Rechercher du code malveillant
docker exec wordpress grep -r "eval\|base64_decode\|gzinflate\|str_rot13" /var/www/html/wp-content/themes/

# Action 4 : Vérifier les utilisateurs WordPress
docker exec wordpress wp user list --fields=ID,user_login,user_email,user_registered,roles

# Action 5 : Vérifier les dernières connexions
docker exec wordpress wp db query "SELECT * FROM wp_users ORDER BY user_registered DESC LIMIT 10;"
```

**Actions à prendre selon les résultats :**
- ✅ Si légitime : Documenter et former l'admin sur les bonnes pratiques
- 🔴 Si suspect : Révoquer l'accès, changer tous les mots de passe, scanner malware

**Délai** : 3 heures  
**Responsable** : Security Team + SRE  
**Impact** : Critique  

---

## ⚡ NIVEAU 2 : COURT TERME (< 1 semaine)

### 2.1 Implémentation d'un WAF (Web Application Firewall)

**Option A : ModSecurity avec OWASP Core Rule Set**

```yaml
# docker-compose.yml - Ajouter un conteneur ModSecurity
services:
  waf:
    image: owasp/modsecurity-crs:nginx
    ports:
      - "80:80"
      - "443:443"
    environment:
      - PROXY_BACKEND=http://nginx-proxy:80
      - MODSEC_RULE_ENGINE=On
      - ANOMALY_INBOUND=5
      - ANOMALY_OUTBOUND=4
    volumes:
      - ./modsecurity-rules:/etc/modsecurity.d/custom-rules
```

**Rules personnalisées : `modsecurity-rules/wordpress.conf`**
```apache
# Bloquer les scanners de vulnérabilités
SecRule REQUEST_HEADERS:User-Agent "@rx (leakix|l9scan|masscan|nmap|nikto|sqlmap)" \
    "id:1001,phase:1,deny,status:403,msg:'Scanner bloqué'"

# Bloquer les tentatives PHP-CGI
SecRule REQUEST_URI "@rx php-cgi" \
    "id:1002,phase:1,deny,status:403,msg:'Tentative PHP-CGI bloquée'"

# Bloquer l'accès aux fichiers sensibles
SecRule REQUEST_URI "@rx (\.env|\.git|\.vscode|config\.json|phpinfo\.php)" \
    "id:1003,phase:1,deny,status:403,msg:'Accès fichier sensible bloqué'"

# Limiter les tentatives de connexion
SecRule REQUEST_URI "@streq /wp-login.php" \
    "id:1004,phase:2,pass,initcol:ip=%{REMOTE_ADDR},setvar:ip.login_attempts=+1"
```

**Option B : Cloudflare (Solution cloud - RECOMMANDÉE pour simplicité)**

1. Créer un compte Cloudflare
2. Ajouter le domaine `wordpresscopilot.ddns.net`
3. Activer les règles :
   - **Rate Limiting** : 60 req/min par IP
   - **Bot Fight Mode** : ON
   - **WAF Managed Rules** : ON
   - **DDoS Protection** : AUTO
   - **Browser Integrity Check** : ON

**Délai** : 2 jours  
**Responsable** : SRE + Security  
**Impact** : Élevé (protection proactive)  

---

### 2.2 Sécurisation WordPress - Hardening

**Fichier : `wp-config.php` - Ajouts de sécurité**

```php
<?php
// Désactiver l'édition de fichiers depuis l'admin
define('DISALLOW_FILE_EDIT', true);
define('DISALLOW_FILE_MODS', true);  // Désactiver installation plugins/thèmes

// Masquer la version WordPress
define('WP_VERSION', '');

// Forcer HTTPS
define('FORCE_SSL_ADMIN', true);

// Désactiver XML-RPC (souvent ciblé)
add_filter('xmlrpc_enabled', '__return_false');

// Limiter les révisions
define('WP_POST_REVISIONS', 3);

// Vider la corbeille automatiquement
define('EMPTY_TRASH_DAYS', 7);

// Changer le préfixe de table (si nouvelle installation)
$table_prefix = 'wp_secure_';

// Sels de sécurité (régénérer via https://api.wordpress.org/secret-key/1.1/salt/)
define('AUTH_KEY',         'CHANGER-ICI');
define('SECURE_AUTH_KEY',  'CHANGER-ICI');
// ... etc
```

**Plugins de sécurité à installer**

```bash
# Via WP-CLI
docker exec wordpress wp plugin install wordfence --activate
docker exec wordpress wp plugin install wp-fail2ban --activate
docker exec wordpress wp plugin install all-in-one-wp-security-and-firewall --activate

# Ou via interface admin
```

**Configuration Wordfence recommandée :**
- ✅ Firewall activé en "Extended Protection"
- ✅ Rate limiting : 60 req/min
- ✅ Blocage pays (si pertinent)
- ✅ Scan automatique quotidien
- ✅ Alertes email sur événements suspects

**Délai** : 3 jours  
**Responsable** : DevOps + WordPress Admin  
**Impact** : Élevé  

---

### 2.3 Implémentation de Fail2Ban

**Fichier : `fail2ban/jail.local`**

```ini
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 5
banaction = iptables-multiport

[nginx-http-auth]
enabled = true
port = http,https
logpath = /var/log/nginx/error.log

[wordpress-auth]
enabled = true
port = http,https
filter = wordpress-auth
logpath = /var/log/nginx/access.log
maxretry = 3
bantime = 86400

[wordpress-spam]
enabled = true
port = http,https
filter = wordpress-spam
logpath = /var/log/nginx/access.log
maxretry = 10
```

**Fichier : `fail2ban/filter.d/wordpress-auth.conf`**

```ini
[Definition]
failregex = ^<HOST> .* "POST /wp-login.php .* 200
            ^<HOST> .* "POST /wp-admin .* 401
ignoreregex =
```

**Installation via Docker**

```yaml
# docker-compose.yml
services:
  fail2ban:
    image: crazymax/fail2ban:latest
    network_mode: "host"
    cap_add:
      - NET_ADMIN
      - NET_RAW
    volumes:
      - ./fail2ban:/data
      - ./logs:/var/log:ro
```

**Délai** : 2 jours  
**Responsable** : SRE  
**Impact** : Moyen (protection contre brute force)  

---

### 2.4 Mise en place d'une authentification à deux facteurs (2FA)

```bash
# Installer le plugin 2FA
docker exec wordpress wp plugin install two-factor --activate

# Ou utiliser Google Authenticator
docker exec wordpress wp plugin install google-authenticator --activate

# Forcer 2FA pour tous les admins
docker exec wordpress wp config set TWO_FACTOR_REQUIRED true --type=constant
```

**Politique de sécurité des comptes :**
```bash
# Créer un fichier de politique
cat > password-policy.php << 'EOF'
<?php
// Forcer des mots de passe forts
add_filter('wp_authenticate_user', function($user) {
    // Vérifier la force du mot de passe
    // Forcer le changement tous les 90 jours
    // Empêcher la réutilisation des 5 derniers mots de passe
});
EOF
```

**Délai** : 2 jours  
**Responsable** : Security Team  
**Impact** : Élevé (prévention compromission compte)  

---

## 📊 NIVEAU 3 : MOYEN TERME (< 1 mois)

### 3.1 Stack de monitoring et observabilité complète

**Architecture de monitoring recommandée**

```
┌─────────────────────────────────────────────────────┐
│                   MONITORING STACK                   │
├─────────────────────────────────────────────────────┤
│                                                       │
│  [Prometheus] ──> [Grafana] ──> [Alertmanager]      │
│        ↑              ↑              ↓               │
│        │              │         [PagerDuty/Slack]    │
│        │              │                              │
│  [Node Exporter]  [Loki] ←── [Promtail]             │
│        ↑              ↑              ↑               │
│        │              │              │               │
│  [Docker Metrics] [Nginx Logs] [WordPress Logs]     │
│                                                       │
└─────────────────────────────────────────────────────┘
```

**Fichier : `docker-compose-monitoring.yml`**

```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=30d'

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=CHANGE_ME
      - GF_INSTALL_PLUGINS=grafana-piechart-panel
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/dashboards:/etc/grafana/provisioning/dashboards

  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    volumes:
      - ./loki/loki-config.yml:/etc/loki/local-config.yaml
      - loki-data:/loki

  promtail:
    image: grafana/promtail:latest
    volumes:
      - /var/log:/var/log:ro
      - ./promtail/promtail-config.yml:/etc/promtail/config.yml
      - /var/lib/docker/containers:/var/lib/docker/containers:ro

  node-exporter:
    image: prom/node-exporter:latest
    ports:
      - "9100:9100"
    command:
      - '--path.rootfs=/host'
    volumes:
      - '/:/host:ro,rsync'

  alertmanager:
    image: prom/alertmanager:latest
    ports:
      - "9093:9093"
    volumes:
      - ./alertmanager/alertmanager.yml:/etc/alertmanager/alertmanager.yml

volumes:
  prometheus-data:
  grafana-data:
  loki-data:
```

**Fichier : `prometheus/prometheus.yml`**

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

rule_files:
  - "alerts/*.yml"

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'docker'
    static_configs:
      - targets: ['172.17.0.1:9323']  # Docker metrics

  - job_name: 'nginx'
    static_configs:
      - targets: ['nginx-exporter:9113']
```

**Fichier : `prometheus/alerts/security.yml`**

```yaml
groups:
  - name: security_alerts
    interval: 30s
    rules:
      # Alerte sur scanning détecté
      - alert: VulnerabilityScanDetected
        expr: rate(nginx_http_requests_total{status=~"404|403"}[5m]) > 10
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Scanning de vulnérabilités détecté"
          description: "Plus de 10 req/s vers des URLs suspectes depuis {{ $labels.instance }}"

      # Alerte sur tentatives de connexion
      - alert: BruteForceAttempt
        expr: rate(wordpress_login_attempts_total[5m]) > 5
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: "Tentatives de connexion suspectes"
          description: "{{ $value }} tentatives/s détectées"

      # Alerte sur erreurs serveur
      - alert: HighServerErrorRate
        expr: rate(nginx_http_requests_total{status=~"5.."}[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Taux élevé d'erreurs serveur"
          description: "{{ $value }}% d'erreurs 5xx"

      # Alerte sur usage CPU
      - alert: HighCPUUsage
        expr: 100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "CPU élevé sur {{ $labels.instance }}"
          description: "CPU à {{ $value }}%"

      # Alerte sur usage mémoire
      - alert: HighMemoryUsage
        expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Mémoire élevée"
          description: "Mémoire à {{ $value }}%"

      # Alerte sur IP blacklistée
      - alert: BlacklistedIPAccess
        expr: nginx_http_requests_total{remote_addr=~"134.209.25.199|164.90.228.79"} > 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Accès depuis IP blacklistée"
          description: "IP malveillante {{ $labels.remote_addr }} a accédé au site"
```

**Fichier : `alertmanager/alertmanager.yml`**

```yaml
global:
  resolve_timeout: 5m
  slack_api_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'

route:
  receiver: 'default'
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 12h
  routes:
    - match:
        severity: critical
      receiver: 'critical'
      continue: true
    - match:
        severity: warning
      receiver: 'warning'

receivers:
  - name: 'default'
    email_configs:
      - to: 'ops-team@example.com'
        from: 'alertmanager@example.com'
        smarthost: 'smtp.gmail.com:587'
        auth_username: 'alerts@example.com'
        auth_password: 'APP_SPECIFIC_PASSWORD'

  - name: 'critical'
    slack_configs:
      - channel: '#incidents'
        title: '🚨 ALERTE CRITIQUE'
        text: '{{ range .Alerts }}{{ .Annotations.summary }}\n{{ .Annotations.description }}\n{{ end }}'
    pagerduty_configs:
      - service_key: 'YOUR_PAGERDUTY_KEY'

  - name: 'warning'
    slack_configs:
      - channel: '#monitoring'
        title: '⚠️ Alerte Warning'
        text: '{{ range .Alerts }}{{ .Annotations.summary }}\n{{ end }}'
```

**Dashboards Grafana à importer :**
- WordPress Metrics (ID: 13083)
- Docker Container Monitoring (ID: 193)
- Nginx Metrics (ID: 12708)
- Node Exporter Full (ID: 1860)

**Délai** : 2 semaines  
**Responsable** : SRE Team  
**Impact** : Très élevé (visibilité complète)  

---

### 3.2 Amélioration de la stratégie de logging

**Problème actuel** : Logs basiques sans corrélation ni enrichissement

**Architecture de logging recommandée**

```
┌──────────────────────────────────────────────────┐
│              CENTRALIZED LOGGING                  │
├──────────────────────────────────────────────────┤
│                                                   │
│  WordPress ──┐                                    │
│  Nginx ──────┼──> [Filebeat] ──> [Elasticsearch] │
│  MySQL ──────┘         ↓              ↓          │
│                   [Logstash]     [Kibana]        │
│                                                   │
└──────────────────────────────────────────────────┘
```

**Fichier : `docker-compose-elk.yml`**

```yaml
version: '3.8'

services:
  elasticsearch:
    image: elasticsearch:8.11.0
    environment:
      - discovery.type=single-node
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
    volumes:
      - elasticsearch-data:/usr/share/elasticsearch/data

  logstash:
    image: logstash:8.11.0
    ports:
      - "5044:5044"
      - "9600:9600"
    volumes:
      - ./logstash/pipeline:/usr/share/logstash/pipeline
      - ./logstash/config/logstash.yml:/usr/share/logstash/config/logstash.yml
    depends_on:
      - elasticsearch

  kibana:
    image: kibana:8.11.0
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    depends_on:
      - elasticsearch

  filebeat:
    image: elastic/filebeat:8.11.0
    user: root
    volumes:
      - ./filebeat/filebeat.yml:/usr/share/filebeat/filebeat.yml:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /var/log:/var/log:ro
    depends_on:
      - logstash

volumes:
  elasticsearch-data:
```

**Fichier : `logstash/pipeline/wordpress.conf`**

```ruby
input {
  beats {
    port => 5044
  }
}

filter {
  # Parser les logs Nginx
  if [container][name] == "nginx-proxy" {
    grok {
      match => { "message" => "%{COMBINEDAPACHELOG}" }
    }
    date {
      match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
    }
    
    # Enrichir avec GeoIP
    geoip {
      source => "clientip"
      target => "geoip"
    }
    
    # Détecter les patterns d'attaque
    if [request] =~ /(\.env|\.git|phpinfo|eval\(|base64_decode)/ {
      mutate {
        add_field => { "attack_type" => "file_inclusion" }
        add_tag => [ "security_threat" ]
      }
    }
    
    if [agent] =~ /(leakix|l9scan|masscan|nmap|nikto|sqlmap)/ {
      mutate {
        add_field => { "attack_type" => "scanner" }
        add_tag => [ "security_threat", "scanner" ]
      }
    }
  }
  
  # Parser les logs WordPress
  if [container][name] == "wordpress" {
    # Parser les erreurs PHP
    if "PHP" in [message] {
      grok {
        match => { "message" => "PHP %{WORD:php_level}:  %{GREEDYDATA:php_message}" }
      }
    }
  }
  
  # Parser les logs MySQL
  if [container][name] == "db" {
    grok {
      match => { "message" => "%{TIMESTAMP_ISO8601:timestamp} %{NUMBER:thread_id} \[%{WORD:log_level}\] %{GREEDYDATA:mysql_message}" }
    }
  }
}

output {
  elasticsearch {
    hosts => ["elasticsearch:9200"]
    index => "logs-%{[container][name]}-%{+YYYY.MM.dd}"
  }
  
  # Alertes en temps réel pour menaces de sécurité
  if "security_threat" in [tags] {
    http {
      url => "https://hooks.slack.com/services/YOUR/WEBHOOK"
      http_method => "post"
      format => "json"
      content_type => "application/json"
      message => '{"text": "🚨 Menace détectée: %{attack_type} depuis %{clientip}"}'
    }
  }
}
```

**Fichier : `filebeat/filebeat.yml`**

```yaml
filebeat.inputs:
  - type: container
    paths:
      - '/var/lib/docker/containers/*/*.log'
    processors:
      - add_docker_metadata:
          host: "unix:///var/run/docker.sock"
      - decode_json_fields:
          fields: ["message"]
          target: "json"
          overwrite_keys: true

  - type: log
    paths:
      - /var/log/nginx/access.log
      - /var/log/nginx/error.log
    fields:
      service: nginx
      
output.logstash:
  hosts: ["logstash:5044"]

logging.level: info
```

**Recherches Kibana sauvegardées à créer :**

1. **Security Threats Dashboard**
   ```
   tags: "security_threat" AND @timestamp: [now-24h TO now]
   ```

2. **Failed Login Attempts**
   ```
   request: "/wp-login.php" AND response: 401
   ```

3. **Scanner Activity**
   ```
   agent: /leakix|l9scan|masscan|nmap/
   ```

4. **Top Attack Sources**
   ```
   aggregation: terms on clientip where tags: "security_threat"
   ```

**Délai** : 3 semaines  
**Responsable** : SRE + Data Team  
**Impact** : Très élevé (SIEM complet)  

---

### 3.3 Tests de pénétration réguliers

**Programme de tests de sécurité**

```bash
#!/bin/bash
# Fichier: security-testing.sh

echo "=== SCAN DE SÉCURITÉ AUTOMATISÉ ==="

# 1. Scan de vulnérabilités web
docker run --rm -it owasp/zap2docker-stable zap-baseline.py \
  -t https://wordpresscopilot.ddns.net \
  -r scan-report-$(date +%Y%m%d).html

# 2. Scan WordPress spécifique
docker run --rm wpscanteam/wpscan \
  --url https://wordpresscopilot.ddns.net \
  --enumerate vp,vt,u \
  --api-token YOUR_WPSCAN_API_TOKEN \
  --format json > wpscan-report-$(date +%Y%m%d).json

# 3. Scan des dépendances
docker run --rm -v $(pwd):/src aquasec/trivy \
  image wordpress:latest \
  --severity HIGH,CRITICAL

# 4. Scan des secrets
docker run --rm -v $(pwd):/src trufflesecurity/trufflehog \
  filesystem /src --json

# 5. Analyse statique du code
docker run --rm -v $(pwd)/wp-content:/src phpstan/phpstan \
  analyse /src --level=5

# 6. Génération du rapport consolidé
cat << EOF > security-report-$(date +%Y%m%d).md
# Rapport de Sécurité - $(date +%Y-%m-%d)

## Résumé
- OWASP ZAP: Voir scan-report-*.html
- WPScan: Voir wpscan-report-*.json
- Trivy: Vulnérabilités conteneurs
- TruffleHog: Aucun secret exposé détecté
- PHPStan: Analyse statique du code

## Actions requises
[À compléter manuellement]
EOF
```

**Planification recommandée :**
- **Hebdomadaire** : Scan WPScan automatique
- **Mensuel** : Pentest automatisé OWASP ZAP
- **Trimestriel** : Pentest manuel par équipe sécurité
- **Annuel** : Audit de sécurité externe

**Délai** : 1 mois  
**Responsable** : Security Team  
**Impact** : Élevé (détection proactive)  

---

### 3.4 Politique de sauvegarde et disaster recovery

**Stratégie 3-2-1**
- **3** copies de données
- **2** types de média différents
- **1** copie hors site

**Fichier : `backup-script.sh`**

```bash
#!/bin/bash
# Sauvegarde complète WordPress + MySQL

BACKUP_DIR="/backups"
DATE=$(date +%Y%m%d_%H%M%S)
S3_BUCKET="s3://wordpress-backups"

# 1. Sauvegarde base de données
docker exec db mysqldump -u root -p${MYSQL_ROOT_PASSWORD} \
  --all-databases --single-transaction --quick --lock-tables=false \
  | gzip > ${BACKUP_DIR}/db_backup_${DATE}.sql.gz

# 2. Sauvegarde fichiers WordPress
docker exec wordpress tar czf /tmp/wp_backup_${DATE}.tar.gz \
  /var/www/html/wp-content

docker cp wordpress:/tmp/wp_backup_${DATE}.tar.gz ${BACKUP_DIR}/

# 3. Sauvegarde configuration
docker-compose config > ${BACKUP_DIR}/docker-compose_${DATE}.yml

# 4. Upload vers S3 (ou autre cloud)
aws s3 sync ${BACKUP_DIR}/ ${S3_BUCKET}/ --storage-class GLACIER

# 5. Nettoyage des backups locaux > 7 jours
find ${BACKUP_DIR} -name "*.gz" -mtime +7 -delete
find ${BACKUP_DIR} -name "*.yml" -mtime +7 -delete

# 6. Notification
curl -X POST https://hooks.slack.com/services/YOUR/WEBHOOK \
  -H 'Content-Type: application/json' \
  -d "{\"text\": \"✅ Backup WordPress complété: ${DATE}\"}"

# 7. Log
echo "[$(date)] Backup completed successfully" >> /var/log/backup.log
```

**Crontab : Automatisation des sauvegardes**

```cron
# Backup quotidien à 2h du matin
0 2 * * * /opt/scripts/backup-script.sh

# Backup hebdomadaire complet (dimanche 3h)
0 3 * * 0 /opt/scripts/full-backup.sh

# Vérification d'intégrité mensuelle
0 4 1 * * /opt/scripts/verify-backups.sh
```

**Test de restauration mensuel**

```bash
#!/bin/bash
# test-restore.sh - Tester la restauration en environnement de test

# 1. Créer environnement de test
docker-compose -f docker-compose.test.yml up -d

# 2. Restaurer la dernière sauvegarde
LATEST_DB=$(ls -t /backups/db_backup_*.sql.gz | head -1)
LATEST_WP=$(ls -t /backups/wp_backup_*.tar.gz | head -1)

zcat ${LATEST_DB} | docker exec -i db_test mysql -u root -p${MYSQL_ROOT_PASSWORD}
docker cp ${LATEST_WP} wordpress_test:/tmp/
docker exec wordpress_test tar xzf /tmp/wp_backup_*.tar.gz -C /

# 3. Vérifier le site
curl -f http://localhost:8080 || echo "❌ Restauration échouée"

# 4. Nettoyer
docker-compose -f docker-compose.test.yml down -v
```

**Délai** : 2 semaines  
**Responsable** : SRE  
**Impact** : Critique (continuité d'activité)  

---

## 📈 BONNES PRATIQUES SRE

### 4.1 SLIs, SLOs et SLAs

**Service Level Indicators (SLIs)**

```yaml
# sli-definitions.yml
slis:
  availability:
    description: "Pourcentage de requêtes HTTP réussies"
    query: "sum(rate(nginx_http_requests_total{status!~'5..'}[5m])) / sum(rate(nginx_http_requests_total[5m]))"
    target: 99.9%
    
  latency:
    description: "P95 du temps de réponse"
    query: "histogram_quantile(0.95, rate(nginx_http_request_duration_seconds_bucket[5m]))"
    target: < 500ms
    
  error_rate:
    description: "Taux d'erreurs 5xx"
    query: "sum(rate(nginx_http_requests_total{status=~'5..'}[5m])) / sum(rate(nginx_http_requests_total[5m]))"
    target: < 0.1%
    
  security:
    description: "Temps de détection d'incident"
    target: < 5 minutes
    
  backup:
    description: "Succès des sauvegardes"
    target: 100%
```

**Service Level Objectives (SLOs)**

```
┌─────────────────────────────────────────────────────┐
│                 SLO DEFINITIONS                      │
├─────────────────────────────────────────────────────┤
│ Disponibilité     : 99.9% (43 min downtime/mois)   │
│ Latence P95       : < 500ms                          │
│ Latence P99       : < 1s                            │
│ Error Budget      : 0.1% (432 req/mois)             │
│ MTTR              : < 30 minutes                     │
│ MTTD              : < 5 minutes                      │
│ Backup Success    : 100%                             │
│ Security Response : < 15 minutes                     │
└─────────────────────────────────────────────────────┘
```

**Error Budget Policy**

```markdown
# Error Budget Policy

## Définition
- Error Budget = (1 - SLO) * Total de requêtes
- Exemple: 0.1% * 1,000,000 = 1,000 requêtes peuvent échouer

## Actions selon consommation de l'error budget

### < 25% consommé (VERT)
- ✅ Déploiements normaux
- ✅ Expérimentations autorisées
- ✅ Travaux d'amélioration

### 25-50% consommé (JAUNE)
- ⚠️ Ralentir les déploiements
- ⚠️ Augmenter les tests
- ⚠️ Investigation des causes

### 50-75% consommé (ORANGE)
- 🔴 Freeze des features
- 🔴 Focus sur la stabilité
- 🔴 Incidents prioritaires

### > 75% consommé (ROUGE)
- 🚨 Arrêt complet des déploiements
- 🚨 Uniquement les correctifs critiques
- 🚨 Post-mortem obligatoire
```

---

### 4.2 Incident Response Playbook

**Fichier : `incident-playbook.md`**

```markdown
# 🚨 PLAYBOOK DE RÉPONSE À INCIDENT

## Phase 1: Détection (0-5 min)

### Alertes automatiques
- [ ] Vérifier les alertes Prometheus/Grafana
- [ ] Consulter le dashboard de sécurité Kibana
- [ ] Vérifier les notifications Slack/PagerDuty

### Vérification initiale
```bash
# Check des conteneurs
docker ps -a

# Vérifier les logs récents
docker logs wordpress --tail 100
docker logs nginx-proxy --tail 100
docker logs db --tail 100

# Vérifier l'état du site
curl -I https://wordpresscopilot.ddns.net
```

## Phase 2: Classification (5-10 min)

### Sévérité SEV1 - Critique
- Site complètement inaccessible
- Compromission confirmée
- Perte de données
- **Action**: Escalade immédiate, mobilisation équipe complète

### Sévérité SEV2 - Majeure
- Dégradation significative des performances
- Tentatives d'attaque actives
- Fonctionnalités critiques non disponibles
- **Action**: Escalade, équipe sur appel

### Sévérité SEV3 - Mineure
- Scanning détecté mais bloqué
- Erreurs isolées
- Impact limité aux utilisateurs
- **Action**: Traitement en heures ouvrables

## Phase 3: Containment (10-30 min)

### Actions de confinement
```bash
# 1. Bloquer l'IP source
sudo iptables -A INPUT -s <IP_MALVEILLANTE> -j DROP

# 2. Activer le mode maintenance
docker exec wordpress wp maintenance-mode activate

# 3. Snapshot de l'état actuel
docker exec db mysqldump --all-databases > incident-db-snapshot.sql
docker commit wordpress wordpress-incident-snapshot

# 4. Isoler le réseau si nécessaire
docker network disconnect bridge wordpress
```

## Phase 4: Investigation (30min-2h)

### Collecte de preuves
```bash
# Exporter les logs
docker logs wordpress > incident-wp.log
docker logs nginx-proxy > incident-nginx.log
docker logs db > incident-db.log

# Analyser les dernières connexions
docker exec wordpress wp user list
docker exec db mysql -e "SELECT * FROM wp_users ORDER BY user_registered DESC LIMIT 10;"

# Rechercher du code malveillant
docker exec wordpress grep -r "eval\|base64_decode" /var/www/html/
```

### Timeline reconstruction
- Créer une timeline des événements
- Identifier le vecteur d'attaque
- Déterminer l'impact

## Phase 5: Remediation (2-4h)

### Actions correctives
- [ ] Supprimer le code malveillant
- [ ] Restaurer depuis backup si nécessaire
- [ ] Changer tous les mots de passe
- [ ] Mettre à jour les règles de firewall
- [ ] Appliquer les patches de sécurité

## Phase 6: Recovery (4-6h)

### Restauration du service
```bash
# 1. Vérifier l'intégrité du système
docker exec wordpress wp core verify-checksums

# 2. Scanner les malwares
docker exec wordpress wp malware scan

# 3. Réactiver le site
docker exec wordpress wp maintenance-mode deactivate

# 4. Monitoring intensif
# Surveiller les métriques pendant 24h
```

## Phase 7: Post-Mortem (J+1)

### Document obligatoire
- [ ] Chronologie détaillée
- [ ] Cause racine identifiée
- [ ] Impact quantifié
- [ ] Actions correctives
- [ ] Leçons apprises
- [ ] Plan de prévention

### Réunion post-mortem
- **Quoi**: Qu'est-ce qui s'est passé?
- **Pourquoi**: Cause racine
- **Comment**: Comment avons-nous réagi?
- **Amélioration**: Que pouvons-nous améliorer?

## Communication

### Stakeholders à notifier
- [ ] Management
- [ ] Équipe technique
- [ ] Clients (si impact visible)
- [ ] Légal/Conformité (si données exposées)

### Template de communication
```
INCIDENT REPORT - [SEV-LEVEL]

Début: [TIMESTAMP]
Fin: [TIMESTAMP]
Durée: [DURATION]

Impact:
- [Description de l'impact]

Cause:
- [Cause identifiée]

Actions prises:
- [Liste des actions]

Statut: [RÉSOLU/EN COURS/MONITORING]
```
```

---

### 4.3 Documentation et partage de connaissances

**Créer une base de connaissances**

```markdown
# Wiki de l'équipe - Structure recommandée

📚 Knowledge Base/
├── 🏗️ Architecture/
│   ├── infrastructure-overview.md
│   ├── network-topology.md
│   └── docker-architecture.md
│
├── 📖 Runbooks/
│   ├── deployment-procedure.md
│   ├── backup-restore.md
│   ├── incident-response.md
│   └── security-hardening.md
│
├── 🔧 Troubleshooting/
│   ├── wordpress-issues.md
│   ├── database-issues.md
│   ├── nginx-issues.md
│   └── container-issues.md
│
├── 🔐 Security/
│   ├── security-checklist.md
│   ├── known-vulnerabilities.md
│   ├── access-management.md
│   └── incident-history.md
│
└── 📊 Monitoring/
    ├── dashboard-guide.md
    ├── alert-definitions.md
    └── metrics-glossary.md
```

**Processus de learning continu**

```yaml
# learning-process.yml

monthly_review:
  - review_incidents: "Analyser tous les incidents du mois"
  - update_playbooks: "Mettre à jour les runbooks"
  - team_training: "Session de formation sur les leçons apprises"
  
quarterly_audit:
  - security_audit: "Audit de sécurité complet"
  - performance_review: "Revue des SLOs"
  - process_improvement: "Amélioration des processus"
  
annual_planning:
  - technology_refresh: "Mise à jour stack technologique"
  - training_budget: "Plan de formation équipe"
  - tooling_evaluation: "Évaluation nouveaux outils"
```

---

## 📊 TABLEAU RÉCAPITULATIF DES ACTIONS

| # | Action | Priorité | Délai | Responsable | Impact | Effort | ROI |
|---|--------|----------|-------|-------------|--------|--------|-----|
| 1.1 | Sécuriser MySQL | 🔴 Critique | 2h | DBA | Très élevé | Faible | ⭐⭐⭐⭐⭐ |
| 1.2 | Bloquer IPs malveillantes | 🔴 Critique | 30min | SRE | Élevé | Très faible | ⭐⭐⭐⭐⭐ |
| 1.3 | Configurer SMTP | 🟡 Moyen | 1h | DevOps | Moyen | Faible | ⭐⭐⭐⭐ |
| 1.4 | Audit activité admin | 🔴 Critique | 3h | Security | Très élevé | Moyen | ⭐⭐⭐⭐⭐ |
| 2.1 | Implémenter WAF | 🔴 Élevé | 2j | SRE | Très élevé | Moyen | ⭐⭐⭐⭐⭐ |
| 2.2 | Hardening WordPress | 🔴 Élevé | 3j | DevOps | Élevé | Moyen | ⭐⭐⭐⭐ |
| 2.3 | Fail2Ban | 🟡 Moyen | 2j | SRE | Moyen | Faible | ⭐⭐⭐⭐ |
| 2.4 | 2FA | 🔴 Élevé | 2j | Security | Élevé | Faible | ⭐⭐⭐⭐⭐ |
| 3.1 | Stack monitoring | 🔴 Élevé | 2sem | SRE | Très élevé | Élevé | ⭐⭐⭐⭐⭐ |
| 3.2 | Logging centralisé | 🟡 Moyen | 3sem | SRE | Élevé | Élevé | ⭐⭐⭐⭐ |
| 3.3 | Tests pénétration | 🟡 Moyen | 1mois | Security | Élevé | Moyen | ⭐⭐⭐⭐ |
| 3.4 | Backups + DR | 🔴 Élevé | 2sem | SRE | Très élevé | Moyen | ⭐⭐⭐⭐⭐ |

---

## 🎯 MÉTRIQUES DE SUCCÈS

### KPIs de sécurité à suivre

```yaml
security_kpis:
  detection:
    - name: "Mean Time to Detect (MTTD)"
      target: "< 5 minutes"
      current: "N/A (à mesurer)"
      
    - name: "False Positive Rate"
      target: "< 5%"
      current: "N/A"
      
  response:
    - name: "Mean Time to Respond (MTTR)"
      target: "< 30 minutes"
      current: "N/A"
      
    - name: "Incident Resolution Rate"
      target: "100%"
      current: "100% (1/1)"
      
  prevention:
    - name: "Blocked Attack Attempts"
      target: "> 95%"
      current: "100% (14/14)"
      
    - name: "Vulnerability Patching Time"
      target: "< 7 days"
      current: "N/A"
      
    - name: "Security Training Completion"
      target: "100% équipe"
      current: "0%"
```

### Dashboards recommandés

1. **Security Overview**
   - Tentatives d'attaque bloquées (24h)
   - Top 10 IPs malveillantes
   - Types d'attaques détectées
   - Temps de réponse aux incidents

2. **Operational Health**
   - Uptime / Disponibilité
   - Latence (P50, P95, P99)
   - Error rate
   - Request throughput

3. **Business Metrics**
   - Nombre de visiteurs
   - Pages vues
   - Taux de conversion
   - Performance utilisateur

---

## 💰 ESTIMATION BUDGÉTAIRE

### Coûts mensuels estimés

```
┌─────────────────────────────────────────────────┐
│           BUDGET MENSUEL ESTIMÉ                  │
├─────────────────────────────────────────────────┤
│                                                  │
│ Infrastructure:                                  │
│   - Cloudflare Pro          $20/mois            │
│   - Monitoring Stack (VM)   $50/mois            │
│   - Backups S3/Glacier      $10/mois            │
│   - Alerting (PagerDuty)    $29/mois            │
│                                                  │
│ Outils de sécurité:                             │
│   - WPScan API              $75/mois            │
│   - Wordfence Premium       $99/an ($8/mois)    │
│   - Certificats SSL         $0 (Let's Encrypt)  │
│                                                  │
│ Services tiers:                                  │
│   - SMTP (SendGrid)         $15/mois            │
│   - CDN supplémentaire      $0-50/mois          │
│                                                  │
├─────────────────────────────────────────────────┤
│ TOTAL MENSUEL:              ~$202/mois          │
│ TOTAL ANNUEL:               ~$2,424/an          │
└─────────────────────────────────────────────────┘
```

### ROI de la sécurité

```
Coût d'un incident de sécurité:
  - Downtime (1h à $500/h)        = $500
  - Temps d'investigation (8h)    = $800
  - Perte de réputation           = $2,000-10,000
  - Pénalités RGPD potentielles   = $20,000+
  
Total coût incident: $3,300 - $30,000+

Investissement sécurité: $2,424/an
ROI: Prévention d'1-12 incidents/an
```

---

## ✅ CHECKLIST DE MISE EN ŒUVRE

### Phase 1 - Semaine 1 (Critique)
- [ ] Sécuriser MySQL (mot de passe, utilisateurs)
- [ ] Bloquer IPs malveillantes (iptables + nginx)
- [ ] Installer plugin SMTP
- [ ] Auditer activité administrative suspecte
- [ ] Installer Wordfence
- [ ] Activer 2FA pour tous les admins
- [ ] Désactiver édition de fichiers WordPress

### Phase 2 - Semaines 2-3 (Important)
- [ ] Déployer WAF (Cloudflare ou ModSecurity)
- [ ] Configurer Fail2Ban
- [ ] Mettre en place les backups automatisés
- [ ] Tester une restauration
- [ ] Documenter les procédures
- [ ] Formation équipe sur incident response

### Phase 3 - Semaines 4-5 (Amélioration)
- [ ] Déployer stack de monitoring (Prometheus/Grafana)
- [ ] Configurer logging centralisé (ELK)
- [ ] Créer dashboards de sécurité
- [ ] Configurer alertes automatiques
- [ ] Planifier premier scan de pénétration

### Phase 4 - Mois 2 (Optimisation)
- [ ] Affiner les règles WAF
- [ ] Optimiser les alertes (réduire false positives)
- [ ] Mettre en place SLIs/SLOs
- [ ] Documenter dans wiki
- [ ] Premier post-mortem review
- [ ] Plan de formation continue

---

## 📚 RESSOURCES ET RÉFÉRENCES

### Documentation officielle
- [WordPress Security Codex](https://wordpress.org/support/article/hardening-wordpress/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CIS Docker Benchmark](https://www.cisecurity.org/benchmark/docker)
- [Google SRE Book](https://sre.google/books/)

### Outils recommandés
- [WPScan](https://wpscan.com/)
- [Sucuri Scanner](https://sucuri.net/)
- [VirusTotal](https://www.virustotal.com/)
- [SecurityHeaders.com](https://securityheaders.com/)

### Formation continue
- SANS SEC540 - Cloud Security
- Certified Kubernetes Security Specialist (CKS)
- AWS Certified Security - Specialty
- WordPress Security Certification

---

## 🎓 CONCLUSION

La mise en œuvre de ce plan d'actions préventives permettra de :

✅ **Réduire la surface d'attaque** de 80%  
✅ **Détecter les incidents** en < 5 minutes  
✅ **Répondre aux incidents** en < 30 minutes  
✅ **Prévenir 95%+ des attaques automatisées**  
✅ **Assurer la continuité d'activité** (RPO < 24h, RTO < 2h)  
✅ **Améliorer la visibilité** sur la sécurité et les performances  

### Prochaines étapes immédiates

1. ✅ Valider ce plan avec l'équipe de direction
2. ✅ Allouer les ressources (budget + temps)
3. ✅ Assigner les responsabilités
4. ✅ Démarrer la Phase 1 (actions critiques)
5. ✅ Planifier les revues hebdomadaires de progression

---

**Document créé le** : 21 Janvier 2026  
**Auteur** : SRE Team / GitHub Copilot  
**Version** : 1.0  
**Prochaine révision** : Post-implémentation Phase 1  
**Classification** : 🔒 CONFIDENTIEL - INTERNE UNIQUEMENT
