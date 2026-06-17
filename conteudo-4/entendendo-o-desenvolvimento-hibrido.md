---
description: >-
  Descubra o conceito de desenvolvimento híbrido e como ele permite criar
  aplicativos que funcionam em múltiplas plataformas usando uma única base de
  código.
---

# Entendendo o desenvolvimento híbrido

<figure><img src="../.gitbook/assets/React Native (4).png" alt=""><figcaption></figcaption></figure>

O desenvolvimento híbrido com React Native é uma abordagem que permite criar aplicativos para dispositivos móveis (como smartphones e tablets) que funcionam tanto no sistema Android quanto no iOS com um único código-fonte.

### Código compartilhado

Com React Native, você escreve o código do aplicativo em Javascript, uma linguagem de programação muito popular para desenvolvimento web.\
Esse código pode ser usado para criar aplicativos que funcionam em diferentes plataformas (Android e iOS), ao invés de ter que escrever dois códigos diferentes, um para cada plataforma.

### Componentes nativos

React Native usa componentes nativos, ou seja, elementos que são próprios do sistema Android ou iOS (como botões, textos, imagens, etc.). Isso garante que o aplicativo tenha uma aparência e desempenho similares aos aplicativos desenvolvidos nativamente para essas plataformas.

### Reutilização de código

Grande parte do código que você escreve pode ser reutilizada para ambas as plataformas, o que economiza tempo e esforço no desenvolvimento. Apenas algumas partes específicas, como integração com funcionalidades específicas do dispositivo (GPS, câmera, etc.), podem precisar de adaptações.

### Desenvolvimento e atualização rápida

Como o código é compartilhado e escrito em uma linguagem familiar para desenvolvedores web, o desenvolvimento de aplicativos pode ser mais rápido e as atualizações podem ser feitas de forma mais eficiente.

### Benefícios

**Economia de Tempo e Custo**: Não é necessário ter equipes separadas para desenvolver aplicativos para Android e iOS. Um único desenvolvedor ou equipe pode criar um aplicativo que funcione em ambas as plataformas.

**Performance Similar ao Nativo**: Apesar de ser um framework híbrido, React Native oferece uma performance muito próxima aos aplicativos desenvolvidos nativamente.

**Grande Comunidade e Suporte**: React Native é mantido pelo Facebook e tem uma grande comunidade de desenvolvedores, o que significa que há muito suporte e recursos disponíveis.

### Arquitetura

<figure><img src="../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

#### Javascript

Quando você escreve o código em Javascript usando React Native, esse código é executado em uma thread Javascript, que é responsável por controlar a lógica do aplicativo e interagir com a interface do usuário.

#### Bridge

O "bridge" é uma camada intermediária crucial em React Native. Ele atua como um mensageiro, passando as instruções do JavaScript para o código nativo e vice-versa. Esse bridge permite que o JavaScript comunique-se com as APIs nativas do sistema operacional do dispositivo (iOS ou Android).

#### Native modules

React Native fornece vários módulos nativos, que são pedaços de código nativo (escritos em Swift/Objective-C para iOS e Java/Kotlin para Android) que podem ser chamados a partir do JavaScript. Esses módulos nativos realizam operações específicas do sistema operacional, como acessar a câmera, GPS, armazenamento, etc.

### Processo de tradução

#### Código Javascript

Você escreve o código do seu aplicativo em JavaScript, utilizando os componentes e APIs fornecidos pelo React Native.

#### Transformação em componentes nativos

Os componentes de interface de usuário que você usa (como `<View>`, `<Text>`, `<Button>`, etc.) são mapeados para seus equivalentes nativos. Por exemplo, um `<Button>` em React Native será traduzido para um `UIButton` em iOS e um `Button` em Android.

#### Execução do javascript

O código JavaScript é executado em uma máquina virtual JavaScript (JavaScriptCore no iOS e Hermes ou JavaScriptCore no Android), que interpreta e executa o código.

#### Comunicação via bridge

Quando o código JavaScript precisa interagir com funcionalidades nativas, ele envia mensagens através do bridge. Por exemplo, se você deseja acessar a câmera, o código JavaScript solicita essa ação via bridge, que então chama o módulo nativo correspondente para realizar a operação.

#### Resposta nativa

As respostas ou resultados das operações nativas são enviados de volta através do bridge para o código JavaScript, permitindo que seu aplicativo responda a eventos ou atualize a interface do usuário conforme necessário.

### Conclusão

O desenvolvimento híbrido com React Native é uma forma eficiente e prática de criar aplicativos móveis de alta qualidade que funcionam em múltiplas plataformas, economizando tempo e recursos e facilitando a manutenção e atualização dos aplicativos.
