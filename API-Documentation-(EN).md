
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


### Function "alarms"

This function is used to obtain active alarms on the CloudLoggerSCADA™ system through the REST API and is formed as follows:

>`https://hostname/api/output/tagsmanager/alarms`

An example of using the "alarms" function is as follows:

>`https://hostname/api/json/tagsmanager/alarms`

Where the REST API would issue the following response:

>`"Jolote 101 - VIA_01":"type":"ROC"`

This response contains the total number of active alarms on the CloudLoggerSCADA™ system.

### Function "tags"

This function allows us to query the values in a specific tag by listing all the devices that contain this tag. The "tags" function also gives us by a parameter "DT" the query of the device name and the description of the tag.

The URL used in the "tags" function must have the following structure:

>`https://hostname/api/output/tagsmanager/tags/TagName`

If we want to use the parameter "DT" the URL must be as follows:

>`https://hostname/api/output/tagsmanager/tags/TagName/DT`

In the above URLs, we need to:

   * **"TagName":** This is the name of the tag we want to query.
   * **"DT":** The parameter used for querying the name of devices and the description of tags.

An example of using the "tags" function would be the following:

>`https://192.190.42.38/api/json/tagsmanager/tags/PT_101`

Where the REST API would return the following response:
>`"IHSA. Device_1.PT_101":"840.00 psi", "IHSA. Device_2.PT_101":"134.00 psi","IHSA. Device_3.PT_101":"999424.00 psi","IHSA. Device_4.PT_101":"783.33333333333 psi","IHSA. Device_5.PT_101":"560 psi","IHSA. Device_6.PT_101":"1005 psi","IHSA. Device_7.PT_101":"1050 psi","IHSA. Device_8.PT_101":"930 psi","IHSA. Device_9.PT_101":"450 psi","IHSA. Device_16.PT_101":"0 psi", "IHSA. Device_17.PT_101":"1425 psi","IHSA. Device_18.PT_101":"1044 psi","IHSA. Device_19.PT_101":"1005 psi","IHSA. Device_20.PT_101":"1409 psi","IHSA. Device_21.PT_101":"730 psi","IHSA. Device_22.PT_101":"1741 psi","IHSA. Device_23.PT_101":"688 psi","IHSA. Device_24.PT_101":"1188 psi","IHSA. Device_25.PT_101":"770 psi","IHSA. Device_26.PT_101":"1019 psi","IHSA. Device_27.PT_101":"168.33333333333 psi","IHSA. Device_28.PT_101":"750.83333333333 psi","IHSA. Device_29.PT_101":"2250 psi","IHSA. Device_30.PT_101":"317.5 psi","IHSA. Device_31.PT_101":"352.083333333333 psi","IHSA. Device_32.PT_101":"460 psi","IHSA. Device_33.PT_101":"345.41666666667 psi","IHSA. Device_34.PT_101":"299 psi","IHSA. Device_35.PT_101":"327.91666666667 psi","IHSA. Device_36.PT_101":"745 psi","IHSA. Device_37.PT_101":"483.33333333333 psi","IHSA. Device_38.PT_101":"399 psi","IHSA. Device_39.PT_101":"300 psi", "IHSA. Device_40.PT_101":"271 psi","IHSA. Device_41.PT_101":"351.66666666667 psi","IHSA. Device_42.PT_101":"120 psi", "IHSA. Device_43.PT_101":"353.33333333333 psi","IHSA. Device_44.PT_101":"224.16666666667 psi","IHSA. Device_45.PT_101":"250 psi","IHSA. Device_46.PT_101":"316.66666666667 psi","IHSA. Device_47.PT_101":"290 psi","IHSA. Device_48.PT_101":"321.66666666667 psi","IHSA. Device_49.PT_101":"222.083333333333 psi","IHSA. Device_50.PT_101":"271 psi","IHSA. Device_51.PT_101":"210 psi","IHSA. Device_52.PT_101":"300 psi", "IHSA. Device_53.PT_101":"260 psi","IHSA. Device_54.PT_101":"294.58333333333 psi","IHSA. Device_55.PT_101":"254 psi","IHSA. Device_56.PT_101":"301 psi","IHSA. Device_57.PT_101":"285 psi","IHSA. Device_58.PT_101":"208.33333333333 psi","IHSA. Device_59.PT_101":"270.83333333333 psi","IHSA. Device_60.PT_101":"158.583333333333 psi","IHSA. Device_61.PT_101":"249.16666666667 psi","IHSA. Device_62.PT_101":"380 psi","IHSA. Device_63.PT_101":"305 psi", "IHSA. Device_64.PT_101":"212 psi","IHSA. Device_65.PT_101":"436.66666666667 psi","IHSA. Device_66.PT_101":"175 psi","IHSA. Device_67.PT_101":"201.66666666667 psi","IHSA. Device_68.PT_101":"306 psi","IHSA. Device_69.PT_101":"316 psi","IHSA. Device_70.PT_101":"188 psi","IHSA. Device_71.PT_101":"381 psi","IHSA. Device_72.PT_101":"258 psi","IHSA. Device_73.PT_101":"253.33333333333 psi","IHSA. Device_74.PT_101":"229.16666666667 psi","IHSA. Device_75.PT_101":"350.416666666667 psi","IHSA. Device_76.PT_101":"282.5 psi","IHSA. Device_77.PT_101":"275.83333333333 psi","IHSA. Device_78.PT_101":"257.083333333333 psi","IHSA. Device_79.PT_101":"236.66666666667 psi","IHSA. Device_80.PT_101":"197 psi","IHSA. Device_81.PT_101":"396.66666666667 psi","IHSA. Device_82.PT_101":"215 psi","IHSA. Device_83.PT_101":"310 psi","IHSA. Device_84.PT_101":"300 psi", "IHSA. Device_85.PT_101":"241.66666666667 psi","IHSA. Device_86.PT_101":"206 psi","IHSA. Device_87.PT_101":"180 psi","IHSA. Device_88.PT_101":"365.83333333333 psi","IHSA. Device_89.PT_101":"300.83333333333 psi","IHSA. Device_90.PT_101":"209.583333333333 psi","IHSA. Device_91.PT_101":"282.5 psi","IHSA. Device_92.PT_101":"269 psi","IHSA. Device_93.PT_101":"170 psi","IHSA. Device_94.PT_101":"248.83333333333 psi","IHSA. Device_95.PT_101":"300 psi", "IHSA. Device_96.PT_101":"302.5 psi", "IHSA. Device_97.PT_101":"204.16666666667 psi","IHSA. Device_98.PT_101":"320 psi","IHSA. Device_99.PT_101":"205 psi","IHSA. Device_100.PT_101":"231.666666666667 psi"`

