
# CloudLoggerSCADA™ API REST  v.1.0 alpha

***

# Introduction

The **CloudLoggerSCADA™** REST API is a service that queries data from variables, devices, tags, configurations, reports, coordinates, and more, from the **CloudLoggerSCADA™** system using an HTTP or HTTPS get (read and query) request. 

The operations available for REST API utilization are:

* GET (Read and Consult)

## Public 

This document is intended for website developers and mobile applications who wish to incorporate data acquired and recorded in real time by the SCADA CloudLogger software platform into their applications, websites, ERP systems or the like.

### Indication Requests
A **CloudLoggerSCADA™** REST API request must follow the following:

>`https://hostname/api/output/module/function/device_number_tagname/aditional?parameters`

Where "hostname" is the IP address where the CloudLoggerSCADA system resides™ and "output" is the format of the response, which can be any of the following values:

* **json** (recommended)indicates the output format in JavaScript Object Notation (JSON).
 
* **array** indicates the output format in an array (recommended for plotting data and/or generating reports).

* **html** indicates the output format as HTML (HyperText Markup Languaje) (recommended for handling information via mail).

On some specific systems the CloudLoggerSCADA system URL™ may vary and may not be found directly in the root directory of the "hostname", in these cases, the URL has the following form: 

>`https://hostname/folder_name/api/output/module/function/device_number_tagname/aditional?parameters`

For these cases, it is taken as "hostname", the full path to log in to the system, which would be:

>`https://hostname/folder_name/`

We recommend using HTTPS in applications that include request for production data, reports, and/or locations. By default the format and operation of CloudLoggerSCADA™ in HTTP protocol, however, at the request of the client and/or user can be made an update to migrate to HTTPS (with additional cost if the data volume is less than 1,000,000 KB billed monthly). The CloudLoggerSCADA™ REST API with HTTPS protocol request is as follows:

>`https://hostname/api/output/module/function/device_number_tagname/aditional?parameters`

The response formats are the same as those used in HTTP format as well as the Parameters of the Request.

CloudLoggerSCADA™ REST API URLs are restricted to approximately 2,000 characters, after URL encoding. Since some CloudLoggerSCADA™ URL REST APIs may contain many "Computers" or "Devices" as well as "Tags" or "TagNames", you must consider this limit when constructing your URLs, we will henceforth concatenate both the "Device_number" and the "tagnames", being used in the CloudLoggerSCADA™ REST API as follows: "device_number_tagname".

***

## Application Parameters

Some parameters are required and others are optional. As is the norm in URLs, all parameters are separated with the character of Commercial Y (&) in cases where you apply. The following is a list of the parameters and their possible values.

### Mandatory Parameters

   * **module:** indicates the module used for the request, these can be, depending on the type of data required by the user the following:

   * **tagsmanager-** Gives the user values of certain devices/tags of a specific time interval

   * **reports-** Gives the user the URL of a generated report with charts and tables of certain devices of a specific time interval.

Required parameters are required to obtain a valid response from the **CloudLoggerSCADA™** REST API, as well as its correct configuration, each required parameter has its additional settings and parameters to create a valid request to the **CloudLoggerSCADA™** REST API and get an appropriate response.

All invalid requests made to the **CloudLoggerSCADA™** REST API will not receive a response however in some cases, the user may get per response:

- HTML tables without content
- Brackets: []
- Empty fixes: array(0){}

These responses are regularly issued by the **CloudLoggerSCADA™** REST API when the user makes an invalid request or a request with incomplete parameters or a request with a date in the future.

***

## Module Configuration Parameters (module)
Each module has parameters defined for its configuration, so the user must use those parameters in order to issue valid requests to the **CloudLoggerSCADA™** REST API.


### Module: "tagsmanager"
Requests for the "tagsmanager" module must have the following structure: 

>`https://hostname/api/output/tagsmanager/function/device_number_tagname,device_number_tagname/date_hour`

Where:
output: Determines the output format in which the CloudLoggerSCADA REST API™ will emit values that can be:
   *json
   *array
   *html


### Functions Available in Module "tagsmanager"

The FUNCTION Parameter sets the functions that the module has, depending on the type or type of information that the user requires from the CloudLoggerSCADA system™, the functions with which it currently has are as follows:

* **check_system –** This feature is used by the REST API to check the existing version and functionality of the CloudLoggerSCADA™ Software platform also known as "Hello World".

* **tag_list –** this function allows the user to know the "tags" or "tagnames" that are currently registered in the CloudLoggerSCADA™ system.

* **device_list –** This feature allows the user to know the "devices" or "devices" currently registered in the CloudLoggerSCADA™ system.

* **total_tags** – using this function the user can obtain the numeric total of "tags" or "tagnames" registered in the system.

* **Data –** where the CloudLoggerSCADA™ REST API issues all parameters or configuration data for one or multiple "device_number_tagname".

