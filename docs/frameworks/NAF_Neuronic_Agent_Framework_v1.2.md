**NEURONIC**

Agent Framework

*NAF v1.2 — Metodología para equipos de desarrollo + Agentes IA*

Versión 1.2 | Mayo 2026

*Confidencial — Uso interno Neuronic*

# **Tabla de Contenidos**

**1. Introducción**  3
1.1 Problema que resuelve  3
1.2 NAF como herramienta de crecimiento  3
1.3 Prioridades de adopción  3
1.4 Cuándo NAF no aplica  3

**2. Roles en NAF**  4
2.1 El rol de Business Lead  4
2.2 El rol de Agent Lead (Humano)  4
2.3 Principio central  4

**3. El Flujo de Trabajo Estándar**  5
3.1 Integración con UrdLog  5
3.2 Loops de retorno  5
3.3 Checklist técnico del Agent Lead (paso 7)  5

**4. Template Mínimo de Requerimiento**  6

**5. Pilares Técnicos del Framework**  7
5.1 El Contrato de Contexto  7
5.2 Niveles de Autonomía  7
5.3 Estrategia de Testing  7
5.4 Política de datos sensibles  7

**6. Escalabilidad a Múltiples Equipos**  8
6.1 Separación universal vs. específico  8
6.2 Roadmap de adopción  8
6.3 Versionado del framework  8

**7. Impacto Esperado y Métricas**  9

**8. Glosario**  10

# **1. Introducción**

El Neuronic Agent Framework (NAF) define la metodología estándar para que los equipos de Neuronic operen con un modelo de trabajo colaborativo entre desarrolladores humanos y agentes de inteligencia artificial semi-autónomos.

Este documento establece roles, flujos de trabajo, niveles de autonomía y estructura de contexto que aplican a todos los proyectos de la empresa, independientemente del stack tecnológico o la experiencia de cada integrante del equipo.

## **1.1 Problema que resuelve**

Los equipos de desarrollo invierten una parte significativa de su tiempo en tareas repetitivas: generar componentes, escribir tests, documentar código, revisar PRs rutinarios. NAF propone asignar esas tareas a agentes IA, liberando a cada desarrollador para enfocarse en trabajo de mayor valor: diseño de soluciones, decisiones técnicas y crecimiento profesional.

## **1.2 NAF como herramienta de crecimiento**

| NAF no reemplaza desarrolladores — los hace crecer |
| :---- |
| Con NAF, un desarrollador Jr opera con la velocidad y el foco de un Ssr. Un Ssr opera con la autonomía y el impacto de un Senior. El agente se encarga del trabajo repetitivo; el desarrollador se enfoca en lo que importa. El resultado: más entrega, menos fricción, y una curva de aprendizaje más rápida para todos. |

## **1.3 Prioridades de adopción**

| # | Objetivo | Descripción |
| :---- | :---- | :---- |
| 1 | Eficiencia del equipo | Cada dev se enfoca en trabajo de alto valor, sin perder capacidad de entrega |
| 2 | Velocidad de entrega | El Agent Lead (Humano) deja tareas repetitivas y se enfoca en lo estratégico |
| 3 | Calidad y seguridad | Capa adicional de revisión automática antes del merge |
| 4 | Escalabilidad | Framework replicable en 5 a 15 equipos con stacks distintos |

## **1.4 Cuándo NAF no aplica**

NAF está diseñado para el ciclo estándar de desarrollo de features. Hay contextos donde aplicar el flujo completo agrega fricción sin beneficio:

| Contexto | Por qué NAF no aplica |
| :---- | :---- |
| Hotfix urgente en producción | Tiempo de respuesta crítico; el ciclo de 9 pasos introduce demora. Documentar a posteriori. |
| Spike de investigación / prototipo throwaway | El código se va a tirar; el overhead del Contrato de Contexto no se amortiza. |
| Debugging exploratorio | El agente puede asistir, pero no necesita el flujo formal. |
| Configuración inicial de infraestructura | Decisiones de nivel 🔴 que son responsabilidad humana directa. |

En estos casos, el Agent Lead documenta brevemente la excepción en UrdLog y aplica las reglas de seguridad mínimas (no commits a main sin review, no exposición de secrets).

