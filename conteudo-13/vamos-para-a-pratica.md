# Vamos para a prática?

<figure><img src="../.gitbook/assets/165238eb-4601-4aae-b8ad-6dc322811aca_text.gif" alt=""><figcaption></figcaption></figure>

Agora vamos configurar um projeto Expo para gerar um APK Android usando EAS Build.

A ideia desta prática é simular um fluxo real de publicação interna: configurar variáveis de ambiente, criar um perfil de preview, gerar o APK e instalar o aplicativo em um dispositivo Android.

## Objetivo

Ao final da prática, você deverá ter:

- um arquivo `.env` com uma variável pública;
- um arquivo `eas.json` com perfil de build para APK;
- um APK gerado pelo EAS;
- o aplicativo instalado e testado em um Android.

## 1. Teste o aplicativo localmente

Antes de gerar o APK, execute o projeto:

```bash
npx expo start
```

Abra o app no Expo Go, emulador ou dispositivo físico e teste as principais telas. Corrija erros antes de seguir.

## 2. Crie uma variável de ambiente

Na raiz do projeto, crie ou atualize o arquivo `.env`:

```env
EXPO_PUBLIC_API_URL=https://api-homologacao.exemplo.com
EXPO_PUBLIC_APP_ENV=preview
```

Essas variáveis representam um ambiente de teste. Em um app real, a URL deve apontar para a API usada pelo seu projeto.

## 3. Use a variável no código

Em algum ponto do app onde você faz chamadas para a API, leia a variável:

```tsx
const apiUrl = process.env.EXPO_PUBLIC_API_URL;

async function buscarDados() {
  const resposta = await fetch(`${apiUrl}/produtos`);
  const dados = await resposta.json();

  return dados;
}
```

Se quiser conferir visualmente qual ambiente está sendo usado, você pode exibir temporariamente a variável em uma tela:

```tsx
import { Text } from "react-native";

export function AmbienteAtual() {
  return <Text>Ambiente: {process.env.EXPO_PUBLIC_APP_ENV}</Text>;
}
```

Use isso apenas como apoio durante os testes.

## 4. Instale e acesse o EAS CLI

Se ainda não tiver o EAS CLI instalado, execute:

```bash
npm install -g eas-cli
```

Depois, faça login:

```bash
eas login
```

Confira o usuário conectado:

```bash
eas whoami
```

## 5. Configure o projeto

Na raiz do projeto, execute:

```bash
eas build:configure
```

Esse comando prepara o projeto para usar EAS Build. Depois dele, confira se o arquivo `eas.json` foi criado.

## 6. Configure o perfil preview

Abra o `eas.json` e deixe um perfil parecido com este:

```json
{
  "cli": {
    "version": ">= 13.0.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "env": {
        "EXPO_PUBLIC_API_URL": "https://api-homologacao.exemplo.com",
        "EXPO_PUBLIC_APP_ENV": "preview"
      },
      "android": {
        "buildType": "apk"
      }
    },
    "production": {
      "env": {
        "EXPO_PUBLIC_API_URL": "https://api.exemplo.com",
        "EXPO_PUBLIC_APP_ENV": "production"
      },
      "android": {
        "buildType": "app-bundle"
      }
    }
  }
}
```

O perfil que usaremos agora é o `preview`, porque ele está configurado para gerar APK:

```json
"android": {
  "buildType": "apk"
}
```

## 7. Gere o APK

Execute:

```bash
eas build -p android --profile preview
```

Durante o processo, o EAS pode pedir confirmações sobre credenciais Android. Para esta prática, aceite que o EAS gerencie as credenciais automaticamente, caso essa opção apareça.

Quando o build começar, o terminal mostrará um link para acompanhar o progresso.

## 8. Baixe e instale o APK

Quando o build terminar:

1. Abra o link gerado pelo EAS.
2. Baixe o APK.
3. Envie o arquivo ou link para o celular Android.
4. Autorize a instalação de apps de fontes externas, se necessário.
5. Instale e abra o aplicativo.

Se estiver usando emulador Android, você também pode executar:

```bash
eas build:run -p android --latest
```

## 9. Valide o ambiente usado pelo app

Depois de instalar o APK, confira:

- o aplicativo abre sem depender do Expo Go;
- as telas principais funcionam;
- chamadas de API usam o endereço esperado;
- o ambiente exibido, se você adicionou o texto temporário, aparece como `preview`;
- não há dados de produção sendo alterados durante os testes.
