<p align="center"><img src="assets/foundations-brick.webp" width="148" alt="Foundations"></p>

<h1 align="center">FOUNDATIONS · MLflow</h1>

<p align="center"><a href="../README.md">English</a> · <strong>Español</strong> · <a href="README.fr.md">Français</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.zh-CN.md">简体中文</a></p>

Registra experimentos con MLflow en Kubernetes. Inicia sesión con OpenID Connect, guarda los metadatos en PostgreSQL y almacena los artefactos en S3.

```mermaid
flowchart LR
    User --> MLflow
    MLflow --> OIDC
    MLflow --> PostgreSQL
    MLflow --> S3
```

## Prepara el entorno

Crea una base de datos PostgreSQL y un bucket de S3. El usuario de la base de datos necesita permisos para crear esquemas y ejecutar migraciones. Concede a la cuenta de servicio de MLflow acceso al prefijo de los artefactos. Si usas IRSA en EKS, indica el rol en las anotaciones de la cuenta de servicio.

Registra el cliente OIDC con la URL de retorno `https://<host>/callback`. Ajusta el emisor, el identificador del cliente y los grupos a tu proveedor. Define el nombre de host público en `config.host` o en el primer host del Ingress. El Ingress está desactivado por defecto. Configura HTTPS y el rango de proxies de confianza antes de habilitar el acceso.

## Configura las credenciales

Con la configuración predeterminada, External Secrets Operator lee las siguientes propiedades JSON de AWS Secrets Manager. Define el nombre y el tipo de almacén y los nombres de los secretos remotos en los valores del chart. Para usar un Secret de Kubernetes existente, establece `enabled` en `false` en su asignación y proporciona las claves de destino indicadas.

| Secreto de AWS → Secret de Kubernetes | Propiedad de AWS → clave de Kubernetes |
| --- | --- |
| `mlflow/database` → `mlflow-db` | `hostname` → `PGHOST`, `port` → `PGPORT`, `username` → `PGUSER`, `password` → `PGPASSWORD` |
| `mlflow/oidc` → `mlflow-oidc-credentials` | `MLFLOW_SSO_CLIENT_SECRET` → `OIDC_CLIENT_SECRET`, `MLFLOW_OIDC_SESSION_SECRET` → `SECRET_KEY` |

## Despliegue

Ajusta la región, la base de datos, el cliente OIDC, la URI de los artefactos y los recursos en los [valores del chart](../deploy/values.yaml). Crea un archivo de valores para tu entorno. Desde la raíz del repositorio, revisa el resultado y aplícalo al contexto elegido.

```sh
helmfile template --values mlflow.local.yaml
helmfile --kube-context "$KUBE_CONTEXT" sync --values mlflow.local.yaml
```

En Argo CD, usa `deploy` como ruta de origen de la Application, selecciona una revisión de Git y establece `mlflow` como namespace de destino. Pasa los mismos valores en `helm.valuesObject`. Crea el namespace previamente o activa `CreateNamespace=true`. Usa un solo método de despliegue por release.

## Verifica la instalación

Comprueba que los dos ExternalSecrets gestionados estén Ready y que los tres contenedores de inicio hayan terminado. Inicia sesión con un grupo autorizado, crea una ejecución, sube un artefacto y descárgalo. Por defecto, la limpieza semanal elimina los datos aptos que llevan más de 30 días marcados como eliminados.

## Licencia y avisos de terceros

[MIT](../LICENSE) · [MLflow / Apache-2.0](../THIRD_PARTY_NOTICES.md)
