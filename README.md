# Análise de Série Temporal - Passageiros Aéreos BTS

## Análise do Dataset

**Origem e Credibilidade**\
Os dados vêm do Bureau of Transportation Statistics (BTS), órgão do Departamento de Transportes dos EUA. São dados oficiais usados por universidades, governo e empresas do setor aéreo.

**Coleta dos Dados**\
As companhias aéreas que operam nos EUA enviam relatórios mensais obrigatórios ao BTS. Esses relatórios incluem:
- Total de passageiros por mês
- Dados de voos domésticos e internacionais
- Histórico que permite ver tendências ao longo dos anos

**Tipo de Dados**
- Período: dados mensais
- Variável: número de passageiros
- Formato: CSV (mas o arquivo veio com HTML dentro, precisou limpar)

## Como Executar o Projeto
 **Dependências**
```
pip install redis pandas lxml numpy matplotlib statsmodels scikit-learn seaborn
```

- **Execução no Google Colab**
1. Faça upload do arquivo passageiros_bts.csv para o Colab
2. Execute o código principal célula por célula

- **Execução Local**
1. Clone o repositório
2. Instale as dependências
3. Certifique-se de ter o arquivo `passageiros_bts.csv` na raiz do projeto
4. Execute o notebook: `python analise-de-serie-temporal.py`