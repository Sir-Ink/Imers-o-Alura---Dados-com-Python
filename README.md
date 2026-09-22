# 📊 Dashboard Analítico: Mercado e Salários na Área de Dados

Dashboard interativo desenvolvido em **Python** durante a **Imersão Dados com Python II**, da Alura, para explorar dados do mercado de trabalho na área de tecnologia e analisar padrões relacionados a salários, senioridade, modalidade de trabalho, localização e porte das empresas.

O projeto utiliza um dataset com **mais de 133 mil registros** e percorre diferentes etapas do processo de análise de dados: limpeza, tratamento, transformação, exploração e visualização.

> 🎓 Projeto desenvolvido como parte da **Imersão Dados com Python II — Alura (2026)**.

---

## 🚀 Demonstração

O dashboard foi desenvolvido com **Streamlit**, permitindo explorar os dados de forma interativa através de filtros e visualizações.

### Principais filtros

* Senioridade
* Modalidade de trabalho
* Localização
* Porte da empresa

As seleções podem ser combinadas para explorar diferentes recortes do conjunto de dados e investigar padrões do mercado.

---

## 🧰 Tecnologias utilizadas

| Tecnologia     | Utilização                                   |
| -------------- | -------------------------------------------- |
| **Python**     | Linguagem principal                          |
| **Pandas**     | Limpeza, tratamento e estruturação dos dados |
| **Streamlit**  | Desenvolvimento do dashboard interativo      |
| **Plotly**     | Visualizações interativas                    |
| **Matplotlib** | Visualizações e exploração dos dados         |

---

## 🔎 Sobre os dados

O conjunto de dados utilizado possui **mais de 133 mil registros** relacionados ao mercado de trabalho na área de dados.

Durante o projeto, os dados passaram por etapas de preparação para possibilitar sua utilização nas análises e visualizações.

### Etapas realizadas

1. Carregamento dos dados
2. Exploração inicial do dataset
3. Identificação e tratamento de valores nulos
4. Limpeza e transformação das informações
5. Estruturação dos DataFrames para análise
6. Criação das visualizações
7. Desenvolvimento do dashboard interativo
8. Exploração dos resultados através de diferentes filtros

---

## 📈 Visualizações e análises

O dashboard permite explorar diferentes aspectos do mercado de trabalho e comparar os resultados de acordo com os filtros selecionados.

Entre os recursos utilizados estão:

* distribuição de salários;
* comparação entre níveis de senioridade;
* análise por modalidade de trabalho;
* análise por localização;
* comparação por porte das empresas;
* cruzamento de diferentes recortes dos dados.

As visualizações foram construídas utilizando **Plotly** e **Matplotlib**.

---

## 🧠 O que este projeto demonstra

Além da utilização das bibliotecas, o projeto representa uma aplicação prática de um fluxo de análise de dados:

```text
Dados brutos
     ↓
Exploração
     ↓
Limpeza e tratamento
     ↓
Transformação
     ↓
Análise
     ↓
Visualização
     ↓
Dashboard interativo
```

Com isso, o projeto demonstra experiência prática com:

* manipulação de grandes conjuntos de dados;
* tratamento e transformação utilizando Pandas;
* exploração de dados;
* visualização de informações;
* construção de aplicações interativas com Streamlit;
* criação de filtros para exploração dos dados;
* comunicação de informações através de visualizações.

---

## ▶️ Como executar

### 1. Clone o repositório

```bash
git clone https://github.com/Christian-Bezerra/Alura-Dados_com_Python.git
cd Alura-Dados_com_Python
```

### 2. Crie um ambiente virtual

```bash
python -m venv .venv
```

Ative o ambiente virtual:

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux/macOS:**

```bash
source .venv/bin/activate
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Execute o dashboard

```bash
streamlit run app.py
```

O Streamlit disponibilizará o dashboard localmente para acesso pelo navegador.

---

## 📁 Estrutura do projeto

```text
Alura-Dados_com_Python/
│
├── app.py
├── dados-imersao-final.csv
├── requirements.txt
├── .devcontainer/
└── README.md
```

---

## 🎓 Contexto

Este projeto foi desenvolvido durante a **Imersão Dados com Python II**, da **Alura**, em 2026.

A proposta da imersão foi utilizar Python para explorar, tratar e visualizar dados, aplicando bibliotecas utilizadas no ecossistema de análise de dados.

A partir dessa experiência, o projeto reúne essas etapas em um dashboard interativo desenvolvido com Streamlit.

---

## 📚 Principais aprendizados

Durante o desenvolvimento, pratiquei:

* manipulação de DataFrames com Pandas;
* limpeza e tratamento de dados;
* exploração de grandes conjuntos de dados;
* criação de visualizações;
* utilização de Plotly e Matplotlib;
* desenvolvimento de dashboards com Streamlit;
* transformação de dados em informações visualmente exploráveis.

---

## 🔮 Próximos passos

Algumas possibilidades de evolução do projeto:

* aprimorar a organização do código;
* adicionar novas análises;
* ampliar as possibilidades de filtragem;
* melhorar a apresentação das visualizações;
* adicionar novas métricas para comparação dos dados.

---

## 👤 Autor

**Christian Bezerra**

Estudante de Engenharia da Computação interessado em **desenvolvimento de software, dados e resolução de problemas**.

[GitHub](https://github.com/Christian-Bezerra)
