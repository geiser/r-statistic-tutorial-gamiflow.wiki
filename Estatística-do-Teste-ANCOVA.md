
**Conteúdo**

* [O que é o teste ANCOVA?](#o-que-é-o-teste-ancova)
* [Como preparar os dados para o teste ANCOVA](#como-preparar-os-dados-para-o-teste-ancova)
* [Como efetuar o teste ANCOVA em rshiny-statistics](#como-efetuar-o-teste-ancova-em-rshiny-statistics)
* [Como reportar os resultados do teste ANCOVA](#como-reportar-os-resultados-do-teste-ancova)

## O que é o teste ANCOVA?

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

  [![Watch the video](https://img.youtube.com/vi//hqdefault.jpg)](https://www.youtube.com/embed/)

## Como reportar os resultados do teste ANCOVA

É uma boa ideia relatar os resultados do teste ANCOVA empregando o estilo APA. Isso ajudará ao leitor a compreender melhor os resultados. O estilo APA dos resultados consiste básicamente de 3 partes, o tipo de teste, as diferenças significativas entre as condições e indicar os resultados em palavras que qualquer pessoa possa entender.

1. **Tipo de teste**

   Você pode relatar os resultados empregando o seguinte modelo.

   > O teste ANCOVA foi conduzido para comparar (o que é messurado como DV - variável dependente) _________ em (nível/condição 1) ________ e (nível/condição 2) ________ condições.”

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
