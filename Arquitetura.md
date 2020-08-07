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

Camada responsável 

#### Service

#### Repository

#### Entity

#### DB

#### Middleware