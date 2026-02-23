# Walmart Sales Analysis 📊

## 📌 Contexto
Este projeto analisa dados semanais de vendas do Walmart com o objetivo de
entender o comportamento das vendas ao longo do tempo, avaliar o impacto
dos feriados e identificar diferenças de desempenho entre lojas.

## 🎯 Objetivos da Análise
- Analisar a evolução temporal das vendas
- Identificar padrões de sazonalidade
- Avaliar o impacto de feriados nas vendas
- Comparar o desempenho médio entre lojas
- Investigar a relação entre vendas e fatores econômicos

## 🗂️ Conjunto de Dados
**Fonte:** Walmart Sales Dataset  
**Variáveis principais:**
- `Store`: Identificador da loja  
- `Date`: Data da venda semanal  
- `Weekly_Sales`: Valor das vendas semanais  
- `Holiday_Flag`: Indicador de semana com feriado  
- `Temperature`, `Fuel_Price`, `CPI`, `Unemployment`: Variáveis econômicas  

## 🔍 Metodologia
1. Entendimento e validação dos dados
2. Tratamento da coluna de datas e verificação de duplicatas
3. Análise exploratória (EDA)
4. Análise de sazonalidade e tendência
5. Avaliação do impacto de feriados
6. Comparação de desempenho entre lojas
7. Análise de correlação com fatores econômicos

## 📈 Principais Insights
- As vendas apresentam forte sazonalidade anual, com picos recorrentes em
  novembro e dezembro.
- Semanas com feriado apresentam, em média, aumento de aproximadamente 8%
  nas vendas em relação a semanas comuns.
- O impacto dos feriados varia significativamente entre lojas, com algumas
  unidades apresentando aumentos superiores a 15%.
- Indicadores econômicos analisados apresentam correlação linear fraca com
  as vendas semanais.

## 🚀 Próximos Passos
- Avaliar o impacto de feriados específicos individualmente
- Analisar fatores regionais que expliquem o desempenho das lojas
- Desenvolver modelos preditivos de vendas

## 🛠️ Ferramentas Utilizadas
- Python (Pandas, NumPy)
- Matplotlib / Seaborn
- Jupyter Notebook

---
📌 *Projeto desenvolvido para fins de portfólio em Análise de Dados.*