# Desafio 02 — Investigue uma pergunta com Python
## Análise Exploratória de Custos Médicos em Planos de Saúde

**Equipe Fator 3:** Beatriz Leite, Juan Leite e Leandra Sofia

---

## 1. Sobre o Projeto e a Base de Dados

Este projeto realiza uma análise exploratória e inferencial sobre a base **Medical Cost Personal Datasets** (Kaggle), que reúne dados demográficos, hábitos de saúde e despesas médicas anuais de beneficiários nos Estados Unidos.

* **Volume de dados:** 1.338 registros originais (1.337 após remoção de 1 linha duplicada).
* **Motivação:** Operadoras de planos de saúde precisam identificar quais variáveis mais pressionam os sinistros para precificar mensalidades de forma justa e estruturar programas de medicina preventiva.

### Dicionário de Dados

| Coluna Original | Coluna Tratada | Descrição |
| :--- | :--- | :--- |
| `age` | `idade` | Idade do beneficiário (em anos) |
| `sex` | `sexo` | Sexo biológico (`Feminino` / `Masculino`) |
| `bmi` | `imc` | Índice de Massa Corporal (kg/m²) |
| `children` | `filhos` | Número de filhos/dependentes cobertos pelo plano |
| `smoker` | `fumante` | Hábito de tabagismo (`Sim` / `Não`) |
| `region` | `regiao` | Região residencial nos EUA (`Nordeste`, `Noroeste`, `Sudeste`, `Sudoeste`) |
| `charges` | `custo_medico` | Custo médico individual cobrado pelo plano (em US$) |
| *(Derivada)* | `faixa_etaria` | Agrupamento etário (`18-29 anos`, `30-44 anos`, `45-59 anos`, `60+ anos`) |

---

## 2. Perguntas Investigadas

1. **Faixa Etária:** Como o custo médico varia de acordo com a idade dos beneficiários?
2. **Distribuição Regional:** Qual é a distribuição e a dispersão dos custos médicos entre as diferentes regiões?
3. **Impacto do Tabagismo (Teste de Hipótese):** Clientes fumantes possuem custos médicos médios significativamente maiores do que clientes não fumantes?

---

## 3. Pipeline de Preparação dos Dados

O tratamento dos dados foi conduzido em Python (`pandas`) seguindo as etapas:
* **Integridade:** Verificação de tipos de dados e ausência de valores nulos (`0` valores ausentes em todas as colunas).
* **Deduplicação:** Identificação e remoção de **1 registro exatamente duplicado**, resultando em **1.337 beneficiários únicos**.
* **Padronização e Engenharia de Atributos:** Tradução dos nomes das colunas e categorias para o português e criação da variável categórica `faixa_etaria`.
* **Tratamento de Outliers:** Foram identificados **139 registros** acima do limite superior do intervalo interquartil (US$ 34.524,78), chegando a US$ 63.770,43. Todos foram mantidos por representarem sinistros reais de alto risco (pacientes fumantes ou mais velhos).
* **Exportação:** Geração do arquivo limpo em `dados/insurance_tratado.csv`.

---

## 4. Principais Resultados e Achados

### 4.1. Variação por Faixa Etária
Há uma progressão contínua nos custos conforme o envelhecimento dos beneficiários. Como a distribuição possui assimetria à direita devido a sinistros de alto valor, a **mediana** foi utilizada como referência principal:
* **18-29 anos** (n = 416): Mediana de **US$ 3.220,37** (Média: US$ 9.200,62)
* **30-44 anos** (n = 392): Mediana de **US$ 6.798,16** (Média: US$ 12.490,91)
* **45-59 anos** (n = 415): Mediana de **US$ 11.187,66** (Média: US$ 15.922,93)
* **60+ anos** (n = 114): Mediana de **US$ 14.255,40** (Média: US$ 21.248,02)

> **Insight:** O custo típico (mediano) mais que quadruplica entre a faixa jovem (18-29 anos) e a faixa idosa (60+ anos).

### 4.2. Distribuição e Dispersão Regional
* **Sudeste** (n = 364): Maior média (**US$ 14.735,41**) e maior dispersão (**desvio padrão de US$ 13.971,10**), com mediana de US$ 9.294,13.
* **Nordeste** (n = 324): Média de US$ 13.406,38 | Mediana de **US$ 10.057,65** | Desvio padrão de US$ 11.255,80.
* **Noroeste** (n = 324): Média de US$ 12.450,84 | Mediana de US$ 8.976,98 | Desvio padrão de US$ 11.073,13.
* **Sudoeste** (n = 325): Média de US$ 12.346,94 | Mediana de US$ 8.798,59 | Desvio padrão de US$ 11.557,18.

> **Insight:** As medianas regionais são próximas entre si; a média elevada do Sudeste é puxada por uma maior concentração de sinistros extremos.

### 4.3. Teste de Hipótese: Fumantes vs. Não Fumantes
Antes do teste, verificou-se que os grupos possuem perfis quase idênticos de idade média (38,51 vs. 39,40 anos) e IMC médio (30,71 vs. 30,65), isolando o efeito de variáveis de confusão.

* **Hipótese Nula (H<sub>0</sub>):** μ<sub>fumante</sub> = μ<sub>não fumante</sub>
* **Hipótese Alternativa (H<sub>1</sub>):** μ<sub>fumante</sub> ≠ μ<sub>não fumante</sub>
* **Método:** Teste *t* de Welch para amostras independentes (`equal_var=False`, α = 0,05).

| Grupo | Amostra (n) | Custo Médio | Custo Mediano | Desvio Padrão |
| :--- | :---: | :---: | :---: | :---: |
| **Fumantes** | 274 | **US$ 32.050,23** | **US$ 34.456,35** | US$ 11.541,55 |
| **Não Fumantes** | 1.063 | **US$ 8.440,66** | **US$ 7.345,73** | US$ 5.992,97 |

* **Diferença Média:** US$ 23.609,57
* **Estatística t:** 32,74
* **Valor-p:** 6,26 × 10<sup>-103</sup>
* **Conclusão:** Como p < 0,05, **rejeitamos H<sub>0</sub>**. Há forte evidência estatística de que clientes fumantes geram custos médicos significativamente superiores.

---

## 5. Recomendações de Negócio e Limitações

* **Recomendações:** Implementar programas de prevenção e incentivo ao abandono do tabagismo (acompanhamento médico e descontos progressivos para ex-fumantes) e recalibrar modelos atuariais considerando o risco combinado entre faixa etária e tabagismo.
* **Limitações da Base:** O conjunto de dados não contempla o tempo de tabagismo, a quantidade de cigarros consumidos diariamente nem o histórico prévio de doenças crônicas.

---

## 6. Estrutura do Repositório e Tecnologias

```text
├── dados/
│   ├── insurance_original.csv        # Base bruta obtida do Kaggle
│   └── insurance_tratado.csv         # Base limpa, traduzida e com faixas etárias
├── README.md                         # Documentação do projeto
├── desafio02_exemplo_seguros.ipynb   # Notebook com o código completo da análise
└── requirements.txt                  # Dependências e bibliotecas do projeto
