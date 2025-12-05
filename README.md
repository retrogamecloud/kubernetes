# Retro Game Hub - Despliegue con GitOps (Argo CD)

Bienvenido a **Retro Game Hub**, una plataforma web para jugar juegos clásicos de DOS directamente en tu navegador. Este proyecto utiliza una arquitectura moderna basada en microservicios, desplegada en Kubernetes y gestionada mediante **GitOps con Argo CD**.

---

## Descripción del Repositorio

Este repositorio contiene todos los manifiestos de Kubernetes (.yaml) necesarios para desplegar RetroGameCloud en clusters locales (Minikube) o en AWS EKS (Elastic Kubernetes Service). 

**Características principales:**
- ✅ Manifiestos YAML para Backend, Frontend, Kong Gateway, CDN y PostgreSQL
- ✅ Configuración GitOps con Argo CD para despliegue automático desde Git
- ✅ Monitoreo completo con Prometheus + Grafana + AlertManager
- ✅ Auto-escalado inteligente con Karpenter
- ✅ Respaldos automáticos de base de datos
- ✅ Validación de seguridad (RBAC, Network Policies, Sealed Secrets)
- ✅ Integración con AWS Secrets Manager y IAM

**Servicios orquestados:**
1. **Backend API** - Node.js/Express, autenticación JWT, gestión de usuarios y puntuaciones
2. **Frontend** - Servidor HTTP con interfaz web responsiva
3. **Kong Gateway** - API Gateway con rate-limiting y CORS
4. **CDN** - Nginx para servir assets estáticos (juegos .jsdos, imágenes)
5. **PostgreSQL** - Base de datos relacional con persistencia multi-AZ
6. **ArgoCD** - GitOps para sincronización automática desde Git
7. **Prometheus + Grafana** - Monitoreo y visualización de métricas

---

## Tabla de Contenidos

