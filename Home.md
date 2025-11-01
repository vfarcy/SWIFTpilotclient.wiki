Welcome to the SWIFTpilotclient wiki!

Voici un audit rapide et actionnable du projet (code Go, Docker/Compose, déploiement, sécurité, docs), basé sur ce que nous avons observé pendant l’installation (services fsd/web, Caddy, SQLite, templates, assets).

Points forts
- Architecture claire: fsd (serveur FSD) + web (admin/API) + reverse proxy (Caddy).
- Conteneurs légers, binaire unique, SQLite par défaut (simple à déployer).
- Statics et templates embarqués (go:embed) → distribution simple.
- Docker Compose prêt pour prod (volumes persistant, Caddy TLS auto).

Problèmes constatés (avec impacts)
- Production en mode debug (GIN): logs en “debug” et message “You trusted all proxies”.
  - Impact: bruit de logs, perf réduite, risque de spoof d’IP si proxies non déclarés.
- SRI cassé sur Bootstrap (integrity mismatch) → CSS/JS bloqués.
  - Impact: frontend “cassé” en HTTPS, UX dégradée.
- fsd/web crash loop initiale et binaire introuvable (exec /fsdweb: no such file): build Docker fragile.
  - Impact: déploiement non déterministe si les étapes de build ne sont pas reproductibles.
- web → fsd “connection refused” au démarrage.
  - Impact: erreurs transitoires visibles; absence de retry/backoff ou readiness gating.
- Identifiants admin par défaut logués en clair (premier démarrage).
  - Impact: fuite potentielle si logs exposés; nécessite reset forcé au premier login.
- Proxies non de confiance dans Gin (“You trusted all proxies”).
  - Impact: X-Forwarded-For/Proto acceptés sans contrôle → sécurité IP-logging.
- Sécurité HTTP perfectible côté Caddy (HSTS, headers).
  - Impact: absence de durcissement TLS/headers par défaut.
- Healthchecks manquants.
  - Impact: orchestration moins robuste; restart sur crash seulement.
- Docs et config JWT pointent vers auth.vatsim.net.
  - Impact: incohérences si l’instance locale émet/valide des JWT (iss/aud/endpoint) différents.

Recommandations prioritaires
1) Passer Gin en release + proxies de confiance
- Définir GIN_MODE=release en prod.
- Définir les proxies fiables (réseau docker ou 0.0.0.0/0 si derrière Caddy uniquement, mais mieux: réseau docker).
- Exemple:
````bash
# Variables d’environnement du service web
GIN_MODE=release
TRUSTED_PROXIES=10.0.0.0/8,172.16.0.0/12,192.168.0.0/16
````
- Dans le code, appeler gin.SetTrustedProxies([]string{...}) si variable présente.

2) Corriger définitivement SRI ou le retirer
- Soit retirer integrity sur les assets internes embarqués.
- Soit calculer et fixer les bons hash (sha384) et épingler la version de Bootstrap pour garantir la reproductibilité.

3) Healthchecks et orchestration
- Ajouter healthcheck sur web (GET /login ou /) et fsd (GET /online_users sur 13618 si exposé interne).
- Ajouter depends_on avec condition: service_healthy pour retarder web jusqu’à ce que fsd soit prêt.
- Ajouter retries/backoff côté web pour les appels initiaux à fsd.

4) Sécurité Caddy (headers et HSTS)
- Forcer HTTPS + HSTS + headers de sécurité + compression.
- Exemple d’extraits utiles:
````caddy
{$DOMAIN} {
  encode zstd gzip
  header {
    Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
    X-Content-Type-Options "nosniff"
    X-Frame-Options "DENY"
    Referrer-Policy "no-referrer"
    Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; connect-src 'self'; object-src 'none'; frame-ancestors 'none'"
  }
  reverse_proxy web:8000
}
````
- Ajuster CSP selon besoin (si JS tiers).

5) Gestion des secrets et mots de passe
- Ne pas loguer l’admin par défaut en clair en prod; forcer changement au premier login (flag must_change_password).
- Stocker les secrets (clé JWT, salage, etc.) via variables d’environnement/secret store, pas en dur.
- Mot de passe stocké en bcrypt (OK). Ajouter politique de complexité minimale.

6) Build Docker reproductible
- Multi-stage Go build, CGO_ENABLED=0, GOOS/GOARCH fixés, -trimpath, -ldflags “-s -w”.
- Vérifier que go:embed inclut bien static/ et templates/ (chemins relatifs au module).
- Ajouter tests et lint dans CI (go vet, staticcheck).

7) Logs et observabilité
- Standardiser logs (format JSON optionnel), niveaux réglables.
- Exporter métriques (Prometheus) et health endpoints.
- Conserver les volumes Caddy (certs) + DB + logs rotation.

8) DB SQLite en prod
- Activer WAL (si pas déjà), journal_mode=WAL, busy_timeout.
- Sauvegardes régulières (dump ou copie snapshot), script de backup/restore.
- Si charge élevée prévue, prévoir migration PostgreSQL.

9) JWT cohérence
- Mettre à jour la doc pour refléter l’issuer de votre instance (ex: https://wefly.l33t5p34k.ovh/api/v1/fsd-jwt), aud, durées iat/nbf/exp.
- Documenter la clé de signature (HS256) et sa rotation.

10) Tests, CI/CD, sécurité
- Ajouter tests unitaires minimaux (API auth, users, config).
- Pipeline CI (GitHub Actions): test, lint, build images, sbom + vuln scan (trivy/grype), push, provenance (SLSA).
- Scan des dépendances Go (govulncheck).

Améliorations Compose/ops (faciles à appliquer)
- pull_policy déjà en place (bien). Garder never pour vos images locales, missing pour caddy.
- Ajouter restart: unless-stopped (ou toujours) sur services.
- Ajouter ressources (limits/requests) si Swarm/K8s cible envisagée.
- Monter la DB avec owner correct (nonroot) et rootfs en read-only si possible, avec tmpfs pour /tmp.

Documentation
- Centraliser la procédure d’installation VPS (transfert .tar, docker load, compose up).
- Ajouter guide TLS/Caddy (DNS requis, ports 80/443, .env DOMAIN/ACME_EMAIL).
- Traduire/aligner la doc JWT (docs/authentication-token.md) avec votre endpoint réel et claims.
- README bilingue: vous avez demandé FR d’abord → OK; garder concision + liens vers docs détaillées.

Plan d’action priorisé (court)
- Prod: GIN release + trusted proxies + Caddy headers/HSTS.
- Front: corriger SRI (ou retirer) et versionner Bootstrap.
- Ops: healthchecks + depends_on conditions + retry web→fsd.
- Sec: ne plus imprimer l’admin pass en clair en prod; forcer changement au premier login.
- Build: multi-stage durci, CI de base (tests, lint, trivy).

Souhaitez-vous que je:
- Ajoute des healthchecks et depends_on au docker-compose?
- Fournisse un patch pour passer GIN en release et configurer trusted proxies?
- Mettre à jour la doc JWT pour votre domaine?
