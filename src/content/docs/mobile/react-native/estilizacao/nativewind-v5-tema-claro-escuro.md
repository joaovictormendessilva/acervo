---
title: NativeWind v5 — tokens e tema claro/escuro
description: Como definir tokens de design (cores, espaçamento, raios, texto) e trocar entre tema claro e escuro com variáveis CSS no NativeWind v5.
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

## O que é

Um jeito de montar o tema do app em que **o componente usa uma classe só para os dois temas**. `bg-surface` é a mesma classe no claro e no escuro: o que muda é o valor da variável `--color-surface` por trás dela.

As peças:

- **Tokens no `global.css`** (`@theme`): declaram os nomes (`--color-surface`, `--radius-lg`, `--text-body`) para o Tailwind gerar as classes.
- **Um arquivo de cores em TypeScript**: a fonte dos valores do claro e do escuro. Serve também para as props que não aceitam `className`, como a cor de um ícone.
- **`VariableContextProvider`** do NativeWind: entrega para o app os valores do tema atual.
- **`useColorScheme`** do React Native: diz qual tema está ativo (o do sistema, ou o que o app fixou).

A instalação do NativeWind está em [NativeWind v5 — instalação](/mobile/react-native/estilizacao/nativewind-v5/).

## Quando usar

- Quando o app tem tema claro e escuro e você quer que nenhum componente precise lembrar do escuro.
- Quando o app vai ter um design system: as classes semânticas (`bg-surface`, `text-text-muted`) viram o vocabulário único das telas.

## Quando NÃO usar

- Num app com um tema só. O `@theme` com os valores direto já basta, sem provider.
- Para um ajuste pontual que não é cor (uma sombra que só existe no claro, por exemplo). Ali o `dark:` resolve, como em [Sombra só no tema claro](#sombra-só-no-tema-claro).

## Variáveis ou `dark:`?

A doc do NativeWind mostra os dois caminhos:

| | Como fica no componente | Problema |
| --- | --- | --- |
| **Variáveis de tema** (esta nota) | `className="bg-surface text-text"` | Precisa de um provider e de uma linha no Metro |
| **Variante `dark:`** | `className="bg-white dark:bg-gray-900 text-black dark:text-white"` | Toda classe de cor aparece duas vezes. Esquecer um `dark:` quebra o escuro só naquela tela |

## Passo a passo

### 1. As cores, em TypeScript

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

O `satisfies ThemeColors` obriga o escuro a ter exatamente as chaves do claro. Um token esquecido vira erro no `tsc`.

### 2. Os tokens no `global.css`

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

- O `@theme` gera as classes (`bg-surface`, `rounded-lg`, `text-body`). O `:root` dá os valores iniciais em tempo de execução. A doc de temas do NativeWind pede os dois.
- As cores aqui são as do **claro** e precisam bater com o `colors.ts`. Quem troca para o escuro é o provider (passo 5).
- `--spacing: 4px` faz `p-4` valer 16 px, igual no Android e no iPhone.
- **A altura de linha é uma proporção** (`calc(22 / 15)`), e não `22px`. O motivo está nas [Armadilhas comuns](#armadilhas-comuns).

### 3. Deixar as variáveis vivas no Metro

```js title="metro.config.js" ins={2-4}
const config = withNativewind(getDefaultConfig(__dirname), {
  inlineVariables: false,
});
```

Por padrão, o compilador do NativeWind **troca a variável pelo valor** no build quando ela tem um valor só. Assim o provider não consegue trocá-la depois. A doc sugere listar as variáveis trocadas em `inlineVariables.exclude`, mas isso vira mais uma cópia dos nomes das cores. Com `false`, nenhuma é fixada.

### 4. Ler o tema atual

```ts title="src/shared/theme/use-app-color-scheme.ts"
import { useColorScheme } from "react-native";

import { ColorScheme } from "./colors";

export const useAppColorScheme = (): ColorScheme =>
  useColorScheme() === "dark" ? "dark" : "light";
```

O `useColorScheme` do React Native devolve `"light"`, `"dark"` ou `null`. O hook transforma o `null` em claro, para o resto do app só lidar com os dois temas. O `useColorScheme` do NativeWind está depreciado na v5.

### 5. O provider do tema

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

- O `toCssVariables` transforma `{ surface: "#FFF" }` em `{ "--color-surface": "#FFF" }`. Os dois objetos são montados uma vez só, fora do componente.
- O `SystemUI.setBackgroundColorAsync` pinta a janela nativa por trás do app. Sem ele, o escuro pisca branco ao abrir e nas transições.

### 6. Ligar no layout raiz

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

O `contentStyle` dá a cada tela do `Stack` um fundo opaco na cor do tema, como a nota de [custom tabs](/mobile/react-native/navegacao/expo-router-custom-tabs/) recomenda para as transições não travarem.

O `app.json` precisa de `"userInterfaceStyle": "automatic"` (e do `expo-system-ui` instalado), senão o app fica sempre no claro.

## Exemplo completo

Uma tela e um ícone usando o tema. As classes são as mesmas nos dois temas, e o ícone, que não aceita `className`, lê o `colors.ts`:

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
        <Text className="text-title text-text">Início</Text>
        <Text className="text-body text-text-muted">O mesmo código nos dois temas.</Text>
      </View>
    </View>
  );
}
```

Troque o tema do celular com o app aberto: as cores mudam sem reabrir.

## Variações

### Tema fixado pelo app

Para o usuário escolher "Claro" ou "Escuro" independente do celular, ou para testar os dois temas sem mexer no sistema:

```tsx
import { Appearance } from "react-native";

