# Epic 09 — Custom hook (generics)

## Goal

Extraer la lógica de "leer/escribir un valor tipado en localStorage" a un **custom hook reusable** `useLocalStorage<T>`. Refactorizar el provider para usarlo. Aprender el patrón de custom hooks y cómo se aplican generics de TS.

## Conceptos cubiertos

- **Custom hook** — cualquier función que llama a otros hooks. Sigue las mismas reglas que los hooks built-in.
- **Convención `use*`** — más que estilo: el linter de React (`react-hooks` rules) la usa para detectar reglas violadas.
- **Generics en TS** — `<T>` para funciones/hooks que trabajan con "cualquier tipo, decidido en cada uso".
- **Hook composition** — un custom hook puede usar `useState`, `useEffect`, `useRef`, etc. internamente. Es solo una función.
- **API design de un hook** — ¿qué devuelves? tuple `[value, setValue]` (como `useState`), objeto, función, etc.

## Pre-requisitos

- Epic 08 completo.

## Tickets

### 09.1 — Extraer `useLocalStorage<T>`

`src/hooks/use-local-storage.ts`:

```ts
export function useLocalStorage<T>(key: string, initial: T): [T, (value: T) => void] {
  const [value, setValue] = useState<T>(() => {
    const raw = localStorage.getItem(key);
    if (!raw) return initial;
    try { return JSON.parse(raw) as T; }
    catch { return initial; }
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}
```

**Conceptos clave:**
- **`<T>` generic** — el tipo lo decide quien llama al hook. `useLocalStorage<Transaction[]>('transactions', [])` infiere `T = Transaction[]`.
- **Lazy initial state** — `useState(() => ...)` para no leer localStorage en cada render.
- **API estilo `useState`** — devuelve tuple `[value, setValue]`. Familiar para cualquiera que conoce React.
- **Naming `use*`** — sin el prefijo, el ESLint plugin no aplica reglas de hooks → bugs silenciosos.

### 09.2 — Refactorizar el provider para usar el hook

En `<TransactionsProvider>`, reemplaza el `useReducer + useEffect` por una combinación que use el hook nuevo. Una opción:

```ts
const [transactions, setTransactions] = useLocalStorage<Transaction[]>('transactions', []);

const dispatch = useCallback((action: Action) => {
  setTransactions(transactionsReducer(transactions, action));
}, [transactions, setTransactions]);
```

(O mantén el `useReducer` y solo usa `useLocalStorage` para persistencia — hay varias formas. Pruébalas y elige.)

### 09.3 — Verificar que sigue funcionando

- Refresh preserva data ✅
- Agregar/eliminar funciona ✅
- Sin warnings de hooks rules ✅

### 09.4 — (Opcional) Otro custom hook: `useDebouncedValue<T>`

Útil para inputs de búsqueda. Devuelve `value` con delay:

```ts
export function useDebouncedValue<T>(value: T, delayMs: number): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delayMs);
    return () => clearTimeout(id);
  }, [value, delayMs);

  return debounced;
}
```

Aplícalo a un input de "search description" si quieres agregar esa feature.

**Concepto clave:** **cleanup en cada cambio de deps**. Cada keystroke cancela el timer anterior — solo el último sobrevive.

### 09.5 — Cerrar el workbook

Reflexión final (responde mentalmente o escribe en `NOTES.md`):

- ¿Qué hook se te hace más confuso aún? Vuelve a su épica.
- ¿Podrías rebuildear esta app desde cero sin mirar?
- ¿Qué pregunta de entrevista te sentirías más débil contestando hoy?

## Definition of Done

- [ ] `useLocalStorage<T>` tipado con generic, en `src/hooks/`
- [ ] Provider usa el hook (o equivalente) para persistencia
- [ ] Naming sigue `use*` convention
- [ ] Sin warnings de `react-hooks/exhaustive-deps`
- [ ] App funciona end-to-end como en Epic 08

## Interview signal

- **¿Qué hace que algo sea un "custom hook"?**
  Una función que (a) llama a otros hooks y (b) sigue convención `use*`. Eso es todo. No hay "registro" — son funciones normales.
- **¿Por qué la convención `use*` importa?**
  El plugin ESLint `react-hooks/rules-of-hooks` aplica las reglas (no llamar en condicionales, mismo orden) **solo a funciones que empiezan con `use`**. Sin el prefijo, no te avisa de violaciones.
- **¿Cuándo extraer un custom hook?**
  - Lógica de hooks que se repite en 2+ componentes.
  - Lógica compleja que merece nombre y test propio.
  - Encapsular subscription/cleanup pattern.
- **¿Cuándo generics agregan valor?**
  Cuando el hook/función trabaja con un tipo decidido por el caller. Sin generic, tendrías `any` o sobrecargas manuales.
- **¿Un custom hook puede recibir/devolver lo que sea?**
  Sí — son funciones normales. Pero convención común: devolver tuple si es "state-like" (como `useState`), o objeto si hay varios valores nombrados.

## Trampas comunes

- **Olvidar el prefijo `use`** → ESLint no aplica rules of hooks → puedes llamarlo en condicionales y nada te avisa → bugs raros.
- **No lazy initial** → leer localStorage en cada render → lento + posible cuelgue.
- **No try/catch en `JSON.parse`** → un valor corrupto en localStorage crashea el mount.
- **Dep array que olvida `key`** — si quien usa el hook cambia el key dinámicamente, el effect no reacciona.
- **Devolver objeto nuevo cada render sin memoizar** — si el consumer lo pone en deps de otro hook, dispara loops.
- **Custom hook con side effects implícitos en el setter** (ej. `setValue` también navega) → confunde al consumer. Mantén el hook predecible.