# **2. Roles en NAF**

NAF define roles funcionales, no jerárquicos. Cada rol describe responsabilidades dentro del ciclo de desarrollo. Una misma persona puede ocupar distintos roles según el proyecto.

| Rol | Quién lo ocupa | Responsabilidad principal |
| :---- | :---- | :---- |
| Business Lead | PM, Analista Funcional, o referente de negocio (según el proyecto) | Documenta el requerimiento, define criterios de aceptación y valida el resultado funcional |
| Agent Lead (Humano) | Dev responsable del ciclo (cualquier nivel) | Define el spec técnico, guía al agente, revisa y aprueba el output |
| Claude (modo Code) | Claude Code corriendo en el repo | Implementa features, genera tests, refactoriza código, revisa PRs |
| Claude (modo Chat) | Claude.ai en navegador | Transforma requerimientos en specs técnicos; redacta ADRs y documentación |

> **Nota:** "Spec Agent", "Code Agent" y "Review Agent" son **modos de uso de Claude**, no productos distintos. Cuando el doc menciona estos términos, se refiere a la herramienta operando en ese modo.

## **2.1 El rol de Business Lead**

El Business Lead es la persona que representa la voz del negocio dentro del ciclo NAF. Su trabajo empieza antes que el del agente y termina después: define qué construir y confirma que lo construido es correcto.

| Quién ocupa el rol de Business Lead según el proyecto |
| :---- |
| Proyecto con PM + Analista Funcional → El Analista Funcional es el Business Lead. Proyecto solo con PM → El PM es el Business Lead. Proyecto interno sin PM formal → El referente de negocio es el Business Lead. El rol es siempre el mismo. Cambia quién lo ocupa. |

| Momento | Responsabilidad del Business Lead |
| :---- | :---- |
| Inicio del ciclo | Documentar el requerimiento en UrdLog con el template mínimo NAF |
| Inicio del ciclo | Estar disponible para responder preguntas del Spec Agent o del Agent Lead |
| Cierre del ciclo | Validar que el output cumple el requerimiento de negocio (paso 8 del flujo) |
| Cierre del ciclo | Aprobar o solicitar ajustes antes del merge final |

## **2.2 El rol de Agent Lead**

El Agent Lead es el desarrollador responsable del ciclo técnico. No es un título jerárquico: cualquier dev puede ser Agent Lead en el proyecto o módulo que le corresponda.

| El Agent Lead no es un título jerárquico |
| :---- |
| Un Jr puede ser Agent Lead en un módulo de baja complejidad. Un Ssr puede serlo en un proyecto completo. El objetivo es que cada desarrollador opere con mayor autonomía y foco estratégico, independientemente de su nivel en el organigrama. |

## **2.3 Principio central**

| Principio NAF |
| :---- |
| "El Business Lead define QUÉ construir y confirma que está bien. El Agent Lead define CÓMO construirlo y garantiza la calidad técnica. Los agentes ejecutan. Los humanos deciden." |

# **3. El Flujo de Trabajo Estándar**

El flujo NAF tiene 9 pasos. Los pasos 1 y 8 son responsabilidad del Business Lead. Los pasos 2-7 y 9 son responsabilidad del Agent Lead, con asistencia de los agentes.

| Paso | Nombre | Actor | Descripción |
| :---- | :---- | :---- | :---- |
| 1 | REQUIREMENT | Business Lead | Documenta el requerimiento en UrdLog usando el template mínimo NAF |
| 2 | SPEC | Spec Agent + Agent Lead | Spec Agent transforma el requerimiento en spec técnico; Agent Lead lo valida y ajusta |
| 3 | CONTEXT | Code Agent | El agente lee el Contrato de Contexto del proyecto |
| 4 | IMPLEMENT | Code Agent | Implementa en branch aislado, nunca en main. Incluye tests del nivel correspondiente (ver §5.3) |
| 5 | VALIDATE | Code Agent + CI | Corre tests, linting y type-check local Y en CI. El paso queda OK sólo con CI verde |
| 6 | REVIEW | Review Agent | Genera resumen del diff con puntos clave, cambios de cobertura y riesgos para el Agent Lead |
| 7 | APPROVE | Agent Lead | Aplica el checklist técnico (§3.3) y aprueba — o pide ajustes |
| 8 | FUNCTIONAL | Business Lead | Valida que el output cumple el requerimiento de negocio — o pide ajustes |
| 9 | MERGE | Agent Lead | Solo el Agent Lead puede mergear a main, con aprobación previa de Business Lead y CI verde |

