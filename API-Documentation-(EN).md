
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
   * Json

   * Array

   * Html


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


### Function "data"
This function is used to get the values of all properties that have a specific "tag" or "tagname" configured, this includes:

   * **tagname:** Tag Assigned in the System
   * **tagvalue:** Value you currently have registered
   * **description:** Contains the description of the Tagname
   * **tableindex:** The numeric index in which the "tagname" is registered
   * **url:** The unique path of "Tag"
   * **tagtimestamp:** The date and time the last value was recorded (TagValue)
   * **unit:** The unit in which a certain Tag is registered
   * **hihi:** The value set for the HIHI alarm limit
   * **hi:** The value set for the HI alarm limit
   * **Lolo:** The value configured for the LOLO alarm limit
   * **What:** The value configured for the LO alarm limit
   * **roc:** The value configured for the ROC alarm limit
   * **hi_s:** The alarm status for the HI alarm limit (Active-1, Non-Active-0)
   * **hihi_s:** The alarm status for the HIHI alarm limit (Active-1, Non-Active-0)
   * **lo_s:** The alarm status for the LO alarm limit (Active-1, Non-Active-0)
   * **lolo_s:** The alarm status for the LOLO alarm limit (Active-1, Non-Active-0)
   * **roc_s:** The alarm status for the ROC alarm limit (Active-1, Non-Active-0)
   * **status:** The current status of the "tag"
   * **target:** The target unit value of the tag.
   * **device:** The number of "device" to which the "tag" is associated

All this information is used for the operation of system services by each and every "tags" that exist in the CloudLoggerSCADA™ system and is available in the REST API, this parameter allows the use of "," as a separator between "devices_number_tagname" in such a way that the user in the same request can obtain the data or values of the amount of "devices_number_tagname" that it requires.  The REST API would be made up as follows:

>`https://hostname/api/output/tagsmanager/data/device_number_tagname,device_number_tagname`

An example of using the "data" function is as follows:

>`https://hostname/api/json/tagsmanager/data/device_3_PT_102,device_3_PT_103`

Where the REST API would issue the following response:

>`["tagname":"PT_102","tagvalue":"51.43","description":"TR Pressure","TableIndex":4568,"URL":"DATA. Device_3.PT_102","tagtimestamp":"2017-03-27 11:48:49","unit":"Kg/cm2","hihi":0,"hi":0,"lolo":0,""lo":0,"roc":0,"hi_s":0,"hihi_s":0,"lo_s":0,"lolo_s":0,"roc_s":0,"status":"Normal","device":"3"-]`

This response contains the information and values recorded by each and every one of the "tag" properties configured by the user in the request.

### Function "average"
The "average" function requires the most system resources, derived from acquiring all the data from a given "device_number_tagname" in a given time period, sectioning it at 1-hour intervals, getting the average at each 1-hour interval, and returning the results to the user.

The common use of the "average" function for some additional system and/or interface is to generate various reports.

The parameters that the user must configure to make use of the "average" function are as follows:

   * **device_number_tagname:** indicates the number of the system "device" or "device" as well as the name of the "tagname" or "tag" from which the request intends to acquire the data, both values are concatenated with the following form: "device_number_tagname" obtaining what would be the unique path of the "tagname" or "tag", this parameter allows the use of "," as a separator between "devices_number_tagname" in such a way that the user in the same request can get the data or values of the amount of "devices_number_tagname" that it requires.
   * **date_time:** indicates the start tempo of which the value will be taken for the request, it must come in the following format: Y-m-d_H:M:S (2001-12-13_00:00:00)

An example of a successful request for the "tagsmanager" module using the "average" function is as follows:

>`https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/2016-12-13_00:00:00`

Where the CloudLoggerSCADA™ REST API would return the following response to the user:

