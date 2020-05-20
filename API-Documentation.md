
# CloudLoggerSCADA™ API REST  v.1.0 alpha
***
## Introducción
<div style="text-align: justify"> El **API REST de CloudLoggerSCADA™** es un servicio que consulta los datos de variables, dispositivos, tags, configuraciones, reportes, coordenadas entre otros, desde sistema **CloudLoggerSCADA™** utilizando una solicitud HTTP o HTTPS tipo GET (leer y consultar). 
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

### Hola Mundo con el API REST de CloudLoggerSCADA™ (Función “check_system”)
El “Hola Mundo” o función “check_system”, es la solicitud inicial rigurosa que debe de hacer aquel usuario o desarrollador que desee utilizar el API REST de CloudLoggerSCADA™ y está conformada de la siguiente forma: 
>`https://hostname/api/output/tagsmanager/check_system`

Un ejemplo de una solicitud al API REST del Hola Mundo sería:
>`https://hostname/api/json/tagsmanager/check_system`

En donde el API REST emitiría la siguiente respuesta: 
>`{"CLOUDLOGGERSCADA™ INSTALLED":{"version":"1.0 alpha"}}`

El Hola Mundo del API REST de CloudLoggerSCADA™ básicamente devuelve al usuario el estado del sistema y la versión que está ejecutándose. La versión del API REST del CloudLoggerSCADA™ actual es la: “1.0 alpha”.

### Función “tag_list”
La función “tag_list” se debe de utilizar como punto de partida para comenzar alguna integración y/o interface hacia el sistema CloudLoggerSCADA™ por medio del API REST. Lo primero que debe de conocer el usuario es el universo de “tags” o “tagsname” con las que cuenta el sistema CloudLoggerSCADA™. Esta solicitud se conforma de la siguiente manera: 
>`https://hostname/api/output/tagsmanager/tag_list`

Un ejemplo de utilización de la función “tag_list” es el siguiente: 
>`https://hostname/api/json/tagsmanager/tag_list`

