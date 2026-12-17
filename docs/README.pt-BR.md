<p align="center"><img src="assets/foundations-brick.webp" width="148" alt="Foundations"></p>

<h1 align="center">FOUNDATIONS · MLflow</h1>

<p align="center"><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <strong>Português (Brasil)</strong> · <a href="README.zh-CN.md">简体中文</a></p>

Acompanhe experimentos com o MLflow no Kubernetes. Entre com OpenID Connect, guarde os metadados no PostgreSQL e armazene os artefatos no S3.

```mermaid
flowchart LR
    User --> MLflow
    MLflow --> OIDC
    MLflow --> PostgreSQL
    MLflow --> S3
```

## Prepare o ambiente

Crie um banco de dados PostgreSQL e um bucket do S3. Conceda ao usuário do banco permissão para criar esquemas e executar migrações. Dê à conta de serviço do MLflow acesso ao prefixo dos artefatos. Se usar IRSA no EKS, informe a função IAM nas anotações da conta de serviço.

Cadastre o cliente OIDC com a URL de retorno `https://<host>/callback`. Configure o emissor, o ID do cliente e os grupos conforme o provedor. Defina o host público em `config.host` ou no primeiro host do Ingress. O Ingress vem desativado. Configure HTTPS e a faixa de proxies confiáveis antes de liberar o acesso.

## Configure as credenciais

Com os mapeamentos padrão, o External Secrets Operator lê as seguintes propriedades JSON do AWS Secrets Manager. Defina o nome e o tipo do repositório de segredos e os nomes dos segredos remotos nos valores do chart. Para usar um Secret do Kubernetes existente, defina `enabled` como `false` no mapeamento e forneça as chaves de destino indicadas abaixo.

| Segredo AWS → Secret do Kubernetes | Propriedade AWS → chave do Kubernetes |
| --- | --- |
| `mlflow/database` → `mlflow-db` | `hostname` → `PGHOST`, `port` → `PGPORT`, `username` → `PGUSER`, `password` → `PGPASSWORD` |
| `mlflow/oidc` → `mlflow-oidc-credentials` | `MLFLOW_SSO_CLIENT_SECRET` → `OIDC_CLIENT_SECRET`, `MLFLOW_OIDC_SESSION_SECRET` → `SECRET_KEY` |

## Implantação

Nos [valores do chart](../deploy/values.yaml), configure a região, o banco de dados, o cliente OIDC, a URI dos artefatos e os recursos. Crie um arquivo de valores para o seu ambiente. Na raiz do repositório, confira os manifestos e aplique a configuração ao contexto desejado.

```sh
helmfile template --values mlflow.local.yaml
helmfile --kube-context "$KUBE_CONTEXT" sync --values mlflow.local.yaml
```

No Argo CD, defina `deploy` como caminho de origem da Application, escolha uma revisão do Git e use `mlflow` como namespace de destino. Passe os mesmos valores por `helm.valuesObject`. Crie o namespace antes ou ative `CreateNamespace=true`. Use um único método de implantação por release.

## Verifique a instalação

Verifique se os dois ExternalSecrets gerenciados estão Ready e se os três contêineres de inicialização terminaram. Entre com um grupo autorizado, crie uma execução, envie um artefato e baixe-o. Por padrão, a limpeza semanal remove os dados elegíveis marcados como excluídos há mais de 30 dias.

## Licença e avisos de terceiros

[MIT](../LICENSE) · [MLflow / Apache-2.0](../THIRD_PARTY_NOTICES.md)
