<p align="center"><img src="assets/foundations-brick.webp" width="148" alt="Foundations"></p>

<h1 align="center">FOUNDATIONS · MLflow</h1>

<p align="center"><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <strong>简体中文</strong></p>

在 Kubernetes 上使用 MLflow 跟踪实验。通过 OpenID Connect 登录，将运行元数据存入 PostgreSQL，并将实验产物保存到 S3。

```mermaid
flowchart LR
    User --> MLflow
    MLflow --> OIDC
    MLflow --> PostgreSQL
    MLflow --> S3
```

## 准备环境

创建 PostgreSQL 数据库和 S3 存储桶。授予数据库用户创建模式和执行迁移的权限，并授予 MLflow 服务账户访问 S3 产物前缀的权限。如果在 EKS 上使用 IRSA，请在服务账户注解中配置 IAM 角色。

注册 OIDC 客户端，将回调地址设为 `https://<host>/callback`。根据身份提供方配置签发者、客户端 ID 和用户组。将公开访问的主机名填入 `config.host`，也可以使用 Ingress 的第一个主机名。Ingress 默认关闭。开放访问前，请配置 HTTPS 和受信任的代理地址范围。

## 配置凭据

使用默认映射时，External Secrets Operator 会从 AWS Secrets Manager 读取下列 JSON 属性。在 chart 配置中填写存储名称、类型和远程密钥名称。如需使用现有 Kubernetes Secret，请将对应映射的 `enabled` 设为 `false`，并提供下表中的目标键。

| AWS 密钥 → Kubernetes Secret | AWS 属性 → Kubernetes 键 |
| --- | --- |
| `mlflow/database` → `mlflow-db` | `hostname` → `PGHOST`, `port` → `PGPORT`, `username` → `PGUSER`, `password` → `PGPASSWORD` |
| `mlflow/oidc` → `mlflow-oidc-credentials` | `MLFLOW_SSO_CLIENT_SECRET` → `OIDC_CLIENT_SECRET`, `MLFLOW_OIDC_SESSION_SECRET` → `SECRET_KEY` |

## 部署

在 [chart 配置](../deploy/values.yaml)中设置区域、数据库、OIDC 客户端、产物 URI 和工作负载资源。为当前环境创建覆盖文件，然后在仓库根目录预览清单并将其应用到目标上下文。

```sh
helmfile template --values mlflow.local.yaml
helmfile --kube-context "$KUBE_CONTEXT" sync --values mlflow.local.yaml
```

使用 Argo CD 时，将 Application 的源路径设为 `deploy`，选择 Git 版本，并将目标命名空间设为 `mlflow`。通过 `helm.valuesObject` 传入相同的覆盖值。请提前创建命名空间，或启用 `CreateNamespace=true`。每个 release 选择一种部署方式。

## 验证安装

确认两个由 chart 管理的 ExternalSecret 均为 Ready，并确认三个初始化容器均已完成。用获授权的用户组登录，创建一次运行，上传产物后再将其下载。默认的清理任务每周运行一次，永久清除已软删除超过 30 天且符合条件的数据。

## 许可证与第三方声明

[MIT](../LICENSE) · [MLflow / Apache-2.0](../THIRD_PARTY_NOTICES.md)
