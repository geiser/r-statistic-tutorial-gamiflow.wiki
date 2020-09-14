
Pode executar as análises estatisticas diretamente no website [https://statistic.geiser.tech/](https://statistic.geiser.tech/)
(plataforma beta -  se não tiver boa conexão sugerimos executar no seu desktop/notebook)

Ou pode executar no seu desktop/notebook - pode seguindo as indicações

* Como baixar o código do projeto do rshiny-statistics statisticas para iniciar as análises estatíscas

  [![Watch the video](https://img.youtube.com/vi/Dcpdo4MW2g4/hqdefault.jpg)](https://www.youtube.com/embed/Dcpdo4MW2g4)

* Como executar o rshiny-statistic usando o r-studio

  [![Watch the video](https://img.youtube.com/vi/5qjEO99wZuE/hqdefault.jpg)](https://www.youtube.com/embed/5qjEO99wZuE)

* Como subir seu projeto e iniciar as análises estatíscas no [https://rstudio.cloud/](https://rstudio.cloud/) <- alternativa ao rstudio desktop

  [![Watch the video](https://img.youtube.com/vi/smMmkKKXuLw/hqdefault.jpg)](https://www.youtube.com/embed/smMmkKKXuLw)

* Mini-tutorial de análises estatístico de testes de hipóteses em rshiny-statistics

  [![Watch the video](https://img.youtube.com/vi/DEn4n4XeRx0/hqdefault.jpg)](https://www.youtube.com/embed/DEn4n4XeRx0)

  [![Watch the video](https://img.youtube.com/vi/Joi_k_NmWvM/hqdefault.jpg)](https://www.youtube.com/embed/Joi_k_NmWvM)

* Execução de teste t de amostras independentes em rshiny-statistics  (independent two-sample t-test) 

  [![Watch the video](https://img.youtube.com/vi/zzGPqNTpu70/hqdefault.jpg)](https://www.youtube.com/embed/zzGPqNTpu70)

* Execução de teste t de amostras emparelhadas em rshiny-statistics (paired two-sample t-test) 

  [![Watch the video](https://img.youtube.com/vi/SlZIFdrQr9o/hqdefault.jpg)](https://www.youtube.com/embed/SlZIFdrQr9o)

* Execução de teste ANCOVA em rshiny-statistics

  [![Watch the video](https://img.youtube.com/vi/kSDY78TxsLc/hqdefault.jpg)](https://www.youtube.com/embed/kSDY78TxsLc)

* Execução de teste ANOVA fatorial (factorial ANOVA) em rshiny-statistics (one-way ANOVA, two-way ANOVA and three-way ANOVA) 

  [![Watch the video](https://img.youtube.com/vi/MRhdolkQWdM/hqdefault.jpg)](https://www.youtube.com/embed/MRhdolkQWdM)

* Execução de teste ANOVA com medidas repetidas (repeated/mixed ANOVA) - one-way ANOVA, two-way ANOVA and three-way mixed ANOVA

  [![Watch the video](https://img.youtube.com/vi//hqdefault.jpg)](https://www.youtube.com/embed/)


## Teste de hipóteses em referência na experiência de engajamento

### Teste de hipótese H1

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa na experiência de fluxo dos participantes nos “cenários de aprendizagem com diferentes designs gamificados” (grupos de tratamentos) e nos “cenários sem gamificação” (grupo controle)
* **Hipótese Alternativa (H<sub>alt</sub>)**: Há diferença significativa na experiência de fluxo dos participantes nos “cenários de aprendizagem com diferentes designs gamificados” (grupos de tratamentos) e nos “cenários sem gamificação” (grupo controle)

Dados necessários: Tabela anonimizada da experiência de fluxo (FSS) (exemplo no arquivo <../data/fss.csv>) 

| UserID | `cenario` | `media` | `dimensao1` | ... |  `dimensao9` |  
|--------|---------|---------|-------------|-----|--------------|
| 7b3f904c | gamificado | 1.25 | 4.20 | ... | 4.23 | 
| c0ec43e5 | não gamificado | 2.45 | 3.45 | ... | 1.23 | 
| 8d9eca7e | gamificado | 4.20 | 2.65 | ... | 2.25 | 
| 500813fb | não gamificado | 3.75 | 1.55 | ... | 2.45 |
|  ... |  ... |  ... |  ... |  ... |  ... | 

[Para valores númericos decimais nas dimensões/componentes da experiência de fluxo, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante
  * Os valores da coluna `media` apresentam a média da experiência de fluxo
  * Os valores das colunas `dimensao1` até `dimensao9` representam respetivamente:
    * A experiência na perceção do _balanço de desafio/habilidade_ na atividade de interesse como `dimensao1`
    * A experiência na perceção da _fusão ação e atenção_ na atividade de interesse como `dimensao2`
    * A experiência na perceção dos _objetivos claros_ na atividade de interesse como `dimensao3`
    * A experiência na perceção do _feedback_ como `dimensao4`
    * A experiência na perceção da _concentração_ na atividade de interesse como `dimensao5`
    * A experiência na perceção do _controle_ na atividade de interesse como `dimensao6`
    * A experiência na perceção da _perda autoconsciência_ na atividade de interesse como `dimensao7`
    * A experiência na perceção da _transformação do tempo_ na atividade de interesse como `dimensao8`
    * A experiência na perceção da _experiência autotélica_ na atividade de interesse como `dimensao9`

Recomendações:
* [Efetuar o teste t (t-test)](Estatistica-do-Teste-t-(T-test)) se somente se tem dois cenários (e.g. gamificado vs não gamificado)
* [Efetuar one-way ANOVA (factorial)](Estatística-do-teste-ANOVA) se há mais de dos cenários (e.g. gamificado 1 vs gamificado 2 vs não gamificado)

### Teste de hipótese H2

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa na experiência de fluxo para participantes com diferentes perfis de jogador nos “cenários de aprendizagem com diferentes design gamificados” (grupos de tratamentos) e no “cenário sem gamificação” (grupo controle)
* **Hipótese Alternativa (H<sub>alt</sub>)**: Há diferença significativa na experiência de fluxo dos participantes com diferentes perfis de jogador  nos “cenários de aprendizagem com diferentes designs gamificados” (grupos de tratamentos) e nos “cenários sem gamificação” (grupo controle)

Dados necessários: Tabela anonimizada de perfis de jogador (QPJ-Br) e da experiência de fluxo (FSS) (exemplo no arquivo <../data/qpj-fss.csv>) 

 | UserID | `cenario` | `realizacao` | `social` | `imersao` | `media` | `dimensao1` | ... |  `dimensao9` |  
 |--------|-----------|--------------|----------|-----------|---------|-------------|-----|--------------|
 | 7b3f904c | gamificado | 1.25 | 4.20 | 2.34 | 2.26 | 2.35 | ... | 3.35 | 
 | c0ec43e5 | não gamificado | 2.35 | 3.20 | 1.34 | 1.23 | 2.35 | ... | 1.25 |  
 | 8d9eca7e | gamificado | 1.45 | 1.20 | 1.34 | 1.23 | 4.55 | ... | 3.75 | 
 | 500813fb | não gamificado | 2.25 | 3.20 | 1.34 | 4.33 | 2.25 | ... | 2.53 | 
 |  ... |  ...  | ... | ... | ... | ... | ... | ... | ... | 

[Para valores númericos decimais nas dimensões/componentes da experiência de fluxo, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante
  * Os valores da coluna `realizacao` apresentam a média da preferência de cada participante pelo componentes de _realização_,
    média dos valores nos itens: `ItemAcom0`, `ItemAcom3`, `ItemAcom5`, `ItemAcom6`, `ItemAcom8`, `ItemAcom9` e `ItemAAva2` no questionario QPJ-Br 
    <pre>realizacao = (ItemAcom0+ItemAcom3+ItemAcom5+ItemAcom6+ItemAcom8+ItemAcom9+ItemAAva2)/7</pre>
  * Os valores da coluna `social` apresentam a média da preferência de cada participante pelo componentes de _imersão_,
    média dos valores nos itens: `ItemSrel0`, `ItemSrel1`, `ItemSrel9`, `ItemSsoc7`, `ItemSsoc8`, `ItemSsoc9` e `ItemStra2`  no questionario QPJ-Br
    <pre>social = (ItemSrel0+ItemSrel1+ItemSrel9+ItemSsoc7+ItemSsoc8+ItemSsoc9+ItemStra2)/7</pre>
  * Os valores da coluna `imersao` apresentam a média da preferência de cada participante pelo componentes de _socialização_,
    média dos valores nos itens: `ItemIcus0`, `ItemIcus1`, `ItemIcus3`, `ItemIcus9` e `ItemIrol8`  no questionario QPJ-Br
    <pre>imersao= (ItemIcus0+ItemIcus1+ItemIcus3+ItemIcus9+ItemIrol8)/5</pre>
  * Os valores da coluna `media` representam a média da experiência de fluxo
  * Os valores das colunas `dimensao1` até `dimensao9` representam respetivamente:
    * A experiência na perceção do _balanço de desafio/habilidade_ na atividade de interesse como `dimensao1`
    * A experiência na perceção da _fusão ação e atenção_ na atividade de interesse como `dimensao2`
    * A experiência na perceção dos _objetivos claros_ na atividade de interesse como `dimensao3`
    * A experiência na perceção do _feedback_ como `dimensao4`
    * A experiência na perceção da _concentração_ na atividade de interesse como `dimensao5`
    * A experiência na perceção do _controle_ na atividade de interesse como `dimensao6`
    * A experiência na perceção da _perda autoconsciência_ na atividade de interesse como `dimensao7`
    * A experiência na perceção da _transformação do tempo_ na atividade de interesse como `dimensao8`
    * A experiência na perceção da _experiência autotélica_ na atividade de interesse como `dimensao9`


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

Recomendações:
* [Efetuar ANCOVA](Estatística-do-Teste-ANCOVA) empregando:
  * Variáveis independentes entre sujeitos: `cenario`
  * Covariância: `realizacao` ou `social` ou `imersao`
  * Variável dependentes: `media`, `dimensao1`, `dimensao2`, ... ,  `dimensao9`
* Se não há linearidade entre as covariâças, [Efetuar two-way ANOVA (factorial)](Estatística-do-teste-ANOVA) empregando
  * Variáveis independentes entre sujeitos: `cenario` e (`realizacao` ou `social` ou `imersao`)
  * Variável dependentes: `media`, `dimensao1`, `dimensao2`, ... ,  `dimensao9`

### Teste de hipótese H3

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa na experiência de fluxo para participantes com diferentes níveis de predisposição nos “cenários de aprendizagem com diferentes design gamificados” (grupo de tratamentos) e no “cenário sem gamificação” (grupo controle)
* **Hipótese Alternativa (H<sub>alt</sub>)**: Há diferença significativa na experiência de fluxo para participantes com diferentes níveis de predisposição nos “cenários de aprendizagem com diferentes designs gamificados” (grupos de tratamentos) e nos “cenários sem gamificação” (grupo controle)

Dados necessários: Tabela anonimizada da predisposição na experiência de fluxo (DFS) e experiência de fluxo (FSS) (exemplo no arquivo <../data/dfs-fss.csv>) 

 | UserID | `cenario` | `media.dfs` | `dimensao1.dfs` | ... |  `dimensao9.dfs` | `media.fss` | `dimensao1.fss` | ... |  `dimensao9.fss` |  
 |--------|-----------|-------------|-----------------|-----|------------------|-------------|-----------------|-----|------------------|
 | 7b3f904c | gamificado | 4.25 | 4.20 | ... | 2.34 | 2.26 | 2.35 | ... | 3.35 | 
 | c0ec43e5 | não gamificado | 4.55 | 2.20 | ... | 1.34 | 1.34 | 2.25 | ... | 2.15 |  
 | 8d9eca7e | gamificado | 3.65 | 1.20 | ... | 1.34 | 1.23 | 2.33 | ... | 2.45 | 
 | 500813fb | não gamificado | 4.35 | 2.20 | ... | 1.34 | 1.23 | 2.45 | ... | 1.65 |
 |  ... |  ...  | ... | ... | ... | ... | ... | ... | ... | ... | 

[Para valores númericos decimais nas dimensões/componentes da experiência de fluxo, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante
  * Os valores da coluna `media.dfs` representam a média da predisposição da experiência de fluxo
  * Os valores das colunas `dimensao1.dfs` até `dimensao9.dfs` representam respetivamente:
    * A predisposição na perceção do _balanço de desafio/habilidade_ na atividade de interesse como `dimensao1.dfs`
    * A predisposição na perceção da _fusão ação e atenção_ na atividade de interesse como `dimensao2.dfs`
    * A predisposição na perceção dos _objetivos claros_ na atividade de interesse como `dimensao3.dfs`
    * A predisposição na perceção do _feedback_ como `dimensao4.dfs`
    * A predisposição na perceção da _concentração_ na atividade de interesse como `dimensao5.dfs`
    * A predisposição na perceção do _controle_ na atividade de interesse como `dimensao6.dfs`
    * A predisposição na perceção da _perda autoconsciência_ na atividade de interesse como `dimensao7.dfs`
    * A predisposição na perceção da _transformação do tempo_ na atividade de interesse como `dimensao8.dfs`
    * A predisposição na perceção da _experiência autotélica_ na atividade de interesse como `dimensao9.dfs`
  * Os valores da coluna `media.fss` representam a média da experiência de fluxo
  * Os valores das colunas `dimensao1.fss` até `dimensao9.fss` representam respetivamente:
    * A experiência na perceção do _balanço de desafio/habilidade_ na atividade de interesse como `dimensao1.fss`
    * A experiência na perceção da _fusão ação e atenção_ na atividade de interesse como `dimensao2.fss`
    * A experiência na perceção dos _objetivos claros_ na atividade de interesse como `dimensao3.fss`
    * A experiência na perceção do _feedback_ como `dimensao4.fss`
    * A experiência na perceção da _concentração_ na atividade de interesse como `dimensao5.fss`
    * A experiência na perceção do _controle_ na atividade de interesse como `dimensao6.fss`
    * A experiência na perceção da _perda autoconsciência_ na atividade de interesse como `dimensao7.fss`
    * A experiência na perceção da _transformação do tempo_ na atividade de interesse como `dimensao8.fss`
    * A experiência na perceção da _experiência autotélica_ na atividade de interesse como `dimensao9.fss`

Recomendações:
* [Efetuar ANCOVA](Estatística-do-Teste-ANCOVA) empregando:
  * Variáveis independentes entre sujeitos: `cenario`
  * Covariância: `media.dfs` ou `dimensao1.dfs` ou `dimensao2.dfs` ou ... ou  `dimensao9.dfs`
  * Variável dependentes: `media.fss`, `dimensao1.fss`, `dimensao2.fss`, ... ,  `dimensao9.fss`
* Se não há linearidade entre as covariânças, [Efetuar two-way ANOVA (factorial)](Estatística-do-teste-ANOVA) empregando
  * Variáveis independentes entre sujeitos: `cenario` e (`media.dfs` ou `dimensao1.dfs` ou `dimensao2.dfs` ou ... ou  `dimensao9.dfs`)
  * Variável dependentes: `media.fss`, `dimensao1.fss`, `dimensao2.fss`, ... ,  `dimensao9.fss`

### Teste de hipótese H4

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa na experiência de fluxo para participantes com diferentes níveis de predisposição e diferentes perfis de jogador nos “cenários de aprendizagem com diferentes design gamificados” (grupos de tratamento) e no “cenário sem gamificação” (grupo controle).
* **Hipótese Alternativa (H<sub>atl</sub>)**: Há diferença significativa na experiência de fluxo para participantes com diferentes níveis de predisposição e diferentes perfis de jogador nos “cenários de aprendizagem com diferentes design gamificados” (grupos de tratamento) e no “cenário sem gamificação” (grupo controle).

Dados necessários: Tabela anonimizada de perfis de jogador (QPJ-Br), da predisposição na experiência de fluxo (DFS) e experiência de fluxo (FSS) (exemplo no arquivo <../data/qpj-dfs-fss.csv>) 

 | UserID | `cenario` | `realizacao` | `social` | `imersao` | `dfs.media` | `dfs.dimensao1` | ... |  `dfs.dimensao9` | `fss.media` | `fss.dimensao1` | ... |  `fss.dimensao9`|  
 |--------|-----------|--------------|----------|-----------|-------------|-----------------|-----|------------------|-------------|------------------|------|------------------|
 | 7b3f904c | gamificado | 4.25 | 4.20 | 2.35 | 3.45 | 2.25 | ... | 1.34 | 2.26 | 2.35 | ... | 3.35 | 
 | c0ec43e5 | não gamificado | 4.25 | 4.20 | 2.35 | 3.45 | 2.25 | ... | 1.34 | 2.26 | 2.35 | ... | 3.35 |  
 | 8d9eca7e | gamificado | 4.25 | 4.20 | 2.35 | 3.45 | 2.25 | ... | 1.34 | 2.26 | 2.35 | ... | 3.35 |
 | 500813fb | não gamificado | 4.25 | 4.20 | 2.35 | 3.45 | 2.25 | ... | 1.34 | 2.26 | 2.35 | ... | 3.35 |
 |  ... |  ...  | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | 

[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante
  * Os valores da coluna `realizacao` apresentam a média da preferência de cada participante pelo componentes de _realização_,
    média dos valores nos itens: `ItemAcom0`, `ItemAcom3`, `ItemAcom5`, `ItemAcom6`, `ItemAcom8`, `ItemAcom9` e `ItemAAva2` no questionario QPJ-Br 
    <pre>realizacao = (ItemAcom0+ItemAcom3+ItemAcom5+ItemAcom6+ItemAcom8+ItemAcom9+ItemAAva2)/7</pre>
  * Os valores da coluna `social` apresentam a média da preferência de cada participante pelo componentes de _imersão_,
    média dos valores nos itens: `ItemSrel0`, `ItemSrel1`, `ItemSrel9`, `ItemSsoc7`, `ItemSsoc8`, `ItemSsoc9` e `ItemStra2`  no questionario QPJ-Br
    <pre>social = (ItemSrel0+ItemSrel1+ItemSrel9+ItemSsoc7+ItemSsoc8+ItemSsoc9+ItemStra2)/7</pre>
  * Os valores da coluna `imersao` apresentam a média da preferência de cada participante pelo componentes de _socialização_,
    média dos valores nos itens: `ItemIcus0`, `ItemIcus1`, `ItemIcus3`, `ItemIcus9` e `ItemIrol8`  no questionario QPJ-Br
    <pre>imersao= (ItemIcus0+ItemIcus1+ItemIcus3+ItemIcus9+ItemIrol8)/5</pre>
  * Os valores da coluna `dfs.media` representam a média da predisposição da experiência de fluxo
  * Os valores das colunas `dfs.dimensao1` até `dfs.dimensao9` representam respetivamente:
    * A predisposição na perceção do _balanço de desafio/habilidade_ na atividade de interesse como `dfs.dimensao1`
    * A predisposição na perceção da _fusão ação e atenção_ na atividade de interesse como `dfs.dimensao2`
    * A predisposição na perceção dos _objetivos claros_ na atividade de interesse como `dfs.dimensao3`
    * A predisposição na perceção do _feedback_ como `dfs.dimensao4`
    * A predisposição na perceção da _concentração_ na atividade de interesse como `dfs.dimensao5`
    * A predisposição na perceção do _controle_ na atividade de interesse como `dfs.dimensao6`
    * A predisposição na perceção da _perda autoconsciência_ na atividade de interesse como `dfs.dimensao7`
    * A predisposição na perceção da _transformação do tempo_ na atividade de interesse como `dfs.dimensao8`
    * A predisposição na perceção da _experiência autotélica_ na atividade de interesse como `dfs.dimensao9`
  * Os valores da coluna `fss.media` representam a média da experiência de fluxo
  * Os valores das colunas `fss.dimensao1` até `fss.dimensao9` representam respetivamente:
    * A experiência na perceção do _balanço de desafio/habilidade_ na atividade de interesse como `fss.dimensao1`
    * A experiência na perceção da _fusão ação e atenção_ na atividade de interesse como `fss.dimensao2`
    * A experiência na perceção dos _objetivos claros_ na atividade de interesse como `fss.dimensao3`
    * A experiência na perceção do _feedback_ como `fss.dimensao4`
    * A experiência na perceção da _concentração_ na atividade de interesse como `fss.dimensao5`
    * A experiência na perceção do _controle_ na atividade de interesse como `fss.dimensao6`
    * A experiência na perceção da _perda autoconsciência_ na atividade de interesse como `fss.dimensao7`
    * A experiência na perceção da _transformação do tempo_ na atividade de interesse como `fss.dimensao8`
    * A experiência na perceção da _experiência autotélica_ na atividade de interesse como `fss.dimensao9`


Os valores seguintes apresentam a correspondencia de etiquetas atribuidos para cada item da coluna do questionario QPJ-Br
  * `ItemAcom0` para a questão `qual é a importância de estar em vantagem em relação aos outros jogadores?`
  * `ItemAcom3` para a questão `qual é a importância de observar seu desempenho em relação a outros jogadores?`
  * `ItemAcom5` para a questão `qual é a importância de derrotar outros jogadores?`
  * `ItemAcom6` para a questão `com que frequência tenta provocar ou irritar de propósito outros jogadores?`
  * `ItemAcom8` para a questão `você gosta de fazer coisas que incomodam outros jogadores?`
  * `ItemAcom9` para a questão `qual é a importância de competir com outros jogadores?` n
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


Recomendações:
* [Efetuar ANCOVA](Estatística-do-Teste-ANCOVA) empregando:
  * Variáveis independentes entre sujeitos: `cenario` e (`realizacao` ou `social` ou `imersao`)
  * Covariância: `media.dfs` ou `dimensao1.dfs` ou `dimensao2.dfs` ou ... ou  `dimensao9.dfs`
  * Variável dependentes: `media.fss`, `dimensao1.fss`, `dimensao2.fss`, ... ,  `dimensao9.fss`
* Se não há linearidade entre as covariânças, [Efetuar three-way ANOVA (factorial)](Estatística-do-teste-ANOVA) empregando
  * Variáveis independentes entre sujeitos: `cenario` e (`realizacao` ou `social` ou `imersao`) e (`media.dfs` ou `dimensao1.dfs` ou `dimensao2.dfs` ou ... ou  `dimensao9.dfs`)
  * Variável dependentes: `media.fss`, `dimensao1.fss`, `dimensao2.fss`, ... ,  `dimensao9.fss`


## Teste de hipóteses em referência ao engajamento

### Teste de hipótese H5

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa no engajamento dos participantes nos “cenários de aprendizagem com diferentes designs gamificados” (grupos de tratamentos)  e no “cenários sem gamificação” (grupo controle)
* **Hipótese Alternativa (H<sub>alt</sub>)**: Há diferença significativa no engajamento dos participantes nos “cenários de aprendizagem com diferentes designs gamificados” (grupos de tratamentos)  e no “cenários sem gamificação” (grupo controle)

Dados necessários: Tabela anonimizada do engajamento (exemplo no arquivo <../data/engagement.csv>) 

 | UserID | `cenario` | `pontos` | `tempo.permanencia` | `tentativas` | `submissões` | ... |  `escolhas` |  
 |--------|-----------|----------|---------------------|--------------|--------------|-----|-------------|
 | 7b3f904c | gamificado | 100 | 4200 | 234 | 226 | ... | 335 | 
 | c0ec43e5 | não gamificado | 235 | 3200 | 134 | 123 | ... | 125 |  
 | 8d9eca7e | gamificado | 145 | 1200 | 134 | 155 | ... | 375 | 
 | 500813fb | não gamificado | 225 | 3200 | 147 | 233 | ... | 253 | 
 | ... | ... | ... | ... | ... | ... | ... | ... |

[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante
  * Os valores das colunas `pontos`, `tempo.permanencia`, `tentativas`, `submissões` e `escolhas` correspondem com medidas comportamentais
    indiretas de engajamento coletadas no experimento (pense em medidas relacionadas com atenção, esforço, persitência e estratégia).

Recomendações:
* [Efetuar o teste t (t-test)](Estatistica-do-Teste-t-(T-test)) se somente se tem dois cenários (e.g. gamificado vs não gamificado)
* [Efetuar one-way ANOVA (factorial)](Estatística-do-teste-ANOVA) se há mais de dos cenários (e.g. gamificado 1 vs gamificado 2 vs não gamificado)


### Teste de hipótese H6

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa no engajamento dos participantes com diferentes perfis de jogador nos “cenários de aprendizagem com diferentes design gamificados” (grupos de tratamentos) e no “cenário sem gamificação” (grupo controle)
* **Hipótese Alternativa (H<sub>alt</sub>)**: Há diferença significativa no engajamento dos participantes com diferentes perfis de jogador nos “cenários de aprendizagem com diferentes design gamificados” (grupos de tratamentos) e no “cenário sem gamificação” (grupo controle)

Dados necessários: Tabela anonimizada de perfis de jogador (QPJ-Br) e do engajamento (exemplo no arquivo <../data/qpj-engagement.csv>) 

 | UserID | `cenario` | `realizacao` | `social` | `imersao` | `pontos` | `tempo.permanencia` | `tentativas` | `submissões` | ... |  `escolhas` |  
 |--------|-----------|--------------|----------|-----------|----------|---------------------|--------------|--------------|-----|-------------|
 | 7b3f904c | gamificado | 2.34 | 1.25 | 4.38 | 100 | 4200 | 234 | 226 | ... | 335 | 
 | c0ec43e5 | não gamificado | 2.30 | 5.65 | 4.33 | 235 | 3200 | 134 | 123 | ... | 125 |  
 | 8d9eca7e | gamificado | 1.23 | 3.56 | 4.53 | 145 | 1200 | 134 | 155 | ... | 375 | 
 | 500813fb | não gamificado | 1.33 | 2.66 | 2.45 | 225 | 3200 | 147 | 233 | ... | 253 | 
 | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante.
  * Os valores da coluna `realizacao` apresentam a média da preferência de cada participante pelo componentes de _realização_,
    média dos valores nos itens: `ItemAcom0`, `ItemAcom3`, `ItemAcom5`, `ItemAcom6`, `ItemAcom8`, `ItemAcom9` e `ItemAAva2` no questionario QPJ-Br 
    <pre>realizacao = (ItemAcom0+ItemAcom3+ItemAcom5+ItemAcom6+ItemAcom8+ItemAcom9+ItemAAva2)/7</pre>
  * Os valores da coluna `social` apresentam a média da preferência de cada participante pelo componentes de _imersão_,
    média dos valores nos itens: `ItemSrel0`, `ItemSrel1`, `ItemSrel9`, `ItemSsoc7`, `ItemSsoc8`, `ItemSsoc9` e `ItemStra2`  no questionario QPJ-Br
    <pre>social = (ItemSrel0+ItemSrel1+ItemSrel9+ItemSsoc7+ItemSsoc8+ItemSsoc9+ItemStra2)/7</pre>
  * Os valores da coluna `imersao` apresentam a média da preferência de cada participante pelo componentes de _socialização_,
    média dos valores nos itens: `ItemIcus0`, `ItemIcus1`, `ItemIcus3`, `ItemIcus9` e `ItemIrol8`  no questionario QPJ-Br
    <pre>imersao= (ItemIcus0+ItemIcus1+ItemIcus3+ItemIcus9+ItemIrol8)/5</pre>
  * Os valores das colunas `pontos`, `tempo.permanencia`, `tentativas`, `submissões` e `escolhas` correspondem com medidas comportamentais
    indiretas de engajamento coletadas no experimento (pense em medidas relacionadas com atenção, esforço, persitência e estratégia).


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

Recomendações:
* [Efetuar ANCOVA](Estatística-do-Teste-ANCOVA) empregando:
  * Variáveis independentes entre sujeitos: `cenario`
  * Covariância: `realizacao` ou `social` ou `imersao`
  * Variável dependentes: `pontos`, `tempo.permanencia`, `tentativas`, `submissões`, ... ,  `escolhas`
* Se não há linearidade entre as covariânças, [Efetuar two-way ANOVA (factorial)](Estatística-do-teste-ANOVA) empregando
  * Variáveis independentes entre sujeitos: `cenario` e (`realizacao` ou `social` ou `imersao`)
  * Variável dependentes: `pontos`, `tempo.permanencia`, `tentativas`, `submissões`, ... ,  `escolhas`

### Teste de hipótese H7

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa no engajamento dos participantes com diferentes níveis de predisposição nos “cenários de aprendizagem com diferentes design gamificados” (grupo de tratamentos) e no “cenário sem gamificação” (grupo controle)
* **Hipótese Alternativa (H<sub>alt</sub>)**: Há diferença significativa no engajamento dos participantes com diferentes níveis de predisposição nos “cenários de aprendizagem com diferentes design gamificados” (grupo de tratamentos) e no “cenário sem gamificação” (grupo controle)

Dados necessários: Tabela anonimizada de predisposição da experiência de fluxo (DFS) e engajamento (exemplo no arquivo <../data/dfs-engagement.csv>) 

 | UserID | `cenario` | `media` | `dimensao1` | ... |  `dimensao9` | `pontos` | `tempo.permanencia` | `tentativas` | `submissões` | ... |  `escolhas` | 
 |--------|-----------|---------|-------------|-----|--------------|----------|---------------------|--------------|--------------|-----|-------------|
 | 7b3f904c | gamificado | 2.34 | 1.25 | ... | 4.38 | 100 | 4200 | 234 | 226 | ... | 335 | 
 | c0ec43e5 | não gamificado | 4.54 | 1.55 | ... | 2.33 | 130 | 5260 | 214 | 226 | ... | 435 |   
 | 8d9eca7e | gamificado | 3.34 | 2.25 | ... | 2.46 | 200 | 5630 | 234 | 287 | ... | 352 |  
 | 500813fb | não gamificado | 4.33 | 1.20 | ... | 3.38 | 150 | 4225 | 234 | 246 | ... | 305 |  
 | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | 

[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics) 
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante.
  * Os valores da coluna `media` representam a média da predisposição da experiência de fluxo
  * Os valores das colunas `dimensao1` até `dimensao9` representam respetivamente:
    * A predisposição na perceção do _balanço de desafio/habilidade_ na atividade de interesse como `dimensao1`
    * A predisposição na perceção da _fusão ação e atenção_ na atividade de interesse como `dimensao2`
    * A predisposição na perceção dos _objetivos claros_ na atividade de interesse como `dimensao3`
    * A predisposição na perceção do _feedback_ como `dimensao4`
    * A predisposição na perceção da _concentração_ na atividade de interesse como `dimensao5`
    * A predisposição na perceção do _controle_ na atividade de interesse como `dimensao6`
    * A predisposição na perceção da _perda autoconsciência_ na atividade de interesse como `dimensao7`
    * A predisposição na perceção da _transformação do tempo_ na atividade de interesse como `dimensao8`
    * A predisposição na perceção da _experiência autotélica_ na atividade de interesse como `dimensao9`
  * Os valores das colunas `pontos`, `tempo.permanencia`, `tentativas`, `submissões` e `escolhas` correspondem com medidas comportamentais
    indiretas de engajamento coletadas no experimento (pense em medidas relacionadas com atenção, esforço, persitência e estratégia).

Recomendações:
* [Efetuar ANCOVA](Estatística-do-Teste-ANCOVA) empregando:
  * Variáveis independentes entre sujeitos: `cenario`
  * Covariância: `media` ou `dimensao1` ou `dimensao2` ou ... ou  `dimensao9`
  * Variável dependentes: `pontos`, `tempo.permanencia`, `tentativas`, `submissões`, ... ,  `escolhas`
* Se não há linearidade entre as covariânças, [Efetuar two-way ANOVA (factorial)](Estatística-do-teste-ANOVA) empregando
  * Variáveis independentes entre sujeitos: `cenario` e (`media` ou `dimensao1` ou `dimensao2` ou ... ou  `dimensao9`)
  * Variável dependentes: `pontos`, `tempo.permanencia`, `tentativas`, `submissões`, ... ,  `escolhas`


### Teste de hipótese H8

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa no engajamento para participantes com diferentes níveis de predisposição e diferentes perfis de jogador nos “cenários de aprendizagem com diferentes design gamificados” (grupos de tratamento) e no “cenário sem gamificação” (grupo controle).
* **Hipótese Alternativa (H<sub>alt</sub>)**: Há diferença significativa no engajamento para participantes com diferentes níveis de predisposição e diferentes perfis de jogador nos “cenários de aprendizagem com diferentes design gamificados” (grupos de tratamento) e no “cenário sem gamificação” (grupo controle).

Dados necessários: Tabela anonimizada de perfis de jogador (QPJ-Br), da predisposição na experiência de fluxo (DFS) e engajamento (exemplo no arquivo <../data/qpj-dfs-engajamento.csv>) 

 | UserID | `cenario` | `realizacao` | `social` | `imersao` | `media` | `dimensao1` | ... | `dimensao9` | `pontos` | `tempo.permanencia` | `tentativas` | `submissões` | ... |  `escolhas` |   
 |--------|-----------|--------------|----------|-----------|---------|-------------|-----|-------------|----------|---------------------|--------------|------------|-----|-------------|
 | 7b3f904c | gamificado | 4.25 | 4.20 | 2.35 | 3.45 | 2.25 | ... | 1.34 | 100 | 4200 | 234 | 226 | ... | 335 |   
 | c0ec43e5 | não gamificado | 2.33 | 1.23 | 1.55 | 3.45 | 1.33 | ... | 2.34 | 130 | 5260 | 214 | 226 | ... | 435 |     
 | 8d9eca7e | gamificado | 3.45 | 2.20 | 3.34 | 3.45 | 2.25 | ... | 3.35 | 200 | 5630 | 234 | 287 | ... | 352 |  
 | 500813fb | não gamificado | 4.54 | 4.22 | 2.35 | 4.75 | 1.25 | ... | 4.34 |  150 | 4225 | 234 | 246 | ... | 305 |
 |  ... |  ...  | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics) 
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante
  * Os valores da coluna `realizacao` apresentam a média da preferência de cada participante pelo componentes de _realização_,
    média dos valores nos itens: `ItemAcom0`, `ItemAcom3`, `ItemAcom5`, `ItemAcom6`, `ItemAcom8`, `ItemAcom9` e `ItemAAva2` no questionario QPJ-Br 
    <pre>realizacao = (ItemAcom0+ItemAcom3+ItemAcom5+ItemAcom6+ItemAcom8+ItemAcom9+ItemAAva2)/7</pre>
  * Os valores da coluna `social` apresentam a média da preferência de cada participante pelo componentes de _imersão_,
    média dos valores nos itens: `ItemSrel0`, `ItemSrel1`, `ItemSrel9`, `ItemSsoc7`, `ItemSsoc8`, `ItemSsoc9` e `ItemStra2`  no questionario QPJ-Br
    <pre>social = (ItemSrel0+ItemSrel1+ItemSrel9+ItemSsoc7+ItemSsoc8+ItemSsoc9+ItemStra2)/7</pre>
  * Os valores da coluna `imersao` apresentam a média da preferência de cada participante pelo componentes de _socialização_,
    média dos valores nos itens: `ItemIcus0`, `ItemIcus1`, `ItemIcus3`, `ItemIcus9` e `ItemIrol8`  no questionario QPJ-Br
    <pre>imersao = (ItemIcus0+ItemIcus1+ItemIcus3+ItemIcus9+ItemIrol8)/5</pre>
  * Os valores da coluna `dfs.media` representam a média da predisposição da experiência de fluxo
  * Os valores das colunas `dfs.dimensao1` até `dfs.dimensao9` representam respetivamente:
    * A predisposição na perceção do _balanço de desafio/habilidade_ na atividade de interesse como `dfs.dimensao1`
    * A predisposição na perceção da _fusão ação e atenção_ na atividade de interesse como `dfs.dimensao2`
    * A predisposição na perceção dos _objetivos claros_ na atividade de interesse como `dfs.dimensao3`
    * A predisposição na perceção do _feedback_ como `dfs.dimensao4`
    * A predisposição na perceção da _concentração_ na atividade de interesse como `dfs.dimensao5`
    * A predisposição na perceção do _controle_ na atividade de interesse como `dfs.dimensao6`
    * A predisposição na perceção da _perda autoconsciência_ na atividade de interesse como `dfs.dimensao7`
    * A predisposição na perceção da _transformação do tempo_ na atividade de interesse como `dfs.dimensao8`
    * A predisposição na perceção da _experiência autotélica_ na atividade de interesse como `dfs.dimensao9`
  * Os valores das colunas `pontos`, `tempo.permanencia`, `tentativas`, `submissões` e `escolhas` correspondem com medidas comportamentais
    indiretas de engajamento coletadas no experimento (pense em medidas relacionadas com atenção, esforço, persitência e estratégia).

Recomendações:
* [Efetuar ANCOVA](Estatística-do-Teste-ANCOVA) empregando:
  * Variáveis independentes entre sujeitos: `cenario` e (`realizacao` ou `social` ou `imersao`)
  * Covariância: `media` ou `dimensao1` ou `dimensao2` ou ... ou  `dimensao9`
  * Variável dependentes: `pontos`, `tempo.permanencia`, `tentativas`, `submissões`, ... ,  `escolhas`
* Se não há linearidade entre as covariânças, [Efetuar three-way ANOVA (factorial)](Estatística-do-teste-ANOVA) empregando
  * Variáveis independentes entre sujeitos: `cenario` e (`realizacao` ou `social` ou `imersao`) e (`media` ou `dimensao1` ou `dimensao2` ou ... ou  `dimensao9`)
  * Variável dependentes: `pontos`, `tempo.permanencia`, `tentativas`, `submissões`, ... ,  `escolhas`


## Teste de hipóteses em referência ao aprendizado

### Teste de hipótese H9

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa no aprendizado dos participantes nos “cenários de aprendizagem com diferentes designs gamificados” (grupos de tratamentos)  e no “cenários sem gamificação” (grupo controle)
* **Hipótese Alternativa (H<sub>alt</sub>)**: Há diferença significativa no aprendizado dos participantes nos “cenários de aprendizagem com diferentes designs gamificados” (grupos de tratamentos)  e no “cenários sem gamificação” (grupo controle)

Dados necessários: Tabela anonimizada dos resultados das provinhas do pós-teste e pré-teste (exemplo no arquivo <../data/prepos.csv>) 

 | UserID | `cenario` | `nota.pos` | `nota.pre` | `dif.nota` |
 |--------|-----------|------------|------------|-------------|
 | 7b3f904c | gamificado | 7.50 | 4.25 | 3.25 | 
 | c0ec43e5 | não gamificado | 6.55 | 4.20 | 2.35 | 
 | 8d9eca7e | gamificado | 6.20 | 4.20 | 2.00 |
 | 500813fb | não gamificado | 3.70 | 1.20 | 1.50 |
 | ... | ... | ... | ... | ... | 

[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante.
  * Os valores da coluna `nota.pos` apresentam a nota obtida pelos participantes durante o pós-teste, na provinha de conhecimento.
  * Os valores da coluna `nota.pre` apresentam a nota obtida pelos participantes durante o pré-teste, na provinha de conhecimento.
  * Os valores da coluna `dif.nota` apresentam a diferença nos scores da nota obtida pelos participantes durante o pós-teste e pré-teste.
    <pre>dif.nota = nota.pos - nota.pre</pre>

Recomendações:
* [Efetuar ANCOVA](Estatística-do-Teste-ANCOVA) empregando:
  * Variáveis independentes entre sujeitos: `cenario`
  * Covariância: `nota.pre`
  * Variável dependentes: `nota.pos`
* Se não há linearidade entre as covariânças, [Efetuar two-way ANOVA (factorial)](Estatística-do-teste-ANOVA) empregando
  * Variáveis independentes entre sujeitos: `cenario` e (`nota.pre`)
  * Variável dependentes: `nota.pos`

### Teste de hipótese H10

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa no aprendizado dos participantes com diferentes perfis de jogador nos “cenários de aprendizagem com diferentes design gamificados” (grupos de tratamentos) e no “cenário sem gamificação” (grupo controle)
* **Hipótese Alternativa (H<sub>alt</sub>)**: Há diferença significativa no aprendizado dos participantes com diferentes perfis de jogador nos “cenários de aprendizagem com diferentes design gamificados” (grupos de tratamentos) e no “cenário sem gamificação” (grupo controle)

Dados necessários: Tabela anonimizada de perfis de jogador (QPJ-Br) e dos resultados das provinhas do pós-teste e pré-teste (exemplo no arquivo <../data/qpj-prepos.csv>) 

 | UserID | `cenario` | `realizacao` | `social` | `imersao` | `nota.pos` | `nota.pre` | `dif.nota` |
 |--------|-----------|--------------|----------|-----------|------------|------------|------------|
 | 7b3f904c | gamificado | 4.25 | 4.20 | 2.35 | 7.50 | 4.25 | 3.25 | 
 | c0ec43e5 | não gamificado | 2.50 | 2.25 | 1.35 | 6.55 | 4.20 | 2.35 | 
 | 8d9eca7e | gamificado | 3.45 | 1.25 | 1.15 | 6.20 | 4.20 | 2.00 |
 | 500813fb | não gamificado | 2.15 | 2.33 | 4.25 | 3.70 | 1.20 | 1.50 |
 | ... | ... | ... | ... | ... | ... | ... | ... | 


[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante.
  * Os valores da coluna `realizacao` apresentam a média da preferência de cada participante pelo componentes de _realização_,
    média dos valores nos itens: `ItemAcom0`, `ItemAcom3`, `ItemAcom5`, `ItemAcom6`, `ItemAcom8`, `ItemAcom9` e `ItemAAva2` no questionario QPJ-Br 
    <pre>realizacao = (ItemAcom0+ItemAcom3+ItemAcom5+ItemAcom6+ItemAcom8+ItemAcom9+ItemAAva2)/7</pre>
  * Os valores da coluna `social` apresentam a média da preferência de cada participante pelo componentes de _imersão_,
    média dos valores nos itens: `ItemSrel0`, `ItemSrel1`, `ItemSrel9`, `ItemSsoc7`, `ItemSsoc8`, `ItemSsoc9` e `ItemStra2`  no questionario QPJ-Br
    <pre>social = (ItemSrel0+ItemSrel1+ItemSrel9+ItemSsoc7+ItemSsoc8+ItemSsoc9+ItemStra2)/7</pre>
  * Os valores da coluna `imersao` apresentam a média da preferência de cada participante pelo componentes de _socialização_,
    média dos valores nos itens: `ItemIcus0`, `ItemIcus1`, `ItemIcus3`, `ItemIcus9` e `ItemIrol8`  no questionario QPJ-Br
    <pre>imersao = (ItemIcus0+ItemIcus1+ItemIcus3+ItemIcus9+ItemIrol8)/5</pre>
  * Os valores da coluna `nota.pos` apresentam a nota obtida pelos participantes durante o pós-teste, na provinha de conhecimento.
  * Os valores da coluna `nota.pre` apresentam a nota obtida pelos participantes durante o pré-teste, na provinha de conhecimento.
  * Os valores da coluna `dif.nota` apresentam a diferença nos scores da nota obtida pelos participantes durante o pós-teste e pré-teste.
    <pre>dif.nota = nota.pos - nota.pre</pre>

Recomendações:
* [Efetuar ANCOVA](Estatística-do-Teste-ANCOVA) empregando:
  * Variáveis independentes entre sujeitos: `cenario`
  * Covariância: `realizacao` ou `social` ou `imersao`
  * Variável dependentes: `dif.nota`
* Se não há linearidade entre as covariânças, [Efetuar two-way ANOVA (factorial)](Estatística-do-teste-ANOVA) empregando
  * Variáveis independentes entre sujeitos: `cenario` e (`realizacao` ou `social` ou `imersao`)
  * Variável dependentes: `dif.nota`

### Teste de hipótese H11

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa no aprendizado dos participantes com diferentes níveis de predisposição nos “cenários de aprendizagem com diferentes design gamificados” (grupo de tratamentos) e no “cenário sem gamificação” (grupo controle)
* **Hipótese Alternativa (H<sub>alt</sub>)**: Há diferença significativa no aprendizado dos participantes com diferentes níveis de predisposição nos “cenários de aprendizagem com diferentes design gamificados” (grupo de tratamentos) e no “cenário sem gamificação” (grupo controle)

Dados necessários: Tabela anonimizada de predisposição na experiência de fluxo (DFS) e dos resultados das provinhas do pós-teste e pré-teste (exemplo no arquivo <../data/dfs-prepos.csv>) 


 | UserID | `cenario` | `media` | `dimensao1` | ... | `dimensao9` | `nota.pos` | `nota.pre` | `dif.nota` |
 |--------|-----------|---------|-------------|-----|-------------|------------|------------|------------|
 | 7b3f904c | gamificado | 2.33 | 1.23 | ... | 2.44 | 7.50 | 4.25 | 3.25 | 
 | c0ec43e5 | não gamificado | 2.50 | 2.75 | ... | 3.25 | 6.55 | 4.20 | 2.35 | 
 | 8d9eca7e | gamificado | 2.35 | 2.28 | ... | 1.15 | 6.20 | 4.20 | 2.00 |
 | 500813fb | não gamificado | 1.33 | 2.13 | ... | 2.33 | 3.70 | 1.20 | 1.50 |
 | ... | ... | ... | ... | ... | ... | ... | ... | ... | 


[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante.
  * Os valores da coluna `media` representam a média da predisposição da experiência de fluxo
  * Os valores das colunas `dimensao1` até `dimensao9` representam respetivamente:
    * A predisposição na perceção do _balanço de desafio/habilidade_ na atividade de interesse como `dimensao1`
    * A predisposição na perceção da _fusão ação e atenção_ na atividade de interesse como `dimensao2`
    * A predisposição na perceção dos _objetivos claros_ na atividade de interesse como `dimensao3`
    * A predisposição na perceção do _feedback_ como `dimensao4`
    * A predisposição na perceção da _concentração_ na atividade de interesse como `dimensao5`
    * A predisposição na perceção do _controle_ na atividade de interesse como `dimensao6`
    * A predisposição na perceção da _perda autoconsciência_ na atividade de interesse como `dimensao7`
    * A predisposição na perceção da _transformação do tempo_ na atividade de interesse como `dimensao8`
    * A predisposição na perceção da _experiência autotélica_ na atividade de interesse como `dimensao9`
  * Os valores da coluna `nota.pos` apresentam a nota obtida pelos participantes durante o pós-teste, na provinha de conhecimento.
  * Os valores da coluna `nota.pre` apresentam a nota obtida pelos participantes durante o pré-teste, na provinha de conhecimento.
  * Os valores da coluna `dif.nota` apresentam a diferença nos scores da nota obtida pelos participantes durante o pós-teste e pré-teste.
    <pre>dif.nota = nota.pos - nota.pre</pre>

Recomendações:
* [Efetuar ANCOVA](Estatística-do-Teste-ANCOVA) empregando:
  * Variáveis independentes entre sujeitos: `cenario`
  * Covariância: `media` ou `dimensao1` ou `dimensao2` ou ... ou  `dimensao9`
  * Variável dependentes: `dif.nota`
* Se não há linearidade entre as covariânças, [Efetuar two-way ANOVA (factorial)](Estatística-do-teste-ANOVA) empregando
  * Variáveis independentes entre sujeitos: `cenario` e (`media` ou `dimensao1` ou `dimensao2` ou ... ou  `dimensao9`)
  * Variável dependentes: `dif.nota`


### Teste de hipótese H12

* **Hipótese Nula (H<sub>null</sub>)**: Não há diferença significativa no aprendizado dos participantes com diferentes níveis de predisposição e diferentes perfis de jogador nos “cenários de aprendizagem com diferentes design gamificados” (grupos de tratamento) e no “cenário sem gamificação” (grupo controle).
* **Hipótese Alternativa (H<sub>alt</sub>)**: Há diferença significativa no aprendizado dos participantes com diferentes níveis de predisposição e diferentes perfis de jogador nos “cenários de aprendizagem com diferentes design gamificados” (grupos de tratamento) e no “cenário sem gamificação” (grupo controle).

Dados necessários: Tabela anonimizada de perfis de jogador (QPJ-Br), da predisposição na experiência de fluxo (DFS) e dos resultados das provinhas do pós-teste e pré-teste (exemplo no arquivo <../data/qpj-dfs-prepos.csv>) 

 | UserID | `cenario` | `realizacao` | `social` | `imersao` | `media` | `dimensao1` | ... |  `dimensao9` | `nota.pos` | `nota.pre` | `dif.nota` |
 |--------|-----------|--------------|----------|-----------|---------|-------------|-----|--------------|------------|------------|------------|
 | 7b3f904c | gamificado | 4.25 | 4.20 | 2.35 | 3.45 | 2.25 | ... | 1.34 | 7.50 | 4.25 | 3.25 | 
 | c0ec43e5 | não gamificado | 3.15 | 1.25 | 2.15 | 3.75 | 2.53 | ... | 1.34 | 6.55 | 4.20 | 2.35 | 
 | 8d9eca7e | gamificado | 2.75 | 1.25 | 2.35 | 3.75 | 1.33 | ... | 1.34 | 6.20 | 4.20 | 2.00 |
 | 500813fb | não gamificado | 2.33 | 2.25 | 4.35 | 2.45 | 2.33 | ... | 1.34 | 3.70 | 1.20 | 1.50 |
 | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | 

[Para valores númericos decimais, usar "." como separador decimal](Formatação-de-números,-datas-e-moedas-para-rshiny-statistics)
  
  * Os valores da coluna `UserID` correspondem com o identificador único dos participantes.
  * Os valores da coluna `cenario` indicam os cenários (gamificados ou não) ao qual foi atribuido cada participante.
  * Os valores da coluna `realizacao` apresentam a média da preferência de cada participante pelo componentes de _realização_,
    média dos valores nos itens: `ItemAcom0`, `ItemAcom3`, `ItemAcom5`, `ItemAcom6`, `ItemAcom8`, `ItemAcom9` e `ItemAAva2` no questionario QPJ-Br 
    <pre>realizacao = (ItemAcom0+ItemAcom3+ItemAcom5+ItemAcom6+ItemAcom8+ItemAcom9+ItemAAva2)/7</pre>
  * Os valores da coluna `social` apresentam a média da preferência de cada participante pelo componentes de _imersão_,
    média dos valores nos itens: `ItemSrel0`, `ItemSrel1`, `ItemSrel9`, `ItemSsoc7`, `ItemSsoc8`, `ItemSsoc9` e `ItemStra2`  no questionario QPJ-Br
    <pre>social = (ItemSrel0+ItemSrel1+ItemSrel9+ItemSsoc7+ItemSsoc8+ItemSsoc9+ItemStra2)/7</pre>
  * Os valores da coluna `imersao` apresentam a média da preferência de cada participante pelo componentes de _socialização_,
    média dos valores nos itens: `ItemIcus0`, `ItemIcus1`, `ItemIcus3`, `ItemIcus9` e `ItemIrol8`  no questionario QPJ-Br
    <pre>imersao= (ItemIcus0+ItemIcus1+ItemIcus3+ItemIcus9+ItemIrol8)/5</pre>
  * Os valores da coluna `media` representam a média da predisposição da experiência de fluxo
  * Os valores das colunas `dimensao1` até `dimensao9` representam respetivamente:
    * A predisposição na perceção do _balanço de desafio/habilidade_ na atividade de interesse como `dimensao1`
    * A predisposição na perceção da _fusão ação e atenção_ na atividade de interesse como `dimensao2`
    * A predisposição na perceção dos _objetivos claros_ na atividade de interesse como `dimensao3`
    * A predisposição na perceção do _feedback_ como `dimensao4`
    * A predisposição na perceção da _concentração_ na atividade de interesse como `dimensao5`
    * A predisposição na perceção do _controle_ na atividade de interesse como `dimensao6`
    * A predisposição na perceção da _perda autoconsciência_ na atividade de interesse como `dimensao7`
    * A predisposição na perceção da _transformação do tempo_ na atividade de interesse como `dimensao8`
    * A predisposição na perceção da _experiência autotélica_ na atividade de interesse como `dimensao9`
  * Os valores da coluna `nota.pos` apresentam a nota obtida pelos participantes durante o pós-teste, na provinha de conhecimento.
  * Os valores da coluna `nota.pre` apresentam a nota obtida pelos participantes durante o pré-teste, na provinha de conhecimento.
  * Os valores da coluna `dif.nota` apresentam a diferença nos scores da nota obtida pelos participantes durante o pós-teste e pré-teste.
    <pre>dif.nota = nota.pos - nota.pre</pre>

Recomendações:
* [Efetuar ANCOVA](Estatística-do-Teste-ANCOVA) empregando:
  * Variáveis independentes entre sujeitos: `cenario` e (`realizacao` ou `social` ou `imersao`)
  * Covariância: `media` ou `dimensao1` ou `dimensao2` ou ... ou  `dimensao9`
  * Variável dependentes: `dif.nota`
* Se não há linearidade entre as covariânças, [Efetuar three-way ANOVA (factorial)](Estatística-do-teste-ANOVA) empregando
  * Variáveis independentes entre sujeitos: `cenario` e (`realizacao` ou `social` ou `imersao`) e (`media` ou `dimensao1` ou `dimensao2` ou ... ou  `dimensao9`)
  * Variável dependentes: `dif.nota`

