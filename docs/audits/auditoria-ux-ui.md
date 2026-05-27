# Auditoría UX/UI Completa — Puma Shop POS + Admin

## Contexto

La app es un POS + panel Admin con ~43 páginas, ~60 componentes, stack Next.js 15 + Tailwind v4 + Zustand + TanStack Query + Lucide. Tiene un sistema de tokens semánticos (9 colores) pero con muchas violaciones. No usa librería de componentes UI — todo custom. La auditoría se hizo contra las guidelines de **ui-ux-pro-max** (50+ reglas de UX agrupadas por prioridad) y exploración completa del codebase.

Skills usados: **ui-ux-pro-max** (guidelines Priority 1→10) + exploración exhaustiva de 113 archivos .tsx.

---

## CRITICAL — Accesibilidad (Prioridad 1)

### C-1: Sin focus trapping en modales
- **Dónde**: `ModalFrame.tsx`, `PaymentModal.tsx`, `SearchModal.tsx`, `ConfirmDialog.tsx`, `ClienteModal.tsx`
- **Viola**: keyboard-nav, modal-escape
- **Fix**: Implementar hook `useFocusTrap` (o `focus-trap-react`). Restaurar foco al trigger al cerrar.
- **Esfuerzo**: M

### C-2: Falta asociación label ↔ input en formularios
- **Dónde**: `SearchInput.tsx`, `CurrencyInput.tsx`, ~37 archivos con placeholder-only inputs, `PaymentModal.tsx:L211`
- **Viola**: form-labels, input-labels
- **Fix**: Agregar `id` a inputs + `htmlFor` a labels. Para inputs reutilizables, aceptar prop `label` con opción `sr-only`.
- **Esfuerzo**: L

### C-3: Sin landmarks semánticos HTML
- **Dónde**: `admin/layout.tsx`, `pos/layout.tsx`, todos los sidebars
- **Viola**: heading-hierarchy, keyboard-nav (navegación de screen reader)
- **Fix**: Envolver `{children}` con `<main>`, sidebar con `<nav aria-label>`, agregar skip-to-content link.
- **Esfuerzo**: S

### C-4: Sin `aria-live` para contenido dinámico
- **Dónde**: `CartPanel.tsx` (add/remove items), `SearchModal.tsx` (resultados), `PaymentModal.tsx:L96-100` (error banner)
- **Viola**: aria-labels, color-not-only
- **Fix**: `aria-live="polite"` en contadores y resultados, `role="alert"` en errores.
- **Esfuerzo**: S

### C-5: Sin respeto a `prefers-reduced-motion`
- **Dónde**: Global — `animate-in`, `animate-spin`, `animate-pulse`, `transition-transform duration-300`
- **Viola**: reduced-motion
- **Fix**: Agregar en globals.css: `@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; } }`
- **Esfuerzo**: S

### C-6: Focus rings insuficientes o ausentes
- **Dónde**: `PaymentModal.tsx:L179-196` (botones de método de pago), `PaymentModal.tsx:L239-244` (montos rápidos), `Topbar.tsx:L33-36` (iconos), `Sidebar.tsx:L83-88` (logout)
- **Viola**: focus-states
- **Fix**: Agregar `focus-visible:ring-2 focus-visible:ring-brand-primary focus-visible:ring-offset-2` global. Crear clase utilitaria.
- **Esfuerzo**: M

---

## CRITICAL — Touch & Interacción (Prioridad 2)

### C-7: Touch targets sub-44px
- **Dónde**: `CartPanel.tsx:L80-104` (botones +/- son `w-7 h-7` = 28px), `CartPanel.tsx:L138-142` (delete `p-1` ≈ 22px), `ModalFrame.tsx:L51-58` (close `p-1.5` ≈ 32px)
- **Viola**: touch-target-size (mín 44×44px)
- **Fix**: Aumentar a `w-11 h-11` o expandir hit area invisible con `before:absolute before:inset-[-8px]`.
- **Esfuerzo**: M

### C-8: Sin spinner en botón Cobrar durante validación de stock
- **Dónde**: `CartPanel.tsx:L219-249`
- **Viola**: loading-buttons
- **Fix**: Agregar `Loader2 animate-spin` al botón Cobrar cuando `validatingStock` es true.
- **Esfuerzo**: S

---

## HIGH — Performance (Prioridad 3)

### H-1: Sin skeleton screens (solo spinners)
- **Dónde**: Todos los `loading.tsx`, todos los estados `isLoading` de TanStack Query
- **Viola**: progressive-loading, content-jumping (CLS)
- **Fix**: Crear `<Skeleton>` base + composiciones (product grid, table rows, cart panel, form). Reemplazar spinners de página completa.
- **Esfuerzo**: L

