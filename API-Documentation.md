



# CloudLoggerSCADA™ API REST
# v.1.0 alpha


 

# Actualizaciones

FECHA	CONCEPTO	ACTUALIZADO POR:	REVISIÓN	REVISADO POR:
19/04/2017	Especificación Inicial	Esteban Valles Sánchez	13	Esteban Valles Sánchez
05/08/2017	Adición del módulo “Informes”.	Jovan Ponce Vázquez	14	Esteban Valles Sánchez
08/08/2017	Adición de la función “tags” en el módulo “tagsmanager”.	Jovan Ponce Vázquez	15	Esteban Valles Sánchez
08/08/2017	Adición de la función “GPS” en el módulo “tagsmanager”.	Jovan Ponce Vázquez	16	Esteban Valles Sánchez
05/09/2017	Actualización formato de salida en la función “tags”  del módulo “tagsmanager” usando el parámetro dt.	Jovan Ponce Vázquez	17	Esteban Valles Sánchez
23/04/2018	Adición de la función “EXCEL” en el módulo “Informes”	Jovan Ponce Vázquez	18	Esteban Valles Sánchez




 
Introducción
El API REST de CloudLoggerSCADA™ es un servicio que consulta los datos de variables, dispositivos, tags, configuraciones, reportes, coordenadas entre otros, desde sistema CloudLoggerSCADA™ utilizando una solicitud HTTP o HTTPS tipo GET (leer y consultar).
Este servicio esta diseñado para obtener datos del sistema sin necesidad de acceder directamente al mismo y a través de una simple requisición HTTP o HTTPS, obtener valores de interés para el usuario para su utilización directa en algún otro sistema, interface y/o plataforma.
Las operaciones disponibles para la utilización del API REST son:
•	GET (Leer y Consultar)

Publico
Este documento está orientado a desarrolladores de sitios web y aplicaciones móviles que deseen incorporar los datos adquiridos y registrados en tiempo real por la plataforma de software SCADA CloudLogger a sus aplicaciones, sitios web, sistemas ERP o similares.

Solicitudes de Indicaciones
Una solicitud de CloudLoggerSCADA™ API REST debe respetar la siguiente forma:
https://hostname/api/output/module/function/device_number_tagname/aditional?parameters

Donde “hostname” es la dirección IP donde reside el sistema CloudLoggerSCADA™ y “output” es el formato de la respuesta, que puede ser cualquiera de los siguientes valores:
•	json (recomendado) indica el formato de salida en JavaScript Object Notation (JSON).
•	array indica el formato de salida en un arreglo (recomendado para graficar datos y/o generar reportes).
•	html indica el formato de salida como HTML  (HyperText Markup Languaje) (recomendado para manejo de información vía correo).
En algunos sistemas específicos la URL del sistema CloudLoggerSCADA™ puede variar y no encontrarse directamente en el directorio raíz del “hostname”, en estos casos, la URL tiene la siguiente forma: 
https://hostname/folder_name/api/output/module/function/device_number_tagname/aditional?parameters

Para estos casos, se toma como “hostname”, la ruta completa para iniciar sesión en el sistema, que sería:
https://hostname/folder_name/

Se recomienda la utilización de HTTPS en aplicaciones que incluyan solicitud de datos de producción, reportes y/o ubicaciones. Por default el formato y la operación de CloudLoggerSCADA™ en protocolo HTTP, sin embargo, a solicitud del cliente y/o usuario se puede hacer una actualización para migrar a HTTPS (con costo adicional si el volumen de datos es inferior a 1,000,000 KB facturados mensuales). La solicitud de CloudLoggerSCADA™ API REST con protocolo HTTPS es de la siguiente forma:
https://hostname/api/output/module/function/device_number_tagname/aditional?parameters

Los formatos de respuesta son los mismos utilizados en formato HTTP así como los parámetros de la Solicitud.
Las direcciones URL de la API REST de CloudLoggerSCADA™ están restringidas a aproximadamente 2,000 caracteres, después de la codificación de la URL. Dado que algunas direcciones URL de CloudLoggerSCADA™ API REST pueden contener muchos “Equipos” o “Devices” así como “Tags” o “TagNames”, debes de tener en cuenta este límite al construir tus direcciones URL, en adelante concatenaremos tanto los “Device_number” como los “tagnames”, siendo utilizados en el API REST de CloudLoggerSCADA™ de la siguiente forma: “device_number_tagname”.

 
Parámetros de la Solicitud
Algunos parámetros son obligatorios y otros opcionales. Como es norma en las direcciones URL, todos los parámetros se separan con el carácter de Y comercial (&) en los casos donde aplique. A continuación, se proporciona una lista de los parámetros y sus posibles valores.

Parámetros Obligatorios
module: indica el modulo utilizado para la solicitud, estos pueden ser, dependiendo el tipo de datos requeridos por el usuario los siguientes:
tagsmanager – Entrega al usuario valores de determinados devices / tags de un intervalo especifico de tiempo.
informes – Entrega al usuario la URL de un reporte generado con gráficos y tablas de valores determinados devices de un intervalo específico de tiempo.
Los parámetros obligatorios son requeridos para obtener una respuesta válida del API REST de CloudLoggerSCADA™, así como su correcta configuración, cada parámetro obligatorio tiene su configuración y parámetros adicionales para crear una solicitud valida a la API REST de CloudLoggerSCADA™ y obtener una respuesta adecuada.

Todas las solicitudes no validas hechas a la API REST de CloudLoggerSCADA™, no recibirán respuesta sin embargo en algunos casos, el usuario puede obtener por respuesta:
•	Tablas HTML sin contenido
•	Brackets: []
•	Arreglos vacíos: array(0) { }
Estas respuestas regularmente las emite el API REST de CloudLoggerSCADA™ cuando el usuario hace una solicitud no valida o una solicitud con parámetros incompletos o una solicitud con una fecha en el futuro.

 
Parámetros de Configuración de Módulos (module)
Cada módulo cuenta con parámetros definidos para su configuración, por lo que el usuario deberá de utilizar dichos parámetros para poder emitir solicitudes validas a la API REST de CloudLoggerSCADA™.

Módulo: “tagsmanager”
Las solicitudes para el módulo de “tagsmanager” deben de llevar la siguiente estructura: 
https://hostname/api/output/tagsmanager/function/device_number_tagname,device_number_tagname/date_hour

En donde:
output: determina el formato de salida en que el API REST de CloudLoggerSCADA™ emitirá los valores que puede ser:
•	json
•	array
•	html
Funciones Disponibles en Modulo “tagsmanager”
El Parámetro FUNCTION establece las funciones con las que cuenta el modulo, dependiendo el tipo o clase de información que el usuario requiera del sistema CloudLoggerSCADA™, la funciones con las que actualmente se cuenta son las siguientes:
•	check_system – esta función es utilizada por el API REST para comprobar la versión existente y funcionalidad de la plataforma de Software CloudLoggerSCADA™ también conocida como “Hola Mundo”.
•	tag_list – esta función permite el usuario conocer las “tags” o “tagnames” que estan registradas en ese momento en el sistema CloudLoggerSCADA™.
•	device_list – esta función permite al usuario conocer los “devices” o “dispositivos” registrado en ese momento en el sistema CloudLoggerSCADA™.
•	total_tags – utilizando esta función el usuario puede obtener el total numérico de “tags” o “tagnames” registrados en el sistema.
•	data – en donde el API REST de CloudLoggerSCADA™ emite todos los parámetros o datos de configuración de uno o múltiples “device_number_tagname”.
•	average – en donde el API REST de CloudLoggerSCADA™ emite valores promediados e intervalos de 1 hora de uno o múltiples “device_number_tagname”.
•	realtime – en donde el API REST de CloudLoggerSCADA™ emite valores en tiempo real registrados en un lapso por default de 24 horas, es decir todos los valores registrados en el sistema de uno o múltiples “device_number_tagname”.
•	alarms – con esta función el usuario obtiene una lista de alarmas registradas en ese momento en el sistema CloudLoggerSCADA™.

Hola Mundo con el API REST de CloudLoggerSCADA™ (Función “check_system”)
El “Hola Mundo” o función “check_system”, es la solicitud inicial rigurosa que debe de hacer aquel usuario o desarrollador que desee utilizar el API REST de CloudLoggerSCADA™ y está conformada de la siguiente forma: 
https://hostname/api/output/tagsmanager/check_system

Un ejemplo de una solicitud al API REST del Hola Mundo sería:
https://hostname/api/json/tagsmanager/check_system

En donde el API REST emitiría la siguiente respuesta: 
{"CLOUDLOGGERSCADA™ INSTALLED":{"version":"1.0 alpha"}}

El Hola Mundo del API REST de CloudLoggerSCADA™ básicamente devuelve al usuario el estado del sistema y la versión que está ejecutándose. La versión del API REST del CloudLoggerSCADA™ actual es la: “1.0 alpha”.

Funcion “tag_list”
La función “tag_list” se debe de utilizar como punto de partida para comenzar alguna integración y/o interface hacia el sistema CloudLoggerSCADA™ por medio del API REST. Lo primero que debe de conocer el usuario es el universo de “tags” o “tagsname” con las que cuenta el sistema CloudLoggerSCADA™. Esta solicitud se conforma de la siguiente manera: 
https://hostname/api/output/tagsmanager/tag_list

