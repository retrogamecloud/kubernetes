# 🧪 Testing - Kubernetes Manifests

[![Node.js](https://img.shields.io/badge/Node.js-20-green?logo=node.js)](https://nodejs.org/)
[![Jest](https://img.shields.io/badge/Jest-29.7-blue?logo=jest)](https://jestjs.io/)

Suite de tests para validar y verificar la configuración de manifiestos Kubernetes de RetroGameCloud. Tests de YAML validation, schema compliance, e integración.

---

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Estructura de Tests](#estructura-de-tests)
- [Setup & Instalación](#setup--instalación)
- [Ejecutar Tests](#ejecutar-tests)
- [Tipos de Tests](#tipos-de-tests)
- [Schema Validation](#schema-validation)
- [Testing Manifiestos](#testing-manifiestos)
- [CI/CD Integration](#cicd-integration)
- [Troubleshooting](#troubleshooting)

---

## 📖 Descripción

Este directorio contiene tests para validar:

✅ **YAML Syntax** - Manifiestos K8s válidos  
✅ **Schema Compliance** - Cumple con especificación K8s v1.34  
✅ **Resource Configuration** - Nombres, labels, annotations  
✅ **Security** - SecurityContext, RBAC, Network Policies  
✅ **Resource Limits** - Memory, CPU requests/limits  
✅ **Health Checks** - Readiness/Liveness probes  
✅ **Secrets Management** - Variables sensibles en Secrets (no ConfigMaps)  
✅ **Environment Variables** - Configuración correcta por entorno  

---

## 📁 Estructura de Tests

```
tests/
├── README.md                 # Este archivo
├── manifests/
│   ├── namespace.test.js    # Tests para 00-namespace.yaml
│   ├── postgres.test.js     # Tests para 01-postgres.yaml
│   ├── backend.test.js      # Tests para 02-backend.yaml
│   ├── cdn.test.js          # Tests para 03-cdn.yaml
│   ├── frontend.test.js     # Tests para 04-frontend.yaml
│   └── kong.test.js         # Tests para 05-kong.yaml
├── schemas/
│   └── kubernetes-schema.json # OpenAPI schema K8s v1.34
├── fixtures/
│   ├── valid-deployment.yaml
│   ├── invalid-deployment.yaml
│   └── mock-manifests.json
└── utils/
    ├── yaml-parser.js       # Parse YAML files
    ├── schema-validator.js  # Validate against K8s schema
    └── helm-lint.js         # Lint Helm charts (si aplica)
```

---

## ⚙️ Setup & Instalación

### Requisitos Previos

```bash
# Node.js 20+
node --version
# v20.19.5

# kubectl (para validación en vivo)
kubectl version --client
# v1.34+
```

### Instalación

```bash
# 1. Navegar al directorio
cd kubernetes

# 2. Instalar dependencias
npm install

# 3. Crear .env.test (opcional)
cat > .env.test << EOF
K8S_VERSION=1.34
K8S_NAMESPACE=retrogamecloud
CLUSTER_CONTEXT=minikube
EOF

# 4. Verificar instalación
npm test -- --version
```

---

## 🧪 Ejecutar Tests

### Todos los Tests

```bash
npm test
```

**Output esperado:**
```
PASS tests/manifests/namespace.test.js
PASS tests/manifests/postgres.test.js
PASS tests/manifests/backend.test.js
PASS tests/manifests/cdn.test.js
PASS tests/manifests/frontend.test.js
PASS tests/manifests/kong.test.js

Test Suites: 6 passed, 6 total
Tests: 42 passed, 42 total
Time: 2.341 s
```

### Tests Específicos

```bash
# Solo namespace
npm test namespace

# Solo backend
npm test backend

# Solo con pattern
npm test -- --testNamePattern="deployment replicas"

# Modo watch (desarrollo)
npm run test:watch

# Con coverage
npm run test:coverage
```

### Validación en Vivo contra Cluster

```bash
# Validar que manifiestos actuales funcionan en cluster
npm run test:cluster

# Validar namespace específico
npm run test:cluster -- --namespace=retrogamecloud
```

---

## 🎯 Tipos de Tests

### 1. YAML Syntax Tests

```javascript
const yaml = require('js-yaml');
const fs = require('fs');

describe('YAML Syntax - 02-backend.yaml', () => {
  test('debe ser YAML válido', () => {
    const content = fs.readFileSync('02-backend.yaml', 'utf8');
    expect(() => yaml.load(content)).not.toThrow();
  });

  test('debe parsear como objeto válido', () => {
    const content = fs.readFileSync('02-backend.yaml', 'utf8');
    const manifest = yaml.load(content);
    expect(manifest).toHaveProperty('apiVersion');
    expect(manifest).toHaveProperty('kind');
    expect(manifest).toHaveProperty('metadata');
    expect(manifest).toHaveProperty('spec');
  });
});
```

### 2. Schema Compliance Tests

```javascript
describe('Schema Validation - Deployment', () => {
  test('Backend Deployment debe cumplir K8s v1.34 schema', () => {
    const deployment = {
      apiVersion: 'apps/v1',
      kind: 'Deployment',
      metadata: {
        name: 'backend',
        namespace: 'retrogamecloud',
        labels: { app: 'backend' }
      },
      spec: {
        replicas: 2,
        selector: { matchLabels: { app: 'backend' } },
        template: { /* ... */ }
      }
    };

    const validator = new SchemaValidator('1.34');
    expect(() => validator.validate('Deployment', deployment)).not.toThrow();
  });
});
```

---

## ✅ Schema Validation

### Validar Manifiestos Localmente

```bash
# Usando kubeval
kubeval *.yaml

# Output:
# 00-namespace.yaml - PASS
# 01-postgres.yaml - PASS
# 02-backend.yaml - PASS
# ...

# Con esquema específico
kubeval --kubernetes-version 1.34 02-backend.yaml
```

---

## 📚 Recursos

- [Kubernetes YAML Validation](https://kubernetes.io/docs/concepts/overview/working-with-objects/kubernetes-objects/)
- [kubeval](https://www.kubeval.com/)
- [Kubernetes OpenAPI Schema](https://github.com/kubernetes/kubernetes/tree/master/api)
- [Jest Testing](https://jestjs.io/docs/getting-started)

---

## 🤝 Contribuir

Ver: [CONTRIBUTING.md](../../.github/CONTRIBUTING.md)

---

**Última actualización:** 1 de diciembre de 2025  
**Versión:** 2.0  
**Mantenedor:** RetroGameCloud DevOps Team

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
