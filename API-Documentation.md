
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

Esta respuesta contiene los datos registrados en ese momento de los “devices” o “dispositivos” del sistema, mismos que el usuario debe de utilizar como referencia para emitir solicitudes en funciones que requieran el nombre del “device” o “equipo”.


### Función “total_tags”
Esta función se utiliza para poder saber con exactitud la cantidad total de “tags” o “tagnames” registradas en el sistema CloudLoggerSCADA™ por cada “device” o “equipo” y está conformada de la siguiente forma: 
>`https://hostname/api /output/tagsmanager/total_tags`

Un ejemplo de utilización de la función “total_tags” es el siguiente:
>`https://hostname/api/json/tagsmanager/total_tags`

En donde el API REST emitiría la siguiente respuesta: 
>`{"Total tags":445}`

Esta respuesta contiene la cantidad total de “tags” o “tagsnames” del sistema por cada “device” o “equipo”.


### Función "data"
Esta función se utiliza para obtener los valores de todas las propiedades que tiene configurados un “tag” o “tagname” específico, esto incluye: 

   * **tagname:** Tag Asignado en el Sistema
   * **tagvalue:** Valor que tiene actualmente registrado
   * **description:** Contiene la descripción del Tagname
   * **tableindex:** El índice numérico en que está registrado el “tagname”
   * **url:** La ruta única del “Tag”
   * **tagtimestamp:** La fecha y hora en que se registró el ultimo valor (TagValue)
   * **unit:** La unidad en que está registrado determinado Tag
   * **hihi:** El valor configurado para el límite de alarma HIHI
   * **hi:** El valor configurado para el límite de alarma HI
   * **lolo:** El valor configurado para el límite de alarma LOLO
   * **lo:** El valor configurado para el límite de alarma LO
   * **roc:** El valor configurado para el límite de alarma ROC
   * **hi_s:** El estatus de alarma para el límite de alarma HI (Activo=1, No Activo=0)
   * **hihi_s:** El estatus de alarma para el límite de alarma HIHI (Activo=1, No Activo=0)
   * **lo_s:** El estatus de alarma para el límite de alarma LO (Activo=1, No Activo=0)
   * **lolo_s:** El estatus de alarma para el límite de alarma LOLO (Activo=1, No Activo=0)
   * **roc_s:** El estatus de alarma para el límite de alarma ROC (Activo=1, No Activo=0)
   * **status:** El estatus actual del “tag”
   * **target:** El valor en unidades objetivo del tag.
   * **device:** El número de “device” al que se encuentra asociado el “tag”

Toda esta información es la que se utiliza para la operación de los servicios del sistema por todas y cada una de las “tags” existentes en el sistema CloudLoggerSCADA™ y se encuentra disponible en el API REST, este parámetro permite el uso de “,” como separador entre “devices_number_tagname” de tal forma que el usuario en una misma solicitud puede obtener los datos o valores de la cantidad de “devices_number_tagname” que requiera.  La API REST estaría conformada de la siguiente forma: 

>`https://hostname/api/output/tagsmanager/data/device_number_tagname,device_number_tagname`

Un ejemplo de utilización de la función “data” es el siguiente:
>`https://hostname/api/json/tagsmanager/data/device_3_PT_102,device_3_PT_103`

En donde el API REST emitiría la siguiente respuesta: 
>`[{"tagname":"PT_102","tagvalue":"51.43","description":"Presion TR","TableIndex":4568,"URL":"DATOS.Device_3.PT_102","tagtimestamp":"2017-03-27 11:48:49","unit":"Kg\/cm2","hihi":0,"hi":0,"lolo":0,"lo":0,"roc":0,"hi_s":0,"hihi_s":0,"lo_s":0,"lolo_s":0,"roc_s":0,"status":"Normal","device":"3"}]`

Esta respuesta contiene la información y valores registrados por todas y cada una de las propiedades del “tag” configurado por el usuario en la solicitud.


### Función “average”

La función “average” es la que requiere la mayor cantidad de recursos del sistema, derivado de que adquiere todos los datos de un determinado “device_number_tagname” en un determinado periodo de tiempo, lo secciona en intervalos de 1 hora, obtiene el promedio en cada intervalo de 1 hora y devuelve al usuario los resultados. 

La utilización común de la función “average” para algún sistema adicional y/o interface es para generar reportes diversos.