*Referencia de colores: morado = Business Lead | azul = Agent Lead | gris = agente autónomo*

| Regla de oro del flujo |
| :---- |
| El agente NUNCA:<br>• Mergea a main o ramas de producción<br>• Ejecuta deployments<br>• Accede o modifica secrets, variables de entorno o credenciales<br>• Toma decisiones de arquitectura sin aprobación del Agent Lead<br>• Interpreta requerimientos ambiguos — debe pedir aclaración al Agent Lead<br>• "Arregla" un test fallido modificando el test para que pase (ver §5.3.1) |

## **3.1 Integración con UrdLog**

UrdLog sigue siendo la fuente de verdad de los requerimientos. NAF no reemplaza UrdLog — lo complementa. El Business Lead trabaja en UrdLog como siempre; el Spec Agent usa ese contenido como input para generar el spec técnico.

| Herramienta | Uso en NAF | Quién la usa |
| :---- | :---- | :---- |
| UrdLog | Documentación de requerimientos, seguimiento de tickets, historial del proyecto | Business Lead (principalmente) |
| Claude.ai (Spec Agent) | Transformación de requerimientos en specs técnicos, redacción de ADRs | Agent Lead + Business Lead |
| Claude Code (Code Agent) | Implementación, testing, refactoring, documentación técnica | Agent Lead |
| Claude Code (Review Agent) | Revisión de PRs y código existente | Agent Lead |
| CI (GitHub Actions / similar) | Ejecución de tests y validaciones automáticas en cada push | Sistema (gatillado por Agent Lead) |

## **3.2 Loops de retorno**

El flujo no siempre avanza linealmente. Cuando hay rechazo, el destino del retorno depende de la causa:

| Rechazo en | Causa | Vuelve a |
| :---- | :---- | :---- |
| Paso 5 (VALIDATE) | Tests rojos, lint o type-check fallan | Paso 4 |
| Paso 7 (APPROVE) | Bug técnico, código sub-óptimo, falta cobertura | Paso 4 |
| Paso 7 (APPROVE) | Spec mal interpretado por el agente | Paso 2 |
| Paso 8 (FUNCTIONAL) | Bug funcional detectado por el Business Lead | Paso 4 |
| Paso 8 (FUNCTIONAL) | Requerimiento mal entendido o cambió | Paso 1 |

## **3.3 Checklist técnico del Agent Lead (paso 7)**

Antes de aprobar, el Agent Lead debe poder responder **sí** a todos estos puntos. Si alguno falla, el PR vuelve al paso 4:

| Ítem | Criterio |
| :---- | :---- |
| ✅ CI verde | Última corrida en la branch del PR debe estar exitosa |
| ✅ Tests del nivel correspondiente | Unit / Integration / E2E según corresponda (§5.3) |
| ✅ Cobertura | Igual o mayor que la rama base. Bajas justificadas en el PR |
| ✅ Sin TODOs nuevos | A menos que estén linkeados a un ticket |
| ✅ Sin `console.log` / `print` debug | Logs deben ir por el logger del proyecto |
| ✅ Tipos sin `any` injustificado | TypeScript strict, mypy strict según stack |
| ✅ Sin secrets en el diff | Variables de entorno usan `.env.example` para documentar |
| ✅ Documentación actualizada | Si cambia API pública, README o `api-contracts.md` se actualiza |

# **4. Template Mínimo de Requerimiento**

La calidad del requerimiento en el paso 1 determina la calidad de todo el ciclo. Un requerimiento ambiguo produce un spec ambiguo, y un spec ambiguo produce código que no resuelve el problema real.

El Business Lead debe completar este template en UrdLog antes de que arranque el ciclo técnico:

