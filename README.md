# SFR — Kafka / Kubernetes Event-Oriented

Arquitetura **orientada a eventos** (Event-Driven Architecture) para processar fluxos de entrega de encomendas.

Um orquestrador central (**sfr-orchestrator-api**) recebe a intenção de entrega via HTTP e a distribui, de forma assíncrona e confiável, para microsserviços especialistas (**workers**) através do **Apache Kafka**, com serialização em **Apache Avro** e governança de contratos via **Confluent Schema Registry**.

---

## Status atual do projeto

Este projeto está em construção incremental. A tabela abaixo separa o que **já está implementado** do que é **planejado**, para que os diagramas e as garantias descritas mais abaixo sejam lidos no contexto correto.

| Componente | Papel | Situação |
|---|---|---|
| **sfr-orchestrator-api** | Entrada HTTP, persistência e Transactional Outbox | ✅ Implementado |
| **sfr-worker-region** | Enriquecimento: define região e peso cubado | ✅ Implementado |
| **sfr-worker-definer** | Definir o tipo de entrega (`AIR` / `ROAD` / `LOCAL`) a partir da região/peso | ⏳ Esqueleto (sem consumidor/lógica) |
| **Consumidor de resposta no orquestrador** | Consumir o resultado e avançar o status do pedido | ⏳ Planejado |

