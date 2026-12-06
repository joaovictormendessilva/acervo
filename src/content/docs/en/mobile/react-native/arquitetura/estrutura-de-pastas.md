---
title: Folder structure
description: Folder organization pattern for Expo apps with Expo Router.
tecnologia: expo-router
versao_testada: Expo SDK 58 · expo-router 58
atualizado_em: 2026-12-06
fontes:
  - https://docs.expo.dev/router/basics/core-concepts/
sidebar:
  order: 1
---

## What it is

The folder pattern I use in my Expo projects. The main rule: **`src/app/` only holds routes**, and everything else lives in `src/shared/`, split by kind of code.

```
src/
├── app/
│   ├── _layout.tsx
│   ├── index.tsx
│   └── (tabs)/
│       ├── _layout.tsx
│       ├── index.tsx
│       └── settings.tsx
├── shared/
│   ├── assets/
│   │   └── fonts/
│   ├── components/
│   │   └── tab-button.tsx
│   ├── constants/
│   │   ├── fonts.ts
│   │   └── routes.ts
│   └── theme/
│       └── dark-theme.ts
└── global.css
```

| Folder | What goes in it |
| --- | --- |
| `src/app/` | Screens (`index.tsx`, `settings.tsx`) and navigators (`_layout.tsx`). Nothing else. |
| `src/shared/assets/` | Fonts, images and other static files. |
| `src/shared/components/` | Reusable components. |
| `src/shared/constants/` | Fixed values: routes, font names, keys. |
| `src/shared/theme/` | Theme tokens (colors, sizes) to use outside `className`. |
| `src/global.css` | Global CSS (Tailwind/NativeWind), imported once in the root layout. |

## When to use

- In any Expo app with Expo Router, from the start of the project.
- When you want every project to follow the same organization, so you find things without thinking.

## `shared/` or `features/`?

Both folders exist together, and one doesn't replace the other. Once the app has code about its subject (products in a store, posts in a news reader), that code goes into `src/features/<feature>/`, for example `features/store/`, with the screens in `components/` and the data and rules in `model/`.

To decide, ask: **"Does this file know what a domain entity is?"**

- **No** → `shared/`. E.g. `Header`, `Button`, the theme, a date formatting function.
- **Yes, because it's about the app's subject** → `features/<feature>/`. E.g. `ProductCard`, fetching products from the API, the `Product` type.

A `shared/` file **may** depend on app infrastructure: a `Header` that uses the theme colors is still shared. What it can't do is know what a product is.

Dependencies only flow down: `app → features → shared`. `shared/` never imports anything from `features/`, and a feature doesn't import from another. The full rules are in [Architecture laws](/en/mobile/react-native/arquitetura/leis-de-arquitetura/).

## Inside a feature

A feature has only two folders:

```
src/features/store/
├── components/                  → what draws the screen
│   ├── product-list/
│   │   ├── product-list.tsx
│   │   └── product-filters.tsx
│   └── product-card.tsx
└── model/                       → the data and the rules
    ├── products/
    │   ├── product-types.ts
    │   ├── product-api.ts
    │   ├── product-api-types.ts
    │   ├── product-adapter.ts
    │   ├── product-service.ts
    │   └── use-product-list.ts
    └── orders/
        └── order-types.ts
```

- **`components/`** has one folder per screen. A component used by more than one screen stays loose (`product-card.tsx`).
- **`model/`** has one folder per subject. Everything about products is in `products/`: types, API call, conversion, service and hooks. Whoever looks for "everything about products" opens one folder.
- **The layer is in the file suffix**, not in a folder: `-api`, `-adapter`, `-service`, `use-`. Folders like `hooks/` and `services/` at the feature root would mix the subjects again.
- **The subject folder exists from the first file**, like `orders/` above. That way no file moves when its subject grows.

## When to create a subfolder

Outside `model/`, create a subfolder **only when it will group more than one file**. A single file stays loose, and its name already says what it is:

