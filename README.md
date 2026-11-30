# API REST – Baozi Store

Trabalho de Desenvolvimento Web Back-End (UNINTER).
Aluna: Natalia Brasil Silveira – RU 5341542

API REST para controle de clientes, produtos e pedidos da Baozi Store.

## Tecnologias
- Java 17
- Spring Boot 3.3.5 (Spring Web)
- Spring Data JPA
- H2 Database (salvo em arquivo em `./data/baozidb`)

## Estrutura (MVC)
```
src/main/java/com/baozistore
├── BaoziStoreApplication.java
├── model        Cliente, Produto, Pedido
├── repository   ClienteRepository, ProdutoRepository, PedidoRepository
└── controller   ClienteController, ProdutoController, PedidoController
```

## Como executar
Rode a classe `BaoziStoreApplication` (ou `mvn spring-boot:run`).
A API sobe em `http://localhost:8080`.
Console do banco: `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:file:./data/baozidb`, usuário `sa`, sem senha).

## Endpoints
| Método | Endpoint | Descrição |
|---|---|---|
| POST | /clientes | Cria cliente |
| GET | /clientes | Lista clientes |
| GET | /clientes/{id} | Consulta cliente por ID |
| PUT | /clientes/{id} | Atualiza cliente |
| DELETE | /clientes/{id} | Apaga cliente |
| POST | /produtos | Cria produto |
| GET | /produtos | Lista produtos |
| GET | /produtos/{id} | Consulta produto por ID |
| PUT | /produtos/{id} | Atualiza produto |
| DELETE | /produtos/{id} | Apaga produto |
| POST | /pedidos | Registra pedido |
| GET | /pedidos | Lista pedidos |
| GET | /pedidos/{id} | Consulta pedido por ID |
| PUT | /pedidos/{id} | Atualiza pedido |
| DELETE | /pedidos/{id} | Apaga pedido |

## Exemplos de JSON
Cliente:
```json
{ "nome": "Natalia5341542", "clienteDesde": "2026-11-30" }
```
Produto:
```json
{ "nome": "Baozi de Carne de Porco", "preco": 8.50, "estoque": true }
```
Pedido:
```json
{ "clienteId": 1, "produtoId": 1, "quantidade": 6 }
```

![Diagrama de caso de uso](diagrama-caso-de-uso.png)
