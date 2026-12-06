---
title: Estrutura de pastas
description: Padrão de organização de pastas para apps Expo com Expo Router.
tecnologia: expo-router
versao_testada: Expo SDK 58 · expo-router 58
atualizado_em: 2026-12-06
fontes:
  - https://docs.expo.dev/router/basics/core-concepts/
sidebar:
  order: 1
---

## O que é

O padrão de pastas que uso nos meus projetos Expo. A regra principal: **`src/app/` só tem rotas**, e todo o resto fica em `src/shared/`, separado pelo tipo de código.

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

| Pasta | O que vai nela |
| --- | --- |
| `src/app/` | Telas (`index.tsx`, `settings.tsx`) e navegadores (`_layout.tsx`). Nada mais. |
| `src/shared/assets/` | Fontes, imagens e outros arquivos estáticos. |
| `src/shared/components/` | Componentes reutilizáveis. |
| `src/shared/constants/` | Valores fixos: rotas, nomes de fonte, chaves. |
| `src/shared/theme/` | Tokens de tema (cores, tamanhos) para usar fora do `className`. |
| `src/global.css` | CSS global (Tailwind/NativeWind), importado uma vez no layout raiz. |

## Quando usar

- Em qualquer app Expo com Expo Router, desde o começo do projeto.
- Quando você quer que todos os projetos sigam a mesma organização, para achar as coisas sem pensar.

## `shared/` ou `features/`?

As duas pastas existem juntas, e uma não substitui a outra. Quando o app começa a ter código sobre o assunto dele (produtos numa loja, posts num leitor de notícias), esse código vai para `src/features/<feature>/`, por exemplo `features/store/`, com as telas em `components/` e os dados e regras em `model/`.

Para decidir, pergunte: **"Esse arquivo sabe o que é uma entidade do domínio?"**

- **Não** → `shared/`. Ex.: `Header`, `Button`, tema, uma função que formata datas.
- **Sim, porque fala do assunto do app** → `features/<feature>/`. Ex.: `ProductCard`, a busca de produtos na API, o tipo `Product`.

Um arquivo do `shared/` **pode** depender da infraestrutura do app: um `Header` que usa as cores do tema continua sendo shared. O que ele não pode é saber o que é um produto.

As dependências só descem: `app → features → shared`. O `shared/` nunca importa nada de `features/`, e uma feature não importa de outra. As regras completas estão em [Leis de arquitetura](/mobile/react-native/arquitetura/leis-de-arquitetura/).

## Dentro de uma feature

Uma feature tem só duas pastas:

```
src/features/store/
├── components/                  → o que desenha a tela
│   ├── product-list/
│   │   ├── product-list.tsx
│   │   └── product-filters.tsx
│   └── product-card.tsx
└── model/                       → os dados e as regras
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

- **`components/`** tem uma pasta por tela. Um componente usado por mais de uma tela fica solto (`product-card.tsx`).
- **`model/`** tem uma pasta por assunto. Tudo sobre produtos fica em `products/`: tipos, chamada à API, conversão, service e hooks. Quem procura "tudo sobre produtos" abre uma pasta só.
- **A camada está no sufixo do arquivo**, e não numa pasta: `-api`, `-adapter`, `-service`, `use-`. Pastas como `hooks/` e `services/` na raiz da feature misturariam os assuntos de novo.
- **A pasta do assunto existe desde o primeiro arquivo**, como `orders/` acima. Assim, nenhum arquivo muda de lugar quando o assunto cresce.

## Quando criar uma subpasta

Fora de `model/`, crie uma subpasta **só quando ela vai agrupar mais de um arquivo**. Um arquivo sozinho fica solto, e o nome dele já diz o que ele é:

- `product-list/` é uma pasta porque a tela tem dois arquivos.
- `product-card.tsx` fica solto porque é um arquivo só. Uma pasta com um arquivo cria um nível a mais de navegação, sem ganho nenhum.
- Quando a tela de um arquivo ganhar o segundo, aí vale criar a pasta e mover os dois para dentro.

## Pastas de dados no `shared/`

O que busca e guarda dados sem saber do domínio também fica no `shared/`, cada coisa na sua pasta:

```
src/shared/
├── api/              → api-client.ts: o client HTTP (só em app com servidor)
├── db/               → o client do banco local e as migrations (só em app com banco)
└── react-query/      → query-client.ts: o cache das queries (todo app)
```

`api/` e `db/` são formas de buscar o dado, e cada app tem a que precisa. `react-query/` existe nos dois casos, porque o `QueryClient` não sabe de onde o dado vem.

## Passo a passo

### 1. Rotas ficam em `src/app/`

O Expo Router usa `src/app/` quando a pasta existe. A doc diz que essa pasta é **exclusiva para rotas**: todo arquivo ali com `export default` vira uma tela, com URL própria.

### 2. Alias `@/` apontando para `src/`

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

Assim todo import do código compartilhado fica igual, não importa de onde ele é feito:

```tsx title="src/app/(tabs)/_layout.tsx"
import { TabButton } from "@/shared/components/tab-button";
import { routes } from "@/shared/constants/routes";
```

### 3. Assets também pelo alias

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

### 4. Convenções de nome

- **Arquivos e pastas em kebab-case**: `tab-button.tsx`, `dark-theme.ts`. Isso evita problemas com sistemas de arquivos que não diferenciam maiúsculas (Windows e macOS), onde renomear `TabButton.tsx` para `tabButton.tsx` não é detectado pelo git.
- **Componentes com export nomeado**: `export function TabButton()`. O `export default` fica só para as telas em `src/app/`, porque o Expo Router exige.
- **`function` para componentes, `const` para o resto**: componentes e telas são declarados com `function`, e todo o resto (hooks, services, adapters, helpers e handlers dentro dos componentes) usa `const` com arrow function. Assim, só de bater o olho você sabe se aquilo renderiza algo. Como `const` não é içada (*hoisting*), ela precisa estar declarada antes do código que a usa quando o arquivo carrega. Por isso o objeto que agrupa as funções fica no fim do arquivo.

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
- **Constantes com `as const`**: os valores ficam literais e o TypeScript consegue checá-los (ex.: rotas com `satisfies Record<string, Href>`).
- **Nomes de tipos**: veja [Convenções de nomes de tipos](/mobile/react-native/arquitetura/convencoes-de-nomes-de-tipos/).

## Armadilhas comuns

- **Componente dentro de `src/app/`**: o Expo Router tenta tratar o arquivo como rota. Um `src/app/(tabs)/components/tab-button.tsx` vira a rota `/components/tab-button` e ainda entra como tela no navegador de abas. Componentes vão em `src/shared/components/`.
- **Mover assets sem atualizar o `require`**: o `tsc` não verifica caminhos de `require`, então o erro só aparece quando o Metro monta o bundle. Depois de mover arquivos, rode `npx expo export -p android` (ou abra o app) para confirmar.
- **Import pelo caminho de `src/app/`** (`@/app/...`): sinal de que tem código que não é rota dentro da pasta de rotas.
- **Mover pastas com o Metro rodando**: o cache pode continuar apontando para o caminho antigo. Reinicie com `npx expo start --clear`.

## O que mudou entre versões

- **Expo Router com `src/`**: o diretório de rotas pode ser `app/` na raiz ou `src/app/`. Os templates recentes já usam `src/app/`.
- **2026-12-06**: a feature passou a ter só `components/` e `model/<assunto>/`, com a camada no sufixo do arquivo. Entraram as pastas de dados do `shared/` (`api/`, `db/`, `react-query/`).
