# Painel

O portal está publicado em <https://trajetorias-academicas-bd2-2026-2.github.io/Trajetorias-academicas/>. Localmente, o serviço `dashboard` o serve em `http://localhost:8080`, com duas partes:

- **Início (`/`): trajetórias de toda a UnB, contadas como história.** Nove cenas que se revelam com a rolagem:
    1. **Uma turma de 100 calouros** cai na tela.
    2. **Oito anos depois**, cada calouro vira capelo (colou grau), livro (ainda estuda), setas (trocou de curso) ou porta (deixou a UnB), com contadores. Dá para trocar entre a UnB e cada campus.
    3. **A espera pelo diploma**: distribuição do tempo até formar, com um controle deslizante e o canudo marcando o semestre. Só 35 em cada 100 formados terminam em até 10 semestres.
    4. **A série ano a ano**.
    5. **As cotas** em fileiras de capelos.
    6. **O ranking de cursos**: mais colam grau, mais saem, diploma mais rápido e mais demorado.
    7. **Fora da UnB**: a UnB contra as outras federais e o Brasil, pelo Inep, por área e coorte, com fileiras de capelos (concluíram, no prazo, desistiram). A página de cada curso também compara com o mesmo curso no país.
    8. **Os quatro campi**.
    9. **A busca** pelo seu curso.
    - Busca por curso, departamento ou campus.
    - Página de cada curso, campus e unidade, com tabela de todos os cursos.
    - Ver [Trajetórias da UnB](../dados/trajetorias.md).
- **FCTE · Reservas (`/fcte.html`): a história das reservas**, descrita nesta página.

O header é o mesmo nas duas. A história conta a resposta à pergunta da E1 em **sete cenas**, que se revelam com a rolagem. O texto é para qualquer pessoa, sem termo técnico.

![Painel do observatório, todas as cenas](../assets/painel.png)

## Linguagem

A metáfora central é a **cadeira de sala de aula**. Uma vaga reservada vira "um lugar que a turma guarda para alunos de um curso". Cada cadeira desenhada vale 20 lugares. A ressalva de honestidade aparece logo na primeira cena: *guardado não é ocupado*.

| No banco | No painel |
|---|---|
| vagas reservadas nas obrigatórias | lugares guardados nas matérias obrigatórias |
| turmas com reserva | turmas que guardaram lugar |
| obrigatórias sem reserva | matérias obrigatórias que nunca guardaram lugar para o curso |
| 2023.2 | 2º semestre de 2023 (texto) ou 2023/2 (eixo) |
| freshness dentro do SLA | "Atualizado em 17 de novembro de 2026, às 22:09" |

## As cenas

| Cena | O que mostra | Dado |
|---|---|---|
| Abertura | A pergunta, o prédio da faculdade desenhado em traço e uma cadeira para cada curso | — |
| 1 · O que é um lugar guardado | Uma turma de exemplo com 60 cadeiras: guardadas para Software, para Energia e livres | ilustrativo |
| 2 · Ponto de partida | Cinco salas com as cadeiras de 2022/1 caindo e contadores que sobem | `mart_observatorio` |
| 3 · Quatro anos depois | As mesmas salas em 2026/1: Software 7× maior, os outros quatro cursos menores, com selos de variação | `mart_observatorio` |
| 4 · Semestre a semestre | Linha do tempo por curso, com um ponto que percorre os nove semestres e o aviso da mudança de registro em 2023/2 | `mart_observatorio` |
| 5 · Quem guarda os lugares | Quanto de cada curso vem da FCTE, da Matemática e da Física | `mart_disciplina_semestre` |
| 6 · O que ficou de fora | Cada matéria obrigatória como um retângulo: colorido se guardou lugar alguma vez, cinza se nunca (169 de 254) | `mart_cobertura_curriculo` |
| 7 · Explore o seu curso | Três números do curso, as matérias que mais ganharam e perderam lugares, e as turmas com 50 lugares ou mais para conferir | `metricas_oficiais` |
| Rodapé | De onde vêm os números, o que eles não dizem e quando foram atualizados | `metricas_freshness` |

## Uso

- **Curso inicial:** `?curso=FGA_ELET` abre direto num curso, e o painel lembra o último curso escolhido.
- **Modo estático:** `?modo=estatico` mostra todas as cenas no estado final, sem animação. Serve para imprimir ou gerar evidência; a imagem acima foi feita assim.
- **Acessibilidade:**
  - funciona por teclado;
  - respeita "reduzir movimento" do sistema;
  - cada ilustração tem descrição em texto com o número que mostra;
  - se adapta a partir de 360 px de largura.

## Publicação

A versão pública é estática. O workflow `.github/workflows/painel.yml` do repositório do código segue cinco passos:

1. sobe o pipeline no GitHub Actions;
2. roda os testes de dados;
3. salva o JSON da API em `observatorio.json`;
4. confere o JSON;
5. publica a página no GitHub Pages.

A página tenta a API e, se não houver servidor, lê o arquivo. Nada de banco ou senha fica exposto. O painel atualiza a cada push na `main` que mude o pipeline, toda segunda às 06:00 UTC ou à mão, em **Actions → Publicar painel**.

## De onde vêm os números

Os números de topo de cada cena (lugares guardados, turmas, parte de fora da FCTE, cobertura do currículo) vêm de `analytics.metricas_oficiais`, gerada pela [camada semântica](../dados/camada-semantica.md). O painel não recalcula métrica. A lista "Vale conferir" traz as matérias com 50 lugares ou mais no último semestre, lidas das mesmas métricas oficiais. Até a E4 ela espelhava a Pauta da coordenação, retirada pelo [ADR-0009](../decisoes/0009-retirar-pauta-coordenacao.md). O rodapé traz a definição oficial de cada número, lida do mesmo YAML. Localmente, o painel conecta com o papel `painel`, que não tem acesso ao OLTP.

## Implementação

- [`dashboard/app.py`](https://github.com/Trajetorias-Academicas-BD2-2026-2/Trajetorias-academicas/blob/main/dashboard/app.py) serve a página e `GET /api/observatorio`, um JSON com os dados das cenas. Ele lê só a camada de consumo.
- [`dashboard/static/index.html`](https://github.com/Trajetorias-Academicas-BD2-2026-2/Trajetorias-academicas/blob/main/dashboard/static/index.html) tem as ilustrações em SVG próprio, e as animações usam só CSS e JavaScript do navegador, sem biblioteca.
- Se o banco ou a camada analítica não estiverem prontos, a API responde 503 e a página explica como iniciar o sistema.