* **average –** where the CloudLoggerSCADA™ REST API emits averaged values and 1-hour intervals of one or multiple "device_number_tagname".

* **realtime –** where the CloudLoggerSCADA™ REST API issues real-time values recorded within a 24-hour default period, i.e. all values recorded in the system of one or multiple "device_number_tagname".

* **alarms –** with this function the user gets a list of alarms currently recorded in the CloudLoggerSCADA™ system.

Hello World with CloudLoggerSCADA REST API™ (Check_system Function)
The "Hello World" or "check_system" function is the rigorous initial request that must be made by that user or developer who wants to use the CloudLoggerSCADA REST API™ and is made up as follows: 

>`https://hostname/api/output/tagsmanager/check_system`

An example of a request to the Hello World REST API would be:

>`https://hostname/api/json/tagsmanager/check_system`

Where the REST API would issue the following response: 

>`CLOUDLOGGERSCADA™ INSTALLED":"version":"1.0 alpha`

The Hello World of the CloudLoggerSCADA™ REST API basically returns to the user the state of the system and the version that is running. The current CloudLoggerSCADA™ REST API version is: "1.0 alpha".

### Function "tag_list"

The "tag_list" function should be used as a starting point to start some integration and/or interface to the CloudLoggerSCADA™ system via the REST API. The first thing the user should know is the universe of "tags" or "tagsname" that the CloudLoggerSCADA™ system has. This application is made up of the following: 

>`https://hostname/api/output/tagsmanager/tag_list`

An example of using the "tag_list" function is as follows: 

>`https://hostname/api/json/tagsmanager/tag_list`

Where the REST API would issue the following response:

