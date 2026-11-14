# Relatório Técnico de Machine Learning — Garupa SP (Índice de Risco Viário)

> Gerado automaticamente pelo notebook `GS_2_semestre_garupa.ipynb` com os números desta execução.

## 1. Problema e dados reais
O Garupa SP precisa saber **onde e quando** o risco de um sinistro grave ou fatal com moto é maior na capital, para o plano do turno e os alertas por localização. A pergunta do modelo: *dado um trecho (célula H3 res. 8, ~0,7 km²), uma faixa horária (6 de 4 h), um tipo de dia (útil, sábado, domingo) e a chuva (0/1), qual o risco de um sinistro grave ou fatal com motocicleta?*

* **Infosiga (DETRAN-SP, CC BY 4.0):** 3 arquivo(s) de sinistros e 3 de pessoas do Infosiga (hashes SHA-256 em `saida/risco_celula_metadados.json`). Sinistros e pessoas ligados por `id_sinistro`; só a capital, 2019–2025; um sinistro conta se tem vítima em moto com lesão grave ou fatal.
* **Clima:** INMET (estação A701, 7 arquivos). Blocos de 4 h; "chuva" = ao menos 1,0 mm no bloco; uma única estação para a cidade inteira.
* **Distritos:** 96 polígonos do GeoSampa, com IDs do IBGE; grade de 2044 células H3.

## 2. Preparação
| Etapa                                                           |   Sinistros |   Descartados na etapa |
|:----------------------------------------------------------------|------------:|-----------------------:|
| Sinistros da capital, 2019–2025, com vítima de moto grave/fatal |       11653 |                      0 |
| Após descartar notificações (não confirmadas)                   |       11653 |                      0 |
| Após descartar sem horário válido                               |       11580 |                     73 |
| Após descartar sem coordenada válida                            |       11181 |                    399 |
| Após descartar coordenada fora do município                     |       11094 |                     87 |
| Após mapear para a grade de células                             |       11091 |                      3 |
| Após descartar blocos sem dado de clima (eventos finais)        |       10970 |                    121 |

* **Coordenadas ausentes:** 3,7% dos sinistros confirmados não têm coordenada válida e foram descartados. Por ano: 2019: 1,5%, 2020: 2,0%, 2021: 3,2%, 2022: 2,8%, 2023: 3,0%, 2024: 2,7%, 2025: 10,3%. **Atenção:** em 2025 a proporção é bem maior que nos demais anos (provavelmente registros ainda sem georreferenciamento); isso reduz os sinistros do ano e pesa principalmente no teste. Por tipo de via:

| tipo_via            |   sinistros |   % sem coordenada |
|:--------------------|------------:|-------------------:|
| VIAS URBANAS        |       10425 |                2.2 |
| ESTRADAS E RODOVIAS |        1090 |                6.2 |
| NAO DISPONIVEL      |         138 |              100   |

  Essas ocorrências ficam **sub-representadas** e o índice pode subestimar o risco onde elas se concentram.
* **Notificações não confirmadas:** Nenhum dos sinistros com vítima de moto grave ou fatal é do tipo NOTIFICACAO, então esta etapa descartou zero (as 108.821 notificações da capital em 2019–2025 não têm vítima de moto grave ou fatal registrada).
* **Exposição:** `horas_exposicao` = horas de cada combinação (célula, ano, faixa, tipo de dia, chuva). Entra no modelo como *offset* de Poisson.
* **Sem vazamento:** treino 2019–2024 e teste 2025; as variáveis históricas de cada ano usam só anos anteriores (por isso 2019 só serve de histórico; o ajuste usa 2020–2024).

## 3. Escolha do modelo
XGBoost com objetivo de Poisson: dados tabulares, positivos raros (2,0% das linhas de teste têm sinistro), relações não lineares e exposição tratada como offset, o que Random Forest não permite.

## 4. Treino e validação cruzada
18 combinações de `n_estimators` ∈ {100, 200, 300}, `max_depth` ∈ {3, 5, 7} e `learning_rate` ∈ {0,03, 0,10}, com validação em janela crescente **só dentro do treino** (valida em 2022, 2023 e 2024). Melhor configuração: `{'n_estimators': 300, 'max_depth': 3, 'learning_rate': 0.1}`, escolhida pelo menor desvio de Poisson na validação (0,1173).

## 5. Resultados: treino, teste e baselines
Treino (2020–2024) × teste (2025):

|                                  |   Treino (2020–2024) |   Teste (2025) |   Gap (treino − teste) |
|:---------------------------------|---------------------:|---------------:|-----------------------:|
| PR-AUC                           |                0.067 |          0.055 |                  0.012 |
| Recall (linhas) no top 10%       |                0.34  |          0.307 |                  0.033 |
| Parcela dos sinistros no top 10% |                0.353 |          0.32  |                  0.033 |
| Lift no top 10%                  |                3.532 |          3.197 |                  0.335 |
| Lift dentro do contexto          |                3.469 |          3.14  |                  0.329 |

Modelo × baselines no teste (2025):

