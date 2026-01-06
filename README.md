# Machine Learning - Repositório de Algoritmos e Modelos

Este repositório contém uma coleção de algoritmos, modelos estatísticos e técnicas de análise de dados implementados principalmente em R, com algumas implementações em Python. O conteúdo está organizado por categoria de técnica ou modelo, cada uma contendo scripts, dados de exemplo, projetos RStudio e documentação.

## Estrutura do Repositório

### clustering_algorithms

Algoritmos de agrupamento (clustering) não supervisionados. Contém implementações de métodos hierárquicos e não hierárquicos.

**Conteúdo:**
- Scripts de cluster hierárquico com métodos: single linkage, complete linkage, average linkage e Ward's method
- Comparação de dendrogramas usando o pacote dendextend
- Implementações de K-means
- DBSCAN para detecção de clusters de densidade
- Scripts em R e Python (cluster_2022)
- Dados de exemplo: alunos_pap.csv, notas_categ.xlsx

**Arquivos principais:**
- `1_Nao_supervisionado_USP.R` - Cluster hierárquico com múltiplos métodos
- `2_Nao_supervisionado_USP.R` - Comparação entre métodos hierárquicos, K-means e DBSCAN
- `cluster_2022/Script_Cluster.py` - Implementação em Python

**Pacotes utilizados:** tidyverse, cluster, dendextend, factoextra, fpc, gridExtra, readxl

---

### correspondence_analysis_algorithms

Análise de Correspondência Simples (ANACOR) e Análise de Correspondência Múltipla (ACM). Técnicas para análise de dados categóricos e tabelas de contingência.

**Conteúdo:**
- Abordagem teórica de ANACOR e ACM
- Exercícios práticos
- Scripts suplementares
- Dados de exemplo: perfil_investidor, gestao_municipal, covid_america_weekly, symptoms

**Arquivos principais:**
- `SCRIPT - Abordagem Teórica ANACOR.R` - Fundamentos teóricos de ANACOR
- `SCRIPT - Abordagem Teórica ACM.R` - Fundamentos teóricos de ACM
- `SCRIPT - Exercícios.R` - Exercícios práticos
- `SCRIPT - Suplementar.R` - Material complementar

**Pacotes utilizados:** plotly, tidyverse, ggrepel, sjPlot, knitr, kableExtra, FactoMineR, cabootcrs

---

### crawler_with_r_language

Web scraping e extração de dados da web usando R. Implementações de crawlers para coleta automatizada de informações.

**Conteúdo:**
- Scripts de web scraping usando rvest e httr
- Exemplos de extração de dados de páginas web
- Notebook R Markdown com exemplos práticos

**Arquivos principais:**
- `Scrip_web_scraping.Rmd` - Notebook com exemplos de web scraping
- `Scrip_web_scraping.nb.html` - Versão HTML do notebook

**Pacotes utilizados:** httr, rvest, dplyr

---

### decision_tree_algorithm

Algoritmos de árvore de decisão para classificação e regressão. Inclui implementações com avaliação de overfitting e técnicas de poda.

**Conteúdo:**
- Primeiro contato com árvores de decisão
- Avaliação de overfitting (treino vs teste)
- Grid search para otimização de hiperparâmetros
- Pós-poda de árvores
- Cálculo de Gini e entropia
- Dados de exemplo: titanic, EPA_19_cars, HAR (Human Activity Recognition)

**Arquivos principais:**
- `OMML1_script01-Primeiro_contato_com_arvores.R` - Introdução às árvores de decisão
- `OMML1_script02-Algoritmo_avaliacao_overfitting.R` - Avaliação de modelos
- `OMML1_ex01_grid_search_manual.R` - Grid search manual
- `OMML_ex01_gini_e_entropia.xlsx` - Exercício de Gini e entropia

**Resultados documentados:**
- Acurácia treino: 98%, Acurácia teste: 81%
- Métricas ROC, Sensibilidade e Especificidade para treino e teste
- Análise de complexidade da árvore e poda

---

### linear_multiple_regression_algorithms

Regressão linear simples e múltipla. Modelos de regressão com diagnóstico de pressupostos, transformações e validação.

