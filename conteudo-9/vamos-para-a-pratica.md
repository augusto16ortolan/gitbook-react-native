---
description: Utilização das funcionalidades do Firebase em nosso projeto React Native.
---

# Vamos para a prática?

<figure><img src="../.gitbook/assets/165238eb-4601-4aae-b8ad-6dc322811aca_text.gif" alt=""><figcaption></figcaption></figure>

Agora podemos partir para a implementação das funcionalidades do Firebase, primeiro de tudo, precisamos fazer a configuração.

## Configuração do Firebase em projetos React Native

### Configurando projeto Firebase no Console

Primeiramente, é preciso criar um projeto no Firebase Concole ([https://console.firebase.google.com/](https://console.firebase.google.com/)).\
Clique em 'Começar com um projeto Firebase'. \
![](<../.gitbook/assets/image (12).png>)<br>

Insira o nome do seu projeto como por exemplo 'my-project-name'.

<img src="../.gitbook/assets/image (13).png" alt="" data-size="original">\
\
Nesse primeiro momento, não é necessário ativar o Google Analytics.\
Enfim, clique em 'Criar Projeto'.\
![](<../.gitbook/assets/image (14).png>)\
\
Para adicionarmos o Firebase em nosso aplicativo, selecione a opção 'Web'.\
![](<../.gitbook/assets/image (15).png>)\
\
Insira um apelido para o seu app e clique em 'Registrar app'.\
![](<../.gitbook/assets/image (16).png>)\
\
Ao registrar o app, o firebase disponibilizará informações que vamos utilizar posteriormente. Lembre-se que essas informações são confidenciais, com elas, qualquer pessoa pode ter acesso ao seu projeto.\
![](<../.gitbook/assets/image (17).png>)\
\
Agora podemos adicionar as funcionalidades que vamos utilizar em nosso aplicativo.\
![](<../.gitbook/assets/image (18).png>)\
\
Começando pelo Authentication, clique em 'Vamos começar' na página do 'Authentication' e informe os métodos de login que desejar e ative-os.\
![](<../.gitbook/assets/image (20).png>)\
![](<../.gitbook/assets/image (21).png>)\
\
Para o Cloud Firestore, clique em 'Criar banco de dados' na página do 'Cloud Firestore' e informe o local, de preferência marque 'São Paulo', aplique as regras default (essas regras podem ser alteradas posteriormente) e clique em 'Criar'.\
![](<../.gitbook/assets/image (23).png>)\
Pronto, agora temos o nosso banco NoSql configurado e pronto para receber os nossos dados.\
![](<../.gitbook/assets/image (24).png>)\
\
Para o Storage, clique em 'Vamos começar' pela página do Storage, aplique as regras e clique em 'Concluir'.\
![](<../.gitbook/assets/image (25).png>)\
Feito isso, já vamos ter acesso ao nosso armazenamento e arquivos.\
![](<../.gitbook/assets/image (26).png>)\
\
Pronto, agora temos as 3 funcionalidades configuradas no Console do Firebase. Agora podemos partir para a parte da programação.<br>

### Configurando projeto Firebase no código

Primeiro de tudo, devemos fazer a instalação das bibliotecas do firebase no nosso projeto.

```javascript
npm install firebase
npm install @react-native-async-storage/async-storage
```
