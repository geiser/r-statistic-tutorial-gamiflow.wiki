
**Conteúdo**

* [O que é o teste ANOVA?](#o-que-é-o-teste-anova)
* [Teste ANOVA fatorial (factorial ANOVA)](#teste-anova-fatorial-factorial-anova)
  * [Como preparar os dados para o teste ANOVA fatorial](#como-preparar-os-dados-para-o-teste-anova-fatorial)
  * [Como efetuar o teste ANOVA fatorial em rshiny-statistics](#como-efetuar-o-teste-anova-fatorial-em-rshiny-statistics)
  * [Como reportar os resultados do teste ANOVA fatorial](#como-reportar-os-resultados-do-teste-anova-fatorial)
* [Teste ANOVA de medidas repetidas (repeated measures ANOVA)](#teste-anova-de-medidas-repetidas-repeated-measures-anova)
  * [Como preparar os dados para o teste ANOVA de medidas repetidas](#como-preparar-os-dados-para-o-teste-anova-de-medidas-repetidas)
  * [Como efetuar o teste ANOVA de medidas repetidas em rshiny-statistics](#como-efetuar-o-teste-anova-de-medidas-repetidas-em-rshiny-statistics)
  * [Como reportar os resultados do teste ANOVA de medidas repetidas](#como-reportar-os-resultados-do-teste-anova-de-medidas-repetidas)


## O que é o teste ANOVA?

Às vezes, queremos examinar os efeitos da variável dependente (variável que esta sendo mesurada) em mais de dois condições ou niveis e comparar esses efeitos. Queremos ver se a média de mais de dois grupos de dados são diferentes. 
Embora possamos usar testes t (t-test) para comparar todas as médias de cada par de grupos diferentes, empregamos o teste ANOVA para efetuamos 
 a comparação da variável dependente em três ou mais grupos.
Usamos ANOVA para descobrir se as médias para cada grupo/condição são significativamente diferentes umas das outras ou se são relativamente iguais. Se as médias forem significativamente diferentes, você pode dizer que a variável que está sendo manipulada, sua variável independente (IV), teve um efeito sobre a variável que está sendo medida, sua variável dependente (DV).

## Teste ANOVA fatorial (factorial ANOVA)

Este tipo de teste é usado quando as variáveis independentes definem grupos não relacionados de forma alguma. Os grupos são independentes uns dos outros. Portanto, os participantes de um grupo não têm relação com os participantes dos outros grupos. Isto é chamado de design entre sujeitos (between-subject design)
 
> Por exemplo, você pode querer comparar os resultados de uma “prova de aprendizagem” (variável messurada - DV dependent variable - variável dependente) por "diferentes sexo" (variável independente entre sujeitos - between-subject independent variable) em dois "diferentes cenários de aprendizagem" - "cenário A" vs "cenário B" (variável independente entre sujeitos).

 * **Variável Dependente (_Depedent Variable_ - DV)**: variável que esta sendo messurada (e.g. nota de aprendizado, score, tempo no sistema).
 * **Variável Independente entre Sujeitos (_Between-Subject Indepedent Variable_- IV)**: variável sendo manipulada (e.g. tratamento = {cenário A, cenário B}) ou característica que divide a amostra de estudo diferentes grupos (e.g sexo = {másculino, femenino})

### Como preparar os dados para o teste ANOVA fatorial

Vamos empregar o seguinte exemplo para ajudar você a entender como preparar seus dados para rodar o teste ANOVA fatorial na aplicação rshiny-statistic.

> Suponha que você fez um experimento para estudar o efeitos na "experiência de fluxo dos estudantes" (DV - _variável dependente_) entre dois cenários de aprendizagem diferentes - "gamificado vs não gamificado" (IV - _variável independente entre sujeitos_) e divididos por sexo "masculino vs femenino" (IV - _variável indpendente entre sujeitos_).  

Assim, para conduzir um teste ANOVA em rshiny-statistics deverá ser preparadada uma tabela no excel ou no google spreadsheet com no mínimo os dados seguintes: 

| UserID | cenario| sexo | media |
|:-------|:-------:|:--------:|:---------:|
| P01 | não gamificado | masculino | 3.23 |
| P02 | gamificado      | masculino | 3.12 |
| P03 | não gamificado      | femenino | 4.00 |
| ... | ...           | ... | ... |
| P98 | gamificado | femenino | 4.23 |

* A columna com o identificador do participante (e.g. `UserID` é a columna com o identificador do participante)
* As columnas com informação da variáves independentes entre sujeitos
  * e.g. `cenario` é uma variável independente que indica os dois tratamentos a serem avaliadas, esses são "cenário gamificado" ou "cenário não gamificado"
  * e.g. `sexo` é uma variável independente que indica os dois grupos de participantes diferentes a serem avaliados, esses são "masculino" ou "femenino"
* A columna com informação da variável dependente onde é indicado valor mesurado para cada participante (e.g. a `media` da experiência de fluxo mesurada para cada participante do cenário gamificado ou não)

### Como efetuar o teste ANCOVA fatorial em rshiny-statistics

  [![Watch the video](https://img.youtube.com/vi/MRhdolkQWdM/hqdefault.jpg)](https://www.youtube.com/embed/MRhdolkQWdM)

### Como reportar os resultados do teste ANOVA fatorial

É uma boa ideia relatar os resultados do teste ANOVA empregando o estilo APA. Isso ajudará ao leitor a compreender melhor os resultados. O estilo APA dos resultados de um ANOVA fatorial consiste básicamente de 4 partes, o tipo de teste, a diferença entre factores, as diferenças entre as condições e indicar os resultados em palavras que qualquer pessoa possa entender.

1. **Tipo de teste**

   Você pode relatar os resultados empregando o seguinte modelo.

   > O teste de ANOVA fatorial entre os fatores (variável independente - IV) “_________” ( (condições definidas pela variável independente) _________, _________  e _________),  (variável independente - IV) “_________” ( (condições definidas pela variável independente) _________, _________  e _________)  e  (variável independente - IV) “_________” ( (condições definidas pela variável independente) _________, _________  e _________)  foi conduzido para determinar a diferença estatisticamente significativa na (variável dependente - DV) “_________”.

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > O teste de ANOVA fatorial entre os fatores “cenário” (gamificado e não gamificado) e “sexo” (masculino e femenino) foi conduzido para determinar a diferença estatisticamente significativa na “experiência de fluxo” (variável _media_).

2. **Diferenças entre fatores**
 
   Você pode indicar as diferenças significativas entre os fatores do teste ANOVA usando o modelo seguinte.
   
   > Para a (variável dependente - DV) "_________", houve efeitos estatisticamente significativos no fator (variável independente 1 entre sujeitos) "_________" com F(___,___) = ____, p = _____ e ges = ______ (tamanho do efeito); no fator (variável independente 2 entre sujeitos) "_________" com F(___,___) = ____, p = _____ e ges = ______ (tamanho do efeito); .... ; e no fator (variável independente N entre sujeitos)  F(___,___) = ____, p = _____ e ges = ______ (tamanho do efeito); e a interação entre os fatores (interações entre as variáveis: IV1 x IV2, ... , IVN x IVM) "_________" e "_________" com F(___,___) = ____, p = _____ e ges = ______ (tamanho do efeito).

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > Para a "experiência em fluxo", houve efeitos estatisticamente significativos no fator "cenário" com F(1,46) = 219.074, p < 0.0001 e ges = 0.826 (tamanho do efeito); e no fator "sexo" com F(1,46) = 152.996, p < 0.0001 e ges = 0.769 (tamanho do efeito); e a interação entre os fatores "cenário" e "sexo" com F(1,46) = 123.701, p < 0.0001 e ges = 0.729 (tamanho do efeito).

3. **Diferenças entre condições**

   Você pode indicar as diferenças significativas do teste EMMs (Estimated Marginal Means) que determina a diferença entre as médias das condições do teste ANOVA mediante o modelo seguinte, onde "adj M" é a média estimada e SE é o "Erro Padrão".

   > Comparações entre as condições usando Estimated Marginal Means (EMMs) foram efetuadas para encontrar diferenças significativas com valores de p ajustados usando o método (método de ajuste do p-value) "_________". Para a (variável dependente - DV) "_________", as médias dos mínimos quadrados no (fator - variavel independente - IV) _________= "_________"  foram significativamente diferentes para o (condição 1 da variável independente - IV) _________= (valor da condição 1) “_________” (adj M = _________, SE = _________), (condição 2 da variável independente - IV) _________= (valor da condição 2) “_________” (adj M = _________, SE = _________), ....  e (condição da variável independente - IV) _________= (valor da condição N) “_________” (adj M = _________, SE = _________) com p. adj = _________, e  ...

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > Comparações entre as condições usando Estimated Marginal Means (EMMs) foram efetuadas para encontrar diferenças significativas com valores de p ajustados usando o método "bonferroni". Para a "experiência de fluxo" (_media_), as médias dos mínimos quadrados no sexo="femenino"  foram significativamente diferentes para o cenário=“gamificado” (adj M = 4.1155, SE = 0.0955) e o cenário = “não gamificado” (adj M = 1.599, SE = 0.0998) com p. adj < 0.0001, e as médias dos mínimos quadrados no sexo="masculino" foram significativamente diferentes para o cenário = “gamificado”  (adj M = 1.8736, SE = 0.0955) e o cenário = “não gamificado” (adj M = 1.4526, SE = 0.0854) com p. adj = 0,002, e as médias dos mínimos quadrados no cenário="gamificado" foram significativamente diferente para o sexo = "femenino" (adj M = 4.155, SE = 0.0955) e sexo = "masculino" (adj M = 1.8736, SE = 0.0955) com p.adj < 0.0001.


4. **Resultados em palavras que qualquer pessoa possa entender**

   Empregando o exemplo apresentado nesta seção

   > O teste de ANOVA fatorial entre os fatores “cenário” (gamificado e não gamificado) e “sexo” (masculino e femenino) foi conduzido para determinar a diferença estatisticamente significativa na “experiência de fluxo” (variável _media_). Para a "experiência em fluxo", houve efeitos estatisticamente significativos no fator "cenário" com F(1,46) = 219.074, p < 0.0001 e ges = 0.826 (tamanho do efeito); e no fator "sexo" com F(1,46) = 152.996, p < 0.0001 e ges = 0.769 (tamanho do efeito); e a interação entre os fatores "cenário" e "sexo" com F(1,46) = 123.701, p < 0.0001 e ges = 0.729 (tamanho do efeito). Comparações entre as condições usando Estimated Marginal Means (EMMs) foram efetuadas para encontrar diferenças significativas com valores de p ajustados usando o método "bonferroni". Para a "experiência de fluxo" (_media_), as médias dos mínimos quadrados no sexo="femenino"  foram significativamente diferentes para o cenário=“gamificado” (adj M = 4.1155, SE = 0.0955) e o cenário = “não gamificado” (adj M = 1.599, SE = 0.0998) com p. adj < 0.0001, e as médias dos mínimos quadrados no sexo="masculino" foram significativamente diferentes para o cenário = “gamificado”  (adj M = 1.8736, SE = 0.0955) e o cenário = “não gamificado” (adj M = 1.4526, SE = 0.0854) com p. adj = 0,002, e as médias dos mínimos quadrados no cenário="gamificado" foram significativamente diferente para o sexo = "femenino" (adj M = 4.155, SE = 0.0955) e sexo = "masculino" (adj M = 1.8736, SE = 0.0955) com p.adj < 0.0001. Os resultados sugerem que a gamificação tem um efeito na experiência de fluxo. Especificamente, nossos resultados sugerem que, estudantes brasileiros do sexo masculino tem melhor experiência de fluxo quando participam de cenários gamificados do que quando eles participam em cenários não gamificados. Estudantes brasileiros do sexo femenino também tem melhor experiência de fluxo quando participam de cenários gamificado do que quando elas participam em cenários não gamificados. Em cenários gamificados, os estudantes brasileiros do sexo femenino apresetam melhor experiência de fluxo que os estudantes brasileiros do sexo masculino.


   Para efetuar a análises é em palavras que qualquer pessoa pode entender é bom observar os gráficos boxplots do teste ANOVA.

   ![anova example 1](https://raw.githubusercontent.com/geiser/r-statistic-tutorial-gamiflow/master/imgs/anova1-example.png)
   ![anova example 2](https://raw.githubusercontent.com/geiser/r-statistic-tutorial-gamiflow/master/imgs/anova2-example.png)

Em conjunto o relatório do teste ANOVA é:

> Os resultados sugerem que a gamificação tem um efeito na experiência de fluxo. Especificamente, nossos resultados sugerem que, estudantes brasileiros do sexo masculino tem melhor experiência de fluxo quando participam de cenários gamificados do que quando eles participam em cenários não gamificados. Estudantes brasileiros do sexo femenino também tem melhor experiência de fluxo quando participam de cenários gamificado do que quando elas participam em cenários não gamificados. Em cenários gamificados, os estudantes brasileiros do sexo femenino apresetam melhor experiência de fluxo que os estudantes brasileiros do sexo masculino.


## Teste ANOVA de medidas repetidas (repeated measures ANOVA)

Esse tipo de teste é usado quando os grupos definidos pelas variáveis independentes estão relacionados de alguma forma. Uma das formas mais comuns em que os grupos estão relacionados é que os participantes do primeiro grupo são também os participantes dos outros grupos. Isso é também chamado de design intra-sujeitos (within-subject design).


> Por exemplo, você pode querer comparar os resultados de uma “prova de aprendizagem” (variável messurada - DV dependent variable - variável dependente) por "diferentes sexo" (variável independente entre sujeitos - between-subject independent variable) em dois "diferentes cenários de aprendizagem" - "cenário A" vs "cenário B" (variável independente entre sujeitos).

 * **Variável Dependente (_Depedent Variable_ - DV)**: variável que esta sendo messurada (e.g. nota de aprendizado, score, tempo no sistema).
 * **Variável Independente entre Sujeitos (_Between-Subject Indepedent Variable_- IV)**: variável sendo manipulada (e.g. tratamento = {cenário A, cenário B}) ou característica que divide a amostra de estudo diferentes grupos (e.g sexo = {másculino, femenino})

### Como preparar os dados para o teste ANOVA de medidas repetidas

Vamos empregar o seguinte exemplo para ajudar você a entender como preparar seus dados para rodar o teste ANOVA fatorial na aplicação rshiny-statistic.

> Suponha que você fez um experimento para estudar o efeitos na "experiência de fluxo dos estudantes" (DV - _variável dependente_) entre dois cenários de aprendizagem diferentes - "gamificado vs não gamificado" (IV - _variável independente entre sujeitos_) e divididos por sexo "masculino vs femenino" (IV - _variável indpendente entre sujeitos_). Neste experimento, todos os participantes no primeiro período de tempo (t1) participaram do cenário não gamificado e no segundo período de tempo (t2), eles participaram do cenário gamificado.

Assim, para conduzir um teste ANCOVA em rshiny-statistics deverá ser preparadada uma tabela no excel ou no google spreadsheet com no mínimo os dados seguintes: 

| UserID | sexo | t1 (não gamificado) | t2 (gamificado) |
|:-------|:----:|:-------------------:|:---------------:|
| P01 | masculino | 1.23| 3.23 |
| P02 | masculino | 1.12 | 4.34 |
| P03 | femenino | 2.00 | 4.23 |
| ... | ... | ... | ... |
| P98 | femenino | 1.23 | 4.35 |

* A columna com o identificador do participante (e.g. `UserID` é a columna com o identificador do participante)
* As columnas com informação da variáves independentes entre sujeitos
  * e.g. `sexo` é uma variável independente que indica os dois grupos de participantes diferentes a serem avaliados, esses são "masculino" ou "femenino"
* As columnas com as informação da variável dependente de medidas repetidas
  * e.g. `t1 (não gamificado)` experiência de fluxo mesurada no primeiro período (t1) durante o cenário "não gamificado"
  * e.g. `t2 (gamificado)` experiência de fluxo mesurada no segundo período (t2) durante o cenário "gamificado"
  
### Como efetuar o teste ANOVA de medidas repetidas em rshiny-statistics

  [![Watch the video](https://img.youtube.com/vi/BUL00_oWkPk/hqdefault.jpg)](https://www.youtube.com/embed/BUL00_oWkPk)

### Como reportar os resultados do teste ANOVA de medidas repetidas

É uma boa ideia relatar os resultados do teste ANCOVA empregando o estilo APA. Isso ajudará ao leitor a compreender melhor os resultados. O estilo APA dos resultados de um ANOVA fatorial consiste básicamente de 4 partes, o tipo de teste, a diferença entre factores, as diferenças entre as condições e indicar os resultados em palavras que qualquer pessoa possa entender.

1. **Tipo de teste**

   Você pode relatar os resultados empregando o seguinte modelo.

   > O teste de ANOVA de medida repetida entre os fatores (variável independente 1 entre sujeitos - between-subject IV) “_________” ( (condições definidas pela variável independente 1 entre sujeitos) _________, _________  e _________),  (variável independente - IV) “_________” ( (condições definidas pela variável independente) _________, _________  e _________)  e  (variável independente N entre sujeitos - IV) “_________” ( (condições definidas pela variável independente N intra-sujeitos) _________, _________  e _________)  foi conduzido para determinar a diferença estatisticamente significativa na (variável dependente - DV) “_________”.

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > O teste de ANOVA com medidas repetidas entre os fatores “sexo” (masculino e femenino) e “cenário” (gamificado e não gamificado) foi conduzido para determinar a diferença estatisticamente significativa na “experiência de fluxo”.

2. **Diferenças entre fatores**
 
   Você pode indicar as diferenças significativas entre os fatores do teste ANOVA usando o modelo seguinte.
   
   > Para a (variável dependente - DV) "_________", houve efeitos estatisticamente significativos no fator (variável independente 1 entre sujeitos) "_________" com F(___,___) = ____, p = _____ e ges = ______ (tamanho do efeito); no fator (variável independente 2 entre sujeitos) "_________" com F(___,___) = ____, p = _____ e ges = ______ (tamanho do efeito); .... ; e no fator (variável independente N entre sujeitos)  F(___,___) = ____, p = _____ e ges = ______ (tamanho do efeito); e a interação entre os fatores (interações entre as variáveis: IV1 x IV2, ... , IVN x IVM) "_________" e "_________" com F(___,___) = ____, p = _____ e ges = ______ (tamanho do efeito).

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > Para a "experiência em fluxo", houve efeitos estatisticamente significativos no fator "cenário" com F(1,46) = 219.074, p < 0.0001 e ges = 0.826 (tamanho do efeito); e no fator "sexo" com F(1,46) = 152.996, p < 0.0001 e ges = 0.769 (tamanho do efeito); e a interação entre os fatores "cenário" e "sexo" com F(1,46) = 123.701, p < 0.0001 e ges = 0.729 (tamanho do efeito).

3. **Diferenças entre condições**

   Você pode indicar as diferenças significativas do teste EMMs (Estimated Marginal Means) que determina a diferença entre as médias das condições do teste ANOVA mediante o modelo seguinte, onde "adj M" é a média estimada e SE é o "Erro Padrão".

   > Comparações entre as condições usando Estimated Marginal Means (EMMs) foram efetuadas para encontrar diferenças significativas com valores de p ajustados usando o método (método de ajuste do p-value) "_________". Para a (variável dependente - DV) "_________", as médias dos mínimos quadrados no (fator - variavel independente - IV) _________= "_________"  foram significativamente diferentes para o (condição 1 da variável independente - IV) _________= (valor da condição 1) “_________” (adj M = _________, SE = _________), (condição 2 da variável independente - IV) _________= (valor da condição 2) “_________” (adj M = _________, SE = _________), ....  e (condição da variável independente - IV) _________= (valor da condição N) “_________” (adj M = _________, SE = _________) com p. adj = _________, e  ...

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > Comparações entre as condições usando Estimated Marginal Means (EMMs) foram efetuadas para encontrar diferenças significativas com valores de p ajustados usando o método "bonferroni". Para a "experiência de fluxo" (_media_), as médias dos mínimos quadrados no sexo="femenino"  foram significativamente diferentes para o cenário=“gamificado” (adj M = 4.1155, SE = 0.0955) e o cenário = “não gamificado” (adj M = 1.599, SE = 0.0998) com p. adj < 0.0001, e as médias dos mínimos quadrados no sexo="masculino" foram significativamente diferentes para o cenário = “gamificado”  (adj M = 1.8736, SE = 0.0955) e o cenário = “não gamificado” (adj M = 1.4526, SE = 0.0854) com p. adj = 0,002, e as médias dos mínimos quadrados no cenário="gamificado" foram significativamente diferente para o sexo = "femenino" (adj M = 4.155, SE = 0.0955) e sexo = "masculino" (adj M = 1.8736, SE = 0.0955) com p.adj < 0.0001.


4. **Resultados em palavras que qualquer pessoa possa entender**

   Empregando o exemplo apresentado nesta seção

   > O teste de ANOVA com medidas repetidas entre os fatores “sexo” (masculino e femenino) e “cenário” (gamificado e não gamificado) foi conduzido para determinar a diferença estatisticamente significativa na “experiência de fluxo”. Para a "experiência em fluxo", houve efeitos estatisticamente significativos no fator "cenário" com F(1,46) = 219.074, p < 0.0001 e ges = 0.826 (tamanho do efeito); e no fator "sexo" com F(1,46) = 152.996, p < 0.0001 e ges = 0.769 (tamanho do efeito); e a interação entre os fatores "cenário" e "sexo" com F(1,46) = 123.701, p < 0.0001 e ges = 0.729 (tamanho do efeito). Comparações entre as condições usando Estimated Marginal Means (EMMs) foram efetuadas para encontrar diferenças significativas com valores de p ajustados usando o método "bonferroni". Para a "experiência de fluxo" (_media_), as médias dos mínimos quadrados no sexo="femenino"  foram significativamente diferentes para o cenário=“gamificado” (adj M = 4.1155, SE = 0.0955) e o cenário = “não gamificado” (adj M = 1.599, SE = 0.0998) com p. adj < 0.0001, e as médias dos mínimos quadrados no sexo="masculino" foram significativamente diferentes para o cenário = “gamificado”  (adj M = 1.8736, SE = 0.0955) e o cenário = “não gamificado” (adj M = 1.4526, SE = 0.0854) com p. adj = 0,002, e as médias dos mínimos quadrados no cenário="gamificado" foram significativamente diferente para o sexo = "femenino" (adj M = 4.155, SE = 0.0955) e sexo = "masculino" (adj M = 1.8736, SE = 0.0955) com p.adj < 0.0001. Os resultados sugerem que a gamificação tem um efeito na experiência de fluxo. Especificamente, nossos resultados sugerem que, estudantes brasileiros do sexo masculino tem melhor experiência de fluxo quando participam de cenários gamificados do que quando eles participam em cenários não gamificados. Estudantes brasileiros do sexo femenino também tem melhor experiência de fluxo quando participam de cenários gamificado do que quando elas participam em cenários não gamificados. Em cenários gamificados, os estudantes brasileiros do sexo femenino apresetam melhor experiência de fluxo que os estudantes brasileiros do sexo masculino.


   Para efetuar a análises é em palavras que qualquer pessoa pode entender é bom observar os gráficos boxplots do teste ANOVA.

   ![anova example 1](https://raw.githubusercontent.com/geiser/r-statistic-tutorial-gamiflow/master/imgs/anova1-example.png)
   ![anova example 2](https://raw.githubusercontent.com/geiser/r-statistic-tutorial-gamiflow/master/imgs/anova2-example.png)

Em conjunto o relatório do teste ANOVA é:

> Os resultados sugerem que a gamificação tem um efeito na experiência de fluxo. Especificamente, nossos resultados sugerem que, estudantes brasileiros do sexo masculino tem melhor experiência de fluxo quando participam de cenários gamificados do que quando eles participam em cenários não gamificados. Estudantes brasileiros do sexo femenino também tem melhor experiência de fluxo quando participam de cenários gamificado do que quando elas participam em cenários não gamificados. Em cenários gamificados, os estudantes brasileiros do sexo femenino apresetam melhor experiência de fluxo que os estudantes brasileiros do sexo masculino.







