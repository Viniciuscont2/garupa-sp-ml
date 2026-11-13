# Documentação das Fontes de Dados Reais — Garupa SP (IA & ML)

## Fontes Públicas Utilizadas (RN04, RT11)
1. **Infosiga SP (Governo do Estado de São Paulo / DETRAN-SP — Licença CC BY 4.0):**
   - **Link:** https://www.infosiga.sp.gov.br/ / https://dadosabertos.sp.gov.br/
   - **Período:** 2019 a 2025 (Treino: 2019–2024 | Teste: 2025).
   - **Escopo e Tratamento:** Leitura em `latin1`, separador `;` e vírgula decimal `,`. Filtrados sinistros confirmados no município de São Paulo envolvendo vítimas de **motocicleta** com desfecho **grave ou fatal**.
2. **INMET (Instituto Nacional de Meteorologia):**
   - **Link:** https://bdmep.inmet.gov.br/ / https://portal.inmet.gov.br/dadoshistoricos
   - **Período:** 2019 a 2025 (Estação A701 - São Paulo Mirante de Santana).
   - **Uso:** Precipitação horária e temperatura agregadas nas 6 faixas horárias de 4h e cálculo das horas de exposição (`horas_exposicao`).
3. **GeoSampa / OpenStreetMap / Metrô SP:**
   - **Link:** https://geosampa.prefeitura.sp.gov.br/ / https://www.openstreetmap.org/
   - **Uso:** Junção espacial das células H3 (resolução 8) com os distritos de São Paulo (`distrito_id`, `distrito_nome`), via de referência e atributos viários.
