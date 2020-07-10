# Removendo as respostas descuidadas

* [Pré-requisitos: Tabelas com dados dos anonimizados](Anonimização-dos-dados#pré-requisitos-tabelas-com-dados-dos-experimentos)


## Como é feita a remoção de respostas descuidadas empregando o pacote careless

Os dois métodos fundamentais para efetuar a remoção de respostas descuidadas são:
1. D
2. E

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
![careless boxplot for DFS](figs/careless_dfs_boxplot.png)

O boxplot mostra que as observações 3 e 20 têm claramente valores muito altos no índices de sequência repetida,
indicando que eles correspondem a respostas descuidadas.
Não há nenhuma regra geral para definir valores de corte baseado no índice da funçao `longstring()`,
mas pode ser considerado como regra, índices com sequencias mais longas do que 2/3 parte do número total do itens.


## Variabilidade da resposta intraindividual 

A variabilidade da resposta intra-individual (VRI) é semelhante ao índice da função longstring().
É definido como o desvio padrão de respostas das respostas consecutivas para um indivíduo.
Considere, como exemplo, o seguinte conjunto de respostas de itens:

x <- c(4 , 5 , 4 , 5 , 4 , 5 , 4 , 5 , 4 , 5) 

O indivíduo alterna entre a opção 4 e a opção 5 em todos os itens.
Esse padrão de resposta corresponde a uma desviação estandar de 0.52704627669473, o qual é o valor da VRI.
VRI considerado baixo, correspondente a uma resposta descuidada.

(careless_dfs_irv <- irv(resp_dfs_dat))

[1] 0.8086830 1.2369958 0.9373214 1.3093073 1.3093073 1.1584746 1.2302407 1.0675592 1.0675592 1.3601471 0.0000000
[12] 1.4949651 1.4417252 0.5070926 1.3809934 1.4105611 0.8558853 0.9495195 0.9444911 0.9202312 1.0954451 1.0419761
[23] 0.8742344 0.8203754 1.2067929 1.4928401 0.2803060 1.4700718 1.2955969 1.6122054 1.6609426 1.5044906 1.2955969
[34] 1.1801937 1.3624791 1.3961398 1.3832903 1.5147424 1.3093073 1.3755230 1.2331403 1.4105611 1.3484265 1.1282801
[45] 1.2683573 1.0370134 1.1801937 1.0823255 1.1338934 1.2608261 1.2276575 0.8669413 1.0790207 1.1952286 1.0896337
[56] 0.9258201 0.8873002 1.1026663 1.0823255 1.1335434



> head(careless_irv_df)
  resp       IRV Q1 Q2 Q3 Q4 Q5 Q6 Q7 Q8 Q9 Q10 Q11 Q12 Q13 Q14 Q15 Q16 Q17 Q18 Q19 Q20 Q21 Q22 Q23 Q24 Q25 Q26
1   11 0.0000000  4  4  4  4  4  4  4  4  4   4   4   4   4   4   4   4   4   4   4   4   4   4   4   4   4   4
2   27 0.2803060  2  2  1  1  1  1  1  1  1   1   1   1   1   1   1   1   1   1   1   1   1   1   1   1   1   1
3   14 0.5070926  1  2  1  2  1  2  1  2  1   2   1   2   1   2   1   2   1   2   1   2   1   2   1   2   1   2
4    1 0.8086830  3  4  4  3  2  4  4  4  4   3   4   4   4   2   2   2   2   2   3   4   4   4   3   4   4   4
5   24 0.8203754  4  4  4  5  5  5  5  5  4   4   5   4   5   5   4   3   4   5   5   3   4   3   5   3   5   3
6   17 0.8558853  4  4  5  4  4  4  5  4  5   5   4   5   5   5   3   5   2   5   5   4   3   5   5   5   4   5





O IRV pode ser calculado chamando irv(). Dunn et al. (2018) propõem que o IRV também seja calculado para subconjuntos do questionário, a fim de detectar uma resposta descuidada que ocorre apenas durante uma subseção do questionário (por exemplo, no final, quando ocorre a exaustão do ego). Em vez de dividir manualmente o questionário e alimentá-lo com a função por partes, você pode fazer isso chamando irv()com os argumentos split = TRUE e num.split = n, onde n é o número de subconjuntos nos quais você deseja dividir o conjunto de dados. A função tentará dividir o conjunto de dados em subconjuntos de tamanhos iguais.

careless_irv <- irv ( careless_dataset2 , split =  TRUE , num.split =  4 ) 
head(careless_irv)

<pre>
irvTotal	irv1	irv2	irv3	irv4
2.127834	2.605763	2.000000	1,705872	2.160247
1.750729	2.227106	1.810157	1.258306	1.107550
1.722225	1.929594	1,485485	1.779513	1.719496
1.942715	2.084067	1.894730	1.734935	1.908752
1.787273	1.598958	2.185559	1,732051	1.630951
1.904911	2.035518	1.724336	1.683251	2.051828
</pre>

Como mostrado, a função retorna o IRV para todo o conjunto de dados e para cada subconjunto.


Previo a esses dois passos efetuamos a leitura da distribuição dos participantes mediante o comando ``read_csv'' como mostrado a seguir. 

```r
participants <- read_csv("raw-data/participants.csv")
```

Com a tabela de distribuição dos participantes na variável ``participants'', efetuamos a geração de identificadores únicos dos participantes na columna ``UserID'' mediante o comando digests como mostrado a seguir:

```r
participants[["UserID"]] <- sapply(participants$nome, FUN = function(x) {
  digest(x, algo = "crc32")
})
```

No exemplo anterior os valores indicados nas columna ``nome'' são usados para gerar cada um dos identificadores únicos. Para efetuar a geração desses identificadores empregando o ``email'' como base empregamos o seguinte commando:


```r
participants[["UserID"]] <- sapply(participants$email, FUN = function(x) { 
  digest(x, algo = "crc32")
})
```

O parâmetro ``algo'' é usado para definir o algoritmo a ser usado na geração de identificadores únicos.
Os valores possíveis para o parâmetro do algo são "md5", "sha1", "crc32", "sha256", "sha512", "xxhash32", "xxhash64", "murmur32" ou "spookyhash".

Uma vez gerados os identificadores únicos, podemos salvar os dados da distribuição dos participantes por cenário (não gamificado e gamificado) no arquivo <../data/participants.csv>. Apenas as columnas de identificador de usuário (``UserID``) e cenário (``cenario``) são relevantes.

```r
write_csv(participants[,c("UserID","cenario")], "data/participants.csv")
```

### Passo 2: Empregar a tabela anonimizada para remover dados sensíveis

Vamos exemplificar a anonimização das respostas coletadas usando o questionário FSS (experiência de fluxo)

Para fazer a leitura do arquivo CSV das respostas coletadas no questionário FSS, efetuar o seguinte commando.

```r
pre_fss <- read_csv("raw-data/survey-0-fss.csv")
```

Para a anonimização das respostas do questionário FSS, devemos combinar os dados da tabela participante ``participants`` com os dados das respostas coletadas no questionário FSS indicados na tabela ``pre_fss``. Para isso, efetuamos o commando:

```r
fss <- merge(participants, pre_fss, by='email')
```

A combinação é efetuada mediante o parâmetro ``by`` que indica a columna a ser usada para efetuar a combinação de dados.
O comando ``merge'' faz com que dois conjuntos de dados sejam combinado por meio de um ou mais campos em comum.
Esses campos em comum são especificados no parâmetro ``by`` e no exemplo anterior ele é o email.

Agora selecionamos apenas os dados não sensíveis do questionario FSS anonimizado mediante o comando ``select``
como mostrado a seguir:

```r
(fss <- select(fss,
              starts_with("UserID"),     # identificado único
              starts_with("cenario"),    # distribuição do participante entre cenário gamificado e não gamificado
              starts_with("media"),      # score da media de fluxo
              starts_with("dimensao"),   # score da dimensao 1 até 9 
              starts_with("Q")))         # resposta no item Q1 até Q36
```

<pre>
     UserID        cenario    media dimensao1   ...   dimensao9   Q1   ...   Q36
1  7b3f904c     gamificado 3.607143      3.00   ...        3.00    4   ...     5
2  c0ec43e5 não gamificado 2.888889      2.25   ...        2.50    1   ...     4
...
</pre>

Os dados não sensíveis do FSS são considerados:
 - a coluna ``UserID`` com o identificador único do usuário 
 - a coluna ``media`` que apresenta a média da experiência de fluxo
 - as colunas que iniciam com o termo ``dimensao`` (``dimensao1`` ... ``dimensao9``) referidas os valores das dimensões no questionario FSS
 - as colunas que iniciam com o termo ``Q`` (``Q1`` ... ``Q36``) referidas as respostas a cada item do questionario FSS

Finalmente, salvamos o resultado da tabela anonimizada no arquivo <../data/survey-fss.csv> mediante o comando:
```r
write_csv(fss, "data/survey-fss.csv")
```

## Scripts para a anonimização dos dados

* O arquivo [00-anonymizing.R](https://github.com/geiser/r-statistic-tutorial-gamiflow/blob/master/00-anonymizing.R) apresenta o script de R para a anonimização de todas as respostas coletadas empregandos os questionários FSS, DFS, pré-teste, pós-teste e QPJ-Br.
* Se você precisa fazer a anonimização de outras tabelas, pode usar o mesmo processo apresentado nesta seção, acresentando mais linhas no arquivo [00-anonymizing.R](https://github.com/geiser/r-statistic-tutorial-gamiflow/blob/master/00-anonymizing.R)
