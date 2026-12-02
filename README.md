# OrderFlow

Sistema de gerenciamento de pedidos desenvolvido com arquitetura de microsserviços.

## Sobre o projeto

O OrderFlow é uma aplicação que simula o fluxo de vendas de um e-commerce, permitindo consultar produtos, realizar pedidos, gerenciar estoque, processar pagamentos e acompanhar o status das operações.

O projeto tem como objetivo aplicar conceitos e tecnologias utilizados no desenvolvimento de sistemas backend modernos e distribuídos.

## Arquitetura

O sistema será composto pelos seguintes serviços:

- **API Gateway:** ponto de entrada das requisições e roteamento para os microsserviços.
- **Product Service:** gerenciamento do catálogo de produtos.
- **Inventory Service:** controle e reserva de estoque.
- **Order Service:** criação e gerenciamento de pedidos.
- **Payment Service:** processamento e simulação de pagamentos.

Os serviços serão independentes e terão responsabilidades e persistência de dados próprias.

## Tecnologias

- Java
- Spring Boot
- Spring Cloud Gateway
- Spring Security
- Apache Kafka
- PostgreSQL
- Redis
- Flyway
- Docker
- Angular
- GitHub Actions

## Comunicação

A comunicação entre os componentes utilizará:

- **REST:** comunicação síncrona entre aplicações quando necessário.
- **Apache Kafka:** comunicação assíncrona baseada em eventos.

## Repositórios

- [OrderFlow](https://github.com/) — documentação e visão geral do projeto.
- **OrderFlow Backend** — microsserviços Java e infraestrutura backend.
- **OrderFlow Frontend** — aplicação Angular.

## Status

🚧 Em desenvolvimento.
