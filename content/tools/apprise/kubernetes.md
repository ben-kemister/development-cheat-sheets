---
title: Deploying on Kubernetes
tags:
- apprise
- kubernetes
- deployment
- kustomize
- notification
---

The [Apprise](https://appriseit.com/) API ships as a single container image (`caronc/apprise`) that runs nginx, gunicorn, and the Django-based Apprise API under supervisord. A Kubernetes deployment needs a small set of resources: a Deployment, Service, zero-permission ServiceAccount, a PersistentVolumeClaim for `/config`, and optional ConfigMaps/Secrets for declarative configuration and template secrets.
<!--more-->

## The pieces

| Resource | Purpose |
|----------|---------|
| Deployment | Runs the `caronc/apprise` image on container port 8000, with `/status` probes and a read-only root filesystem |
| Service | ClusterIP exposing port 8000 to other workloads in the cluster |
| ServiceAccount | Zero-permission identity; Apprise never talks to the Kubernetes API (`automountServiceAccountToken: false`) |
| PersistentVolumeClaim | Persists `/config` so cached credentials and session state survive restarts and redeployments |
| ConfigMaps | `envFrom` server settings, plus the declarative notification configurations mounted at `/config/` |
| Secret (optional) | Values behind [template variables](./templates-and-secrets) such as Matrix credentials |

## Deployment essentials

Key decisions from a production deployment:

- **`APPRISE_STATEFUL_MODE=simple`** so each YAML file dropped into the config volume becomes an Apprise Config ID named after the file (without its extension), which clients then target with `POST /notify/{KEY}`.
- **`APPRISE_API_ONLY=yes`** to disable the web UI and allow only the API endpoints.
- **`APPRISE_STATELESS_MODE=disabled`** to reject stateless `POST /notify/` calls (only saved keys are accepted).
- **A single gunicorn worker** (`APPRISE_WORKER_COUNT=1`) keeps memory predictable for a low-resource gateway - the docs' recommendation for light deployments.
- **Probes on `/status`**: a startup probe absorbs slow Django start-up, plus regular liveness and readiness probes.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: apprise
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: apprise
  template:
    metadata:
      labels:
        app.kubernetes.io/name: apprise
    spec:
      serviceAccountName: apprise
      # The image defaults to PUID/PGID 1000; run the pod as that user.
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
      terminationGracePeriodSeconds: 75
      containers:
        - name: apprise
          image: caronc/apprise:2.4
          ports:
            - name: http
              containerPort: 8000
          envFrom:
            - configMapRef:
                name: apprise-app-config
          env:
            - name: APPRISE_WORKER_COUNT
              value: "1"
            # Template secrets (see templates-and-secrets)
            - name: APPRISE_TEMPLATE_MATRIX_PW
              valueFrom:
                secretKeyRef:
                  name: matrix-apprise-credentials
                  key: MATRIX_PW
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "1"
              memory: "512Mi"
          startupProbe:
            httpGet:
              path: /status
              port: http
            initialDelaySeconds: 20
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /status
              port: http
            periodSeconds: 20
          readinessProbe:
            httpGet:
              path: /status
              port: http
            periodSeconds: 10
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
```

## Volumes

The read-only root filesystem means every writable path needs a volume: `/config` is persisted (cached Matrix access tokens and E2EE session state must survive restarts), while `/tmp` and `/attach` are ephemeral `emptyDir`s. Declarative configurations come from a ConfigMap via `subPath` mounts:

```yaml
          volumeMounts:
            - name: config                # PVC - persisted credentials/state
              mountPath: /config
            - name: notification-config   # ConfigMap files at /config/
              mountPath: /config/matrix-test.yml
              subPath: matrix-test.yml
            - name: tmp
              mountPath: /tmp
            - name: attach
              mountPath: /attach
      volumes:
        - name: notification-config
          configMap:
            name: apprise-notification-config
        - name: tmp
          emptyDir: {}
        - name: attach
          emptyDir: {}
        - name: config
          persistentVolumeClaim:
            claimName: apprise-config
```

## PersistentVolumeClaim

The PVC does not need backups and is kept even if the application is removed (Argo CD sync option shown):

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: apprise-config
  annotations:
    argocd.argoproj.io/sync-options: Delete=false
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: longhorn-no-backups
  resources:
    requests:
      storage: 1Gi
```

## Service and ServiceAccount

```yaml
apiVersion: v1
kind: Service
metadata:
  name: apprise-service
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: apprise
  ports:
    - name: http
      port: 8000
      targetPort: http
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: apprise
# The Apprise API never talks to the Kubernetes API; don't mount its token.
automountServiceAccountToken: false
```

## Declarative configuration with Kustomize

Server settings and notification configs are generated by a Kustomization - each file in `config/` becomes both a ConfigMap entry mounted into `/config/` and a `POST /notify/{KEY}` target named after the file:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - apprise-serviceaccount.yaml
  - apprise-pvc.yaml
  - matrix-apprise-credentials-ExternalSecret.yaml
  - apprise-deployment.yaml
  - apprise-service.yaml

configMapGenerator:
  # Server environment settings, injected via envFrom in the Deployment
  - name: apprise-app-config
    literals:
      - APPRISE_STATEFUL_MODE=simple
      - APPRISE_STATELESS_MODE=disabled
      - APPRISE_API_ONLY=yes
      - LOG_LEVEL=DEBUG

  # Declarative notification configurations, mounted at /config/
  #   ntfy-test.yml  -> POST /notify/ntfy-test
  #   matrix-test.yml -> POST /notify/matrix-test
  - name: apprise-notification-config
    options:
      disableNameSuffixHash: true
    files:
      - config/ntfy-test.yml
      - config/matrix-test.yml
```

With this layout, a notification config is just a [YAML](./yaml-configuration) file like `config/ntfy-test.yml`:

```yaml
urls:
  - ntfy://ntfy-svc.ntfy.svc.cluster.local/test
```

...and the send is:

```shell
curl -X POST http://apprise-service.notifications.svc.cluster.local:8000/notify/ntfy-test \
  -d "body=Deployment completed"
```

Apply with `kubectl -n apprise apply -k ./notifications/apprise`, or render first with `kubectl kustomize`.

## Egress control

Apprise only needs outbound HTTPS to the notification services (plus DNS). A NetworkPolicy can allow egress broadly while blocking the LAN, for example excepting `192.168.0.0/16`, and permitting ingress on the API port only - see the [Network Policies](../kubernetes/resources/network_policies) reference.

## Related pages

* [Apprise overview](../apprise)
* [Persistent Storage](./persistent-storage)
* [Templates and Secrets](./templates-and-secrets)
* [Matrix service](./matrix)