Los parámetros que el usuario debe configurar para hacer uso de la función “average” son los siguientes:
   * **device_number_tagname:** indica el número del “dispositivo” o “device” del sistema así como el nombre del “tagname” o “tag” del cual la solicitud pretende adquirir los datos, ambos valores se concatenan con la siguiente forma: “device_number_tagname” obteniendo lo que sería la ruta única del “tagname” o “tag”, este parámetro permite el uso de “,” como separador entre “devices_number_tagname” de tal forma que el usuario en una misma solicitud puede obtener los datos o valores de la cantidad de “devices_number_tagname” que requiera.

   * **date_time:** indica el tempo de inicio del cual se efectuará la toma de valores para la solicitud, éste deberá de venir con el siguiente formato: Y-m-d_H:M:S (2001-12-13_00:00:00)

Un ejemplo de una solicitud correcta para el módulo “tagsmanager” utilizando la función “average” es el siguiente: 
>`https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/2016-12-13_00:00:00`

En donde el API REST de CloudLoggerSCADA™ devolvería al usuario la siguiente respuesta:
>`{"2016-12-13 00:00:00":{"device_94_via_01":"1562.08","device_90_via_01":"1506.50","device_93_via_01":"1380.35","device_3_via_01":"1607.68"},"2016-12-13 01:00:00":{"device_94_via_01":"1563.11","device_90_via_01":"1504.73","device_93_via_01":"1363.29","device_3_via_01":"1609.18"},"2016-12-13 02:00:00":{"device_94_via_01":"1560.57","device_90_via_01":"1504.88","device_93_via_01":"1362.07","device_3_via_01":"1606.93"},"2016-12-13 03:00:00":{"device_94_via_01":"1563.69","device_90_via_01":"1503.29","device_93_via_01":"1358.10","device_3_via_01":"1605.38"},"2016-12-13 04:00:00":{"device_94_via_01":"1568.17","device_90_via_01":"1502.57","device_93_via_01":"1351.66","device_3_via_01":"1606.24"},"2016-12-13 05:00:00":{"device_94_via_01":"1567.25","device_90_via_01":"1501.93","device_93_via_01":"1349.38","device_3_via_01":"1604.14"},"2016-12-13 06:00:00":{"device_94_via_01":"1570.69","device_90_via_01":"1502.29","device_93_via_01":"1347.68","device_3_via_01":"1604.34"},"2016-12-13 07:00:00":{"device_94_via_01":"1572.04","device_90_via_01":"1502.42","device_93_via_01":"1358.72","device_3_via_01":"1605.76"},"2016-12-13 08:00:00":{"device_94_via_01":"1563.00","device_90_via_01":"1500.93","device_93_via_01":"1371.86","device_3_via_01":"1603.97"},"2016-12-13 09:00:00":{"device_94_via_01":"1563.97","device_90_via_01":"1501.11","device_93_via_01":"1369.66","device_3_via_01":"1602.52"},"2016-12-13 10:00:00":{"device_94_via_01":"1568.07","device_90_via_01":"858.07","device_93_via_01":"1375.24","device_3_via_01":"1604.24"},"2016-12-13 11:00:00":{"device_94_via_01":"1566.54","device_90_via_01":"0.00","device_93_via_01":"1387.03","device_3_via_01":"1606.07"},"2016-12-13 12:00:00":{"device_94_via_01":"1565.55","device_90_via_01":"0.00","device_93_via_01":"1393.83","device_3_via_01":"1606.10"},"2016-12-13 13:00:00":{"device_94_via_01":"1564.86","device_90_via_01":"0.00","device_93_via_01":"1397.62","device_3_via_01":"1607.52"},"2016-12-13 14:00:00":{"device_94_via_01":"1565.24","device_90_via_01":"0.00","device_93_via_01":"1398.61","device_3_via_01":"1608.31"},"2016-12-13 15:00:00":{"device_94_via_01":"1565.43","device_90_via_01":"0.00","device_93_via_01":"1395.36","device_3_via_01":"1609.41"},"2016-12-13 16:00:00":{"device_94_via_01":"1566.38","device_90_via_01":"0.00","device_93_via_01":"1392.79","device_3_via_01":"1609.62"},"2016-12-13 17:00:00":{"device_94_via_01":"1570.43","device_90_via_01":"0.00","device_93_via_01":"1399.00","device_3_via_01":"1610.90"},"2016-12-13 18:00:00":{"device_94_via_01":"1573.96","device_90_via_01":"0.00","device_93_via_01":"1397.41","device_3_via_01":"1612.38"},"2016-12-13 19:00:00":{"device_94_via_01":"1572.22","device_90_via_01":"0.00","device_93_via_01":"1397.63","device_3_via_01":"1610.97"},"2016-12-13 20:00:00":{"device_94_via_01":"1571.00","device_90_via_01":"765.72","device_93_via_01":"1425.82","device_3_via_01":"1610.83"},"2016-12-13 21:00:00":{"device_94_via_01":"1570.25","device_90_via_01":"1501.68","device_93_via_01":"1411.04","device_3_via_01":"1607.93"},"2016-12-13 22:00:00":{"device_94_via_01":"1570.00","device_90_via_01":"1504.71","device_93_via_01":"1386.79","device_3_via_01":"1609.76"},"2016-12-13 23:00:00":{"device_94_via_01":"1567.32","device_90_via_01":"1501.64","device_93_via_01":"1401.79","device_3_via_01":"1607.10"}}`

