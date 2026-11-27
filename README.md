# Baozi Store - API REST

API REST desenvolvida em **Java** com **Spring Boot**, **Spring Data JPA** e **MySQL** para gerir clientes, produtos e pedidos da **Baozi Store**[cite: 1, 2, 3].

## Tecnologias utilizadas
* Java (17 / 21)
* Spring Boot e Spring Data JPA
* Maven
* MySQL
* Postman (testes de endpoints)[cite: 1, 2, 3]

## Configuração local
* **Porta da aplicação:** `8081` (`server.port=8081`)
* **Base de dados:** `baozistore` (MySQL)[cite: 1, 2, 3]

## Entidades principais
* **Cliente:** `id`, `nome`, `clienteDesde`[cite: 1]
* **Produto:** `id`, `nome`, `preco`, `estoque`[cite: 1]
* **Pedido:** `id`, `clienteId`, `produtoId`, `quantidade`[cite: 1, 3]

## Endpoints principais
* **Clientes:**
  * `POST /clientes`
  * `GET /clientes`
  * `GET /clientes/{id}`
* **Produtos:**
  * `POST /produtos`
  * `GET /produtos`
  * `GET /produtos/{id}`
* **Pedidos:**
  * `POST /pedidos`
  * `GET /pedidos`
  * `GET /pedidos/{id}`
  * `DELETE /pedidos/{id}`[cite: 1, 2, 3]
