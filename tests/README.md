# Kubernetes Manifests Testing

## Descripción
Suite de tests para validar la configuración de los manifiestos de Kubernetes del proyecto RetroGameCloud.

## Instalación
```bash
npm install
```

## Ejecutar Tests
```bash
# Ejecutar todos los tests
npm test

# Ejecutar en modo watch
npm run test:watch

# Ejecutar para CI/CD
npm run test:ci
```

## Cobertura de Tests

Los tests validan:

### Namespace
- ✅ Configuración del namespace `retrogamecloud`

### PostgreSQL
- ✅ Secret con credenciales (DB, USER, PASSWORD)
- ✅ ConfigMap con script de inicialización
- ✅ Tablas: users, games, scores, refresh_tokens, user_stats, score_history
- ✅ Datos seed de 10 juegos
- ✅ StatefulSet con imagen postgres:15-alpine
- ✅ Service en puerto 5432

### Backend
- ✅ Deployment con 2 réplicas
- ✅ Variables de entorno: PORT, NODE_ENV, DATABASE_URL, JWT_SECRET
- ✅ Configuración de JWT_SECRET
- ✅ Conexión a PostgreSQL
- ✅ Service en puerto 3000
- ✅ Readiness probe en /health

### CDN
- ✅ Deployment con 2 réplicas
- ✅ Imagen nginx
- ✅ Service en puerto 80

### Frontend
- ✅ Deployment con 2 réplicas
- ✅ Variables de entorno: PORT, NODE_ENV, API_GATEWAY_URL, CDN_BASE_URL
- ✅ Service en puerto 8081

### Kong
- ✅ ConfigMap con kong.yml
- ✅ Deployment con imagen kong
- ✅ Service con puertos 80, 8001, 8443
- ✅ Readiness probe en /status

### Validaciones Generales
- ✅ Todos los recursos usan el namespace `retrogamecloud`
- ✅ Todos los deployments tienen labels
- ✅ Todos los services tienen selectors
- ✅ Verificación de recursos (requests/limits) cuando están definidos

## Estructura de Tests
```
tests/
  └── manifests.test.js    # Suite completa de validación
```

## Threshold de Cobertura
- Branches: 70%
- Functions: 70%
- Lines: 70%
- Statements: 70%