En donde el API REST emitiría la siguiente respuesta: 
>`{"PT_102":{"TableIndex":4622,"URL":"DATOS.Device_8.PT_102","device":8,"tagname":"PT_102","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"74.41","alias":"Topen 3 JOB 412484","description":"Presion TR","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PT_101":{"TableIndex":4623,"URL":"DATOS.Device_8.PT_101","device":8,"tagname":"PT_101","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"24.77","alias":"Topen 3 JOB 412484","description":"Presion TP","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PT_103":{"TableIndex":4624,"URL":"DATOS.Device_8.PT_103","device":8,"tagname":"PT_103","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"20.56","alias":"Topen 3 JOB 412484","description":"Presion LDD","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"VIA_01":{"TableIndex":4715,"URL":"MG.Device_30.VIA_01","device":30,"tagname":"VIA_01","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"933","alias":"Castarrical","description":"Velocidad del Motor","unit":"RPM","hihi":2000,"hihi_s":0,"hi":1500,"hi_s":0,"lo":400,"lo_s":0,"lolo":0,"lolo_s":0,"roc":20,"roc_s":0,"status":"Normal"},"PIA_12":{"TableIndex":4629,"URL":"DATOS.Device_8.PIA_12","device":8,"tagname":"PIA_12","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"19.05","alias":"Topen 3 JOB 412484","description":"Presion de Succion","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PIA_05":{"TableIndex":4630,"URL":"DATOS.Device_8.PIA_05","device":8,"tagname":"PIA_05","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"73.53","alias":"Topen 3 JOB 412484","description":"Presion de la Descarga","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FIA_02":{"TableIndex":4631,"URL":"DATOS.Device_8.FIA_02","device":8,"tagname":"FIA_02","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"2.51","alias":"Topen 3 JOB 412484","description":"Flujo de Gas Inyectado","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FIA_01":{"TableIndex":4632,"URL":"DATOS.Device_8.FIA_01","device":8,"tagname":"FIA_01","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"16","alias":"Topen 3 JOB 412484","description":"Flujo de Gas Producido","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PIA_10":{"TableIndex":4633,"URL":"DATOS.Device_8.PIA_10","device":8,"tagname":"PIA_10","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"20.52","alias":"Topen 3 JOB 412484","description":"Presion de Separacion","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TIA_10":{"TableIndex":4634,"URL":"DATOS.Device_8.TIA_10","device":8,"tagname":"TIA_10","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"35","alias":"Topen 3 JOB 412484","description":"Temperatura de Succion","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TIA_03":{"TableIndex":4635,"URL":"DATOS.Device_8.TIA_03","device":8,"tagname":"TIA_03","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"49","alias":"Topen 3 JOB 412484","description":"Temperatura de Descarga","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TT_103":{"TableIndex":4625,"URL":"DATOS.Device_8.TT_103","device":8,"tagname":"TT_103","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"25.13","alias":"Topen 3 JOB 412484","description":"Temperatura LDD","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FIA_03":{"TableIndex":4651,"URL":"Usertags.Device_9.FIA_03","device":9,"tagname":"FIA_03","tagtimestamp":"2017-03-27 11:17:35","tagvalue":"45.2","alias":"Jolote 21-C - JOB 412556","description":"Flujo Instantaneo de Aceite","unit":"BPH","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"N\/A":{"TableIndex":4627,"URL":"DATOS.Device_8.SPARE_82","device":8,"tagname":"N\/A","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"0","alias":"Topen 3 JOB 412484","description":"N\/A","unit":"N\/A","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PIA_01":{"TableIndex":4505,"URL":"DATOS.Device_98.PIA_01","device":98,"tagname":"PIA_01","tagtimestamp":"2017-02-23 13:34:11","tagvalue":"0","alias":"Ayocote 27","description":"Presion del Manifold","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PIA_08":{"TableIndex":4636,"URL":"DATOS.Device_8.PIA_08","device":8,"tagname":"PIA_08","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"106","alias":"Topen 3 JOB 412484","description":"Presion FM Turbine","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PD_200":{"TableIndex":4725,"URL":"MG.Device_30.PD_200","device":30,"tagname":"PD_200","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"33.25","alias":"Castarrical","description":"Presion Diferencial (GC)","unit":"Inch H2O","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PD_100":{"TableIndex":4720,"URL":"MG.Device_30.PD_100","device":30,"tagname":"PD_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"156","alias":"Castarrical","description":"Presion Diferencial (D)","unit":"Inch H2O","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"ETM_100":{"TableIndex":4716,"URL":"MG.Device_30.ETM_100","device":30,"tagname":"ETM_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"30903","alias":"Castarrical","description":"Tiempo de Operacion","unit":"H","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"ESD_100":{"TableIndex":4717,"URL":"MG.Device_30.ESD_100","device":30,"tagname":"ESD_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"1","alias":"Castarrical","description":"Codigo de Paro","unit":"-","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TT_300":{"TableIndex":4714,"URL":"MG.Device_30.TT_300","device":30,"tagname":"TT_300","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"0","alias":"Castarrical","description":"Temperatura Succion General","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TT_200":{"TableIndex":4723,"URL":"MG.Device_30.TT_200","device":30,"tagname":"TT_200","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"0","alias":"Castarrical","description":"Temperatura (GC)","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TT_100":{"TableIndex":4718,"URL":"MG.Device_30.TT_100","device":30,"tagname":"TT_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"103.5","alias":"Castarrical","description":"Temperatura (D)","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PT_300":{"TableIndex":4713,"URL":"MG.Device_30.PT_300","device":30,"tagname":"PT_300","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"0","alias":"Castarrical","description":"Presion de Succion General","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PS_200":{"TableIndex":4724,"URL":"MG.Device_30.PS_200","device":30,"tagname":"PS_200","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"82","alias":"Castarrical","description":"Presion Estatica (GC)","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PS_100":{"TableIndex":4719,"URL":"MG.Device_30.PS_100","device":30,"tagname":"PS_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"824","alias":"Castarrical","description":"Presion Estatica (D)","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_103":{"TableIndex":4596,"URL":"shishito.Device_24.FQI_103","device":24,"tagname":"FQI_103","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"4.16","alias":"Shishito 4","description":"Flujo Acumulado Dia Anterior (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_102":{"TableIndex":4597,"URL":"shishito.Device_24.FQI_102","device":24,"tagname":"FQI_102","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"925.22","alias":"Shishito 4","description":"Flujo Acumulado Total (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_101":{"TableIndex":4722,"URL":"MG.Device_30.FQI_101","device":30,"tagname":"FQI_101","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"1.71","alias":"Castarrical","description":"Flujo Acumulado Dia (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_100":{"TableIndex":4721,"URL":"MG.Device_30.FQI_100","device":30,"tagname":"FQI_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"7.34","alias":"Castarrical","description":"Flujo Volumetrico (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_203":{"TableIndex":4592,"URL":"shishito.Device_24.FQI_203","device":24,"tagname":"FQI_203","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"0","alias":"Shishito 4","description":"Flujo Acumulado Dia Anterior (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_202":{"TableIndex":4593,"URL":"shishito.Device_24.FQI_202","device":24,"tagname":"FQI_202","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"0","alias":"Shishito 4","description":"Flujo Acumulado Total (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_201":{"TableIndex":4727,"URL":"MG.Device_30.FQI_201","device":30,"tagname":"FQI_201","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"0.12","alias":"Castarrical","description":"Flujo Acumulado Dia (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_200":{"TableIndex":4726,"URL":"MG.Device_30.FQI_200","device":30,"tagname":"FQI_200","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"0.24","alias":"Castarrical","description":"Flujo Volumetrico (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TOT_101":{"TableIndex":4667,"URL":"Usertags.Device_99.TOT_101","device":99,"tagname":"TOT_101","tagtimestamp":"2017-03-27 11:16:50","tagvalue":"40.14","alias":"Totalizados Contrato MG","description":"Volumen de Gas Manejado","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"}}`