- [Descripción del Repositorio](#descripción-del-repositorio)
- [Stack Tecnológico](#stack-tecnológico)
- [Arquitectura de Microservicios](#arquitectura-de-microservicios)
- [Prerrequisitos](#prerrequisitos)
- [Imágenes Docker Utilizadas](#imágenes-docker-utilizadas)
- [Despliegue con Argo CD](#despliegue-con-argo-cd-gitops)
- [Acceso a la Aplicación](#acceso-a-la-aplicación)
- [Actualización de Imágenes](#actualización-de-imágenes)
- [Verificación y Pruebas](#verificación-y-pruebas)
- [Solución de Problemas](#solución-de-problemas)
- [Limpieza](#limpieza)
- [Recursos](#recursos)

---

## Stack Tecnológico

### Orquestación y Container

| Componente | Versión | Descripción |
|---|---|---|
| **Kubernetes** | 1.34 | Orquestación de contenedores |
| **Minikube** | 1.37.0+ | Cluster local para desarrollo |
| **Docker** | 20.10+ | Container runtime |
| **kubectl** | 1.34+ | CLI para Kubernetes |

### GitOps y Automatización

| Componente | Versión | Descripción |
|---|---|---|
| **Argo CD** | v2.10+ | GitOps deployment automation |
| **Karpenter** | Latest | Auto-scaling inteligente de nodos |
| **Sealed Secrets** | Latest | Encriptación de secretos en Git |

### Monitoreo y Observabilidad

| Componente | Versión | Descripción |
|---|---|---|
| **Prometheus** | Latest | Recolección de métricas |
| **Grafana** | Latest | Visualización de dashboards |
| **AlertManager** | Latest | Gestión y enrutamiento de alertas |
| **kube-state-metrics** | Latest | Métricas de estado de K8s |
| **node-exporter** | Latest | Métricas de nodos |

### Aplicaciones

| Componente | Versión | Descripción |
|---|---|---|
| **Backend** | Latest | API Node.js/Express |
| **Frontend** | Latest | Aplicación web HTML/CSS/JS |
| **Kong Gateway** | 3.3-alpine | API Gateway y LB |
| **PostgreSQL** | 15-alpine | Base de datos relacional |
| **Nginx CDN** | Latest | Servidor de assets estáticos |

### Integración con AWS

| Servicio | Descripción |
|---|---|
| **AWS EKS** | Kubernetes gestionado en AWS |
| **AWS Secrets Manager** | Gestión centralizada de secretos |
| **AWS IAM** | Autenticación y autorización |
| **AWS RDS** | Base de datos relacional gestionada (alternativa a BD en K8s) |
| **AWS CloudWatch** | Logs y monitoreo centralizado |

### Secrets en AWS Secrets Manager

> **IMPORTANTE:** Todos los secrets del proyecto (credenciales, API keys, contraseñas, certificados, tokens) se almacenan **exclusivamente en AWS Secrets Manager** y **NO están en este repositorio**. Los manifiestos de Kubernetes utilizan referencias seguras a estos secrets mediante IAM e IRSA (IAM Roles for Service Accounts).

---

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

## Prerrequisitos

Antes de comenzar, asegúrate de tener instalado:

- **Minikube** v1.37.0+ ([Guía de instalación](https://minikube.sigs.k8s.io/docs/start/))
- **kubectl** compatible con Kubernetes v1.34+ ([Guía de instalación](https://kubernetes.io/docs/tasks/tools/))
- **Docker** ([Guía de instalación](https://docs.docker.com/get-docker/))
- **GitHub Personal Access Token (PAT)** con permiso `read:packages` ([Crear PAT](https://github.com/settings/tokens))

> [!TIP]
> Este README está diseñado para seguirse paso a paso. Si es tu primera vez con Kubernetes y GitOps, tómate tu tiempo en cada sección.

---

## Imágenes Docker Utilizadas

Este proyecto utiliza imágenes alojadas en **GitHub Container Registry (GHCR)**. Todas las imágenes requieren autenticación para descargarlas.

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

## Despliegue con Argo CD (GitOps)

GitOps es una metodología donde:
1. El **estado deseado** de tu infraestructura está en Git
2. Un agente (Argo CD) **sincroniza automáticamente** el cluster con Git
3. Cualquier cambio en Git se **despliega automáticamente**

### Paso 1: Iniciar Minikube

```bash
# Iniciar Minikube con Docker como driver
minikube start --driver=docker

# Verificar que el cluster esté corriendo
kubectl cluster-info
```

### Paso 2: Instalar Argo CD

```bash
# Crear namespace para Argo CD
kubectl create namespace argocd

# Instalar Argo CD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Esperar a que todos los pods de Argo CD estén listos (puede tardar 2-3 minutos)
kubectl wait --for=condition=ready pod --all -n argocd --timeout=300s
```

> [!NOTE]
> Si el comando `wait` falla por timeout, verifica el estado con `kubectl get pods -n argocd` y espera a que todos estén `Running`.

### Paso 3: Acceder a la Interfaz de Argo CD

**Obtener la contraseña inicial:**

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

> [!IMPORTANT]
> Guarda esta contraseña, la necesitarás para acceder a la interfaz web de Argo CD.

**Configurar port-forward para acceder a la UI:**

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443 --address=0.0.0.0
```

**Acceder a la interfaz:**

1. Abre tu navegador en: **https://localhost:8080**
2. Acepta el certificado autofirmado (es normal en desarrollo local)
3. Inicia sesión:
   - **Usuario**: `admin`
   - **Password**: La obtenida en el paso anterior

> [!TIP]
> Deja esta terminal abierta con el port-forward corriendo. Abre una nueva terminal para continuar con los siguientes pasos.

### Paso 4: Conectar el Repositorio de GitHub

En la interfaz de Argo CD:

1. Ve a **Settings** → **Repositories**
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
> El PAT debe tener permisos para leer repositorios. Si tu repositorio es público, este paso es opcional pero recomendado.

### Paso 5: Crear el Namespace y Secreto GHCR

Abre una **nueva terminal** y ejecuta:

```bash
# Crear el namespace para la aplicación
kubectl create namespace retrogamecloud

# Crear el secreto para descargar imágenes de GHCR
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
3. Haz clic en la aplicación para ver los detalles
4. Presiona el botón **Sync** → **Synchronize**
5. Espera a que el estado cambie a:
   - ✅ **Synced**: El cluster coincide con Git
   - ✅ **Healthy**: Todos los recursos están funcionando

> [!NOTE]
> La sincronización puede tardar 2-5 minutos. Puedes ver el progreso en tiempo real en la interfaz de Argo CD.

### Paso 8: Verificar el Despliegue

```bash
# Ver todos los recursos desplegados
kubectl get all -n retrogamecloud

# Verificar que los pods estén corriendo
kubectl get pods -n retrogamecloud

# Deberías ver algo como:
# NAME                          READY   STATUS    RESTARTS   AGE
# backend-xxx                   1/1     Running   0          2m
# frontend-xxx                  1/1     Running   0          2m
# cdn-xxx                       1/1     Running   0          2m
# kong-xxx                      1/1     Running   0          2m
# gamehub-database-xxx          1/1     Running   0          2m
```

---

## Acceso a la Aplicación

Una vez que todos los pods estén en estado `Running`, necesitas configurar port-forwarding para acceder a la aplicación desde tu navegador.

### Configurar Port-Forwarding

Abre **nuevas terminales** (una para cada servicio) y ejecuta:

**Terminal 1 - Kong Gateway (Punto de entrada principal):**
```bash
kubectl port-forward -n retrogamecloud service/kong-service 8000:80 --address=0.0.0.0
```

**Terminal 2 - Frontend:**
```bash
kubectl port-forward -n retrogamecloud service/frontend-service 8081:8081 --address=0.0.0.0
```

**Terminal 3 - CDN:**
```bash
kubectl port-forward -n retrogamecloud service/cdn-service 8086:80 --address=0.0.0.0
```

**Terminal 4 - Backend (opcional, para debugging):**
```bash
kubectl port-forward -n retrogamecloud service/backend-service 3000:3000 --address=0.0.0.0
```

> [!TIP]
> Puedes ejecutar todos los port-forwards en segundo plano con un solo comando:
> ```bash
> kubectl port-forward -n retrogamecloud service/kong-service 8000:80 --address=0.0.0.0 & \
> kubectl port-forward -n retrogamecloud service/frontend-service 8081:8081 --address=0.0.0.0 & \
> kubectl port-forward -n retrogamecloud service/cdn-service 8086:80 --address=0.0.0.0 & \
> kubectl port-forward -n retrogamecloud service/backend-service 3000:3000 --address=0.0.0.0 &
> ```

### Acceder desde el Navegador

¡Listo! Abre tu navegador y accede a:

- **Aplicación Principal (Frontend)**: http://localhost:8081
- **API Gateway (Kong)**: http://localhost:8000
- **CDN (Assets/Juegos)**: http://localhost:8086
- **Backend API Directo**: http://localhost:3000

> [!NOTE]
> La aplicación principal está en el puerto **8081**. Los otros puertos son para acceso directo a servicios específicos.

### Prueba Rápida

```bash
# Verificar que el frontend responde
curl http://localhost:8081/

# Verificar el API a través de Kong
curl http://localhost:8000/api/rankings/games/doom

# Verificar el CDN
curl -I http://localhost:8086/juegos/doom.jsdos

# Verificar el backend directamente
curl http://localhost:3000/health
```

---

## Actualización de Imágenes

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

### Habilitar Auto-Sync

Para que Argo CD sincronice automáticamente los cambios:

1. Ve a la interfaz de Argo CD
2. Haz clic en tu aplicación **retro-game-hub**
3. Haz clic en **App Details** → **Sync Policy**
4. Habilita:
   - ✅ **Auto-Sync**: Sincroniza automáticamente
   - ✅ **Prune Resources**: Elimina recursos obsoletos
   - ✅ **Self Heal**: Revierte cambios manuales

O edita el manifiesto:

```bash
kubectl edit application retro-game-hub -n argocd
```

Agrega en `spec`:
```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
```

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

# 3. Hacer commit y push del cambio
git add 02-backend.yaml
git commit -m "Update backend to sha-abc123"
git push

# 4. Argo CD detectará el cambio y sincronizará automáticamente
# O sincroniza manualmente desde la UI de Argo CD
```

---

## Verificación y Pruebas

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

# Ver logs del frontend
kubectl logs -n retrogamecloud -l app=frontend --tail=50

# Ver logs de un pod específico
kubectl logs -n retrogamecloud <nombre-del-pod>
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
# curl http://frontend-service:8081/
```

---

## Solución de Problemas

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

### Problema: No Puedo Acceder a la Aplicación Web

**Síntomas**: Los pods están corriendo pero no puedes acceder desde el navegador

**Soluciones**:

1. **Verificar port-forwards activos**:
   ```bash
   # Ver procesos de port-forward
   ps aux | grep "kubectl port-forward"
   ```

2. **Reiniciar todos los port-forwards**:
   ```bash
   # Matar todos los port-forwards
   pkill -f "kubectl port-forward"
   
   # Reiniciar
   kubectl port-forward -n retrogamecloud service/frontend-service 8081:8081 --address=0.0.0.0 &
   kubectl port-forward -n retrogamecloud service/kong-service 8000:80 --address=0.0.0.0 &
   kubectl port-forward -n retrogamecloud service/cdn-service 8086:80 --address=0.0.0.0 &
   ```

3. **Verificar que los servicios están expuestos**:
   ```bash
   kubectl get svc -n retrogamecloud
   # Deberías ver kong-service, frontend-service, cdn-service, etc.
   ```

---

## Limpieza

### Eliminar la Aplicación

```bash
# Eliminar la aplicación de Argo CD
kubectl delete -f gitops/argocd-application.yaml

# Eliminar el namespace (esto elimina todos los recursos)
kubectl delete namespace retrogamecloud
```

### Detener Port-Forwards

```bash
# Matar todos los procesos de port-forward
pkill -f "kubectl port-forward"
```

### Desinstalar Argo CD (Opcional)

```bash
# Eliminar Argo CD completamente
kubectl delete namespace argocd
```

### Detener y Eliminar Minikube

```bash
# Detener Minikube
minikube stop

# (Opcional) Eliminar completamente el cluster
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

## Recursos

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

## Licencia

Este proyecto es parte de un ejercicio educativo del bootcamp **KC12 DevOps**.

---

**¡Disfruta jugando a los clásicos! 🎮**

---

## Guía Rápida de Comandos

### Comandos Esenciales

```bash
# 1. Iniciar Minikube
minikube start --driver=docker

# 2. Instalar Argo CD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 3. Obtener password de Argo CD
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo

# 4. Port-forward Argo CD
kubectl port-forward svc/argocd-server -n argocd 8080:443 --address=0.0.0.0

# 5. Crear namespace y secreto
kubectl create namespace retrogamecloud
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=TU_USUARIO_GITHUB \
  --docker-password=TU_GITHUB_PAT \
  -n retrogamecloud

# 6. Desplegar aplicación
kubectl apply -f gitops/argocd-application.yaml

# 7. Port-forwards para acceder a la aplicación
kubectl port-forward -n retrogamecloud service/frontend-service 8081:8081 --address=0.0.0.0 &
kubectl port-forward -n retrogamecloud service/kong-service 8000:80 --address=0.0.0.0 &
kubectl port-forward -n retrogamecloud service/cdn-service 8086:80 --address=0.0.0.0 &

# 8. Acceder a la aplicación
# Frontend: http://localhost:8081
# Kong: http://localhost:8000
# CDN: http://localhost:8086
```

### Comandos de Verificación

```bash
# Ver estado de pods
kubectl get pods -n retrogamecloud

# Ver logs
kubectl logs -n retrogamecloud -l app=backend --tail=50

# Ver todos los recursos
kubectl get all -n retrogamecloud

# Ver eventos
kubectl get events -n retrogamecloud --sort-by='.lastTimestamp'
```

### Comandos de Limpieza

```bash
# Eliminar aplicación
kubectl delete -f gitops/argocd-application.yaml
kubectl delete namespace retrogamecloud

# Detener port-forwards
pkill -f "kubectl port-forward"

# Detener Minikube
minikube stop
minikube delete
```

---

> [!NOTE]
> **Flujo Recomendado**:
> 1. Sigue los pasos del 1 al 7 en orden
> 2. Accede a Argo CD (https://localhost:8080) y sincroniza la aplicación
> 3. Espera a que todos los pods estén `Running`
> 4. Accede a la aplicación en http://localhost:8081
> 5. ¡Disfruta! 🎮

---

## Despliegue en AWS EKS

Para desplegar en un cluster EKS en producción, sigue estos pasos:

### Paso 1: Crear Cluster EKS

Ver: [infrastructure/README.md](./../infrastructure/README.md)

```bash
cd infrastructure/terraform

# Configurar variables
cat terraform.tfvars
# cluster_name = "retrogame-cluster"
# cluster_version = "1.34"
# aws_region = "eu-west-1"

# Desplegar
terraform init
terraform plan -out=tfplan
terraform apply tfplan

# Esperar 20-30 minutos
# El cluster EKS se crea automáticamente
```

### Paso 2: Configurar kubeconfig

```bash
# Conectar kubectl al cluster EKS
aws eks update-kubeconfig \
  --name retrogame-cluster \
  --region eu-west-1

# Verificar conexión
kubectl get nodes
# Debería listar 2-10 nodos

# Listar todos los pods
kubectl get pods -A
```

### Paso 3: Instalar ArgoCD

```bash
# Crear namespace
kubectl create namespace argocd

# Instalar ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Esperar a que pods estén ready
kubectl rollout status deployment/argocd-server -n argocd
kubectl rollout status deployment/argocd-repo-server -n argocd

# Obtener contraseña
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo

# Acceder a ArgoCD
kubectl port-forward svc/argocd-server -n argocd 8080:443
# https://localhost:8080
# Usuario: admin
# Contraseña: (la que obtuviste arriba)
```

### Paso 4: Crear namespace y secretos

```bash
# Crear namespace
kubectl create namespace retrogamecloud

# Crear secretos desde AWS Secrets Manager
aws secretsmanager get-secret-value \
  --secret-id retrogame/db-password \
  --region eu-west-1 \
  --query SecretString \
  --output text

# Crear secret en K8s
kubectl create secret generic postgres-secret \
  -n retrogamecloud \
  --from-literal=password='<contraseña-db>'

# Secret para JWT
kubectl create secret generic jwt-secret \
  -n retrogamecloud \
  --from-literal=secret='<tu-jwt-secret>'

# Verificar
kubectl get secrets -n retrogamecloud
```

### Paso 5: Desplegar Aplicación via ArgoCD

```bash
# Aplicar manifests de K8s
kubectl apply -f kubernetes/00-namespace.yaml
kubectl apply -f kubernetes/01-postgres.yaml
kubectl apply -f kubernetes/02-backend.yaml
kubectl apply -f kubernetes/03-cdn.yaml
kubectl apply -f kubernetes/04-frontend.yaml
kubectl apply -f kubernetes/05-kong.yaml

# O usar ArgoCD Application
cat > argocd-app.yaml << EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: retrogamecloud
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/retrogamecloud/kubernetes.git
    targetRevision: main
    path: kubernetes
  destination:
    server: https://kubernetes.default.svc
    namespace: retrogamecloud
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
EOF

kubectl apply -f argocd-app.yaml

# Sincronizar (esperar a que todos los pods estén Running)
argocd app sync retrogamecloud
```

### Paso 6: Configurar Ingress con ALB

```bash
# Instalar AWS Load Balancer Controller
helm repo add eks https://aws.github.io/eks-charts
helm repo update
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=retrogame-cluster

# Crear Ingress
cat > ingress.yaml << EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: retrogame-ingress
  namespace: retrogamecloud
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  rules:
  - host: retrogamehub.games
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: kong-service
            port:
              number: 8000
  - host: api.retrogamehub.games
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: backend-service
            port:
              number: 3000
EOF

kubectl apply -f ingress.yaml

# Obtener ALB URL
kubectl get ingress -n retrogamecloud
# Copiar HOSTS value en Route53
```

---

## Monitoreo

### Prometheus + Grafana

```bash
# Instalar Prometheus
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  --create-namespace

# Acceder a Prometheus
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090

# Acceder a Grafana
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
# Usuario: admin
# Contraseña: prom-operator

# Ver métricas
# CPU: node_cpu_seconds_total
# Memoria: node_memory_MemAvailable_bytes
# Pods: kubelet_running_pods
```

### CloudWatch Monitoring

```bash
# Instalar CloudWatch Container Insights
ClusterName=retrogame-cluster
RegionName=eu-west-1
FluentBitHttpPort='2020'
FluentBitReadFromHead='Off'
[[ ${FluentBitReadFromHead} = 'On' ]] && FluentBitReadFromTail='Off'|| FluentBitReadFromTail='On'
[[ -z ${FluentBitHttpPort} ]] && FluentBitHttpPort='2020'

curl https://raw.githubusercontent.com/aws-samples/amazon-cloudwatch-container-insights/latest/k8s-deployment-manifest-templates/deployment-windows.json | \
  sed "s/{{cluster_name}}/${ClusterName}/;s/{{region_name}}/${RegionName}/;s/{{http_server_toggle}}/${ENABLE_FLUENT_BIT_HTTP_SERVER}/;s/{{http_server_port}}/${FluentBitHttpPort}/;s/{{read_from_head}}/${FluentBitReadFromHead}/;s/{{read_from_tail}}/${FluentBitReadFromTail}/;" | \
  kubectl apply -f -

# Ver logs en CloudWatch
aws logs tail /aws/containerinsights/retrogame-cluster/performance --follow
```

### Alertas

```bash
# Crear AlertManager ConfigMap
cat > alertmanager-config.yaml << EOF
global:
  resolve_timeout: 5m

route:
  receiver: 'default'
  group_by: ['alertname', 'cluster', 'service']

receivers:
- name: 'default'
  # Configurar destino de alertas según tu infraestructura
  # (email, Slack, webhook, etc.)
EOF

kubectl apply -f alertmanager-config.yaml -n monitoring
```

---

## Actualización de Imágenes

### Rolling Update Automático

```bash
# Actualizar imagen del backend
kubectl set image deployment/backend \
  backend=ghcr.io/retrogamecloud/backend:v1.2.0 \
  -n retrogamecloud

# Verificar rollout
kubectl rollout status deployment/backend -n retrogamecloud

# Ver histórico de rollouts
kubectl rollout history deployment/backend -n retrogamecloud
```

### Rollback a Versión Anterior

```bash
# Deshacer último rollout
kubectl rollout undo deployment/backend -n retrogamecloud

# Rollback a revisión específica
kubectl rollout undo deployment/backend --to-revision=2 -n retrogamecloud

# Verificar
kubectl rollout status deployment/backend -n retrogamecloud
```

### Estrategia Canary Deployment

```bash
# Crear 2 deployments: stable + canary
cat > backend-canary.yaml << EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-canary
  namespace: retrogamecloud
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
      version: canary
  template:
    metadata:
      labels:
        app: backend
        version: canary
    spec:
      containers:
      - name: backend
        image: ghcr.io/retrogamecloud/backend:v1.3.0-rc1
        # ... resto de config
EOF

# Aplicar
kubectl apply -f backend-canary.yaml

# Monitorear 10-15 minutos en canary
# Si todo funciona bien, actualizar producción
kubectl patch deployment backend \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"backend","image":"ghcr.io/retrogamecloud/backend:v1.3.0"}]}}}}'

# Limpiar canary
kubectl delete deployment backend-canary -n retrogamecloud
```

---

## Rollback & Limpieza

### Rollback Completo de Aplicación

```bash
# Deshacer último sync de ArgoCD
argocd app rollback retrogamecloud latest

# O rollback a revisión anterior
argocd app rollback retrogamecloud 1

# Sincronizar
argocd app sync retrogamecloud

# Esperar a que pods estén running
kubectl rollout status deployment/backend -n retrogamecloud
kubectl rollout status deployment/frontend -n retrogamecloud
```

### Eliminar Namespace

```bash
# CUIDADO: Elimina TODOS los recursos

kubectl delete namespace retrogamecloud

# Esperar a que se eliminen
kubectl get ns

# Eliminar ArgoCD
kubectl delete namespace argocd
```

### Restaurar de Backup

```bash
# Backup de BD
kubectl exec -it postgres-0 -n retrogamecloud -- \
  pg_dump -U postgres retrogamecloud > backup.sql

# Restaurar
kubectl cp backup.sql postgres-0:/tmp/ -n retrogamecloud
kubectl exec -it postgres-0 -n retrogamecloud -- \
  psql -U postgres retrogamecloud < /tmp/backup.sql
```

---

## Costos AWS

Ver: [infrastructure/README.md#costos-aws](./../infrastructure/README.md#costos-aws)

| Servicio | Estimado/mes |
|----------|-------------|
| EKS | $73 |
| EC2 (Nodos) | $30-120 |
| RDS (PostgreSQL) | $28-85 |
| ALB | $16 |
| NAT Gateway | $10-32 |
| Otros | $10-60 |
| **Total** | **~$166-206 (dev)** / **~$401-601 (prod)** |

---

## Pipeline CI/CD

Este repositorio implementa validaciones automáticas mediante GitHub Actions para asegurar la integridad y seguridad de los manifiestos Kubernetes.

### Validaciones Automáticas

Cada vez que haces un push o abres un Pull Request, se ejecutan automáticamente:

✅ **Validación YAML:** Kube-score y kubeval verifican sintaxis de manifiestos  
✅ **Escaneo de Vulnerabilidades:** Trivy valida manifiestos y detecta problemas de seguridad  
✅ **Seguridad:** Network Policies, RBAC y Pod Security Standards validados  
✅ **Análisis Estático:** SonarCloud detecta misconfigurations y issues  
✅ **Limpieza:** Eliminación automática de ramas antiguas (> 30 días)  

### Workflows Disponibles

| Workflow | Trigger | Descripción |
|---|---|---|
| **ci.yml** | Push a `main`, PR | Validación de manifiestos y escaneos de seguridad |
| **delete-old-branchs.yml** | Manual (workflow_dispatch) | Limpia ramas automáticas > 30 días |
| **dependabot.yml** | Scheduled (diario) | Mantener dependencias actualizadas |

**Documentación detallada:** Ver [`.github/README-WF.md`](./.github/README-WF.md) para más información sobre cada workflow, triggers, variables y secrets.

---

## Secretos & Seguridad

Ver: [SECRETS-STRATEGY.md](./../.github/docs/SECRETS-STRATEGY.md)

**En Kubernetes:**
- `kubectl create secret generic` para credenciales
- `sealed-secrets` para encriptación en git
- AWS Secrets Manager para gestión centralizada
- Rotación automática de credenciales

---

## Documentación de Workflows

- **Workflows CI/CD:** [.github/README-WF.md](./.github/README-WF.md)
- **Documentación General:** [/README.md](/../README.md)
- **Kubernetes Docs:** https://kubernetes.io/docs/
- **ArgoCD Docs:** https://argo-cd.readthedocs.io/

### Repositorios Relacionados
- [Backend](https://github.com/retrogamecloud/backend/blob/main/README.md)
- [Frontend](https://github.com/retrogamecloud/frontend/blob/main/README.md)
- [Kong Gateway](https://github.com/retrogamecloud/kong/blob/main/README.md)
- [Infrastructure](https://github.com/retrogamecloud/infrastructure)
- [Documentación Centralizada](https://github.com/retrogamecloud/docs)

---

**Última actualización:** 1 de diciembre de 2025  
**Versión:** 1.5  
**Mantenedor:** RetroGameCloud DevOps Team
