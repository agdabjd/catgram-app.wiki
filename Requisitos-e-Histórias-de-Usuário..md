# Requisitos e Histórias de Usuário — CatGram

## 1. Objetivo do aplicativo

O CatGram é um aplicativo desenvolvido com Flutter e Firebase, que tem como objetivo permitir o cadastro e a autenticação de usuários, oferecendo acesso individual por meio de uma conta.

## 2. Requisitos funcionais

Os requisitos funcionais descrevem as funcionalidades que o aplicativo deve oferecer.

- **RF01 — Cadastro de usuários:** permitir que novos usuários criem uma conta informando nome de exibição, nome de usuário, e-mail e senha.
- **RF02 — Login:** permitir que usuários cadastrados acessem suas contas utilizando e-mail e senha.
- **RF03 — Validação de campos:** verificar se os campos obrigatórios foram preenchidos corretamente.
- **RF04 — Validação de e-mail:** verificar se o endereço de e-mail possui formato válido.
- **RF05 — Validação de senha:** verificar se a senha atende ao tamanho mínimo exigido.
- **RF06 — Nome de usuário único:** impedir o cadastro de nomes de usuário que já estejam sendo utilizados.
- **RF07 — Armazenamento de dados:** armazenar as informações dos perfis dos usuários no Cloud Firestore.
- **RF08 — Gerenciamento de sessão:** identificar usuários autenticados e direcioná-los para a tela inicial do aplicativo.
- **RF09 — Logout:** permitir que o usuário encerre sua sessão.

## 3. Requisitos não funcionais

Os requisitos não funcionais descrevem características e tecnologias relacionadas ao desenvolvimento do aplicativo.

- **RNF01 — Tecnologia:** o aplicativo deve ser desenvolvido utilizando Flutter e linguagem Dart.
- **RNF02 — Autenticação:** utilizar Firebase Authentication para autenticação por e-mail e senha.
- **RNF03 — Banco de dados:** utilizar Cloud Firestore para armazenar os dados dos perfis.
- **RNF04 — Interface:** apresentar uma interface organizada, intuitiva e de fácil utilização.
- **RNF05 — Compatibilidade:** utilizar uma estrutura de desenvolvimento voltada para dispositivos móveis.

## 4. Histórias de usuário

As histórias de usuário descrevem as necessidades e os objetivos das pessoas que utilizarão o aplicativo.

**HU01 — Criar conta**

Como visitante, quero realizar meu cadastro informando nome de exibição, nome de usuário, e-mail e senha, para criar uma conta no CatGram.

**HU02 — Fazer login**

Como usuário cadastrado, quero acessar o aplicativo utilizando meu e-mail e senha, para entrar na minha conta.

**HU03 — Validar informações**

Como usuário, quero receber avisos quando preencher os campos incorretamente, para conseguir corrigir as informações antes de continuar.

**HU04 — Utilizar nome de usuário exclusivo**

Como usuário, quero escolher um nome de usuário que ainda não esteja sendo utilizado, para ter uma identificação exclusiva no aplicativo.

**HU05 — Permanecer autenticado**

Como usuário autenticado, quero que o aplicativo reconheça minha sessão, para não precisar realizar o login novamente sempre que acessar o aplicativo, enquanto minha sessão estiver ativa.

**HU06 — Sair da conta**

Como usuário autenticado, quero ter a opção de sair da minha conta, para encerrar minha sessão quando desejar.

## 5. Tecnologias utilizadas

- Flutter: desenvolvimento da interface e estrutura do aplicativo.
- Dart: linguagem de programação utilizada.
- Firebase Authentication: gerenciamento de cadastro e autenticação de usuários.
- Cloud Firestore: armazenamento das informações dos perfis.

## 6. Considerações finais

Os requisitos e as histórias de usuário apresentados nesta página representam o escopo inicial do CatGram, correspondente à etapa de login e cadastro. Eles servem como referência para orientar o desenvolvimento e a implementação das funcionalidades do aplicativo nas próximas etapas.