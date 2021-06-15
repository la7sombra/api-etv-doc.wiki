
# oauth-v2-api

  
  

## Client Credentials

> El modelo más sencillo de autenticarse de OAuth 2.0 es Client Credentials. Se usa para la autenticación de máquina a máquina, donde no se requiere el permiso de un usuario específico para acceder a los datos.

>

>Su funcionamiento consiste en realizar una petición al servidor en el endpoint del generador de tokens:

  
### EndPoint
```
URL: http://ec2-54-85-40-132.compute-1.amazonaws.com:3110
PATH: /v1/api/oauth-v2/token
METODO: POST 
```

### Cabeceras de la petición:
- Datos funcionales para ambiente de pruebas
```
Accept: application/json

Content-Type: application/json

realm: 3af1acc1-02c2-11eb-8967-1baaf9b822a3

client_id: 3af1acc0-02c2-11eb-8967-1baaf9b822a3

client_secret: 41544ec1-02c1-11eb-9ea3-e95ca094bbcb
```

  

### Donde

- **scope:** podría ser cualquier valor que ayude a autorizar el uso de nuestras aplicaciones.
- **realm:** Identificador especifico del negocio, el cual se otorga por el administrador del sistema. 
- **client_id:** Es el identificador público de la aplicación. Una aplicación es el resultado de registrar un nuevo cliente en nuestro servidor OAuth.
- **client_secret:** Es una contraseña o llave secreta que generaremos en el servidor de OAuth en relación con el cliente (la aplicación).

### Body
> Deberá estar presente en el cuerpo de la petición en formato Json los siguientes parámetros:

```
{
	"grant_type":"client_credentials",
	"scope":"Descripcion de la solicitud del token"
}

``` 


> La respuesta directamente será el Access Token:


```

HTTP/1.1 200 OK

Cache-Control: no-store

Pragma: no-cache

Content-Type: application/json

Content-Length: ...
  

{
  "status": 201,
  "body": {
    "token_id": "4febfe80-970c-11eb-baee-63261ef7f48b",
    "chanel_id": "3af1acc0-02c2-11eb-8967-1baaf9b822a3",
    "type_token_id": "5aca2e90-02c3-11eb-83d1-519c63ca7eb5",
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyZWFsbSI6IjNhZjFhY2MxLTAyYzItMTFlYi04OTY3LTFiYWFmOWI4MjJhMyIsImNsaWVudF9pZCI6IjNhZjFhY2MwLTAyYzItMTFlYi04OTY3LTFiYWFmOWI4MjJhMyIsImNsaWVudF9zZWNyZXQiOiI0MTU0NGVjMS0wMmMxLTExZWItOWVhMy1lOTVjYTA5NGJiY2IiLCJpYXQiOjE2MTc3MzY0NzB9.4VbrYXVAIuw06XFj_bnhu75sfJRdWgRuyBsGmGAOkJk",
    "date_expiration": "2021-04-06T20:16:42.759Z",
    "refresh_token": "50046880-970c-11eb-baee-63261ef7f48b",
    "scope": "50046881-970c-11eb-baee-63261ef7f48b",
    "user_agent": "insomnia/2021.2.2",
    "state": "",
    "date_created": "2021-04-06T19:14:30.526Z",
    "ip": null,
    "active": true
  }
}

```  

### Access Token

> La respuesta de todos los métodos de autenticación al final tiene que ser un formato semejante: un JSON con los siguientes valores:
  

- access_token (requerido) Suele ser un JWT que después usaremos para autenticar las peticiones a una API.

- token_type (requerido) El tipo de token que vamos a usar. Generalmente, al usar JWT, se usa el valor “Bearer”.

- expires_in (recomendado) Indica la duración en segundos del access_token. Una vez caduca puede ser renovado usando el Grant Type de Refresh Token.

- refresh_token (opcional) Si el access_token va a expirar y nos permiten volver a generar el token, necesitaremos este valor en el proceso de Refresh Token.

- scope (opcional) Es un parámetro que se utiliza para autorizar un token en un contexto concreto. Generalmente, nuestra API buscará un scope concreto para el que se ha autorizado el token que le envían.

- id_token (opcional) Si se utiliza un scope con valor “openid”, puede significar que queremos utilizar OpenId Connect (OIDC) para autenticarnos. En ese supuesto, puede aparecer un JWT extra donde encontraremos la información sobre el perfil del usuario.

