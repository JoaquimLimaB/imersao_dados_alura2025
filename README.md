# Dashboard de Análise de Salários na Área de Dados

Este projeto foi desenvolvido como parte da **Imersão de Dados da Alura 2025** com o objetivo de criar um dashboard interativo para explorar e analisar dados de salários de profissionais da área de dados. O aplicativo, construído com **Streamlit**, permite que os usuários visualizem tendências e padrões salariais de forma dinâmica.

## Descrição do Projeto

O dashboard processa um conjunto de dados sobre salários e apresenta insights valiosos por meio de métricas chave e visualizações gráficas. Os usuários podem filtrar os dados para refinar a análise e focar em detalhes específicos, como cargos, anos, senioridade e localização.

## Funcionalidades

O dashboard oferece uma série de funcionalidades para uma análise de dados completa:

* **Filtros na Barra Lateral**: A interface intuitiva permite filtrar os dados por:

    * Ano

    * Senioridade

    * Tipo de Contrato

    * Tamanho da Empresa

* **Métricas Principais (KPIs)**: Exibição de informações resumidas e importantes sobre os dados filtrados, como:

    * Salário médio anual

    * Salário máximo anual

    * Total de registros de dados

    * O cargo mais frequente

* **Visualizações Gráficas**: Uma variedade de gráficos interativos criados com Plotly, incluindo:

    * **Top 10 cargos por salário médio**: Identifica os cargos com maior remuneração média.

    * **Distribuição de salários**: Um histograma que mostra a concentração de salários.

    * **Proporção de tipos de trabalho**: Um gráfico de pizza que detalha a divisão entre trabalho remoto, híbrido e presencial.

    * **Salário médio de Cientista de Dados por país**: Um mapa-múndi que visualiza a média salarial por país.

* **Tabela de Dados Detalhados**: Uma tabela completa que exibe os dados filtrados, permitindo uma inspeção aprofundada.

## Tecnologias Utilizadas

O projeto foi construído utilizando as seguintes bibliotecas e ferramentas:

* **Python**: A linguagem de programação base.

* **Streamlit**: Framework para a criação da interface web interativa.

* **Pandas**: Essencial para a manipulação e análise do dataset.

* **Plotly Express**: Utilizado para a criação dos gráficos dinâmicos e esteticamente agradáveis.

## Como Executar o Projeto

Para rodar este projeto em sua máquina local, siga os passos abaixo:

1.  **Instalar as bibliotecas necessárias**:
    Abra o terminal ou prompt de comando e execute:

    ```
    pip install streamlit pandas plotly
    ```

2.  **Executar o aplicativo**:
    Certifique-se de que o arquivo Python (`app.py` ou o nome que você usou) está no diretório correto e execute:

    ```
    streamlit run app.py
    ```

Após a execução, o dashboard será aberto automaticamente em seu navegador padrão.