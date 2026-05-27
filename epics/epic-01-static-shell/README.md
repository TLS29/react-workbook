# Epic 01 — Static shell (componentes, props, tipos)

## Goal

Renderizar el UI completo del expense tracker con **datos hardcoded**. Sin state, sin event handlers, sin lógica. Solo componentes que reciben props y muestran JSX.

## Conceptos cubiertos

- **Function components** — la única forma moderna de escribir componentes.
- **JSX** — qué es realmente (azúcar para `React.createElement`).
- **Props** y cómo tiparlas con `interface` o `type`.
- **`interface` vs `type`** — cuándo cada uno.
- **`children` prop** — composición.
- **Composition > configuration** — pasar JSX por props es válido.
- **Convención de naming** — PascalCase para componentes, camelCase para props.

## Pre-requisitos

- Epic 00 completo.

## Tickets

### 01.1 — Definir el tipo `Transaction`

Crea `src/types.ts` con el tipo de una transacción:

```ts
export type Category = 'food' | 'transport' | 'entertainment' | 'bills' | 'other';

export type Transaction = {
  id: string;
  amount: number;        // en centavos para evitar floats — guardamos 1050 = $10.50
  description: string;
  category: Category;
  date: string;          // ISO string por ahora; cambia a Date si quieres practicar
};
```

**Concepto clave:** `Category` es un **union type** literal — TS te limita a esos valores exactos. Mejor que `string` porque el compiler te avisa si escribes mal una categoría.

### 01.2 — Componente `<TransactionItem>`

`src/components/TransactionItem.tsx`. Recibe `transaction: Transaction` por prop y muestra los campos en un `<li>` o `<div>`.

```ts
type TransactionItemProps = {
  transaction: Transaction;
};

export function TransactionItem({ transaction }: TransactionItemProps) {
  // ...
}
```

**Concepto clave:** **destructuring** en los props para no escribir `props.transaction.amount` cada vez.

### 01.3 — Componente `<TransactionList>`

Recibe `transactions: Transaction[]` y mapea a `<TransactionItem>`.

```ts
type TransactionListProps = {
  transactions: Transaction[];
};
```

Por ahora **no te preocupes por el `key` prop** — lo vemos en Epic 02. (Vite/React te va a tirar warning. Está bien, lo arreglamos a propósito en la siguiente épica para que entiendas por qué.)

### 01.4 — Componente `<TransactionForm>` (visual, sin lógica)

Form con inputs para `amount`, `description`, `category`, `date`, y un botón "Add". **Sin `onSubmit`, sin `onChange`** — solo el JSX visual. Lo conectamos en Epic 02.

### 01.5 — Componer en `<App />`

```ts
const HARDCODED: Transaction[] = [
  { id: '1', amount: 1050, description: 'Coffee', category: 'food', date: '2026-05-27' },
  // 2-3 más
];

export function App() {
  return (
    <main>
      <h1>Expense Tracker</h1>
      <TransactionForm />
      <TransactionList transactions={HARDCODED} />
    </main>
  );
}
```

## Definition of Done

- [ ] `pnpm dev` muestra 3 transacciones hardcoded
- [ ] Form visible (no funciona, está bien)
- [ ] Sin `any` en ningún archivo
- [ ] Sin `useState`, sin `useEffect`, sin handlers
- [ ] Estructura `src/components/`, `src/types.ts`, `src/App.tsx`

## Interview signal

- ¿Qué es JSX realmente? (Azúcar sintáctico para `React.createElement(tag, props, ...children)`. Babel/SWC lo transforma.)
- ¿`interface` vs `type` para props? (Casi intercambiables. `type` es más flexible — soporta unions, intersections, mapped types. `interface` permite "declaration merging" — útil para extender libs externas. Para props del día a día: cualquiera.)
- ¿Cuándo `children` vs prop nombrada? (`children` cuando es contenido "envuelto"; prop nombrada cuando hay varios slots: `<Layout header={...} sidebar={...} />`.)
- ¿Por qué PascalCase para componentes? (React distingue componentes de DOM tags por el case — `<div>` es DOM, `<Div>` es componente.)

## Trampas comunes

- Usar `any` por flojera al tipar props — pierdes todo el valor de TS.
- Mezclar `export default` y `export named`. Decide uno (recomendado: **named exports** — mejor para refactor, IDE autocomplete, y evita typos en el nombre).
- `<button>` sin `type="button"` dentro de un form → submitea el form al click. Trampa clásica.
- Hardcodear data inline en JSX cuando ya tienes un array constante arriba — extrae siempre.
