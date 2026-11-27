# Baozi Store - API REST

API REST desenvolvida em **Java** com **Spring Boot**, **Spring Data JPA** e **MySQL** para gerir clientes, produtos e pedidos da **Baozi Store**.

## Tecnologias utilizadas
* Java (17 / 21)
* Spring Boot e Spring Data JPA
* Maven
* MySQL
* Postman (testes de endpoints)

## Configuração local
* **Porta da aplicação:** `8081` (`server.port=8081`)
* **Base de dados:** `baozistore` (MySQL)

## Entidades principais
* **Cliente:** `id`, `nome`, `clienteDesde`
* **Produto:** `id`, `nome`, `preco`, `estoque`
* **Pedido:** `id`, `clienteId`, `produtoId`, `quantidade`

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
  * `DELETE /pedidos/{id}`
