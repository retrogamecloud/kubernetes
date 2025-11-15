# 🔧 Configuración de CI/CD para Actualización Automática de Manifiestos

## Objetivo

Cada vez que se actualiza un servicio (backend, frontend, kong, infrastructure), el CI/CD debe:
1. Compilar y publicar la nueva imagen a GHCR
2. **Actualizar automáticamente** el manifiesto de Kubernetes con el SHA de la nueva imagen
3. Hacer commit y push al repositorio `kubernetes`

## Prerrequisitos

### 1. Crear un Personal Access Token (PAT) con permisos para escribir en el repo kubernetes

1. Ve a GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Clic en "Generate new token (classic)"
3. Configuración del token:
   - **Note**: `K8S Manifest Updater`
   - **Expiration**: 90 days (o sin expiración para producción)
   - **Scopes**:
     - ✅ `repo` (Full control of private repositories)
     - ✅ `workflow` (Update GitHub Action workflows)

4. Genera el token y **cópialo** (no podrás verlo de nuevo)

### 2. Agregar el token como secreto en cada repositorio de servicio

Para cada repositorio (backend, frontend, kong, infrastructure):

1. Ve al repositorio → Settings → Secrets and variables → Actions
2. Clic en "New repository secret"
3. Configuración:
   - **Name**: `K8S_UPDATE_TOKEN`
   - **Value**: Pega el PAT que creaste
4. Clic en "Add secret"

## Estructura del Workflow

Cada repositorio de servicio debe tener un workflow similar a este:

```yaml
name: Compilar, Publicar y Actualizar Kubernetes

on:
  push:
    branches:
      - main

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      # 1. Compilar imagen
      # 2. Publicar a GHCR con tags: latest, v1.0.X, sha-XXXXXX
      
  update-kubernetes-manifest:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      # 1. Clonar repo kubernetes
      # 2. Actualizar el manifiesto YAML con el nuevo SHA
      # 3. Commit y push
```

## Mapeo de Repositorios a Manifiestos

| Repositorio | Manifiesto de Kubernetes |
|-------------|-------------------------|
| `backend` | `02-backend.yaml` |
| `frontend` | `04-frontend.yaml` |
| `infrastructure` (CDN) | `03-cdn.yaml` |
| `kong` | `05-kong.yaml` |

## Variables de Entorno por Repositorio

### Backend
```yaml
env:
  IMAGE_NAME: retrogamecloud/backend
  K8S_REPO: retrogamecloud/kubernetes
  K8S_MANIFEST_FILE: 02-backend.yaml
```

### Frontend
```yaml
env:
  IMAGE_NAME: retrogamecloud/frontend
  K8S_REPO: retrogamecloud/kubernetes
  K8S_MANIFEST_FILE: 04-frontend.yaml
```

### Infrastructure (CDN)
```yaml
env:
  IMAGE_NAME: retrogamecloud/gamescdn
  K8S_REPO: retrogamecloud/kubernetes
  K8S_MANIFEST_FILE: 03-cdn.yaml
```

### Kong
```yaml
env:
  IMAGE_NAME: retrogamecloud/kong
  K8S_REPO: retrogamecloud/kubernetes
  K8S_MANIFEST_FILE: 05-kong.yaml
```

## Proceso de Actualización

### Paso 1: Detectar Cambios en el Código
```yaml
on:
  push:
    branches:
      - main
    paths-ignore:
      - '**.md'
      - '.gitignore'
```

### Paso 2: Generar Tags de Imagen
```yaml
- name: Generar etiqueta de versión y SHA
  id: version
  run: |
    COMMIT_COUNT=$(git rev-list --count HEAD)
    VERSION="v1.0.${COMMIT_COUNT}"
    SHORT_SHA=$(git rev-parse --short HEAD)
    
    echo "version=${VERSION}" >> $GITHUB_OUTPUT
    echo "short_sha=${SHORT_SHA}" >> $GITHUB_OUTPUT
```

### Paso 3: Publicar Imagen con Múltiples Tags
```yaml
tags: |
  type=raw,value=latest
  type=raw,value=${{ steps.version.outputs.version }}
  type=sha,prefix=sha-,format=short
```

Esto genera:
- `ghcr.io/retrogamecloud/backend:latest`
- `ghcr.io/retrogamecloud/backend:v1.0.13`
- `ghcr.io/retrogamecloud/backend:sha-abc123`

### Paso 4: Actualizar Manifiesto de Kubernetes
```yaml
- name: Actualizar manifiesto de Kubernetes
  run: |
    IMAGE_TAG="sha-${{ steps.image_info.outputs.short_sha }}"
    
    # Actualizar la imagen usando sed
    sed -i "s|image: ghcr.io/retrogamecloud/backend:.*|image: ghcr.io/retrogamecloud/backend:${IMAGE_TAG}|g" 02-backend.yaml
```

### Paso 5: Commit y Push Automático
```yaml
- name: Commit y Push de cambios
  run: |
    git config user.name "GitHub Actions Bot"
    git config user.email "actions@github.com"
    
    git add 02-backend.yaml
    git commit -m "chore: Actualizar imagen de backend a ${IMAGE_TAG}"
    git push origin main
```

## Verificación

### Comprobar que el workflow funciona

1. Hacer un cambio en el código del servicio
2. Push a `main`
3. Ver el workflow en GitHub Actions
4. Verificar que:
   - ✅ La imagen se publicó a GHCR
   - ✅ El manifiesto se actualizó en el repo kubernetes
   - ✅ Se hizo commit automáticamente

### Ver el historial de actualizaciones

```bash
# En el repo kubernetes
git log --oneline --grep="chore: Actualizar imagen"
```

Deberías ver commits como:
```
a1b2c3d chore: Actualizar imagen de backend a sha-abc123
d4e5f6g chore: Actualizar imagen de frontend a sha-def456
```

## Solución de Problemas

### Error: "Permission denied"

**Causa**: El token `K8S_UPDATE_TOKEN` no tiene permisos suficientes

**Solución**:
1. Verifica que el PAT tenga los scopes `repo` y `workflow`
2. Verifica que el secreto esté configurado correctamente en el repositorio

### Error: "refusing to allow a GitHub App to create or update workflow"

**Causa**: Estás usando `GITHUB_TOKEN` en lugar de un PAT

**Solución**: Usa `${{ secrets.K8S_UPDATE_TOKEN }}` en el step de checkout del repo kubernetes

### El manifiesto no se actualiza

**Causa**: La expresión regex de `sed` no coincide con el formato del YAML

**Solución**: Verifica que la línea del manifiesto tenga el formato esperado:
```yaml
image: ghcr.io/retrogamecloud/backend:algo-aqui
```

## Mejores Prácticas

### ✅ Hacer
- Usar tags SHA para producción (`sha-abc123`)
- Configurar `imagePullPolicy: IfNotPresent`
- Mantener un historial limpio en el repo kubernetes
- Incluir el SHA y versión en el mensaje de commit

### ❌ Evitar
- Usar `imagePullPolicy: Always` (innecesario con tags SHA)
- Usar solo `latest` en producción (no es reproducible)
- Modificar manualmente los manifiestos después de cada deploy

## Beneficios

1. **Trazabilidad**: Cada imagen tiene un SHA único vinculado a un commit
2. **Reproducibilidad**: Puedes recrear cualquier deployment exacto
3. **Automatización**: No hay pasos manuales
4. **GitOps**: Todo está versionado en Git
5. **Auditoría**: Historial completo de cambios en el repo kubernetes