An example of the URL of the "tags" function using the "DT" parameter would be as follows:

>`https://192.190.42.38/api/json/tagsmanager/tags/PT_101/DT`

Where the REST API would return the following response:

>`"IHSA. Device_1.PT_101":"id":1,"alias":"NEJO-544","tagname":"PT_101","description":"Pressure "value":"796.00","unit":"psi","IHSA. Device_2.PT_101":"id":2,"alias":"NEJO-420","tagname":"PT_101","description":"Pressure of Head","value":"134.00","unit":"psi"-,"IHSA. Device_3.PT_101":"id":3,"alias":"NEJO-430","tagname":"PT_101","description":"Presion of Head","value":"999424.00","unit":"psi","IHSA. Device_4.PT_101":"id":4,"alias":"NEJO-503","tagname":"PT_101","description":"Pressure of Head","value":"783.3333333333","unit":"psi"-,"IHSA. Device_5.PT_101":"id":5,"alias":"NEJO-513","tagname":"PT_101","description":"Pressure of Head","value":"560","unit":"psi","IHSA. Device_6.PT_101":"id":6,"alias":"NEJO-542","tagname":"PT_101","description":"Pressure of Head","value":"1005","unit":"psi","IHSA. Device_7.PT_101":"id":7,"alias":"NEJO-566","tagname":"PT_101","description":"Pressure of Head","value":"1050","unit":"psi","IHSA. Device_8.PT_101":"id":8,"alias":"NEJO-588","tagname":"PT_101","description":"Pressure of Head","value":"930","unit":"psi","IHSA. Device_9.PT_101":"id":9,"alias":"NEJO-507","tagname":"PT_101","description":"Pressure of Head","value":"450","unit":"psi","IHSA. Device_16.PT_101":"id":16,"alias":"NEJO-412","tagname":"PT_101","description":"Pressure of Head","value":"0","unit":"psi","IHSA. Device_17.PT_101":"id":17,"alias":"NEJO-34","tagname":"PT_101","description":"Pressure of Head","value":"1425","unit":"psi","IHSA. Device_18.PT_101":"id":18,"alias":"NEJO-226","tagname":"PT_101","description":"Pressure of Head","value":"1044","unit":"psi","IHSA. Device_19.PT_101":"id":19,"alias":"NEJO-334","tagname":"PT_101","description":"Pressure of Head","value":"1005","unit":"psi","IHSA. Device_20.PT_101":"id":20,"alias":"NEJO-382","tagname":"PT_101","description":"Presion of Head","value":"1409","unit":"psi","IHSA. Device_21.PT_101":"id":21,"alias":"NEJO-332","tagname":"PT_101","description":"Pressure of Head","value":"730","unit":"psi","IHSA. Device_22.PT_101":"id":22,"alias":"NEJO-331","tagname":"PT_101","description":"Pressure of Head","value":"1741","unit":"psi","IHSA. Device_23.PT_101":"id":23,"alias":"NEJO-729","tagname":"PT_101","description":"Pressure of Head","value":"688","unit":"psi","IHSA. Device_24.PT_101":"id":24,"alias":"NEJO-180","tagname":"PT_101","description":"Pressure of Head","value":"1188","unit":"psi","IHSA. Device_25.PT_101":"id":25,"alias":"NEJO-255","tagname":"PT_101","description":"Pressure of Head","value":"770","unit":"psi","IHSA. Device_26.PT_101":"id":26,"alias":"NEJO-185","tagname":"PT_101","description":"Pressure of Head","value":"1019","unit":"psi","IHSA. Device_27.PT_101":"id":27,"alias":"NEJO-394","tagname":"PT_101","description":"Pressure of Head","value":"168.33333333333","unit":"psi"-,"IHSA. Device_28.PT_101":"id":28,"alias":"NEJO-140D","tagname":"PT_101","description":"Presion of Head","value":"750.83333333333","unit":"psi"-,"IHSA. Device_29.PT_101":"id":29,"alias":"NEJO-307","tagname":"PT_101","description":"Pressure of Head","value":"2250","unit":"psi","IHSA. Device_30.PT_101":"id":30,"alias":"NEJO-328","tagname":"PT_101","description":"Pressure of Head","value":"317.5","unit":"psi","IHSA. Device_31.PT_101":"id":31,"alias":"NEJO-436","tagname":"PT_101","description":"Pressure of Head","value":"352.083333333333","unit":"psi"-,"IHSA. Device_32.PT_101":"id":32,"alias":"NEJO-58","tagname":"PT_101","description":"Pressure of Head","value":"460","unit":"psi","IHSA. Device_33.PT_101":"id":33,"alias":"NEJO-223H","tagname":"PT_101","description":"Pressure of Head","value":"345.41666666667","unit":"psi"-,"IHSA. Device_34.PT_101":"id":34,"alias":"NEJO-61","tagname":"PT_101","description":"Pressure of Head","value":"299","unit":"psi","IHSA. Device_35.PT_101":"id":35,"alias":"NEJO-178","tagname":"PT_101","description":"Pressure of Head","value":"327.91666666667","unit":"psi"-,"IHSA. Device_36.PT_101":"id":36,"alias":"NEJO-130","tagname":"PT_101","description":"Pressure of Head","value":"745","unit":"psi","IHSA. Device_37.PT_101":"id":37,"alias":"NEJO-251","tagname":"PT_101","description":"Pressure of Head","value":"483.3333333333","unit":"psi"-,"IHSA. Device_38.PT_101":"id":38,"alias":"NEJO-172","tagname":"PT_101","description":"Pressure of Head","value":"399","unit":"psi","IHSA. Device_39.PT_101":"id":39,"alias":"NEJO-28","tagname":"PT_101","description":"Pressure of Head","value":"300","unit":"psi","IHSA. Device_40.PT_101":"id":40,"alias":"NEJO-425","tagname":"PT_101","description":"Presion of Head","value":"271","unit":"psi","IHSA. Device_41.PT_101":"id":41,"alias":"NEJO-104","tagname":"PT_101","description":"Pressure of Head","value":"351.6666666667","unit":"psi"-,"IHSA. Device_42.PT_101":"id":42,"alias":"NEJO-258","tagname":"PT_101","description":"Presion of Head","value":"120","unit":"psi","IHSA. Device_43.PT_101":"id":43,"alias":"NEJO-261","tagname":"PT_101","description":"Pressure of Head","value":"353.33333333333","unit":"psi"-,"IHSA. Device_44.PT_101":"id":44,"alias":"NEJO-63","tagname":"PT_101","description":"Pressure of Head","value":"224.1666666667","unit":"psi"-,"IHSA. Device_45.PT_101":"id":45,"alias":"NEJO-302","tagname":"PT_101","description":"Pressure of Head","value":"250","unit":"psi","IHSA. Device_46.PT_101":"id":46,"alias":"NEJO-218","tagname":"PT_101","description":"Pressure of Head","value":"316.6666666667","unit":"psi"-,"IHSA. Device_47.PT_101":"id":47,"alias":"NEJO-347","tagname":"PT_101","description":"Pressure of Head","value":"290","unit":"psi","IHSA. Device_48.PT_101":"id":48,"alias":"NEJO-329","tagname":"PT_101","description":"Pressure of Head","value":"321.66666666667","unit":"psi"-,"IHSA. Device_49.PT_101":"id":49,"alias":"NEJO-395","tagname":"PT_101","description":"Pressure of Head","value":"222.083333333333","unit":"psi"-,"IHSA. Device_50.PT_101":"id":50,"alias":"NEJO-37","tagname":"PT_101","description":"Pressure of Head","value":"271","unit":"psi","IHSA. Device_51.PT_101":"id":51,"alias":"NEJO-186","tagname":"PT_101","description":"Pressure of Head","value":"210","unit":"psi","IHSA. Device_52.PT_101":"id":52,"alias":"NEJO-326","tagname":"PT_101","description":"Pressure of Head","value":"300","unit":"psi","IHSA. Device_53.PT_101":"id":53,"alias":"NEJO-253","tagname":"PT_101","description":"Pressure of Head","value":"260","unit":"psi","IHSA. Device_54.PT_101":"id":54,"alias":"NEJO-286","tagname":"PT_101","description":"Pressure of Head","value":"294.583333333333","unit":"psi"-,"IHSA. Device_55.PT_101":"id":55,"alias":"NEJO-694","tagname":"PT_101","description":"Pressure of Head","value":"254","unit":"psi","IHSA. Device_56.PT_101":"id":56,"alias":"NEJO-422","tagname":"PT_101","description":"Pressure of Head","value":"301","unit":"psi","IHSA. Device_57.PT_101":"id":57,"alias":"NEJO-290","tagname":"PT_101","description":"Pressure of Head","value":"285","unit":"psi","IHSA. Device_58.PT_101":"id":58,"alias":"NEJO-291","tagname":"PT_101","description":"Pressure of Head","value":"208.33333333333","unit":"psi"-,"IHSA. Device_59.PT_101":"id":59,"alias":"NEJO-52","tagname":"PT_101","description":"Pressure of Head","value":"270.83333333333","unit":"psi"-,"IHSA. Device_60.PT_101":"id":60,"alias":"NEJO-125D","tagname":"PT_101","description":"Pressure of Head","value":"158.583333333333","unit":"psi"-,"IHSA. Device_61.PT_101":"id":61,"alias":"NEJO-711","tagname":"PT_101","description":"Pressure of Head","value":"249.1666666667","unit":"psi"-,"IHSA. Device_62.PT_101":"id":62,"alias":"NEJO-39","tagname":"PT_101","description":"Pressure of Head","value":"380","unit":"psi","IHSA. Device_63.PT_101":"id":63,"alias":"NEJO-234","tagname":"PT_101","description":"Pressure of Head","value":"305","unit":"psi","IHSA. Device_64.PT_101":"id":64,"alias":"NEJO-54","tagname":"PT_101","description":"Pressure of Head","value":"212","unit":"psi","IHSA. Device_65.PT_101":"id":65,"alias":"NEJO-337","tagname":"PT_101","description":"Pressure of Head","value":"436.6666666667","unit":"psi"-,"IHSA. Device_66.PT_101":"id":66,"alias":"NEJO-333","tagname":"PT_101","description":"Pressure of Head","value":"175","unit":"psi","IHSA. Device_67.PT_101":"id":67,"alias":"NEJO-1","tagname":"PT_101","description":"Pressure of Head","value":"201.6666666667","unit":"psi"-,"IHSA. Device_68.PT_101":"id":68,"alias":"NEJO-229","tagname":"PT_101","description":"Pressure of Head","value":"306","unit":"psi","IHSA. Device_69.PT_101":"id":69,"alias":"NEJO-36","tagname":"PT_101","description":"Pressure of Head","value":"316","unit":"psi","IHSA. Device_70.PT_101":"id":70,"alias":"NEJO-91","tagname":"PT_101","description":"Pressure of Head","value":"188","unit":"psi","IHSA. Device_71.PT_101":"id":71,"alias":"NEJO-287","tagname":"PT_101","description":"Pressure of Head","value":"381","unit":"psi","IHSA. Device_72.PT_101":"id":72,"alias":"NEJO-340","tagname":"PT_101","description":"Pressure of Head","value":"258","unit":"psi","IHSA. Device_73.PT_101":"id":73,"alias":"NEJO-358","tagname":"PT_101","description":"Pressure of Head","value":"253.33333333333","unit":"psi"-,"IHSA. Device_74.PT_101":"id":74,"alias":"NEJO-424","tagname":"PT_101","description":"Presion of Head","value":"229.1666666667","unit":"psi"-,"IHSA. Device_75.PT_101":"id":75,"alias":"NEJO-725","tagname":"PT_101","description":"Pressure of Head","value":"350.41666666667","unit":"psi"-,"IHSA. Device_76.PT_101":"id":76,"alias":"NEJO-327H","tagname":"PT_101","description":"Pressure of Head","value":"282.5","unit":"psi"-,"IHSA. Device_77.PT_101":"id":77,"alias":"NEJO-99D","tagname":"PT_101","description":"Pressure of Head","value":"275.83333333333","unit":"psi"-,"IHSA. Device_78.PT_101":"id":78,"alias":"NEJO-256","tagname":"PT_101","description":"Pressure of Head","value":"257.083333333333","unit":"psi"-,"IHSA. Device_79.PT_101":"id":79,"alias":"NEJO-106","tagname":"PT_101","description":"Pressure of Head","value":"236.6666666667","unit":"psi"-,"IHSA. Device_80.PT_101":"id":80,"alias":"NEJO-355","tagname":"PT_101","description":"Pressure of Head","value":"197","unit":"psi","IHSA. Device_81.PT_101":"id":81,"alias":"NEJO-140","tagname":"PT_101","description":"Pressure of Head","value":"396.6666666667","unit":"psi"-,"IHSA. Device_82.PT_101":"id":82,"alias":"NEJO-213","tagname":"PT_101","description":"Pressure of Head","value":"215","unit":"psi","IHSA. Device_83.PT_101":"id":83,"alias":"NEJO-13","tagname":"PT_101","description":"Pressure of Head","value":"310","unit":"psi","IHSA. Device_84.PT_101":"id":84,"alias":"NEJO-289","tagname":"PT_101","description":"Presion of Head","value":"300","unit":"psi","IHSA. Device_85.PT_101":"id":85,"alias":"NEJO-421","tagname":"PT_101","description":"Pressure of Head","value":"241.6666666667","unit":"psi"-,"IHSA. Device_86.PT_101":"id":86,"alias":"NEJO-298","tagname":"PT_101","description":"Pressure of Head","value":"206","unit":"psi","IHSA. Device_87.PT_101":"id":87,"alias":"NEJO-49","tagname":"PT_101","description":"Pressure of Head","value":"180","unit":"psi","IHSA. Device_88.PT_101":"id":88,"alias":"NEJO-59","tagname":"PT_101","description":"Pressure of Head","value":"365.83333333333","unit":"psi"-,"IHSA. Device_89.PT_101":"id":89,"alias":"NEJO-193","tagname":"PT_101","description":"Pressure of Head","value":"300.83333333333","unit":"psi"-,"IHSA. Device_90.PT_101":"id":90,"alias":"NEJO-250","tagname":"PT_101","description":"Pressure of Head","value":"209.583333333333","unit":"psi"-,"IHSA. Device_91.PT_101":"id":91,"alias":"NEJO-184","tagname":"PT_101","description":"Pressure of Head","value":"282.5","unit":"psi"-,"IHSA. Device_92.PT_101":"id":92,"alias":"NEJO-129","tagname":"PT_101","description":"Pressure of Head","value":"269","unit":"psi","IHSA. Device_93.PT_101":"id":93,"alias":"NEJO-431","tagname":"PT_101","description":"Pressure of Head","value":"170","unit":"psi","IHSA. Device_94.PT_101":"id":94,"alias":"NEJO-362","tagname":"PT_101","description":"Pressure of Head","value":"248.83333333333","unit":"psi"-,"IHSA. Device_95.PT_101":"id":95,"alias":"NEJO-460","tagname":"PT_101","description":"Pressure of Head","value":"300","unit":"psi","IHSA. Device_96.PT_101":"id":96,"alias":"NEJO-426","tagname":"PT_101","description":"Pressure of Head","value":"302.5","unit":"psi"-,"IHSA. Device_97.PT_101":"id":97,"alias":"NEJO-352","tagname":"PT_101","description":"Pressure of Head","value":"204.1666666667","unit":"psi"-,"IHSA. Device_98.PT_101":"id":98,"alias":"NEJO-280","tagname":"PT_101","description":"Pressure of Head","value":"320","unit":"psi","IHSA. Device_99.PT_101":"id":99,"alias":"NEJO-206","tagname":"PT_101","description":"Pressure of Head","value":"205","unit":"psi","IHSA. Device_100.PT_101":"id":100,"alias":"NEJO-179","tagname":"PT_101","description":"Pressure of Head","value":"231.66666666667","unit":"psi"`