>`"2016-12-13 00:00:00":"device_94_via_01":"1562.08","device_90_via_01":"1506.50","device_93_via_01":""1380.35","device_3_via_01":"1607.68"-,"2016-12-13 01:00:00":"device_94_via_01":"1563."1563."1563."1563."1563."1563."1563."1563.".1563."1563.11","device_90_via_01":"1504.73","device_93_via_01":"1363.29","device_3_via_01":"1609.18","2016-12-13 02:00:00":"device_94_via_01":"1560.57","device_90_via_01":"1504.88","device_93_via_01":"1362.07" ,"device_3_via_01":"1606.93","2016-12-13 03:00:00":"device_94_via_01":"1563.69","device_90_via_01"". :"1503.29","device_93_via_01":"1358.10","device_3_via_01":"1605.38"-,"2016-12-13 04:00:"2016-12-13 04:00::1605.38"-,"2016-12-13 04:00::00":"device_94_via_01":"1568.17","device_90_via_01":"1502.57","device_93_via_01":"1351.66","device_3_via_01":"160 6.24","2016-12-13 05:00:00":"device_94_via_01":"1567.25","device_90_via_01":"1501.93" ,"device_93_via_01":"1349.38","device_3_via_01":"1604.14","2016-12-13 06:00:00":"device_94_via_01":2016-12-13 06:00:00":"device_94_via_01":2016-12-13 06:00:00":"device_94_via_01":"device_94_via_01":2016-12-13 06:00:00":"device_94_via_01"::"1570.69","device_90_via_01":"1502.29","device_93_via_01":"1347.68","device_3_via_01":"1604.34","20"20 16-12-13 07:00:00":"device_94_via_01":"1572.04","device_90_via_01":"1502.42","device_93_via_01":"1358 72","device_3_via_01":"1605.76","2016-12-13 08:00:00":"device_94_via_01":"1563.00" ,"device_90_via_01":"1500.93","device_93_via_01":"1371.86","device_3_via_01":"1603.97","2016-12-13 13 13 13 13 13 13 13 13 13 13 13 13 09:00:00":"device_94_via_01":"1563.97","device_90_via_01":"1501.11","device_93_via_01":"1369.66","device_3_via_01 ":"1602.52","2016-12-13 10:00:00":"device_94_via_01":"1568.07","device_90_via_01":"85 8.07","device_93_via_01":"1375.24","device_3_via_01":"1604.24"-,"2016-12-13 11:00:00" :"device_94_via_01":"1566.54","device_90_via_01":"0.00","device_93_via_01":"1387.03","device_3_via_01":"16 06.07","2016-12-13 12:00:00":"device_94_via_01":"1565.55","device_90_via_01":"TM"device_94_via_01":"1565.55","device_90_via_01":"A"a 0.00","device_93_via_01":"1393.83","device_3_via_01":"1606.10","2016-12-13 13:00:00":"device_94_via_01":"1564.86","device_90_via_01":"0.00","device_93_via_01":"1397.62","device_3_via_01" :"1607.52","2016-12-13 14:00:00":"device_94_via_01":"1565.24","device_90_via_01":"0.0.0":"device_94_via_01":"1565.24","device_90_via_01":"0.0.0.0 "device_93_via_01":"1398.61","device_3_via_01":"1608.31","2016-12-13 15:00:00":""2016-12-13 15:00:00":"""device_94_via_01":"1565.43","device_90_via_01":"0.00","device_93_via_01":"1395.36","device_3_via_01":"1609.41"-"2016-12-13 16:00:00":"device_94_via_01":"1566.38","device_90_via_01":"0.00","device_93_via_01" :"1392.79","device_3_via_01":"1609.62"-,"2016-12-13 17:00:00":"device_94_via_01":"1570 43","device_90_via_01":"0.00","device_93_via_01":"1399.00","device_3_via_01":"1610.90","2016-12 13 18:00:00":"device_94_via_01":"1573.96","device_90_via_01":"0.00","device_93_via_01":"1397.41","device_90_via_01":"0.00","device_93_via_01":"1397.41","device_90_via_01":"0.00","device_93_via_01":"1397.41","device_90_via_01":"0.00","device_93_via_01":"1397.41","device_90_via_01":"0.00","device_93_via_01":"1397.41","device_3_via_01 device_90_via_01":"0.00"":"1612.38","2016-12-13 19:00:00":"device_94_via_01":"1572.22","device_90_via_01" :"0.00","device_93_via_01":"1397.63","device_3_via_01":"1610.97"-,"2016-12-13 20:00:000 ":"device_94_via_01":"1571.00","device_90_via_01":"765.72","device_93_via_01":"1425.82","device_3_via_01":"1610 83","2016-12-13 21:00:00":"device_94_via_01":"1570.25","device_90_via_01":"1501.68",""device_94_via_01":"1570.25","device_90_via_01":"1501.68","""device_90_via_01 device_93_via_01":"1411.04","device_3_via_01":"1607.93","2016-12-13 22:00:00":"device_94_via_01" :"1570.00","device_90_via_01":"1504.71","device_93_via_01":"1386.79","device_3_via_01":"1609.76","2016-12-13 23:"1609.76","2016-12-13 23::1609.76","2016-12-13 23:"1609.76","2016-12-13 23::"1609.76","2016-12-13 23::1609.76:"2016-12-13 23:1609.76:"2016-12-12-13 00:00":"device_94_via_01":"1567.32","device_90_via_01":"1501.64","device_93_via_01":"1401.79","device_3_via_01":"1607.10"-`

