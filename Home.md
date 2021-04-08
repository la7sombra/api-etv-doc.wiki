# Consumo API TVE

> El API con la cual se calculan los dato de  **tromboprofilaxis** efectiva esta orientada a la recepción de data con la cual un motor de inferencia como sistema experto esta en capacidad de determinar la efectividad de la aplicación de los protocolos encaminados a prevenir la **tromboprofilaxis**
> Todos nuestros sistemas están asegurados bajo OAuth 2.0 estándar abierto para la autorización de APIs, que nos permite compartir información entre sitios sin tener que compartir la identidad consultar nuestra [Autenticación](../wiki/Autenticación)

**Nota:** Todos nuestros servicios están asegurados por tanto todas las peticiones deberán ser consumidas bajo el estándar de OAuth 2.0, por tanto deberán ser consumidos enviando token de autorización [Errores conocidos](../wiki/Errores).  
.
## EndPoint 
> Para tal fin se destina como acceso al api la el siguiente path : 

```
        URL: http://ec2-54-85-40-132.compute-1.amazonaws.com:3106
        PATH: /administrator/api/v1/tve-masive
        METODO: POST
```

### Cabeceras de la petición:
```
Host: authorization-server.com

Accept: application/json

Content-Type: application/json

realm: 3af1acc1-02c2-11eb-8967-1baaf9df22a3

client_id: 3af1acc0-02c2-11eb-8967-1bacb9b822a3

client_secret: 41544ec1-02c1-11eb-9ea3-e95ca094cbcb

authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyZWFsbSI6IjNhZjFhY2MxLTAyYzItMTFlYi04OTY3LTFiYWFmOWI4MjJhMyIsImNsaWVudF9pZCI6IjNhZjFhY2MwLTAyYzItMTFlYi04OTY3LTFiYWFmOWI4MjJhMyIsImNsaWVudF9zZWNyZXQiOiI0MTU0NGVjMS0wMmMxLTExZWItOWVhMy1lOTVjYTA5NGJiY2IiLCJpYXQiOjE2MTQyMzQyOTN9.6BuNFDwCk2pQNNTSgYxooEQWy61XUqVDqFjpDwnuV3k

Content-Length: ...
```

#### Donde: 
>
|**Cabecera**| **Descripción**  | **Tipo**  |
|--|--|--|
| **Content-Type** | Dice al cliente que tipo de contenido será retornado  | Opcional, valor por defecto "application/json"  |
|**Accept**|Anuncia que tipo de contenido el cliente puede procesar| Opcional, valor por defecto "application/json"|
|**realm**| Identificador especifico del negocio, el cual se otorga por el administrador del sistema|Obligatorio|
|**client_id**|Es el identificador público de la aplicación. Una aplicación es el resultado de registrar un nuevo cliente en nuestro servidor OAuth.|Obligatorio|
|**client_secret** |Es una contraseña o llave secreta que generaremos en el servidor de OAuth en relación con el cliente (la aplicación).|Obligatorio|
|**authorization**|contiene las credenciales para autenticar a un usuario en un servidor, para nuestro caso el servidor de autorizaciones de **oauth-v2-api** Deberá contener el prefijo **Bearer** Token |Obligatorio|

### Body
> Deberá estar presente en el cuerpo de la petición en formato Json de tipo Array bajo la siguiente definición como objeto que tiene estos atributos con sus tipos:

```
[{
		etv: string;

		poll: Object;

		service: Object;

		cie10: Object;

		covid: Object;

		sexo: Object;

		fac_nacimiento: date;

		peso: number;

		estatura: number;

		edad: number;

		rango_edad: string;

		imc: number;

		procedimiento: Object;

		creatinina: string;

		value: number;

		tgf: number;

		fecha_cx: date;

		fecha_egreso: date;

		riesgo_sangrado: string;

		fecha_inicio_trombo: string;

		tipo_tto_hx: string;

		molecula: Object;

                dosis: number;

                frecuencia: number;

                dias_tto_hospitalizacion: number;

		contraindicaciones: string;                
}]
``` 

