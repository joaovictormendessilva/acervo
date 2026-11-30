---
title: NativeWind v5 — tokens and light/dark theme
description: How to define design tokens (colors, spacing, radius, text) and switch between light and dark themes with CSS variables in NativeWind v5.
tecnologia: nativewind
versao_testada: NativeWind 5.0.0-rc.1 · react-native-css 3.1.0-rc.1 · Tailwind CSS 4.1.12 · Expo SDK 58
atualizado_em: 2026-11-26
fontes:
  - https://www.nativewind.dev/v5/guides/themes
  - https://www.nativewind.dev/v5/core-concepts/dark-mode
  - https://www.nativewind.dev/v5/api/vars
  - https://www.nativewind.dev/v5/customization/theme
  - https://reactnative.dev/docs/appearance
  - https://docs.expo.dev/versions/v58.0.0/sdk/system-ui/
sidebar:
  order: 2
---

## What it is

A way to build the app theme where **a component uses a single class for both themes**. `bg-surface` is the same class in light and dark: what changes is the value of the `--color-surface` variable behind it.

The pieces:

- **Tokens in `global.css`** (`@theme`): declare the names (`--color-surface`, `--radius-lg`, `--text-body`) so Tailwind generates the classes.
- **A TypeScript colors file**: the source of the light and dark values. It also serves props that don't accept `className`, like an icon color.
- **NativeWind's `VariableContextProvider`**: hands the current theme's values to the app.
- **React Native's `useColorScheme`**: says which theme is active (the system's, or the one the app pinned).

The NativeWind setup is in [NativeWind v5 — installation](/en/mobile/react-native/estilizacao/nativewind-v5/).

## When to use

- When the app has light and dark themes and you want no component to have to remember dark mode.
- When the app will have a design system: semantic classes (`bg-surface`, `text-text-muted`) become the single vocabulary of the screens.

## When NOT to use

- In a single-theme app. `@theme` with the values directly is enough, no provider.
- For a one-off tweak that isn't a color (a shadow that only exists in light mode, for example). `dark:` handles it, as in [Shadow in light mode only](#shadow-in-light-mode-only).

## Variables or `dark:`?

The NativeWind docs show both paths:

| | What the component looks like | Problem |
| --- | --- | --- |
| **Theme variables** (this note) | `className="bg-surface text-text"` | Needs a provider and one line in Metro |
| **`dark:` variant** | `className="bg-white dark:bg-gray-900 text-black dark:text-white"` | Every color class appears twice. Forgetting one `dark:` breaks dark mode on that screen only |

## Step by step

### 1. The colors, in TypeScript

```ts title="src/shared/theme/colors.ts"
const light = {
  background: "#F5F6FA",
  surface: "#FFFFFF",
  text: "#1C1E26",
  "text-muted": "#646878",
  primary: "#3B5BDB",
  "on-primary": "#FFFFFF",
} as const;

export type ColorToken = keyof typeof light;

export type ThemeColors = Record<ColorToken, string>;

const dark = {
  background: "#111318",
  surface: "#1B1E26",
  text: "#ECEDF2",
  "text-muted": "#A0A4B4",
  primary: "#91A7FF",
  "on-primary": "#111318",
} as const satisfies ThemeColors;

export const colors = { light, dark } as const;

export type ColorScheme = keyof typeof colors;
```

`satisfies ThemeColors` forces dark to have exactly the light keys. A forgotten token is a `tsc` error.

### 2. The tokens in `global.css`

