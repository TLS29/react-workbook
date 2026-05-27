# Epic 03 — Reducer (useReducer + discriminated unions)

## Goal

Refactorizar el state de transacciones de `useState` a `useReducer`. Acciones tipadas con **discriminated union**. Agregar `delete` y `update` además de `add`.

## Conceptos cubiertos

- **`useReducer`** — `[state, dispatch] = useReducer(reducer, initial)`.
- **Reducer puro** — `(state, action) => newState`, sin side effects, sin async, sin Math.random.
- **Discriminated union** — el patrón de TS que hace el `switch` exhaustivo y type-safe.
- **`never` para exhaustividad** — el truco para que TS te avise si olvidas un caso.
- **`useState` vs `useReducer`** — cuándo cada uno.
- **`dispatch` es estable** — su identity nunca cambia entre renders (importante para Epic 08).

## Pre-requisitos

- Epic 02 completo.

## Tickets

### 03.1 — Definir el tipo `Action`

`src/state/transactions-reducer.ts`:

```ts
export type Action =
  | { type: 'ADD'; payload: Transaction }
  | { type: 'DELETE'; payload: { id: string } }
  | { type: 'UPDATE'; payload: Transaction };
```

**Concepto clave: discriminated union.** El campo `type` (la "discriminante") permite a TS inferir el tipo del `payload` dentro de cada rama del `switch`. Si haces `switch (action.type)` y entras al case `'ADD'`, TS sabe que `action.payload` es `Transaction`.

### 03.2 — Implementar el reducer

```ts
export function transactionsReducer(state: Transaction[], action: Action): Transaction[] {
  switch (action.type) {
    case 'ADD':
      return [...state, action.payload];
    case 'DELETE':
      return state.filter(t => t.id !== action.payload.id);
    case 'UPDATE':
      return state.map(t => t.id === action.payload.id ? action.payload : t);
    default: {
      const _exhaustive: never = action;
      return state;
    }
  }
}
```

**Concepto clave: el truco del `never`.** Si agregas un nuevo `type` a la union y olvidas el case, TS te grita en el `default` porque `action` ya no es `never` ahí. Te obliga a manejar todos los casos.

**Concepto clave: el reducer DEBE ser puro.**
- No fetch, no Math.random, no Date.now, no logs.
- Siempre devuelve **un nuevo objeto/array** — nunca mutes `state`.
- Mismas entradas → misma salida.

### 03.3 — Reemplazar `useState` con `useReducer` en `<App />`

```ts
const [transactions, dispatch] = useReducer(transactionsReducer, []);
```

El handler ahora dispatchea:

```ts
function handleAdd(t: Transaction) {
  dispatch({ type: 'ADD', payload: t });
}
```

### 03.4 — Botón delete en `<TransactionItem>`

Pasa `onDelete: (id: string) => void` como prop. Lo dispara desde `<App />`:

```ts
function handleDelete(id: string) {
  dispatch({ type: 'DELETE', payload: { id } });
}
```

### 03.5 — (Opcional) Edit inline

Click en una transacción → modo edit con inputs prellenados. Submit dispatchea `UPDATE`. Cancel sale del modo edit.

Si te complica, sáltatelo y vuelves después.

## Definition of Done

- [ ] Reducer es puro (sin side effects, sin mutación)
- [ ] Switch tiene `default` con `never` check
- [ ] ADD, DELETE funcionan vía `dispatch`
- [ ] Tipos: `Action` es discriminated union, no `any` en `payload`
- [ ] La app se siente igual que en Epic 02 (refactor invisible al usuario)

## Interview signal

- **¿Cuándo `useReducer` > `useState`?**
  - State complejo con múltiples campos relacionados.
  - Próxima transición de state depende de varias acciones.
  - Quieres testear la lógica de transición independientemente (el reducer es una función pura — testeable sin React).
  - Múltiples componentes triggerean updates al mismo state.
- **¿Qué es un discriminated union?** Una union donde cada variante tiene un campo literal único (`type: 'ADD'`) que TS usa para "narrow" el tipo en los conditionals.
- **¿Por qué el reducer debe ser puro?** React puede llamarlo más de una vez por render (strict mode), descartar resultados, replay para devtools. Si tiene side effects, comportamiento impredecible.
- **¿`dispatch` cambia identity entre renders?** No. React garantiza que es estable. Por eso no necesitas envolverlo en `useCallback` cuando lo pasas a hijos.

## Trampas comunes

- **Mutar el state dentro del reducer:** `state.push(payload); return state;` — React ve la misma ref, no re-renderea.
- **Side effects en el reducer:** `console.log`, `fetch`, `localStorage.setItem` — rompe pureza. Eso va en `useEffect` (Epic 06).
- **Olvidar el `default` con `never`:** funciona, pero pierdes la red de seguridad para detectar acciones no manejadas.
- **`payload` como `any`:** mata el beneficio del discriminated union. Tipa cada `payload` específicamente.
- **Lógica derivada en el reducer** (ej. calcular totales): no — eso es `useMemo` (Epic 05). El reducer solo transforma state.