Esta respuesta contiene los datos registrados en ese momento de los “tags” o “tagnames” del sistema, mismos que el usuario debe de utilizar como referencia para emitir solicitudes en funciones que requieran el nombre del “tag” o “tagname”.

### Función “device_list”
Esta función es también elemental en el diseño inicial de un sistema y/o interface empleando el API REST de CloudLoggerSCADA™, es necesario que el usuario conozca la cantidad de “devices” o “equipos” registrados en el Sistema CloudLoggerSCADA™ y está conformada de la siguiente forma: 
>`https://hostname/api/output/tagsmanager/device_list`

Un ejemplo de utilización de la función “device_list” es el siguiente:
>`https://hostname/api/json/tagsmanager/device_list`

En donde el API REST emitiría la siguiente respuesta:
>`{"Sini 3 - JOB 30553":{"deviceID":93},"Sini 6 - JOB 30550":{"deviceID":94},"Sen 138 - JOB 30551":{"deviceID":86},"Sen 118 - JOB 30552":{"deviceID":90},"Shishito 91":{"deviceID":97},"Pache 1":{"deviceID":63},"Pache 21 - JOB 412554":{"deviceID":51},"Pache 23":{"deviceID":64},"Puerto Ceiba 107 - JOB 412604":{"deviceID":46},"Puerto Ceiba 112 - JOB 412607":{"deviceID":45},"Bricol 2DL - 412559":{"deviceID":7},"Bricol 2DL (200 HP) - JOB 30555":{"deviceID":79},"Rabasa 4":{"deviceID":23},"Rabasa 3":{"deviceID":22},"Rabasa 2":{"deviceID":21},"Ayocote 27":{"deviceID":98},"Chipilin 3 - JOB 412558":{"deviceID":15},"Palangre 1 - JOB 412560":{"deviceID":76},"Jolote 21-C - JOB 412556":{"deviceID":9},"Jolote 101":{"deviceID":82},"Bellota 73 - JOB 30557":{"deviceID":3},"Shishito 5":{"deviceID":25},"Shishito 4":{"deviceID":24},"Topen 3 JOB 412484":{"deviceID":8},"Ogarrio":{"deviceID":26},"Totalizados Contrato MG":{"deviceID":99},"Soldados":{"deviceID":27},"Brillante":{"deviceID":28},"Artesa":{"deviceID":29},"Castarrical":{"deviceID":30}}`