Por default el API REST de CloudLoggerSCADA™ arroja 24 muestras contando desde la hora establecida en la solicitud hacia la hora actual, es decir 24 horas. 

Utilizando los parámetros opcionales, el usuario puede también acondicionar la cantidad de datos o valores entregados por la función “average” en el API REST de CloudLoggerSCADA™, los parámetros opcionales son los siguientes:

   * **size:** utilizando este parámetro el usuario le indica a la API REST de CloudLoggerSCADA™ la cantidad de muestras que devolverá en la respuesta, este parámetro opcional se utiliza de la siguiente forma:
>`https://hostname/api/output/tagsmanager/average/device_number_tagname,device_number_tagname/date_time/size`

Los valores que el usuario puede utilizar son únicamente numéricos, siendo este un ejemplo de cómo configurar una solicitud al API REST de CloudLoggerSCADA™ utilizando el parámetro opcional “size”:
>`https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/2016-09-10_00:00:00/5`

En donde el API REST de CloudLoggerSCADA™ devolvería al usuario la siguiente respuesta:
>`{"2016-09-10 00:00:00":{"device_94_via_01":"1446.00","device_90_via_01":"1389.93","device_93_via_01":"1298.20"},"2016-09-10 01:00:00":{"device_94_via_01":"1454.34","device_90_via_01":"1390.68","device_93_via_01":"1277.93"},"2016-09-10 02:00:00":{"device_94_via_01":"1463.14","device_90_via_01":"1389.64","device_93_via_01":"1264.79"},"2016-09-10 03:00:00":{"device_94_via_01":"1462.55","device_90_via_01":"1391.00","device_93_via_01":"1264.76"},"2016-09-10 04:00:00":{"device_94_via_01":"1467.52","device_90_via_01":"1389.68","device_93_via_01":"1277.79"}}`

En dicha respuesta el API REST de CloudLoggerSCADA™ únicamente arrojo 5 muestras de cada “device_number_tagname”, tomando como punto inicial la fecha y hora establecidos en el parámetro “date_time”.

La función “average” cuenta con parámetros comodines y son los siguientes:

   * **now:** utilizando este parámetro se obtienen 24 muestras tomando como referencia el tiempo actual de la hora en que el usuario haga la solicitud hacia el pasado. La estructura de la URL utilizando el parámetro “now” es de la siguiente forma:
>`https://hostname/api/output/tagsmanager/average/device_number_tagname,device_number_tagname/now`

   * **yesterday:** utilizando este parámetro se obtienen 24 muestras tomando como referencia que el tiempo de las mismas sería del día anterior al que se haga la solicitud. La estructura de la URL utilizando el parámetro “yesterday” es de la siguiente forma: 
>`https://hostname/api/output/tagsmanager/average/device_number_tagname,device_number_tagname/yesterday`

Un ejemplo de una solicitud utilizando el parámetro comodín “now” es la siguiente: 
>`https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/now`

