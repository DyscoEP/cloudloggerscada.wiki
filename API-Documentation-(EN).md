
# CloudLoggerSCADA™ API REST  v.1.0 alpha

***

# Introduction

The CloudLoggerSCADA™ REST API is a service that queries data from variables, devices, tags, configurations, reports, coordinates, and more, from CloudLoggerSCADA™ system using an HTTP or HTTPS GET (read and query) request.

This service is designed to obtain data from the system without having to access it directly and through a simple HTTP or HTTPS requisition, obtain values of interest to the user for direct use on some other system, interface and /or platform.
The operations available for REST API utilization are:

* GET (Read and Consult)

## Public
This document is intended for website developers and mobile applications who wish to incorporate data acquired and recorded in real time by the SCADA CloudLogger software platform into their applications, websites, ERP systems or the like.

### Indication Requests
A CloudLoggerSCADA™ request REST API must follow as follows:

>`https://hostname/api/output/module/function/device_number_tagname/aditional?parameters`

Where "hostname" is the IP address where the CloudLoggerSCADA system resides™ and "output" is the format of the response, which can be any of the following values:

* **json**   (recommended) indicates the output format in JavaScript Object Notation (JSON).
* **array** indicates the output format in an array (recommended for plotting data and/or generating reports).
* **html** indicates the output format as HTML (HyperText Markup Languaje) (recommended for handling information via mail).

On some specific systems the CloudLoggerSCADA™ system URL may vary and may not be found directly in the root directory of the "hostname", in these cases, the URL has the following form:

>`https://hostname/folder_name/api/output/module/function/device_number_tagname/aditional?parameters`

For these cases, it is taken as "hostname", the full path to log in to the system, which would be:

>`https://hostname/folder_name/`

We recommend using HTTPS in applications that include request for production data, reports, and/or locations. By default the format and operation of CloudLoggerSCADA™ in HTTP protocol, however, at the request of the client and/or user can be made an update to migrate to HTTPS (with additional cost if the data volume is less than 1,000,000 KB billed monthly). The CloudLoggerSCADA™ REST API with HTTPS protocol request is as follows:

>`https://hostname/api/output/module/function/device_number_tagname/aditional?parameters`

The response formats are the same as those used in HTTP format as well as the Parameters of the Request.

CloudLoggerSCADA™ REST API URLs are restricted to approximately 2,000 characters, after URL encoding. Since some CloudLoggerSCADA™ URLs REST APIs may contain many "Computers" or "Devices" as well as "Tags" or "TagNames", you must consider this limit when constructing your URLs, we will henceforth concatenate both the "Device_number" and the "tagnames", being used in the CloudLoggerSCADA™ REST API as follows: "device_number_tagname".

***

## Application Parameters
Some parameters are required and others are optional. As is the norm in URLs, all parameters are separated with the character of Commercial Y (&) in cases where you apply. The following is a list of the parameters and their possible values.
**module:** indicates the module used for the request, these can be, depending on the type of data required by the user the following:

   * **tagsmanager-** Gives the user values of certain devices/tags of a specified time interval.

   * **Reports-** Delivers to the user the URL of a generated report with charts and tables of certain devices of a specific time interval.

Required parameters are required to get a valid response from the CloudLoggerSCADA™ REST API, as well as their correct configuration, each required parameter has its additional settings and parameters to create a valid request to the CloudLoggerSCADA™ REST and get an appropriate response.

All non-valid requests made to the CloudLoggerSCADA™ REST API, will not receive a response however in some cases, the user may get per response:
- HTML tables without content
- Brackets: []
- Empty Arrangements: array(0){}
 
These responses are regularly issued by the CloudLoggerSCADA™ REST API when the user makes an unvalidated request or a request with incomplete parameters or a request with a date in the future.

***

## Module Configuration Parameters (module)
Each module has parameters defined for its configuration, so the user must use those parameters in order to issue valid requests to the CloudLoggerSCADA™ REST API. 

### Module: "tagsmanager"
Requests for the "tagsmanager" module must have the following structure:

>`https://hostname/api/output/tagsmanager/function/device_number_tagname,device_number_tagname/date_hour`