These responses return the full list of devices that contain the desired tag as well as the tag values for each device.

In the case of the "DT" parameter it returns the full list of devices and values of the desired tag in the same way but adding the device name and tag description.

### Function "GPS"

This function allows us to obtain the coordinates of the devices registered in the system that have previously been configured using CloudLoggerSCADA™. If the devices are registered but their coordinates have not been configured using CloudLoggerSCADA™ it will not be possible to query them using the REST API.

The URL used in the "GPS" function must bear the following structure:
>`https://hostname/api/output/tagsmanager/GPS/`

An example of using the "GPS" function would be as follows:
>`https://192.190.42.38/api/json/tagsmanager/GPS/`

Where the REST API would return the following response:

>`["Device_1":"NEJO-544","lat":"24.85087","lng":"-98.01790","Location":"http://maps.google.es/?q-2.28.01790","Location":"http://maps.google.es/?q-2.28.01790","Location":"http://maps.google.es /?q-2.2 4.85087%20-98.01790","Device_2":"NEJO-420","lat":"24.73727","lng":"-98.02097","Location":"http:-//maps.google.en/?q-24.73727%20-98.02097","Device_3":"NEJO-430","lat":"24 .74505","lng":"-98.02628","Location":"http://maps.google.en-/?q-24.74505%20-98.02628"-]`

