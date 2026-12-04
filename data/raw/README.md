Tabela de referência de códigos. Versão V05257, extraída a 04-12-2026. UTF-16 LE, 9 linhas de cabeçalho. Níveis: 5 = município (308), 6 = freguesia (3 394). Código do município com 7 caracteres = NUTS III (3) + DICO (4). Tratar códigos como texto.

Ficheiros originais, tal como foram descarregados. **Nunca se editam à mão.** Toda a limpeza é feita em scripts ou no Power Query e o resultado vai para `data/clean`.

Convenção de nomes: `fonte_tema_AAAA-MM-DD.ext` (data da descarga).

## Registo

| # | Ficheiro | Fonte | O que contém | URL | Data de descarga | Licença | Notas |
|---|----------|-------|--------------|-----|------------------|---------|-------|
| 1 | `ine_municipios_nuts2024_2026-12-04.csv` | INE (SMI) | Códigos e nomes de municípios (DICO), distritos e NUTS I/II/III, versão NUTS 2024 | https://smi.ine.pt/Versao/Detalhes/5257 | 2026-12-04 | Reutilização livre com citação do INE | **Tabela de referência de códigos.** 308 municípios esperados. |
| 2 | `ine_vendas_m2_trimestral_2026-12-04.csv` | INE | Valor mediano das vendas por m² de alojamentos familiares, últimos 12 meses, por município, trimestral | https://www.ine.pt (Base de dados › Estatísticas de preços da habitação ao nível local) | 2026-12-04 | Reutilização livre com citação do INE | Escolher a versão NUTS 2024. Código do indicador: _preencher_. |
| 3 | `ine_rendas_m2_anual_2026-12-04.csv` | INE | Valor mediano das rendas por m² de novos contratos de arrendamento, por município, anual | https://www.ine.pt/xurl/indx/0012600/PT | 2026-12-04 | Reutilização livre com citação do INE | Indicador 0012600, NUTS 2024. Ver limitações (quebra de série em 2026). |
| 4 | `ine_rendas_m2_trimestral_2026-12-04.csv` | INE | Igual ao anterior, últimos 12 meses, trimestral (se disponível ao nível do município) | https://www.ine.pt (Estatísticas de Rendas da Habitação ao nível local) | 2026-12-04 | Reutilização livre com citação do INE | Opcional, mas necessário para média móvel de 4 trimestres. Código: _preencher_. |
| 5 | `pordata_ganho_medio_mensal_2026-12-04.xlsx` | PORDATA (dados INE, Quadros de Pessoal) | Ganho médio mensal dos trabalhadores por conta de outrem, por município, anual | https://www.pordata.pt (Municípios › Emprego e mercado de trabalho) | 2026-12-04 | Uso livre com citação (PORDATA e INE) | Por local de trabalho. Último ano disponível: _preencher_. |
| 6 | `pordata_populacao_residente_2026-12-04.xlsx` | PORDATA (dados INE, Estimativas) | População residente, por município, anual | https://www.pordata.pt (Municípios › População) | 2026-12-04 | Uso livre com citação (PORDATA e INE) | |
| 7 | `insideairbnb_lisboa_listings_2026-12-04.csv.gz` | Inside Airbnb | Anúncios de Lisboa: preço, coordenadas, tipo, bairro | https://insideairbnb.com/get-the-data/ | 2026-12-04 | CC BY 4.0 | Data do snapshot: _preencher_. Usar `listings.csv.gz` (detalhado). |
| 8 | `insideairbnb_lisboa_neighbourhoods_2026-12-04.geojson` | Inside Airbnb | Polígonos dos bairros de Lisboa | https://insideairbnb.com/get-the-data/ | 2026-12-04 | CC BY 4.0 | |
| 9 | `insideairbnb_porto_listings_2026-12-04.csv.gz` | Inside Airbnb | Anúncios do Porto | https://insideairbnb.com/get-the-data/ | 2026-12-04 | CC BY 4.0 | Data do snapshot: _preencher_. A área "Porto" inclui vários municípios. |
| 10 | `insideairbnb_porto_neighbourhoods_2026-12-04.geojson` | Inside Airbnb | Polígonos dos bairros do Porto | https://insideairbnb.com/get-the-data/ | 2026-12-04 | CC BY 4.0 | |
| 11 | `turismo_rnal_2026-12-04.csv` | Turismo de Portugal (via dados.gov.pt) | Estabelecimentos de Alojamento Local (RNAL) | https://dadosabertos.turismodeportugal.pt/datasets/turismoportugal::estabelecimentos-de-alojamento-local | 2026-12-04 | Não especificada no dados.gov.pt | Última atualização indicada: 13/04/2026. |
| 12 | `ip_estacoes_apeadeiros_2026-12-04.xlsx` (+ `.zip` com shapefile) | Infraestruturas de Portugal (via dados.gov.pt) | Estações e apeadeiros ferroviários | https://dados.gov.pt/en/datasets/estacoes-e-apeadeiros | 2026-12-04 | _preencher_ | Coordenadas em PT-TM06/ETRS89. Última atualização: 15/05/2024. |
| 13 | `cml_estacoes_metro_2026-12-04.geojson` | Câmara Municipal de Lisboa | Estações de metro de Lisboa | https://dados.cm-lisboa.pt/dataset/estacoes-de-metro | 2026-12-04 | CC0 | |
| 14 | `metroporto_gtfs_2026-12-04.zip` | Metro do Porto / Open Data Porto | GTFS (usar `stops.txt`) | https://dados.gov.pt (pesquisar "Metro do Porto GTFS") | 2026-12-04 | _preencher_ | |
| 15 | `dgt_caop_freguesias_2026-12-04.gpkg` | DGT, Carta Administrativa Oficial de Portugal | Limites oficiais de freguesias e municípios, com códigos DICOFRE | https://www.dgterritorio.gov.pt (CAOP) | 2026-12-04 | _preencher_ | Fonte adicional, para ligar anúncios e estações a freguesias/municípios por coordenadas. |

## Ficheiros grandes

Se algum ficheiro passar de 50 MB (o GitHub recusa acima de 100 MB), não entra no repositório: fica listado aqui, no `.gitignore`, e com instruções para o descarregar.
