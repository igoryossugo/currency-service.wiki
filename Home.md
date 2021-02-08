O currency-service é um web service Django, que converte valores monetários que o client solicita.

A aplicação conta com um pool genérico de backends, seguindo um padrão próximo de Facade. A ideia é que cada backend seja uma conexão com serviços externos (módulo `extensions` do projeto).
A aplicação está configurada para se conectar com a webservice do Bacen, e um serviço fake de catálogo de produtos.

Vale lembrar, como a aplicação se conecta com um serviço fake de catálogo de produtos (pois não é uma catálogo web service), então os produtos disponíveis para conversão são apenas esses:
```
sku: abdef1234 seller: centauro
sku: jkqrm3214 seller: centauro
sku: 3214mfam4 seller: nike
sku: 3n5jk223m seller: lupo
```
## Convertendo valor do produto
Para consultar a conversão de um produto específico, você deverá fazer um GET na seguinte rota:  
```
GET http://localhost:8000/product/currency/{sku}/seller/{seller}/
```
`sku`: Sku do produto a ser convertido  
`seller`: Vendedor do produto a ser convertido  

### Exemplo de requisição:
```
GET http://localhost:8000/product/currency/abdef1234/seller/centauro/
```
### Resposta esperada:
```
HTTP 200 OK
{
    "sku": "abdef1234",
    "seller": "centauro",
    "price": "1499.90",
    "currencies": [
        {
            "id": "USD",
            "value": "278.36"
        },
        {
            "id": "EUR",
            "value": "231.44"
        },
        {
            "id": "CAD",
            "value": "355.57"
        }
    ]
}
```
`sku`: Sku do produto solicitado.  
`seller`: Seller do produto solicitado.  
`price`: Preço local do produto (moeda local definida pela configuração `DEFAULT_LOCAL_CURRENCY_ID` do projeto).  
`currencies`: Lista de moedas com o valor convertido. A lista é baseada na configuração `REGISTERED_CURRENCY_IDS`.  
`currencies.0.id`: Id da moeda convertida.  
`currencies.0.value`: Preço convertido na moeda descrita pelo id.  

## Convertendo um valor monetário em uma lista de valores
Para converter valores monetários, sem a especificação de um produto especifico, você poderá usar as rotas abaixo:

```
POST http://localhost:8000/currency/{currency_id}/convert/
DATA: {
    "value": "10.00"
}
```
`currency_id`: É o id da moeda de origem a ser convertida. Exemplos: `usd`, `brl`, `eur`.  
`value`: Valor monetário a ser convertido.

### Exemplo de requisição:
```
POST http://localhost:8000/currency/brl/convert/
DATA: {
    "value": "10.00"
}
```
### Resposta esperada:
```
HTTP 200 OK
[
    {
        "id": "USD",
        "value": "1.86"
    },
    {
        "id": "EUR",
        "value": "1.54"
    },
    {
        "id": "CAD",
        "value": "2.37"
    }
]
```
`id`: Id da moeda convertida.  
`value`: Preço convertido na moeda descrita pelo id.  

## Convertendo um valor monetário
Para converter um único valor monetário em uma moeda específica, você poderá usar:
```
POST: http://localhost:8000/currency/{source_currency_id}/convert/{target_currency_id}/
DATA: {
    "value": "10.00"
}
```
`source_currency_id`: Id da moeda de origem a ser convertida.  
`target_currency_id`: Id da moeda de destino a ser convertida.  
`value`: Valor monetário a ser convertido.

### Exemplo de requisição:
```
POST: http://localhost:8000/currency/brl/convert/usd/
DATA: {
    "value": "10.00"
}
```
### Resposta esperada:
```
HTTP 200 OK
{
    "id": "USD",
    "value": "1.86"
}
```
`id`: Id da moeda convertida.  
`value`: Preço convertido na moeda descrita pelo id.  
