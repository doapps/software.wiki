#
# API Design Guidelines

En el siguiente documento detallamos el estándar que usamos para diseñar nuestras APIs RESTful, para ello detallaremos las reglas y convenciones usadas en el desarrollo de nuestras APIs.

Si desean sugerir mejoras o solicitar ejemplos extras puedes dejar un issue indicándolo.

**HTTP Methods**

| **HTTP Method** | **Description** |
| --- | --- |
| GET | Para obtener un recurso o listar un arreglo de recursos. |
| POST | Para crear un recurso o ejecutar una operación compleja. |
| PUT | Para actualizar un recurso. |
| DELETE | Para eliminar un recurso. |
| PATCH | Para actualizar un recurso de forma parcial. |

**HTTP Status Code**

| **Rango** | **Descripción** |
| --- | --- |
| 2xx | Ejecución exitosa. |
| 4xx | Hubo problemas con la petición. |
| 5xx | Error del servidor. |

**HTTP Status Code**

| **Status Code** | **Description** |
| --- | --- |
| 200 OK | Generic successful execution. |
| 201 Created | Used as a response to POST method execution to indicate successful creation of a resource. If the resource was already created (by a previous execution of the same method, for example), then the server should return status code 200 OK. |
| 202 Accepted | Used for asynchronous method execution to specify the server has accepted the request and will execute it at a later time. For more details, please refer [Asynchronous Operations](https://github.com/paypal/api-standards/blob/master/patterns.md#asynchronous-operations). |
| 204 No Content | The server has successfully executed the method, but there is no entity body to return. |
| 400 Bad Request | The request could not be understood by the server. Use this status code to specify:
- The data as part of the payload cannot be converted to the underlying data type.
- The data is not in the expected data format.
- Required field is not available.
- Simple data validation type of error.
 |
| 401 Unauthorized | The request requires authentication and none was provided. Note the difference between this and 403 Forbidden. |
| 403 Forbidden | The client is not authorized to access the resource, although it may have valid credentials. API could use this code in case business level authorization fails. For example, accound holder does not have enough funds. |
| 404 Not Found | The server has not found anything matching the request URI. This either means that the URI is incorrect or the resource is not available. For example, it may be that no data exists in the database at that key. |
| 405 Method Not Allowed | The server has not implemented the requested HTTP method. This is typically default behavior for API frameworks. |
| 406 Not Acceptable | The server MUST return this status code when it cannot return the payload of the response using the media type requested by the client. For example, if the client sends an Accept: application/xml header, and the API can only generate application/json, the server MUST return 406. |
| 415 Unsupported Media Type | The server MUST return this status code when the media type of the request&#39;s payload cannot be processed. For example, if the client sends a Content-Type: application/xml header, but the API can only accept application/json, the server MUST return 415. |
| 422 Unprocessable Entity | The requested action cannot be performed and may require interaction with APIs or processes outside of the current request. This is distinct from a 500 response in that there are no systemic problems limiting the API from performing the request. |
| 429 Too Many Requests | The server must return this status code if the rate limit for the user, the application, or the token has exceeded a predefined value. Defined in Additional HTTP Status Codes [RFC 6585](https://tools.ietf.org/html/rfc6585). |
| 500 Internal Server Error | This is either a system or application error, and generally indicates that although the client appeared to provide a correct request, something unexpected has gone wrong on the server. A 500 response indicates a server-side software defect or site outage. 500 SHOULD NOT be utilized for client validation or logic error handling. |
| 503 Service Unavailable | The server is unable to handle the request for a service due to temporary maintenance. |

**Status Code permitidos por cada método HTTP**

| **Status Code** | **200 Success** | **201 Created** | **202 Accepted** | **204 No Content** | **400 Bad Request** | **404 Not Found** | **422 Unprocessable Entity** | **500 Internal Server Error** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GET | X |   |   |   | X | X | X | X |
| POST | X | X | X |   | X | X | X | X |
| PUT | X |   | X | X | X | X | X | X |
| PATCH | X |   |   | X | X | X | X | X |
| DELETE | X |   |   | X | X | X | X | X |

Autenticación

Usando token, en el header ira

curl -H &#39;Authorization: **token&#39;**

Errores

Para manejar errores el status lo detectara la libreria que se use y solo contendra un mensaje que indique el error

{
   &quot;message&quot;: &quot;Not Found&quot;
}

Validación

Para las validaciones se mandará un mensaje de error indicando los errores encontrados

{
  &quot;message&quot;: &quot;Validation Failed&quot;,
  &quot;errors&quot;: [
    {
      &quot;message&quot;: &quot;Field is not valid&quot;
    },
    {
      &quot;message&quot;: &quot;OtherField is already used&quot;
    }
  ]
}

Consultas

Tipos de consultas

- GET - To retrieve a resource or a collection of resources
- POST - To create a resource
- PATCH - To modify a resource\*
- PUT - To set a resource\*
- DELETE - To delete a resource

Para un modelo en general

Supongamos dos modelos Autores y Libros con las siguientes relaciones

1. Un Autor tiene varios Libros
2. Un libro tiene varios Autores



| HTTP | Endpoint | Accion |
| --- | --- | --- |
| GET | /autores | Obtener todos los autores |
| POST | /autores | Crear un autor |
| GET | /autores/123 | Obtener el autor con el id: 123 |
| PATCH | /autores/123 | Modificar el autor con el id: 123 |
| DELETE | /autores/123 | Borrar el autor con el id: 123 |
| GET | /autores/123/libros | Obtener los libros del autor con id: 123 |
|   |   |   |

Respuestas

Hay dos tipos de respuestas, si es un solo &#39;elemento&#39; sera un objeto

{
  &quot;field1&quot;: &quot;value&quot;,
  &quot;field2&quot;: true,
  &quot;field3&quot;: []
}

Si son varios entonces sera un array de objetos

[
  {
    &quot;field1&quot;: &quot;value&quot;,
    &quot;field2&quot;: true,
    &quot;field3&quot;: []
  },
  {
    &quot;field1&quot;: &quot;another value&quot;,
    &quot;field2&quot;: false,
    &quot;field3&quot;: []
  }
]

HTTP status code

Success codes:

- 200 OK - Request succeeded. Response included

Error codes:

- 400 Bad Request - Para errores no especificados
- 401 Unauthorized - fallo de autenticacion o credenciales invalidas (token)
- 403 Forbidden - No hay permisos para realizar la accion
- 404 Not Found - Resource not found
- 500 - An internal server error occured

Seleccionar campos

Aveces no quieres que llegue toda la informacion sino solo algunas especificas, para seleccionar campos se usaria el query &#39;fields&#39;

/autores?fields=id,name

[
  {
    &quot;id&quot;: &quot;123&quot;,
    &quot;nombre&quot;: &quot;Cesar Vallejo&quot;
  },
  {
    &quot;id&quot;: &quot;124&quot;,
    &quot;field2&quot;: &quot;Mario Vargas LLosa&quot;
  }
]

Filtrar por campo

Si quieres realizar un filtro en la seleccion de la informacion se usa el campo como query

GET /autores?activo=true → Retorna los autores que que tienes el campo &#39;activo&#39; como true

Embedding

Aveces hay informacion que esta muy entrecruzada y para obtenerla se necesita hacer varias consultas para evitar esto se puede usar el query &#39;embed&#39; informando el campo a afectar

GET /api/v1/tickets/543abc? **embed=labels,categorias**

{
  &quot;id&quot;: &quot;543add&quot;,
  &quot;type&quot;: &quot;email&quot;,
  &quot;label\_ids&quot;: [&quot;123abc&quot;, &quot;234bcd&quot;],
  &quot;labels&quot;: [
    {
      &quot;id&quot;: &quot;123abc&quot;,
      &quot;name&quot;: &quot;Refund&quot;
    },
    {
      &quot;id&quot;: &quot;234bcd&quot;,
      &quot;name&quot;: &quot;VIP&quot;
    }
  ],
   **... other ticket fields ...**
}

Paginación

Para la paginacion se deben usar dos query &#39;per\_page&#39; que indica la cantidad de informacion que vendra y &#39;page&#39; que indica la pagina

GET /api/v1/tickets? **per\_page=15&amp;page=2**

Ordenamiento

Para el ordemiento se usa el query &#39;sort&#39; e indicaras el campo donde por donde se ordenara, por defecto es descendiente pero si quieres que sea acendente agregar un &#39;-&#39; en el campo

GET /api/v1/tickets? **sort=updatedAt,desc**



Fuente:

[https://github.com/paypal/api-standards/blob/master/api-style-guide.md](https://github.com/paypal/api-standards/blob/master/api-style-guide.md)