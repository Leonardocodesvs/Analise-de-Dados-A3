Mobilidade e Segurança Rodoviária na Bahia

Projeto A3 · Análise de Dados e Big Data · Engenharia da Computação · UNIFACS · 2026.2

Como os acidentes e suas consequências evoluíram nas rodovias federais da Bahia entre 2023 e 2024? O projeto reúne registros de acidentes, dados de frota e estimativas populacionais para identificar onde as ocorrências se concentram, quais tipos de acidente merecem atenção e como os resultados podem orientar ações preventivas.

Entregas

|Entrega                                                                                                                  |O que contém                                                                                      |
|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
|[Dashboard interativo](Mobilidade%20e%20Seguran%C3%A7a%20Rodovi%C3%A1ria%20%E2%80%94%20Bahia%202023%E2%80%932024.html)   |Indicadores gerais, evolução mensal, análise municipal, causas e tipos, estatísticas e metodologia|
|[Relatório final](https://chatgpt.com/library?file_id=libfile_f02f18a9e9e88191bf884b9959f2973e&account_id=personal)      |Apresentação do projeto, processo de ETL, análise exploratória e recomendações                    |
|[Vídeo de apresentação]Mobilidade e Segurança Rodoviária na Bahia

Projeto A3 · Análise de Dados e Big Data · Engenharia da Computação · UNIFACS · 2026.2

Como os acidentes e suas consequências evoluíram nas rodovias federais da Bahia entre 2023 e 2024? O projeto reúne registros de acidentes, dados de frota e estimativas populacionais para identificar onde as ocorrências se concentram, quais tipos de acidente merecem atenção e como os resultados podem orientar ações preventivas.

Entregas

|Entrega                                                                                                                  |O que contém                                                                                      |
|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
|[Dashboard interativo](Mobilidade%20e%20Seguran%C3%A7a%20Rodovi%C3%A1ria%20%E2%80%94%20Bahia%202023%E2%80%932024.html)   |Indicadores gerais, evolução mensal, análise municipal, causas e tipos, estatísticas e metodologia|
|[Relatório final](https://chatgpt.com/library?file_id=libfile_f02f18a9e9e88191bf884b9959f2973e&account_id=personal)      |Apresentação do projeto, processo de ETL, análise exploratória e recomendações                    |
|[Vídeo de apresentação](https://chatgpt.com/library?file_id=libfile_e2d06916dde081919982943432a1faa8&account_id=personal)|Apresentação narrada de 4 min 51 s com os principais achados e demonstração do dashboard          |

Como abrir o dashboard

1. Baixe o arquivo Mobilidade e Segurança Rodoviária — Bahia 2023–2024.html do projeto.
2. Abra o arquivo no navegador com conexão à internet para carregar a biblioteca Chart.js.
3. Na aba Evolução dos acidentes, selecione um ano e um município. Experimente filtrar Feira de Santana, 2024 e depois abrir Causas e tipos para explorar o mesmo recorte.

O painel usa HTML, CSS, JavaScript e Chart.js. Os dados já estão incluídos no HTML, que pode ser aberto sem configurar um servidor.

Fontes de dados

|Fonte                                                 |Dados usados                                                                                         |
|------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
|Polícia Rodoviária Federal (PRF)                      |Registros de acidentes e vítimas em rodovias federais, 2023 e 2024                                   |
|Secretaria Nacional de Trânsito (SENATRAN)            |Frota registrada por município em dezembro de 2023 e de 2024                                         |
|Instituto Brasileiro de Geografia e Estatística (IBGE)|População municipal. A publicação de 2023 usa o Censo 2022, e a de 2024 traz a estimativa daquele ano|

Metodologia

1. Extração. As bases foram obtidas em CSV, XLS, XLSX e ODS e tratadas com Python e pandas.
2. Transformação e carga. Os registros da PRF foram filtrados para a Bahia, os nomes dos municípios foram padronizados e as fontes foram integradas por município e ano. Os totais de acidentes, mortos e feridos foram reconciliados com os registros da PRF. A base integrada tem 834 linhas, correspondentes a 417 municípios em dois anos.
3. Análise exploratória (EDA). Foram comparados os totais anuais, a evolução mensal, a distribuição municipal, as causas registradas e os tipos de acidente por frequência e gravidade. O painel também inclui estatísticas descritivas e correlações entre variáveis municipais.
4. Recomendações. O projeto propõe cruzar rodovia, quilômetro e localização das ocorrências para identificar trechos recorrentes, orientar vistorias e fiscalização e acompanhar acidentes, mortos e feridos após as ações.

Principais resultados

|Indicador                  |2023 |2024 |
|---------------------------|----:|----:|
|Acidentes registrados      |3.755|4.155|
|Mortos                     |564  |619  |
|Feridos                    |4.690|5.363|
|Mortos a cada 100 acidentes|15,0 |14,9 |

• A PRF registrou 7.910 acidentes no biênio, com alta de 10,7% de 2023 para 2024.
• Os dez municípios com mais ocorrências concentraram 40,9% dos registros. Feira de Santana, Vitória da Conquista e Salvador lideraram o ranking.
• A colisão traseira foi o tipo mais frequente, com 1.287 registros. Entre os tipos com pelo menos 20 ocorrências, a colisão frontal apresentou a maior relação de mortos por acidente, com 50,8 mortes a cada 100 colisões frontais registradas.

Limitações

O recorte cobre os acidentes registrados pela PRF em rodovias federais da Bahia. Frota registrada e população contextualizam as diferenças entre municípios. A exposição ao risco em cada rodovia exige medições do tráfego no trecho. As associações observadas são exploratórias, e o trabalho não desenvolveu um modelo preditivo.

Equipe

Leonardo Lopez Maia, Bernardo Oliveira e Gabriel Matos.
Professor Xavier.|Apresentação narrada de 4 min 51 s com os principais achados e demonstração do dashboard          |

Como abrir o dashboard

1. Baixe o arquivo Mobilidade e Segurança Rodoviária — Bahia 2023–2024.html do projeto.
2. Abra o arquivo no navegador com conexão à internet para carregar a biblioteca Chart.js.
3. Na aba Evolução dos acidentes, selecione um ano e um município. Experimente filtrar Feira de Santana, 2024 e depois abrir Causas e tipos para explorar o mesmo recorte.

O painel usa HTML, CSS, JavaScript e Chart.js. Os dados já estão incluídos no HTML, que pode ser aberto sem configurar um servidor.

Fontes de dados

|Fonte                                                 |Dados usados                                                                                         |
|------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
|Polícia Rodoviária Federal (PRF)                      |Registros de acidentes e vítimas em rodovias federais, 2023 e 2024                                   |
|Secretaria Nacional de Trânsito (SENATRAN)            |Frota registrada por município em dezembro de 2023 e de 2024                                         |
|Instituto Brasileiro de Geografia e Estatística (IBGE)|População municipal. A publicação de 2023 usa o Censo 2022, e a de 2024 traz a estimativa daquele ano|

Metodologia

1. Extração. As bases foram obtidas em CSV, XLS, XLSX e ODS e tratadas com Python e pandas.
2. Transformação e carga. Os registros da PRF foram filtrados para a Bahia, os nomes dos municípios foram padronizados e as fontes foram integradas por município e ano. Os totais de acidentes, mortos e feridos foram reconciliados com os registros da PRF. A base integrada tem 834 linhas, correspondentes a 417 municípios em dois anos.
3. Análise exploratória (EDA). Foram comparados os totais anuais, a evolução mensal, a distribuição municipal, as causas registradas e os tipos de acidente por frequência e gravidade. O painel também inclui estatísticas descritivas e correlações entre variáveis municipais.
4. Recomendações. O projeto propõe cruzar rodovia, quilômetro e localização das ocorrências para identificar trechos recorrentes, orientar vistorias e fiscalização e acompanhar acidentes, mortos e feridos após as ações.

Principais resultados

|Indicador                  |2023 |2024 |
|---------------------------|----:|----:|
|Acidentes registrados      |3.755|4.155|
|Mortos                     |564  |619  |
|Feridos                    |4.690|5.363|
|Mortos a cada 100 acidentes|15,0 |14,9 |

• A PRF registrou 7.910 acidentes no biênio, com alta de 10,7% de 2023 para 2024.
• Os dez municípios com mais ocorrências concentraram 40,9% dos registros. Feira de Santana, Vitória da Conquista e Salvador lideraram o ranking.
• A colisão traseira foi o tipo mais frequente, com 1.287 registros. Entre os tipos com pelo menos 20 ocorrências, a colisão frontal apresentou a maior relação de mortos por acidente, com 50,8 mortes a cada 100 colisões frontais registradas.

Limitações

O recorte cobre os acidentes registrados pela PRF em rodovias federais da Bahia. Frota registrada e população contextualizam as diferenças entre municípios. A exposição ao risco em cada rodovia exige medições do tráfego no trecho. As associações observadas são exploratórias, e o trabalho não desenvolveu um modelo preditivo.

Equipe

Leonardo Lopez Maia, Bernardo Oliveira e Gabriel Matos.
Professor Xavier.
