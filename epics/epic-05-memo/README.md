# Epic 05 — Derived data (useMemo)

## Goal

Agregar filtrado por categoría y totales (general + por categoría). Aprender cuándo `useMemo` agrega valor real y cuándo es solo ruido.

## Conceptos cubiertos

- **`useMemo`** — cachea el resultado de un cálculo entre renders.
- **Derived state vs stored state** — la regla "derive, don't store".
- **Dep array** — qué incluir, qué pasa si lo equivocas.
- **`useMemo` no es garantía de cache** — React puede dropear el cache cuando quiera (raro, pero pasa).
- **El "premature optimization" de `useMemo`** — la mayoría de los `useMemo` que ves en codebases no hacen nada útil.

## Pre-requisitos

- Epic 04 completo.

## Tickets

### 05.1 — Filtro por categoría

State local en `<App />` (no en context — es UI state, no domain state):

```ts
const [categoryFilter, setCategoryFilter] = useState<Category | 'all'>('all');
```

UI: un `<select>` con las categorías + opción "all".

**Concepto clave: derive, don't store.** No guardes "la lista filtrada" en state. **Derívala** del state primario (`transactions`) + `categoryFilter`. Si guardas la lista filtrada en state, tienes que recordar actualizarla cuando cambia cualquiera de los dos — invitación al bug.

### 05.2 — Lista filtrada con `useMemo`

Dentro de `<TransactionList>` (o donde la rendereas):

```ts
const visible = useMemo(
  () => categoryFilter === 'all'
    ? transactions
    : transactions.filter(t => t.category === categoryFilter),
  [transactions, categoryFilter]
);
```

**Concepto clave: `useMemo` solo recomputa cuando alguna dep cambia.** Si `transactions` y `categoryFilter` son iguales, devuelve el mismo array de la última vez (misma **referencia**).

**¿Vale la pena aquí?** Probablemente no si tienes 100 transacciones. El filter es trivial. **Pero** la **referencia estable** del array filtrado importa cuando lo pasas como prop a un componente envuelto en `React.memo` (Epic 08).

### 05.3 — Total general

```ts
const total = useMemo(
  () => transactions.reduce((sum, t) => sum + t.amount, 0),
  [transactions]
);
```

### 05.4 — Totales por categoría

```ts
const totalsByCategory = useMemo(() => {
  const acc: Record<Category, number> = { food: 0, transport: 0, entertainment: 0, bills: 0, other: 0 };
  for (const t of transactions) acc[t.category] += t.amount;
  return acc;
}, [transactions]);
```

### 05.5 — Experimento: quitar todos los `useMemo`

Quita los `useMemo` y observa la app. Probablemente **no notas diferencia**. Esto es importante: `useMemo` no es gratis (cuesta memoria + comparar deps). Solo úsalo cuando:

1. El cálculo es **realmente caro** (no un filter de 50 items).
2. El resultado se pasa como prop a un componente memoizado (Epic 08).
3. El resultado se usa como dep de otro hook (`useEffect`, `useMemo`).

## Definition of Done

- [ ] Filtro por categoría funciona
- [ ] Total general se actualiza al agregar/eliminar
- [ ] Totales por categoría visibles
- [ ] Puedes justificar (a ti mismo) por qué usaste o no usaste `useMemo` en cada caso
- [ ] No guardaste "lista filtrada" ni "totales" en `useState`

## Interview signal

- **¿Cuándo `useMemo` agrega valor real?** Cálculo caro O necesitas referencia estable (para memo/dep).
- **¿Por qué "derive, don't store"?** Single source of truth. Si guardas derivado, puede desincronizarse del primary state.
- **¿`useMemo` garantiza que NUNCA recompute?** No. React puede dropear el cache (raro, pero documentado). Tu código debe funcionar igual si recomputa cada render — `useMemo` es **performance hint**, no **semantic guarantee**.
- **¿Diferencia entre `useMemo(() => fn, deps)` y `useCallback(fn, deps)`?** `useCallback(fn, deps)` ≡ `useMemo(() => fn, deps)`. Son lo mismo pero `useCallback` es para funciones.

## Trampas comunes

- **Memoizar todo "por si acaso"** → más código, sin beneficio, posible bug si olvidas una dep.
- **Olvidar una dep** → cálculo stale, bug. ESLint plugin `react-hooks/exhaustive-deps` te avisa.
- **Guardar derivado en `useState` + `useEffect` para sincronizarlo** → antipattern. Usa `useMemo`.
- **Asumir que `useMemo` arregla performance** → muchas veces el bottleneck es otro (render de listas largas → virtualizar; muchos children → React.memo).
- **Comparar deps con objetos/arrays nuevos cada render** (`useMemo(..., [{x: 1}])`) → la dep cambia siempre, `useMemo` nunca cachea.
