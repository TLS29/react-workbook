# Epic 00 — Setup

## Goal

Tener un proyecto **Vite + React + TS** corriendo en `localhost`, con un "Hello world" en `<App />`. Sin más.

## Conceptos cubiertos

- **Vite vs CRA** — por qué Vite ganó (ESM nativo, esbuild para dev, Rollup para prod, HMR rápido).
- **`tsconfig` para React** — qué hacen `jsx: "react-jsx"`, `strict: true`, `moduleResolution`.
- **Estructura mínima** de un proyecto React+TS (entry point, root render, JSX transform).
- **HMR** (Hot Module Replacement) vs live reload.

## Pre-requisitos

- pnpm instalado (`pnpm -v` responde).
- Node 18+.

## Tickets

### 00.1 — Scaffold con Vite

⚠️ El folder `react-typescript-workbook/` **ya existe** (contiene este workbook). Vite's `create` quiere crear su propio folder con su `README.md`. Scafoldeamos en un folder temporal y movemos los archivos sin pisar nuestro README:

```
cd ~/Documents/practicas/
pnpm create vite@latest .scaffold-tmp --template react-ts
cd .scaffold-tmp
rm README.md                                # nuestro workbook ya tiene README
shopt -s dotglob                            # incluir dotfiles (.gitignore) al mover
mv * ../react-typescript-workbook/
cd ..
rmdir .scaffold-tmp
cd react-typescript-workbook
pnpm install
```

Verifica con `ls -la` que ahora tienes `package.json`, `vite.config.ts`, `tsconfig.json`, `src/`, `index.html`, `.gitignore`, y **además** `README.md` (el del workbook) + `epics/`.

**Concepto clave:** el template `react-ts` ya viene con `tsconfig` en strict, JSX nuevo (`react-jsx` — no necesitas `import React from 'react'` en cada archivo), y un `<App />` de ejemplo.

### 00.2 — Limpiar boilerplate

Borrar:
- `src/App.css`
- el contador de ejemplo dentro de `<App />`
- `src/assets/react.svg`
- `index.css` (déjalo vacío o bórralo y quita el import en `main.tsx`)

`<App />` queda con solo `<h1>Expense Tracker</h1>`.

### 00.3 — Verificar `pnpm dev`

```
pnpm dev
```

- `localhost:5173` muestra el `<h1>`.
- Cambia el texto del `<h1>` y guarda. Debe actualizarse sin recargar la página (HMR).

### 00.4 — Inspeccionar `tsconfig.json`

Lee `tsconfig.json` y `tsconfig.node.json`. Identifica:
- `"strict": true`
- `"jsx": "react-jsx"`
- `"moduleResolution": "bundler"`

No edites nada. Solo entiende qué hace cada uno (Claude puede explicarte si dudas).

### 00.5 — Commit inicial

```
git init
git add .
git commit -m "epic 00: setup"
```

`.gitignore` ya lo crea Vite.

## Definition of Done

- [ ] `pnpm dev` levanta en `localhost:5173`
- [ ] `<h1>Expense Tracker</h1>` se muestra
- [ ] HMR funciona (cambias texto, no recarga la página)
- [ ] Boilerplate borrado (sin contador, sin svg, sin css innecesario)
- [ ] Commit inicial hecho

## Interview signal

- ¿Por qué Vite y no CRA? (ESM nativo en dev, esbuild es ~10-100x más rápido que webpack para transformar, HMR sub-segundo, CRA está deprecated).
- ¿Qué hace `"jsx": "react-jsx"` en tsconfig? (transformación moderna que importa el JSX runtime automáticamente, no necesitas `import React`).
- ¿Qué es HMR y en qué difiere de live reload? (HMR reemplaza solo el módulo cambiado, preserva el state de la app. Live reload recarga toda la página, pierdes state).
- ¿Qué hace `"strict": true`? (Activa `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, etc. — sin esto TS es básicamente JS con tipos opcionales).

## Trampas comunes

- Usar `npm` o `npx` por costumbre — siempre `pnpm` en este repo.
- Saltarse leer `tsconfig.json` — entender qué hay ahí ahorra horas debugging después.
- Modificar el template sin verificar que el dev server seguía vivo — corre `pnpm dev` antes y déjalo en watch.
