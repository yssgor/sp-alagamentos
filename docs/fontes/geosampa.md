# Fonte: GeoSampa — mapas de referência e ocorrências da Defesa Civil

Portal de dados geográficos da Prefeitura de São Paulo: **https://novogeosampa.prefeitura.sp.gov.br/**

Os arquivos foram **baixados à mão** pelo navegador em **11/11/2026** e ficam em `data/ref/` (fora do git, por tamanho). Para refazer o download, siga os passos abaixo; os nomes dos arquivos devem ser os mesmos.

## Como baixar

1. Abrir https://novogeosampa.prefeitura.sp.gov.br/
2. No painel **Layers** (à direita), localizar a camada e clicar no ícone **[i]** ao lado dela.
3. Na janela **Metadata**, usar **Layer download** (dado atual) ou **Série Histórica** (anos anteriores, quando houver).
4. Salvar em `data/ref/geosampa/` ou `data/ref/defesa-civil/` e extrair os `.zip` na mesma pasta.

## Camadas baixadas

| Camada | Arquivo | Conteúdo | Pasta |
|---|---|---|---|
| Logradouro | `SIRGAS_GPKG_logradouronbl.zip` → `.gpkg` | 218.294 trechos de rua: `lg_codlog` (código da via), `lg_tipo`, `lg_titulo`, `lg_prep`, `lg_nome`, faixas de numeração (`lg_ini_par`, `lg_fim_par`, `lg_ini_imp`, `lg_fim_imp`) | `data/ref/geosampa/` |
| Subprefeitura | `subprefeitura_v2.gpkg` | 32 polígonos (`nm_subprefeitura`, `sg_subprefeitura`, regiões 5 e 8) | `data/ref/geosampa/` |
| Distrito | `distrito_municipal_v2.gpkg` | 96 polígonos (`nm_distrito_municipal`, subprefeitura, regiões) | `data/ref/geosampa/` |
| Ocorrências da Defesa Civil — Série Histórica (camada 3.04 Desastres › 3.04.2 Ocorrências) | `SIRGAS_GPKG_riscoocorrencia.zip` → um `.gpkg` por ano, 2013–2026 | Pontos com `data` (sem horário), `ocorrencia` (ALAGAMENTO, INUNDACAO, DESLIZAMENTO, QUEDA DE ARVORE), subprefeitura e coordenada | `data/ref/defesa-civil/` |

Todas em **SIRGAS 2000 / UTM 23S (EPSG:31983)**, coordenadas em metros.

Observações sobre a Série Histórica da Defesa Civil:
- A coluna de subprefeitura muda de nome entre anos (`subprefeit` em 2013, `subpreit` em 2026).
- Totais por ano de alagamento e inundação, conferidos em 11/11/2026: ~7.300 alagamentos e ~5.300 inundações em 2013–2026.
- Os registros vêm de pedidos da população (SIGRC/156), não do monitoramento de vias do CGE. Um ponto pode coincidir com uma residência: **publicar só agregado** (distrito, subprefeitura ou grade).
- Metadados da camada: autor PMSP / SMSU / COMDEC (Coordenadoria Municipal de Defesa Civil); atualização mensal.

## Tentativa anterior pelo WFS (descartada)

Antes do download manual, tentamos baixar a camada de ruas pelo WFS do GeoSampa
(`http://wfs.geosampa.prefeitura.sp.gov.br/geoserver/geoportal/wfs`, camada `geoportal:segmento_logradouro`)
com um workflow do GitHub Actions. O servidor corta respostas grandes e, mesmo em páginas de 1.000 trechos,
quebrava sempre no mesmo ponto (a partir do trecho 99.000), indicando um registro com defeito na camada.
Com o download manual a camada veio completa (218.294 trechos), então o workflow foi removido em 11/11/2026.

## Citação

Fonte: GeoSampa – Prefeitura do Município de São Paulo. Ocorrências: PMSP / SMSU / COMDEC.
