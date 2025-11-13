# 🎯 Segmentação de Clientes & Detecção de Fraudes (RFM)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Sklearn](https://img.shields.io/badge/Machine_Learning-KMeans%20%7C%20DBSCAN-orange)
![Status](https://img.shields.io/badge/Status-Concluído-green)

## 💼 Contexto do Negócio
Uma empresa de E-commerce possui um histórico de transações, mas trata todos os clientes de forma igual. O envio de campanhas genéricas gera custos altos e baixo retorno.

**O Desafio:** Utilizar Inteligência Artificial Não Supervisionada para:
1.  Agrupar clientes em perfis de compra (**K-Means**) para campanhas personalizadas.
2.  Identificar comportamentos anômalos ou possíveis fraudes (**DBSCAN**).

## 🛠️ Engenharia de Dados (Método RFM)
Como algoritmos de distância não entendem datas, transformei os dados brutos transacionais em uma tabela de métricas comportamentais (**RFM**):

* **Recência (R):** Dias desde a última compra.
* **Frequência (F):** Quantidade de compras realizadas.
* **Monetário (M):** Valor total gasto.

> *Dataset: "Online Retail" (UCI Machine Learning Repository), contendo dados reais de transações.*

---

## 🤖 Modelagem e Resultados

### 1. Estratégia de Marketing (K-Means)
O algoritmo identificou 4 perfis claros de consumo:

![Segmentação K-Means](images/kmeans_clusters.png)

* **🟣 Grupo 0 (Novos/Promissores):** Recência boa, mas ticket baixo. *Ação: Incentivo para aumentar o ticket (Cross-sell).*
* **🔵 Grupo 1 (VIPs/Campeões):** Recência baixíssima (12 dias) e Gasto altíssimo (> R$ 8k). *Ação: Programas de Fidelidade e Exclusividade.*
* **🟢 Grupo 2 (Fiéis em Alerta):** Compram bem, mas a recência está subindo (70 dias). *Ação: Reativação urgente com novidades.*
* **🟡 Grupo 3 (Churn/Perdidos):** Não compram há muito tempo (> 6 meses). *Ação: Evitar gastos de marketing excessivos.*

### 2. Segurança e Limpeza (DBSCAN)
O K-Means força todos os clientes a entrarem em um grupo. Para identificar fraudes, apliquei o **DBSCAN**, que isola pontos fora da curva (Outliers).

* **Resultado:** Foram detectados clientes anômalos (pontos vermelhos) com comportamento de compra impossível para um consumidor comum (ex: 500 compras em uma semana), indicando possíveis revendedores ou erros de sistema.

![Anomalias DBSCAN](images/dbscan_outliers.png)

---

## 🚀 Como Reproduzir
1.  Clone o repositório.
2.  Instale as dependências: `pip install pandas scikit-learn matplotlib seaborn openpyxl`.
3.  Execute o notebook na pasta `notebooks`.

---

## 👨‍💻 Autor
Desenvolvido por **Welton Alves**.
* [LinkedIn](https://www.linkedin.com/in/welton-alves-a511971b5/)
* [Portfólio Completo](https://github.com/wellalvesb)