Appearance.setColorScheme("dark");
Appearance.setColorScheme("light");
Appearance.setColorScheme("unspecified");
```

O `useColorScheme` segue o valor fixado, então o provider, os ícones e o fundo da janela trocam juntos. `"unspecified"` volta a seguir o sistema. A escolha vale até o app fechar: para lembrar dela, salve a preferência e chame o `setColorScheme` na abertura.

### Sombra só no tema claro

A sombra não é uma cor do tema, então não passa pelo provider. No escuro, o card já se destaca pela cor do fundo, e a sombra sai com `dark:`:

```css title="src/global.css"
@theme {
  --shadow-card: 0 1px 2px rgba(28, 30, 38, 0.04), 0 4px 16px rgba(28, 30, 38, 0.05);
}
```

```tsx
<View className="rounded-lg bg-surface p-4 shadow-card dark:shadow-none" />
```

## Armadilhas comuns

- **Texto com altura de linha gigante**: com `inlineVariables: false`, o NativeWind lê `--text-body--line-height: 22px` em tempo de execução como **multiplicador do tamanho da fonte**: 22 × 15 = 330 pontos. Cada texto vira uma caixa enorme e empurra o layout. Escreva a altura como proporção, `calc(22 / 15)`, como o próprio Tailwind faz nos tamanhos padrão. O resultado em pontos é o mesmo, e funciona com ou sem `inlineVariables`.
- **Cor que não troca no escuro**: a variável foi fixada no build. Confira o `inlineVariables` no `metro.config.js` e reinicie com `npx expo start --clear`.
- **Classe montada com texto** (`` `bg-${cor}` ``): o Tailwind só gera as classes que encontra escritas por inteiro no código. Num componente com variantes, guarde as classes completas num objeto (`{ primary: "bg-primary", surface: "bg-surface" }`) e escolha pela chave.
- **Valores fora de sincronia**: as cores do claro estão no `colors.ts`, no `@theme` e no `:root`. Se uma mudar sozinha, o primeiro quadro do app (antes do provider) e as classes ficam com a cor antiga. Um teste que compara o `colors.ts` com o `global.css` evita isso.
- **Seletor `:root.dark` ou `.dark` no CSS**: o compilador nativo do NativeWind rejeita. No nativo, o escuro vem do `prefers-color-scheme` (o `dark:`) ou do provider.
- **Escuro com a janela branca piscando**: falta o `SystemUI.setBackgroundColorAsync` ou o `contentStyle` com fundo opaco no `Stack`.

## O que mudou entre versões

- **NativeWind v5**: o `vars()` está depreciado em favor do `VariableContextProvider`, e o `useColorScheme` do NativeWind está depreciado em favor do `useColorScheme` do React Native. A doc da v5 indica o `Appearance.setColorScheme` para fixar o tema.
