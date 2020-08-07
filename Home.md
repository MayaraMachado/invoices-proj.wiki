# Invoices

A API Invoices é uma API desenvolvida utilizando o framework Gin Gonic, utilizando a linguagem Golang. Ela implementa um CRUD básico onde é possível realizar a gestão de um objeto Invoice. Um exemplo do objeto invoice pode ser visto abaixo:

```
{
      "id": 10,
      "created_at": "2020-08-01T14:21:44.225Z",
      "reference_month": 3,
      "reference_year": 2015,
      "document": "EWS140",
      "description": "a short description",
      "amount": 15.21,
      "is_active": 1
}
```