| Template mínimo NAF — Requerimiento en UrdLog |
| :---- |
| TITULO: [Nombre corto y descriptivo de la funcionalidad]<br>1. QUE DEBE HACER<br>   Descripción del comportamiento esperado desde la perspectiva del usuario.<br>   Ejemplo: "El usuario puede filtrar la lista de productos por categoría y precio."<br>2. QUE NO DEBE HACER (límites y exclusiones)<br>   Qué queda fuera del alcance de este ticket.<br>   Ejemplo: "No incluye ordenamiento. No afecta la página de detalle de producto."<br>3. CRITERIOS DE ACEPTACION<br>   Lista de condiciones verificables que indican que la funcionalidad está completa.<br>   Ejemplo: "- El filtro persiste al navegar entre páginas."<br>            "- Si no hay resultados, muestra mensaje 'Sin resultados'."<br>4. CASOS BORDE CONOCIDOS<br>   Situaciones atípicas o excepciones que el equipo debe contemplar.<br>   Ejemplo: "- Qué pasa si el usuario borra el filtro a mitad de búsqueda."<br>5. REFERENCIAS (opcional)<br>   Links a diseños en Figma, documentos relacionados, tickets anteriores. |

| Si el requerimiento llega sin este template |
| :---- |
| El Agent Lead puede hacer preguntas al Business Lead antes de generar el spec. El Agent Lead NO debe asumir ni completar información de negocio por su cuenta. Un requerimiento incompleto debe volver al Business Lead, no avanzar al código. |

# **5. Pilares Técnicos del Framework**

## **5.1 El Contrato de Contexto**

El Contrato de Contexto es el conjunto de archivos que le indica al agente cómo debe comportarse en cada proyecto. Es el equivalente al manual de onboarding de un nuevo integrante, pero estructurado para ser leído por IA.

| Estructura de directorios — Contrato de Contexto |
| :---- |
| /<br>├── CLAUDE.md                  ← Obligatorio. Entry point del agente<br>├── .neuronic/<br>│   ├── standards.md           ← Estándares globales Neuronic (heredados)<br>│   ├── stack.md               ← Stack específico del proyecto<br>│   ├── workflows.md           ← Flujos de trabajo del equipo<br>│   └── boundaries.md          ← Qué puede y NO puede hacer el agente<br>└── docs/<br>    ├── architecture.md        ← Decisiones de arquitectura (ADRs)<br>    ├── api-contracts.md       ← Contratos de APIs<br>    ├── testing-strategy.md    ← Estrategia de testing (§5.3)<br>    └── deployment.md          ← Proceso de deploy y environments |

| Regla de mantenimiento |
| :---- |
| Cada vez que el Agent Lead tenga que corregirle al agente la misma cosa dos veces, eso debe documentarse:<br>• Si es específico del proyecto → en `.neuronic/stack.md`<br>• Si aplica a Neuronic en general → PR al repo `neuronic-agent-standards`<br>Con el tiempo, estos archivos se convierten en el conocimiento institucional del proyecto. Revisión obligatoria del Contrato de Contexto al cierre de cada sprint. |

### **Ejemplo mínimo de CLAUDE.md**

Todo proyecto NAF arranca con un `CLAUDE.md` derivado de este esqueleto. El Agent Lead lo personaliza al iniciar el ciclo.

```markdown
# [Nombre del proyecto] — Contrato de Contexto

## Stack
- Lenguaje / Framework principal: [ej: TypeScript 5.x + Next.js 16]
- Gestor de dependencias: [pnpm / npm / yarn]
- Testing: [Jest / Vitest / Playwright]

## Convenciones del proyecto
- Estructura de carpetas: ver `.neuronic/stack.md`
- Naming: kebab-case para archivos, PascalCase para componentes, camelCase para funciones
- Imports: alias `@/` apunta a `src/`

## Reglas estrictas
- NUNCA mergear a `main`. PRs siempre vía branch.
- NUNCA tocar archivos en `/secrets`, `/.env*` (excepto `.env.example`).
- NUNCA modificar tests para que pasen. Si fallan, reportar.
- Cobertura mínima de tests en módulos de negocio: 70% lines.

## Antes de cada cambio
- Leer `.neuronic/standards.md` y `.neuronic/stack.md`.
- Si la tarea es nivel 🟡 o 🔴, esperar plan aprobado del Agent Lead.

## Comandos útiles
- Tests: `pnpm test`
- Type-check: `pnpm typecheck`
- Lint: `pnpm lint`
- Dev: `pnpm dev`

## Stack del proyecto — particularidades
- [Notas específicas que el agente debería saber. Ej: "el endpoint X devuelve 204 sin body"]
```