| **Propiedad** | **Tipo**  | **Posibles valores** | **Observaciones** |
|--|--|--|--|
| etv | string | "Si" o "No" | Responde a la pregunta:  | |
|poll|Object | Objeto que responde a la entidad de escala | Consumir servicio tipo Get del api  [/administrator/api/v1/poll](../wiki/escalas)|
|service |Object | Objeto que responde a la entidad de service| Consumir servicio tipo Get del api  [administrator/api/v1/services](../wiki/servicios)|
| cie10| Object | ```json  {"value":{"code":string, "description":string}} ``` | Donde code corresponde al código cie10 y description a la descripción del código cie10:  |
| covid| Object | ```json  {"label":"string"} ``` "Si", "No", "No Reporta" | Responde a la pregunta: ¿Tienen covid? | 
| sexo| Object | ```json  {"label":"string"} ``` Posilbes valores "Hombre", "Mujer" | Responde a la pregunta: ¿Sexo? | 
| fac_nacimiento| date| "27/10/1988" | Responde a la pregunta: ¿Fecha de nacimiento? | 
| peso| number| 70 | Responde a la pregunta: ¿peso del paciente? debe estar entre un rango de 0 a 300 kg | 
| estatura| number| 1.50 | Responde a la pregunta: ¿Estatura del paciente? debe ser un numero entero con máximo tres decimales y no debe ser superior a 3 | 
| edad| number| 25 | Responde a la pregunta: ¿Edad del paciente? debe ser un numero entero no mayor a 150 | 
| rango_edad| string| "Menor a 40 Años" o "40 a 59 Años" o "60 a 74 Años" o "75 años o mayor" | | 
| imc| number| 25.26 | Numerico que responde al calculo del índice de masa corporal y soporta hasta dos decimales | 
| procedimiento| object | ```json  {"label":"string"} ``` | Responde a la pregunta: ¿procedimiento realizado? |
| creatinina| string| "Si" o "No" | Responde a la pregunta: ¿Tiene creatinina el paciente? | 
| value| number| 32 | Responde al valor de la creatinina |
| tgf| number| 32 | Responde al valor de la tasa de filtración glomerular |
| fecha_cx| date| "27/10/1988" | Responde a la pregunta: ¿Fecha de nacimiento? | 
| fecha_egreso| date| "27/10/1988" | Responde a la pregunta: ¿Fecha de nacimiento? | 
| riesgo_sangrado| string| "Bajo", "Medio", "Alto" | Responde a la pregunta: ¿Riesgo de sangrado? | 
| fecha_inicio_trombo| date| "27/10/1988" | Responde a la pregunta: ¿Fecha en que inició la tromboprofilaxis? | 
| tipo_tto_hx| object | ```json  {"label":"string"} ``` posibles valores para label "Farmacológico", "No Farmacológico"| Responde a la pregunta: ¿Tipo de tratamiento hospitalario? |
| molecula| object | ```json  {"label":"string"} ``` posibles valores para label nombre de la molécula utilizando nomenclatura camel case| Responde a la pregunta: ¿Qué molécula se uso para el tratamiento? |
| dosis| number| 40 | Dosis indicada al paciente |
| frecuencia| number| 24 | Frecuencia indicada al paciente |
| dias_tto_hospitalizacion| number| 2 | Días de tratamiento indicado al paciente |
| contraindicaciones| string| "Comentario texto libre" | Responde a la pregunta: ¿Tiene contraindicaciones? | 

### Ejemplo Body 


