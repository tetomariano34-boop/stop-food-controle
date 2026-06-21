# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Stop Food Controle** is a food service stock management system for a Brazilian restaurant group. The entire application lives in a single self-contained HTML file: `StopFoodControle (12).html`.

The app is written in Portuguese (pt-BR) and manages stock across five kitchen operations: `JACA BURGUER`, `FORNITO`, `LÉVI`, `COZINHA MASTER`, and `CREMI SOBREMESAS`.

## No Build Step

There is no build system, no `package.json`, no `node_modules`. React 19 is bundled inline inside the HTML file itself (around line 183). To run the app, simply open the HTML file in a browser. To develop, edit the file directly.

## Architecture

The app is a single-page React 19 application. Navigation is controlled by a `page` state string in the root `App` component. Each page string maps to a full-screen React component rendered conditionally.

### Page Router (lines ~7057–7070)

```
"dashboard"     → Dashboard
"estoque-atual" → EstoqueAtual
"products"      → Products
"contagem"      → ContagemEstoque
"saida"         → SaidaEstoque
"entry"         → StockEntry
"losses"        → Losses
"ctrl-compras"  → ControlCompras
"bebidas"       → BebidasModule
"reports"       → Reports
"alerts"        → Alerts
"kitchen-inv"   → StockCount
"settings"      → SettingsPage  (owner role only)
"requests"      → (inline in Layout)
```

### Global State (`stockState`)

All application data lives in one React state object managed by the `App` component and passed down as props. The shape is:

```js
{
  products:     [],   // product catalog
  central:      {},   // { [productId]: quantity } — central warehouse
  kitchen:      {},   // { [operationName]: { [productId]: quantity } }
  entries:      [],   // stock entry/receiving records
  losses:       [],   // loss records
  requests:     [],   // inter-kitchen stock requests
  barris:       [],   // beverage barrel records
  bebidas:      [],   // beverage records
  bna:          {},   // beverage stock (not assigned)
  countHistory: [],   // periodic stock count snapshots
}
```

`stockHelpers` is a derived object computed in `App` with four functions:
- `getTotalStock(id)` — central + all kitchens
- `getCentralStock(id)` — central warehouse only
- `getKitchenStock(id)` — all kitchens summed
- `getKitchenByOp(id, op)` — single kitchen/operation

### Persistence

Every `stockState` change auto-saves to `localStorage` key `stopfood_v1` via a `useEffect`. Additional storage keys:

| Key | Purpose |
|-----|---------|
| `stopfood_v1` | Main data store |
| `stopfood_user` | Current logged-in user (JSON) |
| `stopfood_firebase` | Firebase Realtime DB config `{url}` |
| `stopfood_backup_YYYY-MM-DD` | Daily backup (7 days retained) |
| `stopfood_backup_day` | Tracks when last backup was made |

Optional Firebase Realtime Database sync: when configured in Settings, every save PUTs the full state to `{firebaseUrl}/stopfood.json`. A polling script at the bottom of the file (after line 7160) pulls remote state on load.

### User Roles

Users are hardcoded in the `USERS` array (line ~379). Roles gate UI features:

| Role | Access |
|------|--------|
| `owner` | Everything, including stock values, financial data, Settings page |
| `manager` | Most operations, no financial values |
| `stockkeeper` | Stock operations (entries, losses, contagem, saida) |
| `beverage` | Beverages module only |

Role checks throughout the codebase use patterns like `user.role === "owner"` or `isOwner` / `isManager` / `isStockkeeper` local variables.

### Theme

A global `T` object (line ~800) holds all color tokens for the dark theme. Primary accent is amber `#f59e0b`. Do not use hardcoded color values — reference `T.*` tokens.

### Product Data Model

Each product in `products[]` has fields including: `id`, `name`, `category`, `unit`, `minStock`, `supplier`, `kitchens` (array of operation names), `cost`, `active`, `expiryDate`, `produzido` (boolean — indicates if it's a prepared/produced item), and `kitchenMinStock` (per-kitchen minimum).

Valid units: `un`, `kg`, `lt`, `cx`, `fardo`, `pct`, `g`, `ml`, `dz`.

### File Layout (approximate line ranges)

- `1–180`: HTML boilerplate, CSS styles, mobile responsive overrides
- `183–281`: Bundled React 19 + ReactDOM (minified)
- `282–379`: SVG icon registry (`SVGS`), utility functions
- `379–610`: Static seed data — `USERS`, `OPERATIONS`, `CATEGORIES`, `INITIAL_PRODUCTS`, `SUPPLIERS`
- `611–780`: Shared UI components (`Btn`, `Modal`, `Section`, `Metric`, etc.)
- `781–990`: Data utilities (`stockStatus`, `statusMap`, `T` theme tokens, `todayBrasilia`, `loadState`)
- `990–3920`: Feature page components (one per page)
- `3920–6850`: Additional modules (`BebidasModule`, `Reports`, `SettingsPage`, `StockCount`, etc.)
- `6855–7090`: Root `App` component
- `7090–7219`: Bootstrap/init scripts (seed injection, Firebase polling, service worker stub)

## Key Conventions

- The app is entirely in Portuguese. All user-facing text, variable names for domain concepts, and comments should be in pt-BR.
- `setStockState` is always called with a full new state object via spread: `setStockState(prev => ({ ...prev, products: [...] }))`.
- Expiry dates are stored as `DD/MM/YYYY` strings and must be converted to ISO format (`YYYY-MM-DD`) for `Date` comparisons.
- The `todayBrasilia()` helper returns today's date adjusted to Brazil's timezone (BRT = UTC-3) as `YYYY-MM-DD`.
- Stock values (financial) are only shown when `user.role === "owner"`.
- The `INITIAL_PRODUCTS` array acts as the default seed; on load, saved products are merged with it (saved data wins) and any new products in `INITIAL_PRODUCTS` not yet in storage are appended.
