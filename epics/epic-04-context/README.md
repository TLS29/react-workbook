# Epic 04 — Context as Redux (createContext + custom hook)

## Goal

Sacar el state de `<App />` y meterlo en un **Context global**. Cualquier componente puede leer transacciones y dispatchear acciones sin que `<App />` se las pase por props. Es el patrón "Context as Redux" — el sustituto natural de Redux para apps pequeñas/medianas.

## Conceptos cubiertos

- **`createContext`** — crear el container.
- **`<Provider>`** — el componente que entrega el valor a su subtree.
- **`useContext`** — leer el valor desde cualquier descendiente.
- **Custom hook wrapper** — por qué wrappear `useContext` en `useTransactions()`.
- **Prop drilling vs context** — cuándo cambiar.
- **Context performance trap** — cualquier consumer re-renderea cuando el valor del provider cambia (mención ligera; lo trabajamos a fondo en Epic 08).
- **Context split pattern** — separar state y dispatch en dos contexts.

## Pre-requisitos

- Epic 03 completo.

## Tickets

### 04.1 — Crear el context

`src/state/transactions-context.tsx`:

```tsx
type TransactionsContextValue = {
  transactions: Transaction[];
  dispatch: React.Dispatch<Action>;
};

const TransactionsContext = createContext<TransactionsContextValue | null>(null);
```

**Concepto clave: `| null` como default.** Inicializar con `null` (no con un objeto fake) te obliga a checar "¿hay provider arriba?" cuando consumes. Si alguien usa el hook sin provider, error claro en lugar de bug silencioso.

### 04.2 — `<TransactionsProvider>`

```tsx
export function TransactionsProvider({ children }: { children: React.ReactNode }) {
  const [transactions, dispatch] = useReducer(transactionsReducer, []);
  const value = { transactions, dispatch };
  return (
    <TransactionsContext.Provider value={value}>
      {children}
    </TransactionsContext.Provider>
  );
}
```

**Concepto clave:** el `value` es el objeto que se entrega a los consumers. Si su **referencia** cambia (porque haces `{transactions, dispatch}` inline cada render), todos los consumers re-rendean. Para esta épica no es problema (state cambia → todo re-renderea = correcto). Lo afilamos en Epic 08.

### 04.3 — Custom hook `useTransactions()`

```ts
export function useTransactions() {
  const ctx = useContext(TransactionsContext);
  if (!ctx) throw new Error('useTransactions must be used inside <TransactionsProvider>');
  return ctx;
}
```

**Concepto clave: por qué wrappear `useContext`.**
1. **Type narrowing.** Sin el wrapper, cada consumer tiene que checar `if (!ctx)`. Con el wrapper, lo haces una vez.
2. **Better error.** Si alguien lo usa fuera del provider, le sale un mensaje útil en lugar de `Cannot read properties of null`.
3. **Abstracción.** Si después cambias la estructura interna del context, todos los consumers siguen usando el mismo `useTransactions()`.

### 04.4 — Envolver `<App />` con el provider

`main.tsx`:

```tsx
<TransactionsProvider>
  <App />
</TransactionsProvider>
```

### 04.5 — Refactorizar componentes para consumir el context

- `<App />` ya no tiene `useReducer`. Ya no pasa `transactions` ni handlers como props.
- `<TransactionList>` llama `useTransactions()` directamente.
- `<TransactionForm>` llama `useTransactions()` y dispatchea.
- `<TransactionItem>` llama `useTransactions()` para dispatchear delete.

Tu prop drilling debería desaparecer casi entero.

### 04.6 — (Opcional / lectura) Split state + dispatch

Variante avanzada para tener en mente:

```ts
const TransactionsStateContext = createContext<Transaction[] | null>(null);
const TransactionsDispatchContext = createContext<React.Dispatch<Action> | null>(null);
```

**Por qué:** componentes que solo dispatchean (form, botón delete) no necesitan re-renderear cuando cambia la lista. Separar los dos contexts permite suscribirse solo a uno.

No lo implementes ahora. Solo entiende el porqué — vuelve aquí después de Epic 08.

## Definition of Done

- [ ] State global vive en `<TransactionsProvider>`
- [ ] `<App />` ya no pasa transactions/handlers por props
- [ ] `useTransactions()` lanza error claro si se usa fuera del provider
- [ ] Comportamiento idéntico al usuario (refactor invisible)

## Interview signal

- **¿Cuándo usar Context vs Redux/Zustand?** Context es bueno para state que no cambia mucho (auth user, theme, locale) o apps chicas. Para state que cambia frecuente con muchos consumers, herramientas con selectores granulares (Redux con `useSelector`, Zustand) evitan re-renders innecesarios.
- **¿Por qué Context no es Redux completo?**
  - No tiene devtools / time-travel debugging out of the box.
  - No tiene middleware (thunks, sagas).
  - No tiene selectores: todo consumer re-renderea cuando el value del provider cambia.
  - No tiene serialización del state.
- **¿Por qué wrappear `useContext` en custom hook?** (Ver 04.3.)
- **¿Qué pasa si pones un objeto literal `{x: 1}` como value y rerendereas?** Nueva referencia cada render → todos los consumers re-renderean aunque los datos sean iguales.

## Trampas comunes

- **Provider arriba de donde quieres pero abajo de un consumer** → consumer recibe `null`. Provider debe envolver a TODOS los consumers.
- **Un solo Context monolítico** para toda la app → todo se re-renderea cuando cualquier cosa cambia. Separa por dominio.
- **No checar `null` al consumir** → bug silencioso si alguien olvida el provider. El custom hook lo resuelve.
- **Asumir que Context "optimiza" renders** — no lo hace. Si el value cambia, **todos** los consumers re-renderean (sin importar qué leen).
- **Inicializar el context con un objeto fake** (`createContext({transactions: [], dispatch: () => {}})`) en lugar de `null` — pierdes el "olvidé el provider" error.
