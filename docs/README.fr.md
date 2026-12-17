<p align="center"><img src="assets/foundations-brick.webp" width="148" alt="Foundations"></p>

<h1 align="center">FOUNDATIONS · MLflow</h1>

<p align="center"><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <strong>Français</strong> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.zh-CN.md">简体中文</a></p>

Suivez vos expériences avec MLflow sur Kubernetes. Connectez-vous avec OpenID Connect, conservez les métadonnées dans PostgreSQL et stockez les artefacts dans S3.

```mermaid
flowchart LR
    User --> MLflow
    MLflow --> OIDC
    MLflow --> PostgreSQL
    MLflow --> S3
```

## Préparer l’environnement

Créez une base PostgreSQL et un compartiment S3. Autorisez le compte de base de données à créer des schémas et à exécuter les migrations. Accordez au compte de service MLflow l’accès au préfixe des artefacts. Si vous utilisez IRSA sur EKS, indiquez le rôle dans les annotations du compte de service.

Enregistrez le client OIDC avec l’URL de rappel `https://<host>/callback`. Renseignez l’émetteur, l’identifiant du client et les groupes de votre fournisseur. Indiquez le nom d’hôte public dans `config.host` ou comme premier hôte de l’Ingress. L’Ingress est désactivé par défaut. Configurez HTTPS et la plage des proxys de confiance avant d’ouvrir l’accès.

## Configurer les identifiants

Par défaut, External Secrets Operator lit les propriétés JSON suivantes dans AWS Secrets Manager. Renseignez le nom et le type du magasin ainsi que les noms des secrets distants dans les valeurs du chart. Pour utiliser un Secret Kubernetes existant, réglez son champ `enabled` sur `false` et fournissez les clés de destination indiquées.

| Secret AWS → Secret Kubernetes | Propriété AWS → clé Kubernetes |
| --- | --- |
| `mlflow/database` → `mlflow-db` | `hostname` → `PGHOST`, `port` → `PGPORT`, `username` → `PGUSER`, `password` → `PGPASSWORD` |
| `mlflow/oidc` → `mlflow-oidc-credentials` | `MLFLOW_SSO_CLIENT_SECRET` → `OIDC_CLIENT_SECRET`, `MLFLOW_OIDC_SESSION_SECRET` → `SECRET_KEY` |

## Déployer

Réglez la région, la base de données, le client OIDC, l’URI des artefacts et les ressources dans les [valeurs du chart](../deploy/values.yaml). Créez un fichier de valeurs pour votre environnement. Depuis la racine du dépôt, vérifiez le rendu et appliquez-le au contexte choisi.

```sh
helmfile template --values mlflow.local.yaml
helmfile --kube-context "$KUBE_CONTEXT" sync --values mlflow.local.yaml
```

Dans Argo CD, indiquez `deploy` comme chemin source de l’Application, choisissez une révision Git et utilisez le namespace de destination `mlflow`. Passez les mêmes valeurs dans `helm.valuesObject`. Créez le namespace au préalable ou activez `CreateNamespace=true`. Utilisez une seule méthode de déploiement par release.

## Vérifier l’installation

Vérifiez que les deux ExternalSecrets gérés sont Ready et que les trois conteneurs d’initialisation ont terminé. Connectez-vous avec un groupe autorisé, créez une exécution, chargez un artefact puis téléchargez-le. Par défaut, le nettoyage hebdomadaire purge les données admissibles marquées comme supprimées depuis plus de 30 jours.

## Licence et mentions des tiers

[MIT](../LICENSE) · [MLflow / Apache-2.0](../THIRD_PARTY_NOTICES.md)