>`{"PT_102":{"TableIndex":4622,"URL":"DATOS.Device_8.PT_102","device":8,"tagname":"PT_102","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"74.41","alias":"Topen 3 JOB 412484","description":"Presion TR","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PT_101":{"TableIndex":4623,"URL":"DATOS.Device_8.PT_101","device":8,"tagname":"PT_101","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"24.77","alias":"Topen 3 JOB 412484","description":"Presion TP","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PT_103":{"TableIndex":4624,"URL":"DATOS.Device_8.PT_103","device":8,"tagname":"PT_103","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"20.56","alias":"Topen 3 JOB 412484","description":"Presion LDD","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"VIA_01":{"TableIndex":4715,"URL":"MG.Device_30.VIA_01","device":30,"tagname":"VIA_01","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"933","alias":"Castarrical","description":"Velocidad del Motor","unit":"RPM","hihi":2000,"hihi_s":0,"hi":1500,"hi_s":0,"lo":400,"lo_s":0,"lolo":0,"lolo_s":0,"roc":20,"roc_s":0,"status":"Normal"},"PIA_12":{"TableIndex":4629,"URL":"DATOS.Device_8.PIA_12","device":8,"tagname":"PIA_12","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"19.05","alias":"Topen 3 JOB 412484","description":"Presion de Succion","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PIA_05":{"TableIndex":4630,"URL":"DATOS.Device_8.PIA_05","device":8,"tagname":"PIA_05","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"73.53","alias":"Topen 3 JOB 412484","description":"Presion de la Descarga","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FIA_02":{"TableIndex":4631,"URL":"DATOS.Device_8.FIA_02","device":8,"tagname":"FIA_02","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"2.51","alias":"Topen 3 JOB 412484","description":"Flujo de Gas Inyectado","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FIA_01":{"TableIndex":4632,"URL":"DATOS.Device_8.FIA_01","device":8,"tagname":"FIA_01","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"16","alias":"Topen 3 JOB 412484","description":"Flujo de Gas Producido","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PIA_10":{"TableIndex":4633,"URL":"DATOS.Device_8.PIA_10","device":8,"tagname":"PIA_10","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"20.52","alias":"Topen 3 JOB 412484","description":"Presion de Separacion","unit":"Kg\/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TIA_10":{"TableIndex":4634,"URL":"DATOS.Device_8.TIA_10","device":8,"tagname":"TIA_10","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"35","alias":"Topen 3 JOB 412484","description":"Temperatura de Succion","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TIA_03":{"TableIndex":4635,"URL":"DATOS.Device_8.TIA_03","device":8,"tagname":"TIA_03","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"49","alias":"Topen 3 JOB 412484","description":"Temperatura de Descarga","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TT_103":{"TableIndex":4625,"URL":"DATOS.Device_8.TT_103","device":8,"tagname":"TT_103","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"25.13","alias":"Topen 3 JOB 412484","description":"Temperatura LDD","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FIA_03":{"TableIndex":4651,"URL":"Usertags.Device_9.FIA_03","device":9,"tagname":"FIA_03","tagtimestamp":"2017-03-27 11:17:35","tagvalue":"45.2","alias":"Jolote 21-C - JOB 412556","description":"Flujo Instantaneo de Aceite","unit":"BPH","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"N\/A":{"TableIndex":4627,"URL":"DATOS.Device_8.SPARE_82","device":8,"tagname":"N\/A","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"0","alias":"Topen 3 JOB 412484","description":"N\/A","unit":"N\/A","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PIA_01":{"TableIndex":4505,"URL":"DATOS.Device_98.PIA_01","device":98,"tagname":"PIA_01","tagtimestamp":"2017-02-23 13:34:11","tagvalue":"0","alias":"Ayocote 27","description":"Presion del Manifold","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PIA_08":{"TableIndex":4636,"URL":"DATOS.Device_8.PIA_08","device":8,"tagname":"PIA_08","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"106","alias":"Topen 3 JOB 412484","description":"Presion FM Turbine","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PD_200":{"TableIndex":4725,"URL":"MG.Device_30.PD_200","device":30,"tagname":"PD_200","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"33.25","alias":"Castarrical","description":"Presion Diferencial (GC)","unit":"Inch H2O","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PD_100":{"TableIndex":4720,"URL":"MG.Device_30.PD_100","device":30,"tagname":"PD_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"156","alias":"Castarrical","description":"Presion Diferencial (D)","unit":"Inch H2O","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"ETM_100":{"TableIndex":4716,"URL":"MG.Device_30.ETM_100","device":30,"tagname":"ETM_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"30903","alias":"Castarrical","description":"Tiempo de Operacion","unit":"H","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"ESD_100":{"TableIndex":4717,"URL":"MG.Device_30.ESD_100","device":30,"tagname":"ESD_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"1","alias":"Castarrical","description":"Codigo de Paro","unit":"-","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TT_300":{"TableIndex":4714,"URL":"MG.Device_30.TT_300","device":30,"tagname":"TT_300","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"0","alias":"Castarrical","description":"Temperatura Succion General","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TT_200":{"TableIndex":4723,"URL":"MG.Device_30.TT_200","device":30,"tagname":"TT_200","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"0","alias":"Castarrical","description":"Temperatura (GC)","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TT_100":{"TableIndex":4718,"URL":"MG.Device_30.TT_100","device":30,"tagname":"TT_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"103.5","alias":"Castarrical","description":"Temperatura (D)","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PT_300":{"TableIndex":4713,"URL":"MG.Device_30.PT_300","device":30,"tagname":"PT_300","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"0","alias":"Castarrical","description":"Presion de Succion General","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PS_200":{"TableIndex":4724,"URL":"MG.Device_30.PS_200","device":30,"tagname":"PS_200","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"82","alias":"Castarrical","description":"Presion Estatica (GC)","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"PS_100":{"TableIndex":4719,"URL":"MG.Device_30.PS_100","device":30,"tagname":"PS_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"824","alias":"Castarrical","description":"Presion Estatica (D)","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_103":{"TableIndex":4596,"URL":"shishito.Device_24.FQI_103","device":24,"tagname":"FQI_103","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"4.16","alias":"Shishito 4","description":"Flujo Acumulado Dia Anterior (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_102":{"TableIndex":4597,"URL":"shishito.Device_24.FQI_102","device":24,"tagname":"FQI_102","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"925.22","alias":"Shishito 4","description":"Flujo Acumulado Total (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_101":{"TableIndex":4722,"URL":"MG.Device_30.FQI_101","device":30,"tagname":"FQI_101","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"1.71","alias":"Castarrical","description":"Flujo Acumulado Dia (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_100":{"TableIndex":4721,"URL":"MG.Device_30.FQI_100","device":30,"tagname":"FQI_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"7.34","alias":"Castarrical","description":"Flujo Volumetrico (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_203":{"TableIndex":4592,"URL":"shishito.Device_24.FQI_203","device":24,"tagname":"FQI_203","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"0","alias":"Shishito 4","description":"Flujo Acumulado Dia Anterior (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_202":{"TableIndex":4593,"URL":"shishito.Device_24.FQI_202","device":24,"tagname":"FQI_202","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"0","alias":"Shishito 4","description":"Flujo Acumulado Total (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_201":{"TableIndex":4727,"URL":"MG.Device_30.FQI_201","device":30,"tagname":"FQI_201","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"0.12","alias":"Castarrical","description":"Flujo Acumulado Dia (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"FQI_200":{"TableIndex":4726,"URL":"MG.Device_30.FQI_200","device":30,"tagname":"FQI_200","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"0.24","alias":"Castarrical","description":"Flujo Volumetrico (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"},"TOT_101":{"TableIndex":4667,"URL":"Usertags.Device_99.TOT_101","device":99,"tagname":"TOT_101","tagtimestamp":"2017-03-27 11:16:50","tagvalue":"40.14","alias":"Totalizados Contrato MG","description":"Volumen de Gas Manejado","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"}}`

