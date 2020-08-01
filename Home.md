# Análises Estatísca em R (Pesquisa com Gamiflow)

Seja bem-vindo ao tutorial de **análises estatistica** em R para pesquisas de gamificação na educação com o framework **Gamiflow**.
Prévio a seguir com o tutorial, recomendamos assistir o [material de apoio](material-de-apoio), para ter alguma familiaridade básica com R e análises estatística<sup>[[1](#references)]</sup>.

**Conteúdo**
* 1ra Etapa: Tratamento prévio dos dados
  * [Anonimização dos dados](01-Anonimização-dos-dados)
    * [Pré-requisitos: Tabelas com dados dos experimentos](01-Anonimização-dos-dados#pré-requisitos-tabelas-com-dados-dos-experimentos)
    * [Como é feita a anonimização de dados empregando o pacote digest](01-Anonimização-dos-dados#como-é-feita-a-anonimização-de-dados-empregando-o-pacote-digest)
      * [Passo 1: Definir a tabela anonimizada dos participantes](01-Anonimização-dos-dados#passo-1-definir-a-tabela-anonimizada-dos-participantes)
      * [Passo 2: Empregar a tabela anonimizada para remover dados sensíveis](01-Anonimização-dos-dados#passo-2-empregar-a-tabela-anonimizada-para-remover-dados-sensíveis)
    * [Scripts para a anonimização dos dados](01-Anonimização-dos-dados#scripts-para-a-anonimização-dos-dados)
  * [Identificação e remoção das respostas descuidadas](02-Identificação-e-remoção-das-respostas-descuidadas)
    * [Pré-requisitos: Tabelas com dados anonimizados dos experimentos](02-Identificação-e-remoção-das-respostas-descuidadas#pré-requisitos-tabelas-com-dados-anonimizados-dos-experimentos)
    * [Como é feita a identificação e remoção de respostas descuidadas empregando o pacote careless](02-Identificação-e-remoção-das-respostas-descuidadas#como-é-feita-a-identificação-e-remoção-de-respostas-descuidadas-empregando-o-pacote-careless)
      * [Método 1: Índice de sequencia repetida mais longa comum](02-Identificação-e-remoção-das-respostas-descuidadas#método-1-Índice-de-sequencia-repetida-mais-longa-comum)
      * [Método 2: Variabilidade da resposta intraindividual (VRI)](02-Identificação-e-remoção-das-respostas-descuidadas#método-2-variabilidade-da-resposta-intraindividual-vri)
    * [Scripts para identificação e remoção de respostas descuidadas](02-Identificação-e-remoção-das-respostas-descuidadas#scripts-para-identificação-e-remoção-de-respostas-descuidadas)
* 2da Etapa: Realizando dos testes de hipóteses para as médias
  * [Alternativa 1: Como é feito usando na app statistic.geiser.tech](03-Testes-de-hipóteses-para-as-médias-na-statistic.geiser.tech)
  * [Alternativa 2: Como é feito usando o pacote rstatix](04-Testes-de-hipóteses-para-as-médias-com-o-pacote-rstatix)
  
***

# Vídeos tutorial de apoio

* Como baixar o código do projeto para iniciar as Análises Estatíscas

  [![Watch the video](https://img.youtube.com/vi/Dcpdo4MW2g4/hqdefault.jpg)](https://www.youtube.com/embed/Dcpdo4MW2g4)

* Como executar o Shiny-Statistic usando o r-studio

  [![Watch the video](https://img.youtube.com/vi/5qjEO99wZuE/hqdefault.jpg)](https://www.youtube.com/embed/5qjEO99wZuE)

* Como subir seu projeto e iniciar as Análises Estatíscas no [https://rstudio.cloud/](https://rstudio.cloud/) <- alternativa ao rstudio desktop

  [![Watch the video](https://img.youtube.com/vi/smMmkKKXuLw/hqdefault.jpg)](https://www.youtube.com/embed/smMmkKKXuLw)


<sup>[1]</sup>: this value eis ddd

