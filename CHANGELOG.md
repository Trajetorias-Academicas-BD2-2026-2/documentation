# Histórico

## 2.2 — 30/11/2026 (trajetórias de toda a UnB, Inep; Pauta retirada)

- **Defesa de 02/12:** roteiro e perguntas atualizados; slides em PDF no repositório do código.
- **Diário:** semana 16 registrada e semana 17 criada para a defesa.
- **Catálogo e linhagem:** cobrem as trajetórias e o Inep.
- **Planilha de acompanhamento:** versão 2.0, com o projeto real; o link quebrado em `referencias/README.md` foi corrigido.

- **ETL reverso retirado (ADR-0009):** a Pauta da coordenação mandava itens sobre semestres encerrados, sem oferta prevista para comparar. A página "ETL reverso" passa a explicar a retirada, e as páginas de arquitetura, painel, governança, camada semântica, qualidade, modelo OLTP (V017) e defesa foram atualizadas.

- O projeto volta ao escopo original, Trajetórias Acadêmicas UnB, e mantém as reservas da FCTE como uma seção do portal.
- **Novas páginas:**
  - Trajetórias da UnB;
  - ADR-0008.
- **Páginas atualizadas:**
  - capa, com o card das trajetórias;
  - arquitetura, modelo OLTP (V012–V016) e painel, agora portal com busca;
  - LGPD, com a seção de dados de estudantes;
  - portfólio de ADRs e índice de ADRs.
- **Correções de páginas desatualizadas:**
  - `operations.alertas_reserva` (removida na V013) saiu da arquitetura e do painel;
  - a contagem de migrações foi atualizada.

## 2.1 — 18/11/2026 (E4)

- **Novas páginas:**
  - Entrega E4;
  - Camada semântica;
  - ETL reverso (Pauta da coordenação);
  - LGPD;
  - Catálogo e linhagem;
  - ADR-0007;
  - Portfólio de ADRs com a revisão dos gatilhos;
  - Retrospectiva do ciclo de vida;
  - Roteiro da defesa e Perguntas da banca.
- **Páginas atualizadas:**
  - Governança e acesso, com os papéis com privilégio mínimo, o RLS por curso e o recorte de coluna;
  - Painel, com a origem de cada número;
  - Capa (card E4) e diário (semanas 14–16);
  - ADR-0005, com a revisão de minimização.


## 2.0 — 17/11/2026

O site passa a descrever o projeto implementado, não o plano inicial.

- Removidas as páginas do plano da planilha: alunos, matrícula, ocupação,
  perguntas Q1–Q12, plano de validação e pendências. A pergunta de gestão
  mudou para vagas reservadas na E1 (ADR-0003), porque a série de ocupação
  não é pública.
- Removida a extensão Inep (F4/F5): `scripts/`, `sql/`, `tests/`, `config/`,
  `VALIDACAO.md`. Ela nunca teve carga oficial, porque os ZIPs retornavam
  HTTP 502, e não faz parte do projeto entregue.
- ADRs do site substituídos pelos ADR-0001 a 0006 do repositório do código.
- Novas páginas:
  - entregas E1, E2 e E3, com checklist, evidência e comando;
  - fonte e coleta, modelo OLTP, carga de trabalho e camada analítica;
  - ingestão, orquestração, qualidade e desempenho;
  - painel e governança;
  - diário de bordo.
- Apresentação e glossário atualizados.
- Workflow sem o passo de testes do Inep.


## 1.1 — 05/10/2026

- Acrescentadas F4 e F5 do Inep, com links, edições, granularidades e limites.
- Novas perguntas Q9–Q12 e regras de grupos comparáveis e médias ponderadas.
- Seis tabelas SQL no schema `inep` e visões de evolução, referência e mapa local.
- Coleta com manifesto/SHA-256; inspeção e tratamento com mapa de colunas revisado.
- Carga SQL transacional, validações e testes sintéticos temporários.
- Planilha atualizada, com riscos e exemplos do modelo preservados.
- Carga oficial, aplicação no PostgreSQL e conexão ao dashboard permanecem pendentes.
