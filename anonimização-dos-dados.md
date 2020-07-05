# Anonimização de dados

Está primeira etapa do análises estátisco é necessária para identificar e remover dados sensíveis da coleta de dados durante seu estudo empírico.
Por dados sensíveis, nos referimos aos dados indicados no art. 5º, inciso I, da "**Lei Geral de Proteção de Dados Pessoais**" (LGPD ou LGPDP), Lei nº 13.709/2018. Isso é dados que permitem a identificação pessoal dos participantes como email, nome e sobrenome que podem levar à identificação de uma pessoa. Esses dados devem ser considerados e tratados como dados sensíveis.

A anonimização de dados pode ser feita em R ou também em qualquer outro programa de planilha eletrônica (excel, spreadsheet).
Simplesmente preste atenção ao método e processo detalhado aqui em R.

## Pre-requisitos: Tabelas com dados dos experimentos 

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

### Tabela com as respostas da experiência do fluxo (survey-0-dfs.csv)

Baixar as respostas do questionario de predisposição ao fluxo (DFS) do site [https://flow.lyralemos.com.br/research/](https://flow.lyralemos.com.br/research/) - Site por meio do qual você coletou as respostas e mova o arquivo na pasta "raw-data" do projeto com o nome <../raw-data/survey-0-fss.csv>


  nome | nascimento | email | ... | atividade | `dimensao1` | `dimensao2` | ... |  `dimensao9` | `media` | `Q1` | `Q2` | ... | `Q36`  
  -----|------------|-------|-----|-----------|-------------|-------------|-----|--------------|---------|------|------|-----|------
  Sia Wainwright | 02-04-1999 | sia_wainwirght1992@gmail.com | ... | lição da última semana | 2.35 | 4.20 | ... | 1.33 | 4.23 | 2 | 4 | ... | 5 
  Jamila Weeks | 12-01-1995 | jamila2003@gmail.com | ... | lição da última semana | 4.25 | 3.35 | ... | 4.25 | 4.23 | 3 | 2 | ... | 3 
  Albert Silva | 31-03-1984 | albert.silva@hotmail.com | ... |  lição da última semana | 2.20 | 4.65 | ... | 4.25 | 2.25 | 3 | 3 | ... | 4 
  Ellie-May Cervantes | 02-04-1973 | eliane@yahoo.com | ... |  lição da última semana | 4.25 | 1.45 | ... | 1.35 | 2.45 | 2 | 4 | ... | 2 
  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... |  ... | ...


### Tabela com as respostas da experiência do fluxo (survey-0-qpj.csv)

Baixar as respostas do questionario de perfil de jogador (QPJ-Br) do seu repositório de [Google Forms](https://docs.google.com/forms/)
e copiar ele na pasta "raw-data" do projeto com o nome <../raw-data/survey-0-qpj.csv>

| Carimbo de data/hora | Nome completo | Turma | email | ... estar em vantagem em relação aos outros jogadores? | ... | ... quanto tempo você passa customizando seu personagem durante a criação dele? |
|----------------------|---------------|-------|-------|--------------------------------------------------------|-----|------------------------------|
|  6/16/20 9:25        | Sia Wainwright | Zats | sia_wainwirght1992@gmail.com | 1 | ... | Frequentemente |                                                                 
|  6/16/20 11:00       | Wiktoria Becker |Franklin | wilkit@example.com       | 5 | ... | Frequentemente |
|  6/16/20 13:56       | Ellie-May Cervantes | Zats | eliane@yahoo.com | 2 | ... | Pouquíssimo tempo |                                                              
|  6/16/20 13:23       | Albert Silva | Johnson | albert.silva@hotmail.com | 3 | ... | Não sei ao certo |  
| ... | ... | ... | ... | ... | ... | ... |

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
Para indicar as notas, você deve usar ponto "." como separador decimal.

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
Para indicar as notas, você deve usar ponto "." como separador decimal.

### Pacote digest e funções básicas de manipulação de dados (se você empregar o software R)

Para a anonimição dos dados empregando o R software, vamos utilizar o pacote `digest` e também os pacotes `readr` e `dplyr` que serão utilizados respetivamente para leitura de arquivos CVS e manipulação de tabelas _data.frame_

```r
wants <- c('digest', 'readr', 'dplyr')           # definir pacotes necessários
has <- wants %in% rownames(installed.packages()) # procurar pacote faltantes
if (any(!has)) install.packages(wants[!has])     # instalar pacote faltante

library(readr)      # carregar funçoes para leitura de arquivos CVS
library(digest)     # carregar funçoes para anonimizar dados
library(dplyr)      # carregar funçoes para manipular data.frames
```

## Como é feita a anonimização de dados empregando o pacote digest

Defina a tabela de participantes e sua distribuição entre cenários gamificados e não gamificados no 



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
