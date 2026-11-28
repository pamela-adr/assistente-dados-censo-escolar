# Análise de casos de falha

Durante a avaliação das explicações geradas pelo Qwen 2.5 3B, percebi que algumas respostas apresentavam informações que não correspondiam exatamente ao funcionamento das consultas SQL.

Foram avaliadas 10 explicações, sendo 2 consideradas boas e 8 parcialmente adequadas. Abaixo estão três exemplos dos problemas encontrados.

## Caso 1 — Contagem de registros por estado

**Pergunta:** Quantos registros existem por estado?

**O que aconteceu:** A explicação informou que a consulta retornaria a contagem total de todos os estados, em vez de apresentar a quantidade separada por estado.

**Análise:** Ao analisar o SQL, percebi que ele utiliza `GROUP BY NO_UF`, que serve justamente para separar os registros por estado. Portanto, a explicação gerada pelo modelo estava incorreta.

## Caso 2 — Uso do LIMIT na contagem

**Pergunta:** Quantos registros existem no estado de Minas Gerais?

**O que aconteceu:** A explicação afirmou que o `LIMIT 1000` limitava a quantidade de registros contados.

**Análise:** Nesse caso, a consulta utiliza `COUNT(*)`, que retorna apenas o total de registros que atendem ao filtro de