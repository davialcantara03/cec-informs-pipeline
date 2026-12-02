# CEC Informs Pipeline

Pipeline de dados que transforma as métricas diárias da página @cec_informs_ e o calendário de jogos do Cruzeiro em tabelas prontas para análise e um painel em Power BI.

## Objetivo

[Uma frase: qual pergunta o pipeline responde, por exemplo: "Como os jogos do Cruzeiro afetam o engajamento diário da página?"]

## Fontes de dados

- **Métricas diárias:** exportação manual do X Premium, em CSV separado por `;`, cobrindo [período].
- **Calendário de jogos:** tabela de partidas do Cruzeiro, com resultado e dados de jogo, cobrindo [período].

## Camadas

1. **Bruta (`raw_`):** dados carregados como chegam, com origem e data de carga. Carga só acrescenta.
2. **Staging:** versão mais recente de cada dia e de cada partida.
3. **Intermediate:** métricas cruzadas com os jogos pela data.
4. **Marts:** tabelas finais para análise e painel.

## Tabelas finais

- `fct_metricas_diarias`: métricas da página por dia.
- `dim_data`: calendário.
- `dim_jogo`: partidas do Cruzeiro.

## Status

- [ ] Fase 0: escopo e repositório
- [ ] Fase 1: limpeza dos jogos
- [ ] Fase 2: placares finais
- [ ] Fase 3: conferência das métricas
- [ ] Fase 4: camada bruta
- [ ] Fase 5: staging e intermediate
- [ ] Fase 6: marts e testes
- [ ] Fase 7: documentação e painel
- [ ] Fase 8: automação com Airflow

## Como executar

[Preencher quando o projeto estiver rodando.]
