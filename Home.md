# Análises Estatísca em R (Pesquisa com Gamiflow)

Seja bem-vindo ao tutorial de **análises estatistica** em R para pesquisas de gamificação na educação com o framework **Gamiflow**.
Prévio a seguir com o tutorial, recomendamos assistir o [material de apoio](material-apoio), para ter alguma familiaridade básica com R e análises estatística.

**Conteúdo**
* [1ra Etapa: Tratamento prévio dos dados](#1ra-etapa-tratamento-prévio-dos-dados)
  * [Anonimização dos dados](Anonimização-dos-dados)
    * [Pré-requisitos: Tabelas com dados dos experimentos](Anonimização-dos-dados#pré-requisitos-tabelas-com-dados-dos-experimentos)
    * [Como é feita a anonimização de dados empregando o pacote digest](Anonimização-dos-dados#como-é-feita-a-anonimização-de-dados-empregando-o-pacote-digest)
      * [Passo 1: Definir a tabela anonimizada dos participantes](Anonimização-dos-dados#passo-1-definir-a-tabela-anonimizada-dos-participantes)
      * [Passo 2: Empregar a tabela anonimizada para remover dados sensíveis](Anonimização-dos-dados#passo-2-empregar-a-tabela-anonimizada-para-remover-dados-sensíveis)
    * [Scripts para a anonimização dos dados](Anonimização-dos-dados#scripts-para-a-anonimização-dos-dados)
  * [Removendo as respostas descuidadas](Removendo-as-respostas-descuidadas)
    * [Pré-requisitos: Dados anonimizados](Removendo-as-respostas-descuidadas#pré-requisito-dados-anonimizados)
    * [Como é feito usando o pacote careless](Removendo-as-respostas-descuidadas#como-é-feito-usando-o-pacote-careless)
    * [Exemplificando a remoção de respostas descuidadas no FSS](Removendo-as-respostas-descuidadas#exemplificando-a-remoção-de-respostas-descuidadas-no-fss)
    * []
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

library(plotly)   # carregar funções para efetuar gráficas estatísticas
library(readr)    # carregar funções para leitura de arquivos CSV
library(dplyr)    # carregar funções para manipulação de tabelas
library(rstatix)  # carregar funções para testes de hipótese estatísticos
```

Fazer leitura dos dados da experiência de fluxo (FSS) e a distribuição dos participantes entre cenários gamificados e não gamificados.
Os dados serão combinados mediante a função `merge()` pela coluna `UserID`.

```r
fss <- read_csv("data/fss.csv")
participants <- read_csv("data/participants.csv")
dat <- merge(participants, fss, by="UserID")
```

Codificar os dados da coluna `cenario` como um vetor de _tipo enumerado_ conhecido como fatores

```r
dat$cenario <- factor(dat$cenario)
```

Agora já temos os dados prontos na tabela `dat` para efetuar os testes de hipóteses, e podemos visualizar eles mediante o commando

```r
View(dat)
```

#### Realizando a estatística descritiva dos dados

Para determinar a frequencia dos dados da tabela `dat` em cada cenário empregue a função ``freq_table(data, ...)``, no qual:
* O primeiro atributo ``data`` indica a tabela de dados no qual calcular as frequências
* Os restantes de atributos ``...`` indicam as variáveis (colunas) de interesse com as quais calcular as frequências

```r
(frequency <- freq_table(dat, cenario))
```

O resultado a seguir apresenta a informação de que existem dois tipos de cenários, o gamificado e não gamificado, ambos com 28 elementos,
representando uma proporção de 50% e 50% para cada grupo. 

<pre>
# A tibble: 2 x 3
  cenario            n  prop
1 gamificado        28    50
2 não gamificado    28    50
</pre>

Para calcular as estatísticas descritivas, empregamos a função ``get_summary_stats(data, ...)`` na qual:
* O primeiro atributo ``data`` indica a tabela de dados no qual efetuar as estatísticas descritivas
* Os restantes de atributos ``...`` indicam as variáveis (colunas) de interesse

Previamente a fazer as estatísticas descritivas, agrupamos os dados por cada cenário usando a função ``group_by(data, ...)``
, especificando que o agrupamento de dados é feito pela variável ``cenario``.
Assim, a análises descritiva é efetuado usando a seguinte função

```r
(summary <- get_summary_stats(group_by(dat, cenario)))
```

O resultado do commando é a tabela ``summary`` com os valores
- **n**: número de indivíduos
- **min**: valor mínimo
- **max**: valor máximo
- **median**: mediana
- **mean**: média
- **q1**, **q3**: o primeiro e o terceiro quartil, respectivamente.
- **iqr**: intervalo interquartil
- **mad**: desvio absoluto médio (MAD)
- **sd**: desvio padrão da média
- **se**: erro padrão da média
- **ci**: intervalo de confiança com valor de 95% da média

<pre>
# A tibble: 20 x 14
   cenario        variable      n   min   max median    q1    q3   iqr   mad  mean    sd    se    ci
 1 gamificado     dimensao1    28  1.5   4.75   3.75  3     4.25 1.25  0.741  3.66 0.776 0.147 0.301
 2 gamificado     dimensao2    28  1.5   5      3.5   2.94  4.5  1.56  1.11   3.56 0.927 0.175 0.359
 3 gamificado     dimensao3    28  2     4.75   4.25  3.19  4.5  1.31  0.741  3.76 0.888 0.168 0.344
 4 gamificado     dimensao4    28  1.5   4.75   3.75  2.75  4.06 1.31  0.778  3.45 0.906 0.171 0.351
 5 gamificado     dimensao5    28  2     4.75   3.5   3     4.06 1.06  0.741  3.54 0.704 0.133 0.273
 6 gamificado     dimensao6    28  2     4.75   3.88  3     4.25 1.25  0.927  3.70 0.727 0.137 0.282
 7 gamificado     dimensao7    28  2.25  5      3.75  3.19  4    0.812 0.556  3.57 0.745 0.141 0.289
 8 gamificado     dimensao8    28  2     5      3.62  3.25  4.31 1.06  0.927  3.64 0.806 0.152 0.313
 9 gamificado     dimensao9    28  1.5   4.25   3.5   3.12  3.81 0.688 0.556  3.33 0.73  0.138 0.283
10 gamificado     media        28  2.81  4.39   3.53  3.08  4.04 0.965 0.741  3.58 0.497 0.094 0.193
11 não gamificado dimensao1    28  1     3.75   2.12  1.5   2.75 1.25  0.927  2.17 0.788 0.149 0.305
12 não gamificado dimensao2    28  1.25  5      2.25  1.5   3.75 2.25  1.11   2.63 1.17  0.222 0.455
13 não gamificado dimensao3    28  1.25  4.5    2.5   1.75  3.56 1.81  1.30   2.64 1.04  0.196 0.403
14 não gamificado dimensao4    28  1.25  4      2.25  1.94  3.5  1.56  1.11   2.54 0.948 0.179 0.368
15 não gamificado dimensao5    28  1     4.5    2.62  1.94  3.56 1.62  1.30   2.69 1.00  0.19  0.389
16 não gamificado dimensao6    28  1     4.5    2.12  1.75  2.75 1     0.927  2.31 0.949 0.179 0.368
17 não gamificado dimensao7    28  1.25  4.75   2.25  2     2.81 0.812 0.741  2.55 0.885 0.167 0.343
18 não gamificado dimensao8    28  1     4.25   2.38  1.94  3.25 1.31  0.927  2.49 0.934 0.177 0.362
19 não gamificado dimensao9    28  1     4.25   3     1.94  3.5  1.56  1.11   2.80 0.908 0.172 0.352
20 não gamificado media        28  1.75  3.97   2.44  2.15  2.69 0.542 0.391  2.54 0.563 0.106 0.218
</pre>

Finalmente, salvar as análises da estatística descritiva nos arquivos ``frequency.csv`` e ``summary.csv``
na pasta do projeto "../report/h1-experiencia-fluxo/"

```r
write_csv(frequency, 'report/h1-experiencia-fluxo/frequency.csv')
write_csv(summary, 'report/h1-experiencia-fluxo/summary.csv')
```

#### Visualização dos dados

Para visualização dos dados, empregamos a função ``plot_ly()`` com os seguintes parâmetros:
- **data** para indicar a tabela com os dados `dat`
- **type** para indicar o tipo de gráfico - neste caso a "box" plot
- **boxpoints** para indicar que "all" (todos) os dados pontos serão visualizados
- **jitter** para indicar a distância de separação entre os pontos e o box plot
- **x** para indicar a variável ``cenario`` como variável de interesse a ser usada como eixo das abcissas - eixo horizontal
- **y** para indicar a variável ``media`` como variável de interesse a ser usada como eixo das ordenadas - eixo vertical
- **color** para indicar a variável ``cenario`` como variável de agrupamento para gerar diferentes cores
- **text** para indicar a variável ``UserID`` como etiqueta em cada ponto

```r
p <- plot_ly(data=dat, type = "box", boxpoints = "all", jitter = 0.3
             , x=~cenario, y=~media, color=~cenario, text=~UserID)
p <- layout(p, yaxis = list(title="média do fluxo"), showlegend = F)
print(p)
```

A função ``layout()`` é usada para mudar o título usado no eixo das ordenadas com o valor "média do fluxo" e ocultar as legendas.
Finalmente imprimimos o gráfico mediante a função ``print(p)`` na aba **Viewer** conforme a tela mostrada a seguir.
Nesta aba, você pode exportar o gráfico para formato ``.html`` ou ``.png`` para escrever seu relatorio.

![imagem](url)

Para maior informação da função ``plot_ly()`` e como gerar outros gráficos estatisticos em R, você pode consultar o tutorial do plotly no website: [https://plotly.com/r/](https://plotly.com/r/)

O seguinte conjunto de instruções, faz a geração de gráficos iterativamente para todas as variáveis observadas no questionario da experiência de fluxo (FSS).

```r
for (param in list(list("dimensao1", "balanço desafio/habilidade")
                   , list("dimensao2", "fusão ação e atenção")
                   , list("dimensao3", "objetivos claros")
                   , list("dimensao4", "feedback")
                   , list("dimensao5", "concentração")
                   , list("dimensao6", "controle")
                   , list("dimensao7", "perda autoconsciência")
                   , list("dimensao8", "transformação do tempo")
                   , list("dimensao9", "experiência autotélica")
                   , list("media", "média do fluxo"))) {
  p <- plot_ly(data=dat, type = "box", boxpoints = "all", jitter = 0.3
               , x=~cenario, y=as.formula(paste0("~", param[[1]])), color=~cenario, text=~UserID)
  p <- layout(p, yaxis = list(title=param[[2]]), showlegend = F)
  print(p)
  
  readline(prompt=paste0("Current graph: ",param[[1]]," >> Press [enter] to continue"))
}
```

Nesse casso, os gráficos são gerados um a um de acordo a lista ``list(...)`` e depois da geração é solicitado ao usuário a pulsar a tecla [enter]  na consola do R-studio.

#### Escolha do teste estatístico

De acordo com as características das variáveis dependentes e independêntes, o teste de hipóteses para a média pode ser efeituado mediante o t-test (parâmetrico) ou wilcoxon teste.

Para a execução do teste paramêtrico t-test, as seguintes premissas devem ser satisfeitas:
- Independência das observações: cada sujeito deve pertencer apenas a um grupo.
- Não outliers: remover dados que apresentam diferenças drasticamente diferentes de todos os outros em cada grupo.
- Normalidade: os dados de cada grupo devem apresentar uma distribuíção aproximadamente normal.
- Homogeneidade: a variação da variável dependente em cada grupo deve ser igual em cada grupo.
  Se está premissa não é satisfeita podemos executar o _Weltch t-test_, uma a variante do _Student t-test_

Para identificação de outliers em referência à variável dependente ``media`` empregamos a função ``identify_outliers(data, media)`` ,
na qual o argumento ``data`` é usado para indicar o agrupamento dos dados por cada cenário usando a função ``group_by(dat, cenario)``.

```r
(media_outliers <- identify_outliers(group_by(dat, cenario), media))
```

<pre>
# A tibble: 3 x 14
  cenario        UserID   media dimensao1 dimensao2 dimensao3 dimensao4 dimensao5 dimensao6 dimensao7 dimensao8 dimensao9 is.outlier is.extreme
1 não gamificado 29f829ab  3.69      2         3.75      4.25         4      3.75       4.5      4.25       3        3.75 TRUE       FALSE     
2 não gamificado 552973    3.97      3.75      3.75      4            4      4.25       4        3.75       4        4.25 TRUE       FALSE     
3 não gamificado 90b1796d  3.89      2.75      4.25      4.5          4      4          4.5      4.75       2.5      3.75 TRUE       FALSE     
</pre>

O resultado da tabela ``media_outliers`` indica que os 3 dados anteriores devem ser removidos para efetuar o teste parâmetrico t-test.
Para isso empregamos a seguinte função, na qual são removidos os valores da columna UserID não presentes na tabela media_outliers,
mediante a função ``!dat$UserID %in% media_outliers$UserID``

```r
media_dat <- dat[!dat$UserID %in% media_outliers$UserID,]
```

Para testar a normalidade dos dados em cada grupo executamos a função ``shapiro_test()`` com:
- o primeiro parâmetro indicando os dados agrupados pela coluna "cenario" mediante a função ``group_by(media_dat, cenario)``
- o segundo parâmetro indicando que na variável dependente ``media`` é verificada a distribuição normal

```r
shapiro_test(group_by(media_dat, cenario), media)
```

<pre>
# A tibble: 2 x 4
  cenario        variable statistic      p
1 gamificado     media        0.913 0.0227
2 não gamificado media        0.979 0.864 
</pre>

O resultado do teste de normalidade é rejeitado no caso do cenário gamificado com valor ``p < 0.05``.
Assim precissaremos remover os dados que estão causando a falha na normalidade nesse grupo,
para identificar esses dados podemos fazer uso da função ``car::qqPlot()`` que é um método gráfico
para comparar duas distribuições de probabilidade, plotando os quantis teoricos contra os obtidos na amostra.
Previo a isso, especificamos a etiqueta a ser usada em cada dado como o identificador único do usuário ``UserID``.
Isso é feito mediante o commando ``rownames(media_dat) <- media_dat$UserID``.

O qqPlot é feito para a variável dependente ``media`` especificado no primeiro parâmetro da função qqPlot,
e para o subconjunto de dados que pertenecem ao cenário não gamificado especificado no segundo paramêtro
mediante a função ``subset(media_dat, cenario == "gamificado")``

```r
rownames(media_dat) <- media_dat$UserID
car::qqPlot(~media, subset(media_dat, cenario == "gamificado"))
```

<pre>
b7c1ac58 a9d87bce 
      19       17 
</pre>

O resultado indica que devem ser eliminados os dados dos usuários com identificador ``c("b7c1ac58","a9d87bce")''.
Para isso, atualizamos a tabela media_dat empregamos o seguinte commando que remove os dados identificados como
potenciais causantes do problema na distribuição normal.

```r
media_dat <- media_dat[!media_dat$UserID %in% c("b7c1ac58","a9d87bce"),]
```

Removidos os dados, efetuamos novamente o teste de distribuiçao normal ``shapiro_test()``.

```r
shapiro_test(group_by(media_dat, cenario), media)
```

<pre>
# A tibble: 2 x 4
  cenario        variable statistic       p
1 gamificado     media        0.890 0.00922
2 não gamificado media        0.979 0.864  
</pre>

O resultado indica que ainda os dados não apresentam normalidade, então devemos repetir o procedimento
novamente de efetuar novamente o método grafico ``car::qqPlot()``.
No entanto para simplificar o trabalho criamos uma função baseado no método bootstrap para identificar automáticamente
os dados que causam o problema no teste de distribuição normal.
A função está disponivel no arquivo <../projeto/common/identify_nonnormal.R>, o qual é carregado mediante a função ``source()``.

```r 
source('common/identify_nonnormal.R')
```

Para a execução da idenficação de dados que podem estar causando problema no teste de distribuição normal,
mediante a função ``identify_nonnormal()``, passamos os parâmetros:
- data: o primeiro parametro, que indica os dados a serem utilizado.
  Apenas passamos o subconjunto de dados que pertenecem ao cenário gamificado
- dv: o nome da columna que indica a variável de interesse a ser observada, neste caso é "media"
- wid: o nome da columna com os identificadores únicos dos dados - nesse casso é o identificado único dos usuário "UserID".

```r
(non_normal_ids <- identify_nonnormal(subset(media_dat, cenario == "gamificado"), "media", wid = "UserID"))
```
<pre>
[1] "ddc3f0f6" "56af68f5" "3362c235" "0ec7e6c2" "cba08983" "4d27a0e8" "0cacbb98" "4779490d"
</pre>

Finalmente, removemos da tabela ``media_dat`` os dados que causam problema na distribuição normal e efetuamos
o teste de normalidade efetuando a função ``shapiro_test()``

```r
media_dat <- media_dat[!media_dat$UserID %in% c("b7c1ac58","a9d87bce", non_normal_ids),]
(shapiro <- shapiro_test(group_by(media_dat, cenario), media))
```

<pre>
# A tibble: 2 x 4
  cenario        variable statistic      p
1 gamificado     media        0.905 0.0700
2 não gamificado media        0.979 0.864 
</pre>

O resultado indica que agora ambos grupos, gamificado e não gamificado apresentam distribuição normal.
Assim, podemos arquivar os dados empregados no arquivo ``media-data.csv`` e o teste shapiro no arquivo ``media-shapiro.csv``.

```r
write_csv(media_dat, 'report/h1-experiencia-fluxo/media-data.csv')
write_csv(shapiro, 'report/h1-experiencia-fluxo/media-shapiro.csv')
```

Como ultimo passo verificamos a homogeneidade dos dados na variação da variável dependente em cada grupo deve ser igual em cada grupo.
  Se está premissa não é satisfeita podemos executar o _Weltch t-test_, uma a variante do _Student t-test_


> (levene <- levene_test(media ~ cenario, data = media_dat))
# A tibble: 1 x 4
    df1   df2 statistic     p
  <int> <int>     <dbl> <dbl>
1     1    41     0.405 0.528
> write_csv(levene, 'report/h1-experiencia-fluxo/media-shapiro.csv')


> (tt <- t_test(media ~ cenario, data = media_dat))
# A tibble: 1 x 8
  .y.   group1     group2            n1    n2 statistic    df        p
* <chr> <chr>      <chr>          <int> <int>     <dbl> <dbl>    <dbl>
1 media gamificado não gamificado    18    25      10.7  33.6 2.60e-12
> (tt <- t_test(media ~ cenario, data = media_dat, alternative = "greater"))
# A tibble: 1 x 8
  .y.   group1     group2            n1    n2 statistic    df        p
* <chr> <chr>      <chr>          <int> <int>     <dbl> <dbl>    <dbl>
1 media gamificado não gamificado    18    25      10.7  33.6 1.30e-12
> add_significance(tt)
# A tibble: 1 x 9
  .y.   group1     group2            n1    n2 statistic    df        p p.signif
  <chr> <chr>      <chr>          <int> <int>     <dbl> <dbl>    <dbl> <chr>   
1 media gamificado não gamificado    18    25      10.7  33.6 1.30e-12 ****    
> (ez <- cohens_d(media ~ cenario, data = media_dat, var.equal = T))
# A tibble: 1 x 7
  .y.   group1     group2         effsize    n1    n2 magnitude
* <chr> <chr>      <chr>            <dbl> <int> <int> <ord>    
1 media gamificado não gamificado    3.37    18    25 large    
> (t_test <- add_significance(merge(tt, ez)))
    .y.     group1         group2 n1 n2 statistic       df               p  effsize magnitude p.signif
1 media gamificado não gamificado 18 25  10.65191 33.61316 0.0000000000013 3.367617     large     ****
> write_csv(t_test, 'report/h1-experiencia-fluxo/media-ttest.csv')
> ## ... criamos novamente a gráfica do boxplot para a média do fluxo (porque foram removidos dados)
> p <- plot_ly(data=media_dat, type = "box", boxpoints = "all", jitter = 0.3
+              , x=~cenario, y=~media, color=~cenario, text=~UserID)
> p <- layout(p, yaxis = list(title="média do fluxo"), showlegend = F)
> print(p)
Warning messages:
1: In RColorBrewer::brewer.pal(N, "Set2") :
  minimal value for n is 3, returning requested palette with 3 different levels

2: In RColorBrewer::brewer.pal(N, "Set2") :
  minimal value for n is 3, returning requested palette with 3 different levels

> ## ... criamos novamente a estatistica descritiva da média do fluxo
> (media_summary <- get_summary_stats(media_dat, media))
# A tibble: 1 x 13
  variable     n   min   max median    q1    q3   iqr   mad  mean    sd    se    ci
  <chr>    <dbl> <dbl> <dbl>  <dbl> <dbl> <dbl> <dbl> <dbl> <dbl> <dbl> <dbl> <dbl>
1 media       43  1.75  4.11   2.69  2.31  3.44  1.14 0.782  2.88 0.695 0.106 0.214
> 

#### Realização do teste estatístico

#### Escrevendo o relatório

### Scripts para os testes de hipóteses
