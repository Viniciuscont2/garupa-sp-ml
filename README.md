# Garupa SP · modelo de risco viário (IA e Machine Learning)

Global Solution 2026.2 · CitizenTech · **Inteligência Artificial e Machine Learning** · FIAP, Engenharia de Software.

Link do video: https://youtu.be/tXNhj3zApgE

**Integrantes:**
- Caio Alexandre dos Santos - RM: 558460
 
- Leandro do Nascimento Souza - RM: 558893
 
- Rafael de Mônaco Maniezo - RM: 556079
 
- Vinicius Rozas Panucci de Paula Cont - RM: 555338


A garupa é quem vai junto, de olho em você. Este repositório é a parte de ML do Garupa SP: um modelo treinado com **dados reais e públicos** (Infosiga SP, INMET, GeoSampa, IBGE) que estima **onde e quando** é maior o risco de um sinistro grave ou fatal com moto na capital paulista e entrega a tabela `risco_celula.csv`, carregada pela API em C#.

> Vídeo (até 5 min, YouTube não listado): **a preencher** com o link depois da gravação.

## Ficha da CitizenTech

| Campo | Resposta |
| --- | --- |
| **Nome da CitizenTech** | Garupa SP |
| **Cidade e bairro** | São Paulo, SP. O modelo cobre a capital inteira: 2.044 células de ~0,7 km² nos 96 distritos. |
| **Cidadão beneficiado** | Motociclistas da capital, em especial entregadores por aplicativo. |
| **Problema, em uma frase** | Os motociclistas são o maior grupo de mortes no trânsito da capital paulista (475 de 1.034 em 2025, segundo o Infosiga), a moto bate recorde em 2026, e quem pilota tem pouco apoio para evitar os pontos mais críticos e pedir socorro quando não consegue. |
| **Como funciona** | Um modelo treinado com dados públicos estima o risco por trecho, faixa horária, tipo de dia e chuva. A API serve a tabela; o app mostra os pontos críticos das áreas do motociclista, detecta impacto pelo sensor do celular e, sem resposta em 30 s, registra o SOS e envia um link de acompanhamento aos contatos. |
| **O que cada parte faz** | **ML (este repositório):** gera a tabela de risco. **API (C#/.NET):** serve risco, SOS, acompanhamento e relatos. **App (Expo):** plano do turno, alertas, detecção de queda e SOS. **Vestível (ESP32 no Wokwi):** envia eventos e repete os alertas em luzes. **VM Linux:** hospeda a API. **Cybersecurity:** protege localização, contatos e ficha médica. |
| **Link do repositório** | ML: <https://github.com/Viniciuscont2/garupa-sp-ml> · API: <https://github.com/caio-alex/garupa-sp-api> · App: <https://github.com/mmaniezo/garupa-sp-mobile> · Infra: <https://github.com/Leandrns/garupa-sp-infra> |
| **Indicador de impacto** | **Lift nos 10% melhores:** parcela dos sinistros graves com moto de 2025 que cai nos 10% de células mais bem ranqueadas, contra o baseline histórico. Resultado: **3,2×** com o modelo, **3,1×** com o histórico por célula (empate estatístico; ver Resultados). |
| **ODS conectados** | ODS 3 (meta 3.6), ODS 11 (meta 11.2), ODS 10 e ODS 9. |

O modelo mostra **histórico de sinistros, não garantia**. Não existe "risco individual" por motociclista: perfil e distritos só filtram o que o app exibe.

## Resultados (execução incluída no repositório)

Pergunta de ML: *dado um trecho (célula H3 resolução 8), uma faixa horária (6 de 4 h), um tipo de dia (`util`, `sabado`, `domingo`) e a chuva (`0` ou `1`), qual o risco de um sinistro grave ou fatal com motocicleta?*

| | |
| --- | --- |
| Dados usados | 10.970 sinistros de moto grave ou fatal na capital, 2019–2025 (Infosiga), com chuva do INMET (estação A701) |
| Modelo | XGBoost com objetivo de Poisson; horas de exposição como *offset* |
| Divisão | Treino 2020–2024 (2019 só como histórico) · teste 2025 |
| Hiperparâmetros | 18 combinações de `n_estimators` × `max_depth` × `learning_rate`, validação cruzada **só no treino**, em janela crescente no tempo; melhor: 300 / 3 / 0,10 |
| Teste 2025 | PR-AUC 0,055 (2% das linhas têm sinistro) · lift 3,2× nos 10% melhores · calibração 1,02× |
| Contra o histórico da célula | **Empate estatístico** (diferença de lift dentro do contexto 0,04; IC 95% de −0,12 a 0,24) |
| Contra a média por faixa e tipo de dia | **Supera** (diferença 1,94; IC 95% de 1,60 a 2,24) |
| Chuva | Risco por hora observado em 2025: 0,85× o do tempo seco; o modelo estima 0,89×. O app **não** deve afirmar que chuva aumenta o risco com base neste modelo |

Leitura honesta: o mapa histórico por célula já entrega, neste dado, praticamente o mesmo que o modelo. O ganho do modelo está na forma (um índice para os 36 contextos, com a exposição tratada e suavização entre vizinhas). Detalhes, tabelas, intervalos de confiança, viés das coordenadas ausentes e limites estão em [`ml/RELATORIO_ML.md`](ml/RELATORIO_ML.md).

## Estrutura do repositório

```
.
├── ml/
│   ├── GS_2_semestre_garupa.ipynb   notebook executado, do início ao fim, com os dados reais
│   ├── RELATORIO_ML.md              relatório gerado pelo notebook com os números da execução
│   └── requirements.txt
├── dados/
│   ├── README.md                    fontes, links, períodos e como baixar cada arquivo
│   ├── infosiga/                    CSVs oficiais (~770 MB; não vão para o Git)
│   ├── inmet/                       só a estação A701, 2019–2025
│   ├── infosiga_capital_moto_2019_2025.csv   extrato da capital (versionado, gerado pelo notebook)
│   └── distritos_*.geojson/.json    referência geográfica (GeoSampa e IBGE)
├── saida/
│   ├── risco_celula.csv             tabela de risco no contrato da API (73.584 linhas)
│   ├── risco_celula_metadados.json  versão, hiperparâmetros, métricas e SHA-256 dos arquivos de origem
│   └── avaliacao_garupa_sp_ml.png   gráficos de treino × teste, baselines e overfitting
└── .github/workflows/executar-ml.yml   executa o notebook no GitHub Actions
```

## Como executar

Requer Python 3.11 ou superior.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    |    Linux/macOS: source .venv/bin/activate
pip install -r ml/requirements.txt jupyter nbconvert ipykernel
```

1. **Dados.** Se a pasta `dados/infosiga/` já tem os CSVs (ou existe o extrato `dados/infosiga_capital_moto_2019_2025.csv`), pule este passo. Senão, baixe `sinistros` e `pessoas` do [Infosiga](https://infosiga.detran.sp.gov.br/) (aba **Dados Abertos**) e, de preferência, os CSVs anuais da estação **A701** do [INMET](https://portal.inmet.gov.br/dadoshistoricos). Passo a passo em [`dados/README.md`](dados/README.md).
2. **Rodar.** A partir da pasta `ml/`:

```bash
cd ml
jupyter nbconvert --to notebook --execute GS_2_semestre_garupa.ipynb --inplace
```

   Ou abra o notebook no Jupyter ou no VS Code e use **Run All**. Leva alguns minutos. Na primeira vez ele baixa os polígonos dos distritos (GeoSampa) e a lista de distritos do IBGE para `dados/`.
3. **Conferir.** O notebook gera `saida/risco_celula.csv`, `saida/risco_celula_metadados.json`, `saida/avaliacao_garupa_sp_ml.png` e `ml/RELATORIO_ML.md`.

**O notebook nunca gera nem simula dados.** Se faltar arquivo, ele para com instruções do que baixar; se a base tiver menos de 500 sinistros por ano na capital (amostra ou arquivo incompleto), ele recusa. Sem arquivos do INMET, usa a reanálise da Open-Meteo para a mesma coordenada e **declara isso no relatório**.

O fluxo do GitHub Actions (`executar-ml.yml`) roda o mesmo notebook e guarda os resultados como artefato.

## Como o modelo foi construído

1. **Dados reais:** sinistros e pessoas do Infosiga ligados por `id_sinistro`; chuva horária do INMET agregada em blocos de 4 h (`>= 1 mm` conta como chuva); distritos do GeoSampa com IDs do IBGE.
2. **Preparação:** só a capital e vítimas em moto com lesão grave ou fatal; descarte contado de notificações, registros sem horário, sem coordenada ou fora do município; grade H3 resolução 8; faixa horária, tipo de dia e chuva do bloco.
3. **Exposição:** horas de cada combinação (célula, ano, faixa, tipo de dia, chuva) entram como *offset* de Poisson, para a chuva não parecer segura só por ocorrer em menos horas.
4. **Sem vazamento:** variáveis históricas (média anual da célula, da célula na faixa, das vizinhas e do distrito) usam só anos anteriores ao da linha.
5. **Avaliação:** PR-AUC, recall e lift lado a lado em treino e teste; dois baselines (histórico da célula e média por faixa e tipo de dia); intervalo de confiança por bootstrap de células; discussão de overfitting.

## Integração com a API (`risco_celula.csv`)

Doze colunas: `celula_id`, `centro_lat`, `centro_lon`, `faixa_horaria`, `tipo_dia`, `chuva`, `score`, `percentil`, `via_referencia`, `distrito_id`, `distrito_nome`, `versao_modelo`.

- `score`: índice de risco relativo de 0 a 1 (não é probabilidade absoluta).
- `percentil`: posição da célula **dentro do seu contexto** (faixa, tipo de dia, chuva). A API só devolve `percentil >= 95` em cada contexto, então os 36 contextos têm pontos críticos (112 a 113 cada).
- `distrito_id`: ID do **IBGE**, o mesmo de `GET /distritos`.

Carga na API (a partir do repositório da API):

```bash
dotnet run --project "Garupa API" -- carregar-risco caminho/para/risco_celula.csv
```

O importador valida o arquivo e substitui a tabela de forma transacional. Esse CSV foi importado pelo importador real da API, e `GET /risco` devolveu pontos nos 36 contextos.

## Dados e fontes

| Fonte | Uso | Licença ou acesso |
| --- | --- | --- |
| [Infosiga SP](https://infosiga.detran.sp.gov.br/) (DETRAN-SP) | Sinistros e vítimas, 2019–2025 | CC BY 4.0 |
| [INMET](https://portal.inmet.gov.br/dadoshistoricos), estação A701 | Precipitação e temperatura horárias | Dados abertos |
| [GeoSampa](https://geosampa.prefeitura.sp.gov.br/) | Polígonos dos 96 distritos | Dados abertos |
| [IBGE, localidades](https://servicodados.ibge.gov.br/api/v1/localidades/municipios/3550308/distritos) | IDs dos distritos | Dados abertos |

Nenhum dado pessoal é usado: o Infosiga é público e suas tabelas não trazem nomes. O repositório versiona só um extrato por sinistro (data, hora, local e contagem de vítimas de moto), sem dados das vítimas.

## Limites

- Uma única estação de clima para a cidade inteira.
- Sinistros sem coordenada não entram. Em 2025 a proporção é bem maior (10,3%, contra 1,5% a 3,2% nos outros anos), o que reduz os sinistros do ano de teste.
- Feriados contam como dia útil.
- O modelo não vê obras, mudanças de via ou fiscalização recentes.
- A taxa é por hora do relógio, não por motociclista em circulação.
- O período de treino começa em 2020, porque cada ano precisa de pelo menos um ano anterior de histórico.