```json  

[
{
   "etv":"No",
   "poll":{
      "name":"CAPRINI-2005",
      "label":"Caprini-2005"
   },
   "service":{
      "label":"Cirugía plástica"
   },
   "cie10":{
      "value":{
         "code":"J001",
         "description":"Dolor "
      }
   },
   "covid":{
      "label":"SI"
   },
   "sexo":{
      "label":"Mujer"
   },
   "fac_nacimiento":"13/03/2021",
   "peso":80,
   "estatura":1.8,
   "edad":35,
   "rango_edad":"Menor a 40 Años",
   "imc":35.2,
   "procedimiento":{
      "label":"Reemplazo articular programado"
   },
   "creatinina":"Si",
   "value":35,
   "tgf":29,
   "fecha_cx":"13/03/2021",
   "fecha_egreso":"13/03/2021",
   "riesgo_sangrado":"Alto",
   "fecha_inicio_trombo":"13/03/2021",
   "tipo_tto_hx":{
      "label":"Farmacológico"
   },
   "molecula":{
      "label":"Enoxaparina"
   },
   "dosis":40,
   "frecuencia":24,
   "dias_tto_hospitalizacion":2,
   "contraindicaciones":"Ninguna"
}
]

 ```



### Errores 

> Faltan propiedades dentro de los objetos.

```json
       {
  "errors": [
    {
      "msg": "El campo etv es requerido.",
      "param": "[0].etv",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "[0].poll",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "[0].poll.name",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "[0].poll.label",
      "location": "body"
    }
  ]
}
```

> El body no es de tipo array.

