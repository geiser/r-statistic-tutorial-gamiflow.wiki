# Tutorial de Análises Estatísca em R (Pesquisa com Gamiflow)

Seja bem-vindo ao tutorial de **análises estatistica** em R para pesquisas de gamificação na educação com o framework **Gamiflow**.
Prévio a seguir com o tutorial, recomendamos assistir o [material de apoio](material-apoio), para ter alguma familiaridade básica com R e análises estatística.

**Conteúdo**
* [1ra Etapa: Tratamento prévio dos dados](#1ra-etapa-tratamento-prévio-dos-dados)
   * [Anonimização dos dados](#anonimização-dos-dados)
    * [Pré-requisitos: Coleta dos dados brutos](#pré-requisito-coleta-dos-dados-brutos)
    * [Como é feito usando o pacote digest](#como-é-feito-usando-o-pacote-digest)
    * [Exemplificando a anonimização com respostas do FSS](#exemplificando-a-anonimização-com-respostas-do-fss)
  * [Removendo respostas descuidadas](#removendo-respostas-descuidadas)
    * [Pré-requisitos: Dados anonimizados](#pré-requisito-dados-anonimizados)
    * [Como é feito usando o pacote careless](#como-é-feito-usando-o-pacote-careless)
    * [Exemplificando a remoção de respostas descuidadas no FSS](#exemplificando-a-remoção-de-respostas-descuidadas-no-fss)
* [2da Etapa: Realizando os testes de hipóteses para a média](#2da-etapa-realizando-os-testes-de-hipóteses-para-a-média)
  * [Pré-requisitos: Dados anonimizados e sem respostas descuidadas](#pré-requisitos-dados-anonimizados-e-sem-respostas-descuidadas)
  * [Como é feito usando o pacote rstatix](#como-é-feito-usando-o-pacote-rstatix)
    * [Realizando estatística descritiva](#coleta-dos-dados-brutos)
    * [Visualização dos dados](#visualização-dos-dados)
    * [Escolha do teste estatístico](#anonimização-dos-dados)
    * [Realização do teste estatístico](#removendo-respostas-descuidadas)
    * [Escrevendo o relatório](#removendo-respostas-descuidadas)
  * [Scripts para os testes de hipóteses](#scripts-para-os-testes-de-hipóteses)

## 1ra Etapa: Tratamento prévio dos dados

Está primeira etapa do análises estátisco é necessária para identificar e remover dados sensíveis da coleta de dados durante seu estudo empírico.
Por dados sensíveis, nos referimos aos dados indicados no art. 5º, inciso I, da "Lei Geral de Proteção de Dados Pessoais" (LGPD ou LGPDP), Lei nº 13.709/2018. Dados conceituados como dados pessoais como: "informação relacionada a pessoa natural identificada ou identificável".
Ou seja, aqueles dados como email, nome, que podem levar a identificação de uma pessoa, esses dados devem ser considerados e tratados como dados sensíveis.

Além disso, nesta etapa também serão removidos as respostas descuidadas dos participantes (**careless responses**), respostas de participantes desmotivados, no qual os respondentes não prestam atenção aos itens ou as instruções do questionario.

Esse tratamento prévio dos dados pode ser feito em R ou também utilizando qualquer programa de planilha eletrônica (excel, spreadsheet).
Simplesmente preste atenção ao processo detalhado aqui.
O resultado esperado de toda esta primeira etapa deve ser o conjunto de tabelas indicadas na segunda etapa como:
 * [Pré-requisitos: Dados anonimizados e sem respostas descuidadas](#pré-requisitos-dados-anonimizados-e-sem-respostas-descuidadas)

### Coleta dos dados brutos

* Baixar as respostas do questionario de predisposição ao fluxo (DFS) do site [https://flow.lyralemos.com.br/research/](https://flow.lyralemos.com.br/research/) e copiar ele na pasta "raw-data" do projeto com o nome <../raw-data/survey-0-dfs.csv>



* Baixar as respostas do questionario de experiência de fluxo (FSS) do site [https://flow.lyralemos.com.br/research/](https://flow.lyralemos.com.br/research/) e copiar ele na pasta "raw-data" do projeto com o nome <../raw-data/survey-0-fss.csv>



* Baixar as respostas do questionario de experiência de fluxo (FSS) do site [https://flow.lyralemos.com.br/research/](https://flow.lyralemos.com.br/research/) e copiar ele na pasta "raw-data" do projeto com o nome <../raw-data/survey-0-fss.csv>



* Baixar as respostas do questionario de perfil de jogador (QPJ-Br) do seu [Google Forms](https://docs.google.com/forms/)
  e copiar ele na pasta "raw-data" do projeto com o nome <../raw-data/survey-0-fss.csv>



* Estabelecer a tabela com informação dos participantes no arquivo <../raw-data/participants.csv>

  nome | email | ... | `cenario` 
  -----|-------|-----|----------
  Sia Wainwright | sia_wainwirght1992@gmail.com | ... | gamificado
  Jamila Weeks | jamila2003@gmail.com | ... | não gamificado
  Albert Silva | albert.silva@hotmail.com | ... | gamificado
  Ellie-May Cervantes | eliane@yahoo.com | ... | não gamificado
  ... | ...| ...  | ... | ... 

  Além de definir as informações que permitiram identificar os respondentes dos questionários,
  o mais importante aqui é definir adequadamente a informação do **cenario** (gamificado ou não gamificado)
  no qual os participantes foram atribuidos durante o experimento.
  Isso é indicar, se ele fez parte do grupo de intervenção (gamificado) ou controle (não gamificado).

* Estabelecer a tabela com informação dos resultado da provinha durante o pré-teste no arquivo <../raw-data/pre-test.csv>

  nome | email | ... | `nota` 
  -----|-------|-----|----------
  Sia Wainwright | sia_wainwirght1992@gmail.com | ... | 4.00
  Jamila Weeks | jamila2003@gmail.com | ... | 8.50
  Albert Silva | albert.silva@hotmail.com | ... | 3.20
  Ellie-May Cervantes | eliane@yahoo.com | ... | 5.00
  ... | ...| ...  | ... | ... 

  Além de definir as informações que permitiram identificar os respondentes da provinha,
  o mais importante aqui é definir adequadamente a **nota** de cada participante durante o pré-teste. 
  Para indicar as notas, você deve usar ponto "." como separador decimal.

* Estabelecer a tabela com informação dos resultado da provinha durante o pós-teste no arquivo <../raw-data/pos-test.csv>

  nome | email | ... | `nota` 
  -----|-------|-----|----------
  Sia Wainwright | sia_wainwirght1992@gmail.com | ... | 10.00
  Jamila Weeks | jamila2003@gmail.com | ... | 9.50
  Albert Silva | albert.silva@hotmail.com | ... | 5.20
  Ellie-May Cervantes | eliane@yahoo.com | ... | 6.00
  ... | ...| ...  | ... | ... 

  Além de definir as informações que permitiram identificar os respondentes da provinha,
  o mais importante aqui é definir adequadamente a **nota** de cada participante durante o pós-teste. 
  Para indicar as notas, você deve usar ponto "." como separador decimal.

### Anonimização dos dados

#### Como é feito usando o pacote digest

Para a anonimição dos dados, empregamos o pacote `digest`, enquanto os pacotes `readr` e `dplyr` serão utilizados respetivamente para leitura de arquivos CVS e manipulação de tabelas _data.frame_

```r
wants <- c('digest', 'readr', 'dplyr')           # definir pacotes necessários
has <- wants %in% rownames(installed.packages()) # procurar pacote faltantes
if (any(!has)) install.packages(wants[!has])     # instalar pacote faltante

library(readr)      # carregar funçoes para leitura de arquivos CVS
library(digest)     # carregar funçoes para anonimizar dados
library(dplyr)      # carregar funçoes para manipular data.frames
```

Fazer leitura do arquivo CSV de participantes e sua distribuição entre cenários gamificados e não gamificados

```r
participants <- read_csv("raw-data/participants.csv")
```

Geração de identificadores únicos dos usuários baseado nos nomes dos participantes, coluna "nome" obtida pela variável ``participants$nome``

```r
participants[["UserID"]] <- sapply(participants$nome, FUN = function(x) {
  digest(x, algo = "crc32")
})
```

O algoritmo usado é "crc32", mas você pode trocar pelos algoritmos "md5", "sha1", "crc32", "sha256", "sha512", "xxhash32", "xxhash64", "murmur32" ou "spookyhash".
As seguintes linhas efetuam a geração de identificadores únicos dos usuários na columna ``UserID`` com base na variável ``participants$email``.

```r
participants[["UserID"]] <- sapply(participants$email, FUN = function(x) { 
  digest(x, algo = "crc32")
})
```
Uma vez gerados os identificadores únicos, podemos salvar os dados da distribuição dos participantes por cenário (não gamificado e gamificado) no arquivo <../data/participants.csv>. Apenas as columnas de identificador de usuário (``UserID``) e cenário (``cenario``) são relevantes.

```r
write_csv(participants[,c("UserID","cenario")], "data/participants.csv")
```

#### Exemplificando a anonimização com respostas do FSS

Primeiro fazemos a leitura do arquivo CSV com as respostas coletadas no questionario da experiência de fluxo (FSS)

```r
pre_fss <- read_csv("raw-data/survey-0-fss.csv")
```

Depois de:
 - obtida a tabela com as respostas coletadas no questionario FSS na variável ``pre_fss`` e
 - anonimizada a tabela participantes na variável ``participants`` como indicado na [subseção anterior](#como-é-feito-usando-o-pacote-digest),
O seguinte passo é combinar as duas tabelas usando como especificação colunas de combinação presentes em ambas tabelas.
Essa especificação é feita mediante o parâmetro ``by`` - no exemplo decidimos utilizar o email como coluna de combinação.

```r
fss <- merge(participants, pre_fss, by='email')
```

Finalmente, salvamos os dados do FSS anonimizado - apenas dados não sensíveis - na pasta "data" no arquivo <../data/survey-fss.csv>

```r
dfs <- select(dfs, starts_with("UserID"), starts_with("media"), starts_with("dimensao"), starts_with("Q"))
write_csv(fss, "data/survey-fss.csv")
```

Os dados não sensíveis do FSS são considerados:
 - a coluna ``UserID`` com o identificador único do usuário 
 - a coluna ``media`` que apresenta a média da experiência de fluxo
 - as colunas que iniciam com o termo ``dimensao`` (``dimensao1`` ... ``dimensao9``) referidas os valores das dimensões no questionario FSS
 - as colunas que iniciam com o termo ``Q`` (``Q1`` ... ``Q36``) referidas as respostas a cada item do questionario FSS
 
O arquivo [**00-anonymizing.R**](https://github.com/geiser/r-statistic-tutorial-gamiflow/blob/master/00-anonymizing.R) apresenta o script de R para a anonimização de todas as respostas coletadas empregando os questionários FSS, DFS, pré-teste, pós-teste e QPJ-Br.

> Se você precisa fazer a anonimização de outras tabelas, pode usar o mesmo processo apresentado nesta seção, acresentando mais linhas no arquivo [00-anonymizing.R](https://github.com/geiser/r-statistic-tutorial-gamiflow/blob/master/00-anonymizing.R)

### Removendo respostas descuidadas

## 2da Etapa: Realizando os testes de hipóteses para a média

### Pré-requisitos: Dados anonimizados e sem respostas descuidadas

* Respostas do questionario de predisposição (DFS) na pasta "data" do projeto com o nome <../data/dfs.csv>

  `UserID` | `cenario`  
  ---------|-----------
  c0ec43e5 | gamificado 
  edc27f35 | gamificado 
  8d9eca7e | não gamificado 
  500813fb | não gamificado
  ... | ... 

  * Os valores da coluna `UserID` apresentam o identificador único dos participantes do estudo.
    Esse identificador possibilita anonimizam dados sensiveis de cada participante, dados que permitem a identificação dos participantes
  * Os valores da coluna `cenario` indicam se o participante fez parte do cenário `gamificado` ou `não gamificado` durante o experimento 

* Tabela de predisposição ao fluxo (DFS) na pasta "data" do projeto com o nome <../data/dfs.csv>

  `UserID` | media | dimensao1 | dimensao2 | dimensao3 | dimensao4 | dimensao5 | dimensao6 | dimensao7 | dimensao8 | dimensao9  
  ---------|-----------|-------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|----------
  c0ec43e5 | 3.25 | 4.25 | 3.75 | 4.50 | 5.00 | 1.25 | 4.25 | 4.00 | 1.25 | 4.00 
  edc27f35 | 2.50 | 2.20 | 2.25 | 3.25 | 2.35 | 1.20 | 2.25 | 2.50 | 3.25 | 4.00 
  8d9eca7e | 4.33 | 4.00 | 1.25 | 2.25 | 5.00 | 4.20 | 3.25 | 4.20 | 3.25 | 4.33 
  500813fb | 1.25 | 1.20 | 1.25 | 4.00 | 2.00 | 1.25 | 1.33 | 2.00 | 1.25 | 1.20 
  ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... 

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

* Tabela da experiência de fluxo (FSS) na pasta "data" do projeto com o nome <../data/fss.csv>

  `UserID` | media | dimensao1 | dimensao2 | dimensao3 | dimensao4 | dimensao5 | dimensao6 | dimensao7 | dimensao8 | dimensao9 
  ---------|------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------
  c0ec43e5 | 3.25 | 4.25 | 3.75 | 4.50 | 5.00 | 1.25 | 4.25 | 4.00 | 1.25 | 4.00
  edc27f35 | 2.50 | 2.20 | 2.25 | 3.25 | 2.35 | 1.20 | 2.25 | 2.50 | 3.25 | 4.00
  8d9eca7e | 4.33 | 4.00 | 1.25 | 2.25 | 5.00 | 4.20 | 3.25 | 4.20 | 3.25 | 4.33
  500813fb | 1.25 | 1.20 | 1.25 | 4.00 | 2.00 | 1.25 | 1.33 | 2.00 | 1.25 | 1.20
  ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... 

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

* Tabela de perfil de jogador (QPJ-Br) na pasta "data" do projeto com o nome <../data/qpj.csv>

  `UserID` | realizacao | social | imersao
  ---------|------------|--------|---------
  c0ec43e5 | 3.25 | 4.25 | 3.75 
  edc27f35 | 2.35 | 1.20 | 2.25 
  8d9eca7e | 4.33 | 4.00 | 1.25 
  500813fb | 2.00 | 1.25 | 1.33 
  ... | ... | ... | ... 

  Para indicar os niveis de preferência por cada um dos componentes realização, social e imersão, você deve usar ponto "." como separador decimal. 
  
  * Os valores da coluna `UserID` apresentam o identificador único dos participantes do estudo.
    Esse identificador possibilita anonimizam dados sensiveis de cada participante, dados que permitem a identificação dos participantes
  * Os valores da coluna `realizacao` apresentam a média da preferência de cada participante pelo componentes de _realização_,
    média dos valores nos itens: `ItemAcom0`, `ItemAcom3`, `ItemAcom5`, `ItemAcom6`, `ItemAcom8`, `ItemAcom9` e `ItemAAva2`
  * Os valores da coluna `social` apresentam a média da preferência de cada participante pelo componentes de _imersão_,
    média dos valores nos itens: `ItemSrel0`, `ItemSrel1`, `ItemSrel9`, `ItemSsoc7`, `ItemSsoc8`, `ItemSsoc9` e `ItemStra2`
  * Os valores da coluna `imersao` apresentam a média da preferência de cada participante pelo componentes de _socialização_,
    média dos valores nos itens: `ItemIcus0`, `ItemIcus1`, `ItemIcus3`, `ItemIcus9` e `ItemIrol8`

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

* Tabela com informação dos resultado da provinha durante o pré-teste no arquivo <../data/pre-test.csv>

  UserID | `nota` 
  -------|-------
  c0ec43e5 | 2.50 
  edc27f35 | 1.00 
  8d9eca7e | 5.30 
  500813fb | 7.20 
  ... | ... 
  
  Para indicar as notas da provinha de conhecimento no pré-teste usar ponto "." como separador decimal. 
  
  * Os valores da coluna `UserID` apresentam o identificador único dos participantes do estudo.
    Esse identificador possibilita anonimizam dados sensiveis de cada participante, dados que permitem a identificação dos participantes
  * Os valores da coluna `nota` apresentam a nota obtida pelos participantes durante o pré-teste na provinha de conhecimento.

* Tabela com informação dos resultado da provinha durante o pós-teste no arquivo <../data/pos-test.csv>

  UserID | `nota` 
  -------|-------
  c0ec43e5 | 2.50 
  edc27f35 | 1.00 
  8d9eca7e | 5.30 
  500813fb | 7.20 
  ... | ... 
  
  Para indicar as notas da provinha de conhecimento no pós-teste usar ponto "." como separador decimal. 
  
  * Os valores da coluna `UserID` apresentam o identificador único dos participantes do estudo.
    Esse identificador possibilita anonimizam dados sensiveis de cada participante, dados que permitem a identificação dos participantes
  * Os valores da coluna `nota` apresentam a nota obtida pelos participantes durante o pós-teste na provinha de conhecimento.

### Como é feito usando o pacote rstatix

Para efetuar os testes de hipóteses estatísticos com média dos dados, empregamos o pacote `rstatix`, enquanto os pacotes `readr`, `dplyr` e `plotly` serão utilizados respetivamente para leitura de arquivos CSV, manipulação de tabelas e geração de gráficas estatísticas.

```r
wants <- c('plotly','dplyr','rstatix','readr')   # pacotes necessários
has <- wants %in% rownames(installed.packages()) # procurar pacotes faltantes
if (any(!has)) install.packages(wants[!has])     # instalar pacotes faltantes
options(scipen = 999)                            # especificar tamanho de decimais

library(plotly)   # carregar funções de efetuar gráficas estatísticas
library(readr)    # carregar funções de leitura de arquivos CSV
library(dplyr)    # carregar funções de manipulação de tabelas
library(rstatix)  # carregar funções de testes de hipótese estatísticos
```

Fazer leitura dos dados da experiência de fluxo (FSS) e a distribuição dos participantes entre cenários gamificados e não gamificados.
Os dados serão combinados mediante a função `merge()` pela coluna `UserID`.

```r
fss <- read_csv("data/fss.csv")
participants <- read_csv("data/participants.csv")
dat <- merge(participants, fss, by="UserID")
```

#### Realizando a estatística descritiva dos dados



#### Visualização dos dados

#### Escolha do teste estatístico

#### Realização do teste estatístico

#### Escrevendo o relatório

### Scripts para os testes de hipóteses
