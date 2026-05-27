# Epic 06 — Side effects (useEffect)

## Goal

Persistir transacciones en `localStorage`. Cargarlas al iniciar la app. Entender el modelo mental real de `useEffect`: **sincronización con el mundo exterior**, no "ejecutar después de render".

## Conceptos cubiertos

- **`useEffect`** — sincronizar React con sistemas externos (DOM nativo, APIs, timers, subscriptions).
- **Dep array** — `[]` vs `[x]` vs omitido. Qué dispara qué.
- **Cleanup function** — el `return () => {...}`. Cuándo se ejecuta. Por qué importa.
- **Strict mode double-render** — por qué tu effect corre 2x en dev y por qué eso es bueno.
- **Lazy initial state** en `useReducer` para cargar de localStorage en el primer render.
- **El antipattern "useEffect para derived data"** — si lo puedes hacer con `useMemo`, no uses `useEffect`.

## Pre-requisitos

- Epic 05 completo.

## Tickets

### 06.1 — Guardar en localStorage en cada cambio

Dentro de `<TransactionsProvider>`:

```ts
useEffect(() => {
  localStorage.setItem('transactions', JSON.stringify(transactions));
}, [transactions]);
```

**Concepto clave: el dep array.**
- `[]` → corre solo después del mount (y cleanup en unmount).
- `[transactions]` → corre después del mount Y cada vez que `transactions` cambia (por referencia).
- (sin dep array) → corre después de cada render. **Casi siempre bug.**

### 06.2 — Cargar de localStorage al inicio (lazy initial state)

```ts
const [transactions, dispatch] = useReducer(
  transactionsReducer,
  null,
  () => {
    const raw = localStorage.getItem('transactions');
    if (!raw) return [];
    try { return JSON.parse(raw) as Transaction[]; }
    catch { return []; }
  }
);
```

**Concepto clave: tres argumentos de `useReducer`.** `(reducer, initialArg, init?)`. Si pasas la función `init`, recibe `initialArg` y devuelve el state inicial. **Solo corre una vez** (en el mount).

¿Por qué no `useEffect` para cargar de localStorage al mount? Funcionaría, pero:
- Primer render es con `[]`, segundo con los datos cargados → "flash" de UI vacía.
- Más código.

### 06.3 — Strict mode double-render

Abre `main.tsx`. Verás `<StrictMode>` envolviendo `<App />`. Esto causa que en **dev** cada componente renderee 2x al mount y cada effect corra 2x (mount → cleanup → mount). Es **intencional**.

**Por qué:** te obliga a escribir effects **idempotentes** (que aguanten ejecutarse dos veces sin romper). En React 18+ con Suspense/Offscreen, componentes pueden remontarse — strict mode simula eso en dev.

Comprueba: agrega `console.log('mount')` en un `useEffect(() => { ... }, [])`. Verás dos logs.

### 06.4 — Effect con cleanup (ejercicio)

Agrega un effect con cleanup en un componente cualquiera para sentir la mecánica:

```ts
useEffect(() => {
  console.log('subscribed');
  return () => console.log('cleaned up');
}, []);
```

Observa el orden en strict mode: `subscribed` → `cleaned up` → `subscribed`.

**Cuándo necesitas cleanup:**
- Timers (`setInterval`, `setTimeout`) → `clearInterval` / `clearTimeout`.
- Subscriptions (`addEventListener`, websockets) → `removeEventListener`, `socket.close()`.
- Async requests → cancel via `AbortController`.

Si tu effect no abre nada que necesite cerrarse, no necesitas cleanup.

### 06.5 — (Mención) Race conditions con async

Cuando tengas fetches en futuras apps:

```ts
useEffect(() => {
  let cancelled = false;
  fetch(url).then(r => r.json()).then(data => {
    if (!cancelled) setData(data);
  });
  return () => { cancelled = true; };
}, [url]);
```

Sin el `cancelled`, si `url` cambia rápido, llegan respuestas en desorden → bug. (No aplica a esta app pero memorízalo.)

## Definition of Done

- [ ] Refresh preserva las transacciones
- [ ] `localStorage` se actualiza al agregar/eliminar
- [ ] Entiendes por qué tu effect corre 2x en dev (y por qué eso es bueno)
- [ ] Sabes la diferencia entre `[]`, `[x]`, y omitir el dep array

## Interview signal

- **¿Cuándo `useEffect`?** Sincronizar React con algo externo: DOM (focus, scroll), browser APIs (localStorage, document.title), red (fetch), timers, subscriptions. **Nunca** para derived data (eso es `useMemo`).
- **¿Cuándo cleanup?** Cuando el effect crea algo que sobrevive (timer, listener, subscription, request). Cleanup lo cierra.
- **¿Qué pasa si omites el dep array?** Effect corre después de **cada** render. Si el effect hace `setState`, loop infinito.
- **¿Por qué strict mode duplica effects?** Para forzar que escribas effects idempotentes. Detecta side effects que no soportan re-mount.
- **¿`useEffect` corre antes o después del paint?** Después (asíncrono respecto al browser paint). Si necesitas correr antes del paint (mediciones DOM), usa `useLayoutEffect` — bloquea el paint.

## Trampas comunes

- **Olvidar el dep array** → corre cada render → si llama `setState`, loop infinito.
- **Dep array vacío cuando deberías incluir algo** → effect usa valor stale (closure).
  - El plugin `react-hooks/exhaustive-deps` te avisa. **Hazle caso.**
- **Cleanup faltante con timer/listener** → memory leak, listeners duplicados.
- **`useEffect` para datos derivables** (calcular total → setear en state via effect) — antipattern. `useMemo`.
- **`async` directo en useEffect**: `useEffect(async () => ...)` — error de TS/runtime. La función del effect no puede ser async; declara una función async dentro y llámala.
- **`JSON.parse` sin try/catch** — si localStorage tiene basura (de versiones viejas), crash al cargar.