```json
      {
  "errors": [
    {
      "value": {
        "etv": "Si",
        "poll": {
          "name": "CAPRINI-2005",
          "label": "Caprini-2005"
        },
        "service": {
          "label": "Cirugía plástica"
        },
        "cie10": {
          "value": {
            "code": "J001",
            "description": "Dolor "
          }
        },
        "covid": {
          "label": "SI"
        },
        "sexo": {
          "label": "Mujer"
        },
        "fac_nacimiento": "13/03/2021",
        "peso": 80,
        "estatura": 1.8,
        "edad": 35,
        "rango_edad": "Menor a 40 Años",
        "imc": 35.2,
        "procedimiento": {
          "label": "Reemplazo articular programado"
        },
        "creatinina": "Si",
        "value": 35,
        "tgf": 29,
        "fecha_cx": "13/03/2021",
        "fecha_egreso": "13/03/2021",
        "riesgo_sangrado": "Alto",
        "fecha_inicio_trombo": "13/03/2021",
        "tipo_tto_hx": {
          "label": "Farmacológico"
        },
        "molecula": {
          "label": "Enoxaparina"
        },
        "dosis": 40,
        "frecuencia": 24,
        "dias_tto_hospitalizacion": 2,
        "contraindicaciones": "Ninguna"
      },
      "msg": "Invalid value",
      "param": "",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "etv.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "poll.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "service.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "cie10.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "covid.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "sexo.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "fac_nacimiento.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "peso.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "estatura.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "edad.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "rango_edad.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "imc.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "procedimiento.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "creatinina.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "value.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "tgf.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "fecha_cx.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "fecha_egreso.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "riesgo_sangrado.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "fecha_inicio_trombo.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "tipo_tto_hx.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "molecula.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "dosis.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "frecuencia.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "dias_tto_hospitalizacion.etv",
      "location": "body"
    },
    {
      "msg": "El campo etv es requerido.",
      "param": "contraindicaciones.etv",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "etv.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "poll.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "service.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "cie10.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "covid.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "sexo.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "fac_nacimiento.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "peso.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "estatura.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "edad.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "rango_edad.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "imc.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "procedimiento.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "creatinina.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "value.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "tgf.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "fecha_cx.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "fecha_egreso.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "riesgo_sangrado.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "fecha_inicio_trombo.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "tipo_tto_hx.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "molecula.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "dosis.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "frecuencia.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "dias_tto_hospitalizacion.poll",
      "location": "body"
    },
    {
      "msg": "El campo poll es requerido.",
      "param": "contraindicaciones.poll",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "etv.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "poll.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "service.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "cie10.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "covid.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "sexo.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "fac_nacimiento.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "peso.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "estatura.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "edad.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "rango_edad.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "imc.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "procedimiento.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "creatinina.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "value.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "tgf.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "fecha_cx.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "fecha_egreso.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "riesgo_sangrado.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "fecha_inicio_trombo.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "tipo_tto_hx.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "molecula.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "dosis.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "frecuencia.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "dias_tto_hospitalizacion.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo name contenido en la propiedad poll es requerido.",
      "param": "contraindicaciones.poll.name",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "etv.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "poll.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "service.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "cie10.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "covid.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "sexo.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "fac_nacimiento.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "peso.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "estatura.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "edad.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "rango_edad.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "imc.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "procedimiento.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "creatinina.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "value.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "tgf.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "fecha_cx.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "fecha_egreso.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "riesgo_sangrado.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "fecha_inicio_trombo.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "tipo_tto_hx.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "molecula.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "dosis.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "frecuencia.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "dias_tto_hospitalizacion.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad poll es requerido.",
      "param": "contraindicaciones.poll.label",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "etv.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "poll.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "service.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "cie10.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "covid.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "sexo.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "fac_nacimiento.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "peso.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "estatura.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "edad.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "rango_edad.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "imc.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "procedimiento.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "creatinina.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "value.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "tgf.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "fecha_cx.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "fecha_egreso.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "riesgo_sangrado.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "fecha_inicio_trombo.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "tipo_tto_hx.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "molecula.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "dosis.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "frecuencia.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "dias_tto_hospitalizacion.service",
      "location": "body"
    },
    {
      "msg": "El campo service es requerido.",
      "param": "contraindicaciones.service",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "etv.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "poll.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "service.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "cie10.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "covid.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "sexo.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "fac_nacimiento.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "peso.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "estatura.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "edad.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "rango_edad.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "imc.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "procedimiento.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "creatinina.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "value.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "tgf.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "fecha_cx.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "fecha_egreso.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "riesgo_sangrado.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "fecha_inicio_trombo.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "tipo_tto_hx.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "molecula.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "dosis.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "frecuencia.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "dias_tto_hospitalizacion.service.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad service es requerido.",
      "param": "contraindicaciones.service.label",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "etv.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "poll.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "service.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "cie10.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "covid.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "sexo.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "fac_nacimiento.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "peso.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "estatura.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "edad.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "rango_edad.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "imc.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "procedimiento.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "creatinina.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "value.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "tgf.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "fecha_cx.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "fecha_egreso.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "riesgo_sangrado.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "fecha_inicio_trombo.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "tipo_tto_hx.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "molecula.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "dosis.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "frecuencia.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "dias_tto_hospitalizacion.cie10",
      "location": "body"
    },
    {
      "msg": "El campo cie10 es requerido.",
      "param": "contraindicaciones.cie10",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "etv.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "poll.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "service.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "cie10.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "covid.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "sexo.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "fac_nacimiento.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "peso.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "estatura.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "edad.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "rango_edad.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "imc.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "procedimiento.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "creatinina.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "value.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "tgf.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "fecha_cx.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "fecha_egreso.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "riesgo_sangrado.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "fecha_inicio_trombo.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "tipo_tto_hx.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "molecula.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "dosis.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "frecuencia.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "dias_tto_hospitalizacion.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo value de cie10 es requerido.",
      "param": "contraindicaciones.cie10.value",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "etv.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "poll.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "service.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "cie10.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "covid.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "sexo.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "fac_nacimiento.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "peso.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "estatura.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "edad.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "rango_edad.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "imc.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "procedimiento.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "creatinina.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "value.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "tgf.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "fecha_cx.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "fecha_egreso.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "riesgo_sangrado.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "fecha_inicio_trombo.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "tipo_tto_hx.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "molecula.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "dosis.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "frecuencia.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "dias_tto_hospitalizacion.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad code contenido en la propiedad value de cie10 es requerido.",
      "param": "contraindicaciones.cie10.value.code",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "etv.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "poll.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "service.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "cie10.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "covid.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "sexo.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "fac_nacimiento.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "peso.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "estatura.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "edad.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "rango_edad.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "imc.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "procedimiento.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "creatinina.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "value.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "tgf.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "fecha_cx.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "fecha_egreso.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "riesgo_sangrado.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "fecha_inicio_trombo.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "tipo_tto_hx.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "molecula.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "dosis.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "frecuencia.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "dias_tto_hospitalizacion.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo en la propiedad description contenido en la propiedad value de cie10 es requerido.",
      "param": "contraindicaciones.cie10.value.description",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "etv.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "poll.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "service.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "cie10.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "covid.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "sexo.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "fac_nacimiento.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "peso.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "estatura.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "edad.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "rango_edad.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "imc.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "procedimiento.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "creatinina.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "value.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "tgf.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "fecha_cx.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "fecha_egreso.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "riesgo_sangrado.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "fecha_inicio_trombo.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "tipo_tto_hx.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "molecula.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "dosis.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "frecuencia.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "dias_tto_hospitalizacion.covid",
      "location": "body"
    },
    {
      "msg": "El campo covid es requerido.",
      "param": "contraindicaciones.covid",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "etv.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "poll.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "service.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "cie10.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "covid.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "sexo.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "fac_nacimiento.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "peso.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "estatura.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "edad.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "rango_edad.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "imc.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "procedimiento.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "creatinina.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "value.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "tgf.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "fecha_cx.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "fecha_egreso.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "riesgo_sangrado.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "fecha_inicio_trombo.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "tipo_tto_hx.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "molecula.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "dosis.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "frecuencia.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "dias_tto_hospitalizacion.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad covid es requerido.",
      "param": "contraindicaciones.covid.label",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "etv.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "poll.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "service.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "cie10.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "covid.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "sexo.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "fac_nacimiento.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "peso.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "estatura.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "edad.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "rango_edad.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "imc.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "procedimiento.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "creatinina.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "value.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "tgf.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "fecha_cx.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "fecha_egreso.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "riesgo_sangrado.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "fecha_inicio_trombo.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "tipo_tto_hx.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "molecula.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "dosis.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "frecuencia.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "dias_tto_hospitalizacion.sexo",
      "location": "body"
    },
    {
      "msg": "El campo sexo es requerido.",
      "param": "contraindicaciones.sexo",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "etv.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "poll.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "service.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "cie10.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "covid.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "sexo.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "fac_nacimiento.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "peso.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "estatura.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "edad.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "rango_edad.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "imc.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "procedimiento.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "creatinina.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "value.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "tgf.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "fecha_cx.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "fecha_egreso.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "riesgo_sangrado.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "fecha_inicio_trombo.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "tipo_tto_hx.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "molecula.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "dosis.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "frecuencia.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "dias_tto_hospitalizacion.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo fac_nacimiento es requerido.",
      "param": "contraindicaciones.fac_nacimiento",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "etv.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "poll.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "service.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "cie10.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "covid.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "sexo.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "fac_nacimiento.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "peso.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "estatura.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "edad.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "rango_edad.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "imc.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "procedimiento.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "creatinina.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "value.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "tgf.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "fecha_cx.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "fecha_egreso.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "riesgo_sangrado.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "fecha_inicio_trombo.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "tipo_tto_hx.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "molecula.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "dosis.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "frecuencia.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "dias_tto_hospitalizacion.peso",
      "location": "body"
    },
    {
      "msg": "El campo peso es requerido.",
      "param": "contraindicaciones.peso",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "etv.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "poll.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "service.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "cie10.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "covid.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "sexo.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "fac_nacimiento.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "peso.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "estatura.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "edad.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "rango_edad.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "imc.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "procedimiento.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "creatinina.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "value.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "tgf.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "fecha_cx.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "fecha_egreso.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "riesgo_sangrado.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "fecha_inicio_trombo.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "tipo_tto_hx.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "molecula.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "dosis.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "frecuencia.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "dias_tto_hospitalizacion.estatura",
      "location": "body"
    },
    {
      "msg": "El campo estatura es requerido.",
      "param": "contraindicaciones.estatura",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "etv.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "poll.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "service.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "cie10.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "covid.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "sexo.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "fac_nacimiento.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "peso.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "estatura.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "edad.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "rango_edad.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "imc.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "procedimiento.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "creatinina.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "value.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "tgf.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "fecha_cx.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "fecha_egreso.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "riesgo_sangrado.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "fecha_inicio_trombo.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "tipo_tto_hx.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "molecula.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "dosis.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "frecuencia.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "dias_tto_hospitalizacion.edad",
      "location": "body"
    },
    {
      "msg": "El campo edad es requerido.",
      "param": "contraindicaciones.edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "etv.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "poll.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "service.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "cie10.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "covid.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "sexo.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "fac_nacimiento.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "peso.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "estatura.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "edad.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "rango_edad.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "imc.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "procedimiento.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "creatinina.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "value.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "tgf.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "fecha_cx.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "fecha_egreso.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "riesgo_sangrado.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "fecha_inicio_trombo.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "tipo_tto_hx.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "molecula.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "dosis.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "frecuencia.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "dias_tto_hospitalizacion.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo rango_edad es requerido.",
      "param": "contraindicaciones.rango_edad",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "etv.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "poll.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "service.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "cie10.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "covid.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "sexo.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "fac_nacimiento.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "peso.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "estatura.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "edad.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "rango_edad.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "imc.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "procedimiento.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "creatinina.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "value.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "tgf.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "fecha_cx.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "fecha_egreso.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "riesgo_sangrado.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "fecha_inicio_trombo.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "tipo_tto_hx.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "molecula.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "dosis.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "frecuencia.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "dias_tto_hospitalizacion.imc",
      "location": "body"
    },
    {
      "msg": "El campo imc es requerido.",
      "param": "contraindicaciones.imc",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "etv.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "poll.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "service.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "cie10.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "covid.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "sexo.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "fac_nacimiento.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "peso.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "estatura.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "edad.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "rango_edad.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "imc.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "procedimiento.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "creatinina.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "value.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "tgf.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "fecha_cx.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "fecha_egreso.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "riesgo_sangrado.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "fecha_inicio_trombo.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "tipo_tto_hx.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "molecula.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "dosis.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "frecuencia.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "dias_tto_hospitalizacion.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo procedimiento es requerido.",
      "param": "contraindicaciones.procedimiento",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "etv.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "poll.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "service.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "cie10.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "covid.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "sexo.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "fac_nacimiento.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "peso.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "estatura.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "edad.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "rango_edad.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "imc.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "procedimiento.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "creatinina.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "value.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "tgf.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "fecha_cx.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "fecha_egreso.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "riesgo_sangrado.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "fecha_inicio_trombo.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "tipo_tto_hx.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "molecula.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "dosis.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "frecuencia.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "dias_tto_hospitalizacion.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad procedimiento es requerido.",
      "param": "contraindicaciones.procedimiento.label",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "etv.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "poll.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "service.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "cie10.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "covid.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "sexo.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "fac_nacimiento.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "peso.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "estatura.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "edad.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "rango_edad.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "imc.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "procedimiento.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "creatinina.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "value.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "tgf.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "fecha_cx.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "fecha_egreso.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "riesgo_sangrado.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "fecha_inicio_trombo.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "tipo_tto_hx.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "molecula.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "dosis.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "frecuencia.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "dias_tto_hospitalizacion.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo creatinina es requerido.",
      "param": "contraindicaciones.creatinina",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "etv.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "poll.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "service.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "covid.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "sexo.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "fac_nacimiento.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "peso.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "estatura.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "edad.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "rango_edad.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "imc.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "procedimiento.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "creatinina.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "value.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "tgf.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "fecha_cx.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "fecha_egreso.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "riesgo_sangrado.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "fecha_inicio_trombo.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "tipo_tto_hx.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "molecula.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "dosis.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "frecuencia.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "dias_tto_hospitalizacion.value",
      "location": "body"
    },
    {
      "msg": "El campo value es requerido.",
      "param": "contraindicaciones.value",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "etv.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "poll.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "service.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "cie10.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "covid.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "sexo.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "fac_nacimiento.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "peso.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "estatura.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "edad.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "rango_edad.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "imc.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "procedimiento.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "creatinina.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "value.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "tgf.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "fecha_cx.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "fecha_egreso.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "riesgo_sangrado.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "fecha_inicio_trombo.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "tipo_tto_hx.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "molecula.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "dosis.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "frecuencia.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "dias_tto_hospitalizacion.tgf",
      "location": "body"
    },
    {
      "msg": "El campo tgf es requerido.",
      "param": "contraindicaciones.tgf",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "etv.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "poll.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "service.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "cie10.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "covid.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "sexo.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "fac_nacimiento.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "peso.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "estatura.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "edad.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "rango_edad.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "imc.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "procedimiento.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "creatinina.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "value.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "tgf.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "fecha_cx.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "fecha_egreso.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "riesgo_sangrado.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "fecha_inicio_trombo.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "tipo_tto_hx.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "molecula.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "dosis.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "frecuencia.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "dias_tto_hospitalizacion.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_cx es requerido.",
      "param": "contraindicaciones.fecha_cx",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "etv.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "poll.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "service.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "cie10.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "covid.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "sexo.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "fac_nacimiento.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "peso.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "estatura.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "edad.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "rango_edad.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "imc.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "procedimiento.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "creatinina.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "value.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "tgf.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "fecha_cx.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "fecha_egreso.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "riesgo_sangrado.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "fecha_inicio_trombo.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "tipo_tto_hx.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "molecula.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "dosis.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "frecuencia.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "dias_tto_hospitalizacion.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo fecha_egreso es requerido.",
      "param": "contraindicaciones.fecha_egreso",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "etv.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "poll.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "service.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "cie10.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "covid.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "sexo.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "fac_nacimiento.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "peso.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "estatura.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "edad.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "rango_edad.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "imc.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "procedimiento.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "creatinina.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "value.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "tgf.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "fecha_cx.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "fecha_egreso.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "riesgo_sangrado.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "fecha_inicio_trombo.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "tipo_tto_hx.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "molecula.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "dosis.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "frecuencia.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "dias_tto_hospitalizacion.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo riesgo_sangrado es requerido.",
      "param": "contraindicaciones.riesgo_sangrado",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "etv.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "poll.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "service.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "cie10.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "covid.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "sexo.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "fac_nacimiento.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "peso.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "estatura.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "edad.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "rango_edad.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "imc.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "procedimiento.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "creatinina.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "value.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "tgf.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "fecha_cx.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "fecha_egreso.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "riesgo_sangrado.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "fecha_inicio_trombo.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "tipo_tto_hx.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "molecula.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "dosis.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "frecuencia.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "dias_tto_hospitalizacion.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo fecha_inicio_trombo es requerido.",
      "param": "contraindicaciones.fecha_inicio_trombo",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "etv.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "poll.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "service.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "cie10.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "covid.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "sexo.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "fac_nacimiento.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "peso.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "estatura.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "edad.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "rango_edad.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "imc.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "procedimiento.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "creatinina.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "value.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "tgf.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "fecha_cx.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "fecha_egreso.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "riesgo_sangrado.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "fecha_inicio_trombo.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "tipo_tto_hx.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "molecula.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "dosis.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "frecuencia.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "dias_tto_hospitalizacion.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo tipo_tto_hx  es requerido.",
      "param": "contraindicaciones.tipo_tto_hx",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "etv.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "poll.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "service.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "cie10.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "covid.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "sexo.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "fac_nacimiento.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "peso.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "estatura.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "edad.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "rango_edad.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "imc.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "procedimiento.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "creatinina.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "value.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "tgf.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "fecha_cx.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "fecha_egreso.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "riesgo_sangrado.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "fecha_inicio_trombo.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "tipo_tto_hx.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "molecula.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "dosis.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "frecuencia.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "dias_tto_hospitalizacion.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad tipo_tto_hx  es requerido.",
      "param": "contraindicaciones.tipo_tto_hx.label",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "etv.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "poll.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "service.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "cie10.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "covid.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "sexo.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "fac_nacimiento.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "peso.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "estatura.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "edad.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "rango_edad.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "imc.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "procedimiento.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "creatinina.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "value.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "tgf.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "fecha_cx.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "fecha_egreso.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "riesgo_sangrado.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "fecha_inicio_trombo.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "tipo_tto_hx.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "molecula.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "dosis.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "frecuencia.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "dias_tto_hospitalizacion.molecula",
      "location": "body"
    },
    {
      "msg": "El campo molecula es requerido.",
      "param": "contraindicaciones.molecula",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "etv.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "poll.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "service.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "cie10.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "covid.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "sexo.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "fac_nacimiento.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "peso.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "estatura.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "edad.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "rango_edad.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "imc.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "procedimiento.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "creatinina.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "value.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "tgf.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "fecha_cx.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "fecha_egreso.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "riesgo_sangrado.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "fecha_inicio_trombo.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "tipo_tto_hx.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "molecula.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "dosis.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "frecuencia.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "dias_tto_hospitalizacion.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo label contenido en la propiedad molecula  es requerido.",
      "param": "contraindicaciones.molecula.label",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "etv.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "poll.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "service.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "cie10.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "covid.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "sexo.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "fac_nacimiento.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "peso.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "estatura.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "edad.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "rango_edad.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "imc.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "procedimiento.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "creatinina.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "value.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "tgf.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "fecha_cx.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "fecha_egreso.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "riesgo_sangrado.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "fecha_inicio_trombo.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "tipo_tto_hx.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "molecula.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "dosis.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "frecuencia.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "dias_tto_hospitalizacion.dosis",
      "location": "body"
    },
    {
      "msg": "El campo dosis  es requerido.",
      "param": "contraindicaciones.dosis",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "etv.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "poll.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "service.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "cie10.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "covid.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "sexo.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "fac_nacimiento.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "peso.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "estatura.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "edad.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "rango_edad.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "imc.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "procedimiento.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "creatinina.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "value.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "tgf.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "fecha_cx.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "fecha_egreso.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "riesgo_sangrado.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "fecha_inicio_trombo.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "tipo_tto_hx.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "molecula.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "dosis.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "frecuencia.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "dias_tto_hospitalizacion.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo frecuencia es requerido.",
      "param": "contraindicaciones.frecuencia",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "etv.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "poll.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "service.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "cie10.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "covid.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "sexo.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "fac_nacimiento.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "peso.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "estatura.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "edad.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "rango_edad.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "imc.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "procedimiento.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "creatinina.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "value.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "tgf.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "fecha_cx.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "fecha_egreso.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "riesgo_sangrado.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "fecha_inicio_trombo.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "tipo_tto_hx.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "molecula.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "dosis.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "frecuencia.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "dias_tto_hospitalizacion.dias_tto_hospitalizacion",
      "location": "body"
    },
    {
      "msg": "El campo dias_tto_hospitalizacion es requerido.",
      "param": "contraindicaciones.dias_tto_hospitalizacion",
      "location": "body"
    }
  ]
}
}
```




