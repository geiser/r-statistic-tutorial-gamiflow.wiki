
**Conteúdo**

* [O que é o teste ANOVA?](#o-que-é-o-teste-anova)
* [Teste ANOVA fatorial (factorial ANOVA)](#teste-anova-fatorial-factorial-anova)
  * [Como preparar os dados para o teste ANOVA fatorial](#como-preparar-os-dados-para-o-teste-anova-fatorial)
  * [Como efetuar o teste ANOVA fatorial em rshiny-statistics](#como-efetuar-o-teste-anova-fatorial-em-rshiny-statistics)
  * [Como reportar os resultados do teste ANOVA fatorial](#como-reportar-os-resultados-do-teste-anova-fatorial)

## O que é o teste ANOVA?


Às vezes, queremos examinar mais de dois grupos de dados e compará-los. Queremos ver se mais de dois grupos de dados são diferentes. Embora possamos usar testes-T para comparar as médias de dois grupos diferentes de dados, precisamos de um tipo diferente de teste ao comparar três ou mais grupos.

 

Podemos usar um teste ANOVA de uma via para comparar três ou mais grupos ou condições em um experimento. Uma ANOVA de 1 via pode ajudá-lo a descobrir se as médias para cada grupo / condição são significativamente diferentes umas das outras ou se são relativamente iguais. Se as médias forem significativamente diferentes, você pode dizer que a variável que está sendo manipulada, sua variável independente (IV), teve um efeito sobre a variável que está sendo medida, sua variável dependente (DV). Provavelmente, você será solicitado a fazer dois tipos populares de testes ANOVA de uma via no SPSS, portanto, falaremos sobre cada um.

O teste ANCOVA é usada para comparar as médias entre dois ou mais grupos levando em consideração a variabilidade de uma outra variável continua, chamada de covariável. Em outras palavras, ANCOVA permite comparar as médias de dois ou mais grupos independentes considerando o grau de dependência entre a variável mesurada e a covariável.

> Por exemplo, você pode querer comparar os resultados de uma “prova de aprendizagem” (variável messurada - DV dependent variable - variável dependente) por “diferentes sexo” (variável independente entre sujeitos - between-subject independent variable) levando em consideração o “conhecimento prévio” (covariável).

O teste ANCOVA pode ser também entendido como uma extensão do teste ANOVA que incorpora uma variável covariável, a qual é considerada variável de ajuste para as variáveis independentes entre sujeitos do experimento.

 * **Variável Dependente (_Depedent Variable_ - DV)**: variável que esta sendo messurada (e.g. nota de aprendizado, score, tempo no sistema).
 * **Variável Independente entre Sujeitos (_Between-Subject Indepedent Variable_- IV)**: variável continua sendo manipulada (e.g. tratamento = {cenário A, cenário X}) ou característica que divide a amostra de estudo diferentes grupos (e.g sexo = {másculino, femenino})
 * **Covariável (_Covariate_ - Cov)**: variável de ajuste usada para medir variabilidade conjunta com a variável dependente, variável que está sendo messurada. Quando há covariância positiva, se há valores maiores na covariável é esperado que existam valores na variável mesurada (variável dependente), e o mesmo vale para os valores menores. Quando há covariância negativa, se há valores maiores na covariável é esperado valores menores na variável messurada e se há valores menores na covarável é esparado valores maiors na variável.

## Como preparar os dados para o teste ANCOVA

Vamos empregar o seguinte exemplo para ajudar você a entender como preparar seus dados para rodar o teste ANCOVA na aplicação rshiny-statistic.

> Suponha que você fez um experimento para estudar o efeitos na "experiência de fluxo dos estudantes" (DV - _variável dependente_) de dois cenários de aprendizagem diferentes - "gamificado vs não gamificado" (IV - _variável independente entre sujeitos_) empregando como ajuste a "predisposição na experiência de fluxo" (Cov - _covariável_). Os estudantes participantes foram divididos em dois grupos, metade deles participou do cenário sem gamificação e a outra metade participou do cenário gamificado. 

Assim, para conduzir um teste ANCOVA em rshiny-statistics deverá ser preparadada uma tabela no excel ou no google spreadsheet com no mínimo os dados seguintes: 

| UserID | cenario| media.fss | media.dfs |
|:-------|:-------:|:--------:|:---------:|
| P01 | não gamificado | 3.23 | 1.23 |
| P02 | gamificado      | 2.24 | 1.12 |
| P03 | não gamificado      | 1.23 | 1.00 |
| ... | ...           | ... | ... |
| P98 | gamificado | 3.34 | 1.23 |

* A columna com o identificador do participante (e.g. `UserID` é a columna com o identificador do participante)
* A columna com informação da variável independente entre sujeitos que define as duas condições a serem avaliadas (e.g. `cenario` é a columna com informação da variável independente que indica se o respondente participou do cenário gamificado ou não)
* A columna com informação da variável dependente onde é indicado valor mesurado para cada participante (e.g. a `media.fss` da experiência de fluxo mesurada para cada participante do cenário gamificado ou não)
* A columna com informação da covariável onde é indicado valor mesurado para cada participante (e.g. a `media.dfs` da predisposição na experiência de fluxo mesurada para cada participante do cenário gamificado ou não)


## Como efetuar o teste ANCOVA em rshiny-statistics

  [![Watch the video](https://img.youtube.com/vi/kSDY78TxsLc/hqdefault.jpg)](https://www.youtube.com/embed/kSDY78TxsLc)

## Como reportar os resultados do teste ANCOVA

É uma boa ideia relatar os resultados do teste ANCOVA empregando o estilo APA. Isso ajudará ao leitor a compreender melhor os resultados. O estilo APA dos resultados consiste básicamente de 4 partes, o tipo de teste, a diferença entre factores, as diferenças entre as condições e indicar os resultados em palavras que qualquer pessoa possa entender.

1. **Tipo de teste**

   Você pode relatar os resultados empregando o seguinte modelo.

   > Após controlar (covariância) _________ como covariânça, o teste ANCOVA entre os fatores (variáveis independentes entre sujeito - IV) _________ (descrever cada um dos níveis/condições ________ ) foi conduzida para determinar a diferença estatisticamente significativa no (o que é messurado como DV - variável dependente) _________.”

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > Após controlar a "predisposição da experiência de fluxo" (media.dfs - como covariânça), o teste ANCOVA entre os fatores "cenário" (nas condições "não gamificado", "gamificado") foi conduzido para determinar a diferença estatisticamente significativa na "experiência de fluxo" (media.fss).

2. **Diferenças entre fatores**
 
   Você pode indicar as diferenças significativas entre os fatores do teste ANCOVA usando o modelo seguinte.
   
   > Para a (variável dependente) "_________", houve efeitos estatisticamente significativos para o fator (variáveis independentes entre sujeito - between-subject IV) "_________" com F (__,__) = _________, p = _________ e ges = _________ (tamanho do efeito).

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > Para a "experência de fluxo" (media.fss), houve efeitos estatisticamente significativos para o fator "cenário" com F(1,48) = 52.85, p < 0.0001 e ges = 0.524 (tamanho de efeito)

3. **Diferenças entre condições**

   Você pode indicar as diferenças significativas do teste EMMs (Estimated Marginal Means) que determina a diferença entre as médias das condições do teste ANCOVA mediante o modelo seguinte, onde "adj M" é a média estimada e SE é o "Erro Padrão".

   > Comparações entre condições usando Estimated Marginal Means (EMMs) foram efetuadas para encontrar diferenças significativas com valores de p ajustados usando o método (método de p ajuste empregado) "_________". Para a (variável dependente - DV - o que é messurado) "_________", as médias dos mínimos quadrados para o (variável independente entre sujeitos) _________ = (condição/nivel 1) "_________" (adj M = _________, SE = _________) foi significativamente diferente do (variável independente entre sujeitos) _________  = (condição/nivel 2) "_________" (adj M = _________, SE = _________) com p.adj = _________.

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > Comparações entre condições usando Estimated Marginal Means (EMMs) foram efetuadas para encontrar diferenças significativas com valores de p ajustados usando o método "bonferroni". Para a "experiência de fluxo" media.fss, as médias dos mínimos quadrados para o cenário = "gamificado" (adj M = 3,278, SE = 0,1259) foi significativamente diferente do cenário = "não gamificado" (adj M = 2,3597, SE = 0,1214) com p.adj = 0.0003.

4. **Resultados em palavras que qualquer pessoa possa entender**

   Empregando o exemplo apresentado nesta seção

   > Os resultados sugerem que a gamificação tem um efeito na experiência de fluxo dependente de sua predisposição na experiência de fluxo. Especificamente, nossos resultados sugerem que, a experiência de fluxo está diretamente relacionada com a predisposição da experiência de fluxo e que quando estudantes brasileiros participam do cenário gamificado, eles tem melhor experiência de fluxo.

   Para efetuar a análises é em palavras que qualquer pessoa pode entender deve-se observar o teste de linearidade, teste no qual é indicado a relação entre a predisposição de fluxo e experiência de fluxo como apresentado nas figuras a seguir.

   ![linearity test example](https://raw.githubusercontent.com/geiser/r-statistic-tutorial-gamiflow/master/imgs/linearity-test.png)

Em conjunto o relatório do teste t exemplo é:

> Após controlar a "predisposição da experiência de fluxo" (media.dfs - como covariânça), o teste ANCOVA entre os fatores "cenário" (nas condições "não gamificado", "gamificado") foi conduzido para determinar a diferença estatisticamente significativa na "experiência de fluxo" (media.fss). Comparações entre condições usando Estimated Marginal Means (EMMs) foram efetuadas para encontrar diferenças significativas com valores de p ajustados usando o método "bonferroni". Para a "experiência de fluxo" media.fss, as médias dos mínimos quadrados para o cenário = "gamificado" (adj M = 3,278, SE = 0,1259) foi significativamente diferente do cenário = "não gamificado" (adj M = 2,3597, SE = 0,1214) com p.adj = 0.0003. Os resultados sugerem que a gamificação tem um efeito na experiência de fluxo dependente de sua predisposição na experiência de fluxo. Especificamente, nossos resultados sugerem que, a experiência de fluxo está diretamente relacionada com a predisposição da experiência de fluxo e que quando estudantes brasileiros participam do cenário gamificado, eles tem melhor experiência de fluxo.

