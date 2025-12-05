# Workflows CI/CD

Este documento describe los workflows ubicados en `.github/workflows`, organizados en tres apartados: `ci.yml`, `delete-old-branchs.yml` y `dependabot.yml`. Incluye descripción funcional, condiciones de ejecución, variables/secrets utilizados, estructura de jobs y ejemplos prácticos para ejecución manual. Estos workflows están diseñados para validar integridad de manifiestos Kubernetes, escanear configuraciones en busca de vulnerabilidades de seguridad y mantener el repositorio limpio de ramas automáticas antiguas.

## 📑 Índice

1. **[ci.yml](#ciyml)**
   - [Descripción del workflow](#descripción-del-workflow)
   - [Triggers y condiciones de ejecución](#triggers-y-condiciones-de-ejecución)
   - [Permisos globales](#permisos-globales)
   - [Estructura de jobs](#estructura-de-jobs-paso-a-paso)
   - [Validaciones y seguridad](#validaciones-y-seguridad)
   - [Comportamiento ante fallos](#comportamiento-ante-fallos)

2. **[delete-old-branchs.yml](#delete-old-branchsyml)**
   - [Descripción del workflow](#descripción-del-workflow-1)
   - [Inputs del workflow](#inputs-del-workflow-workflow_dispatch)
   - [Triggers y condiciones de ejecución](#triggers-y-condiciones-de-ejecución-1)
   - [Casos de ejecución](#casos-de-ejecución-y-posibilidades)
   - [Estructura y flujo paso a paso](#estructura-y-flujo-paso-a-paso)
   - [Variables de ambiente](#variables-de-ambiente)
   - [Ejemplos de ejecución manual](#ejemplos-de-ejecución-manual-workflow_dispatch)
   - [Validaciones y seguridad](#validaciones-y-seguridad-1)
   - [Comportamiento ante fallos](#comportamiento-ante-fallos-1)

3. **[dependabot.yml](#dependabotyml)**
   - [Descripción del workflow](#descripción-del-workflow-2)
   - [Configuración actual activa](#configuración-actual-activa)
   - [Triggers y condiciones de ejecución](#triggers-y-condiciones-de-ejecución-2)
   - [Estructura y flujo paso a paso](#estructura-y-flujo-paso-a-paso-1)
   - [Límites y políticas](#límites-y-políticas)
   - [Ejemplos de ejecución automática](#ejemplos-de-ejecución-automática)
   - [Validaciones y seguridad](#validaciones-y-seguridad-2)
   - [Recomendaciones operativas](#recomendaciones-operativas)

4. **[Notas operativas](#notas-operativas)**

5. **[Guía de troubleshooting](#guía-de-troubleshooting)**
   - [ci.yml - Problemas más comunes](#ciyml---problemas-más-comunes)
   - [delete-old-branchs.yml - Problemas más comunes](#delete-old-branchsyml---problemas-más-comunes)
   - [dependabot.yml - Problemas más comunes](#dependabotyml---problemas-más-comunes)

6. **[Referencia](#referencia)**
   - [Tabla de workflows y triggers](#tabla-de-referencia-workflows-y-triggers)
   - [Tabla de secrets requeridos](#tabla-de-secrets-requeridos)

---

## ci.yml

### Descripción del workflow

Archivo: [.github/workflows/ci.yml](https://github.com/retrogamecloud/kubernetes/blob/main/.github/workflows/ci.yml)

  - **Validación completa de manifiestos Kubernetes:** ejecuta múltiples escaneos de seguridad, validación de sintaxis y análisis de configuración.
  - **Kubectl dry-run validation:** verifica que todos los manifiestos YAML son válidos y pueden aplicarse sin errores (dry-run).
  - **Trivy security scan:** escanea configuraciones en busca de vulnerabilidades, secretos expuestos y problemas de seguridad (CRITICAL, HIGH, MEDIUM).
  - **Kubesec security analysis:** analiza manifiestos Kubernetes para identificar prácticas de seguridad débiles y riesgos potenciales.
  - **Checkov IaC scanning:** validación Infrastructure-as-Code con verificación de compliance y buenas prácticas.
  - **Kube-linter best practices:** valida cumplimiento de recomendaciones de Kubernetes (requests/limits, security policies, etc.).
  - **GitHub Security integration:** carga resultados SARIF en la pestaña de Seguridad de GitHub para visualización centralizada.
  - **Exclusión de ramas auto/*:** no ejecuta escaneos exhaustivos en PRs generadas automáticamente por backend/frontend (evita ruido).

### Triggers y condiciones de ejecución

  - **on: push** a `main`. Ejecuta todos los jobs para validar cambios.
  - **on: pull_request** hacia `main`. Ejecuta con exclusión: omite jobs si rama comienza con `auto/` (PRs automáticas).
  - **on: workflow_dispatch** para ejecución manual manual sin restricciones.
  - **Condición global:** `if: github.event_name != 'pull_request' || !startsWith(github.head_ref, 'auto/')` aplicada a jobs específicos omite validaciones exhaustivas en ramas `auto/*`.

### Permisos globales

  - `permissions: contents: read` (lectura de código).
  - `permissions: security-events: write` (escribir resultados de seguridad).
  - `permissions: pull-requests: write` (comentarios en PRs).
  - `permissions: actions: read` (leer estado de acciones).

### Estructura de jobs (paso a paso)

#### 1. `kubectl-validate` (validación de manifiestos)

- Checkout del código fuente.
- Setup de kubectl versión 1.29.0.
- Crear cluster Kind local para validación aislada.
- Ejecutar `kubectl apply --dry-run=client` en todos los archivos `.yaml` en raíz.
- Resume resultados en `$GITHUB_STEP_SUMMARY`; no bloqueante.

#### 2. `trivy-security-scan` (escaneo de vulnerabilidades)

- Checkout del código.
- Ejecutar Trivy en modo `config` contra raíz del repo.
- Generar reporte SARIF y tabla de resultados.
- Filtro: severidades CRITICAL, HIGH, MEDIUM.
- Upload resultados a GitHub Security.
- Exit-code 0 (non-blocking).

#### 3. `kubesec-security-scan` (análisis de seguridad Kubernetes)

- Checkout del código.
- Ejecutar Kubesec en todos los archivos `.yaml` bajo `kubernetes/` si existe.
- Generar `kubesec-results.json`.
- Upload resultados como artifact si archivo existe.
- Non-blocking; continúa si no hay directorio.

#### 4. `checkov-security-scan` (IaC security scanning)

- Checkout del código.
- Ejecutar Checkov para framework Kubernetes.
- Generar SARIF output.
- Upload a GitHub Security.
- `soft_fail: true` → no bloquea.

#### 5. `kube-linter-scan` (validación de buenas prácticas)

- Checkout del código.
- Ejecutar kube-linter en formato SARIF.
- Output en tabla plain.
- Upload a GitHub Security.
- Omitido en PRs `auto/*`.
- Non-blocking.

#### 6. `security-summary` (resumen consolidado)

- **Depende de:** todos los jobs anteriores.
- **Ejecuta si:** evento no es PR O rama no comienza con `auto/`.
- Proporciona mensaje consolidado en `$GITHUB_STEP_SUMMARY`.
- Siempre (`always()`) resumido sin bloquear.

### Validaciones y seguridad

  - **Multi-layer scanning:** Trivy (vulnerabilidades), Kubesec (prácticas K8S), Checkov (compliance), kube-linter (estándares).
  - **GitHub Security integration:** todos los resultados SARIF se cargan para análisis centralizado.
  - **Dry-run validation:** kubectl verifica aplicabilidad sin modificar cluster.
  - **Exclusión de automatismos:** ramas `auto/*` evitan falsos positivos de PR automáticas.
  - **Non-blocking scans:** ningun fallo bloquea pipeline; todos registran resultados para revisión.

### Comportamiento ante fallos

  - **Kubectl dry-run falla:** step falla pero workflow continúa (continue-on-error en algunos steps).
  - **Trivy detecta CRITICAL/HIGH:** registra en SARIF; workflow continúa.
  - **Upload SARIF falla:** continúa; intenta subir pero no bloquea.
  - **Kubesec no encuentra `kubernetes/`:** se omite gracefully.
  - **Kube-linter falla:** continue-on-error true; workflow prosigue.
  - **Security-summary:** siempre se ejecuta; proporciona resumen independientemente de resultados previos.

---

## delete-old-branchs.yml

### Descripción del workflow

Archivo: [.github/workflows/delete-old-branchs.yml](https://github.com/retrogamecloud/kubernetes/blob/main/.github/workflows/delete-old-branchs.yml)

  - **Limpieza automática de ramas:** elimina ramas `auto/*` antiguas que ya no tienen PR asociada abierta.
  - **Gestión de deuda técnica:** reduce clutter en repositorio al limpiar ramas de PRs mergeadas o cerradas hace tiempo.
  - **Operación segura:** verifica estado de PR antes de eliminar; conserva ramas con PR abierta.
  - **Modo dry-run:** ejecución manual con opción de preview sin eliminar realmente.
  - **Ejecución programada:** ejecuta diariamente a las 2:00 AM UTC por defecto.
  - **Configuración flexible:** permite ajustar umbral de días y modo de operación.

### Inputs del workflow (`workflow_dispatch`)

  - **`dry_run` (booleano, opcional):** `true` por defecto. Si `true`, lista ramas a eliminar sin borrar. Si `false`, elimina realmente.
  - **`days_threshold` (número, opcional):** `15` por defecto. Días de inactividad (PR cerrada) antes de marcar rama para eliminación.

### Triggers y condiciones de ejecución

  - **on: schedule** → Cron `0 2 * * *` (2:00 AM UTC cada día). Ejecución automática sin intervención.
  - **on: workflow_dispatch** con inputs opcionales para control manual.
  - **Proceso:** busca todas las ramas `origin/auto/*`, verifica asociación de PR, evalúa antigüedad, decide eliminar o conservar.

### Casos de ejecución y posibilidades

  - **Ejecución automática (schedule):** Corre a 2:00 AM UTC diario en modo `dry_run=false`. Elimina ramas sin PR abierta cerrada hace > 15 días.
  - **Preview manual (workflow_dispatch con dry_run=true):** Invoca manualmente para ver qué se eliminaría sin hacer cambios.
  - **Limpieza agresiva (workflow_dispatch con dry_run=false, days_threshold=5):** Elimina ramas de PRs cerradas hace > 5 días.

### Estructura y flujo paso a paso

#### 1. Clonar repositorio con fetch-depth completo

- Checkout con `fetch-depth: 0` para acceso a todo el historial y ramas remotas.

#### 2. Análisis de ramas automáticas

- Obtiene lista de todas las ramas `origin/auto/*`.
- Para cada rama:
  1. Busca si hay PR asociada con `gh pr list --head <rama> --state all`.
  2. Si NO hay PR → marca para eliminación (sin umbral).
  3. Si hay PR Y está OPEN → conserva rama.
  4. Si hay PR Y está CLOSED → calcula días desde cierre.

#### 3. Decisión de eliminación

- **Si PR cerrada > `days_threshold` días:** elimina (o marca en dry-run).
- **Si PR cerrada < `days_threshold` días:** conserva.
- **Si error parseando fechas:** conserva como fallback seguro.

#### 4. Ejecución y reporte

- **Modo dry-run:** lista acciones sin ejecutar; marca con `[DRY-RUN]`.
- **Modo producción:** ejecuta `git push origin --delete <rama>` para cada rama a eliminar.
- **Resumen en `$GITHUB_STEP_SUMMARY`:** lista por rama (eliminadas, conservadas, errores), cuenta total.

### Variables de ambiente

| Variable | Valor por defecto | Propósito |
|----------|-------------------|----------|
| `DRY_RUN` | `false` (en schedule), `true` (manual) | Modo preview o ejecución real |
| `DAYS_THRESHOLD` | `15` | Umbral de días para eliminar ramas con PR cerrada |
| `CURRENT_DATE` | Timestamp actual | Referencia para calcular antigüedad |

### Ejemplos de ejecución manual (`workflow_dispatch`)

#### Ejemplo 1: Preview de ramas a eliminar

```
dry_run: true
days_threshold: 15
→ Resultado:
  - Analiza todas las ramas auto/*
  - Reporta cuáles se eliminarían (sin eliminar)
  - Muestra resumen: "Total: 5, Se eliminarían: 2, Se conservarían: 3"
  - Maraca con [DRY-RUN] en resumen
→ Acción: Revisar, luego ejecutar con dry_run=false si está conforme
```

#### Ejemplo 2: Limpieza real

```
dry_run: false
days_threshold: 15
→ Resultado:
  - Elimina ramas auto/* cuya PR está cerrada > 15 días
  - Conserva ramas sin PR (seguridad) y con PR abierta
  - Resumen: "Eliminadas: 3, Conservadas: 4"
→ Acción: Verificar en GitHub que ramas se removieron de referencias
```

#### Ejemplo 3: Limpieza más agresiva

```
dry_run: false
days_threshold: 7
→ Resultado:
  - Elimina ramas con PR cerrada > 7 días (más agresivo)
  - Resumen: "Eliminadas: 5, Conservadas: 2"
→ Acción: Limpiar más ramas antiguas rápidamente
```

### Validaciones y seguridad

  - **Verificación de PR antes de eliminar:** nunca borra rama si PR abierta.
  - **Fallback seguro:** si error parseando fecha de PR → conserva rama por defecto.
  - **Modo dry-run:** preview completo antes de modificar.
  - **Resumen detallado:** cada rama reportada con razón (sin PR, PR abierta, antigüedad, etc.).
  - **Manejo de errores:** captura fallos en `git push --delete`, reporta pero continúa.

### Comportamiento ante fallos

  - **Rama no puede eliminarse:** logs indican fallo; resumen marca como "Error al eliminar".
  - **Error parseando fecha de PR:** conserva rama; reporta warning.
  - **PR list falla:** conserva rama como fallback.
  - **Workflow falla:** notificación de error en `$GITHUB_STEP_SUMMARY`; workflow puede intentarse manualmente de nuevo.

---

## dependabot.yml

### Descripción del workflow

Archivo: [.github/dependabot.yml](https://github.com/retrogamecloud/kubernetes/blob/main/.github/dependabot.yml)

  - **Configuración de Dependabot** para automatizar actualizaciones de dependencias.
  - Escanea periódicamente GitHub Actions en `.github/workflows/*.yml` en busca de nuevas versiones.
  - Crea PRs automáticas con actualizaciones, agrupadas por política.
  - **Configuración actual:** solo GitHub Actions (`.github/workflows/*.yml`). Otros ecosistemas deshabilitados.
  - PRs de Dependabot disparan `ci.yml` automáticamente para validar que actualizaciones no rompen manifiestos ni scans de seguridad.
  - Asignación automática a reviewers, agrupación inteligente para reducir ruido de PRs.

### Configuración actual activa

  - **Ecosistema:** `github-actions` (único activo).
  - **Directorio:** `/` (raíz; detecta `.github/workflows/*.yml`).
  - **Schedule:** `interval: "daily"` (se ejecuta diariamente a medianoche UTC).
  - **Límite de PRs:** `open-pull-requests-limit: 5` (máximo 5 PRs abiertas simultáneamente).
  - **Asignados:** `evaristogz`, `naesman1`, `jpalenz77` (asignación automática).
  - **Commit message:**
    - `prefix: "ci"` → commits empiezan con `ci: `.
    - `include: "scope"` → incluye scope automático (ej: `ci(actions): ...`).
  - **Agrupación:** `groups.actions-all` con patrón `*` agrupa todas las actualizaciones de actions en una sola PR.

### Triggers y condiciones de ejecución

  - **Trigger:** Dependabot se ejecuta según `schedule`, NO como webhook.
  - **Horario:** Diariamente a medianoche UTC. GitHub ejecuta cuando lo considera oportuno (dentro de ventana horaria).
  - **Detección de cambios:** escanea archivos `.github/workflows/*.yml` buscando acciones (ej: `actions/checkout@v6`).
  - **Creación de PR:**
    - Si Dependabot detecta nuevas versiones → abre PR.
    - Si PR ya existe para ese paquete/versión → actualiza descripción en lugar de duplicar.
    - Si hay cambios nuevos posteriores al scan anterior → crea PR adicional (respetando límite).
  - **Validación automática:**
    - PR dispara `ci.yml` en evento `pull_request`.
    - `ci.yml` ejecuta kubectl validate, Trivy, Kubesec, Checkov, kube-linter con nuevas versiones.
    - Si escaneos generan alertas → PR marca como falla; requiere revisión.
    - Si escaneos pasan → PR lista para merge.

### Estructura y flujo paso a paso

#### 1. Detección de actualizaciones

- Dependabot escanea `.github/workflows/*.yml` cada día.
- Detecta acciones desactualizadas (ej: `actions/checkout@v5` vs `v6` disponible).
- Compara contra versiones en registros públicos de GitHub Actions.

#### 2. Creación de rama y PR

- Crea rama `dependabot/github-actions/<action-name>-<version>`.
- Commit automático con mensaje `ci(actions): update <action> requirement from v5 to v6`.
- Abre PR con:
  - Título: `ci(actions): update <action> requirement from v5 to v6`.
  - Body: changelog de acción, links a releases, notas de compatibilidad.
  - Asignados: `evaristogz`, `naesman1`, `jpalenz77`.
  - Labels: opcionalmente `dependencies` (si está configurado en repo).

#### 3. Agrupación en una PR

- Gracias a `groups.actions-all` con patrón `*`:
  - Si se detectan 3 actualizaciones (ej: `checkout@v5→v6`, `setup-kubectl@v3→v4`, `azure/setup-kubectl@v4→v5`).
  - Dependabot crea **una sola PR** que actualiza las 3.
  - Título: `ci(actions): update actions...` (genérico para grupo).

#### 4. CI/CD validation

- PR automáticamente dispara `ci.yml` (evento `pull_request`).
- Kubectl validate, Trivy, Kubesec, Checkov, kube-linter ejecutan con nuevas versiones de actions.
- Resultados se muestran como checks en PR.

#### 5. Merge

- Sin `auto-merge` configurado: requiere merge manual.
- Si checks pasan y revisión OK → merge.
- Si checks generan alertas → requiere revisión (pero non-blocking; puede mergearse si se decide).

### Límites y políticas

  - **Máximo de PRs abiertas:** 5 simultáneamente.
  - **Estrategia:** Si alcanza límite, Dependabot espera hasta que se mergeen/cierren antes de crear nuevas.
  - **Agrupación:** `actions-all` reduce PRs a máximo 1 por scan (agrupa todas las acciones).
  - **Ramas:** Dependabot usa ramas dedicadas; no interfiere con workflow manual.

### Ejemplos de ejecución automática

#### Ejemplo 1: Nueva versión de action

```
Scan Dependabot (diario):
  - Detecta: actions/checkout@v6 disponible (actual: v5)
  - Detecta: azure/setup-kubectl@v5 disponible (actual: v4)
→ Resultado:
  - Crea 1 PR con título: "ci(actions): update actions..."
  - PR actualiza ambas acciones en workflows
  - ci.yml se dispara, valida manifiestos, scans OK
  - Asignado a: evaristogz, naesman1, jpalenz77
→ Acción: Revisar PR, mergear si conforme
```

#### Ejemplo 2: Límite de 5 PRs alcanzado

```
Scan Dependabot (diario):
  - Hay 5 PRs abiertas ya
  - Detecta 3 nuevas actualizaciones disponibles
→ Resultado:
  - Dependabot NO crea nuevas PRs
  - Espera hasta que alguna existente se mergee/cierre
  - Próximo scan (mañana) creará PR si hay espacio
→ Acción: Mergear o cerrar PRs existentes para liberar cuota
```

### Validaciones y seguridad

  - **Validación de acciones:** solo actualiza actions públicas conocidas en registros GitHub.
  - **CI/CD gate:** PR requiere que `ci.yml` pase; bloquea merge si hay fallos.
  - **Scans de seguridad:** Trivy, Kubesec, Checkov, kube-linter ejecutan en nuevas versiones.
  - **Asignación automática:** equipo notificado para revisión.
  - **Commits firmados:** Dependabot firma commits con token especial GitHub.

### Recomendaciones operativas

  - **Revisión regular:** mergea PRs de Dependabot que pasan `ci.yml` dentro de 1-2 días de creación.
  - **Atención a fallos:** si PR falla escaneos, revisa si es incompatibilidad de action o configuración.
  - **Limpieza:** cierra PRs desactualizadas o duplicadas si las hay.
  - **Agrupación:** aprecia que todas las acciones se agrupan en 1 PR; acelera proceso de merge.

---

## Notas operativas

- Los workflows de seguridad (`ci.yml`) están diseñados para ser **non-blocking**: reportan hallazgos pero permiten continuación.
- Las ramas `auto/*` generadas por cicd.yml del backend se limpian automáticamente con `delete-old-branchs.yml` después de 15 días (configurable).
- Dependabot mantiene acciones actualizadas automáticamente; revisar PRs regularmente para aplicar cambios.
- GitHub Security tab consolida resultados SARIF de Trivy, Kubesec, Checkov, kube-linter para análisis centralizado.
- Para limpieza agresiva de ramas, invoca `delete-old-branchs.yml` manualmente con `days_threshold` bajo (ej: 5 días).
- Asegúrate de tener `GH_TOKEN` disponible en el ambiente para operaciones de `gh` CLI (ya incluido automáticamente en GitHub Actions).

---

## Guía de troubleshooting

### `ci.yml` - Problemas más comunes

| Problema | Causa Probable | Solución |
|----------|----------------|----------|
| Kubectl validate falla en archivos YAML | Sintaxis YAML inválida o campo erróneo en manifiesto | Valida manualmente con `kubectl apply --dry-run=client -f file.yaml`; corrige sintaxis |
| Trivy detecta vulnerabilidades HIGH/CRITICAL | Imagen o configuración contiene vulnerabilidades conocidas | Actualiza componentes vulnerables en manifiestos; revisa CVE específico |
| Kubesec falla o no escanea | Directorio `kubernetes/` no existe o archivos no son válidos | Verifica estructura; Kubesec espera `kubernetes/` con YAMLs válidos |
| Checkov no genera SARIF | Configuración incompleta o salida no soportada | Verifica sintaxis en workflow; asegura que `output_format: sarif` está presente |
| Kube-linter falla en ramas `auto/*` | Job está configurado para omitir estas ramas | Normal; ramas auto/* no ejecutan todos los escaneos para reducir ruido |
| Resultados SARIF no aparecen en Security tab | Upload fallido o permisos insuficientes | Verifica permisos: `security-events: write` debe estar en workflow |

### `delete-old-branchs.yml` - Problemas más comunes

| Problema | Causa Probable | Solución |
|----------|----------------|----------|
| Rama eliminada accidentalmente | Ejecución en modo producción sin verificación | Usa dry-run=true para preview; si fue accidental, restaura desde reflog |
| Ramas no se eliminan a pesar del umbral | Rama tiene PR abierta asociada | Workflow conserva ramas con PR abierta como medida de seguridad |
| Error "PR list failed" | GitHub CLI (`gh`) no disponible o sin permisos | Verifica `GH_TOKEN` (debe estar disponible automáticamente en Actions) |
| Resumen vacío de ramas | No hay ramas `auto/*` en el repositorio | Normal; repositorio no tiene ramas automáticas de ese patrón |
| Errores parseando fechas | Timezone o formato de fecha incorrecto | Workflow usa `date` UNIX; si error persiste, revisa logs de PR fetch |

### `dependabot.yml` - Problemas más comunes

| Problema | Causa Probable | Solución |
|----------|----------------|----------|
| Dependabot no crea PRs | Schedule no se ha ejecutado o no hay cambios detectados | Espera hasta próxima ejecución (diaria); verifica que hay nuevas versiones de actions |
| PR de Dependabot falla `ci.yml` | Nueva versión de action incompatible con workflow actual | Actualiza workflow en rama de Dependabot; commit fix; ci.yml re-ejecutará |
| 5 PRs abiertas, Dependabot no crea más | Límite alcanzado intencional | Mergea o cierra PRs existentes; Dependabot reanuda cuando hay cuota |
| Agrupación no funciona (múltiples PRs en lugar de 1) | `groups.actions-all` con patrón `*` tiene typo | Verifica sintaxis en dependabot.yml; patrón debe ser exactamente `*` |
| Asignados no reciben notificación | Usuarios no existen o permisos insuficientes | Verifica que usuarios existen en repo; revisa permisos de notificación |

---

## Referencia

### Tabla de referencia: Workflows y triggers

| Workflow | Triggers | Condiciones | Propósito |
|----------|----------|-----------|----------|
| `ci.yml` | push, PR, dispatch | Omite algunos jobs en ramas `auto/*` | Validación y seguridad de manifiestos |
| `delete-old-branchs.yml` | schedule (2 AM UTC), dispatch | Flexible con inputs manuales | Limpieza de ramas automáticas antiguas |
| `dependabot.yml` | schedule (daily), N/A | Auto-update de actions | Mantener acciones de GitHub actualizadas |

### Tabla de secrets requeridos

| Secret | Requerido | Propósito | Scope |
|--------|-----------|----------|-------|
| `GITHUB_TOKEN` | Sí (automático) | Acceso GitHub, PRs, operaciones de `gh` CLI | Todos los workflows |

**Nota:** `dependabot.yml` no es un workflow en sí, sino configuración de Dependabot. Los workflows (`ci.yml`, `delete-old-branchs.yml`) utilizan automáticamente `GITHUB_TOKEN` que GitHub Actions proporciona de forma nativa.
