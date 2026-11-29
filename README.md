# Segmentação de Clientes de Cartão de Crédito (BankChurners)

Projeto final da disciplina **Modelos Descritivos**, da pós-graduação em Engenharia e Análise de Dados da CESAR School.
**Equipe 02 – Finanças:** Barbara Vaz Ferreira, Edgleyson Pereira da Silva e Julio Cesar Buarque Wanderley.

## Problemática

Um banco está perdendo clientes de cartão de crédito (16,1% da carteira cancelou) e trata todos da mesma forma. Sem saber quais perfis existem na carteira nem onde o risco se concentra, as ações de retenção são genéricas e caras.

**Pergunta norteadora:** quais grupos de clientes com comportamento parecido existem na carteira, como a taxa de cancelamento varia entre eles e que estratégia de retenção faz sentido para cada um?

## Base de dados

- **Dataset:** [Credit Card Customers (Kaggle)](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers)
- **Arquivo:** `BankChurners.csv`, com 10.127 clientes e 23 colunas de cadastro, relacionamento, crédito e uso do cartão, mais a indicação de quem cancelou (`Attrition_Flag`)

## Arquivos do repositório

| Arquivo | Conteúdo |
|---|---|
| `BankChurners.csv` | Base de dados usada no projeto |
| `BankChurners_ede.ipynb` | Notebook com todo o código, as justificativas e a análise |
| `Segmentacao_Clientes_Cartao.pptx` | Slides "Recomendações para o CEO" |

## Metodologia

1. **Análise exploratória:** remoção de colunas que vazam a resposta (Naive Bayes) ou repetem informação (`Avg_Open_To_Buy`), tratamento de `Unknown` como categoria e investigação de extremos, tetos de limite e da inconsistência entre renda e sexo.
2. **Preparação:** 12 variáveis de uso do cartão, crédito, relacionamento e idade, com `log1p` nas de cauda longa e padronização. O `Attrition_Flag` **não entra** no agrupamento.
3. **Agrupamento:** K-Means em dois cenários, com as 12 variáveis e com PCA (8 componentes, 91,4% da variância), mais t-SNE para visualização.
4. **Avaliação:** cotovelo, silhueta, Davies-Bouldin, Calinski-Harabasz, ARI entre os cenários e silhueta por cliente.
5. **Modelo final:** PCA + K-Means com **k = 5**. As métricas técnicas empataram entre k = 3 e k = 5, e k = 5 separa melhor o risco de cancelamento.

## Resultados

| Perfil | Clientes | Cancelamento | Ação sugerida |
|---|---|---|---|
| **C1** – Uso baixo, em crescimento | 888 (8,8%) | 3,0% | Manutenção de baixo custo |
| **C2** – Alto gasto, pouco vínculo | 1.698 (16,8%) | 7,0% | Venda cruzada, com foco em quem gasta de 7 a 11 mil/ano (19,7% de cancelamento) |
| **C3** – Usuários do rotativo | 2.872 (28,4%) | 7,7% | Acompanhar o risco de crédito e validar a rentabilidade |
| **C4** – Jovens sem rotativo | 2.610 (25,8%) | 24,4% | Benefícios por uso e atendimento prioritário |
| **C5** – Veteranos em queda de uso | 2.059 (20,3%) | 30,2% | Prioridade máxima: alerta de queda de uso e contato proativo |

Os perfis **C4 e C5** reúnem **46% dos clientes e 77% dos cancelamentos**. A retenção deve se concentrar neles.

**Limitação:** a silhueta média é baixa (≈ 0,12). A carteira é contínua, e os perfis devem ser lidos como tendências predominantes, sem fronteiras rígidas.

## Como executar

1. Abra `BankChurners_ede.ipynb` no [Google Colab](https://colab.research.google.com/) ou no Jupyter.
2. Na primeira célula de código, preencha `URL_GITHUB` com o link *raw* do `BankChurners.csv` deste repositório. Se deixar em branco, o notebook pede o upload do arquivo (no Colab) ou lê o CSV da mesma pasta.
3. Execute todas as células em ordem.

Bibliotecas usadas: `pandas`, `numpy`, `matplotlib`, `seaborn` e `scikit-learn`.
