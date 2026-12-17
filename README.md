# Projeto-TripleTen-Telecomunica-es
# 📞 Análise de Desempenho de Operadores de Telecomunicações

## 📌 Sobre o projeto

Este projeto foi desenvolvido durante minha formação em Análise de Dados na TripleTen Brasil.

O objetivo foi analisar os dados de uma empresa de telecomunicações para identificar possíveis problemas no desempenho dos operadores, avaliar indicadores de atendimento e encontrar oportunidades de melhoria nos processos.

A análise busca ajudar a empresa a compreender melhor a qualidade do atendimento e tomar decisões baseadas em dados.

## 🎯 Objetivos

- Avaliar a taxa de chamadas perdidas.
- Analisar o tempo médio de espera dos clientes.
- Comparar o desempenho dos operadores.
- Investigar diferenças entre grupos de operadores.
- Utilizar testes estatísticos para avaliar os resultados.
- Apresentar recomendações para melhorar o atendimento.

## 🛠️ Ferramentas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook
- Tableau Public

## 📂 Base de dados

O projeto utiliza uma base de dados com registros de chamadas telefônicas, contendo informações como:

- Identificação do usuário.
- Data da chamada.
- Direção da chamada (entrada ou saída).
- Identificação do operador.
- Chamadas perdidas.
- Quantidade de chamadas.
- Duração das chamadas.

## 🔎 Etapas do projeto

### 1. Análise exploratória dos dados

Foi realizada uma análise inicial para compreender a estrutura da base, verificar os tipos de dados, identificar valores ausentes e analisar possíveis inconsistências.

### 2. Tratamento dos dados

Foram realizadas etapas de preparação e limpeza, incluindo:

- Verificação e remoção de registros duplicados.
- Tratamento de valores ausentes.
- Ajustes nos tipos de dados.
- Organização das informações para as análises.

### 3. Análise dos indicadores

Foram avaliados três indicadores principais:

- Taxa de chamadas perdidas.
- Tempo médio de espera dos clientes.
- Volume médio de chamadas realizadas pelos operadores.

### 4. Testes estatísticos

Foram realizados testes de hipóteses para comparar os grupos de operadores e verificar se as diferenças observadas nos indicadores apresentavam significância estatística.

## 📊 Principais resultados

A análise apresentou os seguintes resultados:

| Indicador | Grupo A | Grupo B | Valor-p |
|---|---:|---:|---:|
| Taxa de chamadas perdidas | 1,22% | 1,07% | 0,62 |
| Tempo médio de espera | 15,18 s | 13,73 s | 0,28 |
| Média de chamadas realizadas | 439 | 2.054,28 | 0,038 |

Os grupos foram definidos considerando a quantidade total de chamadas: Grupo A, com até 72 chamadas, e Grupo B, com mais de 72 chamadas.

### Interpretação

- **Chamadas perdidas:** não foi identificada diferença estatisticamente significativa entre os grupos.
- **Tempo de espera:** também não foi identificada diferença estatisticamente significativa.
- **Chamadas realizadas:** foi identificada uma diferença estatisticamente significativa entre os grupos.

Os resultados mostram que nem todos os indicadores apresentam diferenças relevantes entre os grupos analisados.

## 💡 Conclusão

O projeto permitiu analisar diferentes indicadores de desempenho dos operadores e compreender melhor o comportamento das chamadas.

Os testes estatísticos ajudaram a identificar quais diferenças eram significativas e quais não apresentavam evidências suficientes para uma conclusão.

A partir dos resultados, a empresa pode acompanhar os indicadores de atendimento, investigar possíveis dificuldades operacionais e buscar melhorias nos processos e na experiência dos clientes.

## 📊 Dashboard interativo

Também desenvolvi um dashboard no Tableau Public para apresentar os principais indicadores de desempenho dos operadores de forma visual e interativa.

🔗 **[Acessar Dashboard – Desempenho de Operadores](https://public.tableau.com/views/CallMeMaybe-DashboardOperadores/Dashboard-DesempenhodeOperadores?:language=pt-BR&:showVizHome=no)**

**Ferramenta utilizada:** Tableau Public.

## ▶️ Como executar o projeto

O projeto pode ser explorado por meio do notebook Jupyter disponibilizado no repositório.

Para reproduzir a análise, é necessário ter Python e Jupyter Notebook instalados, além das bibliotecas utilizadas no desenvolvimento.

As etapas da análise estão organizadas no notebook, permitindo acompanhar o processo de exploração, tratamento dos dados, cálculo dos indicadores e testes estatísticos.

## 👨‍💻 Autor

Projeto desenvolvido por Bruno Mussa durante a formação em Análise de Dados da TripleTen Brasil.

**Ferramentas e conhecimentos:** Python | SQL | Excel | Tableau | Power BI

