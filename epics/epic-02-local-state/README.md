# Epic 02 — Local state (useState)

## Goal

Hacer el form funcional. Cada input controlado por `useState`. Submit añade la transacción a una lista que también vive en `useState`. Al cierre de la épica: puedes agregar transacciones reales y aparecen en pantalla.

## Conceptos cubiertos

- **`useState`** — el hook más básico.
- **Controlled inputs** — el state de React es la fuente de verdad del valor del input.
- **Functional updater** — `setX(prev => ...)` y cuándo es obligatorio.
- **Lazy initial state** — `useState(() => expensiveCalc())` corre solo en el mount.
- **Inmutabilidad** — nunca `push`, siempre spread.
- **`key` prop** — qué es, por qué importa, por qué `index` casi siempre es un bug.
- **Reglas de hooks** — top-level, mismo orden en cada render.

## Pre-requisitos

- Epic 01 completo.

## Tickets

### 02.1 — Form controlado

En `<TransactionForm>`, un `useState` por cada input:

```ts
const [amount, setAmount] = useState('');
const [description, setDescription] = useState('');
// etc.
```

**Concepto clave: controlled input.** El input es "controlado" porque su `value={amount}` viene del state, y `onChange={e => setAmount(e.target.value)}` lo actualiza. React es la fuente de verdad, no el DOM.

(Alternativa: **uncontrolled input** con `ref` — lo vemos en Epic 07.)

### 02.2 — Lista de transacciones como state en `<App />`

```ts
const [transactions, setTransactions] = useState<Transaction[]>([]);
```

Borra el array `HARDCODED`. Empieza vacío.

**Concepto clave:** `useState<T>` — el generic le dice a TS qué contiene el state. Sin el generic, TS lo inferiría como `never[]` (lista vacía sin tipo) y no podrías agregar nada.

### 02.3 — Handler `onAdd` desde `<App />` hacia `<TransactionForm>`

`<App />` define `handleAdd(t: Transaction)` y lo pasa como prop al form. El form lo llama en `onSubmit`.

```ts
function handleAdd(t: Transaction) {
  setTransactions(prev => [...prev, t]);
}
```

**Concepto clave: functional updater.** Usar `prev =>` en lugar de `setTransactions([...transactions, t])` porque:

1. Si llamas `setTransactions` 2 veces en el mismo render, el segundo no ve el primero a menos que uses functional updater.
2. Evita capturar `transactions` stale en closures.

**Regla de pulgar:** si el nuevo valor depende del anterior, usa functional updater siempre.

### 02.4 — `key` prop en la lista

En `<TransactionList>`, al mapear:

```tsx
{transactions.map(t => <TransactionItem key={t.id} transaction={t} />)}
```

**Concepto clave:** React usa `key` para identificar qué items cambiaron entre renders. Sin key estable:

- React reusa componentes mal → state interno se mezcla entre items.
- Index como key es bug clásico: si insertas al inicio, todos los indexes se corren, todos los items "cambian" para React.

**Regla:** `key` debe ser **estable, único, y no depender del render**. Usa el `id` real.

### 02.5 — Generar `id` y `date` en el handler

El form no debe generar el `id`. El handler en `<App />` sí:

```ts
const t: Transaction = {
  id: crypto.randomUUID(),
  amount: parseInt(amountStr, 10),
  description,
  category,
  date: new Date().toISOString(),
};
```

### 02.6 — Limpiar form después de submit

Después de `handleAdd(t)`, resetear los `useState` del form a `''`.

## Definition of Done

- [ ] Agregas una transacción y aparece en la lista
- [ ] Form se limpia después de submit
- [ ] `key={t.id}` en la lista (no `index`)
- [ ] No usaste `push` ni mutaste nada
- [ ] TS sin errores ni warnings

## Interview signal

- ¿Por qué `setState` es "asíncrono"? (No es asíncrono en el sentido de Promise — es batched. React puede agrupar varios setState en un solo render. El valor nuevo no está disponible en la siguiente línea.)
- ¿Cuándo usar functional updater? (Siempre que el nuevo valor dependa del previo. Resuelve closures stale y batching.)
- ¿Por qué no mutar el array? (React compara por referencia. Si mutas y haces `setX(arr)`, React ve la misma ref y no re-renderea.)
- ¿Por qué `index` como `key` es bug? (Si insertas/borras al inicio o medio, los indexes se corren — React asume que el item en index 0 es el mismo, mezcla state interno, anima mal, etc.)
- **Reglas de hooks:** ¿por qué no puedes llamar `useState` dentro de un `if`? (React identifica hooks por **orden de llamada**, no por nombre. Si el orden cambia entre renders, todo se rompe.)

## Trampas comunes

- `push` o `transactions[0] = x` en lugar de spread → mutación, no re-render.
- `useState(getInitial())` cuando `getInitial()` es caro → corre en cada render. Usa `useState(() => getInitial())` (lazy).
- `<input value={x} />` **sin** `onChange` → input read-only y warning en consola.
- `<input defaultValue={x} />` cuando querías controlled → uncontrolled accidental.
- `key={index}` por flojera.
- `useState` dentro de un `if`, loop, o callback → rompe reglas de hooks.
- Hacer el id en el form en lugar de en `<App />` (el form no debería saber generar ids — single responsibility).
