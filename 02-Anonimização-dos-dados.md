# Anonimização de dados

Está primeira etapa do análises estátisco é necessária para identificar e remover dados sensíveis da coleta de dados durante seu estudo empírico.
Por dados sensíveis, nos referimos aos dados indicados no art. 5º, inciso I, da "**Lei Geral de Proteção de Dados Pessoais**" (LGPD ou LGPDP), Lei nº 13.709/2018. Isso é dados que permitem a identificação pessoal dos participantes como email, nome e sobrenome que podem levar à identificação de uma pessoa. Esses dados devem ser considerados e tratados como dados sensíveis.

A anonimização de dados pode ser feita em R ou também em qualquer outro programa de planilha eletrônica (excel, googlesheet).
Simplesmente preste atenção ao método e processo detalhado aqui.

[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)

**Conteúdo**
* [Pré-requisitos: Tabelas com dados dos experimentos](#pré-requisitos-tabelas-com-dados-dos-experimentos)
* [Como é feita a anonimização de dados de forma manual](#como-é-feita-a-anonimização-de-dados-de-forma-manual)
* [Como é feita a anonimização de dados empregando o pacote digest](#como-é-feita-a-anonimização-de-dados-empregando-o-pacote-digest)
  * [Passo 1: Definir a tabela anonimizada dos participantes](#passo-1-definir-a-tabela-anonimizada-dos-participantes)
  * [Passo 2: Empregar a tabela anonimizada para remover dados sensíveis](#passo-2-empregar-a-tabela-anonimizada-para-remover-dados-sensíveis)
* [Scripts para a anonimização dos dados](#scripts-para-a-anonimização-dos-dados)

## Pré-requisitos: Tabelas com dados dos experimentos 

### Tabela de distribuição de participantes (participant.csv)

Estabelecer uma tabela com informação dos participantes no arquivo <../raw-data/participants.csv> como exemplificada embaixo.

  nome | email | ... | `cenario` 
  -----|-------|-----|----------
  Sia Wainwright | sia_wainwirght1992@gmail.com | ... | gamificado
  Jamila Weeks | jamila2003@gmail.com | ... | não gamificado
  Albert Silva | albert.silva@hotmail.com | ... | gamificado
  Ellie-May Cervantes | eliane@yahoo.com | ... | não gamificado
  ... | ...| ...  | ... | ... 

Além de definir as informações que permitiram identificar os respondentes em todos os questionários,
o mais importante é definir adequadamente o **cenario** (gamificado ou não gamificado)
no qual os participantes foram atribuidos durante o experimento.
Isso é indicar, se cada participante fez parte do grupo de intervenção (gamificado) ou controle (não gamificado).

### Tabela com as respostas da predisposição no fluxo (survey-0-dfs.csv)

Baixar as respostas do questionario de predisposição ao fluxo (DFS) do site [https://flow.lyralemos.com.br/research/](https://flow.lyralemos.com.br/research/) - Site por meio do qual você coletou as respostas e mova o arquivo na pasta "raw-data" do projeto com o nome <../raw-data/survey-0-dfs.csv>


  nome | nascimento | email | ... | atividade | `dimensao1` | `dimensao2` | ... |  `dimensao9` | `media` | `Q1` | `Q2` | ... | `Q36`  
  -----|------------|-------|-----|-----------|-------------|-------------|-----|--------------|---------|------|------|-----|------
  Sia Wainwright | 02-04-1999 | sia_wainwirght1992@gmail.com | ... | lições de matemática | 1.25 | 4.20 | ... | 2.33 | 4.23 | 2 | 4 | ... | 5 
  Jamila Weeks | 12-01-1995 | jamila2003@gmail.com | ... | lições de matemática | 2.45 | 3.45 | ... | 3.25 | 1.23 | 3 | 2 | ... | 2 
  Albert Silva | 31-03-1984 | albert.silva@hotmail.com | ... |  lições de matemática | 4.20 | 2.65 | ... | 1.25 | 2.25 | 1 | 5 | ... | 1 
  Ellie-May Cervantes | 02-04-1973 | eliane@yahoo.com | ... |  lições de matemática | 3.75 | 1.55 | ... | 1.35 | 2.45 | 5 | 1 | ... | 2 
  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... | ...

[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores das colunas `nome`, `nascimento` e `email` apresentam dados para identificação dos participantes no estudo.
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

### Tabela com as respostas da experiência do fluxo (survey-0-fss.csv)

Baixar as respostas do questionario de experiência de fluxo (FSS) do site [https://flow.lyralemos.com.br/research/](https://flow.lyralemos.com.br/research/) - Site por meio do qual você coletou as respostas e mova o arquivo na pasta "raw-data" do projeto com o nome <../raw-data/survey-0-fss.csv>


  nome | nascimento | email | ... | atividade | `dimensao1` | `dimensao2` | ... |  `dimensao9` | `media` | `Q1` | `Q2` | ... | `Q36`  
  -----|------------|-------|-----|-----------|-------------|-------------|-----|--------------|---------|------|------|-----|------
  Sia Wainwright | 02-04-1999 | sia_wainwirght1992@gmail.com | ... | lição da última semana | 2.35 | 4.20 | ... | 1.33 | 4.23 | 2 | 4 | ... | 5 
  Jamila Weeks | 12-01-1995 | jamila2003@gmail.com | ... | lição da última semana | 4.25 | 3.35 | ... | 4.25 | 4.23 | 3 | 2 | ... | 3 
  Albert Silva | 31-03-1984 | albert.silva@hotmail.com | ... |  lição da última semana | 2.20 | 4.65 | ... | 4.25 | 2.25 | 3 | 3 | ... | 4 
  Ellie-May Cervantes | 02-04-1973 | eliane@yahoo.com | ... |  lição da última semana | 4.25 | 1.45 | ... | 1.35 | 2.45 | 2 | 4 | ... | 2 
  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... | ...

[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores das colunas `nome`, `nascimento` e `email` apresentam dados para identificação dos participantes no estudo.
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

### Tabela com as respostas do perfil de jogador (survey-0-qpj.csv)

Baixar as respostas do questionario de perfil de jogador (QPJ-Br) do seu repositório de [Google Forms](https://docs.google.com/forms/)
e copiar ele na pasta "raw-data" do projeto com o nome <../raw-data/survey-0-qpj.csv>

| Carimbo de data/hora | Nome completo | Turma | email | ... estar em vantagem em relação aos outros jogadores? | ... | ... quanto tempo você passa customizando seu personagem durante a criação dele? |
|----------------------|---------------|-------|-------|--------------------------------------------------------|-----|------------------------------|
|  6/16/20 9:25        | Sia Wainwright | Zats | sia_wainwirght1992@gmail.com | 1 | ... | Frequentemente |                                                                 
|  6/16/20 11:00       | Wiktoria Becker |Franklin | wilkit@example.com       | 5 | ... | Frequentemente |
|  6/16/20 13:56       | Ellie-May Cervantes | Zats | eliane@yahoo.com | 2 | ... | Pouquíssimo tempo |                                                              
|  6/16/20 13:23       | Albert Silva | Johnson | albert.silva@hotmail.com | 3 | ... | Não sei ao certo |  
| ... | ... | ... | ... | ... | ... | ... |

[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
     
* Os valores da coluna `realizacao` apresentam a média da preferência de cada participante pelo componentes de _realização_,
  média dos valores nos itens: `ItemAcom0`, `ItemAcom3`, `ItemAcom5`, `ItemAcom6`, `ItemAcom8`, `ItemAcom9` e `ItemAAva2` 
  <pre>realizacao = (ItemAcom0+ItemAcom3+ItemAcom5+ItemAcom6+ItemAcom8+ItemAcom9+ItemAAva2)/7</pre>
    
  Se vc emprego o template disponivel no site [https://bit.ly/2ZORbi9](https://bit.ly/2ZORbi9), então a columna `realizacao` é calculada:
  <pre>realizacao = (C+H+E+S+M+F+G)/7</pre> 

  Os valores seguintes apresentam as etiquetas atribuidos a cada item da coluna do questionario QPJ-Br
  * `ItemAcom0` para a questão `qual é a importância de estar em vantagem em relação aos outros jogadores?`
  * `ItemAcom3` para a questão `qual é a importância de observar seu desempenho em relação a outros jogadores?`
  * `ItemAcom5` para a questão `qual é a importância de derrotar outros jogadores?`
  * `ItemAcom6` para a questão `com que frequência tenta provocar ou irritar de propósito outros jogadores?`
  * `ItemAcom8` para a questão `você gosta de fazer coisas que incomodam outros jogadores?`
  * `ItemAcom9` para a questão `qual é a importância de competir com outros jogadores?` 
  * `ItemAAva2` para a questão `qual é a importância de tornar-se muito bom em um jogo?`

* Os valores da coluna `social` apresentam a média da preferência de cada participante pelo componentes de _socialização_,
  média dos valores nos itens: `ItemSrel0`, `ItemSrel1`, `ItemSrel9`, `ItemSsoc7`, `ItemSsoc8`, `ItemSsoc9` e `ItemStra2`
  <pre>social = (ItemSrel0+ItemSrel1+ItemSrel9+ItemSsoc7+ItemSsoc8+ItemSsoc9+ItemStra2)/7</pre>

  Se vc emprego o template disponivel no site [https://bit.ly/2ZORbi9](https://bit.ly/2ZORbi9), então a columna `imersao` é calculada:
  <pre>social = (N+R+T+L+J+O+P)/7</pre> 

  Os valores seguintes apresentam as etiquetas atribuidos a cada item da coluna do questionario QPJ-Br
  * `ItemIcus0` para a questão `com que frequência pensa em itens ou características que poderiam ser mudadas para customizar a aparência do seu personagem ou o jogo em si?`
  * `ItemIcus1` para a questão `qual é a importância de que estejam combinando em cor e estilo as armadura ou roupas de seu personagem ou que as peças do jogo tenham uma aparência interessante?`
  * `ItemIcus3` para a questão `qual é a importância de que a aparência do seu personagem seja diferente da aparência de outros personagens?`
  * `ItemIcus9` para a questão `quanto tempo você passa customizando seu personagem durante a criação dele?`
  * `ItemIrol8` para a questão `você gosta de estar imerso em um mundo de fantasia?`

* Os valores da coluna `imersao` apresentam a média da preferência de cada participante pelo componentes de _socialização_,
  média dos valores nos itens: `ItemIcus0`, `ItemIcus1`, `ItemIcus3`, `ItemIcus9` e `ItemIrol8`
  <pre>imersao = (ItemIcus0+ItemIcus1+ItemIcus3+ItemIcus9+ItemIrol8)/5</pre>

  Se vc emprego o template disponivel no site [https://bit.ly/2ZORbi9](https://bit.ly/2ZORbi9), então a columna `socializacao` é calculada:
  <pre>imersao = (Q+I+D+U+K)/5</pre> 

  Os valores seguintes apresentam as etiquetas atribuidos a cada item da coluna do questionario QPJ-Br
  * `ItemSrel0` para a questão `você gosta de conversa com outros jogadores (on-line) sobre seus problemas/questões pessoais?`
  * `ItemSrel1` para a questão `com que frequência outros jogadores (on-line) te ofereceram ajuda quando você teve um problema na vida real?`
  * `ItemSrel9` para a questão `com que frequência tem conversas significativas com outros jogadores?`
  * `ItemSsoc7` para a questão `você gosta de ajudar outros jogadores?`
  * `ItemSsoc8` para a questão `você gosta de conhecer outros jogadores?`
  * `ItemSsoc9` para a questão `com que frequência conversar com outros jogadores?`
  * `ItemStra2` para a questão `com que frequência procura fazer parte de um grupo em jogos?`

### Tabela com o resultado da provinha de conhecimento executado no pré-teste (pre-test.csv)

Estabelecer a tabela com informação dos resultado da provinha durante o pré-teste no arquivo <../raw-data/pre-test.csv>

| nome | email | ... | `nota` |
|------|-------|-----|--------|
| Sia Wainwright | sia_wainwirght1992@gmail.com | ... | 4.00 |
| Jamila Weeks | jamila2003@gmail.com | ... | 8.50 |
| Albert Silva | albert.silva@hotmail.com | ... | 3.20 |
| Ellie-May Cervantes | eliane@yahoo.com | ... | 5.00 |
| ... | ...| ... | ... | ... | 

Além de definir as informações que permitiram identificar os respondentes da provinha,
o mais importante aqui é definir adequadamente a **nota** de cada participante durante o pré-teste. 
[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
* Os valores das colunas `nome`, `email` entre outros apresentam dados para identificação dos participantes no estudo.
* Os valores da coluna `nota` apresentam a nota obtida pelos participantes durante o pré-teste na provinha de conhecimento.

### Tabela com o resultado da provinha de conhecimento executado no pós-teste (pos-test.csv)

Estabelecer a tabela com informação dos resultado da provinha durante o pós-teste no arquivo <../raw-data/pos-test.csv>

| nome | email | ... | `nota` |
|------|-------|-----|--------|
| Sia Wainwright | sia_wainwirght1992@gmail.com | ... | 7.50 |
| Jamila Weeks | jamila2003@gmail.com | ... | 9.50 |
| Albert Silva | albert.silva@hotmail.com | ... | 7.20 |
| Ellie-May Cervantes | eliane@yahoo.com | ... | 4.00 |
| ... | ...| ... | ... | ... | 

Além de definir as informações que permitiram identificar os respondentes da provinha,
o mais importante aqui é definir adequadamente a **nota** de cada participante durante o pré-teste.
[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)

* Os valores das colunas `nome`, `email` entre outros apresentam dados para identificação dos participantes no estudo.
* Os valores da coluna `nota` apresentam a nota obtida pelos participantes durante o pós-teste na provinha de conhecimento.


### Tabela com informações comportamentais do engajamento (engagement.csv)

Estabelecer a tabela com informação de dados comportamentais de engajamento dos participantes no arquivo <../raw-data/engagement.csv>


 | nome | email | ... | `cenario` | `pontos` | `tempo.permanencia` | `tentativas` | `submissões` | ... |  `escolhas` |  
 |------|-------|-----|-----------|----------|---------------------|--------------|--------------|-----|-------------|
 | Sia Wainwright | sia_wainwirght1992@gmail.com | ...  | 100 | 4200 | 234 | 226 | ... | 335 | 
 | Jamila Weeks | jamila2003@gmail.com | ...| 235 | 3200 | 134 | 123 | ... | 125 |  
 | Albert Silva | albert.silva@hotmail.com | ... | 145 | 1200 | 134 | 155 | ... | 375 | 
 | Ellie-May Cervantes | eliane@yahoo.com | ... | 225 | 3200 | 147 | 233 | ... | 253 | 
 | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores das colunas `nome`, `email` entre outros apresentam dados para identificação dos participantes no estudo.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante
  * Os valores das colunas `pontos`, `tempo.permanencia`, `tentativas`, `submissões` e `escolhas` correspondem com medidas comportamentais
    indiretas de engajamento coletadas no experimento (pense em medidas relacionadas com atenção, esforço, persitência e estratégia).

## Como é feita a anonimização de dados de forma manual

Recomendamos empregar o metodo manual quando você tem menos do que `n < 100` participantes.
Empregando quaisquer programa de Planilha eletrônica (e.g. Excel, and Google-Sheets), você de subtituir as informações sensíveis por códigos de sua preferencia. Assim, por exemplo, o nome `Sia Wainwright` em todas as tabelas deve ser substituído por `P01`. O mesmo deve ser feito para todas as informações sensiveis tais como email e outras.

Como resultado da anonimização espera-se por exemplo que as duas tabela <../raw-data/participants.csv> e  <../raw-data/fss.csv>  fiquem como exemplificadas embaixo.

  nome | email | ... | `cenario` 
  -----|-------|-----|----------
  P01 | p01e | ... | gamificado
  P02 | p02e | ... | não gamificado
  P03 | p03e | ... | gamificado
  P04 | p04e | ... | não gamificado
  ... | ...| ...  | ... | ... 


  nome | nascimento | email | ... | atividade | `dimensao1` | `dimensao2` | ... |  `dimensao9` | `media` | `Q1` | `Q2` | ... | `Q36`  
  -----|------------|-------|-----|-----------|-------------|-------------|-----|--------------|---------|------|------|-----|------
  P01 | 02-04-1999 | p01e | ... | lições de matemática | 1.25 | 4.20 | ... | 2.33 | 4.23 | 2 | 4 | ... | 5 
  P02 | 12-01-1995 | p02e | ... | lições de matemática | 2.45 | 3.45 | ... | 3.25 | 1.23 | 3 | 2 | ... | 2 
  P03 | 31-03-1984 | p03e | ... |  lições de matemática | 4.20 | 2.65 | ... | 1.25 | 2.25 | 1 | 5 | ... | 1 
  P04 | 02-04-1973 | p04e | ... |  lições de matemática | 3.75 | 1.55 | ... | 1.35 | 2.45 | 5 | 1 | ... | 2 
  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... | ...



## Como é feita a anonimização de dados empregando o pacote digest

Recomendamos empregar a anonimização usando o pacote `digest` do R software quando você tem mais de `n > 100` participantes no seu experimento. 
Além do pacote `digest` e também necessario os pacotes `readr` e `dplyr` utilizados respetivamente para leitura de arquivos CVS e manipulação de tabelas.

```r
wants <- c('digest', 'readr', 'dplyr')           # definir pacotes necessários
has <- wants %in% rownames(installed.packages()) # procurar pacote faltantes
if (any(!has)) install.packages(wants[!has])     # instalar pacote faltante

library(readr)      # carregar funçoes para leitura de arquivos CVS
library(digest)     # carregar funçoes para anonimizar dados
library(dplyr)      # carregar funçoes para manipular data.frames
```

Os dois passos fundamentais para efetuar a anonimização dos dados são:
1. Definir a tabela anonimizada dos participantes e sua distribuição entre cenários gamificados e não gamificados
2. Empregar a tabela anonimizada para remover dados sensiveis de todos os surveys

### Passo 1: Definir a tabela anonimizada dos participantes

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


