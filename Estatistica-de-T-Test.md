
**Conteúdo**

* O que é o T-Test
* T-Test de amostras independentes (Two-Sample T-Test)
  * Como preparar os dados
  * Como analisar os dados
  * Como interpretar os resultados da análise
  * Como reportar os resultados da análise
* T-Test pareado (Paired Sample T-Test)
  * Como preparar os dados
  * Como analisar os dados
  * Como interpretar os resultados da análise
  * Como reportar os resultados da análise

***

## O que é o T-Test?

O T-Test (teste t) é empregado quando queremos examinar e comparar dois grupos de dados, quando desejamos ver se os dois grupos de dados são diferentes. O T-Test é usado ​​para comparar as médias de dois grupos diferentes de dados, para descobrir se essas médias são significativamente diferentes entre si ou se são relativamente iguais. Se as médias forem significativamente diferentes, você pode dizer que a Variável Independente (_Indepedent Variable_- IV), variável sendo manipulada, teve um efeito na Variável Dependente (_Depedent Variable_ - DV), variável que esta sendo medida.

> E.g. Se desejamos comparar os efeitos na "_motivação do estudante_" (DV) entre "_dois cenários de aprendizagem_" (IV),
> _cenário 1_ e _cenário 2_, podemos usar o T-Test para comparar as médias desses dois grupos. Como pode ser apreciado
> neste exemplo, a variavel que está sendo medida é a motivação e a variável que está sendo manipulada são os cenários de aprendizagem
 
## T-Test de amostras independentes (Two-Sample T-Test)

Esses tipos de testes são usados ​​para comparar grupos de participantes que não estão relacionados de forma alguma. Os grupos são independentes um do outro. Portanto, os participantes de um grupo não têm relação com os participantes do segundo grupo. E.g. grupos de participantes masculinos vs femenino, os estudantes participaram apenas em um cenário dos dois possiveis (gamificado vs não gamificado). 

O design de experimentos deste tipo é chamado de design entre-sujeitos (_between-subjects_).

### Como preparar os dados

Vamos empregar o seguinte exemplo para ajudar você a entender como preparar seus dados para rodar o T-test na app shiny-statistic.

> Suponha que você rodou um experimento para estudar o efeito de dois cenários de aprendizagem diferente - gamificado vs não gamificado (IV) na experiência de fluxo dos estudantes (DV). Isto é que há duas condições (grupos): gamificado e não-gamificao.
> No seu experimênto, cada estudante participou apenas de uma tipo de cenário de aprendizagem.
> Isto é que os participantes na primeira condição (cenário gamificado) não estão relacionados de forma alguma com os participantes na segunda condição (cenário sem gamificação). Como os participantes de cada condição não estão relacionados de nenhuma maneira, usaremos o T-test de amostras independentes (two independent sample t-test). Aqui estão os dados.
>
> * Condição 1: gamificado
>   * Estudante 1: 3.41 (score da experiência de fluxo no questionário FSS) 
>   * Estudante 2: 5.25 
>   * Estudante 3: 4.25
>   * Estudante 4: 6.25
>   * Estudante 5: 3.50

> * Condição 2: não-gamificado
>   * Estudante 6: 1.41
>   * Estudante 7: 2.15 
>   * Estudante 8: 1.55
>   * Estudante 9: 1.15
>   * Estudante 10: 1.25


#### O que você quer saber

Com o t-test você deseja saber se há uma diferença significativa entre os dados coletados para cada condição.
No exemplo, você quer saber se a gamificação realmente afeta a experiência de fluxo dos estudantes. Você está tentando responder a questão de pesquisa:

> A experiência de fluxo aumenta ou diminui significativamente quando os estudantes participam de cenários gamificados? ou
> não há diferença significativa na experiência de fluxo para cenários gamificados e cenários sem gamificação?

#### Por que não apenas olhar para os dados?
 

Apenas olhando para os dados, você provavelmente pode ver que há uma diferença na memória de palavras entre as duas condições. Provavelmente, você pode ver que a memória de palavras na condição de açúcar parece ser muito melhor do que a memória de palavras na condição de sem açúcar. As pessoas geralmente parecem se lembrar de mais palavras quando comem açúcar. Então você deve estar se perguntando, por que não posso apenas olhar para os dados? Por que tenho que realizar este teste t? A razão é que não estamos apenas tentando descobrir se há uma diferença nas palavras lembradas entre cada grupo. Queremos saber se há uma diferença estatisticamente significativa. Ou seja, uma diferença real, conforme definido pelas estatísticas. O teste t poderá nos dizer isso.

 
Duas colunas de dados

 

Você utilizará as duas primeiras colunas do seu arquivo de dados SPSS para inserir os dados para o teste t de amostras independentes.

 

A primeira coluna
 