|                                  |   PR-AUC |   Recall (linhas) no top 10% |   Parcela dos sinistros no top 10% |   Lift no top 10% |   Lift dentro do contexto |
|:---------------------------------|---------:|-----------------------------:|-----------------------------------:|------------------:|--------------------------:|
| Modelo (XGBoost Poisson)         |    0.055 |                        0.307 |                              0.32  |             3.197 |                     3.14  |
| Baseline 1 (histórico da célula) |    0.053 |                        0.293 |                              0.306 |             3.064 |                     3.096 |
| Baseline 2 (faixa × tipo de dia) |    0.017 |                        0.062 |                              0.059 |             0.586 |                     1.204 |

Diferença modelo − baseline com intervalo de confiança de 95% (reamostrando células, 200 vezes):

*Modelo − B1 (histórico da célula)*

|                         |   diferença |   IC95% inferior |   IC95% superior |
|:------------------------|------------:|-----------------:|-----------------:|
| PR-AUC                  |      0.0016 |          -0.0002 |           0.0053 |
| Lift global (top 10%)   |      0.1338 |          -0.0318 |           0.3401 |
| Lift dentro do contexto |      0.0446 |          -0.1221 |           0.2389 |

*Modelo − B2 (faixa × tipo de dia)*

|                         |   diferença |   IC95% inferior |   IC95% superior |
|:------------------------|------------:|-----------------:|-----------------:|
| PR-AUC                  |      0.0379 |           0.0335 |           0.0435 |
| Lift global (top 10%)   |      2.6115 |           2.3968 |           2.945  |
| Lift dentro do contexto |      1.9363 |           1.5984 |           2.2395 |

Contra o histórico da célula (B1), o modelo ficou **estatisticamente empatado** com o baseline (diferença no lift dentro do contexto 0,04, IC 95% [-0,12; 0,24]). Contra a média por faixa e tipo de dia (B2), o modelo **superou** o baseline (diferença no lift dentro do contexto 1,94, IC 95% [1,60; 2,24]).

O "lift dentro do contexto" compara só células dentro de cada faixa, tipo de dia e chuva; é a medida principal para "escolher o lugar certo". O lift global mistura contextos com horas diferentes (um contexto de poucas horas tem poucos sinistros por linha mesmo com taxa alta), o que explica o B2 abaixo de 1×. Em 2025 o modelo previu 1,02× o total de sinistros observado (1,00 = calibrado). Gráficos em `saida/avaliacao_garupa_sp_ml.png`.

## 6. Overfitting
A diferença de PR-AUC entre treino e teste (0,012) é pequena: não há sinal relevante de overfitting. Na validação cruzada temporal, a diferença de desvio de Poisson entre validação e treino (gap) foi 0,0019 com `max_depth=3` e 0,0151 com `max_depth=7`; o desvio de validação foi 0,1185 e 0,1184. Árvores mais fundas ajustam melhor o treino sem melhorar a validação, o que indica memorização: por isso a escolha por validação temporal. O melhor modelo usa `max_depth=3`.

## 7. Conclusão e leitura para o cidadão
* **O que o modelo acrescenta além do mapa histórico:** Contra o histórico da célula (B1), o modelo ficou estatisticamente empatado com o baseline (diferença no lift dentro do contexto 0,04, IC 95% [-0,12; 0,24]). Contra a média por faixa e tipo de dia (B2), o modelo superou o baseline (diferença no lift dentro do contexto 1,94, IC 95% [1,60; 2,24]). Na prática, o mapa histórico por célula já entrega, neste dado, praticamente o mesmo que o modelo: o ganho do modelo está na forma (um índice para os 36 contextos, com a exposição tratada e suavização entre vizinhas) e não em apontar lugares melhores.
* **Chuva:** O modelo **não** estima risco por hora maior com chuva (razão 0,89×; observado em 2025: 0,85×). Isso é um resultado dos dados, não um erro de exposição, e o app não deve afirmar que chuva aumenta o risco com base neste modelo. Atenção: a taxa é por hora do relógio, não por motociclista em circulação; com chuva circulam menos motos, então este dado não prova que a chuva é mais segura nem mais perigosa para quem está pilotando.
* **O que ele não diz:** não é risco individual de nenhum motociclista (perfil e distritos só filtram o que o app mostra); não prevê o **dia** do sinistro, só o risco relativo de lugar e contexto; usa histórico de 2019–2024 e não vê obras, mudanças de via nem fiscalização recentes; o clima vem de **uma** estação, então chuva localizada não aparece; sinistros sem coordenada não entram; feriados contam como dia útil.
* **Como o app deve falar:** "região com histórico de sinistros graves com moto neste horário", nunca "vai acontecer aqui". O `score` é um índice relativo de 0 a 1; a maior probabilidade absoluta de pelo menos um sinistro grave em 4 h numa célula é 0,49%.

## 8. Integração com a API
`saida/risco_celula.csv`: 73.584 linhas, 12 colunas do contrato, 2044 células em 96 distritos (IDs do IBGE), 36 contextos, `percentil` calculado **por contexto** (a API devolve só `percentil >= 95` em cada contexto; todos os 36 contextos têm entre 112 e 113 pontos críticos). Carga: `dotnet run --project "Garupa API" -- carregar-risco saida/risco_celula.csv`.
