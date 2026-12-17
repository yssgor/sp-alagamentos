# Decisões — SP Alagamentos

Registro das decisões tomadas nas discussões do projeto. Uma linha por decisão, a mais recente no topo.

| Data | Decisão | Motivo |
|---|---|---|
| 11/11/2026 | Mapas do GeoSampa (ruas, subprefeituras, distritos) e Série Histórica da Defesa Civil baixados à mão pelo portal novo; workflow `geosampa` removido | O WFS quebrava num registro com defeito; o download do portal veio completo. Origem e passos em docs/fontes/geosampa.md |
| 11/11/2026 | Modelo de risco de alagamento fica para depois do notebook (PLANO 6.1) | Exige dados de chuva do CEMADEN e as variáveis definidas na análise exploratória |
| 05/11/2026 | A análise (perguntas e notebook) é construída pelo Ygor, com o Claude guiando — o Claude não escreve a análise | Aprendizado e autoria do projeto de portfólio |
| 05/11/2026 | Geocodificação pela base de ruas do GeoSampa (cruzamento de duas vias) | Grátis, oficial, offline e reproduzível; Nominatim erra cruzamentos e Google tem custo e restrição de uso |
| 05/11/2026 | Ponto sem horário de fim = fim desconhecido (não "em curso") | Em dias antigos o CGE deixou 342 pontos sem encerrar; tratá-los como ativos distorceria duração e mapa ao vivo |
| 04/11/2026 | Dados coletados pelo Actions (HTML bruto e JSON do site) ficam na branch `dados`; a `main` fica só com código. Localmente, `data/raw/` continua fora do git | Histórico da `main` limpo; volume pequeno (~25 MB de backfill + poucos MB/ano). Migrar para Cloudflare R2 se crescer |
| 04/11/2026 | MVP roda no GitHub Actions (cron) gravando JSON no repo; página lê o JSON direto do GitHub. Sem VPS | R$ 0; atraso de 10–30 min aceitável com aviso de "não é alerta oficial". Worker da Cloudflare fica como opção futura para ao vivo de verdade |
| 03/11/2026 | Repositório público desde o início, código sob MIT | Portfólio; dados são públicos e sem informação pessoal |
| 03/11/2026 | Monorepo: coletor e parser em Go (`collector/`), análise em Python (`analysis/`) | Go para o coletor resiliente; Python/DuckDB para a ciência de dados |
| 03/11/2026 | Coleta principal = 1 página por dia (dia anterior) + backfill desde 2005; "ao vivo" fica opcional | O CGE permite consultar datas passadas e cada ponto já traz início e fim (ver docs/fontes/cge.md) |
| 03/11/2026 | Projeto escolhido para o portfólio, desenvolvido separado do de ônibus | Dados públicos sem informação pessoal, custo baixo, temporada de chuva começando |
