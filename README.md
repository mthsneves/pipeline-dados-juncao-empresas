# Pipeline de ETL Simples com Python

Este projeto implementa um pipeline de ETL para unificar dados de arquivos .csv e .json. Foi construído com Python puro e Orientação a Objetos como parte de um estudo em Engenharia de Dados.

### O que o pipeline faz:

* Extrai dados de um arquivo CSV e um JSON.
* Limpa, padroniza e combina as informações.
* Salva o resultado em um único arquivo CSV na pasta `data_processed`.

### Como Usar:

1.  **Baixe os dados** para a pasta `data_raw/`:
    ```bash
    wget -P data_raw/ [https://raw.githubusercontent.com/alura-cursos/Pipeline-de-dados-combinando-Python-e-orientcao-a-objeto/main/data_raw/dados_empresaA.json](https://raw.githubusercontent.com/alura-cursos/Pipeline-de-dados-combinando-Python-e-orientcao-a-objeto/main/data_raw/dados_empresaA.json)
    wget -P data_raw/ [https://raw.githubusercontent.com/alura-cursos/Pipeline-de-dados-combinando-Python-e-orientcao-a-objeto/main/data_raw/dados_empresaB.csv](https://raw.githubusercontent.com/alura-cursos/Pipeline-de-dados-combinando-Python-e-orientcao-a-objeto/main/data_raw/dados_empresaB.csv)
    ```

2.  **Execute o script** principal:
    ```bash
    python scripts/main.py
    ```

### Tecnologias:

* Python
* Programação Orientada a Objetos
* Bibliotecas padrão `csv` e `json`
