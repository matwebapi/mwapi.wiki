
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
| Codigo     | INT     | - |
| Denominação | ENGENHARIA | Nome do curso |
| Turno    | (Diurno, Noturno)    | - |
