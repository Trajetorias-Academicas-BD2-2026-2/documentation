# Trajetórias da UnB

> Quanto tempo leva para se formar em cada curso da UnB, e quantos alunos concluem, deixam a universidade ou trocam de curso, inclusive por cota e forma de ingresso? Como isso se compara com outras universidades?

Esta é a frente que dá nome ao projeto. Ela cobre **toda a UnB**: 162 cursos, 4 campi e quem entrou de 2010 a 2024, com a situação de cada aluno em **15/07/2024**, data dos arquivos no portal. Decisão e medições no [ADR-0008](../decisoes/0008-trajetorias-unb-e-comparacao-inep.md); proteção de dados em [LGPD](../governanca/lgpd.md#8-trajetorias-discentes-adr-0008).

## O caminho do dado

```mermaid
flowchart LR
    A[Dados Abertos da UnB<br/>SIGRA + SIGAA + cadastro de cursos] --> B[coletar_trajetorias.py<br/>hash com sal, faixa etária,<br/>harmonização]
    B --> C[Lote versionado<br/>data/trajetorias_unb_2025-06-17<br/>SHA-256]
    C --> D[(trajetoria.vinculo<br/>insert-only por lote)]
    D --> E[dbt: fct_vinculos,<br/>dim_curso_unb]
    E --> F[marts com supressão k = 10]
    F --> G[Portal: busca por curso,<br/>departamento ou campus]
```

| Etapa | Código | Garantia |
|---|---|---|
| Coleta e minimização | [`loader/coletar_trajetorias.py`](https://github.com/Trajetorias-Academicas-BD2-2026-2/Trajetorias-academicas/blob/main/loader/coletar_trajetorias.py), [`trajetorias_regras.py`](https://github.com/Trajetorias-Academicas-BD2-2026-2/Trajetorias-academicas/blob/main/loader/trajetorias_regras.py) | Nenhum dado de identificação sai da etapa; cada regra tem teste unitário |
| Carga | [`loader/carregar_trajetorias.py`](https://github.com/Trajetorias-Academicas-BD2-2026-2/Trajetorias-academicas/blob/main/loader/carregar_trajetorias.py), V015 | Checksum conferido, uma transação; reprocessar não insere nada; lote com o mesmo nome e outro conteúdo é recusado |
| Transformação | [`analytics/models/trajetorias/`](https://github.com/Trajetorias-Academicas-BD2-2026-2/Trajetorias-academicas/tree/main/analytics/models/trajetorias) | Indicadores definidos uma vez (macro); testes de supressão, de contas e de volume |
| Acesso | V016 | O painel lê só marts agregados; o microdado e as views de staging ficam fora do alcance dele |
| Publicação | GitHub Actions | O JSON só é publicado se nenhum grupo tiver menos de 10 alunos |

## A fonte

O conjunto ["Listagem de discentes... concluintes"](https://dados.unb.br/dataset/dados-referente-aos-alunos-de-graduacao-pos-graduacao-latu-sensu-mestrado-e-doutorado) dos Dados Abertos da UnB (licença CC-BY) tem um arquivo por sistema acadêmico. O conjunto foi atualizado em 17/06/2025, mas `SIGRA.csv` e `SIGAA.csv` são de 15/07/2024; por isso 2024 só tem os ingressantes do 1º semestre.

| Arquivo | Graduação | O que traz |
|---|---:|---|
| `SIGRA.csv` (sistema antigo) | 60.695 linhas, ingressos 2010–2020 | forma de ingresso, cota, sexo, raça/cor, **forma de saída** e **semestre de saída** |
| `SIGAA.csv` (sistema atual) | 91.985 linhas, ingressos 2011–2024 | forma de ingresso, cota, sexo, raça/cor, **status atual** e **data do diploma** |
| [`curso_graduacao.csv`](https://dados.unb.br/dataset/cursos-de-graduacao) | 157 cursos | campus, unidade, área, grau, turno e código do curso no Inep |

Depois da minimização e da unificação, ficam **131.563 vínculos** (59.392 do SIGRA e 72.171 do SIGAA).

A UnB publicou em 2025 a lista de ativos de 2025.1 e os concluintes de 2024.1 a 2025.1. Esses arquivos trazem nome e CPF parcial, não têm cota e não se ligam aos anteriores, então não atualizam nenhuma trajetória e ficaram de fora.

## Armadilhas da fonte, tratadas no código

- **O SIGRA só tem quem saiu.** Quem ainda estudava em 2020 migrou para o SIGAA, com outro código. Cada coorte junta as duas bases; senão as taxas ignorariam justamente quem demora mais.
- **Uma linha por auxílio estudantil no SIGAA.** São 19.202 linhas repetidas, unificadas num vínculo com "recebeu assistência: sim/não".
- **Cancelado não é sempre evasão.** Quando a mesma pessoa aparece depois em outro curso, contamos como **troca de curso**. Foram 2.750 casos no SIGAA e 959 no SIGRA.
- **Entrada genérica, fora da análise.** "Engenharia" no Gama tinha 76% de "evasão", que na verdade era a escolha de habilitação, feita com matrícula nova. O curso foi tirado da análise: os vínculos continuam no banco, mas não seguem para a camada analítica nem para o portal.
- **Vocabulários diferentes.** O SIGRA escreve "Escola Púb Baixa Renda-PPI"; o SIGAA, o texto da Lei 12.711. As duas formas viram as mesmas 9 categorias de cota, agrupadas em 5 grupos.

## Indicadores

| Indicador | Definição |
|---|---|
| Base | ingressantes menos quem saiu por motivo externo (falecimento, anulação, fim de intercâmbio ou convênio), como faz o Inep |
| Taxa de conclusão | formados / base |
| Taxa de evasão | desligamento, abandono, cancelamento, jubilamento ou transferência para outra IES / base |
| Taxa de troca de curso | saída para outro curso da UnB / base |
| Ainda matriculados | ativos + trancados / base |
| Tempo até formar | mediana de semestres do ano de ingresso até a formatura (erro de até 1 semestre) |
| Tempo até formar (distribuição) | parcela dos formados por semestre, de 6 a 20, em `mart_trajetoria_tempo`; só para escopos com 30 formados ou mais |
| Coorte encerrada | ingresso até 2016, ou seja, 8 anos ou mais de UnB em 15/07/2024; é o recorte das taxas de resumo, para que sejam finais. As turmas de 2017 a 2024 aparecem ano a ano, como "em andamento" |

## O que os dados mostram (coortes de 2010 a 2016)

| Escopo | Ingressantes | Se formaram | Saíram da UnB | Trocaram de curso | Mediana até formar |
|---|---:|---:|---:|---:|---:|
| UnB | 63.684 | 52,9% | 35,8% | 9,0% | 12 semestres |
| Darcy Ribeiro | 55.193 | 52,7% | 36,2% | 8,9% | 11 semestres |
| Ceilândia | 3.618 | 60,4% | 31,4% | 7,3% | 12 semestres |
| Planaltina | 2.444 | 44,5% | 41,2% | 12,2% | 10 semestres |
| Gama | 2.429 | 56,1% | 27,9% | 9,8% | 14 semestres |

**Por cota (UnB):**

| Grupo | Se formaram |
|---|---:|
| Ampla concorrência | 53,4% |
| **Todos os cotistas** (soma das modalidades) | **51,1%** |
| Cota racial UnB | 53,1% |
| Escola pública (Lei de Cotas) | 50,0% |
| Indígena (52 calouros) | 38,5% |

A Lei de Cotas começou em 2013, então os cotistas dela estão concentrados nas coortes mais novas do recorte. A comparação é descritiva.

## Comparação com outras universidades (Inep)

Os [Indicadores de Trajetória da Educação Superior](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/indicadores-educacionais/indicadores-de-trajetoria-da-educacao-superior) do Inep acompanham os calouros de cada curso de todas as instituições do país até o fim do prazo máximo do curso. Usamos as coortes de 2015 (acompanhada até 2024) e de 2016 (até 2025).

- **Carga sem depender do site:** os ZIPs são baixados uma vez pelo navegador. O coletor confere o MD5 publicado pelo Inep e gera um lote de 2 MB, com uma linha por curso e coorte (57.387 linhas), versionado com SHA-256, como no ADR-0004.
- **Ligação UnB ↔ Inep:** pelo código e-MEC do cadastro oficial da UnB, nunca pelo nome. 121 dos 134 códigos casam, e 110 cursos da UnB são comparados.
- **"Mesmo curso":** mesmo rótulo CINE, grau e modalidade, em grupos com 3 cursos ou mais. Taxas ponderadas pelos calouros.
- **A régua confere:** na coorte 2016, a UnB formou 47,8% pelo Inep e 48,7% pelos dados da própria UnB.

| Coorte 2016 (presencial, bacharelado e licenciatura) | Concluíram | No prazo | Desistiram |
|---|---:|---:|---:|
| UnB | 47,8% | 23,9% | 43,9% |
| Outras federais | 42,1% | 25,2% | 50,3% |
| Brasil, sem a UnB | 38,4% | 31,6% | 59,1% |

A UnB forma mais e perde menos alunos, mas forma menos dentro do prazo previsto. Para o Inep, "desistência" inclui quem trocou de curso na mesma instituição.

## Proteção de dados

| Camada | Proteção |
|---|---|
| Coleta | código do aluno vira hash SHA-256 com sal secreto (fora do git); data de nascimento vira faixa etária; auxílios viram sim/não; nomes de coordenadores saem; brutos ficam fora do git |
| Banco | schema `trajetoria` sem acesso para nenhum papel de consumo; teste falha se aparecer coluna de nome, nascimento, CPF ou matrícula |
| Camada analítica | grupo com menos de 10 alunos tem todos os números nulos, inclusive a contagem; teste dbt confere |
| Consumo | papel `painel` sem acesso ao microdado (V016); CI confere a supressão no JSON publicado |

Análise completa em [LGPD](../governanca/lgpd.md#8-trajetorias-discentes-adr-0008).