- `product-list/` is a folder because the screen has two files.
- `product-card.tsx` stays loose because it's a single file. A folder with one file adds one more level to navigate with no gain.
- When a one-file screen gets its second file, that's when it's worth creating the folder and moving both into it.

## Data folders in `shared/`

Whatever fetches and keeps data without knowing the domain also lives in `shared/`, each in its own folder:

```
src/shared/
├── api/              → api-client.ts: the HTTP client (only in apps with a server)
├── db/               → the local database client and the migrations (only in apps with a database)
└── react-query/      → query-client.ts: the query cache (every app)
```

`api/` and `db/` are ways to fetch the data, and each app has the one it needs. `react-query/` exists in both cases, because the `QueryClient` doesn't know where the data comes from.

## Step by step

### 1. Routes live in `src/app/`

Expo Router uses `src/app/` when the folder exists. The docs say this folder is **exclusively for routes**: every file there with an `export default` becomes a screen with its own URL.

### 2. `@/` alias pointing to `src/`

```json title="tsconfig.json"
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true,
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

This way every import of shared code looks the same, no matter where it's made from:

```tsx title="src/app/(tabs)/_layout.tsx"
import { TabButton } from "@/shared/components/tab-button";
import { routes } from "@/shared/constants/routes";
```

### 3. Assets through the alias too

```tsx title="src/app/_layout.tsx"
import { useFonts } from "expo-font";
import { Stack } from "expo-router";

export default function RootLayout() {
  const [loaded] = useFonts({
    "Inter-Regular": require("@/shared/assets/fonts/inter/Inter_18pt-Regular.ttf"),
  });

  if (!loaded) {
    return null;
  }

  return <Stack />;
}
```

### 4. Naming conventions

- **Files and folders in kebab-case**: `tab-button.tsx`, `dark-theme.ts`. This avoids problems with case-insensitive file systems (Windows and macOS), where renaming `TabButton.tsx` to `tabButton.tsx` isn't picked up by git.
- **Components with named exports**: `export function TabButton()`. `export default` is only for screens in `src/app/`, because Expo Router requires it.
- **`function` for components, `const` for everything else**: components and screens are declared with `function`, and everything else (hooks, services, adapters, helpers and handlers inside components) uses `const` with an arrow function. That way you can tell at a glance whether something renders. Since `const` isn't hoisted, it has to be declared before the code that uses it when the file loads. That's why the object grouping the functions goes at the end of the file.

```ts title="src/features/store/model/products/product-adapter.ts"
import { ProductResponse } from "./product-api-types";
import { ProductSummary } from "./product-types";

const toProductSummary = (response: ProductResponse): ProductSummary => ({
  id: response.id,
  name: response.name,
  price: response.price_in_cents / 100,
});

export const productAdapter = {
  toProductSummary,
};
```
- **Constants with `as const`**: values stay literal and TypeScript can check them (e.g. routes with `satisfies Record<string, Href>`).
- **Type names**: see [Type naming conventions](/en/mobile/react-native/arquitetura/convencoes-de-nomes-de-tipos/).

## Common pitfalls

- **Component inside `src/app/`**: Expo Router tries to treat the file as a route. A `src/app/(tabs)/components/tab-button.tsx` becomes the `/components/tab-button` route and even shows up as a screen in the tab navigator. Components go in `src/shared/components/`.
- **Moving assets without updating `require`**: `tsc` doesn't check `require` paths, so the error only shows up when Metro builds the bundle. After moving files, run `npx expo export -p android` (or open the app) to confirm.
- **Importing through `src/app/`** (`@/app/...`): a sign that there's non-route code inside the routes folder.
- **Moving folders with Metro running**: the cache may keep pointing to the old path. Restart with `npx expo start --clear`.

## What changed between versions

- **Expo Router with `src/`**: the routes directory can be `app/` at the root or `src/app/`. Recent templates already use `src/app/`.
- **2026-12-06**: a feature now has only `components/` and `model/<subject>/`, with the layer in the file suffix. Added the data folders in `shared/` (`api/`, `db/`, `react-query/`).