```css title="src/global.css"
@import "tailwindcss/theme.css" layer(theme);
@import "tailwindcss/preflight.css" layer(base);
@import "tailwindcss/utilities.css";

@import "nativewind/theme";

@theme {
  --spacing: 4px;

  --radius-md: 14px;
  --radius-lg: 20px;

  --text-body: 15px;
  --text-body--line-height: calc(22 / 15);
  --text-title: 18px;
  --text-title--line-height: calc(24 / 18);

  --color-background: #f5f6fa;
  --color-surface: #ffffff;
  --color-text: #1c1e26;
  --color-text-muted: #646878;
  --color-primary: #3b5bdb;
  --color-on-primary: #ffffff;
}

:root {
  --color-background: #f5f6fa;
  --color-surface: #ffffff;
  --color-text: #1c1e26;
  --color-text-muted: #646878;
  --color-primary: #3b5bdb;
  --color-on-primary: #ffffff;
}
```

- `@theme` generates the classes (`bg-surface`, `rounded-lg`, `text-body`). `:root` provides the initial values at runtime. The NativeWind themes guide asks for both.
- The colors here are the **light** ones and must match `colors.ts`. The provider switches to dark (step 5).
- `--spacing: 4px` makes `p-4` equal 16 px, the same on Android and iPhone.
- **The line height is a ratio** (`calc(22 / 15)`), not `22px`. The reason is in [Common pitfalls](#common-pitfalls).

### 3. Keep the variables alive in Metro

```js title="metro.config.js" ins={2-4}
const config = withNativewind(getDefaultConfig(__dirname), {
  inlineVariables: false,
});
```

By default, the NativeWind compiler **replaces a variable with its value** at build time when it has a single value. Then the provider can't switch it later. The docs suggest listing the switched variables in `inlineVariables.exclude`, but that becomes one more copy of the color names. With `false`, none is pinned.

### 4. Read the current theme

```ts title="src/shared/theme/use-app-color-scheme.ts"
import { useColorScheme } from "react-native";

import { ColorScheme } from "./colors";

export const useAppColorScheme = (): ColorScheme =>
  useColorScheme() === "dark" ? "dark" : "light";
```

React Native's `useColorScheme` returns `"light"`, `"dark"` or `null`. The hook turns `null` into light, so the rest of the app only deals with two themes. NativeWind's `useColorScheme` is deprecated in v5.

### 5. The theme provider

```tsx title="src/shared/theme/theme-provider.tsx"
import * as SystemUI from "expo-system-ui";
import { VariableContextProvider } from "nativewind";
import { PropsWithChildren, useEffect } from "react";

import { ColorScheme, colors, ThemeColors } from "./colors";
import { useAppColorScheme } from "./use-app-color-scheme";

const toCssVariables = (theme: ThemeColors) =>
  Object.fromEntries(
    Object.entries(theme).map(([token, value]) => [`--color-${token}`, value]),
  ) as Record<`--${string}`, string>;

const cssVariables: Record<ColorScheme, Record<`--${string}`, string>> = {
  light: toCssVariables(colors.light),
  dark: toCssVariables(colors.dark),
};

export function ThemeProvider({ children }: PropsWithChildren) {
  const scheme = useAppColorScheme();

  useEffect(() => {
    SystemUI.setBackgroundColorAsync(colors[scheme].background);
  }, [scheme]);

  return <VariableContextProvider value={cssVariables[scheme]}>{children}</VariableContextProvider>;
}
```

- `toCssVariables` turns `{ surface: "#FFF" }` into `{ "--color-surface": "#FFF" }`. Both objects are built once, outside the component.
- `SystemUI.setBackgroundColorAsync` paints the native window behind the app. Without it, dark mode flashes white on launch and during transitions.

### 6. Wire it in the root layout

```tsx title="src/app/_layout.tsx"
import "@/global.css";

import { Stack } from "expo-router";
import { StatusBar } from "expo-status-bar";

import { colors } from "@/shared/theme/colors";
import { ThemeProvider } from "@/shared/theme/theme-provider";
import { useAppColorScheme } from "@/shared/theme/use-app-color-scheme";

export default function RootLayout() {
  const scheme = useAppColorScheme();

  return (
    <ThemeProvider>
      <Stack
        screenOptions={{
          headerShown: false,
          contentStyle: { backgroundColor: colors[scheme].background },
        }}
      />
      <StatusBar style="auto" />
    </ThemeProvider>
  );
}
```

`contentStyle` gives each `Stack` screen an opaque background in the theme color, as the [custom tabs](/en/mobile/react-native/navegacao/expo-router-custom-tabs/) note recommends so transitions don't stutter.

`app.json` needs `"userInterfaceStyle": "automatic"` (and `expo-system-ui` installed), otherwise the app always stays light.

## Full example

A screen and an icon using the theme. The classes are the same in both themes, and the icon, which doesn't accept `className`, reads `colors.ts`:

```tsx title="src/app/index.tsx"
import { Lucide } from "@react-native-vector-icons/lucide";
import { Text, View } from "react-native";

import { colors } from "@/shared/theme/colors";
import { useAppColorScheme } from "@/shared/theme/use-app-color-scheme";

export default function Home() {
  const scheme = useAppColorScheme();

  return (
    <View className="flex-1 items-center justify-center gap-3 bg-background">
      <Lucide name="house" size={24} color={colors[scheme].primary} />
      <View className="gap-1 rounded-lg bg-surface p-4">
        <Text className="text-title text-text">Home</Text>
        <Text className="text-body text-text-muted">The same code in both themes.</Text>
      </View>
    </View>
  );
}
```

Switch the device theme with the app open: the colors change without reopening.

## Variations

### Theme pinned by the app

To let the user choose "Light" or "Dark" regardless of the device, or to test both themes without touching the system:

```tsx
import { Appearance } from "react-native";

Appearance.setColorScheme("dark");
Appearance.setColorScheme("light");
Appearance.setColorScheme("unspecified");
```

`useColorScheme` follows the pinned value, so the provider, the icons and the window background switch together. `"unspecified"` goes back to following the system. The choice lasts until the app closes: to remember it, save the preference and call `setColorScheme` on launch.

### Shadow in light mode only

A shadow isn't a theme color, so it doesn't go through the provider. In dark mode the card already stands out by its background color, and the shadow goes away with `dark:`:

```css title="src/global.css"
@theme {
  --shadow-card: 0 1px 2px rgba(28, 30, 38, 0.04), 0 4px 16px rgba(28, 30, 38, 0.05);
}
```

```tsx
<View className="rounded-lg bg-surface p-4 shadow-card dark:shadow-none" />
```

## Common pitfalls

- **Text with a huge line height**: with `inlineVariables: false`, NativeWind reads `--text-body--line-height: 22px` at runtime as a **multiplier of the font size**: 22 × 15 = 330 points. Every text becomes a huge box and pushes the layout. Write the height as a ratio, `calc(22 / 15)`, like Tailwind does in its default sizes. The result in points is the same, and it works with or without `inlineVariables`.
- **A color that doesn't switch in dark mode**: the variable was pinned at build time. Check `inlineVariables` in `metro.config.js` and restart with `npx expo start --clear`.
- **A class built from text** (`` `bg-${color}` ``): Tailwind only generates classes it finds written out in full in the code. In a component with variants, keep the full classes in an object (`{ primary: "bg-primary", surface: "bg-surface" }`) and pick by key.
- **Values out of sync**: the light colors live in `colors.ts`, `@theme` and `:root`. If one changes alone, the classes and the app's first frame (before the provider) keep the old color. A test that compares `colors.ts` with `global.css` prevents this.
- **A `:root.dark` or `.dark` selector in CSS**: NativeWind's native compiler rejects it. On native, dark mode comes from `prefers-color-scheme` (the `dark:` variant) or from the provider.
- **Dark mode with the window flashing white**: `SystemUI.setBackgroundColorAsync` or the opaque `contentStyle` on the `Stack` is missing.

## What changed between versions

- **NativeWind v5**: `vars()` is deprecated in favor of `VariableContextProvider`, and NativeWind's `useColorScheme` is deprecated in favor of React Native's `useColorScheme`. The v5 docs point to `Appearance.setColorScheme` to pin the theme.
