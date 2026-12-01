# Sistema de Gestão de Resíduos Sólidos

## 📖 Descrição

Este projeto consiste no desenvolvimento de uma API Back-End em Node.js, utilizando arquitetura MVC (Model-View-Controller), integrada ao SGBD MariaDB (via XAMPP).

O sistema tem como objetivo monitorar e registrar pontos de descarte irregular de lixo, entulho, resíduos eletrônicos e outros materiais na cidade de Amparo, permitindo o gerenciamento completo de usuários, autenticação (login) e ocorrências de descarte.

O projeto foi desenvolvido como atividade prática da disciplina de Programação Back-End do curso Técnico em Desenvolvimento de Sistemas do SENAI.

---

## 📊 Diagrama de Classes / MER / DER

Os diagramas representam a estrutura do banco de dados e a organização das classes do sistema.

### Diagrama Entidade-Relacionamento (MER/DER)

![alt text](image.png)

### Diagrama de Classes

![alt text](image-1.png)

---

## 🛠️ Tecnologias Utilizadas

- **Node.js:** Ambiente de execução JavaScript.
- **Express:** Framework web para Node.js.
- **MariaDB / MySQL:** Sistema gerenciador de banco de dados relacional via XAMPP.
- **MySQL2:** Biblioteca para conexão entre Node.js e MariaDB.
- **CORS:** Middleware para controle de acesso HTTP.
- **JavaScript:** Linguagem utilizada no desenvolvimento do Back-End.
- **Thunder Client / Postman / Insomnia:** Ferramentas para testes das rotas da API.
- **Git e GitHub:** Controle de versão e hospedagem do projeto.
- **Visual Studio Code:** Editor de código utilizado no desenvolvimento.
- **Draw.io:** Ferramenta utilizada para criação dos diagramas.

---

## ⚙️ Funcionalidades

### RF001 – CRUD de Usuários

- Cadastrar usuários.
- Listar usuários.
- Buscar usuários por ID.
- Atualizar dados dos usuários.
- Excluir usuários.

### RF002 – Login

- Realizar autenticação utilizando e-mail e senha.

### RF003 – CRUD de Ocorrências

- Cadastrar ocorrências de descarte irregular.
- Listar ocorrências.
- Buscar ocorrências por ID.
- Atualizar ocorrências.
- Excluir ocorrências.

### RF004 – Resumo de Resíduos Tratados

- Apresentar a contagem total de ocorrências com status "Tratado".

---

## 🚀 Passo a Passo para Testar

### 1. Pré-requisitos

Antes de executar o projeto, é necessário ter instalado:

- **Node.js:** Ambiente de execução JavaScript.
- **XAMPP:** Para executar o serviço MariaDB/MySQL.
- **Visual Studio Code:** Editor de código.
- **Thunder Client, Postman ou Insomnia:** Para realizar os testes das rotas da API.

Após instalar os programas, abra o painel de controle do XAMPP e inicie o serviço MySQL.

### 2. Configurar o Banco de Dados

- Abra o phpMyAdmin pelo endereço `http://localhost/phpmyadmin`.
- Acesse a opção de importação ou SQL.
- Localize o arquivo `db/script.sql` dentro da pasta do projeto.
- Execute todo o conteúdo do script para criar e popular o banco de dados `gestao_residuos`.

O banco de dados possui duas tabelas principais:

- **usuario:** Armazena os dados dos usuários cadastrados.
- **ocorrencia:** Armazena os registros dos pontos de descarte irregular.

### 3. Instalar as Dependências

Abra o projeto no Visual Studio Code.

Abra o terminal na pasta raiz do projeto e execute:

```bash
npm install
```

Esse comando instala todas as dependências necessárias para executar a aplicação.

### 4. Configurar a Conexão com o Banco de Dados

Verifique as configurações de conexão com o MariaDB no arquivo:

```text
src/db.js
```

Configure corretamente:

- Host do banco de dados.
- Porta de conexão.
- Usuário.
- Senha.
- Nome do banco de dados (`gestao_residuos`).

### 5. Executar a Aplicação

No terminal do Visual Studio Code, execute:

```bash
npm run dev
```

Caso o comando não esteja configurado no `package.json`, utilize o comando de inicialização definido no projeto.

Após iniciar o servidor, a API estará disponível no endereço:

```text
http://localhost:3000
```

---

## 🧪 Prints dos Testes (Thunder Client / Postman / Insomnia)

Os testes abaixo demonstram o funcionamento das rotas e funcionalidades desenvolvidas na API.

### 📌 Testes de Rotas e Usuários

**Teste da Rota Inicial:**

![Testar Rotas](![alt text](testar_rotas.png))

**Cadastrar Usuário:**

![Cadastrar Usuário](![alt text](cadastrar_usuario.png))

**Listar Usuários:**

![Listar Usuários](![alt text](listar_usuario))

**Atualizar Usuário:**

![Atualizar Usuário](![alt text](atualizar_usuario.png))

**Testar Login:**

![Testar Login](![alt text](testar_login.png))

---

### 📌 Testes de Ocorrências

**Cadastrar Ocorrência:**

![Cadastrar Ocorrência](![alt text](cadastrar_ocorrencia.png))

**Listar Ocorrências:**

![Listar Ocorrências](![alt text](listar_ocorrencia.png))

**Atualizar Ocorrência:**

![Atualizar Ocorrência](![alt text](atualizar_ocorrencia.png))

**Resumo de Ocorrências Tratadas:**

![Resumo de Ocorrências Tratadas](![alt text](resumir_ocorrencia.png))

---