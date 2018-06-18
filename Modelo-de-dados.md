
<p aligh="justify">A universidade de Brasilia é composta por 4 campus: Campus Darcy Ribeiro, Campus Gama, Campus Planaltina e Campus Ceilândia. </p>

### Campus

**Fonte**:


|  | Fonte - URL | Descrição | 
| ------------- |:-------------:|:---------------:|
| (clicando em "Curso") | https://matriculaweb.unb.br/graduacao/ | <p aligh="justify"> Essa página mostra os 4 campus da UnB </p> |
| (Darcy Ribeiro, Ceilândia, Gama, Planaltina) | https://www.unb.br/campi?menu=424 | <p aligh="justify"> Página da UnB mostrando as informações sobre cada campus </p> |

**Tipo de dados**: 

| Atributo | Tipo           | Descrição |
| ------------- |:-------------:| :-------------:|
| Código     | INT     | Identificador único (PK) |
| Sigla      | String        |  <ul> <li> Darcy Ribeiro - Darcy </li> <li> Faculdade Ceilândia - FCE </li> <li> Faculdade Gama - FGA </li> <li> Faculdade Planaltina - FUP </li> </ul>|
| Denominação | (Darcy Ribeiro, Ceilândia, Gama, Planaltina) | - |


### Departamentos

<p aligh="justify"> Os 4 campus possuem seus departamentos com suas respectivas matérias. Os campus FGA, FUP e FCE são campus mais novos e até o momento possuem apenas um departamento. Já o campus Darcy possui um total de 76 departamentos. </p>

**Tipo de dados**: 

| Atributo | Tipo           | Descrição/Quantidade de Departamentos |
| ------------- |:-------------:| :-------------:| 
| Código     | INT     | Identificador único (PK) |
| Sigla      | String        |  <ul> <li> Darcy Ribeiro - Darcy - 76 </li> <li> Faculdade Ceilândia - FCE - 1</li> <li> Faculdade Gama - FGA - 1 </li> <li> Faculdade Planaltina - FUP - 1 </li> </ul>|
| Denominação | (Darcy Ribeiro, Ceilândia, Gama, Planaltina) | - | 

### Matérias

<p align="justify"> As matérias foram separadas por departamentos para facilitar o uso dos dados. </p>

**Tipo de dados**: 

| Atributo | Tipo           | Descrição | 
| ------------- |:-------------:| :-------------:| 
| Sigla do Departamento      | String     | Forma de identificação das matérias por meio das siglas do departamento |
| Código do Departamento     | INT     | Identificador único (FK) |
| Código da Disciplina       | INT     | Identificador único (PK) |
| Matéria                    | String     | Nome da Disciplina |

### Cursos

<p align="justify"> Os cursos foram separados por campus com o objetivo de tornar os dados mais fáceis de se utilizar. </p>

**Tipo de dados**: 

| Atributo | Tipo           | Descrição | 
| ------------- |:-------------:| :-------------:| 
| Modalidade | String     | Identifica a forma como o curso é realizado |
| Código | INT     | Identificador único do curso (PK) |
| Denominação| String     | Nome do Curso |
| Turno| String     | Período do dia em que as alunos realizam as disciplinas |