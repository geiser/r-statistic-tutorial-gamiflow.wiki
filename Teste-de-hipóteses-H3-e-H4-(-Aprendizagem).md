
## Passo 1: Preparação dos dados 

Elabore a tabela de dados da pre-teste e pos-teste de conhecimento (como mostrado no exemplo a seguir). Tabela completa disponível em [https://github.com/geiser/r-statistic-tutorial-gamiflow/blob/master/raw-data/data-for-evaluation-learning.csv](https://github.com/geiser/r-statistic-tutorial-gamiflow/blob/master/raw-data/data-for-evaluation-learning.csv) 

 | ID | cenario | `realizacao` | Acom0 | Acom5 | Acom9 | AAva2 | Acom3 | Acom8 | Acom6 | `social` | Ssoc6 | Ssoc7 | Ssoc8 | Srel1 | Stra2 | Srel0 | Srel9 | `imersao` | Icus3 | Icus1 | Irol8 | Icus0 | Icus9 | `pre.score` | `pos.score` | `dif.score` |
 |----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
 | P01 | gamificado | 2.57 | 2 | 2 | 3 | 4 | 1 | 5 | 1 | 2.42 | 2 | 2 | 3 | 3 | 1 | 5 | 1 | 2.00 | 2 | 2 | 1 | 3 | 2 | 5.25 | 7.00 | 1.75 |
 | P02 | não.gamificado | 3 | 2 | 2 | 5 | 4 | 2 | 1 | 5 | 2.85 | 1 | 3 | 2 | 3 | 5 | 5 | 1 | 1.80 | 3 | 1 | 1 | 2 | 2 | 5.00 | 8.50 | 3.50 |
 | P03 | gamificado | 1.71 | 1 | 1 | 3 | 2 | 1 | 3 | 1 | 2.85 | 2 | 3 | 3 | 2 | 1 | 4 | 5 | 5.40 | 1 | 5 | 6 | 7 | 8 | 2.75 | 6.00 | 3.25 |
 | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

[Para valores númericos empregar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores da coluna `ID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não.gamificado) no qual foi atribuído cada participante
  * Os valores da coluna `realizacao` apresentam a média da preferência de cada participante pelo componentes de _realização_. Isso é a média dos valores nos itens: `Acom0`,`Acom5`,`Acom9`,`AAva2`,`Acom3`,`Acom8`,`Acom6`.
    <pre>realizacao = (ItemAcom0+ItemAcom3+ItemAcom5+ItemAcom6+ItemAcom8+ItemAcom9+ItemAAva2)/7</pre>
    Os valores das colunas seguintes correspondem as perguntas do questionário QPJ-Br seguintes:
    * `Acom0`: Qual é a importância de estar em vantagem em relação aos outros jogadores?
    * `Acom5`: Qual é a importância de derrotar outros jogadores?
    * `Acom9`: Qual é a importância de competir com outros jogadores?
    * `AAva2`: Qual é a importância de tornar-se muito bom em um jogo?
    * `Acom3`: Qual é a importância de observar seu desempenho em relação a outros jogadores?
    * `Acom8`: Você gosta de fazer coisas que incomodam outros jogadores?
    * `Acom6`: Com que frequência tenta provocar ou irritar de propósito outros jogadores?
  * Os valores da coluna `social` apresentam a média da preferência de cada participante pelo componentes de _socialização_. Isto é a média dos valores nos itens: `Ssoc6`,`Ssoc7`, `Ssoc8`, `Srel1`, `Stra2`, `Srel0`, `Srel9`.
    <pre>social = (Ssoc6+Ssoc7+Ssoc8+Srel1+Stra2+Srel0+Srel9)/7</pre>
    Os valores das colunas seguintes correspondem as perguntas do questionário QPJ-Br seguintes:
    * `Ssoc6`: você gosta de conhecer outros jogadores?
    * `Ssoc7`: você gosta de ajudar outros jogadores?
    * `Ssoc8`: você gosta de conversar com outros jogadores?
    * `Srel1`: Com que frequência outros jogadores (on-line) te ofereceram ajuda quando você teve um problema na vida real?
    * `Stra2`: Com que frequência procura fazer parte de um grupo em jogos?
    * `Srel0`: Com que frequência conversa com outros jogadores (on-line) sobre seus problemas/questões pessoais?
    * `Srel9`: com que frequência tem conversas significativas com outros jogadores?
  * Os valores da coluna `imersao` apresentam a média da preferência de cada participante pelo componentes de _socialização_. Isto é a média dos valores nos itens: `Icus3`, `Icus1`, `Irol8`, `Icus0` e `Icus9`  no questionario QPJ-Br
    <pre>imersao = (Icus3+Icus1+Irol8+Icus0+Icus9)/5</pre>
    Os valores das colunas seguintes correspondem as perguntas do questionário QPJ-Br seguintes:
    * `Icus3`: Qual é a importância de que a aparência do seu personagem seja diferente da aparência de outros personagens?
    * `Icus1`: Qual é a importância de que estejam combinando em cor e estilo as armadura ou roupas de seu personagem ou que as peças do jogo tenham uma aparência interessante?
    * `Irol8`: Você gosta de estar imerso em um mundo de fantasia?
    * `Icus0`: Com que frequência pensa em itens ou características que poderiam ser mudadas para customizar a aparência do seu personagem ou o jogo em si?
    * `Icus9`: Quanto tempo você passa customizando seu personagem durante a criação dele?
  * Os valores da coluna `pre.score` representam a nota obtida pelo participante durante o pre-teste de conhecimento (resultado do teste aplicado antes do experimento).
  * Os valores da coluna `pos.score` representam a nota obtida pelo participante durante o pos-teste de conhecimento (resultado do teste aplicado depois do experimento).
  * Os valores da coluna `dif.score` representam a diferença da nota obtida pelo participante durante o pos-teste e pre-teste.
    <pre>dif.score = pos.score-pre.score</pre>

## Passo 2: Condução do teste ANCOVA para avaliar a hipótese H3
 
* Realizar o teste [ANCOVA](Estatística-do-Teste-ANCOVA) empregando como:
  * Variáveis independentes entre sujeitos: `cenario`
  * Covariância: `pre.score`
  * Variável dependentes: `pos.score`

## Passo 3: Condução do teste ANCOVA para avaliar a hipótese H4

### Passo 3.1: Em relação aos estudantes com diferentes níveis de preferência por componentes de realização.

* Realizar o teste [ANCOVA](Estatística-do-Teste-ANCOVA) empregando como:
  * Variáveis independentes entre sujeitos: `cenario` e `realizacao`
  * Covariância: `pre.score`
  * Variável dependentes: `pos.score`

### Passo 3.2: Em relação aos estudantes com diferentes níveis de preferência por componentes de socialização.

* Realizar o teste [ANCOVA](Estatística-do-Teste-ANCOVA) empregando como:
  * Variáveis independentes entre sujeitos: `cenario` e `socializacao`
  * Covariância: `pre.score `
  * Variável dependentes: `pos.score`

### Passo 3.3: Em relação aos estudantes com diferentes níveis de preferência por componentes de imersão.
  * Variáveis independentes entre sujeitos: `cenario` e `imersao`
  * Covariância: `pre.score`
  * Variável dependentes: `pos.score`