> **Consequência prática hoje:** o `sfr-worker-region` publica o `RegionDefinedEvent` no tópico `package-delivery-response-topic`, mas **ainda não há consumidor** para esse tópico. Portanto o pipeline atual vai de ponta a ponta apenas até o Worker Region, e o pedido permanece no estado `STARTED` (ver [Diagrama de Estados](#diagrama-de-estados)).

---

## Arquitetura e padrões de projeto

### Ports and Adapters (Arquitetura Hexagonal)

Desacoplamento estrito entre a regra de negócio central (`domain` / `application` / `service`) e os detalhes de infraestrutura (`adapters` de persistência, web e mensageria). Ex.: a integração com o ViaCEP no Worker Region fica isolada no `AddressIntegrationAdapter`, que implementa a porta `AddressIntegrationPort` — a regra de negócio não conhece OpenFeign.

### Transactional Outbox (orquestrador)

Para não cair no *dual-write problem* (gravar no banco **e** publicar no Kafka como duas operações independentes), o orquestrador grava, **na mesma transação do banco**, o registro de negócio (`package_delivery`) e um evento na tabela `outbox_events`. Um relay (`OutboxRelayScheduler`, `fixedDelay = 200ms`) lê os eventos não processados, publica no Kafka e só então marca `processed = true`.

### Read-Process-Write com transação Kafka (worker-region)

O Worker Region consome, processa e publica dentro de uma transação Kafka (`transaction-id-prefix = tx-worker-region-`, consumidor com `isolation.level = read_committed`). O avanço do offset de consumo e a mensagem produzida são commitados atomicamente pelo broker.

> **Nota de precisão (importante):** a escrita no PostgreSQL do worker é feita por um `@Transactional` do **JPA**, que é um *transaction manager diferente* do `KafkaTransactionManager`. Os dois **não estão encadeados**, então isto é um **best-effort 1PC**, não um commit atômico único DB+Kafka. A idempotência real vem do fato de `region_processing` usar **`orderId` como chave primária** — um reprocessamento vira `merge`/upsert da mesma linha, sem duplicar. Ver [Garantias de entrega](#garantias-de-entrega).

---

## Diagrama de Sequência

Fluxo completo de um `POST /api/delivery`, atravessando os três serviços e os dois tópicos. A parte tracejada/`--x` é o que ainda **não** existe.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as Orchestrator API
    participant DBo as PostgreSQL (Orchestrator)
    participant Relay as Outbox Relay (Scheduler)
    participant T1 as Kafka<br/>package-delivery-topic
    participant WR as Worker Region
    participant Cep as ViaCEP (HTTP)
    participant DBr as PostgreSQL (Region)
    participant T2 as Kafka<br/>package-delivery-response-topic
    participant WD as Worker Definer (PLANEJADO)

    Client->>API: POST /api/delivery
    Note over API: Interceptor gera/propaga X-Correlation-ID (MDC)
    activate API
    API->>DBo: BEGIN tx (JPA)
    API->>DBo: INSERT package_delivery (status = STARTED)
    API->>DBo: INSERT outbox_events (processed = false)
    API->>DBo: COMMIT tx
    API-->>Client: 201 Created (X-Correlation-ID)
    deactivate API

    loop a cada 200ms
        Relay->>DBo: SELECT eventos não processados
        alt há eventos pendentes
            Relay->>T1: send(RequestStartedEvent) [Avro]
            T1-->>Relay: ack
            Relay->>DBo: UPDATE outbox processed = true
        end
    end

    T1->>WR: consume(RequestStartedEvent)
    activate WR
    Note over WR: abre Kafka tx (tx-worker-region-) + JPA tx
    WR->>Cep: GET UF (CEP origem)
    WR->>Cep: GET UF (CEP destino)
    Cep-->>WR: UFs
    Note over WR: calcula região (SAME/DISTANT) + peso cubado (fator 300)
    WR->>DBr: UPSERT region_processing (PK = orderId)
    WR->>T2: send(RegionDefinedEvent) [uncommitted]
    Note over WR: commit JPA, depois commit Kafka (offset + msg)
    deactivate WR

    T2--xWD: sem consumidor hoje (worker-definer não implementado)
```

---

## Diagrama de Fluxo

Visão macro dos componentes e do sentido dos dados. Linhas tracejadas = planejado.

```mermaid
flowchart TD
    C(["Cliente"]) -->|"POST /api/delivery"| API["Orchestrator API"]
    API -->|"@Transactional (JPA)"| DBW[("package_delivery + outbox_events")]
    DBW --> REL{"Outbox Relay<br/>fixedDelay 200ms"}
    REL -->|"Avro: RequestStartedEvent"| T1[["package-delivery-topic"]]
    T1 --> WR["Worker Region"]
    WR -->|"OpenFeign"| CEP[("ViaCEP API")]
    WR -->|"UPSERT (PK orderId)"| DBR[("region_processing")]
    WR -->|"Avro: RegionDefinedEvent"| T2[["package-delivery-response-topic"]]
    T2 -.->|"planejado"| WD["Worker Definer<br/>define AIR / ROAD / LOCAL"]
    WD -.->|"planejado"| API2["Consumer no Orchestrator<br/>avança status do pedido"]

    classDef planned stroke-dasharray: 5 5,opacity:0.7;
    class WD,API2 planned;
```

---

## Diagrama de Estados

### Ciclo de vida do pedido (`DeliveryStatus`)

O enum já modela os quatro estados do pipeline completo, mas **apenas `STARTED` é alcançado hoje** (as demais transições dependem dos componentes planejados).

```mermaid
stateDiagram-v2
    [*] --> STARTED: POST /api/delivery (orchestrator)
    STARTED --> PENDING_DELIVERY_TYPE: RegionDefinedEvent consumido (planejado)
    PENDING_DELIVERY_TYPE --> DELIVERY_TYPE_DEFINED: Worker Definer resolve tipo (planejado)
    DELIVERY_TYPE_DEFINED --> FINISHED: conclusão (planejado)
    FINISHED --> [*]

    note right of STARTED
        Único estado alcançado no
        pipeline atual: não há consumidor
        da resposta para avançar o pedido.
    end note
```

### Ciclo de vida do evento na Outbox

```mermaid
stateDiagram-v2
    [*] --> PENDING: INSERT outbox_events (processed = false)
    PENDING --> PUBLISHING: relay seleciona evento
    PUBLISHING --> PROCESSED: ack do broker + UPDATE processed = true
    PUBLISHING --> PENDING: falha no envio (retry no próximo ciclo)
    PROCESSED --> [*]
```

---

## Contratos de eventos e tópicos

| Tópico | Produtor | Consumidor | Contrato (Avro) |
|---|---|---|---|
| `package-delivery-topic` | Orchestrator (via Outbox Relay) | Worker Region | `RequestStartedEvent` |
| `package-delivery-response-topic` | Worker Region | *(nenhum — planejado: Worker Definer)* | `RegionDefinedEvent` |

**Observação sobre os nomes dos eventos:** internamente o orquestrador materializa o evento como `DeliveryRequestedEvent` (JSON persistido na tabela `outbox_events`) e o converte para o contrato de fio `RequestStartedEvent` (Avro) no momento da publicação. São o mesmo evento de domínio em duas representações.

---

## Garantias de entrega

Descrição honesta das garantias reais (e não apenas das configurações ligadas):

- **Producer do orquestrador:** idempotente (`enable.idempotence: true`, `acks: all`), **não** transacional. Combinado com o Outbox, a entrega ao tópico é **at-least-once**: um crash entre o `ack` do broker e o `UPDATE processed = true` faz o evento ser reenviado no próximo ciclo.
- **Worker Region:** `read-process-write` com transação Kafka (consumo + produção atômicos). A escrita no PostgreSQL é um efeito colateral **fora** da transação Kafka (best-effort 1PC).
- **Efeito líquido (effectively-once):** as duplicatas possíveis acima são absorvidas porque **`region_processing` tem `orderId` como chave primária** → reprocessar o mesmo pedido faz `merge`/upsert, não duplica. Ou seja: *at-least-once na malha + consumidor idempotente = processamento efetivamente único*.

---

## Infraestrutura e portas (ambiente local)

| Serviço | Container | Porta host | Porta interna |
|---|---|---|---|
| Kafka (KRaft, single-node) | `kafka` | `9094` (EXTERNAL) | `9092` (interno) |
| Schema Registry | `schema-registry` | `8085` | `8081` |
| PostgreSQL — Orchestrator | `db-orchestrator` | `5433` | `5432` |
| PostgreSQL — Worker Definer | `db-worker-definer` | `5434` | `5432` |
| PostgreSQL — Worker Region | `db-worker-region` | `5435` | `5432` |
| App Orchestrator | `sfr-orchestrator-api` | `8080` | `8080` |
| App Worker Definer | `sfr-worker-definer` | `8081` | `8080` |
| App Worker Region | `sfr-worker-region` | `8082` | `8080` |

Os profiles `local-dev` (em `application-local-dev.yml`) já apontam para as portas expostas acima, para rodar as aplicações fora do Docker contra a infraestrutura em containers.

---

## Tecnologias utilizadas

- **Java 21 (LTS)** — Records e eventos imutáveis
- **Spring Boot 3.5.x** — Web, Data JPA, Kafka, Validation
- **Apache Kafka 3.7.0** (modo KRaft, sem ZooKeeper)
- **Confluent Schema Registry 7.6.0** + **Apache Avro 1.11.3**
- **PostgreSQL 15**
- **OpenFeign** (integração ViaCEP no Worker Region)
- **Docker & Docker Compose**
- **Project Lombok**

---

## Pré-requisitos

- JDK 21+
- Docker e Docker Compose (daemon ativo)
- Maven 3.9+ (opcional — há Maven Wrapper `./mvnw`)
- Cliente HTTP para testes (Postman / Insomnia / REST Client) — ou use os alvos do `Makefile`

---

## Geração de código Avro

Os contratos ficam em `src/main/resources/avro/` (ex.: `RequestStartedEvent.avsc`). As classes Java geradas **não** são versionadas (ficam em `target/generated-sources/avro/`), então é obrigatório gerá-las antes da primeira execução:

```bash
cd sfr-orchestrator-api
./mvnw clean compile     # ou: make avro-gen
```

Isso aciona o `avro-maven-plugin`. Se a IDE não reconhecer os fontes gerados, recarregue o projeto Maven.

---

## Como rodar o projeto

### Cenário 1 — Infra em container, aplicação local (debug)

Recomendado para desenvolvimento.

```bash
# Sobe só Kafka, Schema Registry e os bancos
docker compose up -d kafka schema-registry db-orchestrator db-worker-definer db-worker-region
# (ou) make infra-dev

docker compose ps    # ou: make status
```

Rode cada aplicação com o profile `local-dev`:

```bash
cd sfr-orchestrator-api
./mvnw spring-boot:run -Dspring-boot.run.profiles=local-dev
# (ou, para o orquestrador) make run-orch

cd ../sfr-worker-region
./mvnw clean compile -U
./mvnw spring-boot:run -Dspring-boot.run.profiles=local-dev
```

### Cenário 2 — Tudo em containers

Ideal para homologação/demonstração.

```bash
docker compose up -d --build   # ou: make infra-total
docker compose down            # ou: make down
```

---

## Testando o fluxo

Com o orquestrador ativo, registre uma intenção de entrega:

```bash
curl -i -X POST http://localhost:8080/api/delivery \
  -H "Content-Type: application/json" \
  -d '{
    "height": 15.5,
    "width": 20.0,
    "length": 30.0,
    "weight": 2.5,
    "originZipCode": "01001000",
    "destinationZipCode": "20001000"
  }'
```

Atalhos equivalentes no `Makefile`: `make valid-request` e `make invalid-request` (este último exercita as validações de CEP/dimensões).

### O que acontece em background

1. O `PackageDeliveryController` recebe a requisição; o `CorrelationIdInterceptor` garante um `X-Correlation-ID`.
2. CEPs e dimensões são validados.
3. `PackageDeliveryService.create()` persiste o `package_delivery` (status `STARTED`) **e** o `outbox_events` na mesma transação.
4. O `OutboxRelayScheduler` publica o `RequestStartedEvent` (Avro) em `package-delivery-topic` e marca a outbox como processada.
5. O `sfr-worker-region` consome o evento, consulta as UFs no ViaCEP, calcula região e peso cubado, persiste em `region_processing` e publica `RegionDefinedEvent` em `package-delivery-response-topic`.

Para inspecionar o tráfego no tópico:

```bash
make watch-topic   # console-consumer cru
make watch-avro    # console-consumer decodificando Avro via Schema Registry
```

---

## Pontos de atenção e roadmap

Itens conhecidos, mantidos aqui de forma transparente (alguns são pré-requisito para as próximas fases):

**Correção / robustez**
- **Fechar o pipeline:** implementar o `sfr-worker-definer` (consumir `package-delivery-response-topic`, definir `DeliveryType`) e um consumidor no orquestrador para avançar o `DeliveryStatus`.
- **Governança de contrato:** hoje o `RequestStartedEvent.avsc` está duplicado em dois módulos com **namespaces diferentes**. Consolidar em um contrato canônico (módulo Avro compartilhado) para evitar divergência writer/reader no Schema Registry.
- **Criação de tópicos:** `AutoCreateConfig` usa `replicas(3)` num broker único; ajustar para o fator de replicação do ambiente e nomear o bean de acordo com o domínio.
- **Resiliência de consumo:** adicionar `DefaultErrorHandler` com retry limitado + **Dead Letter Topic**, evitando *poison pill* / bloqueio de partição quando o ViaCEP falha ou o CEP é inválido.
- **Config do `worker-definer`:** corrigir o `datasource` default do `application.yml` (aponta para host/DB inexistentes).

**Banco de dados**
- Substituir `ddl-auto: update` por **migrations versionadas** (Flyway/Liquibase) e remover `show-sql: true` fora de dev.

**Próximas fases (planejadas)**
- **Observabilidade avançada:** métricas (Micrometer + Prometheus/Grafana), tracing distribuído propagado pelos headers do Kafka (correlação ponta a ponta HTTP → Kafka → workers), logs estruturados.
- **CI/CD e qualidade:** pipeline com testes de integração (Testcontainers para Kafka + PostgreSQL), cobertura (JaCoCo) e análise estática.
- **Kubernetes:** manifests de deploy, probes de health/readiness (Actuator).
