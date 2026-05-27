# Epic 08 — Re-render control (useCallback + React.memo)

## Goal

Detectar re-renders innecesarios. Aprender el trío `React.memo` + `useCallback` + `useMemo`. **Y aprender cuándo NO usarlo.**

## Conceptos cubiertos

- **Cuándo React re-rendea.** Por default: si el padre rendea, **todos los hijos** rendean.
- **`React.memo`** — un HOC que hace shallow compare de props y skip render si no cambiaron.
- **`useCallback`** — devuelve la **misma referencia** de una función entre renders mientras las deps no cambien.
- **¿Por qué `useCallback` sin `React.memo` es inútil?** El handler nuevo no causa nada por sí solo; importa solo si el hijo decide no renderear basándose en identity.
- **Peek a reconciliación.** Por qué React necesita comparar — el algoritmo de diff y por qué keys, identity de props, y `React.memo` importan.

## Pre-requisitos

- Epic 07 completo.

## Tickets

### 08.1 — Detectar el problema: logs de render

Mete un `console.log('render TransactionItem', transaction.id)` en `<TransactionItem>`. Agrega una transacción nueva. **Verás que todos los items rendean**, no solo el nuevo.

**Por qué:** `<TransactionList>` rendea (porque su prop `transactions` cambió). Eso rendea todos sus hijos `<TransactionItem>`. React no sabe que el item viejo no cambió.

### 08.2 — Envolver `<TransactionItem>` en `React.memo`

```tsx
export const TransactionItem = React.memo(function TransactionItem({ transaction, onDelete }: Props) {
  // ...
});
```

**Concepto clave:** `React.memo` hace **shallow compare** de los props. Si todos son iguales por referencia (`===`), skip render.

Agrega otra transacción. Los logs muestran solo el nuevo. ✅

### 08.3 — Romper la memoización con un handler inline

Si pasas un handler inline al item:

```tsx
<TransactionItem
  transaction={t}
  onDelete={() => dispatch({ type: 'DELETE', payload: { id: t.id } })}
/>
```

Estás creando una **función nueva en cada render** → `prevProps.onDelete !== nextProps.onDelete` → `React.memo` decide rendear igual.

Confirma: logs vuelven a aparecer en todos los items.

### 08.4 — Estabilizar el handler con `useCallback`

```ts
const handleDelete = useCallback((id: string) => {
  dispatch({ type: 'DELETE', payload: { id } });
}, [dispatch]); // dispatch es estable, así que las deps de hecho están vacías
```

Pasa `handleDelete` a cada item:

```tsx
<TransactionItem transaction={t} onDelete={handleDelete} />
```

Ahora `onDelete` tiene identity estable, `React.memo` funciona, solo el item nuevo rendea.

**Pequeño truco:** si el handler necesita el `id`, puedes pasar el id desde el item:

```tsx
// En el padre:
const handleDelete = useCallback((id: string) => dispatch({type: 'DELETE', payload: {id}}), []);

// En el hijo:
<button onClick={() => onDelete(transaction.id)}>Delete</button>
```

El hijo crea un handler nuevo cada render, pero está bien — vive dentro de `<TransactionItem>` y se descarta sin afectar memoización aguas arriba.

### 08.5 — Discusión: ¿valió la pena?

Para 20 items, **no notas diferencia perceptual**. Mide con React DevTools Profiler antes de optimizar.

**Cuándo SÍ vale la pena:**
- Listas grandes (500+ items).
- Items con render caro (charts, markdown, sub-trees grandes).
- Componente que rendea muy seguido aunque sus props no cambien.

**Cuándo NO vale la pena:**
- Componentes presentacionales pequeños.
- Props cambian siempre (memo no skip nada).
- Apps chicas donde el render es rápido.

### 08.6 — (Opcional) Context split para evitar re-renders

Recuerda Epic 04.6: si separas `TransactionsStateContext` y `TransactionsDispatchContext`, el form (que solo dispatchea) no rendea cuando cambia la lista. Pruébalo si quieres ver el efecto.

## Definition of Done

- [ ] `<TransactionItem>` envuelto en `React.memo`
- [ ] Handlers que se pasan como prop están estables (vía `useCallback` o vienen de context)
- [ ] Verificaste con logs que solo renderea lo que debe
- [ ] Puedes explicar **por qué** cada herramienta del trío (`memo` / `useCallback` / `useMemo`) es necesaria, no solo qué hacen

## Interview signal

- **¿Cuándo React re-rendea un componente?**
  1. Su state cambió (setState).
  2. Su parent rendeó.
  3. Un context que consume cambió de valor.
  4. (`forceUpdate`, casi nunca.)
- **¿Qué hace `React.memo`?** Shallow-compare de props (`Object.is` por cada prop). Si todos iguales, skip render. Si alguno cambió, render normal.
- **¿Por qué `useCallback` sin `React.memo` es inútil?** Sin memo el hijo siempre rendea, da igual si el handler es la misma función. `useCallback` solo aporta cuando el receptor decide skipear basándose en identity.
- **¿Cuándo NO optimizar?** Cuando no has medido. La mayoría de re-renders no son perceptibles. Profiler primero, optimización después.
- **¿Qué es reconciliación?** El algoritmo que compara el árbol virtual nuevo con el anterior y decide qué cambios aplicar al DOM. Usa `key` y type del componente para decidir qué reusar.

## Trampas comunes

- **`useCallback` en TODOS los handlers** "por si acaso" — overhead sin beneficio si el hijo no está memoizado.
- **`React.memo` cuando los props son objetos/arrays inline** → siempre nueva ref → memo no skip nunca → desperdicio.
- **Olvidar que `dispatch` (de `useReducer`) es estable** — no necesita estar en `useCallback` deps ni envolverse.
- **Memoizar un componente que rendea casi siempre** → memo paga el costo del compare por nada.
- **Confundir `useMemo` con `useCallback`:**
  - `useMemo(() => x, deps)` cachea **el resultado** de la función.
  - `useCallback(fn, deps)` cachea **la función misma**.
  - Equivalencia: `useCallback(fn, deps) === useMemo(() => fn, deps)`.
- **Pensar que `React.memo` es deep compare** — no, es shallow. Si el prop es un objeto y mutas un campo, la ref no cambió y memo skip aunque debería rendear.