En donde el API REST de CloudLoggerSCADA™ devolvería al usuario la siguiente respuesta:
>`{"2017-03-24 14:01:59":{"device_94_via_01":"1504.20","device_90_via_01":"1291.77","device_93_via_01":"1482.41","device_3_via_01":"1749.55"},"2017-03-24 15:01:59":{"device_94_via_01":"1504.83","device_90_via_01":"0.00","device_93_via_01":"1447.66","device_3_via_01":"1749.07"},"2017-03-24 16:01:59":{"device_94_via_01":"1508.75","device_90_via_01":"0.00","device_93_via_01":"1446.07","device_3_via_01":"1749.75"},"2017-03-24 17:01:59":{"device_94_via_01":"1513.38","device_90_via_01":"0.00","device_93_via_01":"1434.83","device_3_via_01":"1749.69"},"2017-03-24 18:01:59":{"device_94_via_01":"1519.79","device_90_via_01":"0.00","device_93_via_01":"1431.25","device_3_via_01":"1750.14"},"2017-03-24 19:01:59":{"device_94_via_01":"1511.70","device_90_via_01":"0.00","device_93_via_01":"1407.29","device_3_via_01":"1748.86"},"2017-03-24 20:01:59":{"device_94_via_01":"1511.80","device_90_via_01":"458.38","device_93_via_01":"1451.41","device_3_via_01":"1748.14"},"2017-03-24 21:01:59":{"device_94_via_01":"1512.97","device_90_via_01":"535.69","device_93_via_01":"1452.45","device_3_via_01":"1747.31"},"2017-03-24 22:01:59":{"device_94_via_01":"1507.24","device_90_via_01":"1488.17","device_93_via_01":"1514.21","device_3_via_01":"1744.76"},"2017-03-24 23:01:59":{"device_94_via_01":"1507.45","device_90_via_01":"1493.62","device_93_via_01":"1533.83","device_3_via_01":"1745.86"},"2017-03-25 00:01:59":{"device_94_via_01":"1505.00","device_90_via_01":"1493.32","device_93_via_01":"1539.54","device_3_via_01":"1745.48"},"2017-03-25 01:01:59":{"device_94_via_01":"1504.39","device_90_via_01":"1491.62","device_93_via_01":"1548.28","device_3_via_01":"1744.79"},"2017-03-25 02:01:59":{"device_94_via_01":"1500.17","device_90_via_01":"1489.28","device_93_via_01":"1552.43","device_3_via_01":"1743.90"},"2017-03-25 03:01:59":{"device_94_via_01":"1494.52","device_90_via_01":"1490.59","device_93_via_01":"1526.38","device_3_via_01":"1741.48"},"2017-03-25 04:01:59":{"device_94_via_01":"1490.79","device_90_via_01":"1490.17","device_93_via_01":"1509.72","device_3_via_01":"1739.76"},"2017-03-25 05:01:59":{"device_94_via_01":"1494.81","device_90_via_01":"1490.88","device_93_via_01":"1546.64","device_3_via_01":"1740.57"},"2017-03-25 06:01:59":{"device_94_via_01":"1495.83","device_90_via_01":"1491.90","device_93_via_01":"1509.03","device_3_via_01":"1740.79"},"2017-03-25 07:01:59":{"device_94_via_01":"1496.62","device_90_via_01":"1492.93","device_93_via_01":"1507.52","device_3_via_01":"1742.93"},"2017-03-25 08:01:59":{"device_94_via_01":"1493.76","device_90_via_01":"1493.79","device_93_via_01":"1504.90","device_3_via_01":"1744.69"},"2017-03-25 09:01:59":{"device_94_via_01":"1494.36","device_90_via_01":"1494.69","device_93_via_01":"1497.32","device_3_via_01":"1745.89"},"2017-03-25 10:01:59":{"device_94_via_01":"1495.96","device_90_via_01":"1494.59","device_93_via_01":"1496.17","device_3_via_01":"1748.38"},"2017-03-25 11:01:59":{"device_94_via_01":"1497.03","device_90_via_01":"1495.28","device_93_via_01":"1443.07","device_3_via_01":"1751.10"},"2017-03-25 12:01:59":{"device_94_via_01":"1495.59","device_90_via_01":"1495.31","device_93_via_01":"1384.93","device_3_via_01":"1754.14"},"2017-03-25 13:01:59":{"device_94_via_01":"1505.34","device_90_via_01":"1461.03","device_93_via_01":"1439.96","device_3_via_01":"1753.93"}}`


El parámetro “now” no requiere su rigurosa utilización, es decir que una solicitud valida utilizando el parámetro “now” podría ser de la siguiente forma: 
>`https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/`

Sin embargo, si el usuario desea utilizar el parámetro “size” deberá entonces de utilizar rigurosamente el parámetro “now”, siendo este un ejemplo de su utilización en conjunto:
>`https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/now/5`

En respuesta esta solicitud el API REST de CloudLoggerSCADA™, arrojaría la siguiente respuesta: 
>`{"2017-03-25 09:06:04":{"device_94_via_01":"1494.41","device_90_via_01":"1494.67","device_93_via_01":"1497.17","device_3_via_01":"1745.90"},"2017-03-25 10:06:04":{"device_94_via_01":"1496.04","device_90_via_01":"1494.62","device_93_via_01":"1495.48","device_3_via_01":"1748.62"},"2017-03-25 11:06:04":{"device_94_via_01":"1497.07","device_90_via_01":"1495.17","device_93_via_01":"1439.14","device_3_via_01":"1751.31"},"2017-03-25 12:06:04":{"device_94_via_01":"1495.83","device_90_via_01":"1495.38","device_93_via_01":"1385.97","device_3_via_01":"1754.24"},"2017-03-25 13:06:04":{"device_94_via_01":"1505.93","device_90_via_01":"1459.00","device_93_via_01":"1439.96","device_3_via_01":"1753.93"}}`

Esta respuesta contiene 5 muestras promedio por hora de los “device_number_tagname” establecidos por el usuario, partiendo del tiempo actual hacia el pasado inmediato.