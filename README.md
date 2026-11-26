# 🦫 Projeto Capivaras Urbanas & Pastelaria Express 📊

Este repositório contém um projeto completo de Análise Exploratória de Dados (EDA) focado em entender padrões comportamentais de capivaras urbanas e analisar o impacto do tempo de espera na satisfação de clientes em uma pastelaria de rua. 

O objetivo principal é aplicar conceitos fundamentais de estatística descritiva, covariância, correlação e visualizações gráficas para extrair insights divertidos e práticos de conjuntos de dados reais.

## 🛠️ Tecnologias e Ferramentas Utilizadas

* **Python 3**
* **Pandas**: Manipulação e estruturação de dados.
* **NumPy**: Suporte para operações matemáticas e vetoriais.
* **Matplotlib**: Geração e customização de gráficos básicos e avançados.
* **Seaborn**: Visualização estatística de dados com design elegante.
* **Google Colab**: Ambiente de desenvolvimento em nuvem.

---

## 📁 Conjuntos de Dados Analisados

1. **`capivaras_urbanas.csv`**: Dados sobre comportamento e métricas físicas de 150 capivaras urbanas.
   * Atributos: Horas de sol por dia, peso (kg), nível zen (0-100), velocidade máxima (km/h), selfies tiradas com turistas, número da sorte.
2. **`pedidos_pastel.csv`**: Registro de pedidos em uma pastelaria tradicional.
   * Atributos: Sabor do pastel, quantidade, tempo de espera (minutos), nota dada pelo cliente.

---

## 🚀 Principais Análises & Descobertas

### 1. Estatística Descritiva e Estrutura dos Dados
Utilizando métodos como `.info()` e `.describe(include='all')`, mapeamos a distribuição física das capivaras. Descobrimos que o peso médio de uma capivara urbana é de aproximadamente **50.4kg**, com o nível de tranquilidade médio atingindo **70.4%** na escala Zen.

### 2. Estudo de Covariância & Correlação
Calculamos as matrizes para entender como as variáveis se comportam conjuntamente:
* **Nível Zen vs. Horas de Sol**: Identificamos uma forte correlação positiva de **0.95**. Quanto mais sol a capivara toma, mais tranquila ela fica! ☀️🧘
* **Peso vs. Velocidade**: Apresentou uma correlação fortemente negativa de **-0.74**. Capivaras mais robustas tendem a correr em menor velocidade, um padrão biológico clássico refletido perfeitamente nos dados.

### 3. Visualizações de Impacto (Dataviz)
* **Histogramas**: Criados para mapear a distribuição de frequência do peso das capivaras, identificando que a maior parte da população urbana se concentra na faixa de 50kg a 60kg.
* **Gráficos de Dispersão (Scatter Plots)**:
  * Visualização clara do crescimento linear do nível zen em função das horas de exposição solar.
  * **Análise de Negócios (Pastelaria)**: Plotagem que evidencia graficamente como a nota dada pelo cliente cai drasticamente conforme o tempo de espera no estabelecimento aumenta. Um excelente insumo para otimização de processos de atendimento.

---

## 💻 Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
Instale as dependências necessárias:
pip install pandas numpy matplotlib seaborn
Certifique-se de ter os arquivos capivaras_urbanas.csv e pedidos_pastel.csv no mesmo diretório do seu script ou notebook.
Execute o notebook Jupyter ou script Python para visualizar as análises e gráficos gerados.
🧑‍💻 Autor
Alvaro Correa 