### H-2: Sin debounce en búsquedas
- **Dónde**: `SearchModal.tsx:L52` (setQuery inmediato), `SearchInput.tsx`, todas las páginas admin con filtros
- **Viola**: debounce-throttle
- **Fix**: Hook `useDebouncedValue(300ms)` entre input state y query de filtro.
- **Esfuerzo**: S

---

## HIGH — Consistencia de tokens (Prioridad 4)

### H-3: 144+ colores hardcodeados rompiendo el sistema de tokens
- **Magnitud**: 98× `slate-*`, 46× `amber-*`, 12× `blue/violet/sky-*`, 1× `bg-red-600`
- **Peores ofensores**:
  - `PaymentModal.tsx:L15-21` — PAYMENT_METHODS con blue-50, violet-50, sky-50, amber-50
  - `StatusBadge.tsx:L16-26` — VARIANT_CLASSES con amber, slate
  - `CartPanel.tsx` (6× slate), `SearchModal.tsx` (6× slate)
  - `admin/inventory/edit/[id]/page.tsx` (5× slate), `admin/inventory/new/page.tsx` (5× slate)
- **Viola**: color-semantic tokens, consistency
- **Fix**: Definir tokens faltantes en globals.css (`--color-status-warning`, `--color-status-info`, `--color-status-success`, `--color-disabled`, `--color-disabled-bg`). Migrar los 144 usos.
- **Esfuerzo**: L

### H-4: Disabled state inconsistente
- **Dónde**: `PaymentModal.tsx:L263` usa `bg-slate-200 cursor-not-allowed`, `CartPanel.tsx:L222` usa `disabled:opacity-40`, login usa `disabled:opacity-50`
- **Viola**: consistency, state-clarity
- **Fix**: Un patrón único basado en tokens: `disabled:bg-disabled-bg disabled:text-disabled disabled:cursor-not-allowed`.
- **Esfuerzo**: M

---

## HIGH — Navegación (Prioridad 5 y 9)

### H-5: Sin breadcrumbs en admin con nesting profundo
- **Dónde**: `admin/inventory/edit/[id]`, `admin/stock/transferencias/[id]`, `admin/clientes/[id]/cuenta-corriente`, `admin/compras/[id]`, `admin/facturas/[id]`
- **Viola**: breadcrumb-web (3+ niveles), back-behavior
- **Fix**: Crear `<Breadcrumb>` con auto-parse de URL. Agregar a todas las páginas admin depth ≥ 3.
- **Esfuerzo**: M

### H-6: Admin layout sin sidebar drawer mobile
- **Dónde**: `admin/layout.tsx` — flex estático sin adaptación mobile
- **Viola**: mobile-first
- **Fix**: Aplicar el mismo patrón drawer del POS layout al admin. Agregar hamburguesa en topbar.
- **Esfuerzo**: M

### H-7: Iconos Bell y Settings no funcionales en topbar
- **Dónde**: `Topbar.tsx:L33-36`
- **Viola**: nav-state-active, escape-routes
- **Fix**: Ocultar o marcar `disabled` con tooltip "Próximamente".
- **Esfuerzo**: S

---

## MEDIUM — Tipografía (Prioridad 6)

### M-1: Sin type scale definido
- **Dónde**: Pervasivo — text-[9px], text-[10px], text-[11px], text-xs, text-sm... ad-hoc
- **Viola**: font-scale, readable-font-size
- **Fix**: Definir escala en Tailwind (text-caption: 11px, text-label: 12px, text-body: 14px, etc.). Reemplazar text-[9px]/[10px] con mínimo 11px.
- **Esfuerzo**: L

### M-2: Faltan tokens semánticos de estado (info/warning/success)
- **Dónde**: `globals.css` solo tiene 9 tokens
- **Viola**: color-semantic
- **Fix**: Extender @theme: `--color-status-success`, `--color-status-warning`, `--color-status-info`, `--color-status-error`, `--color-disabled`, `--color-disabled-bg`
- **Esfuerzo**: S (definición) + L (migración = H-3)

---

## MEDIUM — Animaciones (Prioridad 7)

### M-3: Sin exit animations en modales ni cart items
- **Dónde**: Todos los modales (aparecen con `animate-in`, desaparecen instantáneamente), `CartPanel.tsx`
- **Viola**: state-transition, modal-motion, exit-faster-than-enter
- **Fix**: Hook `useExitAnimation` que retrasa unmount ~180ms con `animate-out fade-out zoom-out-95`. O usar CSS `@starting-style`.
- **Esfuerzo**: M

