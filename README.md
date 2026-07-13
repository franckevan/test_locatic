# Locatic — Projet DevOps WEB2

## Objectif

Locatic est une application ASP.NET Core MVC de location de voitures (gestion des marques, modèles, voitures, clients et réservations), réalisée initialement dans le cadre d'un projet de POO. Ce dépôt reprend cette base applicative et y ajoute une chaîne DevOps complète : CI/CD GitHub Actions, conteneurisation Docker, infrastructure locale via Terraform et Ansible, déploiement Kubernetes sur minikube derrière Nginx, et supervision Prometheus/Grafana.

Aucun VPS n'est utilisé : le déploiement final s'exécute entièrement sur la machine locale via minikube.

## Lien avec le projet de POO

L'ensemble du code applicatif (`Locatic.Domain`, `Locatic.Application`, `Locatic.Infrastructure`, `Locatic.Web`) provient du projet de POO Locatic. Les adaptations DevOps ajoutées sur cette base :

- endpoint de santé `/health` et endpoint de métriques Prometheus `/metrics` (`Locatic.Web/Program.cs`)
- application automatique des migrations EF Core au démarrage (nécessaire pour un volume de stockage vierge, ex. Kubernetes)
- chemin de la base SQLite rendu configurable via la variable d'environnement `ConnectionStrings__DefaultConnection`
- projet de tests automatisés `Locatic.Tests` (xUnit + Moq)

## Prérequis locaux

- [.NET 9 SDK](https://dotnet.microsoft.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [minikube](https://minikube.sigs.k8s.io/) et `kubectl`
- [Terraform](https://developer.hashicorp.com/terraform)
- [Ansible](https://docs.ansible.com/) (via WSL2 sous Windows, non supporté nativement)
- [GitHub CLI](https://cli.github.com/) (optionnel)

Détail complet et points d'attention machine-spécifiques : [docs/deploiement-local.md](docs/deploiement-local.md).

## Structure du dépôt

```
Locatic/
├── .github/workflows/     # Pipeline CI GitHub Actions
├── Locatic.Domain/        # Entités métier
├── Locatic.Application/   # Services et DTOs
├── Locatic.Infrastructure/# EF Core, repositories, migrations SQLite
├── Locatic.Web/            # Application ASP.NET Core MVC + Dockerfile
├── Locatic.Tests/         # Tests automatisés (xUnit)
├── infra/terraform/       # Infrastructure locale (namespace, PVC SQLite)
├── ansible/               # Orchestration du déploiement local
├── k8s/base/               # Manifests Kubernetes de l'application et de Nginx
├── k8s/monitoring/        # Manifests Prometheus, Grafana, kube-state-metrics
└── docs/                   # Documentation détaillée
```

## Démarrage rapide (local, sans conteneur)

```
dotnet restore
dotnet build
dotnet test
dotnet run --project Locatic.Web
```

## Démarrage rapide (conteneur Docker)

```
docker build -t locatic:local .
docker run --rm -p 8080:8080 -v locatic_data:/data locatic:local
curl http://localhost:8080/health
```

## Déploiement complet sur minikube

Voir [docs/deploiement-local.md](docs/deploiement-local.md) pour la procédure détaillée. En résumé :

```
minikube start --driver=docker
cd infra/terraform && terraform init && terraform apply && cd ../..
cd ansible && ansible-playbook -i inventory.ini deploy.yml
```

## Pull Requests et CI/CD

La branche `main` est protégée : toute modification passe par une Pull Request, avec deux checks obligatoires avant merge :

- **Build & Test** : restauration, lint (`dotnet format`), build, tests unitaires
- **Docker Build & Security Scan** : build de l'image Docker et scan de vulnérabilités (Trivy)

Un troisième job, **Publish image to GHCR**, ne s'exécute que sur push vers `main` (jamais sur une PR) et publie l'image sur `ghcr.io/franckevan/locatic`. Le pipeline GitHub s'arrête volontairement après la publication de l'image : le déploiement sur minikube est déclenché localement (Terraform puis Ansible), pas depuis GitHub Actions. Détails : [docs/ci-cd.md](docs/ci-cd.md).

## Documentation détaillée

- [docs/architecture.md](docs/architecture.md) — schéma d'ensemble, rôle de chaque composant
- [docs/ci-cd.md](docs/ci-cd.md) — pipeline GitHub Actions, règles de branche, secrets
- [docs/deploiement-local.md](docs/deploiement-local.md) — procédure pas à pas sur minikube
- [docs/terraform.md](docs/terraform.md) — ressources, variables, outputs, état
- [docs/ansible.md](docs/ansible.md) — playbook, variables, dépendance à Terraform
- [docs/kubernetes.md](docs/kubernetes.md) — manifests, configuration, Nginx
- [docs/helm.md](docs/helm.md) — bonus non réalisé, alternative retenue
- [docs/monitoring.md](docs/monitoring.md) — Prometheus, Grafana, dashboard, alertes
- [docs/exploitation.md](docs/exploitation.md) — vérifications, logs, rollback, problèmes fréquents
- [docs/preuves/](docs/preuves/) — captures d'écran des étapes clés

## Limites connues

- Les clés de protection des données ASP.NET (DataProtection) ne sont pas persistées entre redémarrages de conteneur (non bloquant pour ce projet, pas de cookies d'authentification sensibles).
- Pas d'Alertmanager : les alertes Prometheus sont visibles dans l'UI mais non routées vers un canal de notification.
- Chart Helm bonus non réalisé — voir [docs/helm.md](docs/helm.md) pour l'alternative retenue.
