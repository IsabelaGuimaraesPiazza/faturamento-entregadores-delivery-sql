# Análise de Faturamento por Entregador com SQL

Este projeto simula uma operação de aplicativos de entrega (Delivery): consolida o valor total gerado por cada entregador, filtrando apenas os pedidos concluídos e ranqueando os melhores desempenhos.

# O Problema de Negócio
Na base de dados, o cadastro dos parceiros (`ENTREGADORES`) fica separado do registro de corridas (`ENTREGAS_DELIVERY`), que mistura entregas concluídas com pedidos cancelados. A operação precisa de um relatório limpo que some apenas o faturamento válido por entregador, ordenado do maior para o menor valor.

# A Solução
Desenvolvi uma consulta relacional aplicando a ordem completa de filtragem, agrupamento e ordenação do SQL

UTILIZEI: INNER JOIN, WHERE, SUM, GROUP BY, ORDER BY E SQL.
