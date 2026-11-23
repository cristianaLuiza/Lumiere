# 📚 Lumiere — Biblioteca Comunitária Digital

**Lumiere** é uma plataforma web desenvolvida para incentivar a leitura e facilitar o compartilhamento de livros por meio de doações, trocas e empréstimos entre leitores.

O projeto surgiu a partir da observação de que muitos livros disponíveis em bibliotecas escolares acabam não sendo utilizados, seja pela falta de interesse dos alunos em procurar exemplares presencialmente ou pela dificuldade de conhecer as obras disponíveis.

Pensando nisso, o Lumiere propõe uma alternativa digital para aproximar leitores e incentivar a circulação de livros, tornando o acesso à leitura mais simples, acessível e colaborativo.

A plataforma permite que usuários cadastrem livros, encontrem obras disponíveis, demonstrem interesse e iniciem conversas para combinar o compartilhamento dos exemplares.

---

## ✨ Funcionalidades

### Usuários
- Cadastro e autenticação de usuários.
- Gerenciamento de informações do perfil.
- Upload e atualização de foto de perfil.
- Controle de permissões por tipo de usuário.

### Livros
- Cadastro de novos livros.
- Edição e gerenciamento dos exemplares cadastrados.
- Consulta e visualização de livros disponíveis.
- Busca por obras na plataforma.

### Interesses e compartilhamento
- Demonstração de interesse em livros cadastrados.
- Gerenciamento de interesses e solicitações.
- Aprovação de solicitações pelo responsável pelo livro.
- Conexão entre usuários interessados em compartilhar exemplares.

### Comunicação
- Conversas entre usuários.
- Chat para facilitar a comunicação e combinar o compartilhamento dos livros.

### Administração
- Diferenciação entre usuários comuns e administradores (COMUM e ADMIN).
- Área administrativa.
- Visualização de relatórios e informações da plataforma.

---

## 🛠️ Tecnologias utilizadas

O projeto foi desenvolvido utilizando uma arquitetura dividida entre Front-end e Back-end, com comunicação por meio de APIs REST.

| Tecnologia | Aplicação |
|---|---|
| Angular | Desenvolvimento da interface web |
| TypeScript | Linguagem utilizada no Front-end |
| HTML5 e CSS3 | Estrutura e estilização das páginas |
| Java 21 | Desenvolvimento do Back-end |
| Spring Boot 3.4.3 | Construção da aplicação e APIs REST |
| Spring Data JPA | Persistência e gerenciamento de dados |
| SQL Server | Banco de dados relacional |
| Maven | Gerenciamento de dependências e build |
| Git e GitHub | Versionamento e gerenciamento do código |

---

## 🏗️ Estrutura do projeto

O Lumiere é organizado em duas aplicações independentes:

**Front-end**
- Desenvolvido em Angular.
- Responsável pela interface e interação com os usuários.
- Consome os endpoints disponibilizados pelo Back-end.

**Back-end**
- Desenvolvido em Java com Spring Boot.
- Responsável pelas regras de negócio.
- Disponibiliza APIs REST para comunicação com o Front-end.
- Gerencia a persistência das informações no banco de dados SQL Server.

O sistema utiliza o banco de dados `biblioteca_comunitaria` para armazenar as informações da aplicação.

---

## 🚀 Como executar o projeto

Para executar o Lumiere localmente, é necessário configurar e iniciar o Back-end e o Front-end separadamente.

### 1. Pré-requisitos

Antes de começar, verifique se possui instalado:

- Java JDK 21 ou superior.
- Node.js e npm.
- Angular CLI.
- SQL Server.
- Git.

### 2. Clonar o repositório

```bash
git clone https://github.com/cristianaLuiza/Lumiere.git
```

Entre na pasta do projeto:

```bash
cd Lumiere
```

### 3. Configurar o banco de dados

Crie um banco de dados no SQL Server com o nome:

```sql
CREATE DATABASE biblioteca_comunitaria;
```

No Back-end, configure a conexão com o banco de dados no arquivo `application.properties`.

Exemplo de configuração:

```properties
spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=biblioteca_comunitaria;encrypt=true;trustServerCertificate=true

spring.datasource.username=SEU_USUARIO
spring.datasource.password=SUA_SENHA

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=8081
```

Ajuste as credenciais e a porta de acordo com sua instalação do SQL Server.

### 4. Executar o Back-end

Acesse a pasta do Back-end e execute:

**Windows:**

```bash
mvnw.cmd spring-boot:run
```

**Linux/macOS:**

```bash
./mvnw spring-boot:run
```

Após a inicialização, a aplicação estará disponível em:

```text
http://localhost:8081
```

### 5. Executar o Front-end

Em outro terminal, acesse a pasta do Front-end.

Instale as dependências:

```bash
npm install
```

Inicie a aplicação:

```bash
ng serve
```

A interface estará disponível em:

```text
http://localhost:4200
```

Com o Back-end e o Front-end em execução e o banco de dados configurado, será possível acessar e utilizar a plataforma.

---

## 🎯 Objetivo acadêmico

O Lumiere foi desenvolvido como projeto acadêmico com o objetivo de aplicar conhecimentos de desenvolvimento de software na construção de uma solução para um problema relacionado ao incentivo à leitura.

Durante o desenvolvimento, foram trabalhados conceitos como:

- Desenvolvimento de aplicações Full Stack.
- Construção e consumo de APIs REST.
- Programação orientada a objetos.
- Operações CRUD (Create, Read, Update e Delete).
- Integração com banco de dados relacional.
- Autenticação e controle de permissões.
- Relacionamento entre entidades.
- Versionamento de código com Git.

Além do aprendizado técnico, o projeto busca demonstrar como a tecnologia pode contribuir para a educação, a colaboração e a democratização do acesso à leitura.

---

## 👩‍💻 Desenvolvimento

Projeto desenvolvido como parte das atividades acadêmicas da graduação em Análise e Desenvolvimento de Sistemas.

**Repositório:** [GitHub — Lumiere](https://github.com/cristianaLuiza/Lumiere)