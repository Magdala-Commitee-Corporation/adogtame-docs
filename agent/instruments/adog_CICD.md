# ADOGTAME — Estrategia de CI/CD

> Estado al 16/12/2026. **Implementado** en el piloto `adogtame-recommendation-ms`: pipeline en `dev`, `testing` y `main`, etiqueta `v0.1.0` y rulesets configurados. Después lo adoptan los demás microservicios.
> Alcance: no se agregan ni modifican funcionalidades (`src/` no cambia). Las pruebas son aisladas: no usan servicios ni bases de `dev` o producción.

## 1. Ramas

`feature/*` → `dev` → `testing` → `main`. Excepción: `hotfix/*` → `main`, y luego se lleva a `dev`.

| Paso | Validaciones | Al unir |
|---|---|---|
| `feature/*` → `dev` | Lint, tipos, unitarias, integración | Despliega a `dev` |
| `dev` → `testing` | Lo mismo, más cobertura mínima y auditoría de dependencias | Nada |
| `testing` → `main` | Lo mismo, más una aprobación | Etiqueta de versión; producción sigue apagada |

**Decisión:** `testing` es solo un filtro de calidad, no despliega.

**Decisión:** la etiqueta de versión se crea a mano sobre `main` después de cada unión correcta, empezando por `v0.1.0`. No hay un trabajo que la cree.

## 2. Dos workflows

| Archivo | Qué hace | Cuándo corre | Acceso a AWS |
|---|---|---|---|
| `ci.yml` | Valida | PR a `dev`, `testing` o `main`; push a `testing`; cuando lo llama `cd.yml` | Ninguno |
| `cd.yml` | Llama a `ci.yml` y, si pasa, despliega | Push a `dev` o `main` | OIDC, solo en los trabajos de despliegue |

`cd.yml` llama a `ci.yml` con `workflow_call`. No usar `workflow_run`: exige que el archivo exista en la rama por defecto (`main`) y se ejecuta con el último commit de esa rama.

```yaml
# ci.yml
on:
  pull_request: { branches: [dev, testing, main] }
  push: { branches: [testing] }
  workflow_call:
```

```yaml
# cd.yml
on:
  push: { branches: [dev, main] }
permissions: { contents: read }
jobs:
  validar:
    uses: ./.github/workflows/ci.yml
  deploy-dev:
    needs: validar
    if: github.ref == 'refs/heads/dev'
    # resto igual al trabajo deploy-dev actual
  deploy-prod:
    needs: validar
    if: github.ref == 'refs/heads/main' && vars.DEPLOY_PROD == 'true'
    # resto igual al trabajo deploy-prod actual
```

Trabajos de `ci.yml`, todos con Node 24:

- `estatico`: lint y tipos; en una promoción, además auditoría.
- `unitarias`: pruebas; en una promoción, con cobertura mínima.
- `integracion`: pruebas contra DynamoDB Local.
- `CI`: resume el resultado y es el único check obligatorio. Corre con `if: always()` y falla si otro trabajo falla, se cancela o se omite.

Una promoción es un PR a `testing` o `main`, o un push a `testing`. `ci.yml` solo cancela ejecuciones anteriores en PR.

Orígenes esperados: cualquiera → `dev`; `dev` → `testing`; `testing` o `hotfix/*` → `main`. **Decisión:** es una convención del equipo; no hay un trabajo que lo compruebe, para no complicar actions ni rulesets.

## 3. Secretos y variables

El CI no necesita secretos.

| Dato | Dónde |
|---|---|
| Credenciales de DynamoDB Local | `.env.integration.testing`, valores falsos |
| Clave de Gemini | SST (`sst secret set`), nunca en GitHub; las pruebas usan una IA falsa |
| `AWS_DEPLOY_ROLE_ARN` | Variable del repositorio (ya la usa el workflow) |
| `DEPLOY_PROD`, `AWS_DEPLOY_ROLE_ARN_PROD` | Variables, solo cuando haya producción |

No usar *environments* de GitHub en el despliegue mientras el rol de `adogtame-infra` confíe por rama: cambian la identidad OIDC y AWS la rechazaría.

## 4. Rulesets (uno por rama)

**Decisión:** las tres ramas usan la misma configuración, para simplificar.

| Regla | `dev`, `testing` y `main` |
|---|---|
| Solo por PR, sin *force push* ni borrado | Sí |
| Check obligatorio `CI` | Sí |
| Aprobaciones | 1 |
| Conversaciones resueltas | Opcional |
| Forma de unir permitida | Squash o merge commit |
| Exigir rama actualizada | Opcional |
| Saltarse las reglas | Nadie |

Convención al elegir la forma de unir: squash para `feature/*` → `dev`; merge commit para promover (`dev` → `testing` → `main`). Una promoción con squash deja las ramas con historiales distintos y puede causar conflictos en las siguientes.

## 5. Contrato de cada microservicio

- Comandos: `lint`, `typecheck`, `test`, `test:coverage`, `test:integration`.
- `compose.yaml` solo con sus dependencias, sin imagen del servicio. Lo usan igual el CI y el desarrollo local.
- `.env.integration.testing`, con su excepción en `.gitignore` (que excluye `.env*`). Solo lo lee `test:integration`; no copiarlo a `.env`, porque SST lo cargaría.
- Lint con Biome, sin formateo (`typescript-eslint` no admite TypeScript 7.0).
- Cobertura mínima del piloto: 90 % de líneas, 90 % de ramas y 85 % de funciones. Cada servicio mide la suya antes de fijarla.
- Auditoría: `npm audit --omit=dev --audit-level=high`.
- Las pruebas de integración se detienen si la base no es local.
- Auth y Dogs: las migraciones siguen después de `sst deploy`, dentro de `cd.yml`.
- `adogtame-shared` no se despliega: solo lleva `ci.yml`.

## 6. Orden de activación

1. PR a `dev` con `ci.yml` reducido y `cd.yml` nuevo juntos, para no quedar sin despliegue ni duplicarlo. **Hecho.**
2. Comprobar que `CI` pasa en el PR y que `cd.yml` despliega al unir. **Hecho.** Después, en PR aparte: lint, cobertura, auditoría e integración (**hecho**).
3. Promover `dev` → `testing` → `main`. **Hecho.**
4. Activar los rulesets. **Hecho.**
5. Adoptarlo en otro servicio y extraer un workflow reutilizable.

`adogtame-web` y `adogtame-shared` no tienen rama `testing`.