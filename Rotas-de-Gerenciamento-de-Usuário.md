### Registrar Usuário

* POST - Resgistar usuário - [url]/user/register

#### Body de envio:
```json
{
	"email" : "valido@email.com",
	"password" : "senha123"
}
```

#### Possíveis retornos:

Status Code  | Mensagem                                                   | Situação
:-----------:|:-----------------------------------------------------------|:------------------------------
204          |-                                                           | Sucesso.
400          |Dados inválidos. Não foi possível criar este usuário.       | Email inválido.

#### Objetos de retorno
- [nenhum]

### Login

* POST - Login usuário - [url]/login

#### Body de envio:
```
{
    "email" : "valido@email.com",
    "password" : "senha123"
}
```
Possíveis retornos:

Status Code  | Mensagem                                                   | Situação
:-----------:|:-----------------------------------------------------------|:------------------------------
200          | Objeto Token                                               | Sucesso.
400          | -                                                          | Login inválido.

#### Objetos de retorno

* Objeto Token
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJuYW1lIjoibWF5Lm1jaGRvQGdtYWlsLmNvbSIsIkFkbWluIjp0cnVlLCJleHAiOjE1OTcwNjUzNjgsImlhdCI6MTU5NjgwNjE2OCwiaXNzIjoibWNoZGF4LmNvbSJ9.CjNW-7c2p8ninCjTTUneQfFSP1lkjnody43OBxbtKHQ"
}
```
