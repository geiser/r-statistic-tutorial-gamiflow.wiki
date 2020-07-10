# Identificação e remoção das respostas descuidadas

**Conteúdo**
* [Pré-requisitos: Tabelas com dados anonimizados dos experimentos](#pré-requisitos-tabelas-com-dados-anonimizados-dos-experimentos)
* [Como é feita a identificação e remoção de respostas descuidadas empregando o pacote careless](#como-é-feita-a-identificação-e-remoção-de-respostas-descuidadas-empregando-o-pacote-careless)
  * [Método 1: Índice de sequencia repetida mais longa comum](#método-1-Índice-de-sequencia-repetida-mais-longa-comum)
  * [Método 2: Variabilidade da resposta intraindividual (VRI)](#método-2-variabilidade-da-resposta-intraindividual-vri)
* [Scripts para identificação e remoção de respostas descuidadas](#scripts-para-identificação-e-remoção-de-respostas-descuidadas)

## Pré-requisitos: Tabelas com dados anonimizados dos experimentos



## Como é feita a identificação e remoção de respostas descuidadas empregando o pacote careless

Os dois métodos fundamentais para efetuar a remoção de respostas descuidadas são:
1. Método 1: Índice de sequencia repetida mais longa comum
2. Método 2: Variabilidade da resposta intraindividual (VRI)

### Método 1: Índice de sequencia repetida mais longa comum

A forma classica de detectar respostas descuidadas é empregar a função longstring() - denominada o índice de sequencia repetida mais longa comum.
O índice é definida como a medida da sequência consecutiva mais longa de respostas idênticas de uma pessoa.
Por exemplo, imagine que alguem apresenta o seguinte conjunto de respostas para um questionario (QPJ-BR, FSS ou DFS) com respostas na escala 1-5:

```r
x <- c(4 , 4 , 4 , 3 , 3 , 3 , 3 , 3 , 4 , 4)
```

O índice de sequência repetida mais longa de respostas idênticas seria 5, já que a pessoa fornece a mesma resposta (`3`) cinco vezes seguidas.
A lógica do índice de `longstring` é simples, se uma pessoa der a mesma resposta consecutiva em um questionario, isso pode ser considerado uma indicação de resposta descuidada.

Agora, vamos aplicar `longstring()` nas respostas no questionário de predisposição da experiência de fluxo (DFS).
Previo a isso, selecionamos apenas respostas para os itens que iniciam com a letra Q, para isso empregamos o comando
`select` e `starts_with`. Assim, aplicamos a função `longstring` nas respostas selecionadas na tabela `question_df_dat` e
salvamos os índies na variável `careless_dfs_long`.

```r
questions_dfs_dat <- select(dfs_dat, starts_with("Q")) # selecionar apenas respostas nas questões "Q"
(careless_dfs_long <- longstring(questions_dfs_dat))
```
<pre>
[1]   7  6  36  7  5  5  3  3  5  3  2  3  3  5  2  3  3  4  5  33  4  4  6  5  4  3  2  2  2  4  3  5
[33]  4  2   3  3  3  3  2  2  2  3  3  2  5  3  5  4  5  5  4  4  4  4  4  4  3  5  3  4
</pre>

De acordo com esses resultados a maioria dos índices de sequência repetida estão no intervalo de 3 até 7,
mas há alguns índices com valores muitos altos, com valores de 36 e 33. Para melhor identificação das
respostas descuidadas fazemos boxplot dos índices empregando o comando:

```r
Boxplot(careless_dfs_long, main = "Boxplot do Longstring para o DFS")
```
![careless boxplot for DFS](https://raw.githubusercontent.com/geiser/r-statistic-tutorial-gamiflow/master/figs/careless_dfs_boxplot.png)

O boxplot mostra que as observações 3 e 20 têm claramente valores muito altos no índices de sequência repetida,
indicando que eles correspondem a respostas descuidadas.
Não há nenhuma regra geral para definir valores de corte baseado no índice da funçao `longstring()`,
mas pode ser considerado como regra, índices com sequencias mais longas do que 2/3 parte do número total do itens.


## Método 2: Variabilidade da resposta intraindividual (VRI)

A variabilidade da resposta intraindividual (VRI) é semelhante ao índice de sequência repetida mais longa comum da função `longstring()`.
Esse indicador é definido como o desvio padrão de respostas de um indivíduo.
Considere, como exemplo, o seguinte conjunto de respostas dos itens:

```r
x <- c(4 , 5 , 4 , 5 , 4 , 5 , 4 , 5 , 4 , 5) 
```

O indivíduo alterna entre a opção 4 e a opção 5 em todos os itens.
Assim, o padrão de respostas apresenta uma desviação estandar de 0.52704627669473,
valor que corresponde a um índice baixo de variabilidade da resposta intraindividual (VRI),
a qual correspondente a uma resposta descuidada.

Para calcular o IRV nas respostas do questionario DFS, efetuamos os seguintes comandos no conjunto de respostas
do questionario `resp_dfs_dat` mediante a função `irv`.

```r
(careless_dfs_irv <- irv(resp_dfs_dat))
```
<pre>
[1] 0.8086830 1.2369958 0.9373214 1.3093073 1.3093073 1.1584746 1.2302407 1.0675592 1.0675592 1.3601471 0.0000000
[12] 1.4949651 1.4417252 0.5070926 1.3809934 1.4105611 0.8558853 0.9495195 0.9444911 0.9202312 1.0954451 1.0419761
[23] 0.8742344 0.8203754 1.2067929 1.4928401 0.2803060 1.4700718 1.2955969 1.6122054 1.6609426 1.5044906 1.2955969
[34] 1.1801937 1.3624791 1.3961398 1.3832903 1.5147424 1.3093073 1.3755230 1.2331403 1.4105611 1.3484265 1.1282801
[45] 1.2683573 1.0370134 1.1801937 1.0823255 1.1338934 1.2608261 1.2276575 0.8669413 1.0790207 1.1952286 1.0896337
[56] 0.9258201 0.8873002 1.1026663 1.0823255 1.1335434
</pre>

Finalmente, efetuamos a ordenagem das respostas na tabela `careless_irv_df` com base nos índices IRV que são ordenados
em forma crescente mediante o comando `order` e visualizamos as respostas descuidadas mediante o comando `head(careless_irv_df)`

```r
careless_dfs_irv_idx <- order(careless_dfs_irv)
careless_irv_df <- cbind(resp = careless_dfs_irv_idx
                         , IRV=careless_dfs_irv[careless_dfs_irv_idx]
                         , resp_dfs_dat[careless_dfs_irv_idx,])
head(careless_irv_df)
```
<pre>
  resp       IRV Q1 Q2 Q3 Q4 Q5 Q6 Q7 Q8 Q9 Q10 Q11 Q12 Q13 Q14 Q15 Q16 Q17 Q18 Q19 Q20 Q21 Q22 Q23 Q24
1    3 0.0000000  4  4  4  4  4  4  4  4  4   4   4   4   4   4   4   4   4   4   4   4   4   4   4   4
2   20 0.2803060  2  2  1  1  1  1  1  1  1   1   1   1   1   1   1   1   1   1   1   1   1   1   1   1
3    5 0.3984095  4  5  5  5  5  5  5  5  5   5   5   5   3   5   5   5   5   4   5   5   5   5   5   5
4    6 0.5070926  1  2  1  2  1  2  1  2  1   2   1   2   1   2   1   2   1   2   1   2   1   2   1   2
5   45 0.7616815  4  3  4  4  4  3  4  5  4   5   5   5   4   5   3   4   4   5   4   5   5   3   5   4
6   46 0.7740842  5  5  4  4  4  3  4  3  3   3   4   5   4   4   5   3   4   4   3   3   4   4   5   4
  Q25 Q26 Q27 Q28 Q29 Q30 Q31 Q32 Q33 Q34 Q35 Q36
1   4   4   4   4   4   4   4   4   4   4   4   4
2   1   1   1   1   1   1   1   1   1   1   1   2
3   5   5   5   5   5   5   5   5   5   5   5   5
4   1   2   1   2   1   2   1   2   1   2   1   2
5   5   3   3   4   5   3   5   5   4   4   4   3
6   4   5   5   5   5   4   4   3   3   3   5   3
</pre>

De acordo com os resultados obtidos, são respostas descuidadas items que correspondem com as respostas 3, 20, 5 e 6.

## Scripts para identificação e remoção de respostas descuidadas

* O arquivo [00-careless-DFS.R](https://github.com/geiser/r-statistic-tutorial-gamiflow/blob/master/00-careless-DFS.R) apresenta o script de R para identificação e remoção de respostas descuidadas no questionário de predisposição da experiência de fluxo DFS.
* O arquivo [00-careless-FSS.R](https://github.com/geiser/r-statistic-tutorial-gamiflow/blob/master/00-careless-FSS.R) apresenta o script de R para identificação e remoção de respostas descuidadas no questionário da experiência de fluxo FSS.
* O arquivo [00-careless-QPJ.R](https://github.com/geiser/r-statistic-tutorial-gamiflow/blob/master/00-careless-QPJ.R) apresenta o script de R para identificação e remoção de respostas descuidadas no questionário de perfil de jogador QPJ-Br.

Se você precisa fazer a identificação e remoção de respostas descuidadas em outros questionários, pode usar o mesmo processo apresentado nesta seção, fazendo copias de alguns dos scripts apresentados nesta seção.