Un ejemplo de utilización de la función “tag_list” es el siguiente: 
https://hostname/api/json/tagsmanager/tag_list

En donde el API REST emitiría la siguiente respuesta: 
{"PT_102":{"TableIndex":4622,"URL":"DATOS.Device_8.PT_102","device":8,"tagname":"PT_102","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"74.41","alias":"Topen 3 JOB 412484","description":"Presion TR","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PT_101":{"TableIndex":4623,"URL":"DATOS.Device_8.PT_101","device":8,"tagname":"PT_101","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"24.77","alias":"Topen 3 JOB 412484","description":"Presion TP","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PT_103":{"TableIndex":4624,"URL":"DATOS.Device_8.PT_103","device":8,"tagname":"PT_103","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"20.56","alias":"Topen 3 JOB 412484","description":"Presion LDD","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"VIA_01":{"TableIndex":4715,"URL":"MG.Device_30.VIA_01","device":30,"tagname":"VIA_01","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"933","alias":"Castarrical","description":"Velocidad del Motor","unit":"RPM","hihi":2000,"hihi_s":0,"hi":1500,"hi_s":0,"lo":400,"lo_s":0,"lolo":0,"lolo_s":0,"roc":20,"roc_s":0,"status":"Normal"},"PIA_12":{"TableIndex":4629,"URL":"DATOS.Device_8.PIA_12","device":8,"tagname":"PIA_12","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"19.05","alias":"Topen 3 JOB 412484","description":"Presion de Succion","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PIA_05":{"TableIndex":4630,"URL":"DATOS.Device_8.PIA_05","device":8,"tagname":"PIA_05","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"73.53","alias":"Topen 3 JOB 412484","description":"Presion de la Descarga","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FIA_02":{"TableIndex":4631,"URL":"DATOS.Device_8.FIA_02","device":8,"tagname":"FIA_02","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"2.51","alias":"Topen 3 JOB 412484","description":"Flujo de Gas Inyectado","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FIA_01":{"TableIndex":4632,"URL":"DATOS.Device_8.FIA_01","device":8,"tagname":"FIA_01","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"16","alias":"Topen 3 JOB 412484","description":"Flujo de Gas Producido","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PIA_10":{"TableIndex":4633,"URL":"DATOS.Device_8.PIA_10","device":8,"tagname":"PIA_10","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"20.52","alias":"Topen 3 JOB 412484","description":"Presion de Separacion","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TIA_10":{"TableIndex":4634,"URL":"DATOS.Device_8.TIA_10","device":8,"tagname":"TIA_10","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"35","alias":"Topen 3 JOB 412484","description":"Temperatura de Succion","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TIA_03":{"TableIndex":4635,"URL":"DATOS.Device_8.TIA_03","device":8,"tagname":"TIA_03","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"49","alias":"Topen 3 JOB 412484","description":"Temperatura de Descarga","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TT_103":{"TableIndex":4625,"URL":"DATOS.Device_8.TT_103","device":8,"tagname":"TT_103","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"25.13","alias":"Topen 3 JOB 412484","description":"Temperatura LDD","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FIA_03":{"TableIndex":4651,"URL":"Usertags.Device_9.FIA_03","device":9,"tagname":"FIA_03","tagtimestamp":"2017-03-27 11:17:35","tagvalue":"45.2","alias":"Jolote 21-C - JOB 412556","description":"Flujo Instantaneo de Aceite","unit":"BPH","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"N\/A":{"TableIndex":4627,"URL":"DATOS.Device_8.SPARE_82","device":8,"tagname":"N\/A","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"0","alias":"Topen 3 JOB 412484","description":"N\/A","unit":"N\/A","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PIA_01":{"TableIndex":4505,"URL":"DATOS.Device_98.PIA_01","device":98,"tagname":"PIA_01","tagtimestamp":"2017-02-23 13:34:11","tagvalue":"0","alias":"Ayocote 27","description":"Presion del Manifold","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PIA_08":{"TableIndex":4636,"URL":"DATOS.Device_8.PIA_08","device":8,"tagname":"PIA_08","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"106","alias":"Topen 3 JOB 412484","description":"Presion FM Turbine","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PD_200":{"TableIndex":4725,"URL":"MG.Device_30.PD_200","device":30,"tagname":"PD_200","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"33.25","alias":"Castarrical","description":"Presion Diferencial (GC)","unit":"Inch H2O","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PD_100":{"TableIndex":4720,"URL":"MG.Device_30.PD_100","device":30,"tagname":"PD_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"156","alias":"Castarrical","description":"Presion Diferencial (D)","unit":"Inch H2O","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"ETM_100":{"TableIndex":4716,"URL":"MG.Device_30.ETM_100","device":30,"tagname":"ETM_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"30903","alias":"Castarrical","description":"Tiempo de Operacion","unit":"H","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"ESD_100":{"TableIndex":4717,"URL":"MG.Device_30.ESD_100","device":30,"tagname":"ESD_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"1","alias":"Castarrical","description":"Codigo de Paro","unit":"-","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TT_300":{"TableIndex":4714,"URL":"MG.Device_30.TT_300","device":30,"tagname":"TT_300","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"0","alias":"Castarrical","description":"Temperatura Succion General","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TT_200":{"TableIndex":4723,"URL":"MG.Device_30.TT_200","device":30,"tagname":"TT_200","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"0","alias":"Castarrical","description":"Temperatura (GC)","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TT_100":{"TableIndex":4718,"URL":"MG.Device_30.TT_100","device":30,"tagname":"TT_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"103.5","alias":"Castarrical","description":"Temperatura (D)","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PT_300":{"TableIndex":4713,"URL":"MG.Device_30.PT_300","device":30,"tagname":"PT_300","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"0","alias":"Castarrical","description":"Presion de Succion General","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PS_200":{"TableIndex":4724,"URL":"MG.Device_30.PS_200","device":30,"tagname":"PS_200","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"82","alias":"Castarrical","description":"Presion Estatica (GC)","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PS_100":{"TableIndex":4719,"URL":"MG.Device_30.PS_100","device":30,"tagname":"PS_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"824","alias":"Castarrical","description":"Presion Estatica (D)","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_103":{"TableIndex":4596,"URL":"shishito.Device_24.FQI_103","device":24,"tagname":"FQI_103","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"4.16","alias":"Shishito 4","description":"Flujo Acumulado Dia Anterior (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_102":{"TableIndex":4597,"URL":"shishito.Device_24.FQI_102","device":24,"tagname":"FQI_102","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"925.22","alias":"Shishito 4","description":"Flujo Acumulado Total (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_101":{"TableIndex":4722,"URL":"MG.Device_30.FQI_101","device":30,"tagname":"FQI_101","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"1.71","alias":"Castarrical","description":"Flujo Acumulado Dia (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_100":{"TableIndex":4721,"URL":"MG.Device_30.FQI_100","device":30,"tagname":"FQI_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"7.34","alias":"Castarrical","description":"Flujo Volumetrico (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_203":{"TableIndex":4592,"URL":"shishito.Device_24.FQI_203","device":24,"tagname":"FQI_203","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"0","alias":"Shishito 4","description":"Flujo Acumulado Dia Anterior (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_202":{"TableIndex":4593,"URL":"shishito.Device_24.FQI_202","device":24,"tagname":"FQI_202","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"0","alias":"Shishito 4","description":"Flujo Acumulado Total (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_201":{"TableIndex":4727,"URL":"MG.Device_30.FQI_201","device":30,"tagname":"FQI_201","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"0.12","alias":"Castarrical","description":"Flujo Acumulado Dia (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_200":{"TableIndex":4726,"URL":"MG.Device_30.FQI_200","device":30,"tagname":"FQI_200","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"0.24","alias":"Castarrical","description":"Flujo Volumetrico (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TOT_101":{"TableIndex":4667,"URL":"Usertags.Device_99.TOT_101","device":99,"tagname":"TOT_101","tagtimestamp":"2017-03-27 11:16:50","tagvalue":"40.14","alias":"Totalizados Contrato MG","description":"Volumen de Gas Manejado","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"}}

Esta respuesta contiene los datos registrados en ese momento de los “tags” o “tagnames” del sistema, mismos que el usuario debe de utilizar como referencia para emitir solicitudes en funciones que requieran el nombre del “tag” o “tagname”.

Función “device_list”
Esta función es también elemental en el diseño inicial de un sistema y/o interface empleando el API REST de CloudLoggerSCADA™, es necesario que el usuario conozca la cantidad de “devices” o “equipos” registrados en el Sistema CloudLoggerSCADA™ y está conformada de la siguiente forma: 
https://hostname/api/output/tagsmanager/device_list

Un ejemplo de utilización de la función “device_list” es el siguiente:
https://hostname/api/json/tagsmanager/device_list

En donde el API REST emitiría la siguiente respuesta: 
{"Sini 3 - JOB 30553":{"deviceID":93},"Sini 6 - JOB 30550":{"deviceID":94},"Sen 138 - JOB 30551":{"deviceID":86},"Sen 118 - JOB 30552":{"deviceID":90},"Shishito 91":{"deviceID":97},"Pache 1":{"deviceID":63},"Pache 21 - JOB 412554":{"deviceID":51},"Pache 23":{"deviceID":64},"Puerto Ceiba 107 - JOB 412604":{"deviceID":46},"Puerto Ceiba 112 - JOB 412607":{"deviceID":45},"Bricol 2DL - 412559":{"deviceID":7},"Bricol 2DL (200 HP) - JOB 30555":{"deviceID":79},"Rabasa 4":{"deviceID":23},"Rabasa 3":{"deviceID":22},"Rabasa 2":{"deviceID":21},"Ayocote 27":{"deviceID":98},"Chipilin 3 - JOB 412558":{"deviceID":15},"Palangre 1 - JOB 412560":{"deviceID":76},"Jolote 21-C - JOB 412556":{"deviceID":9},"Jolote 101":{"deviceID":82},"Bellota 73 - JOB 30557":{"deviceID":3},"Shishito 5":{"deviceID":25},"Shishito 4":{"deviceID":24},"Topen 3 JOB 412484":{"deviceID":8},"Ogarrio":{"deviceID":26},"Totalizados Contrato MG":{"deviceID":99},"Soldados":{"deviceID":27},"Brillante":{"deviceID":28},"Artesa":{"deviceID":29},"Castarrical":{"deviceID":30}}

Esta respuesta contiene los datos registrados en ese momento de los “devices” o “dispositivos” del sistema, mismos que el usuario debe de utilizar como referencia para emitir solicitudes en funciones que requieran el nombre del “device” o “equipo”.

Función “total_tags”
Esta función se utiliza para poder saber con exactitud la cantidad total de “tags” o “tagnames” registradas en el sistema CloudLoggerSCADA™ por cada “device” o “equipo” y está conformada de la siguiente forma: 
https://hostname/api /output/tagsmanager/total_tags

Un ejemplo de utilización de la función “total_tags” es el siguiente:
https://hostname/api/json/tagsmanager/total_tags

En donde el API REST emitiría la siguiente respuesta: 
{"Total tags":445}

Esta respuesta contiene la cantidad total de “tags” o “tagsnames” del sistema por cada “device” o “equipo”.

Función “data”
Esta función se utiliza para obtener los valores de todas las propiedades que tiene configurados un “tag” o “tagname” especifico, esto incluye: 
•	tagname: Tag Asignado en el Sistema
•	tagvalue: Valor que tiene actualmente registrado
•	description: Contiene la descripción del Tagname
•	tableindex: El índice numérico en que está registrado el “tagname”
•	url: La ruta única del “Tag”
•	tagtimestamp: La fecha y hora en que se registró el ultimo valor (TagValue)
•	unit: La unidad en que está registrado determinado Tag
•	hihi: El valor configurado para el límite de alarma HIHI
•	hi: El valor configurado para el límite de alarma HI
•	lolo: El valor configurado para el límite de alarma LOLO
•	lo: El valor configurado para el límite de alarma LO
•	roc: El valor configurado para el límite de alarma ROC
•	hi_s: El estatus de alarma para el límite de alarma HI (Activo=1, No Activo=0)
•	hihi_s: El estatus de alarma para el límite de alarma HIHI (Activo=1, No Activo=0)
•	lo_s: El estatus de alarma para el límite de alarma LO (Activo=1, No Activo=0)
•	lolo_s: El estatus de alarma para el límite de alarma LOLO (Activo=1, No Activo=0)
•	roc_s: El estatus de alarma para el límite de alarma ROC (Activo=1, No Activo=0)
•	status: El estatus actual del “tag”
•	target: El valor en unidades objetivo del tag.
•	device: El número de “device” al que se encuentra asociado el “tag”

Toda esta información es la que se utiliza para la operación de los servicios del sistema por todas y cada una de las “tags” existentes en el sistema CloudLoggerSCADA™ y se encuentra disponible en el API REST, este parámetro permite el uso de “,” como separador entre “devices_number_tagname” de tal forma que el usuario en una misma solicitud puede obtener los datos o valores de la cantidad de “devices_number_tagname” que requiera.  La API REST estaría conformada de la siguiente forma: 
https://hostname/api/output/tagsmanager/data/device_number_tagname,device_number_tagname

Un ejemplo de utilización de la función “data” es el siguiente:
https://hostname/api/json/tagsmanager/data/device_3_PT_102,device_3_PT_103

En donde el API REST emitiría la siguiente respuesta: 
[{"tagname":"PT_102","tagvalue":"51.43","description":"Presion TR","TableIndex":4568,"URL":"DATOS.Device_3.PT_102","tagtimestamp":"2017-03-27 11:48:49","unit":"Kg\/cm2","hihi":0,"hi":0,"lolo":0,"lo":0,"roc":0,"hi_s":0,"hihi_s":0,"lo_s":0,"lolo_s":0,"roc_s":0,"status":"Normal","device":"3"}]

Esta respuesta contiene la información y valores registrados por todas y cada una de las propiedades del “tag” configurado por el usuario en la solicitud.

Función “average”
La función “average” es la que requiere la mayor cantidad de recursos del sistema, derivado de que adquiere todos los datos de un determinado “device_number_tagname” en un determinado periodo de tiempo, lo secciona en intervalos de 1 hora, obtiene el promedio en cada intervalo de 1 hora y devuelve al usuario los resultados. 
La utilización común de la función “average” para algún sistema adicional y/o interface es para generar reportes diversos.
Los parámetros que el usuario debe configurar para hacer uso de la función “average” son los siguientes:
•	device_number_tagname: indica el número del “dispositivo” o “device” del sistema así como el nombre del “tagname” o “tag” del cual la solicitud pretende adquirir los datos, ambos valores se concatenan con la siguiente forma: “device_number_tagname” obteniendo lo que sería la ruta única del “tagname” o “tag”, este parámetro permite el uso de “,” como separador entre “devices_number_tagname” de tal forma que el usuario en una misma solicitud puede obtener los datos o valores de la cantidad de “devices_number_tagname” que requiera.
•	date_time: indica el tempo de inicio del cual se efectuara la toma de valores para la solicitud, este deberá de venir con el siguiente formato: Y-m-d_H:M:S (2001-12-13_00:00:00)
Un ejemplo de una solicitud correcta para el modulo “tagsmanager” utilizando la función “average” es el siguiente: 
https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/2016-12-13_00:00:00

En donde el API REST de CloudLoggerSCADA™ devolvería al usuario la siguiente repuesta:
{"2016-12-13 00:00:00":{"device_94_via_01":"1562.08","device_90_via_01":"1506.50","device_93_via_01":"1380.35","device_3_via_01":"1607.68"},"2016-12-13 01:00:00":{"device_94_via_01":"1563.11","device_90_via_01":"1504.73","device_93_via_01":"1363.29","device_3_via_01":"1609.18"},"2016-12-13 02:00:00":{"device_94_via_01":"1560.57","device_90_via_01":"1504.88","device_93_via_01":"1362.07","device_3_via_01":"1606.93"},"2016-12-13 03:00:00":{"device_94_via_01":"1563.69","device_90_via_01":"1503.29","device_93_via_01":"1358.10","device_3_via_01":"1605.38"},"2016-12-13 04:00:00":{"device_94_via_01":"1568.17","device_90_via_01":"1502.57","device_93_via_01":"1351.66","device_3_via_01":"1606.24"},"2016-12-13 05:00:00":{"device_94_via_01":"1567.25","device_90_via_01":"1501.93","device_93_via_01":"1349.38","device_3_via_01":"1604.14"},"2016-12-13 06:00:00":{"device_94_via_01":"1570.69","device_90_via_01":"1502.29","device_93_via_01":"1347.68","device_3_via_01":"1604.34"},"2016-12-13 07:00:00":{"device_94_via_01":"1572.04","device_90_via_01":"1502.42","device_93_via_01":"1358.72","device_3_via_01":"1605.76"},"2016-12-13 08:00:00":{"device_94_via_01":"1563.00","device_90_via_01":"1500.93","device_93_via_01":"1371.86","device_3_via_01":"1603.97"},"2016-12-13 09:00:00":{"device_94_via_01":"1563.97","device_90_via_01":"1501.11","device_93_via_01":"1369.66","device_3_via_01":"1602.52"},"2016-12-13 10:00:00":{"device_94_via_01":"1568.07","device_90_via_01":"858.07","device_93_via_01":"1375.24","device_3_via_01":"1604.24"},"2016-12-13 11:00:00":{"device_94_via_01":"1566.54","device_90_via_01":"0.00","device_93_via_01":"1387.03","device_3_via_01":"1606.07"},"2016-12-13 12:00:00":{"device_94_via_01":"1565.55","device_90_via_01":"0.00","device_93_via_01":"1393.83","device_3_via_01":"1606.10"},"2016-12-13 13:00:00":{"device_94_via_01":"1564.86","device_90_via_01":"0.00","device_93_via_01":"1397.62","device_3_via_01":"1607.52"},"2016-12-13 14:00:00":{"device_94_via_01":"1565.24","device_90_via_01":"0.00","device_93_via_01":"1398.61","device_3_via_01":"1608.31"},"2016-12-13 15:00:00":{"device_94_via_01":"1565.43","device_90_via_01":"0.00","device_93_via_01":"1395.36","device_3_via_01":"1609.41"},"2016-12-13 16:00:00":{"device_94_via_01":"1566.38","device_90_via_01":"0.00","device_93_via_01":"1392.79","device_3_via_01":"1609.62"},"2016-12-13 17:00:00":{"device_94_via_01":"1570.43","device_90_via_01":"0.00","device_93_via_01":"1399.00","device_3_via_01":"1610.90"},"2016-12-13 18:00:00":{"device_94_via_01":"1573.96","device_90_via_01":"0.00","device_93_via_01":"1397.41","device_3_via_01":"1612.38"},"2016-12-13 19:00:00":{"device_94_via_01":"1572.22","device_90_via_01":"0.00","device_93_via_01":"1397.63","device_3_via_01":"1610.97"},"2016-12-13 20:00:00":{"device_94_via_01":"1571.00","device_90_via_01":"765.72","device_93_via_01":"1425.82","device_3_via_01":"1610.83"},"2016-12-13 21:00:00":{"device_94_via_01":"1570.25","device_90_via_01":"1501.68","device_93_via_01":"1411.04","device_3_via_01":"1607.93"},"2016-12-13 22:00:00":{"device_94_via_01":"1570.00","device_90_via_01":"1504.71","device_93_via_01":"1386.79","device_3_via_01":"1609.76"},"2016-12-13 23:00:00":{"device_94_via_01":"1567.32","device_90_via_01":"1501.64","device_93_via_01":"1401.79","device_3_via_01":"1607.10"}}

Por default el API REST de CloudLoggerSCADA™ arroja 24 muestras contando desde la hora establecida en la solicitud hacia la hora actual, es decir 24 horas. 
Utilizando los parámetros opcionales, el usuario puede también acondicionar la cantidad de datos o valores entregados por la función “average” en el API REST de CloudLoggerSCADA™, los parámetros opcionales son los siguientes:
size: utilizando este parámetro el usuario le indica a la API REST de CloudLoggerSCADA™ la cantidad de muestras que devolverá en la respuesta, este parámetro opcional se utiliza de la siguiente forma:
https://hostname/api/output/tagsmanager/average/device_number_tagname,device_number_tagname/date_time/size

Los valores que el usuario puede utilizar son únicamente numéricos, siendo este un ejemplo de cómo configurar una solicitud al API REST de CloudLoggerSCADA™ utilizando el parámetro opcional “size”: 
https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/2016-09-10_00:00:00/5

En donde el API REST de CloudLoggerSCADA™ devolvería al usuario la siguiente repuesta:
{"2016-09-10 00:00:00":{"device_94_via_01":"1446.00","device_90_via_01":"1389.93","device_93_via_01":"1298.20"},"2016-09-10 01:00:00":{"device_94_via_01":"1454.34","device_90_via_01":"1390.68","device_93_via_01":"1277.93"},"2016-09-10 02:00:00":{"device_94_via_01":"1463.14","device_90_via_01":"1389.64","device_93_via_01":"1264.79"},"2016-09-10 03:00:00":{"device_94_via_01":"1462.55","device_90_via_01":"1391.00","device_93_via_01":"1264.76"},"2016-09-10 04:00:00":{"device_94_via_01":"1467.52","device_90_via_01":"1389.68","device_93_via_01":"1277.79"}}

En dicha respuesta el API REST de CloudLoggerSCADA™ únicamente arrojo 5 muestras de cada “device_number_tagname”, tomando como punto inicial la fecha y hora establecidos en el parámetro “date_time”.

La función “average” cuenta con parámetros comodines y son los siguientes:
now: utilizando este parámetro se obtienen 24 muestras tomando como referencia el tiempo actual de la hora en que el usuario haga la solicitud hacia el pasado. La estructura de la URL utilizando el parámetro “now” es de la siguiente forma:
https://hostname/api/output/tagsmanager/average/device_number_tagname,device_number_tagname/now

yesterday: utilizando este parámetro se obtienen 24 muestras tomando como referencia que el tiempo de las mismas seria del día anterior al que se haga la solicitud. La estructura de la URL utilizando el parámetro “yesterday” es de la siguiente forma: 
https://hostname/api/output/tagsmanager/average/device_number_tagname,device_number_tagname/yesterday

Un ejemplo de una solicitud utilizando el parámetro comodín “now” es la siguiente: 
https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/now

En donde el API REST de CloudLoggerSCADA™ devolvería al usuario la siguiente repuesta:
{"2017-03-24 14:01:59":{"device_94_via_01":"1504.20","device_90_via_01":"1291.77","device_93_via_01":"1482.41","device_3_via_01":"1749.55"},"2017-03-24 15:01:59":{"device_94_via_01":"1504.83","device_90_via_01":"0.00","device_93_via_01":"1447.66","device_3_via_01":"1749.07"},"2017-03-24 16:01:59":{"device_94_via_01":"1508.75","device_90_via_01":"0.00","device_93_via_01":"1446.07","device_3_via_01":"1749.75"},"2017-03-24 17:01:59":{"device_94_via_01":"1513.38","device_90_via_01":"0.00","device_93_via_01":"1434.83","device_3_via_01":"1749.69"},"2017-03-24 18:01:59":{"device_94_via_01":"1519.79","device_90_via_01":"0.00","device_93_via_01":"1431.25","device_3_via_01":"1750.14"},"2017-03-24 19:01:59":{"device_94_via_01":"1511.70","device_90_via_01":"0.00","device_93_via_01":"1407.29","device_3_via_01":"1748.86"},"2017-03-24 20:01:59":{"device_94_via_01":"1511.80","device_90_via_01":"458.38","device_93_via_01":"1451.41","device_3_via_01":"1748.14"},"2017-03-24 21:01:59":{"device_94_via_01":"1512.97","device_90_via_01":"535.69","device_93_via_01":"1452.45","device_3_via_01":"1747.31"},"2017-03-24 22:01:59":{"device_94_via_01":"1507.24","device_90_via_01":"1488.17","device_93_via_01":"1514.21","device_3_via_01":"1744.76"},"2017-03-24 23:01:59":{"device_94_via_01":"1507.45","device_90_via_01":"1493.62","device_93_via_01":"1533.83","device_3_via_01":"1745.86"},"2017-03-25 00:01:59":{"device_94_via_01":"1505.00","device_90_via_01":"1493.32","device_93_via_01":"1539.54","device_3_via_01":"1745.48"},"2017-03-25 01:01:59":{"device_94_via_01":"1504.39","device_90_via_01":"1491.62","device_93_via_01":"1548.28","device_3_via_01":"1744.79"},"2017-03-25 02:01:59":{"device_94_via_01":"1500.17","device_90_via_01":"1489.28","device_93_via_01":"1552.43","device_3_via_01":"1743.90"},"2017-03-25 03:01:59":{"device_94_via_01":"1494.52","device_90_via_01":"1490.59","device_93_via_01":"1526.38","device_3_via_01":"1741.48"},"2017-03-25 04:01:59":{"device_94_via_01":"1490.79","device_90_via_01":"1490.17","device_93_via_01":"1509.72","device_3_via_01":"1739.76"},"2017-03-25 05:01:59":{"device_94_via_01":"1494.81","device_90_via_01":"1490.88","device_93_via_01":"1546.64","device_3_via_01":"1740.57"},"2017-03-25 06:01:59":{"device_94_via_01":"1495.83","device_90_via_01":"1491.90","device_93_via_01":"1509.03","device_3_via_01":"1740.79"},"2017-03-25 07:01:59":{"device_94_via_01":"1496.62","device_90_via_01":"1492.93","device_93_via_01":"1507.52","device_3_via_01":"1742.93"},"2017-03-25 08:01:59":{"device_94_via_01":"1493.76","device_90_via_01":"1493.79","device_93_via_01":"1504.90","device_3_via_01":"1744.69"},"2017-03-25 09:01:59":{"device_94_via_01":"1494.36","device_90_via_01":"1494.69","device_93_via_01":"1497.32","device_3_via_01":"1745.89"},"2017-03-25 10:01:59":{"device_94_via_01":"1495.96","device_90_via_01":"1494.59","device_93_via_01":"1496.17","device_3_via_01":"1748.38"},"2017-03-25 11:01:59":{"device_94_via_01":"1497.03","device_90_via_01":"1495.28","device_93_via_01":"1443.07","device_3_via_01":"1751.10"},"2017-03-25 12:01:59":{"device_94_via_01":"1495.59","device_90_via_01":"1495.31","device_93_via_01":"1384.93","device_3_via_01":"1754.14"},"2017-03-25 13:01:59":{"device_94_via_01":"1505.34","device_90_via_01":"1461.03","device_93_via_01":"1439.96","device_3_via_01":"1753.93"}}

El parámetro “now” no requiere su rigurosa utilización, es decir que una solicitud valida utilizando el parámetro “now” podría ser de la siguiente forma: 
https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/

Sin embargo, si el usuario desea utilizar el parámetro “size” deberá entonces de utilizar rigurosamente el parámetro “now”, siendo este un ejemplo de su utilización en conjunto:
https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/now/5

En respuesta esta solicitud el API REST de CloudLoggerSCADA™, arrojaría la siguiente respuesta: 
{"2017-03-25 09:06:04":{"device_94_via_01":"1494.41","device_90_via_01":"1494.67","device_93_via_01":"1497.17","device_3_via_01":"1745.90"},"2017-03-25 10:06:04":{"device_94_via_01":"1496.04","device_90_via_01":"1494.62","device_93_via_01":"1495.48","device_3_via_01":"1748.62"},"2017-03-25 11:06:04":{"device_94_via_01":"1497.07","device_90_via_01":"1495.17","device_93_via_01":"1439.14","device_3_via_01":"1751.31"},"2017-03-25 12:06:04":{"device_94_via_01":"1495.83","device_90_via_01":"1495.38","device_93_via_01":"1385.97","device_3_via_01":"1754.24"},"2017-03-25 13:06:04":{"device_94_via_01":"1505.93","device_90_via_01":"1459.00","device_93_via_01":"1439.96","device_3_via_01":"1753.93"}}

Esta respuesta contiene 5 muestras promedio por hora de los “device_number_tagname” establecidos por el usuario, partiendo del tiempo actual hacia el pasado inmediato.

Función “realtime”
La función “realtime” requiere también una alta cantidad de recursos del sistema, derivado de que adquiere todos los datos de un determinado “device_number_tagname” en un determinado periodo de tiempo y devuelve al usuario todas las muestras.
La utilización común de la función “realtime” para algún sistema adicional y/o interface es para generar graficas de tendencia y/o elaborar informes estadísticos.
Los parámetros que el usuario debe configurar para hacer uso de la función “realtime” son los siguientes:
•	device_number_tagname: indica el número del “dispositivo” o “device” del sistema así como el nombre del “tagname” o “tag” del cual la solicitud pretende adquirir los datos, ambos valores se concatenan con la siguiente forma: “device_number_tagname” obteniendo lo que sería la ruta única del “tagname” o “tag”, este parámetro permite el uso de “,” como separador entre “devices_number_tagname” de tal forma que el usuario en una misma solicitud puede obtener los datos o valores de la cantidad de “devices_number_tagname” que requiera.
•	date_time: indica el tempo de inicio del cual se efectuara la toma de valores para la solicitud, este deberá de venir con el siguiente formato: Y-m-d_H:M:S (2001-12-13_00:00:00)
Un ejemplo de una solicitud correcta para el modulo “tagsmanager” utilizando la función “realtime” es el siguiente: 
https://hostname/api/json/tagsmanager/realtime/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/2016-12-13_00:00:00

En donde el API REST de CloudLoggerSCADA™ devolvería al usuario la siguiente repuesta:
{"2016-12-13 00:00:44":{"device_94_via_01":"1566","device_90_via_01":"1566","device_93_via_01":"1566","device_3_via_01":"1566"},"2016-12-13 00:02:44":{"device_94_via_01":"1566","device_90_via_01":"1566","device_93_via_01":"1566","device_3_via_01":"1566"},"2016-12-13 00:04:44":{"device_94_via_01":"1565","device_90_via_01":"1565","device_93_via_01":"1565","device_3_via_01":"1565"},"2016-12-13 00:14:44":{"device_94_via_01":"1562","device_90_via_01":"1562","device_93_via_01":"1562","device_3_via_01":"1562"},"2016-12-13 00:16:44":{"device_94_via_01":"1562","device_90_via_01":"1562","device_93_via_01":"1562","device_3_via_01":"1562"},"2016-12-13 00:24:44":{"device_94_via_01":"1560","device_90_via_01":"1560","device_93_via_01":"1560","device_3_via_01":"1560"},"2016-12-13 00:28:44":{"device_94_via_01":"1560","device_90_via_01":"1560","device_93_via_01":"1560","device_3_via_01":"1560"},"2016-12-13 00:38:44":{"device_94_via_01":"1560","device_90_via_01":"1560","device_93_via_01":"1560","device_3_via_01":"1560"},"2016-12-13 00:40:44":{"device_94_via_01":"1559","device_90_via_01":"1559","device_93_via_01":"1559","device_3_via_01":"1559"},"2016-12-13 00:42:44":{"device_94_via_01":"1559","device_90_via_01":"1559","device_93_via_01":"1559","device_3_via_01":"1559"},"2016-12-13 00:50:45":{"device_94_via_01":"1563","device_90_via_01":"1563","device_93_via_01":"1563","device_3_via_01":"1563"},"2016-12-13 00:52:45":{"device_94_via_01":"1563","device_90_via_01":"1563","device_93_via_01":"1563","device_3_via_01":"1563"},"2016-12-13 01:02:45":{"device_94_via_01":"1561","device_90_via_01":"1561","device_93_via_01":"1561","device_3_via_01":"1561"},"2016-12-13 01:04:45":{"device_94_via_01":"1561","device_90_via_01":"1561","device_93_via_01":"1561","device_3_via_01":"1561"},"2016-12-13 01:08:45":……………….

El API REST de CloudLoggerSCADA™ arroja todas las muestras registradas en el día establecido por el usuario. 

La función “realtime” cuenta con parámetros comodines y son los siguientes:
now: utilizando este parámetro se obtienen las muestras tomando como referencia el tiempo actual de la hora en que el usuario haga la solicitud, 24 horas hacia el pasado. La estructura de la URL utilizando el parámetro “now” es de la siguiente forma:
https://hostname/api/output/tagsmanager/realtime/device_number_tagname,device_number_tagname/now

yesterday: utilizando este parámetro se obtienen las muestras tomando como referencia que el tiempo de las mismas seria del día anterior al que se haga la solicitud. La estructura de la URL utilizando el parámetro “yesterday” es de la siguiente forma: 
https://hostname/api/output/tagsmanager/realtime/device_number_tagname,device_number_tagname/yesterday

Un ejemplo de una solicitud utilizando el parámetro comodín “now” es la siguiente: 
https://hostname/api/json/tagsmanager/realtime/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/now

En donde el API REST de CloudLoggerSCADA™ devolvería al usuario la siguiente repuesta:
{"2017-03-26 11:38:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 11:40:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 11:42:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 11:44:46":{"device_94_via_01":"1508","device_90_via_01":"1508","device_93_via_01":"1508","device_3_via_01":"1508"},"2017-03-26 11:46:46":{"device_94_via_01":"1508","device_90_via_01":"1508","device_93_via_01":"1508","device_3_via_01":"1508"},"2017-03-26 11:48:46":{"device_94_via_01":"1510","device_90_via_01":"1510","device_93_via_01":"1510","device_3_via_01":"1510"},"2017-03-26 11:50:46":{"device_94_via_01":"1510","device_90_via_01":"1510","device_93_via_01":"1510","device_3_via_01":"1510"},"2017-03-26 11:52:46":{"device_94_via_01":"1510","device_90_via_01":"1510","device_93_via_01":"1510","device_3_via_01":"1510"},"2017-03-26 11:54:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 11:56:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 11:58:46":{"device_94_via_01":"1510","device_90_via_01":"1510","device_93_via_01":"1510","device_3_via_01":"1510"},"2017-03-26 12:00:46":{"device_94_via_01":"1510","device_90_via_01":"1510","device_93_via_01":"1510","device_3_via_01":"1510"},"2017-03-26 12:02:46":{"device_94_via_01":"1510","device_90_via_01":"1510","device_93_via_01":"1510","device_3_via_01":"1510"},"2017-03-26 12:04:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 12:06:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 12:08:46":{"device_94_via_01":"1508","device_90_via_01":"1508","device_93_via_01":"1508","device_3_via_01":"1508"},"2017-03-26 12:10:46":{"device_94_via_01":"1508","device_90_via_01":"1508","device_93_via_01":"1508","device_3_via_01":"1508"},"2017-03-26 12:12:46":{"device_94_via_01":"1508","device_90_via_01":"1508","device_93_via_01":"1508","device_3_via_01":"1508"},"2017-03-26 12:14:46":{"device_94_via_01":"1

Función “alarms”
Esta función se utiliza para obtener las alarmas activas en el sistema CloudLoggerSCADA™ a través del API REST y está conformada de la siguiente forma: 
https://hostname/api/output/tagsmanager/alarms

Un ejemplo de utilización de la función “alarms” es el siguiente:
https://hostname/api/json/tagsmanager/alarms

En donde el API REST emitiría la siguiente respuesta: 
{"Jolote 101 - VIA_01":{"type":"ROC"}}

Esta respuesta contiene la cantidad total de alarmas activas en el sistema CloudLoggerSCADA™.

Función “tags”
Esta función nos permite realizar una consulta de los valores en  un tag específico listando todos los devices que contengan este tag. La función “tags” también nos otorga mediante un parámetro “DT” la consulta del nombre del device y la descripción del tag.

La URL utilizada en la función “tags” deberá llevar la siguiente estructura:
https://hostname/api/output/tagsmanager/tags/TagName

Si deseamos utilizar el parámetro “DT” la URL deberá ser la siguiente:
https://hostname/api/output/tagsmanager/tags/TagName/DT

En las URL anteriores, tenemos que:
•	“TagName”: Es el nombre del tag que deseamos consultar.
•	“DT”: El parámetro utilizado para la consulta del nombre de los devices y la descripción de los tags.
Un ejemplo de a utilización de la función “tags” sería la siguiente:
https://192.190.42.38/api/json/tagsmanager/tags/PT_101

En donde la API REST nos devolvería la siguiente respuesta:
{"IHSA.Device_1.PT_101":"840.00 psi","IHSA.Device_2.PT_101":"134.00 psi","IHSA.Device_3.PT_101":"999424.00 psi","IHSA.Device_4.PT_101":"783.333333333333 psi","IHSA.Device_5.PT_101":"560 psi","IHSA.Device_6.PT_101":"1005 psi","IHSA.Device_7.PT_101":"1050 psi","IHSA.Device_8.PT_101":"930 psi","IHSA.Device_9.PT_101":"450 psi","IHSA.Device_16.PT_101":"0 psi","IHSA.Device_17.PT_101":"1425 psi","IHSA.Device_18.PT_101":"1044 psi","IHSA.Device_19.PT_101":"1005 psi","IHSA.Device_20.PT_101":"1409 psi","IHSA.Device_21.PT_101":"730 psi","IHSA.Device_22.PT_101":"1741 psi","IHSA.Device_23.PT_101":"688 psi","IHSA.Device_24.PT_101":"1188 psi","IHSA.Device_25.PT_101":"770 psi","IHSA.Device_26.PT_101":"1019 psi","IHSA.Device_27.PT_101":"168.333333333333 psi","IHSA.Device_28.PT_101":"750.833333333333 psi","IHSA.Device_29.PT_101":"2250 psi","IHSA.Device_30.PT_101":"317.5 psi","IHSA.Device_31.PT_101":"352.083333333333 psi","IHSA.Device_32.PT_101":"460 psi","IHSA.Device_33.PT_101":"345.416666666667 psi","IHSA.Device_34.PT_101":"299 psi","IHSA.Device_35.PT_101":"327.916666666667 psi","IHSA.Device_36.PT_101":"745 psi","IHSA.Device_37.PT_101":"483.333333333333 psi","IHSA.Device_38.PT_101":"399 psi","IHSA.Device_39.PT_101":"300 psi","IHSA.Device_40.PT_101":"271 psi","IHSA.Device_41.PT_101":"351.666666666667 psi","IHSA.Device_42.PT_101":"120 psi","IHSA.Device_43.PT_101":"353.333333333333 psi","IHSA.Device_44.PT_101":"224.166666666667 psi","IHSA.Device_45.PT_101":"250 psi","IHSA.Device_46.PT_101":"316.666666666667 psi","IHSA.Device_47.PT_101":"290 psi","IHSA.Device_48.PT_101":"321.666666666667 psi","IHSA.Device_49.PT_101":"222.083333333333 psi","IHSA.Device_50.PT_101":"271 psi","IHSA.Device_51.PT_101":"210 psi","IHSA.Device_52.PT_101":"300 psi","IHSA.Device_53.PT_101":"260 psi","IHSA.Device_54.PT_101":"294.583333333333 psi","IHSA.Device_55.PT_101":"254 psi","IHSA.Device_56.PT_101":"301 psi","IHSA.Device_57.PT_101":"285 psi","IHSA.Device_58.PT_101":"208.333333333333 psi","IHSA.Device_59.PT_101":"270.833333333333 psi","IHSA.Device_60.PT_101":"158.583333333333 psi","IHSA.Device_61.PT_101":"249.166666666667 psi","IHSA.Device_62.PT_101":"380 psi","IHSA.Device_63.PT_101":"305 psi","IHSA.Device_64.PT_101":"212 psi","IHSA.Device_65.PT_101":"436.666666666667 psi","IHSA.Device_66.PT_101":"175 psi","IHSA.Device_67.PT_101":"201.666666666667 psi","IHSA.Device_68.PT_101":"306 psi","IHSA.Device_69.PT_101":"316 psi","IHSA.Device_70.PT_101":"188 psi","IHSA.Device_71.PT_101":"381 psi","IHSA.Device_72.PT_101":"258 psi","IHSA.Device_73.PT_101":"253.333333333333 psi","IHSA.Device_74.PT_101":"229.166666666667 psi","IHSA.Device_75.PT_101":"350.416666666667 psi","IHSA.Device_76.PT_101":"282.5 psi","IHSA.Device_77.PT_101":"275.833333333333 psi","IHSA.Device_78.PT_101":"257.083333333333 psi","IHSA.Device_79.PT_101":"236.666666666667 psi","IHSA.Device_80.PT_101":"197 psi","IHSA.Device_81.PT_101":"396.666666666667 psi","IHSA.Device_82.PT_101":"215 psi","IHSA.Device_83.PT_101":"310 psi","IHSA.Device_84.PT_101":"300 psi","IHSA.Device_85.PT_101":"241.666666666667 psi","IHSA.Device_86.PT_101":"206 psi","IHSA.Device_87.PT_101":"180 psi","IHSA.Device_88.PT_101":"365.833333333333 psi","IHSA.Device_89.PT_101":"300.833333333333 psi","IHSA.Device_90.PT_101":"209.583333333333 psi","IHSA.Device_91.PT_101":"282.5 psi","IHSA.Device_92.PT_101":"269 psi","IHSA.Device_93.PT_101":"170 psi","IHSA.Device_94.PT_101":"248.833333333333 psi","IHSA.Device_95.PT_101":"300 psi","IHSA.Device_96.PT_101":"302.5 psi","IHSA.Device_97.PT_101":"204.166666666667 psi","IHSA.Device_98.PT_101":"320 psi","IHSA.Device_99.PT_101":"205 psi","IHSA.Device_100.PT_101":"231.666666666667 psi"}

Un ejemplo de URL  de la función “tags” utilizando el parámetro “DT” sería la siguiente:
https://192.190.42.38/api/json/tagsmanager/tags/PT_101/DT

En donde la API REST nos devolvería la siguiente respuesta:
{"IHSA.Device_1.PT_101":{"id":1,"alias":"NEJO-544","tagname":"PT_101","description":"Presion de Cabeza","value":"796.00","unit":"psi"},"IHSA.Device_2.PT_101":{"id":2,"alias":"NEJO-420","tagname":"PT_101","description":"Presion de Cabeza","value":"134.00","unit":"psi"},"IHSA.Device_3.PT_101":{"id":3,"alias":"NEJO-430","tagname":"PT_101","description":"Presion de Cabeza","value":"999424.00","unit":"psi"},"IHSA.Device_4.PT_101":{"id":4,"alias":"NEJO-503","tagname":"PT_101","description":"Presion de Cabeza","value":"783.333333333333","unit":"psi"},"IHSA.Device_5.PT_101":{"id":5,"alias":"NEJO-513","tagname":"PT_101","description":"Presion de Cabeza","value":"560","unit":"psi"},"IHSA.Device_6.PT_101":{"id":6,"alias":"NEJO-542","tagname":"PT_101","description":"Presion de Cabeza","value":"1005","unit":"psi"},"IHSA.Device_7.PT_101":{"id":7,"alias":"NEJO-566","tagname":"PT_101","description":"Presion de Cabeza","value":"1050","unit":"psi"},"IHSA.Device_8.PT_101":{"id":8,"alias":"NEJO-588","tagname":"PT_101","description":"Presion de Cabeza","value":"930","unit":"psi"},"IHSA.Device_9.PT_101":{"id":9,"alias":"NEJO-507","tagname":"PT_101","description":"Presion de Cabeza","value":"450","unit":"psi"},"IHSA.Device_16.PT_101":{"id":16,"alias":"NEJO-412","tagname":"PT_101","description":"Presion de Cabeza","value":"0","unit":"psi"},"IHSA.Device_17.PT_101":{"id":17,"alias":"NEJO-34","tagname":"PT_101","description":"Presion de Cabeza","value":"1425","unit":"psi"},"IHSA.Device_18.PT_101":{"id":18,"alias":"NEJO-226","tagname":"PT_101","description":"Presion de Cabeza","value":"1044","unit":"psi"},"IHSA.Device_19.PT_101":{"id":19,"alias":"NEJO-334","tagname":"PT_101","description":"Presion de Cabeza","value":"1005","unit":"psi"},"IHSA.Device_20.PT_101":{"id":20,"alias":"NEJO-382","tagname":"PT_101","description":"Presion de Cabeza","value":"1409","unit":"psi"},"IHSA.Device_21.PT_101":{"id":21,"alias":"NEJO-332","tagname":"PT_101","description":"Presion de Cabeza","value":"730","unit":"psi"},"IHSA.Device_22.PT_101":{"id":22,"alias":"NEJO-331","tagname":"PT_101","description":"Presion de Cabeza","value":"1741","unit":"psi"},"IHSA.Device_23.PT_101":{"id":23,"alias":"NEJO-729","tagname":"PT_101","description":"Presion de Cabeza","value":"688","unit":"psi"},"IHSA.Device_24.PT_101":{"id":24,"alias":"NEJO-180","tagname":"PT_101","description":"Presion de Cabeza","value":"1188","unit":"psi"},"IHSA.Device_25.PT_101":{"id":25,"alias":"NEJO-255","tagname":"PT_101","description":"Presion de Cabeza","value":"770","unit":"psi"},"IHSA.Device_26.PT_101":{"id":26,"alias":"NEJO-185","tagname":"PT_101","description":"Presion de Cabeza","value":"1019","unit":"psi"},"IHSA.Device_27.PT_101":{"id":27,"alias":"NEJO-394","tagname":"PT_101","description":"Presion de Cabeza","value":"168.333333333333","unit":"psi"},"IHSA.Device_28.PT_101":{"id":28,"alias":"NEJO-140D","tagname":"PT_101","description":"Presion de Cabeza","value":"750.833333333333","unit":"psi"},"IHSA.Device_29.PT_101":{"id":29,"alias":"NEJO-307","tagname":"PT_101","description":"Presion de Cabeza","value":"2250","unit":"psi"},"IHSA.Device_30.PT_101":{"id":30,"alias":"NEJO-328","tagname":"PT_101","description":"Presion de Cabeza","value":"317.5","unit":"psi"},"IHSA.Device_31.PT_101":{"id":31,"alias":"NEJO-436","tagname":"PT_101","description":"Presion de Cabeza","value":"352.083333333333","unit":"psi"},"IHSA.Device_32.PT_101":{"id":32,"alias":"NEJO-58","tagname":"PT_101","description":"Presion de Cabeza","value":"460","unit":"psi"},"IHSA.Device_33.PT_101":{"id":33,"alias":"NEJO-223H","tagname":"PT_101","description":"Presion de Cabeza","value":"345.416666666667","unit":"psi"},"IHSA.Device_34.PT_101":{"id":34,"alias":"NEJO-61","tagname":"PT_101","description":"Presion de Cabeza","value":"299","unit":"psi"},"IHSA.Device_35.PT_101":{"id":35,"alias":"NEJO-178","tagname":"PT_101","description":"Presion de Cabeza","value":"327.916666666667","unit":"psi"},"IHSA.Device_36.PT_101":{"id":36,"alias":"NEJO-130","tagname":"PT_101","description":"Presion de Cabeza","value":"745","unit":"psi"},"IHSA.Device_37.PT_101":{"id":37,"alias":"NEJO-251","tagname":"PT_101","description":"Presion de Cabeza","value":"483.333333333333","unit":"psi"},"IHSA.Device_38.PT_101":{"id":38,"alias":"NEJO-172","tagname":"PT_101","description":"Presion de Cabeza","value":"399","unit":"psi"},"IHSA.Device_39.PT_101":{"id":39,"alias":"NEJO-28","tagname":"PT_101","description":"Presion de Cabeza","value":"300","unit":"psi"},"IHSA.Device_40.PT_101":{"id":40,"alias":"NEJO-425","tagname":"PT_101","description":"Presion de Cabeza","value":"271","unit":"psi"},"IHSA.Device_41.PT_101":{"id":41,"alias":"NEJO-104","tagname":"PT_101","description":"Presion de Cabeza","value":"351.666666666667","unit":"psi"},"IHSA.Device_42.PT_101":{"id":42,"alias":"NEJO-258","tagname":"PT_101","description":"Presion de Cabeza","value":"120","unit":"psi"},"IHSA.Device_43.PT_101":{"id":43,"alias":"NEJO-261","tagname":"PT_101","description":"Presion de Cabeza","value":"353.333333333333","unit":"psi"},"IHSA.Device_44.PT_101":{"id":44,"alias":"NEJO-63","tagname":"PT_101","description":"Presion de Cabeza","value":"224.166666666667","unit":"psi"},"IHSA.Device_45.PT_101":{"id":45,"alias":"NEJO-302","tagname":"PT_101","description":"Presion de Cabeza","value":"250","unit":"psi"},"IHSA.Device_46.PT_101":{"id":46,"alias":"NEJO-218","tagname":"PT_101","description":"Presion de Cabeza","value":"316.666666666667","unit":"psi"},"IHSA.Device_47.PT_101":{"id":47,"alias":"NEJO-347","tagname":"PT_101","description":"Presion de Cabeza","value":"290","unit":"psi"},"IHSA.Device_48.PT_101":{"id":48,"alias":"NEJO-329","tagname":"PT_101","description":"Presion de Cabeza","value":"321.666666666667","unit":"psi"},"IHSA.Device_49.PT_101":{"id":49,"alias":"NEJO-395","tagname":"PT_101","description":"Presion de Cabeza","value":"222.083333333333","unit":"psi"},"IHSA.Device_50.PT_101":{"id":50,"alias":"NEJO-37","tagname":"PT_101","description":"Presion de Cabeza","value":"271","unit":"psi"},"IHSA.Device_51.PT_101":{"id":51,"alias":"NEJO-186","tagname":"PT_101","description":"Presion de Cabeza","value":"210","unit":"psi"},"IHSA.Device_52.PT_101":{"id":52,"alias":"NEJO-326","tagname":"PT_101","description":"Presion de Cabeza","value":"300","unit":"psi"},"IHSA.Device_53.PT_101":{"id":53,"alias":"NEJO-253","tagname":"PT_101","description":"Presion de Cabeza","value":"260","unit":"psi"},"IHSA.Device_54.PT_101":{"id":54,"alias":"NEJO-286","tagname":"PT_101","description":"Presion de Cabeza","value":"294.583333333333","unit":"psi"},"IHSA.Device_55.PT_101":{"id":55,"alias":"NEJO-694","tagname":"PT_101","description":"Presion de Cabeza","value":"254","unit":"psi"},"IHSA.Device_56.PT_101":{"id":56,"alias":"NEJO-422","tagname":"PT_101","description":"Presion de Cabeza","value":"301","unit":"psi"},"IHSA.Device_57.PT_101":{"id":57,"alias":"NEJO-290","tagname":"PT_101","description":"Presion de Cabeza","value":"285","unit":"psi"},"IHSA.Device_58.PT_101":{"id":58,"alias":"NEJO-291","tagname":"PT_101","description":"Presion de Cabeza","value":"208.333333333333","unit":"psi"},"IHSA.Device_59.PT_101":{"id":59,"alias":"NEJO-52","tagname":"PT_101","description":"Presion de Cabeza","value":"270.833333333333","unit":"psi"},"IHSA.Device_60.PT_101":{"id":60,"alias":"NEJO-125D","tagname":"PT_101","description":"Presion de Cabeza","value":"158.583333333333","unit":"psi"},"IHSA.Device_61.PT_101":{"id":61,"alias":"NEJO-711","tagname":"PT_101","description":"Presion de Cabeza","value":"249.166666666667","unit":"psi"},"IHSA.Device_62.PT_101":{"id":62,"alias":"NEJO-39","tagname":"PT_101","description":"Presion de Cabeza","value":"380","unit":"psi"},"IHSA.Device_63.PT_101":{"id":63,"alias":"NEJO-234","tagname":"PT_101","description":"Presion de Cabeza","value":"305","unit":"psi"},"IHSA.Device_64.PT_101":{"id":64,"alias":"NEJO-54","tagname":"PT_101","description":"Presion de Cabeza","value":"212","unit":"psi"},"IHSA.Device_65.PT_101":{"id":65,"alias":"NEJO-337","tagname":"PT_101","description":"Presion de Cabeza","value":"436.666666666667","unit":"psi"},"IHSA.Device_66.PT_101":{"id":66,"alias":"NEJO-333","tagname":"PT_101","description":"Presion de Cabeza","value":"175","unit":"psi"},"IHSA.Device_67.PT_101":{"id":67,"alias":"NEJO-1","tagname":"PT_101","description":"Presion de Cabeza","value":"201.666666666667","unit":"psi"},"IHSA.Device_68.PT_101":{"id":68,"alias":"NEJO-229","tagname":"PT_101","description":"Presion de Cabeza","value":"306","unit":"psi"},"IHSA.Device_69.PT_101":{"id":69,"alias":"NEJO-36","tagname":"PT_101","description":"Presion de Cabeza","value":"316","unit":"psi"},"IHSA.Device_70.PT_101":{"id":70,"alias":"NEJO-91","tagname":"PT_101","description":"Presion de Cabeza","value":"188","unit":"psi"},"IHSA.Device_71.PT_101":{"id":71,"alias":"NEJO-287","tagname":"PT_101","description":"Presion de Cabeza","value":"381","unit":"psi"},"IHSA.Device_72.PT_101":{"id":72,"alias":"NEJO-340","tagname":"PT_101","description":"Presion de Cabeza","value":"258","unit":"psi"},"IHSA.Device_73.PT_101":{"id":73,"alias":"NEJO-358","tagname":"PT_101","description":"Presion de Cabeza","value":"253.333333333333","unit":"psi"},"IHSA.Device_74.PT_101":{"id":74,"alias":"NEJO-424","tagname":"PT_101","description":"Presion de Cabeza","value":"229.166666666667","unit":"psi"},"IHSA.Device_75.PT_101":{"id":75,"alias":"NEJO-725","tagname":"PT_101","description":"Presion de Cabeza","value":"350.416666666667","unit":"psi"},"IHSA.Device_76.PT_101":{"id":76,"alias":"NEJO-327H","tagname":"PT_101","description":"Presion de Cabeza","value":"282.5","unit":"psi"},"IHSA.Device_77.PT_101":{"id":77,"alias":"NEJO-99D","tagname":"PT_101","description":"Presion de Cabeza","value":"275.833333333333","unit":"psi"},"IHSA.Device_78.PT_101":{"id":78,"alias":"NEJO-256","tagname":"PT_101","description":"Presion de Cabeza","value":"257.083333333333","unit":"psi"},"IHSA.Device_79.PT_101":{"id":79,"alias":"NEJO-106","tagname":"PT_101","description":"Presion de Cabeza","value":"236.666666666667","unit":"psi"},"IHSA.Device_80.PT_101":{"id":80,"alias":"NEJO-355","tagname":"PT_101","description":"Presion de Cabeza","value":"197","unit":"psi"},"IHSA.Device_81.PT_101":{"id":81,"alias":"NEJO-140","tagname":"PT_101","description":"Presion de Cabeza","value":"396.666666666667","unit":"psi"},"IHSA.Device_82.PT_101":{"id":82,"alias":"NEJO-213","tagname":"PT_101","description":"Presion de Cabeza","value":"215","unit":"psi"},"IHSA.Device_83.PT_101":{"id":83,"alias":"NEJO-13","tagname":"PT_101","description":"Presion de Cabeza","value":"310","unit":"psi"},"IHSA.Device_84.PT_101":{"id":84,"alias":"NEJO-289","tagname":"PT_101","description":"Presion de Cabeza","value":"300","unit":"psi"},"IHSA.Device_85.PT_101":{"id":85,"alias":"NEJO-421","tagname":"PT_101","description":"Presion de Cabeza","value":"241.666666666667","unit":"psi"},"IHSA.Device_86.PT_101":{"id":86,"alias":"NEJO-298","tagname":"PT_101","description":"Presion de Cabeza","value":"206","unit":"psi"},"IHSA.Device_87.PT_101":{"id":87,"alias":"NEJO-49","tagname":"PT_101","description":"Presion de Cabeza","value":"180","unit":"psi"},"IHSA.Device_88.PT_101":{"id":88,"alias":"NEJO-59","tagname":"PT_101","description":"Presion de Cabeza","value":"365.833333333333","unit":"psi"},"IHSA.Device_89.PT_101":{"id":89,"alias":"NEJO-193","tagname":"PT_101","description":"Presion de Cabeza","value":"300.833333333333","unit":"psi"},"IHSA.Device_90.PT_101":{"id":90,"alias":"NEJO-250","tagname":"PT_101","description":"Presion de Cabeza","value":"209.583333333333","unit":"psi"},"IHSA.Device_91.PT_101":{"id":91,"alias":"NEJO-184","tagname":"PT_101","description":"Presion de Cabeza","value":"282.5","unit":"psi"},"IHSA.Device_92.PT_101":{"id":92,"alias":"NEJO-129","tagname":"PT_101","description":"Presion de Cabeza","value":"269","unit":"psi"},"IHSA.Device_93.PT_101":{"id":93,"alias":"NEJO-431","tagname":"PT_101","description":"Presion de Cabeza","value":"170","unit":"psi"},"IHSA.Device_94.PT_101":{"id":94,"alias":"NEJO-362","tagname":"PT_101","description":"Presion de Cabeza","value":"248.833333333333","unit":"psi"},"IHSA.Device_95.PT_101":{"id":95,"alias":"NEJO-460","tagname":"PT_101","description":"Presion de Cabeza","value":"300","unit":"psi"},"IHSA.Device_96.PT_101":{"id":96,"alias":"NEJO-426","tagname":"PT_101","description":"Presion de Cabeza","value":"302.5","unit":"psi"},"IHSA.Device_97.PT_101":{"id":97,"alias":"NEJO-352","tagname":"PT_101","description":"Presion de Cabeza","value":"204.166666666667","unit":"psi"},"IHSA.Device_98.PT_101":{"id":98,"alias":"NEJO-280","tagname":"PT_101","description":"Presion de Cabeza","value":"320","unit":"psi"},"IHSA.Device_99.PT_101":{"id":99,"alias":"NEJO-206","tagname":"PT_101","description":"Presion de Cabeza","value":"205","unit":"psi"},"IHSA.Device_100.PT_101":{"id":100,"alias":"NEJO-179","tagname":"PT_101","description":"Presion de Cabeza","value":"231.666666666667","unit":"psi"}}

Estas respuestas nos devuelven la lista completa de dispositivos que contienen el tag deseado asi mismo como los valores del tag por cada dispositivo.
En el caso del parámetro “DT” nos devuelve de igual forma la lista completa de dispositivos y valores del tag deseado pero añadiendo a su vez el nombre del dispositivo y la descripción del tag.

Función “GPS”
Esta función nos permite obtener las coordenadas de los devices registrados en el sistema que previamente han sido configurados mediante  CloudLoggerSCADA™. Si los devices se encuentran registrados pero no han sido configuradas sus coordenadas mediante CloudLoggerSCADA™ no será posible realizar la consulta de estas mediante la API REST.

La URL utilizada en la función “GPS” deberá llevar la siguiente estructura:
https://hostname/api/output/tagsmanager/GPS/

Un ejemplo de a utilización de la función “GPS” sería la siguiente:
https://192.190.42.38/api/json/tagsmanager/GPS/

En donde la API REST nos devolvería la siguiente respuesta:
[{"Device_1":"NEJO-544","lat":"24.85087","lng":"-98.01790","Location":"http:\/\/maps.google.es\/?q=24.85087%20-98.01790"},{"Device_2":"NEJO-420","lat":"24.73727","lng":"-98.02097","Location":"http:\/\/maps.google.es\/?q=24.73727%20-98.02097"},{"Device_3":"NEJO-430","lat":"24.74505","lng":"-98.02628","Location":"http:\/\/maps.google.es\/?q=24.74505%20-98.02628"}]

Dentro de la respuesta generada por la API REST tendremos las coordenadas de los devices al igual que una URL en la cual mediante el uso de “Google Maps” podremos visualizar la ubicación de estas coordenadas.
La URL de la ubicación en “Google Maps” emitida por la API contiene un formato con el cual no es posible acceder directamente a este mismo. Es necesario hacerle un ajuste en las diagonales “\/” convirtiéndolas en solo “/” o bien “\” para que la URL sea válida y podamos acceder la ubicación.



Módulo: “informes”
Función: PDF
Las solicitudes para el módulo de “informes” en formato PDF deben de llevar la siguiente estructura: 
https://hostname/api/output/informes/reporte/device_number,device_number/DATE1%20HOUR1_DATE2%20HOUR2

En donde:
output: determina el formato de salida en que el API REST de CloudLoggerSCADA™ emitirá los valores que puede ser:
•	json
•	array
•	html
reporte: determina el formato del reporte en que el API REST de CloudLoggerSCADA™ generará los gráficos y tablas deseadas, estos correspondientes a los formatos de reportes previamente creados mediante CloudLoggerSCADA™.
Un ejemplo de utilización del módulo “informes” es el siguiente:
https://hostname/api/json/informes/1/device_1,device_2/2017-07-30%2000:00:00_2017-08-01%2009:59:59

En donde el API REST emitiría la siguiente respuesta: 
{"error":false,"informe":"https:\/\/hostname\/uploads\/reports\/Presion_de_Linea_2017-07-30_00_00_00_2017-08-01_09_59_59.pdf"}

Esta respuesta contiene la URL del reporte generado en formato PDF por la API REST de CloudLoggerSCADA™.
La URL del reporte emitida por la API contiene un formato con el cual no es posible acceder directamente a este mismo. Es necesario hacerle un ajuste en las diagonales “\/” convirtiéndolas en solo “/” o bien “\” para que la URL sea válida y podamos acceder al reporte.



Función: EXCEL
Las solicitudes para el módulo de “informes” en formato EXCEL deben de llevar la siguiente estructura: 
https://hostname/api/outpot/informes/reporte/excel/DATE1%20HOUR1_DATE2%20HOUR2

En donde:
output: determina el formato de salida en que el API REST de CloudLoggerSCADA™ emitirá los valores que puede ser:
•	json
•	array
•	html
reporte: determina el formato del reporte en que el API REST de CloudLoggerSCADA™ generará los gráficos y tablas deseadas, estos correspondientes a los formatos de reportes previamente creados mediante CloudLoggerSCADA™.
Un ejemplo de utilización del módulo “informes” es el siguiente:
https://hostname/api/json/informes/16/excel/2018-03-24%2014:24:00_2018-03-25%2014:24:00

En donde el API REST emitiría la siguiente respuesta: 
{"error":false,"informe":"\/\/hostname\/uploads\/reports\/Reporte_PEMEX_2018-03-24_14_24_00_2018-03-25_14_24_00.xlsx"}

Esta respuesta contiene la URL del reporte generado en formato EXCEL por la API REST de CloudLoggerSCADA™.
La URL del reporte emitida por la API contiene un formato con el cual no es posible acceder directamente a este mismo. Es necesario hacerle un ajuste en las diagonales “\/” convirtiéndolas en solo “/” o bien “\” para que la URL sea válida y podamos acceder al reporte.

 
Consideraciones Generales de Utilización
El API REST de CloudLoggerSCADA™ permite un número ilimitado y sin control de conexiones, por lo que el usuario debe de considerar esto en el momento de diseñar su servicio, interface y/o aplicación.

Es recomendable llevar a cabo únicamente las solicitudes necesarias a fin de no ver afectada la estabilidad del sistema principal CloudLoggerSCADA™. 






















The CloudLoggerSCADA™ and Dysco is a trade mark and service mark of Dynamic Software-Based Controls.
All other marks are the property of their respective owners. © 2017 Dynamic Software-Based Controls, All rights reserved.