## **5.2 Niveles de Autonomía**

No todas las tareas tienen el mismo riesgo. Este sistema permite balancear velocidad y seguridad según el impacto potencial de cada acción.

| Nivel | Tipo de tarea | Ejemplos | Autonomía del agente |
| :---- | :---- | :---- | :---- |
| 🟢 Verde | Bajo riesgo | UI components, tests, docs, refactors menores | Ejecuta solo. Agent Lead revisa al final. |
| 🟡 Amarillo | Riesgo medio | Features nuevas, cambios de API, migraciones de DB | Propone plan primero. Agent Lead aprueba antes de ejecutar. |
| 🔴 Rojo | Alto riesgo | Auth, pagos, secrets, CI/CD, base de datos en producción | Agent Lead escribe. Agente solo asiste o revisa. |

Cada proyecto define en su archivo `.neuronic/boundaries.md` qué módulos corresponden a cada nivel.

## **5.3 Estrategia de Testing**

NAF distingue tres niveles de testing. Cada uno tiene responsable, alcance y rol del agente claramente definido.

| Nivel | Qué prueba | Responsable | Rol del agente |
| :---- | :---- | :---- | :---- |
| Unit | Lógica aislada de una función / componente | Agent Lead define qué; agente implementa | 🟢 Verde — genera y mantiene |
| Integration | Interacción entre módulos, DB, APIs | Agent Lead define qué; agente implementa | 🟡 Amarillo — propone plan, Agent Lead aprueba |
| E2E | Flujos completos de usuario | Agent Lead | 🟡 Amarillo — implementa contra specs aprobados |

### **5.3.1 Reglas innegociables**

- Todo PR que introduce código de producción debe incluir tests del nivel correspondiente.
- El agente NUNCA "arregla" un test fallido modificando el test para que pase. Si el test falla, el agente reporta el fallo al Agent Lead; el Agent Lead decide si es bug del código o del test.
- Cobertura mínima exigible se define en `.neuronic/testing-strategy.md` por proyecto (sugerido: 70% lines en módulos de negocio).
- Tests E2E flaky son tickets de bug, no se silencian con `.skip` ni con `it.only`.
- Tests que dependen de servicios externos reales (APIs de terceros, etc.) van detrás de un flag y NO bloquean el CI por defecto.

### **5.3.2 Stacks aceptados**

| Capa | Frontend | Backend |
| :---- | :---- | :---- |
| Unit | Vitest / Jest + Testing Library | Pytest / Jest / Go test |
| Integration | MSW + Testing Library | testcontainers + framework nativo |
| E2E | Playwright (preferido) o Cypress | Tests de contrato (Pact) o smoke vs staging |

### **5.3.3 Integración con el flujo**

- **Paso 4 (IMPLEMENT):** el agente escribe código + tests unit en el mismo PR.
- **Paso 5 (VALIDATE):** CI corre unit + integration + E2E. **El agente NO aprueba paso 5 con CI rojo.**
- **Paso 6 (REVIEW):** el Review Agent debe reportar explícitamente si la cobertura bajó.
- **Paso 7 (APPROVE):** el Agent Lead verifica CI verde como precondición (ver checklist en §3.3).
- **Paso 8 (FUNCTIONAL):** el Business Lead puede pedir un E2E adicional como criterio de aceptación.

### **5.3.4 Datos de testing**

- Fixtures versionados en el repo, **nunca dumps de producción con datos reales**.
- Generadores deterministas (faker con seed fija) para tests integration y E2E.
- Bases de datos efímeras (testcontainers / Docker compose) para integration backend.
- Datos sintéticos cumplen con la política PII (§5.4).

## **5.4 Política de datos sensibles**

