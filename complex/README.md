

# complex

![Version: 1.15.1](https://img.shields.io/badge/Version-1.15.1-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square)

For deploying applications, consumers and cronjobs

**Homepage:** <https://github.com/cookielab/helm-charts/tree/main/complex>

## Features

The **complex** Helm chart provides a comprehensive solution for deploying containerized applications with:

- **ConfigMap integration**: Environment variables and file mounting from ConfigMaps
- **Secret integration**: Environment variables and file mounting from Secrets 
- **ExternalSecret integration**: Generate External Secrets Operator resources
- **Volume mounts**: Mount ConfigMaps and Secrets as files with custom paths
- **Persistent storage**: Create new PVCs or reference existing ones for shared storage (EFS)
- **Consumer workloads**: Support for consumer-type deployments
- **CronJob support**: Scheduled job execution
- **Enterprise features**: Immutable ConfigMaps, custom labels/annotations
- **GitLab integration**: Built-in GitLab CI/CD support via lib-gitlab dependency
- **Kubernetes best practices**: Following cloud-native patterns via lib-kubernetes
- **Prometheus monitoring**: Integrated metrics and alerting via lib-prometheus

## Component Types

The chart supports multiple component types for different workload patterns:

### 1. HTTP Components (`type: http`)
Web services and APIs with HTTP endpoints.

**Creates**: Deployment, Service, optionally Ingress, HPA, Target Groups

### 2. HTTP Internal Components (`type: http-internal`)
Internal web services and APIs that are not exposed externally.

**Creates**: Deployment, Service, optionally HPA (does not create Ingress or Target Groups)

### 3. Consumer Components (`type: consumer`)
Background workers that process messages from queues.

**Creates**: Deployment, optionally KEDA ScaledObject for auto-scaling

Set `keda.scalingModifiers` (KEDA 2.12 or newer) to scale by a formula, which refers
to triggers by their `name`. For example, run one pod for each message and keep two
spare pods:

```yaml
components:
  worker:
    type: consumer
    keda:
      minReplicaCount: 2
      maxReplicaCount: 20
      scalingModifiers:
        formula: "queue + 2"
        target: "1"
      triggers:
        - type: aws-sqs-queue
          name: queue
          queueURLFromEnv: SQS_QUEUE
          queueLength: 1
    # Configure the image, command and envs as usual.
```

### 4. CronJob Components (`type: cronjob`)
Scheduled tasks that run periodically.

**Creates**: CronJob

### 5. Pre-Job Components (`type: pre-job`)
One-time jobs that run before the main application (e.g., migrations).

**Creates**: Job

Set `activeDeadlineSeconds` to give the Job a deadline. Kubernetes then terminates
its pods and marks the Job failed when it is still active after that time, so a
hung migration fails the release instead of blocking it. Without it the Job has
no deadline.

```yaml
components:
  migrate:
    type: pre-job
    command: ["bin/migrate"]
    activeDeadlineSeconds: 300
```

### 6. Ingress Components (`type: ingress`)
Standalone ingress resources that route to external services without creating deployments.

**Creates**: Ingress only (no Deployment or Service)

**Use Cases**:
- API documentation aggregators
- Reverse proxy configurations
- Routing to services managed by other charts
- Multiple ingress resources with different authentication

**Key Features**:
- Route to external services using `externalService` field in paths
- Create multiple independent ingress resources (one per component)
- Full support for AWS ALB and NGINX ingress controllers
- Custom annotations for authentication (OIDC, etc.)
- Support for multiple hosts and TLS configurations

**Example**:
```yaml
components:
  api-docs-aggregator:
    type: ingress
    ingress:
      className: alb
      annotations:
        alb.ingress.kubernetes.io/scheme: internet-facing
        alb.ingress.kubernetes.io/healthcheck-path: "/-/health"
      hosts:
        - host: docs.example.com
          paths:
            - path: /docs/service1
              pathType: Prefix
              externalService: service1-svc
              port: 80
            - path: /docs/service2
              pathType: Prefix
              externalService: service2-svc
              port: 8080
```

See `testing-values/values-ingress-only.yaml` for complete examples including:
- Multiple ingress resources with different authentication
- OIDC/SSO integration
- Multi-domain routing
- Path-based routing patterns

## Service ports and workload settings

`components.<name>.ports[].port` remains the container port. HTTP components can set
`servicePort` to expose a different Service port, and `targetPort` to select a
numeric or named container port. Both default to `port`, preserving existing
values. Set ingress paths' `servicePort` to the exposed Service port when using an override.

`global.podSecurityContext` provides Pod-level defaults for Deployments, consumers,
CronJobs and pre-jobs. `components.<name>.podSecurityContext` merges over those
defaults, with each component field replacing the corresponding global field,
including nested objects such as `seccompProfile`. This is separate from the
existing `components.<name>.securityContext`, which still configures only the
application container.

Use `components.<name>.annotations` for annotations on that component's Deployment,
Job or CronJob metadata. They merge over `global.metadata.annotations` at the
workload root only. They do not propagate to Pod templates, inner CronJob Jobs,
Services or other components. Global annotations keep their existing scope.

Set `components.<name>.terminationGracePeriodSeconds` to change how long the pods
of a component get to stop: the time between the termination signal and the kill
signal, which includes a `preStop` hook. It applies to Deployments, consumers,
CronJobs and pre-jobs and defaults to 120 seconds.

```yaml
components:
  api:
    type: http
    terminationGracePeriodSeconds: 60
    # Configure the image, ports and probes as usual.
```

For example, expose a non-root worker on Service port 443, let it read a group-owned
Secret volume, and opt only this Deployment into Infisical credential reloads:

```yaml
components:
  worker:
    type: http-internal
    replicas: 1
    ports:
      - name: runner
        port: 3443
        servicePort: 443
        targetPort: runner
    podSecurityContext:
      fsGroup: 1000
    securityContext:
      runAsUser: 1000
      runAsNonRoot: true
    annotations:
      secrets.infisical.com/auto-reload: "true"
    # Configure the worker's image, probes and Secret imports as usual.
```

## Traefik Middlewares

The chart supports defining Traefik Middleware resources at both global and component levels.

> **Note**: To use this feature, the Traefik Custom Resource Definitions (CRDs) must be installed in the cluster.
> See [Traefik CRD Documentation](https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-crd/) for details.
> See [Traefik Middleware Documentation](https://doc.traefik.io/traefik/reference/routing-configuration/kubernetes/crd/http/middleware/) for details.

### Defining Middlewares

**Global Middlewares** (`global.traefikMiddlewares`) are created once and can be referenced by any component:

```yaml
global:
  traefikMiddlewares:
    - name: security-headers
      spec:
        headers:
          stsSeconds: 31536000
          stsIncludeSubdomains: true
```

**Component Middlewares** (`components.<name>.traefikMiddlewares`) are created for that specific component:

```yaml
components:
  api:
    traefikMiddlewares:
      - name: strip-prefix
        spec:
          stripPrefix:
            prefixes:
              - /api
```

### Referencing Middlewares in Ingress

Use `ingress.traefikMiddlewareRefs` to apply middlewares to an ingress (sets `traefik.ingress.kubernetes.io/router.middlewares` annotation):

```yaml
components:
  api:
    ingress:
      className: traefik
      hosts:
        - host: api.example.com
          paths:
            - path: /
              pathType: Prefix
              servicePort: 8080
      traefikMiddlewareRefs:
        - global:security-headers    # Reference global middleware
        - strip-prefix               # Reference component middleware
        - auth@file                  # External middleware reference
    traefikMiddlewares:
      - name: strip-prefix
        spec:
          stripPrefix:
            prefixes:
              - /api
```

**Reference formats:**
- `global:<name>` - Global middleware (e.g., `global:security-headers`), resolved to the `<release>-<name>` Middleware the chart renders
- `<name>` - Component middleware (e.g., `strip-prefix`), resolved to `<release>-<component>-<name>`; a name that matches no middleware defined in the chart is taken as an existing Middleware resource called `<name>` in the release namespace
- `<name>@<provider>` - External reference (e.g., `auth@file`, `other-middleware@kubernetescrd`), passed through unchanged

The chart translates the first two forms to the Traefik kubernetescrd address `<namespace>-<Middleware name>@kubernetescrd`.

## Init Containers

The chart supports defining init containers that run before the main container starts. Init containers are useful for:

- Running setup scripts or database migrations
- Waiting for dependent services to be ready
- Downloading configuration files or secrets
- Setting up volumes with proper permissions

### Defining Init Containers

Init containers are defined at the component level using `initContainers`:

```yaml
components:
  api:
    type: http
    ports:
      - port: 3000
    initContainers:
      wait-for-db:
        image:
          repository: busybox
          tag: "1.36"
        command:
          - sh
          - -c
          - |
            until nc -z postgres-service 5432; do
              echo "Waiting for database..."
              sleep 2
            done
        resources:
          requests:
            cpu: "50m"
            memory: "64M"
          limits:
            cpu: "100m"
            memory: "128M"
```

### Init Container Properties

Each init container supports the same properties as regular containers:

| Property | Description | Required |
|----------|-------------|----------|
| `image.repository` | Container image repository | Yes |
| `image.tag` | Container image tag | Yes |
| `image.pullPolicy` | Image pull policy (IfNotPresent, Always, Never) | No |
| `command` | Override container entrypoint | No |
| `args` | Arguments to the entrypoint | No |
| `envs.values` | Environment variables as key-value pairs | No |
| `envs.from.configMaps` | Load env vars from ConfigMaps | No |
| `envs.from.secrets` | Load env vars from Secrets | No |
| `resources` | CPU/memory requests and limits | No |
| `volumeMounts` | Mount ConfigMaps or Secrets as files | No |

## Configuration Structure

### Global vs Component-Specific Configuration

The chart uses a **two-level configuration system**:

1. **Global**: Default settings applied to all components
2. **Component-specific**: Overrides for individual components

**Component-specific settings always override global settings.**

### Environment Variables Priority

Environment variables are merged in the following order (later overrides earlier):

1. **Global values** (`global.container.envs.values`)
2. **Component-specific values** (`components.<n>.envs.values`)
3. **Global envFrom** (`global.container.envs.from.configMaps/secrets`)
4. **Component-specific envFrom** (`components.<n>.envs.from.configMaps/secrets`)

#### Priority Examples

**Example 1 - Component overrides Global:**
```yaml
global:
  container:
    envs:
      values:
        DATABASE_URL: "postgresql://global-db:5432/app"
        LOG_LEVEL: "info"

components:
  api:
    envs:
      values:
        DATABASE_URL: "postgresql://api-db:5432/api"  # Component value takes precedence
        API_KEY: "api-specific-key"
```

**Result for `api` component:**
- `DATABASE_URL=postgresql://api-db:5432/api` ← Component-specific value
- `LOG_LEVEL=info` ← Inherited from global configuration
- `API_KEY=api-specific-key` ← Component-specific value

**Example 2 - envFrom vs hardcoded values:**
```yaml
# ConfigMap contains: API_KEY=from-configmap
global:
  container:
    envs:
      values:
        API_KEY: "hardcoded-value"  # Applied first
      from:
        configMaps:
          - app-config              # Overrides hardcoded values

components:
  api:
    envs:
      values:
        API_KEY: "component-hardcoded"  # Has highest priority
```

**Result for `api` component:**
- `API_KEY=component-hardcoded` ← Component-specific value has highest priority

**Priority order (highest to lowest):**
1. **Component hardcoded values** (`components.<n>.envs.values`)
2. **Component envFrom** (`components.<n>.envs.from.*`)
3. **Global envFrom** (`global.container.envs.from.*`)
4. **Global hardcoded values** (`global.container.envs.values`)

### External Secrets

External secret resources can be declared under `externalSecrets`. Each entry renders a HashiCorp `VaultStaticSecret` by default, an External Secrets Operator `ExternalSecret` when `kind: ExternalSecret` is set, or an Infisical Kubernetes operator `InfisicalSecret` when `kind: InfisicalSecret` is set. The raw `spec` passes provider-specific and newer CRD fields through without chart changes. Helm templating is not applied inside `spec`, which keeps operator template expressions such as `{{ .password }}` intact.

```yaml
global:
  container:
    envs:
      from:
        secrets:
          - name: app-admin-vault-envs
            optional: true

externalSecrets:
  app-admin-vault-envs:
    kind: ExternalSecret
    spec:
      dataFrom:
        - extract:
            conversionStrategy: Default
            decodingStrategy: None
            key: dev/admin/envs
            metadataPolicy: None
      refreshInterval: 60s
      secretStoreRef:
        kind: SecretStore
        name: vault-secret-store
      target:
        creationPolicy: Owner
        deletionPolicy: Retain
        name: app-admin-vault-envs
        template:
          engineVersion: v2
          mergePolicy: Replace
          metadata:
            annotations:
              managed: ExternalSecretsOperator
```

HashiCorp Vault Secrets Operator example:

```yaml
externalSecrets:
  app-admin-vault-envs:
    spec:
      destination:
        create: true
        name: app-admin-vault-envs
        overwrite: false
      hmacSecretData: true
      mount: kv2/appio_dev1
      path: robe/xcc_admin
      refreshAfter: 300s
      type: kv-v2
      vaultAuthRef: vault-default-auth
```

Infisical Kubernetes operator example (Kubernetes Auth, so no Infisical credential is stored in the cluster; the referenced service account needs the `system:auth-delegator` ClusterRole when the machine identity has no reviewer token):

```yaml
externalSecrets:
  app-infisical-envs:
    kind: InfisicalSecret
    spec:
      syncConfig:
        resyncInterval: 60s
      authentication:
        kubernetesAuth:
          identityId: 00000000-0000-0000-0000-000000000000
          autoCreateServiceAccountToken: true
          serviceAccountRef:
            name: app-infisical
            namespace: dev
          secretsScope:
            projectSlug: app-slug
            envSlug: dev
            secretsPath: /
      managedKubeSecretReferences:
        - secretName: app-infisical-envs
          secretNamespace: dev
          creationPolicy: Owner
```

Add `secrets.infisical.com/auto-reload: "true"` to the consuming component's `annotations` to opt its Deployment into reloads when the managed Secret changes. `global.metadata.annotations` also remains available when all workloads should carry the annotation.

For review environments where the remote secret path may not exist, disable the external secret resource in that environment and keep the pod reference optional:

```yaml
externalSecrets:
  app-admin-vault-envs:
    enabled: false

global:
  container:
    envs:
      from:
        secrets:
          - name: app-admin-vault-envs
            optional: true
```

If you need External Secrets Operator to merge into a pre-created Secret, set `spec.target.creationPolicy: Merge` and create/manage that target Secret outside the ExternalSecret.

### Volume Mounts Priority

Volume mounts support **granular overrides** where components can override just `configMaps` or just `secrets`:

**Component-specific volumeMounts always override global volumeMounts at the configMaps/secrets level.**

#### Volume Mounts Examples

**Example 1 - Inherit all global volume mounts:**
```yaml
global:
  container:
    volumeMounts:
      configMaps:
        - name: app-config
          configMapName: app-config
          mountPath: /app/config
      secrets:
        - name: app-secret
          secretName: app-secret
          mountPath: /app/secrets

components:
  api:
    # No volumeMounts defined - inherits all global volumeMounts
```

**Example 2 - Override only configMaps, inherit secrets:**
```yaml
components:
  web:
    volumeMounts:
      configMaps:
        - name: web-config
          configMapName: web-specific-config
          mountPath: /app/web-config
      # secrets not defined - inherits global secrets
```

**Example 3 - Override only secrets, inherit configMaps:**
```yaml
components:
  worker:
    volumeMounts:
      secrets:
        - name: worker-secret
          secretName: worker-specific-secret
          mountPath: /app/worker-secrets
      # configMaps not defined - inherits global configMaps
```

**Example 4 - Explicitly exclude all global volumes:**
```yaml
components:
  maintenance:
    volumeMounts:
      configMaps: []  # Empty array = no configMap volumes
      secrets: []     # Empty array = no secret volumes
```

## Persistent Volume Claims

The chart supports creating PersistentVolumeClaims (PVCs) for components that need persistent storage. You can either create a new PVC or reference an existing one to share storage across multiple pods.

### Creating a New PVC

When `persistentVolumeClaim` is configured without `useExistingClaim`, the chart creates a new PVC for the component:

```yaml
components:
  api:
    type: http
    persistentVolumeClaim:
      size: 10Gi
      accessModes:
        - ReadWriteOnce
      storageClassName: standard
      # Optional: Add custom annotations (e.g., for EFS access points)
      annotations:
        efs.csi.aws.com/access-point-id: "fsap-0123456789abcdef0"
      # Optional: Add custom labels
      labels:
        storage-tier: "premium"
    volumeMounts:
      others:
        - name: data
          mountPath: /app/data
          readOnly: false
```

**PVC Properties:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `size` | string | `"1Gi"` | Storage size (e.g., "1Gi", "10Gi") |
| `accessModes` | array | `["ReadWriteOnce"]` | Access modes: `ReadWriteOnce`, `ReadOnlyMany`, `ReadWriteMany`, `ReadWriteOncePod` |
| `storageClassName` | string | - | Storage class name for the PVC |
| `annotations` | object | `{}` | Custom annotations (useful for storage-specific configurations) |
| `labels` | object | `{}` | Custom labels |
| `selector` | object | - | Label selector for binding to specific PVs |
| `volumeName` | string | - | Name of the PersistentVolume to bind to |

### Using an Existing PVC

To share storage across multiple pods or reference a PVC created outside the chart, use `useExistingClaim`:

```yaml
components:
  api:
    type: http
    persistentVolumeClaim:
      useExistingClaim: true
      existingClaimName: "shared-storage-pvc"
    volumeMounts:
      others:
        - name: data
          mountPath: /app/data
          readOnly: false

  worker:
    type: consumer
    persistentVolumeClaim:
      useExistingClaim: true
      existingClaimName: "shared-storage-pvc"  # Same PVC as api component
    volumeMounts:
      others:
        - name: data
          mountPath: /data
          readOnly: false
```

**Benefits of Using Existing PVCs:**

- **Shared storage**: Multiple pods can mount the same PVC (requires `ReadWriteMany` access mode)
- **Pre-existing storage**: Reference PVCs created manually or by other charts
- **Storage reuse**: Avoid creating duplicate PVCs for the same storage

**Important Notes:**

- When `useExistingClaim: true`, the chart does **not** create a PVC - it only references the existing one
- The existing PVC must already exist in the same namespace
- Ensure the PVC's access mode supports your use case (e.g., `ReadWriteMany` for multi-pod access)

### Complete Example

```yaml
components:
  # Component that creates a new PVC
  web:
    type: http
    persistentVolumeClaim:
      size: 5Gi
      accessModes:
        - ReadWriteMany  # Allows multiple pods to mount
      storageClassName: efs-sc
      annotations:
        efs.csi.aws.com/access-point-id: "fsap-0123456789abcdef0"
    volumeMounts:
      others:
        - name: data
          mountPath: /usr/share/nginx/html

  # Component that uses the existing PVC created above
  api:
    type: http
    persistentVolumeClaim:
      useExistingClaim: true
      existingClaimName: "my-release-web"  # References the PVC created by web component
    volumeMounts:
      others:
        - name: data
          mountPath: /app/data
```

See `testing-values/values-pvc.yaml` and `testing-values/values-pvc-efs-shared.yaml` for more examples.

## Installation

Create `my-values.yaml` with an application image and at least one component.
This example runs an internal HTTP service:

```yaml
global:
  container:
    image:
      repository: nginx
      tag: stable-alpine

components:
  web:
    type: http-internal
    replicas: 1
    ports:
      - name: http
        port: 80
    probes:
      readinessProbe:
        httpGet:
          path: /
          port: http
```

```bash
helm repo add cookielab https://helm.cookielab.dev
helm repo update cookielab
helm install my-app cookielab/complex --values my-values.yaml
```

Use your own image repository and tag when deploying your application. The chart
requires both values and does not install with default values alone. The example
above is also packaged as `examples/values-quickstart.yaml`.

## Usage Examples

### Basic Deployment
```yaml
global:
  container:
    image:
      repository: myapp
      tag: "latest"
```

### With ConfigMap Environment Variables
```yaml
global:
  configMaps:
    app-config:
      data:
        DATABASE_URL: "postgresql://localhost:5432/myapp"
        APP_NAME: "my-application"
  container:
    envs:
      from:
        configMaps:
          - app-config
```

### With Secret Environment Variables
```yaml
global:
  secrets:
    app-secrets:
      data:
        DATABASE_PASSWORD: "supersecretpassword"
        API_KEY: "secret-api-key"
        JWT_SECRET: "jwt-signing-secret"
  container:
    envs:
      from:
        secrets:
          - app-secrets
components:
  api:
    type: http
    ports:
      - port: 3000
```

### With Volume Mounts
```yaml
global:
  configMaps:
    nginx-config:
      data:
        nginx.conf: |
          server {
            listen 80;
            server_name myapp.local;
            location / {
              return 200 'Hello World!';
            }
          }
  container:
    volumeMounts:
      configMaps:
        - name: config-volume
          configMapName: nginx-config
          mountPath: /etc/nginx/conf.d
          subPath: nginx.conf
          readOnly: true
      secrets:
        - name: tls-certs
          secretName: app-tls
          mountPath: /etc/ssl/certs
          readOnly: true
```

## Complete Examples

The following complete configuration examples are available in the `testing-values/` directory:

- [`values-minimal.yaml`](testing-values/values-minimal.yaml) - Basic HTTP service
- [`values-configmap.yaml`](testing-values/values-configmap.yaml) - ConfigMap integration
- [`values-external-secret.yaml`](testing-values/values-external-secret.yaml) - ExternalSecret integration
- [`values-infisical-secret.yaml`](testing-values/values-infisical-secret.yaml) - Infisical InfisicalSecret integration
- [`values-volume-mounts.yaml`](testing-values/values-volume-mounts.yaml) - Volume mount examples
- [`values-pvc.yaml`](testing-values/values-pvc.yaml) - PersistentVolumeClaim examples
- [`values-pvc-efs-shared.yaml`](testing-values/values-pvc-efs-shared.yaml) - Shared storage with existing PVCs
- [`values-consumer.yaml`](testing-values/values-consumer.yaml) - Consumer workloads
- [`values-cronjob.yaml`](testing-values/values-cronjob.yaml) - Scheduled jobs
- [`values-hpa.yaml`](testing-values/values-hpa.yaml) - Auto-scaling configuration
- [`values-ingress-only.yaml`](testing-values/values-ingress-only.yaml) - Standalone ingress configurations

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| Cookielab |  | <https://github.com/cookielab> |

## Source Code

* <https://github.com/cookielab/helm-charts>

## Requirements

Kubernetes: `>= 1.25.0-0 < 2.0.0-0`

| Repository | Name | Version |
|------------|------|---------|
| file://../lib-gitlab | lib-gitlab | 0.1.0 |
| file://../lib-kubernetes | lib-kubernetes | 0.5.1 |
| file://../lib-prometheus | lib-prometheus | 0.1.7 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| externalSecrets | object | `{}` |  |
| global.container.envs.from.configMaps | list | `[]` |  |
| global.container.envs.from.secrets | list | `[]` |  |
| global.container.envs.values | object | `{}` |  |
| global.container.image.pullPolicy | string | `"IfNotPresent"` |  |
| global.container.resources.limits.cpu | string | `"200m"` |  |
| global.container.resources.limits.ephemeralStorage | string | `"1Gi"` |  |
| global.container.resources.limits.memory | string | `"256M"` |  |
| global.container.resources.requests.cpu | string | `"200m"` |  |
| global.container.resources.requests.ephemeralStorage | string | `"1Gi"` |  |
| global.container.resources.requests.memory | string | `"256M"` |  |
| global.metadata | object | `{}` |  |
| global.nodeSelector | object | `{}` |  |
| global.podSecurityContext | object | `{}` | Pod-level security defaults, merged with each component's podSecurityContext. |
| global.rollingUpdate.maxSurge | string | `"100%"` |  |
| global.rollingUpdate.maxUnavailable | string | `"0%"` |  |
| global.service.type | string | `"ClusterIP"` |  |
