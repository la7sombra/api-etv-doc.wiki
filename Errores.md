# Errores Conocidos:
***

## Consumo de servicio sin autenticación:
```json
{
  "status": 412,
  "body": [
    {
      "status": 412,
      "error": "La propiedad authorization no esta presente en la petición"
    },
    {
      "status": 412,
      "error": "La propiedad realm no esta presente en la petición"
    },
    {
      "status": 412,
      "error": "La propiedad client_id no esta presente en la petición"
    },
    {
      "status": 412,
      "error": "La propiedad client_secret no esta presente en la petición"
    }
  ]
}
``` 