El agente puede tener acceso indirecto a información sensible (logs, fixtures, configuraciones). Las reglas:

- El agente **nunca** debe procesar dumps o exports de DB con datos reales de usuarios.
- Fixtures y datos de prueba se generan sintéticamente (faker, mockoon, etc.).
- Logs compartidos con el agente deben pasar por un script de sanitización si contienen emails, tokens, CUITs, IPs u otros identificadores.
- Si el agente detecta lo que parece ser un secret en el código (api keys, tokens, passwords), debe **reportarlo al Agent Lead** y NO modificar el archivo automáticamente.
- Cualquier sospecha de leak histórica (secret en git history) genera ticket inmediato de seguridad.

# **6. Escalabilidad a Múltiples Equipos**

## **6.1 Separación universal vs. específico**

La clave para escalar NAF a 5-15 equipos con stacks distintos es separar lo que es universal (reglas Neuronic) de lo que es específico (convenciones de cada proyecto).

| Repositorio central: neuronic-agent-standards |
| :---- |
| neuronic-agent-standards/        ← Repo compartido, versionado en GitHub<br>├── standards.md                  ← Reglas que aplican a TODOS los proyectos<br>├── templates/<br>│   ├── CLAUDE-frontend.md        ← Template para proyectos React / Next.js<br>│   ├── CLAUDE-backend.md         ← Template para proyectos Node / Python / Go<br>│   ├── CLAUDE-mobile.md          ← Template para proyectos React Native / Flutter<br>│   └── CLAUDE-data.md            ← Template para proyectos de data / ML<br>└── workflows/<br>    └── standard-flow.md          ← El flujo de 9 pasos estándar |

Cada equipo hace fork del template correspondiente a su stack y lo personaliza. Los updates al repo central se propagan como PRs a cada proyecto, manteniendo coherencia entre equipos.

## **6.2 Roadmap de adopción**

| Fase | Duración | Alcance | Objetivo |
| :---- | :---- | :---- | :---- |
| Fase 1 — Piloto | 3 meses | Proyecto Next.js actual | Validar el framework, documentar fricciones, recolectar métricas baseline |
| Fase 2 — Expansión | 3 meses | 2-3 equipos adicionales (stacks distintos) | Crear templates faltantes, refinar standards.md, calibrar métricas |
| Fase 3 — Rollout | Ongoing | Resto de equipos Neuronic | Onboarding con framework validado y documentado |

Los plazos se actualizan en función de las métricas (§7) — la fase no avanza si los indicadores objetivo no se cumplen.

## **6.3 Versionado del framework**

- El repo `neuronic-agent-standards` sigue **semver** (MAJOR.MINOR.PATCH).
- Cambios PATCH (typos, aclaraciones) se propagan automáticamente vía PR.
- Cambios MINOR (nueva sección no-bloqueante) requieren acknowledgment del Agent Lead de cada proyecto en 2 sprints.
- Cambios MAJOR (cambio de flujo, regla nueva obligatoria) requieren plan de migración y deadline explícito.

# **7. Impacto Esperado y Métricas**

NAF no es exitoso por definición — se mide. Cada fase del rollout debe reportar al menos los siguientes indicadores:

| Métrica | Definición | Frecuencia | Objetivo (Fase 1) |
| :---- | :---- | :---- | :---- |
| Lead time | Tiempo desde requerimiento aprobado hasta merge en main | Por ticket | Reducir 30% vs baseline |
| % PRs con rollback | PRs revertidos dentro de 48hs post-merge | Mensual | < 5% |
| Cobertura promedio | Cobertura de tests del módulo de negocio del proyecto | Mensual | ≥ 70% lines |
| Bugs en prod / mes | Tickets `bug` con severidad ≥ Major creados desde el merge | Mensual | Reducir 20% vs baseline |
| NPS interno de devs | Encuesta corta al equipo | Bimensual | ≥ +30 |
| % rework por ambigüedad | PRs que requieren cambio de spec post-merge | Mensual | < 10% |

Cada Agent Lead reporta estos números mensualmente al lead del programa NAF.

### **7.1 Eficiencia y foco del equipo**

