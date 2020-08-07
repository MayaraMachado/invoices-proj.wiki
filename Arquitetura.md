### Arquitetura

```
|---- main.go
|---- controller
|--------| invoice-controller.py
|--------| login-controller.py
|--------| user-controller.py
|
|---- service
|--------| invoice-service.go
|--------| login-service.go
|--------| jwt-service.go
|--------| user-service.go
|
|---- repository
|--------| invoices-repository.go
|--------| user-repository.go
|
|---- entity
|--------| invoice.go
|--------| user.go
|
|---- db
|--------| postgres.go
|
|---- middlewares
|--------| jwt-auth.go
|--------| logger.go
```

#### Main.go

Estrutura principal onde é definido qual são as rotas aceitas pela API e realiza os redirecionamentos para os Controllers definidos. É neste arquivo também que está sendo inicializado os componentes necessários para a aplicação, como Controllers, Services e Repository.

#### Controller

Camada responsável pela implementação dos Handlers de cada domínio do projeto.

#### Service

Camada responsável pela implementação das classes de domínio, onde executam as validações de regra da API. É o intermédio entre as respostas dadas ao Controller e a persistência realizada pelo Repository.

#### Repository

Camada responsável pela persistência e acesso aos dados na base de dados, implementa os métodos de acesso que cada domínio precisa.

#### Entity

Camada responsável por definir as entidade que serão utilizadas na aplicação.

#### DB

Camada responsável pela abstração e conexão com as bases de dados utilizadas pela aplicação.

#### Middleware

Camada responsável pelos middlewares utilizados na aplicação, tais como autenticação JWT e Log.