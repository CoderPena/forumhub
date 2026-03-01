# 📘 ForumHub API

API REST desenvolvida com **Spring Boot** para gerenciamento de
usuários, tópicos e cursos em um sistema de fórum.

------------------------------------------------------------------------

## 🚀 Sobre o Projeto

O **ForumHub API** é um projeto desenvolvido com foco em boas práticas
de arquitetura REST, autenticação com JWT, separação em camadas
(Controller, Service, Repository) e persistência com JPA/Hibernate.

Este projeto tem como objetivo demonstrar:

-   Construção de API REST com Spring Boot
-   Implementação de autenticação e autorização
-   Validação de dados
-   Tratamento global de exceções
-   Estruturação de projeto em camadas
-   Uso de DTOs para entrada e saída de dados

------------------------------------------------------------------------

## 🛠️ Tecnologias Utilizadas

-   Java 17
-   Spring Boot 3.x
-   Spring Security
-   JWT (JSON Web Token)
-   JPA / Hibernate
-   Maven
-   Banco de Dados configurável via application.properties

------------------------------------------------------------------------

## 🏗️ Arquitetura

O projeto segue arquitetura em camadas:

Controller → Service → Repository → Database

-   **Controller**: Camada responsável pelos endpoints HTTP
-   **Service**: Regras de negócio
-   **Repository**: Comunicação com banco via JPA
-   **DTOs**: Objetos de transferência para entrada/saída
-   **Exception Handler**: Tratamento centralizado de erros

------------------------------------------------------------------------

## 🔐 Autenticação

A autenticação é realizada via **JWT (Bearer Token)**.

### Fluxo:

1.  Criar usuário
2.  Realizar login
3.  Receber token JWT
4.  Utilizar o token no header das requisições protegidas

Header obrigatório:

Authorization: Bearer `<seu_token>`{=html}

------------------------------------------------------------------------

## ▶️ Como Executar o Projeto

### 1️⃣ Clonar o repositório

git clone `<URL_DO_REPOSITORIO>`{=html} cd forumhub

### 2️⃣ Configurar o banco de dados

Editar o arquivo:

src/main/resources/application.properties

Configure as credenciais do banco de dados conforme seu ambiente.

### 3️⃣ Executar a aplicação

mvn spring-boot:run

Ou gerar o jar:

mvn clean package java -jar target/forumhub.jar

A aplicação será iniciada em:

http://localhost:8080

------------------------------------------------------------------------

## 📡 Endpoints

### 👤 Usuários

-   POST /usuarios
-   GET /usuarios
-   GET /usuarios/{id}
-   PUT /usuarios/{id}
-   DELETE /usuarios/{id}

------------------------------------------------------------------------

### 📝 Tópicos

-   POST /topicos
-   GET /topicos
-   GET /topicos/{id}
-   PUT /topicos/{id}
-   DELETE /topicos/{id}

------------------------------------------------------------------------

### 📚 Cursos

-   POST /cursos
-   GET /cursos
-   GET /cursos/{id}
-   PUT /cursos/{id}
-   DELETE /cursos/{id}

------------------------------------------------------------------------

## ⚠️ Tratamento de Erros

A API possui tratamento global de exceções retornando:

-   400 -- Bad Request
-   401 -- Unauthorized
-   403 -- Forbidden
-   404 -- Not Found
-   500 -- Internal Server Error

Respostas seguem padrão JSON estruturado.

------------------------------------------------------------------------

## 📌 Boas Práticas Implementadas

-   Separação clara de responsabilidades
-   Uso de DTOs
-   Validações com Bean Validation
-   Tratamento centralizado de exceções
-   Segurança com Spring Security + JWT
-   Padrões REST

------------------------------------------------------------------------

## 👨‍💻 Autor

Desenvolvido por Marcelo Pena

------------------------------------------------------------------------

📅 Documento gerado em 01/03/2026