Cada desarrollador deja de invertir tiempo en tareas mecánicas y gana espacio para enfocarse en lo que hace crecer su carrera: diseño de soluciones, decisiones técnicas y entendimiento del negocio.

### **7.2 Velocidad de entrega**

El Agent Lead se enfoca en definir specs y revisar decisiones de alto impacto. Los agentes no tienen curva de onboarding: un buen Contrato de Contexto los pone productivos desde el primer día.

### **7.3 Menos retrabajo por requerimientos ambiguos**

Al definir un template mínimo de requerimiento y un paso de validación funcional (paso 8), NAF reduce drásticamente el retrabajo por malentendidos entre negocio y desarrollo. El Business Lead valida antes del merge, no después del deploy.

### **7.4 Calidad del código**

El Review Agent actúa como una capa adicional de revisión antes del merge, detectando patrones problemáticos y posibles bugs antes de que lleguen a producción.

### **7.5 Conocimiento institucional**

El Contrato de Contexto y el template de requerimiento se convierten en documentación viva del proyecto. Estos archivos quedan en el repo y benefician a cualquier integrante o agente que trabaje en el futuro.

### **7.6 Crecimiento profesional acelerado**

Un Jr aprende observando y revisando el output del agente. Un Ssr gana experiencia liderando ciclos completos. Un Senior se enfoca en arquitectura y estrategia. NAF no frena el crecimiento — lo acelera.

# **8. Glosario**

| Término | Definición |
| :---- | :---- |
| NAF | Neuronic Agent Framework. El conjunto de reglas, roles y flujos definidos en este documento. |
| Business Lead | Rol funcional de quien representa el negocio en el ciclo NAF. Puede ser PM, Analista Funcional o referente de negocio según el proyecto. |
| Agent Lead | Rol funcional del desarrollador responsable del ciclo técnico. No implica jerarquía. |
| Code Agent | Claude Code operando sobre el repositorio de un proyecto (modo de uso). |
| Review Agent | Claude Code en modo revisión de PRs y código existente (modo de uso). |
| Spec Agent | Claude.ai usado para transformar requerimientos en specs técnicos y redactar documentación (modo de uso). |
| Contrato de Contexto | Conjunto de archivos (CLAUDE.md + .neuronic/) que configuran el comportamiento del agente en un proyecto. |
| Nivel Verde/Amarillo/Rojo | Sistema de clasificación de tareas por nivel de riesgo y autonomía permitida al agente. |
| neuronic-agent-standards | Repositorio central con estándares globales y templates por stack. |
| UrdLog | Herramienta interna de Neuronic para requerimientos y seguimiento de tickets. Punto de entrada del ciclo NAF. |
| Template mínimo NAF | Estructura obligatoria para documentar requerimientos en UrdLog antes de iniciar el ciclo técnico. |
| ADR | Architecture Decision Record. Documento corto que registra una decisión de arquitectura, su contexto y consecuencias. |
| CI/CD | Continuous Integration / Continuous Deployment. Sistema automático que corre tests y despliega tras cada cambio. |
| PR | Pull Request. Propuesta de cambios a una rama del repositorio, sujeta a revisión antes del merge. |
| E2E | End-to-end testing. Test que ejecuta un flujo completo de usuario contra una versión integrada del sistema. |
| MSW | Mock Service Worker. Librería de mocking de requests HTTP para tests de frontend. |
| Testcontainers | Librería para levantar servicios (DB, broker, etc.) en contenedores Docker efímeros durante los tests. |
| PII | Personally Identifiable Information. Datos que identifican a una persona (email, DNI, IP, etc.). |
| Lead time | Tiempo total desde que un requerimiento queda aprobado hasta que el código está mergeado. |

---

### **Pendientes para futuras versiones**

- Análisis de LLMs por actividad (ej: Claude Opus para planificación; Claude Sonnet para ejecución), con criterios de elección por nivel 🟢🟡🔴 y consideraciones de costo.
- Política de gestión y versionado de prompts compartidos entre equipos.
- Guía de uso de "memory" de Claude Code en proyectos multi-equipo (qué guardar globalmente vs por proyecto).

*Neuronic Agent Framework — NAF v1.2 | Mayo 2026 | Confidencial*
