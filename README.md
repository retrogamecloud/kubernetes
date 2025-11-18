# 🚀 Retro Game Hub - Despliegue en Kubernetes y GitOps

Bienvenido a **Retro Game Hub**, una plataforma web para jugar juegos clásicos de DOS directamente en tu navegador. Este proyecto utiliza una arquitectura moderna basada en microservicios, desplegada en Kubernetes y gestionada mediante GitOps con Argo CD.

---

## 📖 Tabla de Contenidos

- [Arquitectura de Microservicios](#-arquitectura-de-microservicios)
- [Prerrequisitos](#-prerrequisitos)
- [Imágenes Docker Utilizadas](#-imágenes-docker-utilizadas)
- [Opción 1: Despliegue Manual en Minikube](#-opción-1-despliegue-manual-en-minikube)
- [Opción 2: Despliegue con Argo CD (GitOps)](#-opción-2-despliegue-con-argo-cd-gitops)
- [Actualización de Imágenes](#-actualización-de-imágenes)
- [Verificación y Pruebas](#-verificación-y-pruebas)
- [Solución de Problemas](#-solución-de-problemas)
- [Limpieza](#-limpieza)
- [Recursos](#-recursos)

---

## 🎮 Arquitectura de Microservicios

El proyecto está compuesto por los siguientes servicios:

- **Frontend**: Servidor Node.js/Express que entrega la aplicación web (HTML/CSS/JS)
- **Backend (API)**: API Node.js/Express para autenticación, puntuaciones y rankings
- **Database (PostgreSQL)**: Base de datos que almacena usuarios, juegos y puntuaciones
- **CDN**: Servidor Nginx para assets pesados (imágenes y archivos `.jsdos`)
- **Gateway (Kong)**: API Gateway como punto único de entrada

```mermaid
graph LR
    A[Usuario] --> B[Kong Gateway :8000]
    B --> C[Frontend :8081]
    B --> D[Backend API :3000]
    B --> E[CDN :8086]
    D --> F[(PostgreSQL :5432)]
    C --> E
```

---

## 📋 Prerrequisitos

Antes de comenzar, asegúrate de tener instalado:

- **Minikube** v1.37.0+ ([Guía de instalación](https://minikube.sigs.k8s.io/docs/start/))
- **kubectl** compatible con Kubernetes v1.34+ ([Guía de instalación](https://kubernetes.io/docs/tasks/tools/))
- **Docker** ([Guía de instalación](https://docs.docker.com/get-docker/))
- **GitHub Personal Access Token (PAT)** con permiso `read:packages` ([Crear PAT](https://github.com/settings/tokens))

> [!TIP]
> Si es tu primera vez con Kubernetes, te recomendamos empezar con la **Opción 1: Despliegue Manual** para entender cómo funcionan los componentes antes de usar GitOps.

---

## 📝 Imágenes Docker Utilizadas

Este proyecto utiliza imágenes alojadas en **GitHub Container Registry (GHCR)**. Todas las imágenes son públicas pero requieren autenticación para descargarlas.

### Imágenes del Proyecto

| Servicio | Imagen | Descripción |
|----------|--------|-------------|
| Backend | `ghcr.io/retrogamecloud/backend:latest` | API REST con Node.js/Express |
| Frontend | `ghcr.io/retrogamecloud/frontend:latest` | Aplicación web estática |
| CDN | `ghcr.io/retrogamecloud/gamescdn:latest` | Servidor Nginx para assets |
| Kong | `ghcr.io/retrogamecloud/kong:latest` | API Gateway configurado |
| Database | `postgres:15-alpine` | PostgreSQL oficial |

### Tags Disponibles

Cada imagen se publica con múltiples tags:

- **`latest`**: Última versión disponible (ideal para desarrollo)
- **`v1.0.X`**: Versión semántica basada en commits
- **`sha-abc123`**: Tag basado en el SHA del commit (⭐ **recomendado para producción**)

> [!IMPORTANT]
> Para producción, siempre usa tags específicos (SHA o versión) en lugar de `latest` para garantizar reproducibilidad.

---

## 🧩 Opción 1: Despliegue Manual en Minikube

Esta opción te permite desplegar y gestionar los servicios manualmente usando `kubectl`. Es ideal para:
- ✅ Aprender cómo funciona Kubernetes
- ✅ Desarrollo y pruebas locales
- ✅ Debugging y experimentación

### Paso 1: Iniciar Minikube

```bash
# Iniciar Minikube con Docker como driver
minikube start --driver=docker

# Verificar que el cluster esté corriendo
kubectl cluster-info
```

### Paso 2: Crear el Namespace

```bash
# Crear el namespace para aislar los recursos
kubectl apply -f 00-namespace.yaml

# Verificar que se creó correctamente
kubectl get namespace retrogamecloud
```

### Paso 3: Configurar Autenticación con GHCR

Las imágenes requieren autenticación. Crea un secreto con tus credenciales de GitHub:

```bash
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=TU_USUARIO_GITHUB \
  --docker-password=TU_GITHUB_PAT \
  -n retrogamecloud
```

> [!IMPORTANT]
> - Reemplaza `TU_USUARIO_GITHUB` con tu usuario de GitHub
> - Reemplaza `TU_GITHUB_PAT` con tu Personal Access Token
> - El PAT debe tener el permiso `read:packages`

**Verificar el secreto:**

```bash
kubectl get secret ghcr-secret -n retrogamecloud
```

### Paso 4: Desplegar los Servicios

Despliega los servicios en el orden correcto (la base de datos primero):

```bash
kubectl apply -f 01-postgres.yaml \
              -f 02-backend.yaml \
              -f 03-cdn.yaml \
              -f 04-frontend.yaml \
              -f 05-kong.yaml
```

> [!NOTE]
> Los archivos se aplican en orden porque algunos servicios dependen de otros (ej: el backend necesita la base de datos).

### Paso 5: Verificar el Estado de los Pods

```bash
# Ver el estado de todos los pods
kubectl get pods -n retrogamecloud

# Deberías ver algo como:
# NAME                          READY   STATUS    RESTARTS   AGE
# backend-xxx                   1/1     Running   0          2m
# frontend-xxx                  1/1     Running   0          2m
# cdn-xxx                       1/1     Running   0          2m
# kong-xxx                      1/1     Running   0          2m
# gamehub-database-xxx          1/1     Running   0          2m
```

**Esperar a que todos estén listos:**

```bash
# Este comando espera hasta 5 minutos a que todos los pods estén ready
kubectl wait --for=condition=ready pod --all -n retrogamecloud --timeout=300s
```

> [!TIP]
> Si un pod no inicia, usa `kubectl describe pod <nombre-pod> -n retrogamecloud` para ver los detalles del error.

### Paso 6: Configurar Port-Forwarding

Para acceder a los servicios desde tu navegador local:

```bash
# Ejecutar todos los port-forwards en segundo plano
kubectl port-forward -n retrogamecloud service/kong-service 8000:80 --address=0.0.0.0 & \
kubectl port-forward -n retrogamecloud service/frontend-service 8081:8081 --address=0.0.0.0 & \
kubectl port-forward -n retrogamecloud service/cdn-service 8086:80 --address=0.0.0.0 & \
kubectl port-forward -n retrogamecloud service/backend-service 3000:3000 --address=0.0.0.0 &
```

> [!NOTE]
> El símbolo `&` al final ejecuta cada comando en segundo plano. Puedes detenerlos con `pkill -f "kubectl port-forward"`.

### Paso 7: Acceder a la Aplicación

¡Listo! Abre tu navegador y accede a:

- 🎮 **Aplicación Principal**: http://localhost:8081
- 🚪 **API Gateway (Kong)**: http://localhost:8000
- 📦 **CDN (Assets)**: http://localhost:8086
- 🔌 **Backend API**: http://localhost:3000

**Prueba rápida:**

```bash
# Verificar que el frontend responde
curl http://localhost:8081/

# Verificar el API a través de Kong
curl http://localhost:8000/api/rankings/games/doom

# Verificar el CDN
curl -I http://localhost:8086/juegos/doom.jsdos
```

---

## 🚀 Opción 2: Despliegue con Argo CD (GitOps)

Esta opción utiliza **Argo CD** para gestionar el despliegue automáticamente desde Git. Es ideal para:
- ✅ Entornos de producción
- ✅ Despliegues automatizados
- ✅ Sincronización continua con el repositorio

> [!TIP]
> Si es tu primera vez, te recomendamos completar primero la **Opción 1** para familiarizarte con los componentes.

### ¿Qué es GitOps?

GitOps es una metodología donde:
1. El **estado deseado** de tu infraestructura está en Git
2. Un agente (Argo CD) **sincroniza automáticamente** el cluster con Git
3. Cualquier cambio en Git se **despliega automáticamente**

### Paso 1: Iniciar Minikube

```bash
minikube start --driver=docker
```

### Paso 2: Instalar Argo CD

```bash
# Crear namespace para Argo CD
kubectl create namespace argocd

# Instalar Argo CD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Esperar a que todos los pods de Argo CD estén listos
kubectl wait --for=condition=ready pod --all -n argocd --timeout=300s
```

### Paso 3: Acceder a la Interfaz de Argo CD

**Obtener la contraseña inicial:**

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

> [!NOTE]
> Guarda esta contraseña, la necesitarás para acceder a la interfaz web.

**Configurar port-forward para acceder a la UI:**

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443 --address=0.0.0.0
```

**Acceder a la interfaz:**

1. Abre tu navegador en: https://localhost:8080
2. Acepta el certificado autofirmado (es normal en desarrollo local)
3. Inicia sesión:
   - **Usuario**: `admin`
   - **Password**: La obtenida en el paso anterior

### Paso 4: Conectar el Repositorio de GitHub

En la interfaz de Argo CD:

1. Ve a **Settings** (⚙️) → **Repositories**
2. Haz clic en **Connect Repo**
3. Configura:
   - **Method**: `HTTPS`
   - **Type**: `git`
   - **Project**: `default`
   - **Repository URL**: `https://github.com/retrogamecloud/kubernetes.git`
   - **Username**: Tu usuario de GitHub
   - **Password**: Tu Personal Access Token (PAT)
4. Haz clic en **Connect**

> [!IMPORTANT]
> El PAT debe tener permisos para leer repositorios privados si tu repo no es público.

### Paso 5: Crear el Namespace y Secreto GHCR

```bash
# Crear el namespace
kubectl create namespace retrogamecloud

# Crear el secreto para descargar imágenes de GHCR
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=TU_USUARIO_GITHUB \
  --docker-password=TU_GITHUB_PAT \
  -n retrogamecloud
```

### Paso 6: Desplegar la Aplicación

```bash
# Aplicar el manifiesto de Argo CD Application
kubectl apply -f gitops/argocd-application.yaml
```

Este comando crea una "Application" en Argo CD que:
- Monitorea el repositorio Git
- Detecta cambios automáticamente
- Sincroniza el estado del cluster con Git

### Paso 7: Sincronizar en la Interfaz de Argo CD

1. Ve a la interfaz de Argo CD (https://localhost:8080)
2. Verás la aplicación **retro-game-hub** con estado **OutOfSync**
3. Haz clic en la aplicación
4. Presiona el botón **Sync** → **Synchronize**
5. Espera a que el estado cambie a:
   - ✅ **Synced**: El cluster coincide con Git
   - ✅ **Healthy**: Todos los recursos están funcionando

> [!TIP]
> Puedes habilitar "Auto-Sync" para que Argo CD sincronice automáticamente cualquier cambio en Git.

### Paso 8: Verificar el Despliegue

```bash
# Ver todos los recursos desplegados
kubectl get all -n retrogamecloud

# Verificar que los pods estén corriendo
kubectl get pods -n retrogamecloud
```

### Paso 9: Acceder a la Aplicación

```bash
# Port-forward al Kong Gateway
kubectl port-forward -n retrogamecloud service/kong-service 8000:80 --address=0.0.0.0
```

Accede en tu navegador: http://localhost:8000/

---

## 🔄 Actualización de Imágenes

Las imágenes se actualizan **automáticamente** mediante CI/CD con GitHub Actions.

### Flujo de CI/CD

Cuando se hace push a la rama `main` de cualquier repositorio de servicio:

```mermaid
graph LR
    A[Push a main] --> B[GitHub Actions]
    B --> C[Build Docker Image]
    C --> D[Push to GHCR]
    D --> E[Tag: latest, v1.0.X, sha-abc123]
    E --> F[Update Kubernetes Manifest]
    F --> G[Argo CD Detecta Cambio]
    G --> H[Auto-Deploy]
```

1. **GitHub Actions** compila la nueva imagen
2. **Publica** a GHCR con múltiples tags:
   - `latest` - Última versión disponible
   - `v1.0.X` - Versión semántica
   - `sha-abc123` - Tag basado en el SHA del commit (⭐ **recomendado**)
3. **Actualiza automáticamente** el manifiesto en este repositorio
4. **Argo CD** detecta el cambio y despliega automáticamente (si auto-sync está habilitado)

### Estrategias de Tags

#### Para Desarrollo/Testing

Usa `latest` para obtener siempre la última versión:

```yaml
image: ghcr.io/retrogamecloud/backend:latest
imagePullPolicy: Always  # Siempre descarga la última
```

#### Para Producción (Recomendado)

Usa tags SHA específicos para garantizar reproducibilidad:

```yaml
image: ghcr.io/retrogamecloud/backend:sha-abc123
imagePullPolicy: IfNotPresent  # Descarga solo si no existe
```

### ¿Por qué IfNotPresent y no Always?

| Policy | Comportamiento | Ventajas | Desventajas |
|--------|----------------|----------|-------------|
| `Always` | Descarga en cada deployment | Siempre tienes la última versión | ❌ Lento, consume ancho de banda |
| `IfNotPresent` | Descarga solo si no existe localmente | ✅ Rápido, eficiente | Requiere tags únicos |
| `Never` | Nunca descarga, usa solo local | Muy rápido | Solo para desarrollo local |

> [!TIP]
> Con tags SHA específicos, `IfNotPresent` es suficiente porque cada SHA es único e inmutable.

### Forzar Actualización Manual

Si necesitas actualizar manualmente a una versión específica:

```bash
# 1. Ver versiones disponibles en GHCR
gh api /orgs/retrogamecloud/packages/container/backend/versions | jq -r '.[].metadata.container.tags[]' | head

# 2. Editar el manifiesto (ejemplo: 02-backend.yaml)
# Cambiar: image: ghcr.io/retrogamecloud/backend:sha-abc123

# 3. Aplicar el cambio
kubectl apply -f 02-backend.yaml

# 4. O reiniciar el deployment para forzar recreación
kubectl rollout restart deployment/backend-deployment -n retrogamecloud

# 5. Ver el progreso del rollout
kubectl rollout status deployment/backend-deployment -n retrogamecloud
```

---

## 🔍 Verificación y Pruebas

### Probar Endpoints de la API

```bash
# Probar el ranking de un juego
curl http://localhost:8000/api/rankings/games/doom

# Probar la salud del backend
curl http://localhost:3000/health

# Verificar que el CDN sirve archivos
curl -I http://localhost:8086/juegos/doom.jsdos

# Verificar el frontend
curl http://localhost:8081/
```

### Ver Logs de los Servicios

```bash
# Ver logs del backend (últimas 50 líneas)
kubectl logs -n retrogamecloud -l app=backend --tail=50

# Seguir logs en tiempo real
kubectl logs -n retrogamecloud -l app=backend -f

# Ver logs de Kong
kubectl logs -n retrogamecloud -l app=kong --tail=50

# Ver logs de un pod específico
kubectl logs -n retrogamecloud <nombre-del-pod>

# Ver logs de un contenedor específico en un pod
kubectl logs -n retrogamecloud <nombre-del-pod> -c <nombre-contenedor>
```

### Verificar Estado de los Recursos

```bash
# Ver todos los recursos en el namespace
kubectl get all -n retrogamecloud

# Ver detalles de los deployments
kubectl get deployments -n retrogamecloud

# Ver servicios y sus endpoints
kubectl get svc -n retrogamecloud
kubectl get endpoints -n retrogamecloud

# Ver eventos recientes (útil para debugging)
kubectl get events -n retrogamecloud --sort-by='.lastTimestamp'
```

### Ejecutar Comandos Dentro de un Pod

```bash
# Abrir una shell interactiva en el pod del backend
kubectl exec -it -n retrogamecloud deployment/backend-deployment -- sh

# Ejecutar un comando específico
kubectl exec -n retrogamecloud deployment/backend-deployment -- env

# Probar conectividad desde dentro del cluster
kubectl run -it --rm debug --image=curlimages/curl --restart=Never -n retrogamecloud -- sh
# Dentro del pod:
# curl http://backend-service:3000/health
```

---

## 🐛 Solución de Problemas

### Problema: Pods no Inician

**Síntomas**: Los pods están en estado `Pending`, `CrashLoopBackOff` o `Error`

**Diagnóstico**:

```bash
# Ver el estado detallado del pod
kubectl describe pod <nombre-pod> -n retrogamecloud

# Ver logs del pod (incluso si falló)
kubectl logs <nombre-pod> -n retrogamecloud --previous

# Ver eventos recientes
kubectl get events -n retrogamecloud --sort-by='.lastTimestamp'
```

**Soluciones comunes**:

- **Pending**: Puede ser falta de recursos. Verifica con `kubectl describe node`
- **CrashLoopBackOff**: El contenedor inicia pero falla. Revisa los logs
- **Error**: Error en la configuración. Verifica el manifiesto YAML

### Problema: Error ImagePullBackOff

**Síntomas**: El pod no puede descargar la imagen del contenedor

```bash
# Ver detalles del error
kubectl describe pod <nombre-pod> -n retrogamecloud
```

**Causas y soluciones**:

1. **Secreto GHCR no existe o es incorrecto**:
   ```bash
   # Verificar que existe
   kubectl get secret ghcr-secret -n retrogamecloud
   
   # Recrear el secreto
   kubectl delete secret ghcr-secret -n retrogamecloud
   kubectl create secret docker-registry ghcr-secret \
     --docker-server=ghcr.io \
     --docker-username=TU_USUARIO_GITHUB \
     --docker-password=TU_GITHUB_PAT \
     -n retrogamecloud
   ```

2. **PAT sin permisos**:
   - Ve a https://github.com/settings/tokens
   - Verifica que el PAT tenga el scope `read:packages`
   - Si no, crea un nuevo PAT con los permisos correctos

3. **Nombre de imagen incorrecto**:
   - Verifica que el nombre en el manifiesto sea exacto
   - Ejemplo: `ghcr.io/retrogamecloud/backend:latest`

### Problema: Servicios no Responden

**Síntomas**: No puedes acceder a los servicios vía port-forward o las peticiones fallan

**Diagnóstico**:

```bash
# Verificar que el servicio existe
kubectl get svc -n retrogamecloud

# Verificar que tiene endpoints (pods asociados)
kubectl get endpoints -n retrogamecloud

# Verificar que los pods están corriendo
kubectl get pods -n retrogamecloud
```

**Soluciones**:

1. **Port-forward no funciona**:
   ```bash
   # Matar procesos anteriores
   pkill -f "kubectl port-forward"
   
   # Reiniciar port-forward
   kubectl port-forward -n retrogamecloud service/kong-service 8000:80 --address=0.0.0.0
   ```

2. **Servicio sin endpoints**:
   - Verifica que los labels del servicio coincidan con los del deployment
   - Ejemplo: Si el servicio busca `app=backend`, el deployment debe tener ese label

3. **Firewall o puerto ocupado**:
   ```bash
   # Ver qué proceso usa el puerto 8000
   lsof -i :8000
   
   # O en Linux
   netstat -tulpn | grep 8000
   ```

### Problema: Base de Datos no Conecta

**Síntomas**: El backend no puede conectarse a PostgreSQL

**Diagnóstico**:

```bash
# Ver logs del backend
kubectl logs -n retrogamecloud -l app=backend --tail=100

# Ver si PostgreSQL está corriendo
kubectl get pods -n retrogamecloud -l app=postgres
```

**Soluciones**:

1. **Verificar variables de entorno**:
   ```bash
   kubectl exec -n retrogamecloud deployment/backend-deployment -- env | grep DB
   ```

2. **Probar conectividad desde el backend**:
   ```bash
   kubectl exec -it -n retrogamecloud deployment/backend-deployment -- sh
   # Dentro del pod:
   nc -zv gamehub-database-service 5432
   ```

3. **Verificar credenciales**:
   - Revisa que las variables `DB_USER`, `DB_PASSWORD`, `DB_NAME` sean correctas
   - Verifica que coincidan con las del deployment de PostgreSQL

### Problema: Argo CD no Sincroniza

**Síntomas**: La aplicación está "OutOfSync" y no se sincroniza automáticamente

**Soluciones**:

1. **Sincronización manual**:
   - Ve a la UI de Argo CD
   - Haz clic en **Sync** → **Synchronize**

2. **Habilitar auto-sync**:
   ```bash
   # Editar la aplicación
   kubectl edit application retro-game-hub -n argocd
   
   # Agregar en spec:
   # syncPolicy:
   #   automated:
   #     prune: true
   #     selfHeal: true
   ```

3. **Verificar permisos del repositorio**:
   - Settings → Repositories
   - Verifica que la conexión sea exitosa
   - Actualiza el PAT si es necesario

---

## 🧹 Limpieza

### Opción 1: Limpieza con Despliegue Manual

```bash
# Eliminar todos los recursos del namespace
kubectl delete namespace retrogamecloud

# Detener port-forwards
pkill -f "kubectl port-forward"

# Detener Minikube
minikube stop

# (Opcional) Eliminar completamente el cluster
minikube delete
```

### Opción 2: Limpieza con Argo CD

```bash
# Eliminar la aplicación de Argo CD
kubectl delete -f gitops/argocd-application.yaml

# Eliminar el namespace
kubectl delete namespace retrogamecloud

# (Opcional) Desinstalar Argo CD
kubectl delete namespace argocd

# Detener port-forwards
pkill -f "kubectl port-forward"

# Detener Minikube
minikube stop
minikube delete
```

### Limpieza de Imágenes Docker Locales

```bash
# Ver imágenes descargadas
docker images | grep retrogamecloud

# Eliminar imágenes específicas
docker rmi ghcr.io/retrogamecloud/backend:latest
docker rmi ghcr.io/retrogamecloud/frontend:latest

# O eliminar todas las imágenes no usadas
docker image prune -a
```

---

## 📚 Recursos

### Documentación Oficial

- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/) - Guía completa de Minikube
- [kubectl Documentation](https://kubernetes.io/docs/reference/kubectl/) - Referencia de comandos kubectl
- [Kubernetes Documentation](https://kubernetes.io/docs/home/) - Documentación oficial de Kubernetes
- [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) - Guía de GHCR
- [Argo CD Documentation](https://argo-cd.readthedocs.io/en/stable/) - Documentación de Argo CD
- [Kong Gateway Documentation](https://docs.konghq.com/) - Documentación de Kong

### Tutoriales Recomendados

- [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/) - Tutorial interactivo de Kubernetes
- [GitOps with Argo CD](https://argo-cd.readthedocs.io/en/stable/getting_started/) - Primeros pasos con GitOps
- [Docker for Beginners](https://docker-curriculum.com/) - Introducción a Docker

### Herramientas Útiles

- [k9s](https://k9scli.io/) - Terminal UI para gestionar clusters de Kubernetes
- [Lens](https://k8slens.dev/) - IDE para Kubernetes
- [kubectx/kubens](https://github.com/ahmetb/kubectx) - Cambiar rápido entre contextos y namespaces

---

## 📄 Licencia

Este proyecto es parte de un ejercicio educativo del bootcamp **KC12 DevOps**.

---

## 🤝 Contribuciones

Si encuentras algún problema o tienes sugerencias:

1. Abre un issue en el repositorio
2. Describe el problema o mejora
3. Si es posible, incluye logs y pasos para reproducir

---

**¡Disfruta jugando a los clásicos! 🎮**

---

## 📝 Notas Finales

> [!NOTE]
> Este README está diseñado para ser seguido paso a paso. Si es tu primera vez:
> 1. Lee la sección de **Prerrequisitos**
> 2. Entiende las **Imágenes Docker** que se usan
> 3. Empieza con la **Opción 1: Despliegue Manual**
> 4. Una vez familiarizado, prueba la **Opción 2: GitOps con Argo CD**

> [!TIP]
> Guarda los comandos más usados en un script para facilitar el despliegue:
> ```bash
> # deploy.sh
> #!/bin/bash
> minikube start --driver=docker
> kubectl apply -f 00-namespace.yaml
> kubectl create secret docker-registry ghcr-secret \
>   --docker-server=ghcr.io \
>   --docker-username=$GITHUB_USER \
>   --docker-password=$GITHUB_PAT \
>   -n retrogamecloud
> kubectl apply -f 01-postgres.yaml -f 02-backend.yaml -f 03-cdn.yaml -f 04-frontend.yaml -f 05-kong.yaml
> kubectl wait --for=condition=ready pod --all -n retrogamecloud --timeout=300s
> ```
