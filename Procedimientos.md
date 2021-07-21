# Procedimientos Médicos Services

### Consumo Procedimientos Médicos service

> Este servicio provee los Procedimientos Médicos disponibles cuyo valor es solicitado para el procesamiento de la **tromboprofilaxis**
> Todos nuestros sistemas están asegurados bajo OAuth 2.0 estándar abierto para la autorización de APIs, que nos permite compartir información entre sitios sin tener que compartir la identidad consultar nuestra [Autenticación](../wiki/Autenticación)

**Nota:** Todos nuestros servicios están asegurados por tanto todas las peticiones deberán ser consumidas bajo el estándar de OAuth 2.0, por tanto deberán ser consumidos enviando token de autorización [Errores conocidos](../wiki/Errores).  
.
## EndPoint 
> Para tal fin se destina como acceso al api la el siguiente path : 

```
        URL: http://ec2-54-85-40-132.compute-1.amazonaws.com:3106
        PATH: /administrator/api/v1/medical-procedures
        METODO: GET
```
> Respuesta esperada:

```json
{
  "status": 200,
  "body": [
	  {
      "_id": "5fc6442d81f84036d0626923",
      "label": "Cirugía menor",
      "value": 1
    },
    {
      "_id": "5fc6442d81f84036d0626924",
      "label": "Cirugía mayor (> 2 horas)",
      "value": 2
    }...
        ]
}
```


