# Projeto-TripleTen-Telecomunica-es
# 📊 Análise de Eficiência Operacional em Telecomunicações

## 📌 Sobre o projeto

Este projeto foi desenvolvido durante minha formação em Análise de Dados pela TripleTen Brasil.

O objetivo foi analisar dados operacionais de uma empresa de telecomunicações para identificar possíveis falhas no atendimento e diferenças nos indicadores de desempenho dos operadores.

A partir da análise dos dados, busquei identificar oportunidades de melhoria na eficiência operacional e na qualidade do atendimento aos clientes.

## 🎯 Objetivos

- Analisar a taxa de chamadas perdidas por operador.
- Investigar o tempo médio de espera dos clientes.
- Avaliar o volume de chamadas outbound.
- Comparar grupos de operadores com diferentes volumes de chamadas.
- Aplicar testes estatísticos para identificar diferenças entre os grupos.
- Elaborar recomendações para melhorar os processos operacionais.

## 🛠️ Ferramentas e tecnologias

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## 🔎 Etapas do projeto

1. Carregamento e exploração inicial dos dados.
2. Limpeza e tratamento de valores ausentes e duplicados.
3. Análise exploratória de dados (EDA).
4. Criação e avaliação dos indicadores de desempenho (KPIs).
5. Comparação entre grupos de operadores.
6. Aplicação de testes de hipóteses estatísticas.
7. Visualização dos resultados por meio de gráficos e boxplots.
8. Elaboração de conclusões e recomendações de negócio.

## 📈 Principais resultados

**1. Taxa de chamadas perdidas**

- Grupo de menor volume: 1,22%.
- Grupo de maior volume: 1,07%.
- Valor-p: 0,62.

Não foi identificada diferença estatisticamente significativa entre os grupos.

**2. Tempo médio de espera**

- Grupo de menor volume: 15,18 segundos.
- Grupo de maior volume: 13,73 segundos.
- Valor-p: 0,28.

Apesar da diferença numérica, não houve evidências estatísticas suficientes para afirmar que os grupos apresentam médias diferentes.

**3. Chamadas outbound**

- Grupo de menor volume: 439 chamadas, em média.
- Grupo de maior volume: 2.286 chamadas, em média.
- Valor-p: 0,038.

Foi identificada diferença estatisticamente significativa entre os grupos, indicando uma associação entre o volume total de chamadas e a quantidade de chamadas outbound realizadas.

## 💡 Conclusão e recomendações

A análise identificou diferenças numéricas nos três indicadores avaliados, mas apenas o volume de chamadas outbound apresentou diferença estatisticamente significativa.

Com base nos resultados, foram propostas recomendações como:

- Acompanhar regularmente os indicadores individuais dos operadores.
- Investigar possíveis motivos das chamadas perdidas.
- Avaliar os tempos de espera e a distribuição da demanda.
- Analisar as diferenças nas responsabilidades dos operadores.
- Considerar melhorias nos processos de atendimento, incluindo soluções de URA.

Os resultados podem auxiliar supervisores e gestores na identificação de oportunidades de melhoria e na tomada de decisões orientadas por dados.

É importante destacar que a associação identificada não comprova uma relação de causalidade.





