---
description: >-
  Prepare-se para explorar, experimentar e consolidar seus conhecimentos
  enquanto enfrenta novos desafios de programação!
---

# Atividades

<figure><img src="../.gitbook/assets/React Native.gif" alt=""><figcaption></figcaption></figure>

## Questões de estudo

1. Qual é a principal diferença entre um arquivo APK e um arquivo AAB?

2. Em quais situações faz mais sentido gerar um APK?

3. Por que o AAB é mais indicado para publicação na Google Play Store?

4. Qual é a função do arquivo `eas.json` em um projeto Expo?

5. O que o comando abaixo faz?

```bash
eas build -p android --profile preview
```

6. Por que é importante testar o aplicativo localmente antes de gerar um APK?

7. O que significa configurar `"android": { "buildType": "apk" }` em um perfil do EAS?

8. Por que variáveis usadas no código do app Expo precisam começar com `EXPO_PUBLIC_`?

9. Explique por que senhas, tokens privados e chaves secretas não devem ser colocados em variáveis `EXPO_PUBLIC_`.

10. Qual é a vantagem de ter um perfil `preview` e um perfil `production` no `eas.json`?

## Exercícios práticos

### 1. Montando um perfil de APK

Crie um exemplo de `eas.json` com três perfis:

* `development`;
* `preview`;
* `production`.

O perfil `preview` deve gerar um APK Android. O perfil `production` deve gerar um AAB.

### 2. Identificando variáveis públicas e privadas

Analise as variáveis abaixo e indique quais poderiam ser usadas com `EXPO_PUBLIC_` e quais não deveriam ficar públicas:

```env
API_URL=https://api.exemplo.com
GOOGLE_MAPS_PUBLIC_KEY=abc123
DATABASE_PASSWORD=senha123
JWT_SECRET=minha-chave-secreta
APP_ENV=preview
```

Depois, reescreva apenas as variáveis que podem ser públicas usando o prefixo correto.

### 3. Usando variável de ambiente no app

Crie um arquivo `.env` com:

```env
EXPO_PUBLIC_API_URL=https://api-homologacao.exemplo.com
EXPO_PUBLIC_APP_ENV=preview
```

Depois, crie um pequeno trecho de código que leia `process.env.EXPO_PUBLIC_API_URL` e use esse valor como base para uma chamada `fetch`.

### 4. Checklist de build

Antes de gerar o APK, escreva uma checklist com pelo menos cinco itens que precisam ser conferidos no projeto.

Exemplos:

* testar as telas principais;
* conferir a URL da API;
* validar permissões;
* revisar ícone e nome do app;
* confirmar o perfil correto no `eas.json`.

## Desafio final

Gere um APK de preview usando EAS Build.

Durante o processo, observe:

* o comando usado para gerar o build;
* o status do build no painel da Expo;
* o aplicativo instalado no Android;
* o trecho do `eas.json` usado para gerar APK;
* quais variáveis de ambiente foram usadas.

## Reflexão

Depois de instalar o APK, responda:

1. O aplicativo funcionou da mesma forma que no ambiente de desenvolvimento?
2. Alguma funcionalidade apresentou comportamento diferente?
3. O app estava usando API de teste ou produção?
4. O que você revisaria antes de enviar uma versão para usuários reais?