where:
output: Determines the output format in which the CloudLoggerSCADA™ REST API will emit values that can be:
   *Json
   *Array
   *Html


### Functions Available in Module "tagsmanager"

The FUNCTION Parameter sets the functions that the module has, depending on the type or type of information that the user requires from the CloudLoggerSCADA™ system, the functions with which it currently has are as follows:
* **check_system –** this feature is used by the REST API to check the existing version and functionality of the CloudLoggerSCADA™ Software platform also known as "Hello World".
* **tag_list –**   this function allows the user to know the "tags" or "tagnames" that are currently registered in the CloudLoggerSCADA™ system.
* **device_list –**   this feature allows the user to know the "devices" or "devices" currently registered in the CloudLoggerSCADA™ system.
* **total_tags –** using this function the user can obtain the numeric total of "tags" or "tagnames" registered in the system.
* **data –** where the CloudLoggerSCADA™ REST API issues all parameters or configuration data from one or multiple "device_number_tagname".
* **average –** where the CloudLoggerSCADA™ REST API emits averaged values and 1-hour intervals of one or multiple "device_number_tagname".
* **realtime –** where the CloudLoggerSCADA™ REST API issues real-time values recorded within a default span of 24 hours, i.e. all values recorded in the system of one or multiple "device_number_tagname".
* **alarms –** with this function the user gets a list of alarms currently recorded in the CloudLoggerSCADA™ system.


### Hello World with CloudLoggerSCADA™ REST API (Function "check_system")

>`https://hostname/api/output/tagsmanager/check_system`

An example of a request to the Hello World REST API would be:

>`https://hostname/api/json/tagsmanager/check_system`

Where the REST API would issue the following response:

>`"CLOUDLOGGERSCADA™ INSTALLED":"version":"1.0 alpha"`

The Hello World of the CloudLoggerSCADA™ REST API basically returns to the user the state of the system and the version that is running. The current CloudLoggerSCADA™ REST API version is: "1.0 alpha".

### Function "tag_list"
The "tag_list" function should be used as a starting point to start some integration and/or interface to the CloudLoggerSCADA™ system via the REST API. The first thing the user should know is the universe of "tags" or "tagsname" that the CloudLoggerSCADA™ system has. This application is made up of the following:

>`https://hostname/api/output/tagsmanager/tag_list`

An example of using the "tag_list" function is as follows:

>`https://hostname/api/json/tagsmanager/tag_list`

Where the REST API would issue the following response:

