
<p aligh="center">A universidade de Brasilia é composta por 4 campus: Campus Darcy Ribeiro, Campus Gama, Campus Planaltina e Campus Ceilândia. </p>

### Campus

**Fonte**:


|  | Fonte - URL | Descrição | 
| ------------- |:-------------:|:---------------:|
| (clicando em "Curso") | https://matriculaweb.unb.br/graduacao/ | <p aligh="center"> Essa página mostra os 4 campus da UnB </p> |
| (Darcy Ribeiro, Ceilândia, Gama, Planaltina) | https://www.unb.br/campi?menu=424 | <p aligh="center"> Página da UnB mostrando as informações sobre cada campus </p> |

**Tipo de dados**: 

| Atributo | Tipo           | Descrição |
| ------------- |:-------------:| :-------------:|
| Código     | INT     | Identificador único (PK) |
| Sigla      | String        |  <ul> <li> Darcy Ribeiro - Darcy </li> <li> Faculdade Ceilândia - FCE </li> <li> Faculdade Gama - FGA </li> <li> Faculdade Planaltina - FUP </li> </ul>|
| Denominação | (Darcy Ribeiro, Ceilândia, Gama, Planaltina) | - |


<p aligh="center" Os 4 campus possuem seus departamentos com suas respectivas matérias. Os campus FGA, FUP e FCE são campus mais novos e até o momento possuem apenas um departamento. Já o campus Darcy possui um total de 76 departamentos. </p>

sdasdsa
***
### Campus -> Curso

**Fonte**: 

|Class | Atributo | Fonte - URL |
| ---- | ------------- | ----- |
| Campus | Codigo | https://matriculaweb.unb.br/graduacao/curso_rel.aspx?cod=<Campus.codigo>|

**Tipo de dados**: 

| Atributo | Tipo           | Descrição |
| ------------- |:-------------:|:-------------:|
| Modalidade      | (Presencial, Distancia) | - |
| Código     | INT     | - |
| Denominação | ENGENHARIA | Nome do curso |
| Turno    | (Diurno, Noturno)    | - |

***
### Campus -> Curso -> Dados

**Fonte**: 

|Class | Atributo | Fonte - URL |
| ---- | ------------- | ----- |
| Curso | Código | https://matriculaweb.unb.br/graduacao/curso_dados.aspx?cod=<Curso.codigo>|

**Tipo de dados**: 

| Atributo | Tipo           | Descrição |
| ------------- |:-------------:| -----:|
|Grau	|(Bacharel, Licenciado)||
|Min_Permanência	|INT|Limite mínimo de permanência|
|Max_Permanência|INT|Limite máximo de permanência	|
|TotalCreditos	|INT|Quantidade de créditos para formatura|
|OPT_Concentração	|INT|Quantidade mínima de créditos optativos na área de concentração|
|OPT_Conexo|INT|Quantidade mínima de créditos optativos na área conexa	|
|Max_Módulo_Livre	|INT|Quantidade máxima de créditos no módulo livre|
|Min_Atividade_Complementar	|INT|Quantidade mínima de Horas em Atividade Complementar|
|Max_Atividade_Complementar	|INT|Quantidade máxima integralizada de Horas em Atividade Complementar|
|Min_Atividade_Extensão	|INT|Quantidade mínima de Horas em Atividade de Extensão|
|Max_Atividade_Extensão	|INT|Quantidade máxima integralizada de Horas em Atividade de Extensão|