By default the CloudLoggerSCADA REST API™ displays 24 samples counting from the time set in the request to the current time, i.e. 24 hours.

Using the optional parameters, the user can also condition the amount of data or values delivered by the "average" function in the CloudLoggerSCADA REST API™, the optional parameters are as follows:

   * **size–** Using this parameter the user instructs the CloudLoggerSCADA REST API™ the number of samples it will return in the response, this optional parameter is used as follows:

>`https://hostname/api/output/tagsmanager/average/device_number_tagname,device_number_tagname/date_time/size`

The values that the user can use are numeric only, this being an example of how to configure a request to the CloudLoggerSCADA™ REST API using the optional "size" parameter:

>`https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/2016-09-10_00:00:00/5`

Where the CloudLoggerSCADA REST API™ would return the following response to the user:

>`"2016-09-10 00:00:00":"device_94_via_01":"1446.00","device_90_via_01":"1389.93","device_93_via_01":"129 8.20","2016-09-10 01:00:00":"device_94_via_01":"1454.34","device_90_via_01":"1390.68","device_93_via_01 ":"1277.93","2016-09-10 02:00:00":"device_94_via_01":"1463.14","device_90_via_01":"1389.00":"device_94_via_01":"1463.14","device_90_via_01":"1389.064","device_93_via_01":"1264.79","2016-09-10 03:00:00":"device_94_via_01":"1462.55","device_90_via_01" :"1391.00","device_93_via_01":"1264.76","2016-09-10 04:00:00":"device_94_via_01":"1467.52","device_90_via_01":"1389.68","device_93_via_01":"1277.79"-`

In this response, the CloudLoggerSCADA™ REST API only yields 5 samples from each "device_number_tagname", taking as the starting point the date and time set in the "date_time" parameter.


The "average" function has wildcard parameters and are as follows:

   * **now:** Using this parameter 24 samples are obtained based on the current time of the time the user makes the request to the past. The structure of the URL using the "now" parameter is as follows:

>`https://hostname/api/output/tagsmanager/average/device_number_tagname,device_number_tagname/now`

   * **yesterday:** Using this parameter 24 samples are obtained taking as a reference that the time of the same would be the day before the request is made. The structure of the URL using the "yesterday" parameter is as follows:

>`https://hostname/api/output/tagsmanager/average/device_number_tagname,device_number_tagname/yesterday`

An example of a request using the wildcard parameter "now" is as follows:

>`https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/now`

Where the CloudLoggerSCADA™ REST API would return the following response to the user:

>`"2017-03-24 14:01:59":"device_94_via_01":"1504.20","device_90_via_01":"1291.77","device_93_via_01","device_93_via_01"":"1482.41","device_3_via_01":"1749.55"-,"2017-03-24 15:01:59":"device_94_via_01":"1504.83","device_90_via_01":"0.00","device_93_via_01":"1447.66","device_3_via_01":"1749.07","2017-03","device_3_via_01":"1749.07","2017-03-24 16:01:59":"device_94_via_01":"1508.75","device_90_via_01":"0.00","device_93_via_01":"1446.07" ,"device_3_via_01":"1749.75"-,"2017-03-24 17:01:59":"device_94_via_01":"1513.38","device_90_via_01"" :"0.00","device_93_via_01":"1434.83","device_3_via_01":"1749.69","2017-03-24 18:01::2017-03-24 18:01::2017-03-24 18:01::2017-03-24 18:01::2017-03-24 18:01::2017-03-24 18:01::2017-03-24 18:01::2017-03-59":"device_94_via_01":"1519.79","device_90_via_01":"0.00","device_93_via_01":"1431.25","device_3_via_01":"17500 14","2017-03-24 19:01:59":"device_94_via_01":"1511.70","device_90_via_01":"0.00" ,"device_93_via_01":"1407.29","device_3_via_01":"1748.86","2017-03-24 20:01:59":"device_94_via_01"", "device_94_via_01"."2017-03-24 20:01:59":"device_94_via_01".":"1511.80","device_90_via_01":"458.38","device_93_via_01":"1451.41","device_3_via_01":"1748.14","2 017-03-24 21:01:59":"device_94_via_01":"1512.97","device_90_via_01":"535.69","device_93_via_01":"1452 45","device_3_via_01":"1747.31","2017-03-24 22:01:59":"device_94_via_01":"1507.24" ,"device_90_via_01":"1488.17","device_93_via_01":"1514.21","device_3_via_01":"1744.76","2017-03-24 243:01:59":"device_94_via_01":"1507.45","device_90_via_01":"1493.62","device_93_via_01":"1533.83","device_3_via_01 ":"1745.86","2017-03-25 00:01:59":"device_94_via_01":"1505.00","device_90_via_01":"14 93.32","device_93_via_01":"1539.54","device_3_via_01":"1745.48","2017-03-25 01:01:59" :"device_94_via_01":"1504.39","device_90_via_01":"1491.62","device_93_via_01":"1548.28","device_3_via_01":"1744.79","2017-03-25 02:01:59":"device_94_via_01":"1500.17","device_90_via_01":"14 89.28","device_93_via_01":"1552.43","device_3_via_01":"1743.90","2017-03-25 03:01:"1743.90","2017-03-25 03:01:"2017-03-25 03:01:"2017-03-25 03:01::2017-03-25 03:01:01:"2017-03-25 03:01::2017-03- 59":"device_94_via_01":"1494.52","device_90_via_01":"1490.59","device_93_via_01":"1526.38","device_3_via_01" :"1741.48","2017-03-25 04:01:59":"device_94_via_01":"1490.79","device_90_via_01":"1490.50.117","device_93_via_01":"1509.72","device_3_via_01":"1739.76","2017-03-25 05:01:59":"device_94_via_01 <3> ":"1494.81","device_90_via_01":"1490.88","device_93_via_01":"1546.64","device_3_via_01":"1740.57"-"2017-03-25 06:01:59":"device_94_via_01":"1495.83","device_90_via_01":"1491.90","device_93_via_01" :"1509.03","device_3_via_01":"1740.79"-,"2017-03-25 07:01:59":"device_94_via_01":"1496."1496."1496."1496."1496."1496."1496."1496."1496."1496.62","device_90_via_01":"1492.93","device_93_via_01":"1507.52","device_3_via_01":"1742.93","2017-03-25 08:01:59":"device_94_via_01":"1493.76","device_90_via_01":"1493.79","device_93_via_01":"1504.90","""device_3_via_01":"1744.69","2017-03-25 09:01:59":"device_94_via_01":"1494.36","device_90_via_01" :"1494.69","device_93_via_01":"1497.32","device_3_via_01":"1745.89"-,"2017-03-25 10:01:"1745.89"-,"2017-03-25 10:01:"1745.89"-,"2017-03-25 10:01:"1745.89"-,"2017-03-25 10:01:"1745.89"-,"2017-03-25 10:01::2017-03 59":"device_94_via_01":"1495.96","device_90_via_01":"1494.59","device_93_via_01":"1496.17","device_3_via_01":"17"17 48.38","2017-03-25 11:01:59":"device_94_via_01":"1497.03","device_90_via_01":"1495.28","device_94_via_01":"1497.03","device_90_via_01":"1495.28","device_94_via_01":"1497.03","device_90_via_01":"1495.28","device_94_via_01":"1497.03","device_90_via_01":"1495.28","1497.03","device_90_via_01":"1495.28","1495.2 "device_93_via_01":"1443.07","device_3_via_01":"1751.10"-,"2017-03-25 12:01:59":"device_94_via_01" :"1495.59","device_90_via_01":"1495.31","device_93_via_01":"1384.93","device_3_via_01":"1754.14","2017-03-25 13:01:59":"device_94_via_01":"1505.34","device_90_via_01":"1461.03","device_93_via_01":"1439.96","device_3_via_01":"1753.93"-`

