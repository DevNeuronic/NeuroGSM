# Documentación — Puma POS

Índice de la documentación del proyecto, organizada por dominio.

## Estructura

```
docs/
├── e2e/         Tests end-to-end (Playwright)
├── ci/          Pipeline de CI/CD y workflow de dev
├── deploy/      Deploy on-prem (Docker, Postgres, backups)
├── api/         Contratos del backend .NET
├── modules/     Specs y planes por feature de la app
├── qa/          Auditorías y fixes de QA
├── audits/      Reportes históricos y auditorías técnicas
                  (TECH_DEBT vive en qa/)
```

## Por dónde empezar

| Si querés... | Mirá |
|---|---|
| Entender el deploy on-prem | [`deploy/PLAN.md`](deploy/PLAN.md) |
| Ver cómo funciona CI | [`ci/SETUP.md`](ci/SETUP.md) |
| Conocer el plan de tests E2E | [`e2e/TEST_PLAN.md`](e2e/TEST_PLAN.md) |
| Ver qué tests faltan y por qué | [`e2e/COVERAGE_AUDIT.md`](e2e/COVERAGE_AUDIT.md) |
| Saber qué endpoints expone el backend | [`api/swagger.json`](api/swagger.json) + docs en [`api/`](api/) |
| Entender el módulo de stock | [`modules/stock-specs.md`](modules/stock-specs.md) |
| Entender el módulo de ventas POS | [`modules/venta-specs.md`](modules/venta-specs.md) |
| Ver bugs/limitaciones conocidas | [`qa/TECH_DEBT.md`](qa/TECH_DEBT.md) |

## Carpetas en detalle

### [`e2e/`](e2e/)
- [`TEST_PLAN.md`](e2e/TEST_PLAN.md) — 13 tests E2E planificados, prioridad y esfuerzo
- [`COVERAGE_AUDIT.md`](e2e/COVERAGE_AUDIT.md) — gaps actuales por flujo de negocio

### [`ci/`](ci/)
- [`SETUP.md`](ci/SETUP.md) — husky pre-commit + GitHub Actions, secrets, branch protection

### [`deploy/`](deploy/)
- [`PLAN.md`](deploy/PLAN.md) — fases del deploy on-prem, infra, backups, DR

### [`api/`](api/)
Contratos y notas del backend .NET:
- [`swagger.json`](api/swagger.json) — spec OpenAPI
- [`clientes-facturas.md`](api/clientes-facturas.md), [`rubros-productos.md`](api/rubros-productos.md) — referencias de endpoints
- [`factura-flujo-crear.md`](api/factura-flujo-crear.md), [`confirmar-con-pagos.md`](api/confirmar-con-pagos.md) — flujos críticos
- [`stock-descuento-ventas-depositos-dto.md`](api/stock-descuento-ventas-depositos-dto.md) — DTOs de stock
- [`breaking-changes-backend.md`](api/breaking-changes-backend.md) — historial de cambios incompatibles
- [`respuestas-3-preguntas-api.md`](api/respuestas-3-preguntas-api.md) — preguntas pendientes con backend

### [`modules/`](modules/)
Specs y planes técnicos por feature:
- **Stock:** [`stock-specs.md`](modules/stock-specs.md), [`stock-plan.md`](modules/stock-plan.md), [`stock-v1.md`](modules/stock-v1.md)
- **Ventas POS:** [`venta-specs.md`](modules/venta-specs.md), [`venta-pos-plan.md`](modules/venta-pos-plan.md), [`venta-implementation-changes.md`](modules/venta-implementation-changes.md)
- **Backoffice:** [`backoffice-plan.md`](modules/backoffice-plan.md)
- **Importación de precios:** [`importar-precios.md`](modules/importar-precios.md), [`importar-precios-plan.md`](modules/importar-precios-plan.md)
- **Usuarios y sucursales:** [`usuarios-sucursales.md`](modules/usuarios-sucursales.md)
- **Subida de imágenes:** [`subida-imagenes-producto.md`](modules/subida-imagenes-producto.md)

### [`qa/`](qa/)
Planes y resoluciones de QA + deuda técnica viva:
- [`TECH_DEBT.md`](qa/TECH_DEBT.md) — **deuda viva**, mantener actualizado
- [`tests-jest-playwright-plan.md`](qa/tests-jest-playwright-plan.md) — plan original de tests
- [`tests-previos-fallidos.md`](qa/tests-previos-fallidos.md) — resolución de tests rotos
- [`inventario-stock-categorias-plan.md`](qa/inventario-stock-categorias-plan.md), [`inventario-stock-categorias-fixes.md`](qa/inventario-stock-categorias-fixes.md)

### [`audits/`](audits/)
Documentos históricos / informes:
- [`proyecto-plan-original.md`](audits/proyecto-plan-original.md) — planificación inicial del proyecto
- [`auditoria-tecnica.md`](audits/auditoria-tecnica.md) — auditoría técnica completa
- [`informe-final.md`](audits/informe-final.md) — informe final de migración mock → backend real
- [`bug-s3-content-encoding.md`](audits/bug-s3-content-encoding.md) — bug crítico documentado

## Convenciones

- **Nombres:** kebab-case en archivos (`my-doc.md`), no snake_case ni camelCase.
- **Idioma:** español, salvo nombres técnicos (DTO, endpoint, etc.).
- **Documentos vivos:** se actualizan; tienen "Última revisión: YYYY-MM-DD" arriba.
- **Documentos históricos:** quedan en `audits/`, no se modifican.

## Para agregar un doc nuevo

1. Decidí la carpeta según el dominio.
2. Si es un dominio nuevo, agregá la carpeta y actualizá este README.
3. Usa nombre kebab-case descriptivo (`pagos-conciliacion.md`, no `doc1.md`).
4. Si el doc reemplaza/extiende a uno existente, dejá una nota al inicio
   apuntando al anterior.
