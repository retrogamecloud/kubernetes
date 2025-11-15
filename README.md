# 🚀 Retro Game Hub - Despliegue en Kubernetes

Bienvenido a Retro Game Hub, una plataforma web para jugar juegos clásicos de DOS directamente en tu navegador. Este proyecto utiliza una arquitectura de microservicios desplegada en Kubernetes.

## 🎮 Arquitectura de Microservicios

El proyecto está compuesto por los siguientes servicios:

- **Frontend**: Servidor Node.js/Express que sirve la aplicación web (HTML/CSS/JS)
- **Backend (API)**: API Node.js/Express para autenticación, puntuaciones y rankings
- **Database (PostgreSQL)**: Base de datos que almacena usuarios, juegos y puntuaciones
- **CDN**: Servidor Nginx que sirve assets pesados (imágenes y archivos .jsdos)
- **Gateway (Kong)**: API Gateway como punto único de entrada

## 📋 Prerrequisitos

- **Minikube** (v1.37.0 o superior)
- **kubectl** (compatible con Kubernetes v1.34.0)
- **Docker** (motor de contenedores)
- **GitHub Personal Access Token** (PAT) con permisos `read:packages`

## 🚀 Despliegue en Minikube

### 1. Iniciar Minikube

```bash
# Iniciar Minikube con el driver de Docker
minikube start --driver=docker
```

### 2. Crear el Namespace

```bash
# Crear el namespace retrogamecloud
kubectl apply -f 00-namespace.yaml
```

### 3. Configurar Autenticación con GHCR

Las imágenes están alojadas en GitHub Container Registry (GHCR) y requieren autenticación.

```bash
# Crear el secreto para autenticación con GHCR
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=TU_USUARIO_GITHUB \
  --docker-password=TU_GITHUB_PAT \
  -n retrogamecloud
```

**Nota**: Reemplaza `TU_USUARIO_GITHUB` y `TU_GITHUB_PAT` con tus credenciales.

### 4. Desplegar Todos los Servicios

```bash
# Aplicar todos los manifiestos en orden
kubectl apply -f 01-postgres.yaml \
              -f 02-backend.yaml \
              -f 03-cdn.yaml \
              -f 04-frontend.yaml \
              -f 05-kong.yaml
```

### 5. Verificar el Estado de los Pods

```bash
# Verificar que todos los pods estén en estado Running
kubectl get pods -n retrogamecloud

# Esperar a que todos los pods estén listos (1/1 READY)
kubectl wait --for=condition=ready pod --all -n retrogamecloud --timeout=300s
```

### 6. Configurar Port-Forwarding

Para acceder a los servicios desde tu máquina local:

```bash
# Ejecutar todos los port-forwards en paralelo
kubectl port-forward -n retrogamecloud service/kong-service 8000:80 --address=0.0.0.0 & \
kubectl port-forward -n retrogamecloud service/frontend-service 8081:8081 --address=0.0.0.0 & \
kubectl port-forward -n retrogamecloud service/cdn-service 8086:80 --address=0.0.0.0 & \
kubectl port-forward -n retrogamecloud service/gamehub-database-service 3000:3000 --address=0.0.0.0 & \
wait
```

### 7. ¡Acceder a la Aplicación!

Una vez configurado el port-forwarding, abre tu navegador:

- **Aplicación Principal**: http://localhost:8081
- **API Gateway (Kong)**: http://localhost:8000
- **CDN (Assets)**: http://localhost:8086

## 🔍 Verificación y Pruebas

### Probar los Endpoints

```bash
# Probar el endpoint de rankings
curl http://localhost:8000/api/rankings/games/doom

# Verificar que el CDN funciona
curl -I http://localhost:8086/juegos/doom.jsdos

# Probar el frontend
curl http://localhost:8081/
```

### Ver Logs de un Servicio

```bash
# Ver logs del backend
kubectl logs -n retrogamecloud -l app=backend --tail=50

# Ver logs de Kong
kubectl logs -n retrogamecloud -l app=kong --tail=50

# Ver logs de un pod específico
kubectl logs -n retrogamecloud <nombre-del-pod>
```

## 🔄 Actualización de Imágenes