The "now" parameter does not require its rigorous use, i.e. a request validates using the "now" parameter could be as follows:

>`https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/`

However, if the user wishes to use the "size" parameter then to strictly use the "now" parameter, this being an example of its use together:

>`https://hostname/api/json/tagsmanager/average/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/now/5`


In response to this request, the CloudLoggerSCADA REST API™ would yield the following response:

>`"2017-03-25 09:06:04":"device_94_via_01":"1494.41","device_90_via_01":"1494.67","device_93_via_01":"A 1497.17","device_3_via_01":"1745.90","2017-03-25 10:06:04":"device_94_via_01":"1496.0 ","device_90_via_01":"1494.62","device_93_via_01":"1495.48","device_3_via_01":"1748.62","2017-03-48","device_3_via_01":"1748.62","2017-03-48","device_3_via_01":"1748.62","2017-03-48 15 11:06:04":"device_94_via_01":"1497.07","device_90_via_01":"1495.17","device_93_via_01":"1439.14" ,"device_3_via_01":"1751.31","2017-03-25 12:06:04":"device_94_via_01":"A 1495.83","device_90_via_01":"1495.38","device_93_via_01":"1385.97","device_3_via_01":"1 754.24","2017-03-25 13:06:04":"device_94_via_01":"1505.93"," device_90_via_01":"1459.00","device_93_via_01":"1439.96","device_3_via_01":"1753.93"-`

This response contains 5 average samples per hour of user-set "device_number_tagname", starting from the current time into the immediate past.

### Function "realtime"

The "realtime" function also requires a high amount of system resources, derived from acquiring all the data of a given "device_number_tagname" in a certain period of time and returning all samples to the user.

The common use of the "realtime" function for some additional system and/or interface is to generate trend graphs and/or produce statistical reports.

The parameters that the user must configure to make use of the "realtime" function are as follows:

   * **device_number_tagname:** indicates the number of the system "device" or "device" as well as the name of the "tagname" or "tag" from which the request intends to acquire the data, both values are concatenated with the following form: "device_number_tagname" obtaining what would be the unique path of the "tagname" or "tag", this parameter allows the use of "," as a separator between "devices_number_tagname" in such a way that the user in the same request can get the data or values of the amount of "devices_number_tagname" that it requires.

   * **date_time:** indicates the start tempo of which the value will be taken for the request, it must come in the following format: Y-m-d_H:M:S (2001-12-13_00:00:00)

An example of a successful request for the "tagsmanager" module using the "realtime" function is as follows:

>`https://hostname/api/json/tagsmanager/realtime/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/2016-12-13_00:00:00`

Where the CloudLoggerSCADA™ REST API would return the following response to the user:

>`"2016-12-13 00:00:44":"device_94_via_01":"1566","device_90_via_01":"1566","device_93_via_01 ":"1566","device_3_via_01":"1566"-,"2016-12-13 00:02:44":"device_94_via_01":""1566","device_90_via_01":"1566","device_93_via_01":"1566","device_3_via_01":"1566"-,"2016-12-13 00:04:44":"device_94_via_01":"1565","device_90_via_01":"1565","device_93_via_01":"1565" ,"device_3_via_01":"1565","2016-12-13 00:14:44":"device_94_via_01":"1562","device_90_via_01 ":"1562","device_93_via_01":"1562","device_3_via_01":"1562","2016-12-13 00:16:44":"device_94_via_01":"1562","device_90_via_01":"1562","device_93_via_01":"1562","device_3_via_01":"15 62","2016-12-13 00:24:44":"device_94_via_01":"1560","device_90_via_01":"1560" ,"device_93_via_01":"1560","device_3_via_01":"1560"-,"2016-12-13 00:28:44":"device_94_via_016-12-13 00:28:44":"6-12-13 00:28:44":"6-12-13 00:28:44":"6-12-13 00:28:44":"6-12-13 00:28:44":":"1560","device_90_via_01":"1560","device_93_via_01":"1560","device_3_via_01":"1560","2016-12-13 00:38:44":"device_94_via_01":"1560","device_90_via_01":"1560","device_93_via_01":"156 ","device_3_via_01":"1560","2016-12-13 00:40:44":"device_94_via_01":"1559" ,"device_90_via_01":"1559","device_93_via_01":"1559","device_3_via_01":"1559"-,"2016-12-13 00:"2016-12-13 00:"2016-12-13 00::"2016-12-13 00:42:44":"device_94_via_01":"1559","device_90_via_01":"1559","device_93_via_01":"1559","device_3_via_01":"1559","2016-12-13 00:50:45":"device_94_via_01":"1563","device_90_via_01":"15 63","device_93_via_01":"1563","device_3_via_01":"1563","2016-12-13 00:52:45" :"device_94_via_01":"1563","device_90_via_01":"1563","device_93_via_01":"1563","device_3_via_01":"156 "A,"2016-12-13 01:02:45":"device_94_via_01":"1561","device_90_via_01":"1561","device_93_via_01":"1561","device_3_via_01":"1561","2016-12-13 01:04:04:2016-12-13 01:04:04:445":"device_94_via_01":"1561","device_90_via_01":"1561","device_93_via_01":"1561","device_3_via_01" :"1561"},"2016-12-13 01:08:45":...................`

