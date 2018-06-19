# Facade

### Introdução

O padrão estrutural `Facade` foi utilizado para lidar com as várias interfaces relacionadas as `urls` da nossa API.

Por exemplo, para a url `api/campi/` a classe `CampiViewSet` era responsável por tratar dessa requisição. Já para a url `api/subjects` a classe `SubjectsViewSet` era a responsável, por isso surgiu a oportunidade de utilizar o padrão Facade.

### Facade Purista

![Facade_purista](imgs/Facade_purista.png)

### Facade Django-Rest API

![Facade_implementado](imgs/Facade.png)

### Referências bibliográficas

- K19: Design Patterns em Java, disponível em: www.k19.com.br
