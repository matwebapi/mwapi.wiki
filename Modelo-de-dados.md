
### Campus

**Fonte**:


|  | Fonte - URL |
| ------------- |:-------------:|
| (clicando em "Curso") | https://matriculaweb.unb.br/graduacao/ |
| (Darcy Ribeiro, Ceilândia, Gama, Planaltina) | https://www.unb.br/campi?menu=424 |

**Tipo de dados**: 

| Atributo | Tipo           | Descrição |
| ------------- |:-------------:| -----:|
| Codigo     | INT     | Identificador único (PK) |
| Nome | (Darcy Ribeiro, Ceilândia, Gama, Planaltina) | - |
***
### Campus -> Curso

**Fonte**: 

|Class | Atributo | Fonte - URL |
| ---- | ------------- | ----- |
| Campus | Codigo | https://matriculaweb.unb.br/graduacao/curso_rel.aspx?cod=<Campus.codigo>|

**Tipo de dados**: 

| Atributo | Tipo           | Descrição |
| ------------- |:-------------:| -----:|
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
|Limite mínimo de permanência	|INT||
|Limite máximo de permanência	|INT||
|Quantidade de créditos para formatura	|INT||
|Quantidade mínima de créditos optativos na área de concentração	|INT||
|Quantidade mínima de créditos optativos na área conexa	|INT||
|Quantidade máxima de créditos no módulo livre	|INT||
|Quantidade mínima de Horas em Atividade Complementar	|INT||
|Quantidade máxima integralizada de Horas em Atividade Complementar	|INT||
|Quantidade mínima de Horas em Atividade de Extensão	|INT||
|Quantidade máxima integralizada de Horas em Atividade de Extensão	|INT||