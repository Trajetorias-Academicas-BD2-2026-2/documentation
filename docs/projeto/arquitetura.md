# Arquitetura

Tudo roda com Docker Compose num único `docker compose up`. Os serviços e a ordem de execução estão em [`docker-compose.yml`](https://github.com/Trajetorias-Academicas-BD2-2026-2/Trajetorias-academicas/blob/main/docker-compose.yml).

```mermaid
flowchart TB
    subgraph origem[Origem]
        S[SIGAA<br/>páginas públicas] --> L[Lote versionado<br/>data/coleta_publica_2026-09-28<br/>CSV + SHA256SUMS]
    end
    subgraph oltp[Sistema de origem]
        L --> LD[loader<br/>confere checksum e recorte]
        M[migrate<br/>V001–V016] --> PG
        U[Dados Abertos da UnB<br/>SIGRA + SIGAA] --> UL[Lote minimizado<br/>data/trajetorias_unb_2025-06-17] --> LD
        LD --> PG[(PostgreSQL 16<br/>schema public<br/>insert-only)]
        PG --> OB[(e2_cdc_outbox)]
    end
    subgraph aberto[Armazenamento analítico aberto · E2]
        L --> B[batch_to_delta.py] --> BD[(Parquet zstd + Delta<br/>analytical/batch)]
        OB --> C[cdc_consumer.py<br/>MERGE por chave] --> CD[(Delta<br/>analytical/cdc)]
    end
    subgraph analitica[Camada analítica · E3]
        PG --> DBT[dbt: snapshot, staging,<br/>estrela, marts, testes]
        DBT --> AN[(schema analytics)]
    end
    subgraph consumo[Consumo]
        AN --> P[Painel :8080]
        AN --> V[Camada vetorial<br/>pgvector, opcional]
    end
```

| Serviço | Papel | Detalhe |
|---|---|---|
| `db` | PostgreSQL 16 com pgvector | [Modelo OLTP](../dados/modelo-oltp.md) |
| `migrate` | Aplica `db/migrations/V*.sql` em ordem, cada uma numa transação | [Modelo OLTP](../dados/modelo-oltp.md) |
| `loader` | Confere os lotes por SHA-256 (reservas e trajetórias), valida e carrega cada um numa transação | [Fonte e coleta](../dados/fonte-e-coleta.md), [Trajetórias](../dados/trajetorias.md) |
| `e2-batch`, `e2-cdc` | Lote para Parquet/Delta e consumidor da outbox (perfil `e2`) | [Ingestão](../pipeline/ingestao.md) |
| `analytics` | `dbt source freshness`, `dbt build`, camada semântica | [Camada analítica](../dados/camada-analitica.md) |
| `dashboard` | Portal: trajetórias de toda a UnB (`/`) e história das reservas da FCTE (`/fcte.html`) | [Painel](../consumo/painel.md), [Trajetórias](../dados/trajetorias.md) |
| `tests`, `analytics-tests`, `acesso-tests`, `ml`, `ml-tests` | Testes de dados, de acesso e camada vetorial (perfis `test` e `ml`) | [Qualidade](../pipeline/qualidade.md) |

## Escolhas que definem a arquitetura

| Escolha | Por quê | Registro |
|---|---|---|
| Lote versionado no repositório, não raspagem a cada carga | O SIGAA muda de layout e cai; o lote tem 903 kB e reproduz o mesmo banco offline | [ADR-0004](../decisoes/0004-coleta-publica-versionada.md) |
| OLTP insert-only para turma e reserva | A pergunta compara semestres; sobrescrever apagaria o passado | [ADR-0003](../decisoes/0003-reservas-por-curso-e-curriculo-versionado.md) |
| CDC por outbox transacional, não Debezium | Recarga leva menos de 3 s e o dado muda uma vez por semestre; outbox mostra a mudança sem Kafka | [ADR-0005](../decisoes/0005-ingestao-e2.md) |
| Delta Lake, não Iceberg | Commit atômico sem catálogo e MERGE no cliente Python | [ADR-0005](../decisoes/0005-ingestao-e2.md) |
| Estrela em dbt, orquestrada por script + cron | Uma fonte, esquema estável, pipeline linear de 20 s | [ADR-0006](../decisoes/0006-camada-analitica-observatorio-e3.md) |
