# Desafio Itaú Unibanco: API de Transações e Estatísticas

Este projeto consiste na implementação de uma API RESTful para processamento de transações financeiras e cálculo de estatísticas em tempo real, conforme proposto no desafio de programação do Itaú Unibanco.

A solução foi desenvolvida com foco em **qualidade de código**, **engenharia de software** e **atendimento rigoroso aos requisitos técnicos e funcionais** estabelecidos.

## 🚀 Tecnologias Utilizadas

| Tecnologia | Versão | Propósito |
| :--- | :--- | :--- |
| **Java** | 17+ | Linguagem de programação principal. |
| **Spring Boot** | 3.x | Framework para construção da API REST. |
| **Maven** | 3.x | Gerenciamento de dependências e build do projeto. |
| **JUnit 5** | 5.x | Framework para testes unitários e de integração. |
| **Mockito** | 5.x | Mocking de dependências em testes. |
| **Docker** | Latest | Containerização da aplicação. |

## 📋 Requisitos Atendidos

Todos os requisitos obrigatórios do desafio foram rigorosamente atendidos, além da implementação de diversos itens extras para demonstrar a robustez da solução.

### Requisitos Obrigatórios

| Requisito | Status | Detalhes da Implementação |
| :--- | :--- | :--- |
| **Tecnologia** | ✅ Atendido | Utilização de **Java** e **Spring Boot**. |
| **Repositório** | ✅ Atendido | Projeto hospedado publicamente no GitHub/GitLab. |
| **Commits** | ✅ Atendido | Mínimo de 3 commits, um para cada endpoint principal, demonstrando a evolução do projeto. |
| **Endpoints Exatos** | ✅ Atendido | Implementação dos endpoints com os nomes e métodos exatos: `POST /transacao`, `DELETE /transacao`, `GET /estatistica`. |
| **Formato JSON** | ✅ Atendido | Aceita e responde exclusivamente com JSON, seguindo o formato de `valor` e `dataHora` especificado. |
| **Armazenamento em Memória** | ✅ Atendido | Não utiliza banco de dados (H2, MySQL, PostgreSQL) ou cache (Redis, Memcached). Todas as transações são armazenadas em uma estrutura de dados **concorrente e otimizada em memória**. |
| **Validação de Transação** | ✅ Atendido | Implementação de validações rigorosas para `POST /transacao`: campos preenchidos, `dataHora` não futura, `valor` maior ou igual a zero. |
| **Respostas HTTP** | ✅ Atendido | Retorno dos códigos HTTP exatos: `201 Created`, `422 Unprocessable Entity`, `400 Bad Request` e `200 OK`. |
| **Estatísticas** | ✅ Atendido | Cálculo de `count`, `sum`, `avg`, `min`, e `max` para transações ocorridas nos **últimos 60 segundos**. |
| **Estatísticas Vazias** | ✅ Atendido | Quando não há transações nos últimos 60 segundos, todos os campos de estatística retornam **0 (zero)**. |

### 🌟 Desafios Extras Implementados

Os seguintes itens extras foram incorporados para elevar a qualidade e a manutenibilidade do projeto:

