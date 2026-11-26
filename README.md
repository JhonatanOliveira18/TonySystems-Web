# 📺 TonySystems — Gestão de Assistência Técnica

**Sistema web para gerenciamento de uma assistência técnica de televisores**, desenvolvido como Projeto Integrador do curso Técnico em Desenvolvimento de Sistemas do **SENAC**.

O TonySystems foi criado para organizar o atendimento de uma pequena oficina, desde o cadastro do cliente e da televisão até a conclusão da ordem de serviço. A aplicação reúne informações de clientes, aparelhos, materiais, estoque e pagamentos em uma interface simples e intuitiva.

## 🎯 Objetivo

Substituir controles manuais por um sistema que facilite a consulta dos atendimentos, o acompanhamento das ordens de serviço e o registro do consumo de materiais, mantendo a integridade dos dados e o histórico das manutenções.

## ✨ Funcionalidades

- **Clientes:** cadastro, pesquisa, edição e exclusão, com validação de campos e prevenção de CPF duplicado.
- **Televisões:** cadastro e edição de aparelhos vinculados aos respectivos clientes, com pesquisa do proprietário por nome ou CPF.
- **Materiais:** cadastro, consulta, edição e exclusão de peças, com preço e quantidade em estoque.
- **Ordens de serviço:** abertura vinculada ao cliente e à televisão, com data e descrição do problema relatado.
- **Gerenciamento de OS:** consulta de detalhes, inclusão e remoção dos materiais utilizados e acompanhamento do status.
- **Finalização:** cálculo do total dos materiais, registro da forma de pagamento e conclusão da ordem de serviço.
- **Controle de estoque:** validação da disponibilidade e baixa dos materiais somente na finalização da OS.
- **Integridade dos registros:** bloqueio de operações inválidas, como exclusão de cliente com televisão vinculada e nova finalização de uma OS concluída.

## 🛠️ Tecnologias utilizadas

| Área | Tecnologias |
| --- | --- |
| Back-end | **Java 21**, **Spring Boot 3.5.16**, Spring Web (MVC/REST) |
| Persistência | Spring Data JPA, Hibernate ORM, JDBC / MySQL Connector/J |
| Banco de dados | MySQL |
| Front-end | HTML5, CSS3, JavaScript, Fetch API e SVG |
| Build e dependências | Apache Maven |
| Testes | JUnit 4 e 5, Spring Boot Test, MockMvc e H2 em memória |
| Desenvolvimento e versionamento | Apache NetBeans, Git, GitHub e GitHub Issues |
| Planejamento de interfaces | Figma |

A interface utiliza **HTML, CSS e JavaScript sem framework front-end**. O navegador se comunica com os endpoints REST do Spring Boot, e os dados são persistidos no MySQL por meio de JPA/Hibernate.

## 🏗️ Arquitetura

A aplicação está organizada em camadas para separar as responsabilidades:

```text
src/
├── main/
│   ├── java/
│   │   ├── br/com/tonysystems/web/
│   │   │   ├── controller/
│   │   │   ├── model/
│   │   │   ├── regra/
│   │   │   ├── repository/
│   │   │   └── service/
│   │   └── tonysystems/service/
│   └── resources/
│       ├── application.properties
│       └── static/
│           ├── index.html
│           ├── css/
│           ├── js/
│           └── icons/
└── test/java/
```

**Fluxo de comunicação:** navegador → API REST → serviços e regras de negócio → repositórios JPA → MySQL.

## 🔄 Fluxo principal

1. Cadastrar o cliente.
2. Vincular uma televisão ao cliente.
3. Cadastrar os materiais disponíveis na oficina.
4. Abrir a ordem de serviço e registrar o defeito relatado.
5. Consultar ou gerenciar a OS, adicionando os materiais utilizados.
6. Selecionar a forma de pagamento e finalizar a OS.
7. Atualizar o estoque e manter a ordem concluída disponível para consulta.

## 🗄️ Modelo de dados

As principais entidades persistidas são **Cliente**, **Televisao**, **Material**, **Manutencao**, **UsoMaterial** e **Pagamento**.

- Um cliente pode ter várias televisões e ordens de serviço.
- Uma televisão pode estar associada a várias ordens de serviço ao longo do tempo.
- Uma OS pode registrar vários materiais utilizados, com quantidade e preço registrado em cada item (`UsoMaterial`).
- Uma OS pode ter um pagamento associado à sua finalização.

## 🚀 Como executar

**Pré-requisitos:** JDK 21, MySQL Server e Maven (ou Maven integrado ao Apache NetBeans).

**1. Clone o repositório:**

```bash
git clone https://github.com/JhonatanOliveira18/TonySystems-Web.git
cd TonySystems-Web
```

**2. Crie o banco de dados no MySQL:**

```sql
CREATE DATABASE IF NOT EXISTS tonysystems_web
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

**3. Configure as variáveis de ambiente** `DB_USER` e `DB_PASSWORD` com suas credenciais locais do MySQL. Se necessário, configure também `DB_URL` (o valor padrão aponta para `localhost:3306/tonysystems_web`). **Não publique senhas no GitHub.**

**4. Execute a aplicação:**

```bash
mvn spring-boot:run
```

**5. Acesse no navegador:** http://localhost:8080

O Hibernate está configurado com `spring.jpa.hibernate.ddl-auto=update` para atualizar o esquema conforme as entidades do projeto. Para iniciar pelo NetBeans, abra a pasta como projeto Maven e execute o goal `spring-boot:run`.

## ✅ Testes

O projeto inclui testes de validação de regras de negócio e de integração da API com **Spring Boot Test e MockMvc**, utilizando **H2 em memória** para a execução automatizada.

```bash
mvn clean test
```

Durante a validação da Etapa 9, foram executados **6 testes automatizados com sucesso**, além de testes funcionais da interface com MySQL, incluindo cadastro, abertura e finalização de OS, validação de estoque e proteção contra CPF duplicado.

O acompanhamento de correções foi registrado em [GitHub Issues](https://github.com/JhonatanOliveira18/TonySystems-Web/issues).

## 📚 Contexto acadêmico

O TonySystems foi desenvolvido de forma evolutiva ao longo do Projeto Integrador do **SENAC**, com refatoração de regras de negócio, testes automatizados, construção do front-end e integração final com Java Web e MySQL.

## 👨‍💻 Desenvolvimento

**Jhonatan Oliveira**

**Repositório:** [github.com/JhonatanOliveira18/TonySystems-Web](https://github.com/JhonatanOliveira18/TonySystems-Web)
