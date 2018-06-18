# Diagrama de Componentes

O objetivo do diagrama de componentes é mostrar a relação estrutural dos componentes de um sistema.

### Componentes do projeto

Nosso projeto possui três (3) componentes: `Web Crawler`, `REST API` e o `PlanUp`.

**PlanUp**

PlanUp é uma aplicação web, desenvolvida em Django e seu objetivo é ajudar o estudante da Universidade de Brasília a gerenciar seu desempenho acadêmico. O `PlanUp` foi o projeto desenvolvido na primeira parte da disciplina.

- Repositório: https://github.com/Desenho-Grupo2/PlanUp

**Web Crawler**

O `Web Crawler` é a implementação de um web cralwer para percorrer páginas do matricula web (matriculaweb.unb.br) a fim de coletar dados da Univesidade de Brasília (UnB) sobre disciplinas, departamentos, cursos e campi. Este componente gera e disponibiliza arquivos `.json` sistematizados sobre dados da UnB.

- Repositório: https://github.com/matwebapi/mwapi

**REST API**

O componente `REST API` é uma API REST desenvolvida no framework `Django` utilizando a biblioteca `django-rest-framework`. É uma API REST que disponibiliza dados do matriculaWeb em tempo real por meio de requisições HTTP.

- Repositório: https://github.com/matwebapi/mw-rest-api
## Diagrama de componentes

![components](imgs/components.png)

### Referências bibliográficas

- UML Basics, The component diagram, IBM. Disponível em https://www.ibm.com/developerworks/rational/library/dec04/bell/index.html, acesso em 18/06/2018.
