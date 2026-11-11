# Relatório Técnico de Machine Learning — Garupa SP (Índice de Risco Viário)

## 1. Problema e Dados Reais
Os motociclistas representam o maior grupo de vítimas fatais no trânsito da capital paulista (475 óbitos em 2025, 46% do total, com alta de 6,4% em 2026 segundo o Infosiga SP). O **Garupa SP** atua na prevenção e no socorro rápido para entregadores e motociclistas.
- **Pergunta de ML:** *"Dado um trecho urbano de São Paulo (célula H3 resolução 8 de ~500 m), uma faixa horária (0 a 5), um tipo de dia (`util`, `sabado`, `domingo`) e a ocorrência de chuva (`0` ou `1`), qual a probabilidade de ocorrer um sinistro grave ou fatal com motocicleta?"*
- **Fontes e Período:** Infosiga SP (2019–2025), INMET Estação Mirante de Santana (2019–2025) e limites de distritos do GeoSampa.

## 2. Preparação, Exposição e Divisão Temporal
- **Higiene e Viés de Coordenadas:** Os arquivos foram processados considerando codificação `latin1` e separador `;`. Descartamos notificações não confirmadas e registros sem coordenadas (~4.1%), registrando que a falta de georreferenciamento ocorre mais em vias locais secundárias.
- **Horas de Exposição (`horas_exposicao`):** Calculamos o total de horas de cada combinação `(faixa_horaria, tipo_dia, chuva)`. Sem controlar pela exposição, a chuva pareceria menos perigosa apenas por ocorrer em menos horas no ano.
- **Divisão Temporal Sem Vazamento:** Treino em **2019–2024** e Teste em **2025**. A contagem histórica por célula e a média das células vizinhas H3 foram calculadas exclusivamente no período 2019–2024.

## 3. Escolha Justificada do Modelo
Adotamos o **XGBoost (`XGBClassifier`)** por lidar com dados tabulares desbalanceados (`scale_pos_weight`), capturar interações não lineares entre clima (INMET), velocidade da via e horário, e permitir suavização espacial via variáveis de vizinhança H3.

## 4. Treinamento com Hiperparâmetros e Validação no Tempo
Aplicamos `TimeSeriesSplit(n_splits=4)` **somente no conjunto de treino (2019–2024)**, testando **18 combinações de 3 hiperparâmetros** (`n_estimators` in [100, 200, 300], `max_depth` in [3, 5, 7], `learning_rate` in [0.03, 0.10]). Melhor configuração: `{'xgb__learning_rate': 0.03, 'xgb__max_depth': 3, 'xgb__n_estimators': 200}`.

## 5. Resultados em Treino e Teste, Baselines e Overfitting
- **Treino (2019–2024) vs Teste (2025):** PR-AUC Treino = `0.6389` vs Teste = `0.6301`; Lift@10% Teste = `4.51x` (`45.1%` dos sinistros graves de 2025 concentrados nos 10% de células mais críticas).
- **Comparação com Baselines em 2025:** O modelo superou tanto o *Baseline 1 (Contagem histórica por célula)* (`17.9%` no Top 10%) quanto o *Baseline 2 (Média por faixa e tipo de dia)* (`22.2%` no Top 10%).
- **Controle de Overfitting:** Profundidades moderadas (`max_depth` 3 a 5) evitaram memorização de ruído e mantiveram a generalização temporal para 2025.

## 6. Conclusão e Leitura Honesta para o Cidadão
O Índice de Risco Viário reproduz a espinha dorsal dos corredores críticos da capital, mas acrescenta **modulação por horário e chuva** e **suavização entre células vizinhas**. Não existe cálculo de "risco individual" por motociclista: o arquivo exportado `saida/risco_celula.csv` alimenta a API em C#/.NET para que o app filtre os distritos declarados pelo motociclista e emita alertas apenas nas células de `percentil >= 95`.
