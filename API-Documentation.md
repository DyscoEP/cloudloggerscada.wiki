
# CloudLoggerSCADA™ API REST  v.1.0 alpha
***
## Introducción
El **API REST de CloudLoggerSCADA™** es un servicio que consulta los datos de variables, dispositivos, tags, configuraciones, reportes, coordenadas entre otros, desde sistema **CloudLoggerSCADA™** utilizando una solicitud HTTP o HTTPS tipo GET (leer y consultar).
Las operaciones disponibles para la utilización del API REST son:
* GET (Leer y Consultar)

### Público
Este documento está orientado a desarrolladores de sitios web y aplicaciones móviles que deseen incorporar los datos adquiridos y registrados en tiempo real por la plataforma de software SCADA CloudLogger a sus aplicaciones, sitios web, sistemas ERP o similares.

### Solicitudes de Indicaciones
Una solicitud de **CloudLoggerSCADA™** API REST debe respetar la siguiente forma:
>`https://hostname/api/output/module/function/device_number_tagname/aditional?parameters`

Donde “hostname” es la dirección IP donde reside el sistema CloudLoggerSCADA™ y “output” es el formato de la respuesta, que puede ser cualquiera de los siguientes valores:
* **json** (recomendado)indica el formato de salida en JavaScript Object Notation (JSON). 
* **array** indica el formato de salida en un arreglo (recomendado para graficar datos y/o generar reportes).
* **html** indica el formato de salida como HTML  (HyperText Markup Languaje) (recomendado para manejo de información vía correo).

En algunos sistemas específicos la URL del sistema CloudLoggerSCADA™ puede variar y no encontrarse directamente en el directorio raíz del “hostname”, en estos casos, la URL tiene la siguiente forma: 
>`https://hostname/folder_name/api/output/module/function/device_number_tagname/aditional?parameters`

Para estos casos, se toma como “hostname”, la ruta completa para iniciar sesión en el sistema, que sería:

>`https://hostname/folder_name/`

Se recomienda la utilización de HTTPS en aplicaciones que incluyan solicitud de datos de producción, reportes y/o ubicaciones. Por default el formato y la operación de CloudLoggerSCADA™ en protocolo HTTP, sin embargo, a solicitud del cliente y/o usuario se puede hacer una actualización para migrar a HTTPS (con costo adicional si el volumen de datos es inferior a 1,000,000 KB facturados mensuales). La solicitud de CloudLoggerSCADA™ API REST con protocolo HTTPS es de la siguiente forma:

>`https://hostname/api/output/module/function/device_number_tagname/aditional?parameters`

Los formatos de respuesta son los mismos utilizados en formato HTTP así como los parámetros de la Solicitud.

Las direcciones URL de la API REST de CloudLoggerSCADA™ están restringidas a aproximadamente 2,000 caracteres, después de la codificación de la URL. Dado que algunas direcciones URL de CloudLoggerSCADA™ API REST pueden contener muchos “Equipos” o “Devices” así como “Tags” o “TagNames”, debes de tener en cuenta este límite al construir tus direcciones URL, en adelante concatenaremos tanto los “Device_number” como los “tagnames”, siendo utilizados en el API REST de CloudLoggerSCADA™ de la siguiente forma: “device_number_tagname”.
***
## Parámetros de la Solicitud
Algunos parámetros son obligatorios y otros opcionales. Como es norma en las direcciones URL, todos los parámetros se separan con el carácter de Y comercial (&) en los casos donde aplique. A continuación, se proporciona una lista de los parámetros y sus posibles valores.

### Parámetros Obligatorios
**module:** indica el módulo utilizado para la solicitud, estos pueden ser, dependiendo el tipo de datos requeridos por el usuario los siguientes:

   * **tagsmanager-** Entrega al usuario valores de determinados devices / tags de un intervalo específico de tiempo

   * **informes-** Entrega al usuario la URL de un reporte generado con gráficos y tablas de valores determinados devices de un intervalo específico de tiempo.

Los parámetros obligatorios son requeridos para obtener una respuesta válida del API REST de **CloudLoggerSCADA™**, así como su correcta configuración, cada parámetro obligatorio tiene su configuración y parámetros adicionales para crear una solicitud válida a la API REST de **CloudLoggerSCADA™** y obtener una respuesta adecuada.

Todas las solicitudes no válidas hechas a la API REST de **CloudLoggerSCADA™**, no recibirán respuesta sin embargo en algunos casos, el usuario puede obtener por respuesta:

- Tablas HTML sin contenido
- Brackets: []
- Arreglos vacíos: array(0){}

Estas respuestas regularmente las emite el API REST de **CloudLoggerSCADA™** cuando el usuario hace una solicitud no válida o una solicitud con parámetros incompletos o una solicitud con una fecha en el futuro.

***
## Parámetros de Configuración de Módulos (module)
Cada módulo cuenta con parámetros definidos para su configuración, por lo que el usuario deberá de utilizar dichos parámetros para poder emitir solicitudes validas a la API REST de **CloudLoggerSCADA™**.

### Módulo: "tagsmanager"
Las solicitudes para el módulo de “tagsmanager” deben de llevar la siguiente estructura: 
>`https://hostname/api/output/tagsmanager/function/device_number_tagname,device_number_tagname/date_hour`

En donde:
output: determina el formato de salida en que el API REST de CloudLoggerSCADA™ emitirá los valores que puede ser:
   *json
   *array
   *html

### Funciones Disponibles en Módulo “tagsmanager”
El Parámetro FUNCTION establece las funciones con las que cuenta el modulo, dependiendo el tipo o clase de información que el usuario requiera del sistema CloudLoggerSCADA™, la funciones con las que actualmente se cuenta son las siguientes:
* **check_system –** esta función es utilizada por el API REST para comprobar la versión existente y funcionalidad de la plataforma de Software CloudLoggerSCADA™ también conocida como “Hola Mundo”.
* **tag_list –** esta función permite el usuario conocer las “tags” o “tagnames” que estan registradas en ese momento en el sistema CloudLoggerSCADA™.
* **device_list –** esta función permite al usuario conocer los “devices” o “dispositivos” registrado en ese momento en el sistema CloudLoggerSCADA™.
* **total_tags** – utilizando esta función el usuario puede obtener el total numérico de “tags” o “tagnames” registrados en el sistema.
* **data –** en donde el API REST de CloudLoggerSCADA™ emite todos los parámetros o datos de configuración de uno o múltiples “device_number_tagname”.
* **average –** en donde el API REST de CloudLoggerSCADA™ emite valores promediados e intervalos de 1 hora de uno o múltiples “device_number_tagname”.
* **realtime –** en donde el API REST de CloudLoggerSCADA™ emite valores en tiempo real registrados en un lapso por default de 24 horas, es decir todos los valores registrados en el sistema de uno o múltiples “device_number_tagname”.
* **alarms –** con esta función el usuario obtiene una lista de alarmas registradas en ese momento en el sistema CloudLoggerSCADA™.
