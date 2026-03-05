# Langfuse Helm Chart for Azure AKS

Helm chart for deploying [Langfuse](https://langfuse.com) - an open-source LLM Engineering Platform for monitoring and debugging LLM applications - on Azure Kubernetes Service (AKS) with Istio service mesh.

## Components

- **langfuse-web**: Web UI and API server (port 3000)
- **langfuse-worker**: Background worker for processing tasks
- **PostgreSQL**: Relational database (embedded Bitnami or Azure Database for PostgreSQL Flexible Server)
- **ClickHouse**: OLAP analytics database for traces and observations (Altinity Operator)
- **Redis**: Cache and queues (embedded Bitnami or Azure Cache for Redis)
- **Object Storage**: Event storage (embedded MinIO, Azure Blob Storage, or S3-compatible)

## Dependencies

Chart uses the following Bitnami subcharts (all optional, can be replaced with managed Azure services):

```yaml
dependencies:
  - postgresql: 16.4.9  # Condition: postgresql.deploy
  - redis: 23.2.2       # Condition: redis.deploy
  - minio: 14.10.5      # Condition: s3.deploy (alias: s3)
  - common: 2.30.0      # Bitnami common helpers
```

**ClickHouse** is deployed using the **Altinity ClickHouse Operator** (not a Bitnami subchart). The `ClickHouseInstallation` CRD is created via `templates/clickhouse.yaml`.

## Prerequisites

1. Azure Kubernetes Service (AKS) cluster 1.24+
2. Helm 3.8+
3. **Altinity ClickHouse Operator** installed in the cluster
4. Istio service mesh installed (if `istio.enabled: true`)
5. Prometheus Operator installed (if `serviceMonitor.enabled: true`)

### Install Altinity ClickHouse Operator

```bash
kubectl apply -f https://github.com/Altinity/clickhouse-operator/raw/master/deploy/operator/clickhouse-operator-install-bundle.yaml
```

### Install Istio

```bash
istioctl install --set profile=default
```

## Quick Start (Dev with Embedded Dependencies)

For a quick development setup using embedded PostgreSQL, Redis, and MinIO:

```bash
helm dependency update

helm install langfuse . \
  -n langfuse --create-namespace \
  -f values-example-dev.yaml \
  --set secrets.salt="$(openssl rand -base64 32)" \
  --set secrets.encryptionKey="$(openssl rand -hex 32)" \
  --set secrets.nextauthSecret="$(openssl rand -hex 32)" \
  --set secrets.database.password="langfuse123" \
  --set secrets.clickhouse.password="langfuse123"
```

## Production Setup (Azure Managed Services)

### 1. Prepare Azure Resources

```bash
RG="rg-langfuse"
LOCATION="westeurope"
AKS_CLUSTER="aks-langfuse"

az group create --name $RG --location $LOCATION

az aks create \
  --resource-group $RG \
  --name $AKS_CLUSTER \
  --enable-oidc-issuer \
  --enable-workload-identity \
  --node-count 3

az aks get-credentials --resource-group $RG --name $AKS_CLUSTER
```

### 2. Azure Database for PostgreSQL Flexible Server

```bash
az postgres flexible-server create \
  --name langfuse-postgres \
  --resource-group $RG \
  --location $LOCATION \
  --admin-user langfuse \
  --admin-password "YourStrongPassword" \
  --sku-name Standard_D2s_v3 \
  --version 16

az postgres flexible-server db create \
  --server-name langfuse-postgres \
  --resource-group $RG \
  --database-name langfuse
```

### 3. Azure Cache for Redis

```bash
az redis create \
  --name langfuse-redis \
  --resource-group $RG \
  --location $LOCATION \
  --sku Standard \
  --vm-size C1

REDIS_HOST=$(az redis show --name langfuse-redis --resource-group $RG --query hostName -o tsv)
REDIS_KEY=$(az redis list-keys --name langfuse-redis --resource-group $RG --query primaryKey -o tsv)
```

### 4. Azure Blob Storage

```bash
STORAGE_ACCOUNT="langfusestorage"

az storage account create \
  --name $STORAGE_ACCOUNT \
  --resource-group $RG \
  --location $LOCATION \
  --sku Standard_LRS

az storage container create \
  --name langfuse \
  --account-name $STORAGE_ACCOUNT
```

When `s3.storageProvider: "azure"`, the chart activates Langfuse's native Azure Blob adapter via `LANGFUSE_USE_AZURE_BLOB=true`. The same `LANGFUSE_S3_*` env vars are used, but with Azure credentials:

| values.yaml field | Azure meaning | Example |
|-------------------|--------------|---------|
| `s3.bucket` | Blob container name | `langfuse` |
| `s3.endpoint` | Storage account endpoint | `https://youraccount.blob.core.windows.net` |
| `secrets.s3.accessKeyId` | Storage Account Name | `youraccount` |
| `secrets.s3.secretAccessKey` | Storage Account Key | `<base64-encoded-key>` |

For Azure Workload Identity (recommended for production), set `serviceAccount.useWorkloadIdentity: true` — static credentials are not needed.

### 5. Azure Workload Identity (Optional, replaces static credentials)

```bash
AKS_OIDC_ISSUER=$(az aks show --name $AKS_CLUSTER --resource-group $RG --query "oidcIssuerProfile.issuerUrl" -o tsv)
NAMESPACE="langfuse"
SA_NAME="langfuse"

az identity create --name langfuse-identity --resource-group $RG
CLIENT_ID=$(az identity show --name langfuse-identity --resource-group $RG --query clientId -o tsv)

az role assignment create \
  --role "Storage Blob Data Contributor" \
  --assignee $CLIENT_ID \
  --scope "/subscriptions/$(az account show --query id -o tsv)/resourceGroups/$RG/providers/Microsoft.Storage/storageAccounts/$STORAGE_ACCOUNT"

az identity federated-credential create \
  --name langfuse-federated \
  --identity-name langfuse-identity \
  --resource-group $RG \
  --issuer $AKS_OIDC_ISSUER \
  --subject "system:serviceaccount:${NAMESPACE}:${SA_NAME}"
```

Then set in your prod values file:
```yaml
serviceAccount:
  annotations:
    azure.workload.identity/client-id: "<CLIENT_ID>"
  useWorkloadIdentity: true
```

### 6. Create Secrets

```bash
kubectl create namespace langfuse

kubectl create secret generic langfuse-overrides \
  --namespace langfuse \
  --from-literal=salt="$(openssl rand -base64 32)" \
  --from-literal=encryptionKey="$(openssl rand -hex 32)" \
  --from-literal=nextauthSecret="$(openssl rand -hex 32)"
```

### 7. Install

```bash
helm dependency update

helm install langfuse . \
  -n langfuse \
  -f values-example-prod.yaml \
  --set postgresql.host="langfuse-postgres.postgres.database.azure.com" \
  --set secrets.database.username="langfuse" \
  --set secrets.database.password="YourPostgresPassword" \
  --set secrets.clickhouse.password="ClickHousePassword" \
  --set redis.host="$REDIS_HOST" \
  --set redis.tlsEnabled=true \
  --set secrets.redis.password="$REDIS_KEY" \
  --set s3.storageProvider="azure" \
  --set s3.bucket="langfuse" \
  --set s3.endpoint="https://${STORAGE_ACCOUNT}.blob.core.windows.net" \
  --set secrets.s3.accessKeyId="$STORAGE_ACCOUNT" \
  --set secrets.s3.secretAccessKey="$(az storage account keys list --account-name $STORAGE_ACCOUNT --resource-group $RG --query '[0].value' -o tsv)" \
  --set secrets.salt="$(openssl rand -base64 32)" \
  --set secrets.encryptionKey="$(openssl rand -hex 32)" \
  --set secrets.nextauthSecret="$(openssl rand -hex 32)"
```

## Secrets Management

Secrets are managed as Kubernetes Secrets created by this chart via `templates/env_secret.yaml`.

```bash
kubectl create secret generic langfuse-env \
  --namespace langfuse \
  --from-literal=SALT="..." \
  --from-literal=ENCRYPTION_KEY="..."
```

For production, consider **Azure Key Vault** with the [External Secrets Operator](https://external-secrets.io/) to sync secrets from Azure Key Vault into Kubernetes Secrets.

## Istio Integration

Enable Istio in your values file:

```yaml
istio:
  enabled: true
  mtls:
    mode: STRICT
```

This chart creates:
- **PeerAuthentication**: Enforces mTLS between services
- **DestinationRule**: Configures connection pooling and mTLS for the web service
- **VirtualService**: Routes external traffic via Istio IngressGateway (when `ingress.enabled: true`)
- Pod annotations `sidecar.istio.io/inject: "true"` on all pods

### Istio Gateway Example

```yaml
ingress:
  enabled: true
  hosts:
    - "langfuse.example.com"
  gateways:
    - "istio-system/your-gateway"
  path: /
```

## Configuration Reference

| Parameter | Description | Default |
|-----------|-------------|---------|
| `image.name` | Langfuse web image | `ghcr.io/langfuse/langfuse` |
| `image.tag` | Image tag | `latest` |
| `workerImage.name` | Langfuse worker image | `ghcr.io/langfuse/langfuse-worker` |
| `nodeSelector` | Pod node selector | `{}` |
| `serviceAccount.create` | Create ServiceAccount | `true` |
| `serviceAccount.annotations` | ServiceAccount annotations (Azure WI) | `{}` |
| `serviceAccount.useWorkloadIdentity` | Skip static credentials | `false` |
| `istio.enabled` | Enable Istio resources | `false` |
| `istio.mtls.mode` | mTLS mode: STRICT, PERMISSIVE, DISABLE | `STRICT` |
| `langfuse.web.replicas` | Web pod replicas | `2` |
| `langfuse.worker.replicas` | Worker pod replicas | `1` |
| `langfuse.nextauth.url` | Public URL for NextAuth | `""` |
| `postgresql.deploy` | Deploy embedded PostgreSQL | `false` |
| `postgresql.host` | External PostgreSQL host | `""` |
| `clickhouse.enabled` | Deploy ClickHouse via Altinity | `true` |
| `clickhouse.replicasCount` | ClickHouse replicas | `1` |
| `redis.deploy` | Deploy embedded Redis | `true` |
| `redis.host` | External Redis host | `""` |
| `redis.tlsEnabled` | Enable TLS for Redis (required for Azure Cache) | `false` |
| `s3.deploy` | Deploy embedded MinIO | `false` |
| `s3.storageProvider` | Storage provider: `s3` or `azure` | `s3` |
| `s3.bucket` | S3 bucket name or Azure Blob container name | `""` |
| `s3.region` | S3 region (not needed for Azure) | `""` |
| `s3.endpoint` | S3 endpoint or Azure: `https://<account>.blob.core.windows.net` | `""` |
| `s3.forcePathStyle` | Force path-style S3 URLs (required for MinIO) | `false` |
| `secrets.s3.accessKeyId` | S3 Access Key ID or Azure Storage Account Name | `""` |
| `secrets.s3.secretAccessKey` | S3 Secret Access Key or Azure Storage Account Key | `""` |
| `global.storageClass` | StorageClass for PVCs | `""` |

## ClickHouse Setup

ClickHouse is deployed using the **Altinity ClickHouse Operator** - a cloud-agnostic approach that works on any Kubernetes cluster.

### Dev (Single Instance)
```yaml
clickhouse:
  enabled: true
  replicasCount: 1
  clusterEnabled: false
  zookeeper:
    enabled: false
```

### Prod (HA with ZooKeeper)
```yaml
clickhouse:
  enabled: true
  replicasCount: 3
  clusterEnabled: true
  zookeeper:
    enabled: true
    nodes:
      - host: "zookeeper-0.zookeeper-headless"
      - host: "zookeeper-1.zookeeper-headless"
      - host: "zookeeper-2.zookeeper-headless"
```

**Important**: ClickHouse password must not contain special characters (`%`, `@`, `:`, `+`, `=`).

## Monitoring

Chart creates a `ServiceMonitor` for Prometheus scraping when `serviceMonitor.enabled: true`:

- **Endpoint**: `/api/public/metrics`
- **Interval**: 30s
- **Port**: http (3000)

## Health Checks

- **Readiness**: `/api/public/health`
- **Liveness**: `/api/public/health`

## Troubleshooting

### Check Pod Status

```bash
kubectl get pods -n langfuse -l app.kubernetes.io/name=langfuse
```

### Logs

```bash
kubectl logs -n langfuse -l app.kubernetes.io/component=web --tail=100 -f
kubectl logs -n langfuse -l app.kubernetes.io/component=worker --tail=100 -f
```

### Check Secrets

```bash
kubectl get secret langfuse-env -n langfuse -o yaml
```

### ClickHouse Issues

**Binary checksum validation errors** (eBPF CNI plugins):
- `skip_binary_checksum_checks` is set to `true` in ClickHouse config
- Reference: https://github.com/ClickHouse/ClickHouse/issues/71417

**Migration issues**:
- Langfuse uses `golang-migrate` requiring ClickHouse native protocol (port 9000)
- Migration URL format: `clickhouse://host:9000/database`

### Redis TLS (Azure Cache for Redis)

Azure Cache for Redis requires TLS on port 6380:

```yaml
redis:
  deploy: false
  host: "your-cache.redis.cache.windows.net"
  port: 6380
  tlsEnabled: true
```

### Istio Sidecar Not Injected

Ensure the namespace has the Istio injection label:

```bash
kubectl label namespace langfuse istio-injection=enabled
```

## Architecture Decisions

### Altinity ClickHouse Operator

Altinity ClickHouse Operator is used instead of a Bitnami subchart because it provides:
- Native ClickHouse cluster management (shards, replicas, ZooKeeper)
- Production-grade HA configuration
- Better integration with Kubernetes StatefulSets

### Azure Workload Identity vs Static Credentials

Azure Workload Identity is preferred for production because:
- No long-lived credentials in Kubernetes Secrets
- Automatic token rotation
- Fine-grained RBAC via Azure RBAC

Set `serviceAccount.useWorkloadIdentity: true` and configure the federated identity credential as described in the Production Setup section.

## Links

- [Langfuse Documentation](https://langfuse.com/docs)
- [Langfuse GitHub](https://github.com/langfuse/langfuse)
- [Langfuse Kubernetes Chart](https://github.com/langfuse/langfuse-k8s)
- [Altinity ClickHouse Operator](https://github.com/Altinity/clickhouse-operator)
- [Azure Database for PostgreSQL](https://learn.microsoft.com/azure/postgresql/)
- [Azure Cache for Redis](https://learn.microsoft.com/azure/azure-cache-for-redis/)
- [Azure Blob Storage](https://learn.microsoft.com/azure/storage/blobs/)
- [Azure Workload Identity](https://learn.microsoft.com/azure/aks/workload-identity-overview)
- [Istio on AKS](https://learn.microsoft.com/azure/aks/istio-about)