Within the response generated by the REST API we will have the coordinates of the devices as well as a URL in which by using "Google Maps" we will be able to visualize the location of these coordinates.

The URL of the location in "Google Maps" issued by the API contains a format with which it is not possible to access it directly. It is necessary to make an adjustment to the diagonals "/" by converting them to only "/" or "A" for the URL to be valid and to be able to access the location.


***


## Module: "reports#

### Function: PDF

Requests for the "reports" module in PDF format must have the following structure:
>`https://hostname/api/output/informes/reporte/device_number,device_number/DATE1%20HOUR1_DATE2%20HOUR2`

Where:

**_output:_** Determines the output format in which the CloudLoggerSCADA REST API™ will emit values that can be:

   * json
   * array
   * html

**_report:_** Determines the format of the report in which the CloudLoggerSCADA REST API™ will generate the desired charts and tables, these corresponding to the report formats previously created using CloudLoggerSCADA™.

An example of using the "reports" module is as follows:
>`https://hostname/api/json/informes/1/device_1,device_2/2017-07-30%2000:00:00_2017-08-01%2009:59:59`

Where the REST API would issue the following response:
•"error":false,"report":"https:-/hostname/uploads-/reports-/Presion_de_Linea_2017-07-30_00_00_00_2017-08-01_09_59_59.pdf"

