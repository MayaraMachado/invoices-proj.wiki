Um adendo muito importante é que todas as rotas descritas nesse tópico exigem o envio do token de autorização no header. Por isso você deve  acrescentar **"Authorization: Bearer {token}"** no Header das suas requisições, esse token é obtido na requisição de Login do tópico [Rotas 1 Gerenciamento de Usuario](https://github.com/MayaraMachado/invoices-proj/wiki/Rotas-1-Gerenciamento-de-Usu%C3%A1rio). O não envio desse token nas seguintes requisições irá resultar no status *401-Unauthorized*.

## Criar invoice

* POST - Criar Invoice - [url]/invoices

#### Body 
 Nome           | Tipo         | Obrigatoriedade | Descrição
:--------------:|:------------ |:----------------|:---------------------------------
reference_month | int          | Sim             | Mês de referênciado Invoice
reference_year  | int          | Sim             | Ano de referênciado Invoice
document        | string       | Sim             | Documento do Invoice
description     | string       | Sim             | Descrição do Invoice
amount          | float        | Sim             | Valor do Invoice

```
{
	"reference_month" : 7,
	"reference_year" : 2020,
	"document" : "OEK360",
	"description" : "some new description",
	"amount" : 123.30
}
```

#### Return

Status Code  | Mensagem                                                   | Situação
:-----------:|:-----------------------------------------------------------|:------------------------------
204          | Objeto Invoice                                             | Sucesso.
400          | Campo [campo] inválido                                     | Algum campo inválido na requisição.
401          | -                                                          | Token inválido ou não enviado.

* Objeto Invoice
``` json
{
  "id": 20,
  "created_at": "2020-08-01T16:11:45.325Z"
  "reference_month": 7,
  "reference_year": 2019,
  "document": "OEK060",
  "description": "some brand new description",
  "amount": 13.3,
  "is_active": 1
}
```

## Listar invoice

* GET - Listar Invoice - [url]/invoices

Essa rota aceita alguns query params referentes a ordenação e filtro:

- Ordenação

Nome            |Descrição
:---------------|:------------ 
limit           |Limita a quantidade de invoices retornado. Se o parâmetro não for passado o valor padrão é 10.
offset          |Pula as referências de acordo com o valor passado. Por default se não for passado, será atribuído valor 0.
order           |Realiza a ordenação ascendente da listagem. Opções: document, reference_month e reference_year (ou combinações entre).


- Filtro

Nome            |Descrição
:---------------|:------------ 
mes             |Mês de referência.
ano             |Ano de referência.
documento       |Documento do invoice.

**Ex.: /api/invoices?order=document,reference_month&limit=2&ano=2020**

#### Return

Status Code  | Mensagem                                                   | Situação
:-----------:|:-----------------------------------------------------------|:------------------------------
204          | Objeto listagem                                            | Sucesso.
400          | Objeto Param inválido                                      | Algum query param inválido.
401          | -                                                          | Token inválido ou não enviado.

* Objeto listagem
```
{
  "max_por_pagina": 2,
  "offset": 0,
  "Data" : [
{
    {
      "id": 2,
      "created_at": "2020-08-01T14:28:35.149Z",
      "reference_month": 2,
      "reference_year": 2020,
      "document": "DAK998",
      "description": "one description",
      "amount": 0,
      "is_active": 0
    },
    {
      "id": 6,
      "created_at": "2020-08-01T16:11:45.325Z",
      "reference_month": 2,
      "reference_year": 2020,
      "document": "MNN547",
      "description": "short description",
      "amount": 20.63,
      "is_active": 1
    }
]
}
```

* Objeto Param inválido     
```
{
  "Error": "Parâmetros inválidos."
}
```
## Alterar invoice

* PUT - Alterar Invoice - [url]/invoices/<<int:id>>

**Ex.: /invoices/20**

#### Body 
 Nome           | Tipo         | Obrigatoriedade | Descrição
:--------------:|:------------ |:----------------|:---------------------------------
reference_month | int          | Sim             | Mês de referênciado Invoice
reference_year  | int          | Sim             | Ano de referênciado Invoice
document        | string       | Sim             | Documento do Invoice
description     | string       | Sim             | Descrição do Invoice
amount          | float        | Sim             | Valor do Invoice

```
{
	"reference_month" : 7,
	"reference_year" : 2020,
	"document" : "OEK360",
	"description" : "some new description",
	"amount" : 123.30
}
```

#### Return

Status Code  | Mensagem                                                   | Situação
:-----------:|:-----------------------------------------------------------|:------------------------------
204          | -                                                          | Sucesso.
404          | Objeto não existente                                       | id inválido.
401          | -                                                          | Token inválido ou não enviado.

- Objeto não existente
``` json
{
  "Error": "Invoice não encontrado."
}
```

## Remover logicamente invoice

* DEL - Remover Invoice - [url]/invoices/<int:id>

**Ex.: /invoices/20**

#### Possíveis retornos:

Status Code  | Mensagem                                                   | Situação
:-----------:|:-----------------------------------------------------------|:------------------------------
204          |-                                                           | Sucesso.
404          | Objeto não existente                                       | id inválido.

- Objeto não existente
``` json
{
  "Error": "Invoice não encontrado."
}
```