# Identificação e remoção das respostas descuidadas

**Conteúdo**
* [Pré-requisitos: Tabelas com dados anonimizados dos experimentos](#pré-requisitos-tabelas-com-dados-anonimizados-dos-experimentos)
* [Como é feita a identificação e remoção de respostas descuidadas empregando o pacote careless](#como-é-feita-a-identificação-e-remoção-de-respostas-descuidadas-empregando-o-pacote-careless)
  * [Método 1: Índice de sequencia repetida mais longa comum](#método-1-Índice-de-sequencia-repetida-mais-longa-comum)
  * [Método 2: Variabilidade da resposta intraindividual (VRI)](#método-2-variabilidade-da-resposta-intraindividual-vri)
* [Scripts para identificação e remoção de respostas descuidadas](#scripts-para-identificação-e-remoção-de-respostas-descuidadas)

## Pré-requisitos: Tabelas com dados anonimizados dos experimentos



### Tabela com respostas anonimizadas da predisposição na experiência de fluxo (survey-dfs.csv)

Baixar as respostas do questionario de predisposição ao fluxo (DFS) do site [https://flow.lyralemos.com.br/research/](https://flow.lyralemos.com.br/research/) - Site por meio do qual você coletou as respostas e mova o arquivo na pasta "raw-data" do projeto com o nome <../data/survey-dfs.csv>


  nome | nascimento | email | ... | atividade | `dimensao1` | `dimensao2` | ... |  `dimensao9` | `media` | `Q1` | `Q2` | ... | `Q36`  
  -----|------------|-------|-----|-----------|-------------|-------------|-----|--------------|---------|------|------|-----|------
  Sia Wainwright | 02-04-1999 | sia_wainwirght1992@gmail.com | ... | lições de matemática | 1.25 | 4.20 | ... | 2.33 | 4.23 | 2 | 4 | ... | 5 
  Jamila Weeks | 12-01-1995 | jamila2003@gmail.com | ... | lições de matemática | 2.45 | 3.45 | ... | 3.25 | 1.23 | 3 | 2 | ... | 2 
  Albert Silva | 31-03-1984 | albert.silva@hotmail.com | ... |  lições de matemática | 4.20 | 2.65 | ... | 1.25 | 2.25 | 1 | 5 | ... | 1 
  Ellie-May Cervantes | 02-04-1973 | eliane@yahoo.com | ... |  lições de matemática | 3.75 | 1.55 | ... | 1.35 | 2.45 | 5 | 1 | ... | 2 
  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... | ...

Para indicar os valores das dimensões/componentes do fluxo, você deve usar ponto "." como separador decimal. 
  
  * Os valores da coluna `UserID` apresentam o identificador único dos participantes do estudo.
    Esse identificador possibilita anonimizam dados sensiveis de cada participante, dados que permitem a identificação dos participantes
  * Os valores da coluna `media` apresentam a média da predisposição ao fluxo, média dos valores das `dimensao1` até `dimensao9`
  * Os valores da coluna `dimensao1` apresentam a predisposição para perceber _balanço de desafio/habilidade_ na atividade de interesse
  * Os valores da coluna `dimensao2` apresentam a predisposição para perceber _fusão ação e atenção_ na atividade de interesse
  * Os valores da coluna `dimensao3` apresentam a predisposição para perceber _objetivos claros_ na atividade de interesse
  * Os valores da coluna `dimensao4` apresentam a predisposição para perceber _feedback_ na atividade de interesse
  * Os valores da coluna `dimensao5` apresentam a predisposição para perceber _concentração_ na atividade de interesse
  * Os valores da coluna `dimensao6` apresentam a predisposição para perceber _controle_ na atividade de interesse
  * Os valores da coluna `dimensao7` apresentam a predisposição para perceber _perda autoconsciência_ na atividade de interesse
  * Os valores da coluna `dimensao8` apresentam a predisposição para perceber _transformação do tempo_ na atividade de interesse
  * Os valores da coluna `dimensao9` apresentam a predisposição para perceber _experiência autotélica_ na atividade de interesse

### Tabela com as respostas da experiência do fluxo (survey-0-dfs.csv)

Baixar as respostas do questionario de predisposição ao fluxo (DFS) do site [https://flow.lyralemos.com.br/research/](https://flow.lyralemos.com.br/research/) - Site por meio do qual você coletou as respostas e mova o arquivo na pasta "raw-data" do projeto com o nome <../raw-data/survey-0-fss.csv>


  nome | nascimento | email | ... | atividade | `dimensao1` | `dimensao2` | ... |  `dimensao9` | `media` | `Q1` | `Q2` | ... | `Q36`  
  -----|------------|-------|-----|-----------|-------------|-------------|-----|--------------|---------|------|------|-----|------
  Sia Wainwright | 02-04-1999 | sia_wainwirght1992@gmail.com | ... | lição da última semana | 2.35 | 4.20 | ... | 1.33 | 4.23 | 2 | 4 | ... | 5 
  Jamila Weeks | 12-01-1995 | jamila2003@gmail.com | ... | lição da última semana | 4.25 | 3.35 | ... | 4.25 | 4.23 | 3 | 2 | ... | 3 
  Albert Silva | 31-03-1984 | albert.silva@hotmail.com | ... |  lição da última semana | 2.20 | 4.65 | ... | 4.25 | 2.25 | 3 | 3 | ... | 4 
  Ellie-May Cervantes | 02-04-1973 | eliane@yahoo.com | ... |  lição da última semana | 4.25 | 1.45 | ... | 1.35 | 2.45 | 2 | 4 | ... | 2 
  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... | ...

Para indicar os valores das dimensões/componentes do fluxo, você deve usar ponto "." como separador decimal. 
  
  * Os valores da coluna `UserID` apresentam o identificador único dos participantes do estudo.
    Esse identificador possibilita anonimizam dados sensiveis de cada participante, dados que permitem a identificação dos participantes
  * Os valores da coluna `media` apresentam a média da experiência ao fluxo, média dos valores das `dimensao1` até `dimensao9`
  * Os valores da coluna `dimensao1` apresentam a informação de como os participantes perceberam _balanço de desafio/habilidade_ na atividade de interesse
  * Os valores da coluna `dimensao2` apresentam a informação de como os participantes perceberam a _fusão ação e atenção_ na atividade de interesse
  * Os valores da coluna `dimensao3` apresentam a informação de como os participantes perceberam os _objetivos claros_ na atividade de interesse
  * Os valores da coluna `dimensao4` apresentam a informação de como os participantes perceberam o _feedback_ na atividade de interesse
  * Os valores da coluna `dimensao5` apresentam a informação de como os participantes perceberam a _concentração_ na atividade de interesse
  * Os valores da coluna `dimensao6` apresentam a informação de como os participantes perceberam o _controle_ na atividade de interesse
  * Os valores da coluna `dimensao7` apresentam a informação de como os participantes perceberam a _perda autoconsciência_ na atividade de interesse
  * Os valores da coluna `dimensao8` apresentam a informação de como os participantes perceberam a _transformação do tempo_ na atividade de interesse
  * Os valores da coluna `dimensao9` apresentam a informação de como os participantes perceberam a _experiência autotélica_ na atividade de interesse

### Tabela com as respostas da experiência do fluxo (survey-0-qpj.csv)

Baixar as respostas do questionario de perfil de jogador (QPJ-Br) do seu repositório de [Google Forms](https://docs.google.com/forms/)
e copiar ele na pasta "raw-data" do projeto com o nome <../raw-data/survey-0-qpj.csv>

| Carimbo de data/hora | Nome completo | Turma | email | ... estar em vantagem em relação aos outros jogadores? | ... | ... quanto tempo você passa customizando seu personagem durante a criação dele? |
|----------------------|---------------|-------|-------|--------------------------------------------------------|-----|------------------------------|
|  6/16/20 9:25        | Sia Wainwright | Zats | sia_wainwirght1992@gmail.com | 1 | ... | Frequentemente |                                                                 
|  6/16/20 11:00       | Wiktoria Becker |Franklin | wilkit@example.com       | 5 | ... | Frequentemente |
|  6/16/20 13:56       | Ellie-May Cervantes | Zats | eliane@yahoo.com | 2 | ... | Pouquíssimo tempo |                                                              
|  6/16/20 13:23       | Albert Silva | Johnson | albert.silva@hotmail.com | 3 | ... | Não sei ao certo |  
| ... | ... | ... | ... | ... | ... | ... |

Os valores seguintes apresentam a correspondencia de etiquetas atribuidos para cada item da coluna do questionario QPJ-Br
  * `ItemAcom0` para a questão `qual é a importância de estar em vantagem em relação aos outros jogadores?`
  * `ItemAcom3` para a questão `qual é a importância de observar seu desempenho em relação a outros jogadores?`
  * `ItemAcom5` para a questão `qual é a importância de derrotar outros jogadores?`
  * `ItemAcom6` para a questão `com que frequência tenta provocar ou irritar de propósito outros jogadores?`
  * `ItemAcom8` para a questão `você gosta de fazer coisas que incomodam outros jogadores?`
  * `ItemAcom9` para a questão `qual é a importância de competir com outros jogadores?` 
  * `ItemAAva2` para a questão `qual é a importância de tornar-se muito bom em um jogo?`
  * `ItemIcus0` para a questão `com que frequência pensa em itens ou características que poderiam ser mudadas para customizar a aparência do seu personagem ou o jogo em si?`
  * `ItemIcus1` para a questão `qual é a importância de que estejam combinando em cor e estilo as armadura ou roupas de seu personagem ou que as peças do jogo tenham uma aparência interessante?`
  * `ItemIcus3` para a questão `qual é a importância de que a aparência do seu personagem seja diferente da aparência de outros personagens?`
  * `ItemIcus9` para a questão `quanto tempo você passa customizando seu personagem durante a criação dele?`
  * `ItemIrol8` para a questão `você gosta de estar imerso em um mundo de fantasia?`
  * `ItemSrel0` para a questão `você gosta de conversa com outros jogadores (on-line) sobre seus problemas/questões pessoais?`
  * `ItemSrel1` para a questão `com que frequência outros jogadores (on-line) te ofereceram ajuda quando você teve um problema na vida real?`
  * `ItemSrel9` para a questão `com que frequência tem conversas significativas com outros jogadores?`
  * `ItemSsoc7` para a questão `você gosta de ajudar outros jogadores?`
  * `ItemSsoc8` para a questão `você gosta de conhecer outros jogadores?`
  * `ItemSsoc9` para a questão `com que frequência conversar com outros jogadores?`
  * `ItemStra2` para a questão `com que frequência procura fazer parte de um grupo em jogos?`

Para indicar os niveis de preferência por cada um dos componentes realização, social e imersão, você deve usar ponto "." como separador decimal.   
  * Os valores da coluna `UserID` apresentam o identificador único dos participantes do estudo.
    Esse identificador possibilita anonimizam dados sensiveis de cada participante, dados que permitem a identificação dos participantes
  * Os valores da coluna `realizacao` apresentam a média da preferência de cada participante pelo componentes de _realização_,
    média dos valores nos itens: `ItemAcom0`, `ItemAcom3`, `ItemAcom5`, `ItemAcom6`, `ItemAcom8`, `ItemAcom9` e `ItemAAva2` 
    <pre>realizacao = (ItemAcom0+ItemAcom3+ItemAcom5+ItemAcom6+ItemAcom8+ItemAcom9+ItemAAva2)/7</pre>
  * Os valores da coluna `social` apresentam a média da preferência de cada participante pelo componentes de _imersão_,
    média dos valores nos itens: `ItemSrel0`, `ItemSrel1`, `ItemSrel9`, `ItemSsoc7`, `ItemSsoc8`, `ItemSsoc9` e `ItemStra2`
    <pre>social = (ItemSrel0+ItemSrel1+ItemSrel9+ItemSsoc7+ItemSsoc8+ItemSsoc9+ItemStra2)/7</pre>
  * Os valores da coluna `imersao` apresentam a média da preferência de cada participante pelo componentes de _socialização_,
    média dos valores nos itens: `ItemIcus0`, `ItemIcus1`, `ItemIcus3`, `ItemIcus9` e `ItemIrol8`
    <pre>imersao= (ItemIcus0+ItemIcus1+ItemIcus3+ItemIcus9+ItemIrol8)/5</pre>


### Tabela com as respostas do questionário de perfil de jogador (survey-qpj.csv)

Baixar as respostas do questionario de perfil de jogador (QPJ-Br) do seu repositório de [Google Forms](https://docs.google.com/forms/)
e copiar ele na pasta "raw-data" do projeto com o nome <../raw-data/survey-0-qpj.csv>

| Carimbo de data/hora | Nome completo | Turma | email | ... estar em vantagem em relação aos outros jogadores? | ... | ... quanto tempo você passa customizando seu personagem durante a criação dele? |
|----------------------|---------------|-------|-------|--------------------------------------------------------|-----|------------------------------|
|  6/16/20 9:25        | Sia Wainwright | Zats | sia_wainwirght1992@gmail.com | 1 | ... | Frequentemente |                                                                 
|  6/16/20 11:00       | Wiktoria Becker |Franklin | wilkit@example.com       | 5 | ... | Frequentemente |
|  6/16/20 13:56       | Ellie-May Cervantes | Zats | eliane@yahoo.com | 2 | ... | Pouquíssimo tempo |                                                              
|  6/16/20 13:23       | Albert Silva | Johnson | albert.silva@hotmail.com | 3 | ... | Não sei ao certo |  
| ... | ... | ... | ... | ... | ... | ... |

Os valores seguintes apresentam a correspondencia de etiquetas atribuidos para cada item da coluna do questionario QPJ-Br
  * `ItemAcom0` para a questão `qual é a importância de estar em vantagem em relação aos outros jogadores?`
  * `ItemAcom3` para a questão `qual é a importância de observar seu desempenho em relação a outros jogadores?`
  * `ItemAcom5` para a questão `qual é a importância de derrotar outros jogadores?`
  * `ItemAcom6` para a questão `com que frequência tenta provocar ou irritar de propósito outros jogadores?`
  * `ItemAcom8` para a questão `você gosta de fazer coisas que incomodam outros jogadores?`
  * `ItemAcom9` para a questão `qual é a importância de competir com outros jogadores?` 
  * `ItemAAva2` para a questão `qual é a importância de tornar-se muito bom em um jogo?`
  * `ItemIcus0` para a questão `com que frequência pensa em itens ou características que poderiam ser mudadas para customizar a aparência do seu personagem ou o jogo em si?`
  * `ItemIcus1` para a questão `qual é a importância de que estejam combinando em cor e estilo as armadura ou roupas de seu personagem ou que as peças do jogo tenham uma aparência interessante?`
  * `ItemIcus3` para a questão `qual é a importância de que a aparência do seu personagem seja diferente da aparência de outros personagens?`
  * `ItemIcus9` para a questão `quanto tempo você passa customizando seu personagem durante a criação dele?`
  * `ItemIrol8` para a questão `você gosta de estar imerso em um mundo de fantasia?`
  * `ItemSrel0` para a questão `você gosta de conversa com outros jogadores (on-line) sobre seus problemas/questões pessoais?`
  * `ItemSrel1` para a questão `com que frequência outros jogadores (on-line) te ofereceram ajuda quando você teve um problema na vida real?`
  * `ItemSrel9` para a questão `com que frequência tem conversas significativas com outros jogadores?`
  * `ItemSsoc7` para a questão `você gosta de ajudar outros jogadores?`
  * `ItemSsoc8` para a questão `você gosta de conhecer outros jogadores?`
  * `ItemSsoc9` para a questão `com que frequência conversar com outros jogadores?`
  * `ItemStra2` para a questão `com que frequência procura fazer parte de um grupo em jogos?`

Para indicar os niveis de preferência por cada um dos componentes realização, social e imersão, você deve usar ponto "." como separador decimal.   
  * Os valores da coluna `UserID` apresentam o identificador único dos participantes do estudo.
    Esse identificador possibilita anonimizam dados sensiveis de cada participante, dados que permitem a identificação dos participantes
  * Os valores da coluna `realizacao` apresentam a média da preferência de cada participante pelo componentes de _realização_,
    média dos valores nos itens: `ItemAcom0`, `ItemAcom3`, `ItemAcom5`, `ItemAcom6`, `ItemAcom8`, `ItemAcom9` e `ItemAAva2` 
    <pre>realizacao = (ItemAcom0+ItemAcom3+ItemAcom5+ItemAcom6+ItemAcom8+ItemAcom9+ItemAAva2)/7</pre>
  * Os valores da coluna `social` apresentam a média da preferência de cada participante pelo componentes de _imersão_,
    média dos valores nos itens: `ItemSrel0`, `ItemSrel1`, `ItemSrel9`, `ItemSsoc7`, `ItemSsoc8`, `ItemSsoc9` e `ItemStra2`
    <pre>social = (ItemSrel0+ItemSrel1+ItemSrel9+ItemSsoc7+ItemSsoc8+ItemSsoc9+ItemStra2)/7</pre>
  * Os valores da coluna `imersao` apresentam a média da preferência de cada participante pelo componentes de _socialização_,
    média dos valores nos itens: `ItemIcus0`, `ItemIcus1`, `ItemIcus3`, `ItemIcus9` e `ItemIrol8`
    <pre>imersao= (ItemIcus0+ItemIcus1+ItemIcus3+ItemIcus9+ItemIrol8)/5</pre>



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