>`•"PT_102":"TableIndex":4622,"URL":"Data. Device_8.PT_102","device":8,"tagname":"PT_102","tagtimestamp":"2017-03-27 11:14:51 ","tagvalue":"74.41","alias":"Topen 3 JOB 412484","description":"TR Pressure","unit":"Kg/cm2"," hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","PT_101":"TableIndex":4623,"URL":"Data. Device_8.PT_101","device":8,"tagname":"PT_101","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"24.77","alias":"Topen 3 JOB 412484","description":"TP Pressure","unit":"Kg/cm2","Presion TP","unit":"Kg/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","PT_103":"TableIndex":4624,"URL":"Data. Device_8.PT_103","device":8,"tagname":"PT_103","tagtimestamp":"2017-03-27 11:14:51" "tagvalue":"20.56","alias":"Topen 3 JOB 412484","description":"LDD Pressure","unit":"Kg/cm2"," hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","VIA_01":"TableIndex":4715,"URL":"MG. Device_30.VIA_01","device":30,"tagname":"VIA_01","tagtimestamp":"2017-03-27 11:15:"tagtimestamp":"2017-03-27 11:15:15:"tagtimestamp":"2017-03-27 11:15:52","tagvalue":"933","alias":"Castarrical","description":"Motor Speed","unit":"RPM","hihi":2000,""hihi_s":0,"hi":1500,"hi_s":0,"lo":400,"lo_s":0,"lolo":0," lolo_s ":0,"roc":20,"roc_s":0,"status":"Normal","PIA_12":"TableIndex":4629,"URL":"Data. Device_8.PIA_12","device":8,"tagname":"PIA_12","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"19.05","alias":"Topen 3 JOB 412484","":"Pre-pressure of Suck","unit":"Kg/cm2","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lo_s," "lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","PIA_05":"TableIndex":4630,"URL":"Data. Device_8.PIA_05","device":8,"tagname":"PIA_05","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"73.53","alias":"Topen 3 JOB 412484","description":"Download Pressure","unit":"Kg/cm2","Description":"Pressure of The Download","unit":"Kg/cm2".""hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," "lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","FIA_02":"TableIndex":4631,"URL":"Data. Device_8.FIA_02","device":8,"tagname":"FIA_02","tagtimestamp":"2017-03-27 11:14:14:251","tagvalue":"2.51","alias":"Topen 3 JOB 412484","description":"Injected Gas Flow","unit":"mmpcd",""hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","FIA_01":"TableIndex":4632,"URL":"Data. Device_8.FIA_01","device":8,"tagname":"FIA_01","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"16","alias":"Topen 3 JOB 412484","description":"Produced Gas Flow","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s hi_s <3> <1>":0,"roc":0,"roc_s":0,"status":"Normal","PIA_10":"TableIndex":4633,"URL":"Data. Device_8.PIA_10","device":8,"tagname":"PIA_10","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"20.52","alias":"Topen 3 JOB 412484","description":"Separation Pressure","unit":"Kg/cm2","Description":"Separation Pressure","unit":"Kg/cm2",""hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","TIA_10":"TableIndex":4634,"URL":"Data. Device_8.TIA_10","device":8,"tagname":"TIA_10","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"35","alias":"Topen 3 JOB 412484","description":"Succion temperature","unit":"C","hihi ":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s lo_s":0,"lolo":0," <3> <3>":0,"roc":0,"roc_s":0,"status":"Normal","TIA_03":"TableIndex":4635,"URL":"Data. Device_8.TIA_03","device":8,"tagname":"TIA_03","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"49","alias":"Topen 3 JOB 412484","description":"Discharge Temperature","unit":"C","hihi ":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","TT_103":"TableIndex":4625,"URL":"Data. Device_8.TT_103","device":8,"tagname":"TT_103","tagtimestamp":"2017-03-27 11:14:51","tagvalue":"25.13","alias","alias","alias"",:"Topen 3 JOB 412484","description":"LDD Temperature","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s <4>":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"-,"FIA_03":"TableIndex":4651,"URL":"Usertags.Device_9 FIA_03":"TableIndex":4651,"URL":"Usertags.FIA_03":"TableIndex":4651,"URL":"Usertags.FIA_03":"TableIndex":4651,"URL":"Usertags.FIA_03":"TableIndex":4651,"URL":"Usertags.FIA_03"."TableIndex":4651,"URL":"Usertags.FIA_03":"TableIndex":4651,"URL":"Usertags.<1> <2>.FIA_03","device":9,"tagname":"FIA_03","tagtimestamp":"2017-03-27 11:17:35","tagvalue":"45.2","alias" :"Jolote 21-C - JOB 412556","description":"Flow Instant oil","unit":"BPH","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"what ":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","N-/A":"TableIndex":4627,"URL":"Data. Device_8.SPARE_82","device":8,"tagname":"N-/A","tagtimestamp":"2017-03-27 11:14:14:251","tagvalue":"0","alias":"Topen 3 JOB 412484","description":"N-/A","unit":"N/A","hihi ":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","PIA_01":"TableIndex":4505,"URL":"Data. Device_98.PIA_01","device":98,"tagname":"PIA_01","tagtimestamp":"2017-02-23 13:34:"tagtimestamp":"2017-02-23 13:34:34:"tagtimestamp":"2017-02-23 13:34:11","tagvalue":"0","alias":"Ayocote 27","description":"Manifold pressure","unit":"psi","hihi":0 "hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s ":0,"roc":0,"roc_s":0,"status":"Normal"-,"PIA_08":"TableIndex":4636,"URL":"Data. Device_8.PIA_08","device":8,"tagname":"PIA_08","tagtimestamp":"2017-03-27 11:14:14:251","tagvalue":"106","alias":"Topen 3 JOB 412484","description":"Press FM Turbine","unit":"psi","hihi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s ":0,"roc":0,"roc_s":0,"status":"Normal","PD_200":"TableIndex":4725,"URL":"MG. Device_30.PD_200","device":30,"tagname":"PD_200","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"33.25","alias":"Castarrical","description":"Presion Differential (GC)","unit":"Inch H2O","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0 ,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","PD_100":"TableIndex":4720,"URL":"MG. Device_30.PD_100","device":30,"tagname":"PD_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"156","alias":"Castarrical","description":"Presion Differential (D)","unit":"Inch H2O","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0 ,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","ETM_100":"TableIndex":4716,"URL":"MG. Device_30.ETM_100","device":30,"tagname":"ETM_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"30903","alias":"Castarrical","description":"Operating Time","unit":"H","hihi":0 "hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s"."lolo_s".:0,"roc":0,"roc_s":0,"status":"Normal"-,"ESD_100":-"TableIndex":4717,"URL":"MG. Device_30.ESD_100","device":30,"tagname":"ESD_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"1","alias":"Castarrical","description":"Code" of Stop","unit":"-","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","TT_300":"TableIndex":4714,"URL":"MG. Device_30.TT_300","device":30,"tagname":"TT_300","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"0","alias":"Castarrical","description":"Temperature Suction General","unit":"C","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo""lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","TT_200":"TableIndex":4723,"URL":"MG. Device_30.TT_200","device":30,"tagname":"TT_200","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"0","alias":"Castarrical","description":"Temperature (GC)","unit":"C","hihi":0," hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","TT_100":"TableIndex":4718,"URL":"MG. Device_30.TT_100","device":30,"tagname":"TT_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"103.5","alias":"Castarrical","description":"Temperature (D)","unit":"C","hihi":0 "hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s ":0,"roc":0,"roc_s":0,"status":"Normal","PT_300":"TableIndex":4713,"URL":"MG. Device_30.PT_300","device":30,"tagname":"PT_300","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"0","alias":"Castarrical","description":"Presion de Suction General","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","PS_200":"TableIndex":4724,"URL":"MG. Device_30.PS_200","device":30,"tagname":"PS_200","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"82","alias":"Castarrical","description":"Presion Static (GC)","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo"":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","PS_100":"TableIndex":4719,"URL":"MG. Device_30.PS_100","device":30,"tagname":"PS_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"824","alias":"Castarrical","description":"Presion Static (D)","unit":"psi","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo""lolo"":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","FQI_103":"TableIndex":4596,"URL":"shishito. Device_24.FQI_103","device":24,"tagname":"FQI_103","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"4.16","alias":"Shishito 4","description":"Flow Accumulated Day Previous (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo""lolo"":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","FQI_102":"TableIndex":4597,"URL":"shishito. Device_24.FQI_102","device":24,"tagname":"FQI_102","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"925.22","alias":"Shishito 4","description":"Total Accumulated Flow (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0 ,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","FQI_101":"TableIndex":4722,"URL":"MG. Device_30.FQI_101","device":30,"tagname":"FQI_101","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"1.71","alias":"Castarrical","description":"Accumulated Flow Dia (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s ":0,"roc":0,"roc_s":0,"status":"Normal","FQI_100":"TableIndex":4721,"URL":"MG. Device_30.FQI_100","device":30,"tagname":"FQI_100","tagtimestamp":"2017-03-27 11:15:52","tagvalue":"7.34","alias":"Castarrical","description":"Flow Volumetric (D)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","FQI_203":"TableIndex":4592,"URL":"shishito. Device_24.FQI_203","device":24,"tagname":"FQI_203","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"0","alias":"Shishito 4","description":"Accumulated Flow Day Previous (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo ":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","FQI_202":"TableIndex":4593,"URL":"shishito. Device_24.FQI_202","device":24,"tagname":"FQI_202","tagtimestamp":"2017-03-27 11:17:15","tagvalue":"0","alias":"Shishito 4","description"::"Total Accumulated Flow (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"-,"FQI_201":"TableIndex":4727,"URL":"MG. Device_30.FQI_201","device":30,"tagname":"FQI_201","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"0.12","alias":"Castarrical","description":"Cumulative Flow Dia (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"lo_s":0,"lolo":0," lolo_s ":0,"roc":0,"roc_s":0,"status":"Normal","FQI_200":"TableIndex":4726,"URL":"MG. Device_30.FQI_200","device":30,"tagname":"FQI_200","tagtimestamp":"2017-03-27 11:13:52","tagvalue":"0.24","alias":"Castarrical","description":"Flow Volumetric (GC)","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0," lo_s hi_s":0,"hihi_s"hi_s"0,"lo":0," <2> <5>":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal","TOT_101"" :"TableIndex":4667,"URL":"Usertags.Device_99.TOT_101","device":99,"tagname":"TOT_101","tagtimestamp ":"2017-03-27 11:16:50","tagvalue":"40.14","alias":"Totalized MG Contract","description":"Managed Gas Volume","unit":"mmpcd","hihi":0,"hihi_s":0,"hi":0,"hi_s":0,"lo":0,"it":0,"hihi":0,"hi":0,"hi_s":0,"it":0":0,"hi_s":0,"what":0,"it":0,"hi":0,"hi_s":0,"what":0,"it0,"lo_s":0,"lolo":0,"lolo_s":0,"roc":0,"roc_s":0,"status":"Normal"`