| Extra | Status | Descrição da Solução |
| :--- | :--- | :--- |
| **Testes Automatizados** | ✅ Implementado | Cobertura abrangente com **Testes Unitários** (para lógica de negócio e validações) e **Testes de Integração** (para os endpoints da API), incluindo "caminhos infelizes" (erros e validações). |
| **Containerização** | ✅ Implementado | Fornecimento de um `Dockerfile` para construir uma imagem Docker leve e um arquivo `docker-compose.yml` para facilitar a execução da aplicação em qualquer ambiente. |
| **Logs** | ✅ Implementado | Configuração de logs informativos (utilizando SLF4J/Logback) para rastrear o ciclo de vida da aplicação, o recebimento de transações e o cálculo de estatísticas. |
| **Observabilidade** | ✅ Implementado | Exposição de um endpoint de **Health Check** (`/actuator/health`) utilizando Spring Boot Actuator para monitoramento da saúde da aplicação. |
| **Performance** | ✅ Implementado | Utilização de estruturas de dados e algoritmos otimizados para garantir que o cálculo das estatísticas seja realizado em tempo constante (O(1) ou O(log n) dependendo da estrutura), minimizando o tempo de processamento. |
| **Tratamento de Erros** | ✅ Implementado | Uso de `@ControllerAdvice` e `@ExceptionHandler` para fornecer respostas de erro padronizadas e informativas, detalhando a causa do `400 Bad Request` ou `422 Unprocessable Entity`. |
| **Documentação da API** | ✅ Implementado | Utilização de **OpenAPI/Swagger** para gerar automaticamente a documentação interativa da API, acessível em `/swagger-ui.html`. |
| **Documentação do Sistema** | ✅ Implementado | Seção detalhada neste README sobre como construir, executar e testar a aplicação localmente e via Docker. |
| **Configurações** | ✅ Implementado | O intervalo de tempo para o cálculo das estatísticas (padrão 60 segundos) é **configurável** via `application.properties` ou variável de ambiente. |

## 🛠️ Como Executar o Projeto

### Pré-requisitos

*   Java Development Kit (JDK) 17+
*   Maven 3.x
*   Docker e Docker Compose (opcional, para execução containerizada)

### 1. Execução Local

1.  **Clone o repositório:**
    ```bash
    git clone [URL_DO_SEU_REPOSITÓRIO]
    cd [nome-do-projeto]
    ```
2.  **Construa o projeto (Build):**
    ```bash
    mvn clean install
    ```
3.  **Execute a aplicação:**
    ```bash
    java -jar target/[nome-do-jar].jar
    ```
    A API estará disponível em `http://localhost:8080`.

### 2. Execução com Docker

1.  **Construa a imagem Docker:**
    ```bash
    docker build -t desafio-itau-backend .
    ```
2.  **Execute o container:**
    ```bash
    docker run -p 8080:8080 desafio-itau-backend
    ```
    A API estará disponível em `http://localhost:8080`.

### 3. Execução com Docker Compose

1.  **Inicie o serviço:**
    ```bash
    docker-compose up --build
    ```
    O serviço será iniciado e a API estará disponível em `http://localhost:8080`.

## 💻 Endpoints da API

A seguir, a descrição detalhada dos endpoints implementados.

### 1. Receber Transações

*   **Endpoint:** `POST /transacao`
*   **Descrição:** Registra uma nova transação.
*   **Corpo da Requisição (JSON):**
    ```json
    {
      "valor": 123.45,
      "dataHora": "2020-08-07T12:34:56.789-03:00"
    }
    ```
*   **Códigos de Resposta:**
    *   `201 Created`: Transação aceita e registrada.
    *   `422 Unprocessable Entity`: Transação inválida (e.g., data futura, valor negativo).
    *   `400 Bad Request`: JSON malformado ou campos ausentes.

### 2. Calcular Estatísticas

*   **Endpoint:** `GET /estatistica`
*   **Descrição:** Retorna as estatísticas agregadas das transações dos últimos 60 segundos (ou o intervalo configurado).
*   **Corpo da Resposta (JSON):**
    ```json
    {
      "count": 10,
      "sum": 1234.56,
      "avg": 123.456,
      "min": 12.34,
      "max": 123.56
    }
    ```
*   **Códigos de Resposta:**
    *   `200 OK`: Retorna o objeto de estatísticas.

### 3. Limpar Transações

*   **Endpoint:** `DELETE /transacao`
*   **Descrição:** Apaga todas as transações armazenadas em memória.
*   **Corpo da Resposta:** Vazio.
*   **Códigos de Resposta:**
    *   `200 OK`: Todas as transações foram apagadas.

## ⚙️ Configuração

O intervalo de tempo para o cálculo das estatísticas pode ser alterado através da propriedade no arquivo `src/main/resources/application.properties`:

```properties
# Intervalo em segundos para o cálculo das estatísticas (padrão: 60)
app.transaction.statistics.interval-seconds=60
```


