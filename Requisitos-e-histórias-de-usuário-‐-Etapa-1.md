# Requisitos e histórias de usuário — Etapa 1

## 1. Visão do aplicativo

O aplicativo será uma rede social para gatos. Nesta etapa, o foco é criar a base do projeto e permitir que uma pessoa crie uma conta e faça login.

## 2. Dados solicitados no cadastro

A pessoa deverá informar:

1. **Nome de exibição:** nome que será mostrado no perfil.
2. **@usuário:** identificador público da conta, iniciado por `@`. Deve ser único para cada conta.
3. **E-mail:** usado para criar a conta e fazer login.
4. **Senha:** usada para proteger o acesso à conta.

O nome de exibição e o @usuário são informações diferentes. Por exemplo, o nome de exibição pode ser “Mimi e seus humanos”, enquanto o @usuário pode ser `@mimi_laranja`.

## 3. Requisitos funcionais

- **RF01 — Cadastro:** o aplicativo deve permitir que uma pessoa crie uma conta informando nome de exibição, @usuário, e-mail e senha.
- **RF02 — Campos obrigatórios:** o aplicativo deve avisar quando algum campo obrigatório não for preenchido.
- **RF03 — Validação do e-mail:** o aplicativo deve verificar se o e-mail foi preenchido em um formato válido.
- **RF04 — Identificador iniciado por @:** o @usuário deve ser apresentado como identificador público iniciado por `@`.
- **RF05 — Identificador único:** o aplicativo deve impedir que duas contas utilizem o mesmo @usuário.
- **RF06 — Login:** o aplicativo deve permitir que uma pessoa cadastrada entre usando e-mail e senha.
- **RF07 — Erros de autenticação:** se o login falhar, o aplicativo deve mostrar uma mensagem compreensível.
- **RF08 — Navegação entre telas:** a tela de login deve permitir abrir a tela de cadastro, e a tela de cadastro deve permitir voltar para o login.

## 4. Requisitos não funcionais

- **RNF01 — Proteção da senha:** a senha não deve ser salva como texto simples no perfil do usuário ou no repositório do projeto.
- **RNF02 — Mensagens claras:** os avisos de validação e erro devem ser escritos de forma fácil de entender.
- **RNF03 — Uso em celular:** as telas devem ser utilizáveis em um dispositivo móvel.

## 5. Histórias de usuário

### HU01 — Criar uma conta

**Como** pessoa que quer participar da rede social para gatos, **quero** criar uma conta informando nome de exibição, @usuário, e-mail e senha, **para** acessar o aplicativo com meu perfil.

**Critérios de aceitação:**

- O formulário apresenta os quatro campos solicitados.
- Não é possível enviar o cadastro com campos obrigatórios vazios.
- O aplicativo informa quando o formato do e-mail é inválido.
- Após o cadastro bem-sucedido, a conta pode ser usada para entrar no aplicativo.

### HU02 — Escolher um @usuário

**Como** pessoa que está criando uma conta, **quero** escolher um @usuário único, **para** que meu perfil possa ser identificado na rede social.

**Critérios de aceitação:**

- O campo ou sua identificação visual deixa claro que se trata do @usuário.
- O identificador é apresentado começando por `@`.
- Se o identificador já estiver em uso, o aplicativo informa isso e solicita outro.

### HU03 — Fazer login

**Como** pessoa que já tem uma conta, **quero** entrar com meu e-mail e senha, **para** acessar meu perfil.

**Critérios de aceitação:**

- A tela de login apresenta os campos de e-mail e senha.
- Se os dados estiverem incorretos, o aplicativo apresenta uma mensagem de erro.
- Se os dados estiverem corretos, o login é concluído.

### HU04 — Ir do login para o cadastro

**Como** pessoa que ainda não tem uma conta,**quero** acessar a tela de cadastro a partir da tela de login, **para** criar meu perfil.

**Critérios de aceitação:**

- A tela de login tem uma opção para abrir o cadastro.
- A tela de cadastro tem uma opção para voltar ao login.
