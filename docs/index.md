---
hide:
  - toc
---

# Trajetórias Acadêmicas UnB

<div class="project-hero" markdown>

<span class="project-eyebrow">BD2 · FCTE/UnB · 2026.2 · Squad G2</span>

## Quanto tempo leva para se formar em cada curso da UnB, e quantos concluem? E quantos lugares a UnB guarda para as engenharias do Gama?

Uma plataforma de dados com duas frentes num só portal:

- **Trajetórias de toda a UnB:** conclusão, evasão, troca de curso e tempo até formar, por curso, campus, departamento e cota, a partir dos Dados Abertos da UnB.
- **Reservas da FCTE:** o histórico de vagas reservadas pelas turmas às cinco engenharias do Gama, do SIGAA ao painel.

[Entender o projeto](projeto/visao-geral.md){ .md-button .md-button--primary }
[Trajetórias da UnB](dados/trajetorias.md){ .md-button }
[Ver as entregas](entregas/e1.md){ .md-button }
[Abrir o painel](https://trajetorias-academicas-bd2-2026-2.github.io/Trajetorias-academicas/){ .md-button }
[Código no GitHub](https://github.com/Trajetorias-Academicas-BD2-2026-2/Trajetorias-academicas){ .md-button }

</div>

## Trajetórias da UnB, em uma tabela

A base tem 131.563 vínculos de quem entrou de 2010 a 2024, com a situação em 15/07/2024 (Dados Abertos da UnB). Para as taxas serem finais, a tabela usa quem entrou de 2010 a 2016, com 8 anos ou mais de UnB:

| Escopo | Ingressantes | Se formaram | Saíram da UnB | Trocaram de curso | Mediana até formar |
|---|---:|---:|---:|---:|---:|
| UnB | 63.684 | 52,9% | 35,8% | 9,0% | 12 semestres |
| Campus Gama | 2.429 | 56,1% | 27,9% | 9,8% | 14 semestres |

Por curso, cota e forma de ingresso no [portal](https://trajetorias-academicas-bd2-2026-2.github.io/Trajetorias-academicas/); método em [Trajetórias da UnB](dados/trajetorias.md).

## Reservas da FCTE, em uma tabela

Vagas reservadas para cada curso nas obrigatórias do currículo de referência, primeiro e último semestre do recorte:

| Curso | 2022.1 | 2026.1 | Variação | Obrigatórias com reserva no período |
|---|---:|---:|---:|---:|
| Engenharia de Software | 544 | 3.816 | 7,0 vezes | 31 de 46 |
| Engenharia Aeroespacial | 148 | 105 | −29% | 13 de 51 |
| Engenharia Automotiva | 192 | 92 | −52% | 16 de 51 |
| Engenharia de Energia | 172 | 90 | −48% | 13 de 51 |
| Engenharia Eletrônica | 294 | 77 | −74% | 12 de 55 |

Vaga reservada **não é** vaga ocupada nem oferta total da turma: é o campo "Vgs Reservadas" que a página de cada curso publica. A partir de 2023.2 as reservas de 50 vagas ou mais ficam comuns, sobretudo em Software, o que parece mudança na forma de registro. Detalhes em [Visão geral](projeto/visao-geral.md#o-que-os-dados-nao-respondem).

## Entregas

<div class="grid cards" markdown>

- :material-database-outline: **E1 · Fonte transacional**

    ---

    PostgreSQL com migrações versionadas (11 na E1), carga reprodutível de um lote público conferido por SHA-256, histórico insert-only e carga de trabalho caracterizada.

    [Entrega E1](entregas/e1.md)

- :material-transit-connection-variant: **E2 · Ingestão em lote e CDC**

    ---

    Lote idempotente para Parquet + Delta Lake, CDC por outbox transacional com MERGE, dado atrasado tratado por janela, semântica demonstrada.

    [Entrega E2](entregas/e2.md)

- :material-chart-box-outline: **E3 · Camada analítica**

    ---

    Esquema estrela em dbt com duas dimensões de variação lenta, testes dbt (45 na E3, 72 hoje), grafo com retry e backfill, consulta otimizada pelo plano e painel.

    [Entrega E3](entregas/e3.md)

- :material-shield-check-outline: **E4 · Disponibilização e governança**

    ---

    Uma definição por métrica (MetricFlow), RLS por curso, LGPD, catálogo publicado e defesa. O ETL reverso da E4 foi retirado depois (ADR-0009).

    [Entrega E4](entregas/e4.md)

</div>

## O caminho do dado

```mermaid
flowchart LR
    A[SIGAA, páginas públicas] --> B[Lote versionado<br/>CSV + SHA-256]
    B --> C[(PostgreSQL OLTP<br/>insert-only)]
    C -->|outbox| D[(Delta Lake<br/>analytical/cdc)]
    B -->|lote| E[(Parquet + Delta<br/>analytical/batch)]
    C --> F[dbt: staging, estrela, marts]
    F --> M[[Camada semântica<br/>MetricFlow]]
    M --> G[Painel]
    U[Dados Abertos da UnB<br/>SIGRA + SIGAA] --> T[(Trajetórias<br/>minimizadas)] --> F
    M --> P2[Portal das trajetórias]
    F --> I[Busca vetorial]
```

Explicação de cada camada em [Arquitetura](projeto/arquitetura.md).

## Rodar

```bash
git clone https://github.com/Trajetorias-Academicas-BD2-2026-2/Trajetorias-academicas.git
cd Trajetorias-academicas
docker compose up --build        # banco, migrações, carga, dbt e painel em http://localhost:8080
```

O Postgres fica exposto na porta 5433 do host (`DB_PORT_HOST` para trocar).

## Equipe

Ana Joyce · Gustavo Alves · Gabriel Lima da Silva · Nathan Abreu · Guilherme Evangelista · Angélica Campos · Davi Araújo

*Sistemas de Banco de Dados 2 · Turma 3 · 2026.2 · FCTE/UnB.*
