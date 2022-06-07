
# Teste de hipótese H1

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa na experiência de fluxo dos participantes no “cenários de aprendizagem com diferentes design gamificados” (grupo de tratamentos) e no “cenário sem gamificação” (grupo controle)

## Passo 1: Preparação dos dados para efetuar a avaliação da hipóteses nula H1

Tabela de predisposição na experiência de fluxo (DFS) e experiência de fluxo (FSS) (exemplo a seguir) 

 | UserID |    `cenario`   | `dfs` | `dfs.i1` | ... |  `dfs.i9` | `fss` | `fss.i1` | ... |  `fss.i9` |  
 |--------|----------------|-------|----------|-----|-----------|-------|----------|-----|-----------|
 | 7b3a31 | gamificado     |  4.25 |       3  | ... |         3 |  2.54 |        2 | ... | 3 | 
 | c0ece5 | não gamificado |  2.50 |       2  | ... |         1 |  1.34 |        2 | ... | 2 |  
 | 8dca7e | gamificado     |  3.65 |       1  | ... |         4 |  1.53 |        1 | ... | 2 | 
 | 5003fb | não gamificado |  2.00 |       2  | ... |         2 |  1.33 |        5 | ... | 1 |
 |   ...  |  ...           |  ...  |      ... | ... |       ... |   ... |      ... | ... | ... | 

[Para valores númericos decimais nas dimensões/componentes da experiência de fluxo, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante
  * Os valores da coluna `dfs` representam a predisposição da experiência de fluxo. O valor corresponde com a média aritmética dos valores nas colunas `dfs.1`, `dfs.2`, até `dfs.9` (respostas dos participantes no questionário DFS-2 , aplicado antes do experimento)
  * Os valores da coluna `fss` representam o estado de fluxo. O valor corresponde com a média aritmética dos valores nas colunas `fss.1`, `fss.2`, até `fss.9` (respostas dos participantes no questionário FSS-2 , aplicado finalizado o experimento)

## Passo 2: Condução do teste ANCOVA
 
* Realizar o teste [ANCOVA](Estatística-do-Teste-ANCOVA) empregando como:
  * Variáveis independentes entre sujeitos: `cenario`
  * Covariância: `dfs`
  * Variável dependentes: `fss`