Las imágenes se actualizan **automáticamente** mediante CI/CD:

### Proceso Automático

Cuando se hace push a la rama `main` de cualquier repositorio de servicio (backend, frontend, kong, infrastructure):

1. **GitHub Actions compila** la nueva imagen
2. **Publica** la imagen a GHCR con múltiples tags:
   - `latest` - Última versión disponible
   - `v1.0.X` - Versión semántica basada en número de commits
   - `sha-abc123` - Tag basado en el SHA del commit (⭐ **recomendado para producción**)
3. **Actualiza automáticamente** el manifiesto correspondiente en este repositorio
4. El manifiesto se actualiza con el tag `sha-XXXXXX` específico

### Uso de Tags

**Desarrollo/Testing**: Usa `latest` para pruebas rápidas
```yaml
image: ghcr.io/retrogamecloud/backend:latest
imagePullPolicy: IfNotPresent
```

**Producción** (recomendado): Usa el tag SHA específico
```yaml
image: ghcr.io/retrogamecloud/backend:sha-abc123
imagePullPolicy: IfNotPresent
```

### ¿Por qué IfNotPresent y no Always?

- **Always**: Descarga la imagen en cada deployment, incluso si no ha cambiado (❌ lento, ineficiente)
- **IfNotPresent**: Descarga solo si no existe localmente (✅ rápido, eficiente)
- Con tags SHA específicos, `IfNotPresent` es suficiente porque cada SHA es único e inmutable

### Forzar Actualización Manual

Si necesitas forzar la descarga de una nueva versión:

```bash
# Ver las versiones disponibles
gh api /orgs/retrogamecloud/packages/container/backend/versions | jq -r '.[].metadata.container.tags[]' | head

# Actualizar el manifiesto con un SHA específico
# Editar 02-backend.yaml y cambiar:
# image: ghcr.io/retrogamecloud/backend:sha-abc123

# Reiniciar el deployment
kubectl rollout restart deployment/backend-deployment -n retrogamecloud

# O eliminar los pods para que se recreen con la nueva imagen
kubectl delete pods -l app=backend -n retrogamecloud
```

## 🧹 Limpieza

### Eliminar Todos los Recursos

```bash
# Eliminar todos los recursos del namespace
kubectl delete namespace retrogamecloud

# O eliminar los manifiestos uno por uno
kubectl delete -f 05-kong.yaml \
               -f 04-frontend.yaml \
               -f 03-cdn.yaml \
               -f 02-backend.yaml \
               -f 01-postgres.yaml \
               -f 00-namespace.yaml
```

### Detener Minikube

```bash
# Detener el cluster
minikube stop

# Eliminar el cluster completamente
minikube delete
```

### Limpiar Port-Forwards

```bash
# Matar todos los procesos de port-forward
pkill -f "kubectl port-forward"
```

## 📝 Imágenes Utilizadas

Las siguientes imágenes se descargan desde GHCR:

- `ghcr.io/retrogamecloud/backend:latest`
- `ghcr.io/retrogamecloud/frontend:latest`
- `ghcr.io/retrogamecloud/gamescdn:latest`
- `ghcr.io/retrogamecloud/kong:latest`
- `postgres:15-alpine`

## 🐛 Solución de Problemas

### Los Pods No Inician

```bash
# Verificar eventos del pod
kubectl describe pod <nombre-del-pod> -n retrogamecloud

# Verificar si hay problemas con la descarga de imágenes
kubectl get events -n retrogamecloud --sort-by='.lastTimestamp'
```

### Error de Autenticación con GHCR

Si ves errores de `ImagePullBackOff`:

1. Verifica que el secreto existe: `kubectl get secrets -n retrogamecloud`
2. Verifica que tu PAT tiene el scope `read:packages`
3. Vuelve a crear el secreto con las credenciales correctas

### Kong No Se Conecta al Backend

Verifica que el ConfigMap de Kong esté correctamente montado:

```bash
kubectl describe configmap kong-config -n retrogamecloud
```

## 📚 Recursos Adicionales

- [Documentación de Minikube](https://minikube.sigs.k8s.io/docs/)
- [Documentación de kubectl](https://kubernetes.io/docs/reference/kubectl/)
- [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)