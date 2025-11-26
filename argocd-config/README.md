# ArgoCD Configuration

Este directorio contiene la configuración de ArgoCD gestionada con GitOps, incluyendo:

- **GitHub OAuth**: Autenticación mediante GitHub para la organización `retrogamecloud`
- **RBAC**: Miembros de la organización tienen rol `admin`
- **URL externa**: `https://retrogamehub.games/argocd`

## Estructura

```
argocd-config/
├── base/
│   ├── argocd-cm-patch.yaml      # Patch para ConfigMap (GitHub OAuth + RBAC)
│   ├── argocd-secret.yaml        # Secret con GitHub OAuth Client Secret
│   └── kustomization.yaml        # Kustomize base
├── overlays/
│   └── production/
│       └── kustomization.yaml    # Overlay de producción
├── argocd-config-app.yaml        # ArgoCD Application para gestionar esta config
└── README.md
```

## Aplicación Manual

### Opción 1: Con Kustomize (recomendado)

```bash
kubectl apply -k argocd-config/overlays/production
```

### Opción 2: Con ArgoCD Application

```bash
kubectl apply -f argocd-config/argocd-config-app.yaml
```

ArgoCD sincronizará automáticamente los cambios desde el repositorio Git.

### Opción 3: Script directo (primera vez)

```bash
cd infrastructure/argocd/github-oauth
./apply-github-oauth.sh
```

## Configuración de GitHub OAuth App

**IMPORTANTE**: Asegúrate de añadir el callback URL en la GitHub OAuth App:

1. Ve a: https://github.com/organizations/retrogamecloud/settings/applications
2. Encuentra la OAuth App con Client ID: `Ov23lil4DINdiuLj2XnS`
3. Añade callback URL: `https://retrogamehub.games/argocd/api/dex/callback`
4. Guarda los cambios

El callback existente `https://retrogamehub.games/oauth2/callback` debe mantenerse para oauth2-proxy.

## Reiniciar ArgoCD (después de aplicar cambios)

```bash
kubectl rollout restart deployment/argocd-server -n argocd
kubectl rollout restart deployment/argocd-dex-server -n argocd
```

## Verificación

1. Accede a: https://retrogamehub.games/argocd
2. Verás el botón **"LOG IN VIA GITHUB"**
3. Haz click y autentícate con tu cuenta de GitHub
4. Si eres miembro de `retrogamecloud`, tendrás acceso de administrador

## Credenciales

- **GitHub OAuth Client ID**: `Ov23lil4DINdiuLj2XnS` (reutilizado de oauth2-proxy)
- **GitHub OAuth Client Secret**: Almacenado en `argocd-secret.yaml` (mismo que oauth2-proxy)
- **Organización GitHub**: `retrogamecloud`
- **RBAC**: Todos los miembros de la org → `role:admin`, resto → `role:readonly`

## Notas

- Este ConfigMap se aplica como **strategic merge patch** para no perder la configuración existente de ArgoCD (admin.enabled, metrics, health checks, etc.)
- Los cambios en Git se sincronizan automáticamente si usas la ArgoCD Application
- La configuración es idempotente y segura de reaplicar
