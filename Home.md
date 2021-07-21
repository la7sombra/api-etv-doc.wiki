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

realm: 3af1acc1-02c2-11eb-8967-1baaf9b822a3

client_id: 3af1acc0-02c2-11eb-8967-1baaf9b822a3

client_secret: 41544ec1-02c1-11eb-9ea3-e95ca094bbcb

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
    
                recibio_tto_etv: boolean;

                requiere_tto_etv_farcologico: boolean;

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
| procedimiento| object | ```json  {"label":"string", "value":"Number"} ``` |  Consumir servicio tipo Get del api  [/administrator/api/v1/medical-procedures](../wiki/Procedimientos) |
| creatinina| string| "Si" o "No" | Responde a la pregunta: ¿Tiene creatinina el paciente? | 
| value| number| 32 | Responde al valor de la creatinina |
| tgf| number| 32 | Responde al valor de la tasa de filtración glomerular |
| fecha_cx| date| "27/10/1988" | Responde a la pregunta: ¿Fecha de nacimiento? | 
| fecha_egreso| date| "27/10/1988" | Responde a la pregunta: ¿Fecha de nacimiento? | 
| riesgo_sangrado| string| "Bajo", "Medio", "Alto" | Responde a la pregunta: ¿Riesgo de sangrado? | 
| fecha_inicio_trombo| date| "27/10/1988" | Responde a la pregunta: ¿Fecha en que inició la tromboprofilaxis? | 
| tipo_tto_hx| object | ```json  {"label":"string"} ``` posibles valores para label "Farmacológico", "No Farmacológico"| Responde a la pregunta: ¿Tipo de tratamiento hospitalario? |
| molecula| object | ```json  {"label":"string"} ``` posibles valores para label nombre de la molécula utilizando nomenclatura camel case| Responde a la pregunta: ¿Qué molécula se uso para el tratamiento? |
| recibio_tto_etv| boolean| true o false | El paciente recibió tratamiento para la prevención de trombosis|
| requiere_tto_etv_farcologico| boolean| true o false | El paciente requiere de tratamiento farmacológico para la prevención de trombosis|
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