This response contains the report URL generated in PDF format by the CloudLoggerSCADA™ REST API.

The REPORT URL issued by the API contains a format in which it is not possible to access it directly. It is necessary to make an adjustment to the diagonals "/" by converting them to only "/" or "A" for the URL to be valid and to be able to access the report.


### Function: EXCEL

Requests for the "reports" module in EXCEL format must have the following structure:
>`https://hostname/api/outpot/informes/reporte/excel/DATE1%20HOUR1_DATE2%20HOUR2`

Where:

**_output:_** Determines the output format in which the CloudLoggerSCADA™ REST API will emit values that can be:
    * json
    * array
    * html

**_report:_** Determines the format of the report in which the CloudLoggerSCADA™ REST API will generate the desired charts and tables, these corresponding to the report formats previously created using CloudLoggerSCADA™.

An example of using the "reports" module is as follows:
>`https://hostname/api/json/informes/16/excel/2018-03-24%2014:24:00_2018-03-25%2014:24:00`

Where the REST API would issue the following response:
•"error":false,"report":"//hostname/uploads//reports-/Reporte_PEMEX_2018-03-24_14_24_00_2018-03-25_14_24_00.xlsx"

This response contains the report URL generated in EXCEL format by the CloudLoggerSCADA™ REST API.

The REPORT URL issued by the API contains a format in which it is not possible to access it directly. It is necessary to make an adjustment to the diagonals "/" by converting them to only "/" or "A" for the URL to be valid and to be able to access the report.



***



## General Considerations for Use
The CloudLoggerSCADA™ REST API allows an unlimited and uncontrolled number of connections, so the user should consider this when designing their service, interface and/or application.

It is recommended that you only make the necessary requests so as not to affect the stability of the CloudLoggerSCADA™ host system.


***

The CloudLoggerSCADA™ and Dysco is a trade mark and service mark of Dynamic Software-Based Controls. © 2017   **Dynamic Software-Based Controls**, All rights reserved.

