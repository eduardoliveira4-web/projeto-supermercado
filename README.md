# Projeto M13 – Fundamentos da Descoberta de Dados

Análise estatística descritiva de produtos de um supermercado do Chile (1.107 produtos, 7 categorias).

## Conteúdo
- `Profissao_Cientista_de_Dados_M13_Projeto.ipynb`: código completo e interpretações
- `MODULO7_PROJETOFINAL_BASE_SUPERMERCADO.csv`: base de dados
- `imagens/`: boxplot, gráfico de barras e mapa interativo (treemap)

## O que foi feito
1. Média e mediana de `Preco_Normal` por categoria (média acima/abaixo da mediana)
2. Desvio padrão por categoria (maior: `lacteos`)
3. Boxplot de `lacteos` e identificação dos outliers (43, todos acima de 6.119; 33 são packs de 12 unidades)
4. Média de desconto por categoria (barras)
5. Treemap interativo por categoria e marca com desconto médio

## Como executar
```bash
pip install pandas matplotlib plotly
jupyter notebook Profissao_Cientista_de_Dados_M13_Projeto.ipynb
```
