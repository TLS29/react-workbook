# Epic 07 — Refs (useRef)

## Goal

Enfocar el input de monto al cargar y después de cada submit. Usar `useRef` también para mantener un valor mutable que **no** dispara renders (contador de renders para sentir la diferencia).

## Conceptos cubiertos

- **`useRef`** — dos usos distintos: (1) referencia a un nodo DOM, (2) "instancia mutable" tipo `let` que sobrevive renders.
- **`ref.current = x` NO dispara render.** Esta es la diferencia esencial con `useState`.
- **Cuándo `useRef` vs `useState`.**
- **`forwardRef`** — pasar un ref desde el padre a un componente hijo (mención + cuándo lo necesitarías).
- **Controlled vs uncontrolled inputs revisited** — ref es el camino "uncontrolled".

## Pre-requisitos

- Epic 06 completo.

## Tickets

### 07.1 — Ref al input de amount, focus en mount

En `<TransactionForm>`:

```ts
const amountInputRef = useRef<HTMLInputElement>(null);

useEffect(() => {
  amountInputRef.current?.focus();
}, []);

return <input ref={amountInputRef} value={amount} onChange={...} />;
```

**Concepto clave:**
- `useRef<HTMLInputElement>(null)` — el generic dice qué tipo va a tener `.current`.
- `(null)` como initial — antes del mount no hay DOM, así que es `null`. Después del primer render, React asigna el nodo.
- `amountInputRef.current?.focus()` — optional chaining porque TS sabe que **puede** ser null.

### 07.2 — Focus después de cada submit

Después de despachar `ADD` y limpiar el form, llama `amountInputRef.current?.focus()`. Probablemente directamente en el handler de submit (no necesitas effect — es respuesta a un evento).

### 07.3 — `useRef` como valor mutable (sin DOM)

Ejercicio: cuenta cuántas veces se ha rendereado un componente, sin causar re-renders extra.

```ts
const renderCount = useRef(0);
renderCount.current += 1;
console.log('renders:', renderCount.current);
```

**Concepto clave:** mutar `ref.current` es legal y **no causa render**. Si esto fuera `useState`, harías loop infinito.

Compara con la versión rota:

```ts
const [renderCount, setRenderCount] = useState(0);
setRenderCount(renderCount + 1); // ❌ loop infinito
```

### 07.4 — (Mención) `forwardRef` — cuándo lo necesitas

Si quieres pasar un ref a un componente que tú escribiste (no a un DOM tag):

```tsx
const Input = forwardRef<HTMLInputElement, InputProps>((props, ref) => (
  <input ref={ref} {...props} />
));
```

**Cuándo:** quieres que el padre pueda enfocar/medir/leer un input que vive dentro de un componente custom. En React 19+ ya no es necesario (ref se pasa como prop normal). En React 18 sí.

Tu form actual probablemente no lo necesita. Si extraes el input a `<AmountInput />`, ahí sí.

## Definition of Done

- [ ] Input de amount se enfoca al cargar la página
- [ ] Input se vuelve a enfocar después de submit
- [ ] Tienes un counter de renders con `useRef` (puedes borrarlo al final, era ejercicio)
- [ ] Sabes la diferencia conceptual entre `useState` y `useRef`

## Interview signal

- **¿`useState` vs `useRef` — cuándo cada uno?**
  - `useState`: el valor afecta el render (UI lo muestra, lógica de render lo lee).
  - `useRef`: el valor NO afecta el render (DOM node, timer id, valor que necesitas entre renders pero no para mostrar).
- **¿Por qué mutar `ref.current` no dispara render?** Porque React no "observa" el ref. Es solo un objeto `{current: X}` que React te guarda. `useState` sí está conectado al ciclo de render.
- **¿Cuándo `forwardRef`?** Cuando un componente custom necesita exponer su DOM interno al padre (focus, scroll, mediciones). En React 19+, `ref` es prop normal — no necesitas `forwardRef`.
- **¿Leer `ref.current` durante render es seguro?** Tricky. En commits anteriores puede ser stale. Regla: lee refs en **event handlers** o dentro de `useEffect`, no durante render.

## Trampas comunes

- **Olvidar `null` en el initial value** (`useRef<HTMLInputElement>()`) — TS se queja porque el tipo no incluye `undefined`.
- **Usar `useRef` para state que se muestra en UI** — mutas pero el UI no se actualiza, parece "bug fantasma".
- **Asumir que `ref.current` está disponible en el primer render** — no lo está. React lo asigna **después** del render, antes del paint. Por eso `useEffect` es el lugar correcto para leerlo en mount.
- **Olvidar limpiar refs de timers en `useEffect` cleanup** — el ref guarda el id; el cleanup tiene que llamar `clearInterval(timerRef.current)`.
- **Asignar a `ref.current` durante el render** (no en effect/handler) — funciona pero contamina renders concurrentes en React 18+.
