# Mobilidade e Segurança Rodoviária na Bahia

**Projeto A3 · Análise de Dados e Big Data · Engenharia da Computação ·
UNIFACS · 2026.2**

## Sobre o projeto

Como os acidentes e suas consequências evoluíram nas rodovias federais
da Bahia entre 2023 e 2024?

Este projeto reúne registros de acidentes, dados de frota e estimativas
populacionais para identificar onde as ocorrências se concentram, quais
tipos de acidente merecem atenção e como os resultados podem orientar
ações preventivas.

## Fontes de dados

  -----------------------------------------------------------------------
  Fonte                               Dados utilizados
  ----------------------------------- -----------------------------------
  Polícia Rodoviária Federal (PRF)    Registros de acidentes e vítimas em
                                      rodovias federais, 2023 e 2024

  Secretaria Nacional de Trânsito     Frota registrada por município em
  (SENATRAN)                          dezembro de 2023 e de 2024

  Instituto Brasileiro de Geografia e População municipal: Censo 2022
  Estatística (IBGE)                  (publicação de 2023) e estimativas
                                      populacionais de 2024
  -----------------------------------------------------------------------

## Metodologia

1.  **Extração:** as bases foram obtidas em formatos CSV, XLS, XLSX e
    ODS e tratadas com Python e pandas.
2.  **Transformação e carga:** os registros da PRF foram filtrados para
    a Bahia, os nomes dos municípios foram padronizados e as fontes
    foram integradas por município e ano. Os totais de acidentes, mortos
    e feridos foram reconciliados com os registros da PRF. A base
    integrada possui 834 linhas, correspondentes a 417 municípios em
    dois anos.
3.  **Análise exploratória (EDA):** foram comparados os totais anuais, a
    evolução mensal, a distribuição municipal, as causas registradas e
    os tipos de acidente por frequência e gravidade. Também foram
    exploradas estatísticas descritivas e correlações entre variáveis
    municipais.
4.  **Recomendações:** propõe-se cruzar rodovia, quilômetro e
    localização das ocorrências para identificar trechos recorrentes,
    orientar vistorias e fiscalização e acompanhar acidentes, mortos e
    feridos após as ações.

## Principais resultados

  Indicador                        2023    2024
  ----------------------------- ------- -------
  Acidentes registrados           3.755   4.155
  Mortos                            564     619
  Feridos                         4.690   5.363
  Mortos a cada 100 acidentes      15,0    14,9

-   A PRF registrou **7.910 acidentes** no biênio, com aumento de
    **10,7%** de 2023 para 2024.
-   Os dez municípios com mais ocorrências concentraram **40,9%** dos
    registros. Feira de Santana, Vitória da Conquista e Salvador
    lideraram o ranking.
-   A colisão traseira foi o tipo mais frequente, com **1.287
    registros**.
-   Entre os tipos com pelo menos 20 ocorrências, a colisão frontal
    apresentou a maior relação de mortos por acidente: **50,8 mortes a
    cada 100 colisões frontais registradas**.

## Limitações

O recorte considera os acidentes registrados pela PRF em rodovias
federais da Bahia. Os dados de frota registrada e população são
utilizados para contextualizar diferenças entre municípios. A exposição
ao risco em cada rodovia depende de medições do tráfego no trecho. As
associações observadas são exploratórias; o trabalho não desenvolveu um
modelo preditivo.

## Tecnologias e ferramentas

-   Python
-   pandas
-   HTML
-   CSS
-   JavaScript
-   Chart.js

## Equipe

-   Leonardo Lopez Maia
-   Bernardo Oliveira
-   Gabriel Matos

**Professor:** Xavier
