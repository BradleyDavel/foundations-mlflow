<p align="center"><img src="docs/assets/foundations-brick.webp" width="148" alt="Foundations"></p>

<h1 align="center">FOUNDATIONS · MLflow</h1>

<p align="center"><strong>English</strong> · <a href="docs/README.es.md">Español</a> · <a href="docs/README.fr.md">Français</a> · <a href="docs/README.pt-BR.md">Português (Brasil)</a> · <a href="docs/README.zh-CN.md">简体中文</a></p>

Track experiments in MLflow on Kubernetes. Sign in with OpenID Connect, store run metadata in PostgreSQL and save artifacts in S3.

```mermaid
flowchart LR
    User --> MLflow
    MLflow --> OIDC
    MLflow --> PostgreSQL
    MLflow --> S3
```

## Prepare your environment

Provision a PostgreSQL database and an S3 bucket. Give the database user permission to create schemas and run migrations. Grant the MLflow service account access to the artifact prefix. On EKS, configure the IRSA role through service account annotations if you use IRSA.

Register the OIDC client with the callback `https://<host>/callback`. Configure the issuer, client ID and group names to match your provider. Set the public hostname with `config.host` or the first ingress host. Ingress is disabled by default. Configure HTTPS and the trusted proxy range before enabling access.

## Configure credentials

With the default mappings, External Secrets Operator reads the following JSON properties from AWS Secrets Manager. Set the store name, kind and remote secret names in the chart values. To supply an existing Kubernetes Secret, set its mapping’s `enabled` field to `false` and supply the target keys listed below.

| AWS secret → Kubernetes Secret | AWS property → Kubernetes key |
| --- | --- |
| `mlflow/database` → `mlflow-db` | `hostname` → `PGHOST`, `port` → `PGPORT`, `username` → `PGUSER`, `password` → `PGPASSWORD` |
| `mlflow/oidc` → `mlflow-oidc-credentials` | `MLFLOW_SSO_CLIENT_SECRET` → `OIDC_CLIENT_SECRET`, `MLFLOW_OIDC_SESSION_SECRET` → `SECRET_KEY` |

## Deploy

Use the [chart values](deploy/values.yaml) to set the region, database, OIDC client, artifact URI and workload settings. Create an environment override file with your settings. From the repository root, preview and apply it to the intended context.

```sh
helmfile template --values mlflow.local.yaml
helmfile --kube-context "$KUBE_CONTEXT" sync --values mlflow.local.yaml
```

With Argo CD, set the Application source path to `deploy`, select a Git revision, and set the destination namespace to `mlflow`. Supply the same overrides through `helm.valuesObject`. Create the namespace first or enable `CreateNamespace=true`. Choose one deployment method per release.

## Upgrade from MLflow 3.17 / OIDC 9

Snapshot the tracking and OIDC schemas before upgrading. The chart runs both
migrations before starting the new server. OIDC 11 manages prompt permissions
separately from registered-model permissions. Review existing group grants and
explicitly assign equivalent prompt permissions for anyone who previously
relied on model-pattern grants. Check representative sign-ins and effective
access before opening the upgraded service to users.

## Verify the installation

Check that both managed ExternalSecrets are Ready and that the three init containers completed. Sign in with a mapped group, create a run, upload an artifact and download it again. The default garbage collection job runs weekly and removes eligible soft-deleted data older than 30 days.

## License and third-party notices

[MIT](LICENSE) · [MLflow / Apache-2.0](THIRD_PARTY_NOTICES.md)
