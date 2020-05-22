
# CloudLoggerSCADA™ API REST  v.1.0 alpha

***

# Introduction

The CloudLoggerSCADA™** REST API is a service that queries data from variables, devices, tags, configurations, reports, coordinates, and more, from the **CloudLoggerSCADA™** system using an HTTP or HTTPS get (read and query) request. 

The operations available for REST API utilization are:

* GET (Read and Consult)

## Público 

This document is intended for website developers and mobile applications who wish to incorporate data acquired and recorded in real time by the SCADA CloudLogger software platform into their applications, websites, ERP systems or the like.

### Indication Requests
A **CloudLoggerSCADA™** REST API request must follow the following:

>'https://hostname/api/output/module/function/device_number_tagname/aditional?parameters'

Where "hostname" is the IP address where the CloudLoggerSCADA system resides™ and "output" is the format of the response, which can be any of the following values:

* **json** (recommended)indicates the output format in JavaScript Object Notation (JSON).
 
* **array** indicates the output format in an array (recommended for plotting data and/or generating reports).

* **html** indicates the output format as HTML (HyperText Markup Languaje) (recommended for handling information via mail).

On some specific systems the CloudLoggerSCADA system URL™ may vary and may not be found directly in the root directory of the "hostname", in these cases, the URL has the following form: 

>'https://hostname/folder_name/api/output/module/function/device_number_tagname/aditional?parameters'

For these cases, it is taken as "hostname", the full path to log in to the system, which would be:

>'https://hostname/folder_name/'

We recommend using HTTPS in applications that include request for production data, reports, and/or locations. By default the format and operation of CloudLoggerSCADA™ in HTTP protocol, however, at the request of the client and/or user can be made an update to migrate to HTTPS (with additional cost if the data volume is less than 1,000,000 KB billed monthly). The CloudLoggerSCADA™ REST API with HTTPS protocol request is as follows:

>'https://hostname/api/output/module/function/device_number_tagname/aditional?parameters'

The response formats are the same as those used in HTTP format as well as the Parameters of the Request.

CloudLoggerSCADA™ REST API URLs are restricted to approximately 2,000 characters, after URL encoding. Since some CloudLoggerSCADA™ URL REST APIs may contain many "Computers" or "Devices" as well as "Tags" or "TagNames", you must consider this limit when constructing your URLs, we will henceforth concatenate both the "Device_number" and the "tagnames", being used in the CloudLoggerSCADA™ REST API as follows: "device_number_tagname".

***

## Application Parameters

Some parameters are required and others are optional. As is the norm in URLs, all parameters are separated with the character of Commercial Y (&) in cases where you apply. The following is a list of the parameters and their possible values.

### Mandatory Parameters
**module:** indicates the module used for the request, these can be, depending on the type of data required by the user the following:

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

>'https://hostname/api/output/tagsmanager/function/device_number_tagname,device_number_tagname/date_hour'

Where:
output: Determines the output format in which the CloudLoggerSCADA REST API™ will emit values that can be:
   *json
   *array
   *html


### Functions Available in Module "tagsmanager"

The FUNCTION Parameter sets the functions that the module has, depending on the type or type of information that the user requires from the CloudLoggerSCADA system™, the functions with which it currently has are as follows:

* **check_system –** This feature is used by the REST API to check the existing version and functionality of the CloudLoggerSCADA Software platform™ also known as "Hello World".
* **tag_list –** this function allows the user to know the "tags" or "tagnames" that are currently registered in the CloudLoggerSCADA system™.
* **device_list –** This feature allows the user to know the "devices" or "devices" currently registered in the CloudLoggerSCADA system™.
* **total_tags** – using this function the user can obtain the numeric total of "tags" or "tagnames" registered in the system.
* Data –** where the CloudLoggerSCADA REST API™ issues all parameters or configuration data for one or multiple "device_number_tagname".
* **average –** where the CloudLoggerSCADA REST API™ emits averaged values and 1-hour intervals of one or multiple "device_number_tagname".
* **realtime –** where the CloudLoggerSCADA REST API™ issues real-time values recorded within a 24-hour default period, i.e. all values recorded in the system of one or multiple "device_number_tagname".
* **alarms –** with this function the user gets a list of alarms currently recorded in the CloudLoggerSCADA system™.

Hello World with CloudLoggerSCADA REST API™ (Check_system Function)
The "Hello World" or "check_system" function is the rigorous initial request that must be made by that user or developer who wants to use the CloudLoggerSCADA REST API™ and is made up as follows: 

>'https://hostname/api/output/tagsmanager/check_system'

An example of a request to the Hello World REST API would be:

>'https://hostname/api/json/tagsmanager/check_system'

Where the REST API would issue the following response: 

>'CLOUDLOGGERSCADA™ INSTALLED":"version":"1.0 alpha'

The Hello World of the CloudLoggerSCADA™ REST API basically returns to the user the state of the system and the version that is running. The current CloudLoggerSCADA™ REST API version is: "1.0 alpha".

### Function "tag_list"
The "tag_list" function should be used as a starting point to start some integration and/or interface to the CloudLoggerSCADA system™ via the REST API. The first thing the user should know is the universe of "tags" or "tagsname" that the CloudLoggerSCADA™ system has. This application is made up of the following: 
>'https://hostname/api/output/tagsmanager/tag_list'

An example of using the "tag_list" function is as follows: 

>'https://hostname/api/json/tagsmanager/tag_list'

Where the REST API would issue the following response: