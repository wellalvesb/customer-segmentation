🎯 Segmentação de Clientes & Detecção de Anomalias (RFM)

💼 Contexto do Negócio
Uma empresa de E-commerce possui um histórico de transações, mas não conhece o perfil de sua base de clientes. O envio de campanhas genéricas está gerando custos altos e baixo retorno.

Objetivo: Utilizar Inteligência Artificial Não Supervisionada para:

Segmentar clientes em grupos estratégicos (K-Means) para campanhas personalizadas.

Identificar comportamentos anômalos ou fraudes (DBSCAN).

🛠️ Engenharia de Dados (O Método RFM)
Os dados brutos transacionais não servem para clusterização direta. Realizei um processo de Engenharia de Features para transformar milhares de linhas de compra em métricas de comportamento por cliente:

Recência (R): Dias desde a última compra.

Frequência (F): Quantidade de compras realizadas.

Monetário (M): Valor total gasto no período.

O dataset utilizado foi o "Online Retail" (UCI Machine Learning Repository), contendo dados reais de transações.

🤖 Modelagem e Resultados
1. Segmentação com K-Means (4 Clusters)
Utilizei o algoritmo K-Means com dados padronizados (StandardScaler) para encontrar padrões naturais.

Visualização dos grupos baseada em Recência x Monetário

Perfil dos Grupos Encontrados:

🔵 Grupo 1 (VIPs/Campeões): Recência baixíssima (12 dias) e Gasto altíssimo (> R$ 8k). Ação: Programas de Fidelidade Exclusivos.

🟢 Grupo 2 (Fiéis em Alerta): Compram bem, mas a recência está subindo (70 dias). Ação: Reativação com novidades.

🟣 Grupo 0 (Novos/Promissores): Recência boa, mas ticket baixo. Ação: Incentivo para aumentar o ticket (Cross-sell).

🟡 Grupo 3 (Churn/Perdidos): Não compram há muito tempo (> 6 meses). Ação: Recuperação massiva ou limpeza de base.

2. Detecção de Anomalias com DBSCAN
O K-Means força todos os clientes a entrarem em um grupo. Para identificar fraudes ou erros, apliquei o DBSCAN, que isola pontos fora da curva (Outliers).

Resultado: Foram detectados 63 clientes anômalos (pontos vermelhos no gráfico abaixo).

Diagnóstico: Clientes com comportamento de compra extremamente atípico (ex: gastaram R$ 200k em um único dia ou fizeram 500 compras em uma semana), indicando possíveis revendedores ou erros de sistema.

🚀 Como Reproduzir
Clone o repositório.

Instale as dependências: pip install pandas scikit-learn matplotlib seaborn openpyxl.

Execute o notebook 1.0-segmentacao_clientes.ipynb na pasta notebooks.

👨‍💻 Autor
Desenvolvido por Welton Alves.


Linkedin: https://www.linkedin.com/in/welton-alves-a511971b5/
github: https://github.com/wellalvesb/customer-segmentation