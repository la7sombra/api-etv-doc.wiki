# Servicios Services

### Consumo Servicios service

> Este servicio provee las servicios médicos disponibles cuyo valor es solicitado para el procesamiento de la **tromboprofilaxis**
> Todos nuestros sistemas están asegurados bajo OAuth 2.0 estándar abierto para la autorización de APIs, que nos permite compartir información entre sitios sin tener que compartir la identidad consultar nuestra [Autenticación](../wiki/Autenticación)

**Nota:** Todos nuestros servicios están asegurados por tanto todas las peticiones deberán ser consumidas bajo el estándar de OAuth 2.0, por tanto deberán ser consumidos enviando token de autorización [Errores conocidos](../wiki/Errores).  
.
## EndPoint 
> Para tal fin se destina como acceso al api la el siguiente path : 

```
        URL: http://ec2-54-85-40-132.compute-1.amazonaws.com:3106        
	PATH /administrator/api/v1/services
        METODO: POST

```
> Respuesta esperada:

```json
{
  "status": 200,
  "body": [
	 {
           "_id":"60569a0089fb261f240d0d85",
           "completed":false,
           "label":"Infectología",
           "value":13,
           "active":true
         }
        ]
}
```