The CloudLoggerSCADA™ REST API displays all samples recorded on the day set by the user.

The "realtime" function has wildcard parameters and are as follows:

   * **now:** Using this parameter the samples are obtained based on the current time of the time the user makes the request, 24 hours into the past. The structure of the URL using the "now" parameter is as follows:
https://hostname/api/output/tagsmanager/realtime/device_number_tagname,device_number_tagname/now

   * **yesterday:** Using this parameter the samples are obtained by reference to the time of the samples being the day before the request is made. The structure of the URL using the "yesterday" parameter is as follows:
https://hostname/api/output/tagsmanager/realtime/device_number_tagname,device_number_tagname/yesterday

An example of a request using the wildcard parameter "now" is as follows:
https://hostname/api/json/tagsmanager/realtime/device_94_via_01,device_90_via_01,device_93_via_01,device_3_via_01/now

Where the CloudLoggerSCADA™ REST API would return the following response to the user:

>`{"2017-03-26 11:38:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 11:40:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 11:42:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 11:44:46":{"device_94_via_01":"1508","device_90_via_01":"1508","device_93_via_01":"1508","device_3_via_01":"1508"},"2017-03-26 11:46:46":{"device_94_via_01":"1508","device_90_via_01":"1508","device_93_via_01":"1508","device_3_via_01":"1508"},"2017-03-26 11:48:46":{"device_94_via_01":"1510","device_90_via_01":"1510","device_93_via_01":"1510","device_3_via_01":"1510"},"2017-03-26 11:50:46":{"device_94_via_01":"1510","device_90_via_01":"1510","device_93_via_01":"1510","device_3_via_01":"1510"},"2017-03-26 11:52:46":{"device_94_via_01":"1510","device_90_via_01":"1510","device_93_via_01":"1510","device_3_via_01":"1510"},"2017-03-26 11:54:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 11:56:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 11:58:46":{"device_94_via_01":"1510","device_90_via_01":"1510","device_93_via_01":"1510","device_3_via_01":"1510"},"2017-03-26 12:00:46":{"device_94_via_01":"1510","device_90_via_01":"1510","device_93_via_01":"1510","device_3_via_01":"1510"},"2017-03-26 12:02:46":{"device_94_via_01":"1510","device_90_via_01":"1510","device_93_via_01":"1510","device_3_via_01":"1510"},"2017-03-26 12:04:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 12:06:46":{"device_94_via_01":"1507","device_90_via_01":"1507","device_93_via_01":"1507","device_3_via_01":"1507"},"2017-03-26 12:08:46":{"device_94_via_01":"1508","device_90_via_01":"1508","device_93_via_01":"1508","device_3_via_01":"1508"},"2017-03-26 12:10:46":{"device_94_via_01":"1508","device_90_via_01":"1508","device_93_via_01":"1508","device_3_via_01":"1508"},"2017-03-26 12:12:46":{"device_94_via_01":"1508","device_90_via_01":"1508","device_93_via_01":"1508","device_3_via_01":"1508"},"2017-03-26 12:14:46":{"device_94_via_01":"1`



