# Dados do Garupa SP (IA e ML)

**Regra do projeto: só dados reais.** O notebook não gera nem simula dados. Se faltar arquivo, ele para e diz o que baixar.

## Organização da pasta

```
dados/
├── infosiga/   sinistros_*.csv e pessoas_*.csv (oficiais, ~770 MB; NÃO vão para o Git)
├── inmet/      só os 7 CSVs anuais da estação A701 (2019 a 2025, ~6 MB; versionados)
├── infosiga_capital_moto_2019_2025.csv        extrato gerado pelo notebook (versionado)
├── infosiga_capital_moto_2019_2025.meta.json  arquivos de origem (SHA-256), contagens e valores vistos
├── distritos_geosampa_sp.geojson              baixado pelo notebook (referência pública)
└── distritos_ibge_sp.json                     baixado pelo notebook (referência pública)
```

O notebook procura os arquivos em qualquer subpasta de `dados/`: o que importa é o **nome** (`sinistros*`, `pessoas*`, `INMET_*A701*`).

## O que baixar

| Dado | Obrigatório | Onde baixar | Onde colocar |
| --- | --- | --- | --- |
| **Infosiga: sinistros** | Sim | [infosiga.detran.sp.gov.br](https://infosiga.detran.sp.gov.br/), aba **Dados Abertos** | `dados/infosiga/sinistros_*.csv` |
| **Infosiga: pessoas** | Sim | Mesma página | `dados/infosiga/pessoas_*.csv` |
| **INMET: estação A701** | Recomendado | [portal.inmet.gov.br/dadoshistoricos](https://portal.inmet.gov.br/dadoshistoricos) | `dados/inmet/INMET_SE_SP_A701_SAO PAULO - MIRANTE_01-01-AAAA_A_31-12-AAAA.CSV` |

### Infosiga, passo a passo
1. Abra o portal do Infosiga (DETRAN-SP) e entre em **Dados Abertos**.
2. Baixe os arquivos de **sinistros** e de **pessoas**. O site separa por período (nesta entrega: 2015–2021, 2022–2024 e 2025–2026): baixe todos, o notebook junta e remove duplicatas e usa só 2019 a 2025.
3. Coloque os `.csv` em `dados/infosiga/`. A tabela de **veículos** não é usada.
4. Os arquivos oficiais são Latin-1, com `;` como separador e vírgula decimal. O notebook detecta isso sozinho.
5. Esses arquivos são grandes (o Infosiga cobre o estado inteiro) e **não vão para o Git** (`.gitignore`). O notebook grava o **extrato** `infosiga_capital_moto_2019_2025.csv`, pequeno, só com a capital e com vítima de moto grave ou fatal. **Esse extrato é versionado**, para o CI e os colegas rodarem sem os arquivos brutos.

### INMET, passo a passo
1. No portal do INMET, em **Dados Históricos**, baixe os pacotes anuais de 2019 a 2025. Cada pacote traz **todas as estações do país** (cerca de 500 a 600 arquivos por ano).
2. Dentro de cada pacote, fique **só com o arquivo da estação A701** (`INMET_SE_SP_A701_SAO PAULO - MIRANTE_...`) e coloque em `dados/inmet/`. Apague o resto: o notebook só usa a A701.
3. Os horários do INMET são UTC; o notebook converte para o horário de Brasília e trata `-9999` como "sem medição".
4. Sem esses arquivos, o notebook usa a reanálise da **Open-Meteo** (mesma coordenada) e **registra isso no relatório**. É dado real, mas não é medição do INMET; prefira o INMET para atender ao requisito.

### Baixados automaticamente (referência geográfica, públicos)
* `distritos_geosampa_sp.geojson`: polígonos dos 96 distritos (camada `distrito_municipal` do [GeoSampa](https://geosampa.prefeitura.sp.gov.br/)).
* `distritos_ibge_sp.json`: lista dos 96 distritos com os IDs do IBGE ([API de localidades](https://servicodados.ibge.gov.br/api/v1/localidades/municipios/3550308/distritos)). São os mesmos IDs que a API do Garupa SP usa.
* `clima_openmeteo_horario_2019_2025.csv`: só aparece se não houver arquivos do INMET.

## Fontes, links e períodos

| Fonte | Link | Período usado | Uso |
| --- | --- | --- | --- |
| **Infosiga SP** (DETRAN-SP, licença CC BY 4.0) | <https://infosiga.detran.sp.gov.br/> | 2019 a 2025 (os arquivos baixados vão de 2015 a 2026; antes de 2019 só há sinistros fatais e 2026 está incompleto) | Sinistros e vítimas, ligados por `id_sinistro` |
| **INMET**, estação A701 (São Paulo – Mirante de Santana) | <https://portal.inmet.gov.br/dadoshistoricos> | 2019 a 2025 | Precipitação e temperatura horárias |
| **GeoSampa** | <https://geosampa.prefeitura.sp.gov.br/> | Camada vigente | Polígonos dos 96 distritos |
| **IBGE, localidades** | <https://servicodados.ibge.gov.br/api/v1/localidades/municipios/3550308/distritos> | Vigente | IDs dos distritos (município 3550308) |

### Arquivos desta entrega
* **Infosiga** (`dados/infosiga/`): `sinistros_2015-2021.csv`, `sinistros_2022-2024.csv`, `sinistros_2025-2026.csv`, `pessoas_2015-2021.csv`, `pessoas_2022-2024.csv`, `pessoas_2025-2026.csv`. O SHA-256 de cada um fica em `infosiga_capital_moto_2019_2025.meta.json` e em `saida/risco_celula_metadados.json`.
* **INMET** (`dados/inmet/`): um CSV por ano, de `INMET_SE_SP_A701_..._01-01-2019_A_31-12-2019.CSV` a `..._01-01-2025_A_31-12-2025.CSV`.

## O que o notebook faz com os dados
Filtra a capital e vítimas em motocicleta com lesão **grave ou fatal**; descarta notificações não confirmadas e registros sem horário ou sem coordenada válida (contando cada descarte); agrupa em células H3 (res. 8), seis faixas horárias de 4 h e três tipos de dia; liga a chuva do bloco de 4 h; calcula as horas de exposição de cada combinação. O relatório (`ml/RELATORIO_ML.md`) mostra as contagens e o viés das coordenadas ausentes.

## Limites conhecidos
* Uma só estação de clima para a cidade inteira.
* Sinistros sem coordenada não entram (viés mostrado no relatório; 2025 tem proporção bem maior que os outros anos).
* Feriados contam como dia útil.
* O notebook recusa bases com menos de 500 sinistros por ano na capital, porque isso indica amostra ou arquivo incompleto.
* Nenhum dado pessoal: as tabelas do Infosiga não trazem nomes e o repositório versiona só um extrato por sinistro.
