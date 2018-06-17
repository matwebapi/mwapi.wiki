## Introdução

<p align="justify"> Este estilo arquitetural <i> Pipers and Filters </i> foi utilizado neste projeto, pois o mesmo segue a ideia proposta do projeto, de realizar requisições na página do <a href="https://matriculaweb.unb.br/">Matrícula Web</a>, extrair os dados brutos e realizar diversos filtros afim de se ter um produto lapidado que irá resultar nos departamentos, matérias e nos campus da UnB. </p>

<p align="justify"> Abaixo poderá ser visto como este estilo arquitetural foi implementado no contexto deste projeto. Este padrão é uma adaptação do estilo arquitetural <i> Pipers and Filters</i>, em que são feitas trocas de informações entre as classes de <i>DataSource</i> e a classe de <i>Filters</i>. Após o objeto ser devidamente lapidado, o resultante irá passar para a camada de <i>DataSink</i>, ou seja, a camada de <i>DataSource</i> atua tanto como <i>DataSource</i>, quanto <i>Pipe</i>, por isso é tratada com uma adaptação.</p>

## Padrão Purista

<img src="https://raw.githubusercontent.com/wiki/matwebapi/mwapi/imgs/pipersandfilterspurista.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/matwebapi/mwapi/imgs/pipersandfilterspurista.png)

## Padrão Pipers And Filters MwAPI

<img src="https://raw.githubusercontent.com/wiki/matwebapi/mwapi/imgs/pipersandfiltersmwapi.png">

[Clique aqui para visualizar a imagem ampliada](https://raw.githubusercontent.com/wiki/matwebapi/mwapi/imgs/pipersandfiltersmwapi.png)