**Conteúdo:**
- Regressão linear simples
- Regressão linear múltipla
- Diagnóstico de pressupostos (normalidade, homocedasticidade, multicolinearidade)
- Transformações (Box-Cox)
- Scripts auxiliares
- Implementação em Python (analise_de_regressao_simples_e_múltipla_python)
- Trabalho prático (tp_regressao_linear)

**Estrutura:**
- `aula_1/` - Conteúdo introdutório
- `aula_2/` - Conteúdo avançado com scripts auxiliares adicionais
- `analise_de_regressao_simples_e_múltipla_python/` - Implementação em Python

**Dados de exemplo:** bebes.RData, corrupcao.RData, empresas.RData, paises.RData, salarios.RData, planosaude.Rdata, saeb_rend.rdata, tempodist.rdata

**Arquivos principais:**
- `01 - SCRIPT - Regressão Simples e Múltipla.R` - Script principal
- `script auxiliar 1.R`, `script auxiliar 2.R`, `script auxiliar 3.R` - Scripts complementares

---

### models_for_count_data_algorithms

Modelos estatísticos para dados de contagem. Implementações de modelos Poisson, Binomial Negativo e suas variações com zero-inflação.

**Conteúdo:**
- Distribuição Poisson
- Modelo Binomial Negativo (BNEG)
- Modelo Poisson com Zero-Inflação (ZIP)
- Modelo Binomial Negativo com Zero-Inflação (ZINB)
- Máxima verossimilhança
- Scripts adicionais para análise de contagem

**Arquivos principais:**
- `03 - SCRIPT - Modelos para Dados de Contagem.R` - Script principal
- `script adicional contagem 01.R` - Material complementar 1
- `script adicional contagem 02.R` - Material complementar 2

**Dados de exemplo:** corruption.RData, com planilhas Excel de máxima verossimilhança para cada modelo

**Pacotes utilizados:** plotly, tidyverse, knitr, kableExtra, reshape2, ggrepel, fastDummies, lmtest, splines, jtools, questionr, MASS, pscl, overdisp, magick, cowplot, beepr

---

### multilevel_modeling_algorithms

Modelagem multinível (Hierarchical Linear Modeling - HLM). Modelos para dados hierárquicos e aninhados.

**Conteúdo:**
- Modelagem HLM2 (dois níveis)
- Modelagem HLM3 (três níveis)
- Modelos multinível para dados de contagem com zero-inflação
- Modelos multinível logísticos
- Scripts complementares para HLM2 e HLM3
- Análise de dados de coração (SCRIPT HEART)

**Arquivos principais:**
- `04 - SCRIPT - Modelagem Multinível HLM3.R` - Script principal HLM3
- `script hlm2 complementar_2.R` - Material complementar HLM2
- `script hlm3 complementar.R` - Material complementar HLM3
- `Multinível Contagem com Zero-Inflation/` - Modelos de contagem multinível
- `Multinivel Logistico/` - Modelos logísticos multinível

**Dados de exemplo:** tempo_estudante_escola.RData

**Pacotes utilizados:** plotly, tidyverse, reshape2, knitr, kableExtra, nlme, lmtest, fastDummies, msm, lmeInfo, jtools

---

### multinomial_logistic_regression_algorithms

Regressão logística binária e multinomial. Modelos para variáveis dependentes categóricas.

**Conteúdo:**
- Regressão logística binária (conceitos teóricos e prática)
- Regressão logística multinomial
- Curva sigmóide e função logit
- Avaliação de modelos (ROC, sensibilidade, especificidade)
- Scripts adicionais
- Versão 2.0 dos modelos (modelos_2.0/)

**Arquivos principais:**
- `modelos_logisticos_binarios_e_multinomiais.R` - Script principal
- `script_adicional_logistica_01.R` - Material complementar
- `instalacao_de_pacotes.R` - Instalação de dependências

**Dados de exemplo:** Atrasado.rdata, AtrasadoMultinomial.RData, challenger.RData, dados_fidelidade.RData, Sigmóide.xlsx

**Pacotes utilizados:** plotly, tidyverse, knitr, kableExtra, fastDummies, rgl, car, reshape2, jtools, lmtest, caret, pROC, ROCR, nnet, magick, cowplot

---

### operational_research_and_optimization_models_algorithms

Pesquisa operacional e modelos de otimização. Aplicação Shiny para programação linear.

**Conteúdo:**
- Aplicação Shiny para resolução de problemas de programação linear
- Interface web interativa
- Deploy para Google Cloud Platform (GCP)