This response contains the data recorded at that time from the system's "tags" or "tagnames", which the user must use as a reference to issue requests in functions that require the name of the "tag" or "tagname".


### Function "device_list"
This function is also elementary in the initial design of a system and/or interface using the CloudLoggerSCADA™ REST API, it is necessary that the user knows the number of "devices" or "computers" registered in the CloudLoggerSCADA™ System and is formed as follows:

>`https://hostname/api/output/tagsmanager/device_list`

An example of using the "device_list" function is as follows:

>`https://hostname/api/json/tagsmanager/device_list`

Where the REST API would issue the following response:

>`"Sini 3 - JOB 30553":"deviceID":93","Sini 6 - JOB 30550":"deviceID":94","Sen 138 - JOB 30551":-"deviceID":94-,"Sen 138 - JOB 30551":-"deviceID":94-,"Sen 138 - JOB 30551":-""deviceID":86","Sen 118 - JOB 30552":"deviceID":90","Shishito 91":"deviceID":97","Pache 1":"deviceID ":63","Pache 21 - JOB 412554":"deviceID":51","Pache 23":"deviceID":64","Port Ceiba 107 - JOB 412604":"deviceID":46","Port Ceiba 112 - JOB 412607":"deviceID":45,"Bricol 2DL - 412559":"deviceID":7 ,"Bricol 2DL (200 HP) - JOB 30555":"deviceID":79","Rabasa 4":"deviceID":23","Rabasa 3":"deviceID":22,"deviceID":22,"deviceID":22," "Rabasa 2":"deviceID":21","Ayocote 27":"deviceID":98","Chipilin 3 - JOB 412558":"deviceID":15,"Palangre 1 - JOB 412560":"deviceID":76","Jolote 21-C - JOB 412556":"deviceID":9","Jolote 101":"deviceID":82,"Bellota 73 - JOB 30557":"deviceID":3","Shishito 5":"deviceID":25","Shishito 4":"deviceID":24" ,"Topen 3 JOB 412484":"deviceID":8","Ogarrio":"deviceID":26","Totalized MG Contract":"deviceID":99,"Soldiers ":"deviceID":27","Bright":"deviceID":28","Artesa":"deviceID":29","Castarrical":"deviceID":30'`

This response contains the data recorded at that time from the system's "devices", which the user must use as a reference to issue requests in functions that require the name of the "device" or "computer".


### Function "total_tags"
This function is used to be able to know exactly the total number of "tags" or "tagnames" registered in the CloudLoggerSCADA™ system for each "device" or "computer" and is made up of the following:

>`https://hostname/api /output/tagsmanager/total_tags`

An example of using the "total_tags" function is as follows:

>`https://hostname/api/json/tagsmanager/total_tags`

Where the REST API would issue the following response:

>`"Total tags":445`

This response contains the total number of system "tags" or "tagsnames" for each "device" or "computer".



