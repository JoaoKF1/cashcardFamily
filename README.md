# Cash Card API

API REST para gerenciar Cash Cards, desenvolvida com Java e Spring Boot. O projeto demonstra operações CRUD, persistência com Spring Data JDBC, banco H2 e autenticação HTTP Basic com controle de acesso por proprietário.

## Funcionalidades

- Consultar um Cash Card pelo ID.
- Listar os Cash Cards do usuário autenticado, com paginação e ordenação.
- Criar um Cash Card; o servidor associa o cartão ao usuário autenticado e o banco gera o ID.
- Atualizar o valor de um Cash Card pertencente ao usuário autenticado.
- Excluir fisicamente um Cash Card pertencente ao usuário autenticado.
- Ocultar recursos inexistentes ou de outro proprietário usando `404 Not Found`.

## Tecnologias

- Java 21
- Spring Boot 4.2.0
- Spring Web MVC
- Spring Security com HTTP Basic
- Spring Data JDBC
- H2
- Gradle Wrapper 9.9.4
- JUnit e AssertJ para testes

## Pré-requisitos

- JDK 21
- Terminal (os comandos abaixo usam o Gradle Wrapper do projeto)

## Executar a aplicação

No Windows PowerShell:

```powershell
.\gradlew.bat bootRun
```

No macOS ou Linux:

```bash
./gradlew bootRun
```

A aplicação usa H2 em memória. O esquema é criado por `src/main/resources/schema.sql`. Como o banco é em memória, os dados persistidos durante a execução não são duráveis e são perdidos quando a aplicação é encerrada.

## Autenticação de demonstração

Os endpoints `/cashcards` exigem autenticação HTTP Basic. As contas abaixo estão configuradas no código para desenvolvimento e testes:

| Usuário | Senha | Acesso de demonstração |
| --- | --- | --- |
| `sarah1` | `abc123` | Cash Cards de Sarah (`99`, `100`, `101`) |
| `kumar2` | `xyz789` | Cash Card de Kumar (`102`) |
| `hank-owns-no-cards` | `qrs456` | Não possui a função de proprietário de cartão |

Essas credenciais são apenas para demonstração local; não as use em produção.

## Endpoints

Todas as rotas usam o prefixo `/cashcards`.

| Método | Rota | Descrição | Resposta de sucesso |
| --- | --- | --- | --- |
| `GET` | `/cashcards/{id}` | Busca um cartão pertencente ao usuário autenticado | `200 OK` com o cartão |
| `GET` | `/cashcards` | Lista os cartões do usuário autenticado | `200 OK` com um array JSON |
| `POST` | `/cashcards` | Cria um cartão para o usuário autenticado | `201 Created` e cabeçalho `Location` |
| `PUT` | `/cashcards/{id}` | Atualiza o valor de um cartão do usuário autenticado | `204 No Content` |
| `DELETE` | `/cashcards/{id}` | Exclui um cartão do usuário autenticado | `204 No Content` |

Para IDs inexistentes ou cartões pertencentes a outra pessoa, as operações de busca, atualização e exclusão respondem `404 Not Found`. Requisições sem autenticação recebem `401 Unauthorized`; usuários autenticados sem a função exigida recebem `403 Forbidden`.

## Exemplos de requisição

Os exemplos usam `curl` com as credenciais locais de Sarah.

### Buscar um cartão

```bash
curl -u sarah1:abc123 http://localhost:8080/cashcards/99
```

### Listar cartões

A listagem tem paginação. Os parâmetros padrão são `page=0` e `size=20`; sem parâmetro `sort`, os resultados são ordenados por `amount` em ordem crescente.

```bash
curl -u sarah1:abc123 'http://localhost:8080/cashcards?page=0&size=10&sort=amount,desc'
```

`page` começa em zero. O parâmetro `sort` recebe o nome do campo e a direção, separados por vírgula, sem espaço: `sort=amount,desc`.

### Criar um cartão

O servidor define o proprietário com base no usuário autenticado e gera o ID. Envie o valor no corpo:

```bash
curl -i -u sarah1:abc123 \
  -H 'Content-Type: application/json' \
  -d '{"amount":250.00}' \
  http://localhost:8080/cashcards
```

A resposta é `201 Created`, com o endereço do novo cartão no cabeçalho `Location`.

### Atualizar o valor

```bash
curl -i -u sarah1:abc123 \
  -X PUT \
  -H 'Content-Type: application/json' \
  -d '{"amount":19.99}' \
  http://localhost:8080/cashcards/99
```

### Excluir um cartão

```bash
curl -i -u sarah1:abc123 \
  -X DELETE \
  http://localhost:8080/cashcards/99
```

## Executar os testes

No Windows PowerShell:

```powershell
.\gradlew.bat test
```

No macOS ou Linux:

```bash
./gradlew test
```

Os dados de teste ficam em `src/test/resources/data.sql` e são separados dos recursos principais da aplicação.

## Estrutura principal

```text
src/
├── main/
│   ├── java/example/cashcard/
│   │   ├── CashCard.java
│   │   ├── CashCardController.java
│   │   ├── CashCardRepository.java
│   │   └── SecurityConfig.java
│   └── resources/
│       ├── application.properties
│       └── schema.sql
└── test/
    ├── java/example/cashcard/
    │   ├── CashcardApplicationTests.java
    │   └── CashCardJsonTest.java
    └── resources/
        └── data.sql
```

## Observação sobre o projeto

Este repositório é um projeto de aprendizado. As contas em memória, o banco H2 e a configuração de segurança são voltados ao desenvolvimento e aos testes locais.