**Arquivos principais:**
- `app.R`, `server.R`, `ui.R` - Aplicação Shiny
- `INSTRUÇÕES DE UTILIZAÇÃO.txt` - Instruções de instalação e uso
- `README.md` - Instruções de deploy para GCP

**Pacotes utilizados:** shiny, lpSolve, lpSolveAPI, writexl, readxl

**Instruções de uso:**
1. Instalar bibliotecas: shiny, lpSolve, lpSolveAPI, writexl, readxl
2. Abrir projeto PL_Shiny.Rproj no RStudio
3. Executar app.R ou server.R (Run App)

---

### other_machine_learning_models

Outros modelos de machine learning avançados. Técnicas de ensemble e redes neurais.

**Conteúdo:**
- **Aula 1:** Árvores de regressão, Redes Neurais Artificiais (RNA), Perceptron, Avaliação de overfitting
- **Aula 2:** Bootstrapping, Bagging, Boosting, XGBoosting

**Estrutura:**
- `aula_1/` - OMML1 (árvores), OMML3 (redes neurais)
- `aula_2/` - OMML2 (ensemble methods)

**Arquivos principais:**
- `OMML1_script01-Primeiro_contato_com_arvores.R` - Árvores de decisão
- `OMML1_script02-Algoritmo_avaliacao_overfitting.R` - Overfitting
- `OMML2_script02_bootstrapping.R` - Bootstrapping
- `OMML2_script03_bagging_v2.R` - Bagging
- `OMML2_script04_boosting_manual.R` - Boosting
- `OMML2_script05_xgboosting.R` - XGBoosting
- `OMML3_script01_RNA_ilustracao.R` - Introdução a RNA
- `OMML3_script02_neural_networks.R` - Redes neurais
- `OMML3_script03_rna_har.R` - RNA para reconhecimento de atividade humana

---

### principal_component_analysis_algorithm

Análise de Componentes Principais (PCA) e Análise Fatorial. Técnicas de redução de dimensionalidade.

**Conteúdo:**
- Abordagem teórica de PCA
- Exercícios práticos
- Scripts específicos para diferentes bases de dados
- Visualizações 3D de componentes principais

**Arquivos principais:**
- `SCRIPT - Abordagem Teórica.R` - Fundamentos teóricos
- `SCRIPT - Prática.R` - Exercícios práticos
- `SCRIPT - Exercícios.R` - Exercícios adicionais
- `SCRIPT - atlasambiental.R` - Análise específica do atlas ambiental

**Dados de exemplo:** atlasambiental.RData, cereais.RData, mapa_sp.RData, notasfatorial.RData, percepcao_lojas.RData

**Pacotes utilizados:** tidyverse, knitr, kableExtra, car, rgl, gridExtra, PerformanceAnalytics, reshape2, rayshader, psych, pracma, polynom, rqPen, ggrepel

---

### spatial_analysis_algorithms

Análise espacial e geoestatística. Trabalho com shapefiles, autocorrelação espacial e visualização de dados geográficos.

**Conteúdo:**
- Trabalho com shapefiles (SP, SC, BA, Centro-Oeste, Mercosul, Mundo)
- Autocorrelação espacial
- Análise de vizinhança
- Distância social
- Raster e relevos
- Estatística espacial descritiva (ESDA)
- Scripts de visualização

**Arquivos principais:**
- `SCRIPT - shapefiles.R` - Manipulação de shapefiles
- `SCRIPT - sf e sp.R` - Uso de pacotes sf e sp
- `SCRIPT - Modos de Visualização.R` - Visualizações espaciais
- `SCRIPT - raster.R` - Análise de dados raster
- `SCRIPT - Caso.R` - Caso de estudo
- `SCRIPT - Vizinhancas_e_esda.R` - Vizinhanças e ESDA
- `SCRIPT_distsocial.R` - Distância social
- `script auxiliar aula 01.R` - Material complementar

**Dados geográficos:**
- Shapefiles: estado_sp, municipio_sp, sc_state, shapefile_ba, shapefile_centrooeste, shapefile_mercosul, shapefile_mundo
- Raster: raster_sp/
- Dados: dados_ba.RData, dados_sc.RData, dados_sp.RData, dados_centro_oeste.RData, shoppings.RData

