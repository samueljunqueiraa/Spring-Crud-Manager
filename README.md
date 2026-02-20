# Spring CRUD Manager 🚀

Este projeto foi desenvolvido em 2025 para a disciplina de **Engenharia de Software** no curso de Sistemas de Informação (IFSULDEMINAS). Trata-se de uma aplicação robusta de gerenciamento, utilizando o ecossistema Spring para implementar um CRUD (Create, Read, Update, Delete) seguindo padrões modernos de arquitetura.

## 📋 Sobre o Projeto

O **Spring CRUD Manager** foi concebido para aplicar conceitos fundamentais de Engenharia de Software, como a separação de responsabilidades, inversão de controle (IoC) e injeção de dependências. A aplicação gerencia entidades de forma persistente, garantindo a integridade dos dados e facilidade de manutenção.


## 🛠️ Tecnologias e Ferramentas

* **Linguagem:** Java 17+
* **Framework:** Spring Boot 3.x
* **Persistência:** Spring Data JPA / Hibernate
* **Web:** Spring MVC (Thymeleaf para as views, conforme indicado pelo uso de HTML no repositório)
* **Gerenciamento de Dependências:** Maven (com Maven Wrapper `mvnw`)
* **Padronização:** Arquitetura em camadas (Controller, Service, Repository, Entity)

## 🏗️ Padrões de Engenharia de Software Aplicados

* **MVC (Model-View-Controller):** Clara distinção entre a lógica de negócio, persistência e interface do usuário.
* **Service Layer:** Implementação de uma camada de serviço para isolar a lógica de negócio dos controladores.
* **Repository Pattern:** Abstração da camada de dados utilizando as facilidades do Spring Data.
* **DRY (Don't Repeat Yourself):** Código modularizado para evitar redundâncias.

## 📂 Estrutura do Projeto

* `src/main/java`: Contém o código-fonte organizado por pacotes.
* `src/main/resources`: Arquivos de configuração (`application.properties`) e templates HTML.
* `pom.xml`: Definição de dependências e plugins do Maven.

## ⚙️ Como Executar

1. Clone o repositório:
   ```bash
   git clone [https://github.com/samueljunqueiraa/Spring-Crud-Manager.git](https://github.com/samueljunqueiraa/Spring-Crud-Manager.git)

2. Navegue até a pasta do projeto e execute utilizando o Maven Wrapper:
   ```bash
   ./mvnw spring-boot:run

3. Acesse em seu navegador: http://localhost:8080

### 👨‍💻 Autor **Samuel Junqueira** Graduando em Sistemas de Informação - IFSULDEMINAS | Foco em Desenvolvimento Java
