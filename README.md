# 📘 ForumHub API

Documentação oficial da API REST do microserviço ForumHub.

------------------------------------------------------------------------

# 🔎 Visão Geral

-   Base URL: http://localhost:8080
-   Content-Type: application/json
-   Arquitetura: REST
-   Persistência: JPA / Hibernate
-   Banco: Relacional
-   Paginação: Spring Pageable
-   Autenticação: Login via endpoint dedicado

------------------------------------------------------------------------

# 🏗️ Arquitetura do Microserviço (ASCII)

    Cliente (Web/Mobile/Postman)
                |
                v
    +--------------------------------+
    |        ForumHub API (MS)       |
    |         Spring Boot            |
    +--------------------------------+
       |            |            |
       v            v            v
    Usuarios     Topicos       Cursos
    Controller   Controller    Controller
       |            |            |
       v            v            v
    Usuarios     Topicos       Cursos
    Repository   Repository    Repository
                |
                v
            Banco de Dados
            (Relacional)

## 1️⃣ POST /usuarios

### ➜ Criação de usuário

### Request

``` json
{
  "nome": "Marcelo Pena",
  "email": "marcelo@email.com",
  "senha": "123456"
}
```

### Response 201

``` json
{
  "id": 1,
  "nome": "Marcelo Pena",
  "email": "marcelo@email.com",
  "ativo": true
}
```

------------------------------------------------------------------------

## 2️⃣ GET /login

### ➜ Autenticar usuário e autorizar acessos

### Request (exemplo)

``` json
{
  "email": "marcelo@email.com",
  "senha": "123456"
}
```

### Response 200

``` json
{
  "token": "jwt.token.exemplo",
  "tipo": "Bearer"
}
```

------------------------------------------------------------------------

## 3️⃣ GET /topicos

### ➜ Listar todos os tópicos

Query Params: - page - size - sort

### Response 200

``` json
{
  "content": [
    {
      "id": 10,
      "titulo": "Erro ao subir aplicação",
      "status": "ABERTO"
    }
  ],
  "totalElements": 1,
  "totalPages": 1
}
```

------------------------------------------------------------------------

## 4️⃣ POST /topicos

### ➜ Publicar tópico

### Request

``` json
{
  "titulo": "Erro ao subir aplicação",
  "mensagem": "Aplicação não sobe no servidor",
  "autorId": 1,
  "cursoId": 1
}
```

### Response 201

``` json
{
  "id": 10,
  "titulo": "Erro ao subir aplicação",
  "mensagem": "Aplicação não sobe no servidor",
  "status": "ABERTO",
  "dataCriacao": "2026-03-01T10:00:00"
}
```

------------------------------------------------------------------------

## 5️⃣ GET /topicos/{id}

### ➜ Listar tópico por id

### Response 200

``` json
{
  "id": 10,
  "titulo": "Erro ao subir aplicação",
  "mensagem": "Aplicação não sobe no servidor",
  "status": "ABERTO",
  "autor": "Marcelo Pena",
  "curso": "Java Avançado",
  "dataCriacao": "2026-03-01T10:00:00"
}
```

------------------------------------------------------------------------

## 6️⃣ PUT /topicos/{id}

### ➜ Atualizar tópico

### Request

``` json
{
  "titulo": "Erro atualizado",
  "mensagem": "Agora apresenta erro 500"
}
```

### Response 200

``` json
{
  "id": 10,
  "titulo": "Erro atualizado",
  "mensagem": "Agora apresenta erro 500",
  "status": "ABERTO"
}
```

------------------------------------------------------------------------

## 7️⃣ DELETE /topicos/{id}

### ➜ Deletar tópico

Response: 204 - Sem conteúdo

------------------------------------------------------------------------

# 📎 ROTAS ADICIONAIS

------------------------------------------------------------------------

## Cursos

### POST /cursos

Criar curso

### GET /cursos/{id}

Detalhar curso

### GET /cursos

Listar cursos (paginado)

### PUT /cursos

Alterar curso

------------------------------------------------------------------------

## Usuários

### GET /usuarios/{id}

Detalhar usuário

### PUT /usuarios

Alterar usuário

### DELETE /usuarios/{id}

Deleção lógica de usuário

------------------------------------------------------------------------

# ⚠️ Tratamento de Erros

### Exemplo 400

``` json
{
  "erro": "Mensagem de erro detalhada"
}
```

### Exemplo 409

``` json
{
  "erro": "Email já cadastrado na aplicação."
}
```

------------------------------------------------------------------------

# 📌 Observações Técnicas

-   Exclusão de usuário é lógica (campo `ativo`)
-   Tópicos são removidos fisicamente
-   Paginação padrão: size=10
-   Ordenação padrão definida nos controllers

------------------------------------------------------------------------

Autor: ForumHub API\
Versão: 2.0.0