**Visualizações:** Múltiplos arquivos PNG de mapas, gráficos e um vídeo (resutado1_sc.mp4)

**Referência:** Link para tutorial sobre autocorrelação espacial e correlogramas no R

---

### text_mining_sentiment_analysis_and_nlp

Mineração de texto, análise de sentimento e Processamento de Linguagem Natural (NLP). Técnicas para análise de texto e classificação de sentimento.

**Conteúdo:**
- **Aula 1:** Text Mining - tokenização, análise de frequência, n-grams, visualizações de texto
- **Aula 2:** NLP - classificação de sentimento, validação de modelos, processamento avançado

**Estrutura:**
- `aula_1/` - TextMining1.R a TextMining4.R
- `aula_2/` - NLP1.R, NLP2.R, dados de treino e validação do Twitter

**Arquivos principais:**
- `TextMining1.R` a `TextMining4.R` - Scripts de mineração de texto
- `NLP1.R`, `NLP2.R` - Scripts de NLP
- `twitter_training.csv`, `twitter_validation.csv` - Dados do Twitter para análise de sentimento

**Deploy:** Instruções para deploy no Google Cloud Platform

---

### time_series_analysis_algorithms

Análise de séries temporais. Modelos de previsão, decomposição e análise de padrões temporais.

**Conteúdo:**
- Criação e manipulação de séries temporais
- Modelos simples de previsão
- Modelos de decomposição
- Análise de tendências e sazonalidade
- Scripts de instalação de pacotes

**Estrutura:**
- `aula_1.R` - Introdução a séries temporais
- `aual_4/` - Modelos de previsão e decomposição (contém planilhas Excel e scripts R)

**Arquivos principais:**
- `aula_1.R` - Script introdutório
- `script_pacotes.R` - Instalação de pacotes
- `aual_4/` - Contém scripts e planilhas: pib.xlsx, passageiros.xlsx, Modelos Simples de Previsao de ST Alunos.xlsx, Modelos de Decomposicao ST Alunos.xlsx, manchas.xlsx, energia.xlsx, covid.xlsx, basepetr4.xlsx, ambev.xlsx, Aula 1 Script R ST ESALQ.R

**Dados de exemplo:** births.RData, kings.RData, rain.RData, skirts.RData, souvenir.RData

**Nota:** Contém pasta __MACOSX com arquivos de metadados do macOS

---

## Características Gerais

### Linguagens Utilizadas
- **R:** Maioria dos projetos, usando RStudio (.Rproj)
- **Python:** Algumas implementações em clustering_algorithms e linear_multiple_regression_algorithms
- **R Markdown:** Notebooks e documentação em alguns projetos

### Estrutura Comum dos Projetos
- Scripts de instalação de pacotes (geralmente nomeados como "SCRIPT - Instalação de Pacotes.R" ou similar)
- Scripts teóricos e práticos separados
- Dados de exemplo em formato .RData, .csv, .xlsx
- Projetos RStudio (.Rproj) para organização

### Pacotes R Mais Utilizados
- **Manipulação de dados:** tidyverse, dplyr, readxl, writexl
- **Visualização:** ggplot2, plotly, gridExtra
- **Modelagem:** caret, nnet, nlme, MASS, pscl
- **Análise estatística:** lmtest, psych, PerformanceAnalytics
- **Formatação:** knitr, kableExtra
- **Específicos:** cluster, dendextend, factoextra, FactoMineR, rvest, shiny

### Observações
- Alguns arquivos contêm caracteres especiais nos nomes (ex: "Instalaç╞o" ao invés de "Instalação"), provavelmente devido a problemas de codificação
- Pasta __MACOSX presente em alguns diretórios (metadados do macOS, pode ser ignorada)
- Arquivos :Zone.Identifier foram removidos (eram metadados do Windows de arquivos baixados)

---

## Uso

Cada pasta contém projetos independentes. Para utilizar:

1. Abrir o arquivo .Rproj correspondente no RStudio
2. Executar o script de instalação de pacotes (se existir)
3. Executar os scripts principais na ordem sugerida (geralmente teórico antes de prático)
4. Ajustar caminhos de dados se necessário (alguns scripts podem ter caminhos relativos)

Para projetos Shiny (operational_research_and_optimization_models_algorithms), seguir as instruções específicas no arquivo INSTRUÇÕES DE UTILIZAÇÃO.txt.

