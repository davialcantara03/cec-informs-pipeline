# Escopo do projeto

## Objetivo
Construir um pipeline que combina as métricas diárias da página @cec_informs_ com o calendário de jogos do Cruzeiro, para responder: como os jogos afetam o engajamento diário da página?

## Dentro do escopo
- Limpeza e padronização dos arquivos de jogos e de métricas (Pandas).
- Carga na camada bruta (`raw_`), somente com acréscimo.
- Modelos dbt em três camadas: staging (versão mais recente de cada dia e partida), intermediate (cruzamento por data) e marts.
- Tabelas finais: `fct_metricas_diarias`, `dim_data` e `dim_jogo`.
- Testes: unicidade por data, not null, relacionamento e regra de `teve_jogo` contra o calendário.
- Documentação com `dbt docs` e painel em Power BI apontando para as tabelas finais.

## Fora do escopo (nesta versão)
- Coleta automática da API do X, por custo. A exportação continua manual.
- Análises novas além das já feitas nos estudos. O foco é a engenharia.
- Orquestração com Airflow, que entra na fase final, depois que tudo rodar manualmente.

## Fontes
- Exportação do X Premium (CSV, separador `;`), cobrindo 07/08/2025 a 06/08/2026, com novas exportações quando houver.
- Tabela de jogos do Cruzeiro, com partidas de 07/08/2025 a 02/12/2026.

## Regras de dados
- Uma linha por dia nas métricas, e uma linha por partida nos jogos.
- A versão mais recente de cada dia ou partida prevalece.
- Nenhuma carga pode apagar dias ou partidas já existentes.
- Os valores das métricas da página não são alterados, apenas validados contra os totais já publicados.

## Critérios de pronto
- Totais de impressões (117.140.504) e engajamentos (3.180.062) conferidos.
- `dbt test` passando.
- README com o diagrama das camadas e o status das fases atualizado.