Nesta coluna, você deve digitar dois números diferentes para representar cada uma de suas duas condições. Por exemplo, você pode usar os números 1 e 2 para representar suas duas condições. Os 1s podem ser usados ​​para representar a condição de açúcar e os 2s podem ser usados ​​para representar a condição de ausência de açúcar. Veja o que estou falando abaixo. Você pode ver uma coluna de dados com 1s e 2s. Existem cinco 1s. Eles irão representar dados dos cinco participantes na primeira condição, o açúcar. Abaixo do 1s estão cinco 2s. Eles irão representar dados dos cinco participantes na segunda condição, sem açúcar. O número de 1s e 2s que você usa variará, dependendo de quantos participantes você tem em cada condição.

 



 

 

O que não podemos simplesmente digitar nos nomes açúcar e sem açúcar?
 

Isso facilitaria muito as coisas, não? Esta versão do SPSS não permitirá que você digite diretamente rótulos como açúcar e sem açúcar no arquivo de dados. Você pode converter os 1s e 2s nessas etiquetas, mas pouparei você disso por enquanto.

 

Nomeie a primeira coluna
 

Clique duas vezes na parte superior da primeira coluna para nomeá-lo. A caixa Definir variável será exibida e você poderá inserir um novo nome para a variável na área Nome da variável. Atribua um nome significativo à variável. Isso facilitará sua vida quando você analisar os dados e interpretar os resultados. Como esta coluna representa as duas condições do IV, é uma boa ideia usar as letras “IV” no nome da variável. Você também pode incluir uma palavra que descreva o que está sendo manipulado. No exemplo abaixo, decidi nomear minha variável "IVsugar". Eu decidi esse nome porque essa variável é um IV no qual a presença de açúcar está sendo manipulada. Clique em OK quando terminar de usar a caixa Definir variável e ela desaparecerá.

 

 

 

A segunda coluna
 

Nesta coluna, você deve digitar os dados reais coletados para cada participante em cada condição. No exemplo, cada ponto de dados representou o número de palavras lembradas.

Insira seus dados uma condição por vez
 

Comece inserindo os dados da primeira condição de sua experiência na segunda coluna do arquivo de dados. Neste exemplo, a primeira condição foi açúcar. Cada ponto de dados da condição de açúcar deve ser digitado ao lado de 1 da primeira coluna. Essa configuração informa ao SPSS que todos os pontos de dados próximos a 1 são da condição 1, açúcar.

 



 

Agora para a próxima condição
 

Quando você terminar de inserir os dados da primeira condição, é hora de passar para a segunda condição. Insira os dados da segunda condição abaixo dos dados da primeira condição. Cada ponto de dados da segunda condição deve ser digitado ao lado de um 2 da primeira coluna. Essa configuração informa ao SPSS que todos os pontos de dados próximos a 2 são da condição 2, sem açúcar.

 


 

Nam

### Como analisar os dados

### Como interpretar os resultados da análise

### Como reportar os resultados da análise

## T-Test pareado (Paired Sample T-Test)

Esses tipos de testes são usados para comparar grupos relacionados de alguma forma. Existem muitas maneiras pelas quais os participantes de dois grupos podem estar relacionados. Uma maneira é que os participantes de um grupo sejam os mesmos que os do segundo segundo grupo. E.g. os estudantes participaram em dois cenários de aprendizagem diferentes (gamificado vs não gamificado).

Uma outra maneira em que dois grupos estejam relacionados é que exista alguma relação natural no estudo empírico entre ambos grupos. Por exemplo, um estudo onde pares de gêmeos devem ser divididos para que um gêmeo participasse de um primeiro grupo enquanto o outro gêmeo participasse do segundo grupo, e a variável observada é o efeito fisico causado por dois exercícios físicos diferentes.


Uma segunda maneira é que os participantes do primeiro grupo estejam geneticamente relacionados aos participantes do segundo grupo.

O design de experimentos deste tipo é chamado de design de medidas repetidas ou design intra-sujeitos (_within-subject_). 



 Uma terceira forma em que dois grupos estejam relacionados é que os participantes de um grupo são correspondidos aos participantes de um segundo grupo por algum atributo. Por exemplo, se um participante do primeiro grupo classifica alto nível de depressão, os pesquisadores podem tentar encontrar um participante no segundo grupo que também classifica alto nível de depressão.

Esses tipos de testes são usados ​​para comparar grupos de participantes que não estão relacionados de forma alguma. Os grupos são independentes um do outro. Portanto, os participantes de um grupo não têm relação com os participantes do segundo grupo. E.g. grupos de participantes masculinos vs femenino, . 

O design de experimentos deste tipo é chamado de design entre sujeitos (_between-subjects_).

### Como preparar os dados

### Como analisar os dados

### Como interpretar os resultados da análise

### Como reportar os resultados da análise