### M-4: Modales no animan desde el trigger
- **Dónde**: Todos los modales animan desde el centro (zoom-in-95)
- **Viola**: modal-motion, continuity
- **Fix**: Calcular `transform-origin` desde posición del botón trigger. Polish deferrable.
- **Esfuerzo**: L

---

## MEDIUM — Forms & Feedback (Prioridad 8)

### M-5: Sin validación inline (solo on-submit)
- **Dónde**: Todos los formularios con useForm + Zod
- **Viola**: inline-validation
- **Fix**: Cambiar a `mode: 'onBlur'` o `mode: 'onTouched'` en cada `useForm()`. Cambio de 1 línea × formulario.
- **Esfuerzo**: S

### M-6: Sin empty states con CTAs
- **Dónde**: `CartPanel.tsx:L61-66`, todas las listas admin (inventory, suppliers, categories...)
- **Viola**: empty-states
- **Fix**: Crear `<EmptyState>` con icono, título, descripción y action button. Aplicar a todas las vistas de lista.
- **Esfuerzo**: M

### M-7: Sonner instalado pero sin usar
- **Dónde**: Proyecto completo — errores se muestran con modales o banners inline
- **Viola**: toast-dismiss, success-feedback
- **Fix**: Inicializar `<Toaster>` en root layout. Usar `toast.success()` para feedback no-blocking, `toast.error()` para errores de API leves. Mantener modales para operaciones blocking (checkout).
- **Esfuerzo**: M

### M-8: Patrones de confirmación de delete inconsistentes
- **Dónde**: `ConfirmDialog.tsx` vs `admin/ConfirmDeleteModal.tsx` (wrapper redundante?)
- **Viola**: confirmation-dialogs, consistency
- **Fix**: Consolidar en `ConfirmDialog` con `confirmVariant="danger"`. Deprecar `ConfirmDeleteModal`.
- **Esfuerzo**: S

---

## LOW — Polish

### L-1: Sin dark mode (deshabilitado a propósito) — Diferir.
### L-2: Scrollbar styling solo WebKit — Fix: agregar `scrollbar-width: thin` para Firefox. **S**
### L-3: Ticket ID y sucursal hardcodeados en CartPanel. **S**
### L-4: Emoji en botón dev "Simular escáner" — Reemplazar por `ScanBarcode` de Lucide. **S**

---

## Work Packages (orden de ejecución sugerido)

| WP | Nombre | Findings | Esfuerzo | Prioridad |
|----|--------|----------|----------|-----------|
| 1 | **Accesibilidad base** | C-1, C-2, C-3, C-4, C-5, C-6 | L | CRITICAL |
| 2 | **Touch targets & feedback** | C-7, C-8 | M | CRITICAL |
| 3 | **Tokens semánticos + migración colores** | H-3, H-4, M-2 | L | HIGH |
| 4 | **Skeletons + debounce** | H-1, H-2 | M | HIGH |
| 5 | **Navegación: breadcrumbs + admin mobile + topbar** | H-5, H-6, H-7 | M | HIGH |
| 6 | **Animaciones: exit + polish** | M-3, M-4 | M | MEDIUM |
| 7 | **Forms & feedback: validation, empty states, toasts** | M-5, M-6, M-7, M-8 | M | MEDIUM |
| 8 | **Type scale system** | M-1 | L | MEDIUM |
| 9 | **Polish minor** | L-1 a L-4 | S | LOW |

---

## Archivos críticos a modificar

- `src/app/globals.css` — tokens nuevos, reduced-motion, scrollbar firefox
- `src/components/shared/ModalFrame.tsx` — focus trap, exit animation, touch targets
- `src/components/shared/ConfirmDialog.tsx` — consolidar
- `src/components/pos/modals/PaymentModal.tsx` — tokens, labels, focus
- `src/components/pos/CartPanel.tsx` — touch targets, spinner, empty state, aria-live
- `src/components/ui/StatusBadge.tsx` — migrar a tokens
- `src/components/ui/SearchInput.tsx` — label prop, debounce
- `src/app/(app)/admin/layout.tsx` — `<main>`, mobile drawer
- `src/app/(app)/pos/layout.tsx` — `<main>`, skip-to-content
- `src/components/admin/Topbar.tsx` — disabled buttons, aria-labels

---

## Verificación

- Testear con Tab navigation: foco debe quedar atrapado en modales
- Testear con screen reader (NVDA/VoiceOver): landmarks, aria-live, labels
- Validar contraste con DevTools Accessibility audit
- Probar en mobile (375px): touch targets, drawer, breadcrumbs
- Activar `prefers-reduced-motion` en OS y verificar que animaciones se reducen
- Grep de colores hardcodeados post-migración: `rg "slate-|amber-|blue-|violet-|sky-" --type tsx` debería dar 0
