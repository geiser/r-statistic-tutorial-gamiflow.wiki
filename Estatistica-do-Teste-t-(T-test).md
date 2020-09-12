
**Conteúdo**

* [O que é o teste t (t-test)?](#o-que-é-o-teste-t-t-test)
* [Teste de amostras independentes (Independent Two-Sample T-Test)](#teste-t-de-amostras-independentes-independent-two-sample-t-test)
  * [Como preparar os dados para o teste t de amostras independentes](#como-preparar-os-dados-para-o-teste-t-de-amostras-independentes)
  * [Como efetuar o teste t de amostras independêntes em r-shiny-statistics](#como-efetuar-o-teste-t-de-amostras-independêntes-em-r-shiny-statistics)
  * [Como reportar os resultados do teste t de amostras independêntes](#como-reportar-os-resultados-do-teste-t-de-amostras-independêntes)
* [Teste t de amostras emparelhadas (Paired Two-Sample T-Test)](#teste-t-de-amostras-emparelhadas-paired-two-sample-t-test)
  * [Como preparar os dados para o teste t de amostras emparelhadas](#como-preparar-os-dados-para-o-teste-t-de-amostras-emparelhadas)
  * [Como efetuar o teste t de amostras emparelhadas em r-shiny-statistics](#como-efetuar-o-teste-t-de-amostras-emparelhadas-em-r-shiny-statistics)
  * [Como reportar os resultados do teste t emparelhado](#como-reportar-os-resultados-do-teste-t-emparelhado)


## O que é o teste t (t-test)?

O T-Test (teste t) é empregado quando queremos examinar e comparar dois grupos de dados, quando desejamos ver se os dois grupos de dados são diferentes. O T-Test é usado ​​para comparar básicamente as médias de dois grupos diferentes de dados e descobrir se há diferença significativa entre ambos. A hipótese nula que é rejeitada corresponde a hipótese de que ambos grupos apresentam valores na média semalhante. De maneira formal, você tem como
 * **Variável Independente (_Indepedent Variable_- IV)**: variável sendo manipulada (e.g. tratamento = {cenário A, cenário X}) ou característica que divide a amostra de estudo em dois grupos (e.g sexo = {másculino, femenino})
 * **Variável Dependente (_Depedent Variable_ - DV)**: variável que esta sendo medida (e.g. nota de aprendizado, score, tempo no sistema).

> E.g. Se desejamos comparar os efeitos na "_experiência de fluxo_" (DV) entre "_dois cenários de aprendizagem_" (IV),
> _cenário gamificado_ e _cenário não gamificado_, podemos usar o T-Test para comparar as médias desses dois grupos e verificar se há diferença significativa para ambos cenários.

Há dois tipos de teste t,
 * O teste t de duas amostras independêntes (Independent Two-Sample T-Test) quando os participantes apenas fazem parte de um dos dois grupos nos quais a variável independente divide os participantes
 * O teste t de duas amostras emparelhadas (Paired Two-Sample T-Test ) quando os participantes fazem partes de ambos grupos definidos pela variavel independênte, por exemplo quando os participantes primeiro fazem parte de um cenário de aprendizagem X e depois de um determinado tempo fazem parte do segundo cenário de aprendizagem Y.

## Teste t de amostras independentes (Independent Two-Sample T-Test)

Esses tipos de testes são usados ​​para comparar grupos de participantes que não estão relacionados de forma alguma. Os grupos são independentes um do outro. Portanto, os participantes de um grupo não têm relação com os participantes do segundo grupo. E.g. grupos de participantes masculinos vs femenino, os estudantes participaram apenas em um cenário dos dois possiveis (gamificado vs não gamificado). 

> O design de experimentos deste tipo é definido pela Variável Independente denominada de design entre-sujeitos (_between-subjects_).

### Como preparar os dados para o teste t de amostras independentes

Vamos empregar o seguinte exemplo para ajudar você a entender como preparar seus dados para rodar o teste t na aplicação rshiny-statistic.

Suponha que você fez um experimento para estudar o efeitos na experiência de fluxo dos estudantes (DV - _variável dependente_) de dois cenários de aprendizagem diferentes - gamificado vs não gamificado (IV - _variável independente_).
Os estudantes participantes foram divididos em dois grupos, metade deles participou do cenário sem gamificação e a outra metade participou do cenário gamificado. 
Assim, para conduzir um teste t em r-shiny-statistics de duas amostras independêntes deverá ser preparadada uma tabela com no mínimo os dados seguintes: 

| UserID | cenario| media |
|:-------|:-------:|------:|
| P01 | não gamificado | 3.23 |
| P02 | gamificado      | 2.24 |
| P03 | não gamificado      | 1.23 |
| ... | ...           | ... |
| P98 | gamificado | 3.34 |

* A columna com o identificador do participante (e.g. `UserID` é a columna com o identificador do participante)
* A columna com informação da variável independente que define as duas condições a serem avaliadas (e.g. `cenario` é a columna com informação da variável independente que indica se o respondente participou do cenário gamificado ou não)
* A columna com informação da variável dependente onde é indicado valor mesurado para cada participante (e.g. a `media` da experiência de fluxo mesurada para cada participante do cenário gamificado ou não)

### Como efetuar o teste t de amostras independêntes em r-shiny-statistics

  [![Watch the video](https://img.youtube.com/vi/zzGPqNTpu70/hqdefault.jpg)](https://www.youtube.com/embed/zzGPqNTpu70)

### Como reportar os resultados do teste t de amostras independêntes

É uma boa ideia relatar os resultados do teste t (t-test) empregando o estilo APA. Isso ajudará ao leitor a compreender melhor os resultados. O estilo APA dos resultados consiste básicamente de 3 partes, o tipo de teste, as diferenças significativas entre as condições e indicar os resultados em palavras que qualquer pessoa possa entender.

1. **Tipo de teste**

   Você pode relatar os resultados empregando o seguinte modelo.

   > O teste t de amostras independentes foi conduzido para comparar (o que é messurado como DV - variável dependente) _________ em (nível/condição 1) ________ e (nível/condição 2) ________ condições.”

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > O teste t de amostras independentes foi conduzido para comparar a "experiência de fluxo" no "cénario de aprendizagem gamificado" (condição 1) e no "cenário de aprendizagem não gamificado" (condição 2)

2. **Diferenças significativas entre as condições**
 
   Você pode indicar as diferenças significativas entre as médias das condições usando o modelo seguinte onde "adj M" é a média estimada DP é o "Desvio Padrão" (DP - SD, Standard Deviation).
   
   > Houve uma diferença significativa na média (o que é messurado como DV - variável dependente) _________ para (a condição 1) "_________" (adj M = _________, DP = _________) e (a condição 2) "_________" (adj M = _________, DP = _________) com t(_________) = _________, p < _________ e Cohen’s d = _________ (_________)

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > Houve uma diferença significativa na média da "experiência de fluxo" para o "cenário de aprendizagem gamificado" (adj M = 3.5494, DP = 0.497) e o "cenário de aprendizagem não gamificado" (adj M = 2.3462, DP = 0.520) com t(37) = 10.3536, p < 0.0001 e Cohen’s d = 3.1424 (grande)

3. **Resultados em palavras que qualquer pessoa possa entender**

   Empregando o exemplo apresentado nesta seção

   > Os resultados sugerem que a gamificação tem um efeito na experiência de fluxo. Especificamente, nossos resultados sugerem que, quando estudantes brasileiros participam do cenário gamificado, eles tem melhor experiência de fluxo.

Em conjunto o relatório do teste t exemplo é:

> O teste t de amostras independentes foi conduzido para comparar a "experiência de fluxo" no "cénario de aprendizagem gamificado" (condição 1) e no "cenário de aprendizagem não gamificado" (condição 2). Houve uma diferença significativa na média da "experiência de fluxo" para o "cenário de aprendizagem gamificado" (adj M = 3.5494, DP = 0.497) e o "cenário de aprendizagem não gamificado" (adj M = 2.3462, DP = 0.520) com t(37) = 10.3536, p < 0.0001 e Cohen’s d = 3.1424 (grande). Os resultados sugerem que a gamificação tem um efeito na experiência de fluxo. Especificamente, nossos resultados sugerem que, quando estudantes brasileiros participam do cenário gamificado, eles tem melhor experiência de fluxo.

## Teste t de amostras emparelhadas (Paired Two-Sample T-Test)

Esses tipos de testes são usados para comparar grupos relacionados de alguma forma. Existem muitas maneiras pelas quais os participantes de dois grupos podem estar relacionados. Uma maneira é que os participantes do primeiro tratamento (condição 1) sejam os mesmos que os do segundo tratamento (condição 2). E.g. os estudantes participaram em dois cenários de aprendizagem diferentes (gamificado vs não gamificado).

Uma outra maneira em que dois grupos estejam relacionados é que a variável messurada esteja alguma forma relaçionada à condição natural no estudo empírico definida como variável independente. Por exemplo, um estudo onde os participantes são pares de gêmeos, divididos em dois grupos, e a variável messurada é o efeito fisico causado por dois exercícios físicos diferentes.

> O design de experimentos deste tipo é chamado de design de medidas repetidas ou design intra-sujeitos (_within-subject_). 

### Como preparar os dados para o teste t de amostras emparelhadas

Vamos empregar o seguinte exemplo para ajudar você a entender como preparar seus dados para rodar o teste t na aplicação rshiny-statistic.

Suponha que você fez um experimento para estudar o efeitos na experiência de fluxo dos estudantes (DV - _variável dependente_) em dois cenários de aprendizagem diferentes - gamificado vs não gamificado.
Os estudantes participantes do experimento primeiro participaram do cenário "não gamificado" durante o primeiro período de tempo `t1` e todos eles durante um período de tempo `t2` participaram do cenário "gamificado".
Assim, para conduzir um teste t em r-shiny-statistics de duas amostras emparelhadas deverá ser preparadada uma tabela com no mínimo os dados seguintes: 

| UserID | t1 (não gamificado) | t2 (gamificado) |
|:-------|--------------------:|----------------:|
| P01 | 2.34 | 3.23 |
| P02 | 1.23 | 2.24 |
| P03 | 2.34 | 1.23 |
| ... | ... | ... |
| P98 | 1.75 | 3.34 |

* A columna com o identificador do participante (e.g. `UserID` é a columna com o identificador do participante)
* A columna com informação da variável dependente mesurada durante o primeiro período (e.g. a `t1 (não gamificado)` como a média da experiência de fluxo mesurada para cada participante durante o primeiro período, quando os estudantes foram participantes do cenário não gamificado)
* A columna com informação da variável dependente mesurada durante o segundo período (e.g. a `t2 (gamificado)` como a média da experiência de fluxo mesurada para cada participante durante o segundo período, quando os estudantes foram participantes do cenário gamificado)

### Como efetuar o teste t de amostras emparelhadas em r-shiny-statistics

  [![Watch the video](https://img.youtube.com/vi/SlZIFdrQr9o/hqdefault.jpg)](https://www.youtube.com/embed/SlZIFdrQr9o)

### Como reportar os resultados do teste t emparelhado

É uma boa ideia relatar os resultados do teste t (t-test) empregando o estilo APA. Isso ajudará ao leitor a compreender melhor os resultados. O estilo APA dos resultados consiste básicamente de 3 partes, o tipo de teste, as diferenças significativas entre as condições e indicar os resultados em palavras que qualquer pessoa possa entender.

1. **Tipo de teste**

   Você pode relatar os resultados empregando o seguinte modelo.

   > O teste t de amostras independentes foi conduzido para comparar (o que é messurado como DV - variável dependente) _________ em (nível/condição 1) ________ e (nível/condição 2) ________ condições.”

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > O teste t de amostras independentes foi conduzido para comparar a "experiência de fluxo" no "cénario de aprendizagem gamificado" (condição 1) e no "cenário de aprendizagem não gamificado" (condição 2)

2. **Diferenças significativas entre as condições**
 
   Você pode indicar as diferenças significativas entre as médias das condições usando o modelo seguinte onde "adj M" é a média estimada DP é o "Desvio Padrão" (DP - SD, Standard Deviation).
   
   > Houve uma diferença significativa na média (o que é messurado como DV - variável dependente) _________ para (a condição 1) "_________" (M = _________, DP = _________) e (a condição 2) "_________" (M = _________, DP = _________) com t(_________) = _________, p < _________ e Cohen’s d = _________ (_________)

   Assim para o exemplo apresentado nesta seção, o relátorio é formulado como:

   > Houve uma diferença significativa na média da "experiência de fluxo" para o "cenário de aprendizagem não gamificado" (no primeiro período) (M = 2, DP = 0.85) e o "cenário de aprendizagem gamificado" (no segundo período) (M = 3.25, DP = 0.91) com t(55) = -9.8231, p < 0.001 e Cohen’s d = -1.3127 (large)

3. **Resultados em palavras que qualquer pessoa possa entender**

   Empregando o exemplo apresentado nesta seção

   > Os resultados sugerem que a gamificação tem um efeito positivo na experiência de fluxo. Especificamente, nossos resultados sugerem que, quando estudantes brasileiros participam do cenário gamificado, eles tem melhor experiência de fluxo.

Em conjunto o relatório do teste t exemplo é:

> O teste t de amostras independentes foi conduzido para comparar a "experiência de fluxo" no "cénario de aprendizagem gamificado" (condição 1) e no "cenário de aprendizagem não gamificado" (condição 2). Houve uma diferença significativa na média da "experiência de fluxo" para o "cenário de aprendizagem não gamificado" (no primeiro período) (M = 2, DP = 0.85) e o "cenário de aprendizagem gamificado" (no segundo período) (M = 3.25, DP = 0.91) com t(55) = -9.8231, p < 0.001 e Cohen’s d = -1.3127 (large). Os resultados sugerem que a gamificação tem um efeito positivo na experiência de fluxo. Especificamente, nossos resultados sugerem que, quando estudantes brasileiros participam do cenário gamificado, eles tem melhor experiência de fluxo.


