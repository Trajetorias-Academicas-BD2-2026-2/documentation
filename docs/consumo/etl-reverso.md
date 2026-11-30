# ETL reverso (retirado)

A E4 entregou um ETL reverso para a **Pauta da coordenação**:

- um serviço próprio, na porta 8090;
- uma fila de envio com `Idempotency-Key`;
- 206 itens a revisar antes da negociação de vagas.

Ele foi demonstrado na tag `e4`: destino fora do ar sem derrubar o pipeline, e reenvio sem duplicar ([evidência](https://github.com/Trajetorias-Academicas-BD2-2026-2/Trajetorias-academicas/blob/main/docs/evidencias/e4-etl-reverso.txt)).

**Em 30/11/2026 a Squad o retirou** ([ADR-0009](../decisoes/0009-retirar-pauta-coordenacao.md)):

- **Itens sobre o passado:** todo item era sobre um semestre já encerrado (até 2026.1).
- **Nada para comparar:** não existe fonte pública com a oferta prevista. Nenhum item apontava um desvio entre o previsto e o ofertado, nem levava a uma ação.
- **Custo sem valor:** manter um serviço, um papel de banco e uma fila só para cumprir o checklist contradizia o próprio critério da E4, que é um sistema onde alguém age.

**O que ficou:** a lista "Vale conferir" do [painel](painel.md), com as matérias de 50 lugares ou mais no último semestre, lida das métricas oficiais.

**Quando volta:** se surgir uma fonte de oferta planejada, como as vagas previstas para o semestre seguinte, via LAI ou pela coordenação. Aí, sim, faz sentido um item do tipo "previsto × ofertado".
