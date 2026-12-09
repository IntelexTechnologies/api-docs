## Retrieve Data

This section outlines the various GET APIs available for fetching data from different tables. Each API provides the capability to retrieve specific data based on provided parameters. Pagination support is available for managing large datasets effectively.The user can pass the set of parameters of same or different filter options at once.

As per the current release, GET APIs End points are provided to fetch from the following tables:

* Analysis
* Analysis Attribute
* Analysis Compound
* Analysis Type
* Analysis Value
* Attribute Type
* Compound
* Emission
* Emission Category
* Emission Factor
* Emission Type
* Equipment
* Equipment Analysis
* Equipment Attribute
* Equipment Status
* Equipment Type
* Facility
* Facility Analysis
* Facility Attribute
* Facility Location
* Facility Regulation
* Location
* Operation
* Operation Type
* Person
* Query
* Regulation
* Regulation Attribute
* Regulation Type
* Requirement
* Requirement Limit
* Requirement Person
* Unit
* Workflow
* Workflow Answer
* Workflow Equipment
* Workflow Facility
* Workflow Person
* Workflow Question
* Workflow Question Category
* Workflow Type
* Workorder

### 1. Analysis Table

This section outlines the process of retrieving data from the Analysis table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Analysis table or enables the selection of specific information by including Analysis Ids, Analysis Type Ids, Analysis Status Ids, Vendor Ids, Vendor Analysis Numbers, Vendor Job Numbers, and date ranges. Additionally, the Analysis endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/analysis' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/analysis");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "analysisId": "number",
            "analysisName": "string",
            "analysisDate": "2024-01-15T00:00:00",
            "alternateName": "string",
            "analysisTypeId": "number",
            "analysisStatusId": "number",
            "vendorId": "number",
            "vendorId2": "number",
            "vendorJobNumber": "string",
            "vendorJobNumber2": "string",
            "vendorAnalysisNumber": "string",
            "vendorAnalysisNumber2": "string",
            "reviewedById": "number",
            "reviewedDate": "2024-01-15T00:00:00",
            "dataLockTypeId": "number",
            "submitDate": "2024-01-15T00:00:00",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/analysis

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
analysisIds | int | Analysis ID is one of the unique identifiers for this analysis record
analysisTypeIds | int | Analysis Type ID is the unique identifier of the associated analysis type
analysisStatusIds | int | Analysis Status ID is the unique identifier of the associated analysis status
vendorIds | int | Vendor ID is the unique identifier of the associated vendor
vendorAnalysisNumbers | string | Vendor Analysis Number is the analysis number assigned by the vendor
vendorJobNumbers | string | Vendor Job Number is the job number assigned by the vendor
analysisStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
analysisEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
submitStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
submitEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
reviewedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
reviewedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system

### 2. Analysis Attribute Table

This section outlines the process of retrieving data from the Analysis Attribute table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Analysis Attribute table or enables the selection of specific information by including Analysis Attribute Ids, Analysis Ids, Attribute Type Ids, and date ranges. Additionally, the Analysis Attribute endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/analysisattribute' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/analysisattribute");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "analysisAttributeId": "number",
            "analysisId": "number",
            "attributeTypeId": "number",
            "analysisAttribute": "string",
            "dataLockTypeId": "number",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/analysisattribute

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
analysisAttributeIds | int | Analysis Attribute ID is one of the unique identifiers for this analysis attribute record
analysisIds | int | Analysis ID is the unique identifier of the associated analysis
attributeTypeIds | int | Attribute Type ID is the unique identifier of the associated attribute type
analysisAttributes | string | Analysis Attributes is one of the filter options for the value of the analysis attribute
dataLockTypeIds | int | Data Lock Type ID is the unique identifier of the associated data lock type
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system

### 3. Analysis Compound Table

This section outlines the process of retrieving data from the Analysis Compound table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Analysis Compound table or enables the selection of specific information by including Analysis Compound Ids, Analysis Ids, Compound Ids, Unit Ids, and date ranges. Additionally, the Analysis Compound endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/analysiscompound' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/analysiscompound");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "analysisCompoundId": "number",
            "analysisId": "number",
            "analysisDate": "2024-01-15T00:00:00",
            "compoundId": "number",
            "analysisValue": "number",
            "unitId": "number",
            "operator": "string",
            "resultText": "string",
            "reportableInd": "string",
            "reportingLimit": "number",
            "method": "string",
            "methodDetectionLimit": "number",
            "qualifier": "string",
            "dilutionFactor": "number",
            "sortOrder": "number",
            "dataLockTypeId": "number",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/analysiscompound

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
analysisCompoundIds | int | Analysis Compound ID is one of the unique identifiers for this analysis compound record
analysisIds | int | Analysis ID is the unique identifier of the associated analysis
compoundIds | int | Compound ID is the unique identifier of the associated compound
unitIds | int | Unit ID is the unique identifier of the associated unit
analysisStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
analysisEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system

### 4. Analysis Type Table

This section outlines the process of retrieving data from the Analysis Type table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Analysis Type table or enables the selection of specific information by including Analysis Type Ids. Additionally, the Analysis Type endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/analysistype' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/analysistype");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "analysisTypeId": "number",
            "analysisType": "string",
            "analysisAttributesInd": "string",
            "analysisValuesInd": "string",
            "analysisCompoundsInd": "string",
            "areaAssociationsInd": "string",
            "facilityAssociationsInd": "string",
            "equipmentAssociationsInd": "string",
            "fileAttachmentsInd": "string",
            "taskCompletionCriteria": "string",
            "sortOrder": "number",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string",
            "refId": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/analysistype

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
analysisTypeIds | int | Analysis Type ID is one of the unique identifiers for this analysis type record
analysisTypes | string | Analysis Types is one of the filter option and the parameter is for the type of the analysis
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system

### 5. Analysis Value Table

This section outlines the process of retrieving data from the Analysis Value table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Analysis Value table or enables the selection of specific information by including Analysis Value Ids, Analysis Ids, Unit Ids, and date ranges. Additionally, the Analysis Value endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/analysisvalue' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/analysisvalue");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "analysisValueId": "number",
            "analysisId": "number",
            "analysisValueName": "string",
            "operator": "string",
            "analysisValue": "number",
            "unitId": "number",
            "resultText": "string",
            "analysisDate": "2024-01-15T00:00:00",
            "dilutionFactor": "number",
            "reportingLimit": "number",
            "method": "string",
            "methodDetectionLimit": "number",
            "qualifier": "string",
            "reportableInd": "string",
            "dataLockTypeId": "number",
            "sortOrder": "number",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/analysisvalue

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
analysisValueIds | int | Analysis Value ID is one of the unique identifiers for this analysis value record
analysisIds | int | Analysis ID is the unique identifier of the associated analysis
unitIds | int | Unit ID is the unique identifier of the associated unit
analysisValueNames | string | Analysis Value Names is one of the filter options for the name of the analysis value
analysisStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
analysisEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system

### 6. Attribute Type Table

This section outlines the process of retrieving data from the Attribute Type table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Attribute Type table or enables the selection of specific information by including Attribute Ids and Attribute Types. Additionally, the Attribute Type endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/attributetype' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/attributetype");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "attributeTypeId": "number",
            "attributeType": "string",
            "dataTypeId": "number",
            "dataTypeSize": "number",
            "dataTypePrecision": "number",
            "dataTypeFilter": "string",
            "readonlyInd": "string",
            "searchableInd": "string",
            "remoteInd": "string",
            "defaultValue": "string",
            "alwaysEvaluateDefaultInd": "string",
            "displayCondition": "string",
            "disabledCondition": "string",
            "validationCondition": "string",
            "validationErrorText": "string",
            "viewColumnName": "string",
            "activeDate": "2011-01-01T00:00:00",
            "inactiveDate": "2011-01-01T00:00:00",
            "lastModifiedDate": "2020-10-08T13:35:31",
            "externalIdentifier": "string",
            "comments": "string",
            "refId": "string"
        }
	]
}
```

**API Endpoints**

`GET` /actsapi/v1/attributetype

**Query parameters**

Attribute | Type | Description 
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch. 
PageSize | int | The number of results per page
attributeTypeIds | int | Attribute ID is one of the filter parameter is a integer data type
attributeTypes | string | Attribute Types is for the project detail type

### 7. Compound Table

This section guides you through the process of fetching data from the Compound table using the dedicated API endpoint. The endpoint offers the flexibility to retrieve all data from the Compound table or selectively acquire information by including Compound Ids, Compound Type Ids, Compound Status Ids, Compound Names, External Identifiers, or CAS Numbers. Additionally, the Compound endpoint is equipped with pagination capabilities to facilitate efficient management of substantial datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/compound' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/compound");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "compoundId": "number",
            "compoundName": "string",
            "compoundTypeId": "number",
            "compoundStatusId": "number",
            "activeDate": "2011-07-04T17:42:43",
            "description": "string",
            "alternateNames": "string",
            "cas": "string",
            "formula": "string",
            "molecularWeight": "number",
            "vpMolecularWeight": "number",
            "vp40": "number",
            "vp50": "number",
            "vp60": "number",
            "vp70": "number",
            "vp80": "number",
            "vp90": "number",
            "vp100": "number",
            "vpCoefA": "number",
            "vpCoefB": "number",
            "vpCoefC": "number",
            "vp2A": "number",
            "vp2B": "number",
            "reid": "number",
            "astmSlope": "number",
            "vpA": "number",
            "vpB": "number",
            "vpXMin": "number",
            "vpXMax": "number",
            "density": "number",
            "specificGravity": "number",
            "supplier": "string",
            "manufacturerId": "number",
            "epaTanksCategory": "string",
            "epaTanksId": "number",
            "inactiveDate": "string",
            "sortOrder": "number",
            "lastModifiedDate": "2020-09-10T10:01:19",
            "externalIdentifier": "string",
            "comments": "string",
            "refId": "string"
        }
	]	
}
```

**API Endpoints**

`GET` /actsapi/v1/compound

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
compoundIds | int | Compound ID is one of the unique identifier for this compound record 
compoundTypeIds | int | Compound Type Ids is the associated compound type and is a second filter parameter option
compoundstatusIds | int | Compound Status Ids is associated with compound status
compoundNames | string | Compound Names The name of the compound which is a string type data and is one among the parameter for filter option
externalIdentifier | int | External Identifiers is a unique identifier for this record to an external data system
cas | string | CAS Number is a Chemical Abstract Service number for the compound 

### 8. Emission Table

This section elaborates on how to obtain data from the Emission table using the designated API endpoint. The endpoint allows you to retrieve all data from the Emission table or selectively acquire information by providing the Emission ID. Moreover, the Emission endpoint features pagination to facilitate efficient management of substantial datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET'
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/emission' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/emission");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
  "currentPage": 1,
  "totalPages": 3,
  "currentPageSize": 500,
  "maxAPIPageSize": 500,
  "totalCount": 1346,
  "hasPrevious": false,
  "hasNext": true,
  "data": [
    {
      "activeDate": "2025-10-21T08:37:41.669Z",
      "inactiveDate": "2025-10-21T08:37:41.669Z",
      "lastModifiedDate": "2025-10-21T08:37:41.669Z",
      "externalIdentifier": "string",
      "comments": "string",
      "emissionId": "number",
      "equipmentId": "number",
      "emissionTypeId": "number",
      "emissionCategoryId": "number",
      "compoundId": "number",
      "unitId": "number",
      "emissionAmount": "number",
      "controlledInd": "string",
      "estimatedInd": "string",
      "limitEmissionAmount": "number",
      "limitUnitId": "number",
      "calculationId": "number",
      "calculation": "string",
      "limitCalculationId": "number",
      "limitCalculation": "string",
      "dataLockTypeId": "number",
      "badDataFlag": "boolean"
    }
  ]
}
```

**API Endpoints**

`GET` /actsapi/v1/emission

**Query parameters**

Attribute| Type | Description
-------- | ---- |------------
PageNumber| int | Page number of the results to fetch.
PageSize| int | The number of results per page
emissionIds| int | Emission ID is one of the unique identifier for this emission record
emissionTypeIds| int | The unique identifier of the associated emission type
emissionCategoryIds| int | The unique identifier of the associated emission category
equipmentIds| int | The unique identifier of the associated equipment
unitIds| int | The unique identifier of the associated unit
compoundIds| int | The unique identifier of the associated compound
calculationIds| int | The unique identifier of the associated calculation
estimatedInd| string | Estimated Ind can be of value 'Y' or 'N'
badDataFlag| boolean | Bad Data flag can be of value true or false
externalIdentifier| string | External Identifier is a unique identifier for this record to an external data system 
lastModifiedStartDate| datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate| datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeStartDate| datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeEndDate| datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveStartDate| datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveEndDate| datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"

### 9. Emission Category Table

This section elaborates on how to obtain data from the Emission Category table using the designated API endpoint. The endpoint allows you to retrieve all data from the Emission Category table or selectively acquire information by providing the Emission Category ID. Moreover, the Emission Category endpoint features pagination to facilitate efficient management of substantial datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/emissioncategory' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/emissioncategory");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
		   {
            "emissionCategoryId": "number",
            "emissionCategory": "string",
            "sortOrder": "number",
            "lastModifiedDate": "2022-11-22T08:03:51",
            "externalIdentifier": "string",
            "comments": "string",
            "refId": "string"
        }
	]
}
```

**API Endpoints**

`GET` /actsapi/v1/emissioncategory

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
emissionCategoryIds | int | Emission Category ID is one of the unique identifier for this emission category record and is one of the filter option provided for Emission Category
emissionCategoryTypes | string | Emission Category Types is for the project to emission category detail types

### 10. Emission Factor Table

This section elaborates on how to obtain data from the Emission Factor table using the designated API endpoint. The endpoint allows you to retrieve all data from the Emission Factor table or You can optionally fetch specific data by including the emission factor Ids, emission factor names, emission type Ids, emission category Ids, unit Ids, compound Ids, equipment Ids, last modified start date and last modified end date. The Emission Factor endpoint supports pagination.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/emissionfactor' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/emissionfactor");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 10,
    "maxAPIPageSize": 500,
    "totalCount": 1,
    "hasPrevious": false,
    "hasNext": false,
    "data": [
        {
            "emissionFactorId": "number",
            "emissionFactor": "number",
            "equipmentId": "number",
            "emissionTypeId": "number",
            "emissionCategoryId": "number",
            "compoundId": "number",
            "emissionFactorName": "string",
            "unitId": "number",
            "lastModifiedDate": "2018-08-22T15:33:44",
            "externalIdentifier": "string",
            "comments": "string",
            "activeDate": "2014-01-01T00:00:00",
            "inactiveDate": "2014-01-01T00:00:00",
            "primaryInd": "string",
            "reportableInd": "string",
            "readOnlyInd": "string",
            "dataLockTypeId": "number"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/emissionfactor

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
emissionFactorIDs | int | Emission Factor Ids are unique identifier for this Emission Factor record
emissionFactorNames | string | Emission Factor Names are one of the filter option and the parameter is for the names of the Emission Factors
emissionTypeIds | int | The unique identifier of the associated emission type
emissionCategoryIds | int | The unique identifier of the associated emission category
unitIds | int | The unique identifier of the associated unit
compoundIds | int | Compound ID is one of the unique identifier for this compound record  
equipmentIds | int | The unique identifier of the associated equipment
lastModifiedStartDate | string | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | string | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"

### 11. Emission Type Table

This section guides you through the process of fetching data from the Emission Type table using the dedicated API endpoint. The endpoint enables you to retrieve data from the entire Emission Type table or selectively obtain information by including Emission Type Ids. Additionally, the Emission Type endpoint is equipped with pagination capabilities to facilitate the handling of extensive datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/emissiontype' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/emissiontype");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
          {
            "emissionTypeId": "number",
            "emissionType": "string",
            "sortOrder": "number",
            "lastModifiedDate": "2022-11-22T08:03:41",
            "externalIdentifier": "string",
            "comments": "string",
            "refId": "string"
        }
	]
}
```

**API Endpoints**

`GET` /actsapi/v1/emissiontype

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
emissionTypeIds | int | Emission Type ID is one of the type of emissions and is the one of the filter option provided for Emission Type
emissionTypes | string | Emission Types is for the project to emission detail types


### 12. Equipment Table

This section provides guidance on retrieving data from the Equipment table using the designated API endpoint. The endpoint allows you to retrieve all data from the Equipment table or specify specific data based on equipment Ids. Additionally, the Equipment endpoint offers pagination support to facilitate the handling of substantial datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/equipment' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/equipment");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "equipmentId": "number",
            "areaId": "number",
            "facilityId": "number",
            "equipmentTypeId": "number",
            "sourceName": "string",
            "equipmentStatusId": "number",
            "modelId": "number",
            "ownershipId": "number",
            "ownerId": "number",
            "serialNumber": "string",
            "manufactureDate": "2013-09-03T00:00:00",
            "internalName": "string",
            "alternateName": "string",
            "design": "string",
            "originalSurveyDate": "2022-12-12T15:43:07",
            "activeDate": "2013-09-03T00:00:00",
            "inactiveDate": "2022-12-12T15:43:07",
            "dataLockTypeId": "number",
            "lastModifiedDate": "2022-12-12T15:43:07",
            "externalIdentifier": "string",
            "comments": "string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/equipment

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
equipmentIds | int | Equipment ID is one of the unique identifier for this equipment record
equipmentTypeIds | int | Equipment Type ID is one of the unique identifier for this equipment type record
equipmentStatusIds | int | Equipment Status ID is one of the unique identifier for this equipment status record
facilityIds | int | Facility ID is one of the unique identifier for this equipment status record
sourceNames | string | Source Names is one of the unique identifier for this equipment record
internalNames | string | Internal Names is one of the unique identifier for this equipment record
alternateNames | string | Alternate Names is one of the unique identifier for this equipment record
lastModifiedStartDate | string | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | string | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier a unique identifier for this record to an external data system


### 13. Equipment Analysis Table

This section outlines the process of retrieving data from the Equipment Analysis table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Equipment Analysis table or enables the selection of specific information by including Equipment Analysis Ids, Equipment Ids, Analysis Ids, Analysis Association Type Ids, and date ranges. Additionally, the Equipment Analysis endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/equipmentanalysis' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/equipmentanalysis");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "equipmentAnalysisId": "number",
            "equipmentId": "number",
            "analysisId": "number",
            "analysisAssociationTypeId": "number",
            "dataLockTypeId": "number",
            "activeDate": "2024-01-15T00:00:00",
            "inactiveDate": "2024-01-15T00:00:00",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/equipmentanalysis

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
equipmentAnalysisIds | int | Equipment Analysis ID is one of the unique identifiers for this equipment analysis record
equipmentIds | int | Equipment ID is the unique identifier of the associated equipment
analysisIds | int | Analysis ID is the unique identifier of the associated analysis
analysisAssociationTypeIds | int | Analysis Association Type ID is the unique identifier of the associated analysis association type
activeStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system


### 14. Equipment Attribute Table

All data from the Equipment Attribute table will be returned from the endpoint below. You can optionally fetch specific data by including the facility attribute Ids, facility names, emission type Ids, facility type Ids, unit Ids, equipment Ids, last modified start date and last modified end date. The facility attribute endpoint supports pagination.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/equipmentattribute' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/equipmentattribute");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "equipmentAttributeId": "number",
            "equipmentId": "number",
            "attributeTypeId": "number",
            "equipmentAttribute":"string",
            "dataLockTypeId": "number",
            "lastModifiedDate": "datetime",
            "externalIdentifier": "string",
            "comments":"string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/equipmentattribute

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
equipmentAttributeIds | int | EquipmentAttributeId one of the unique identifier for this Equipment record.
equipmentIds | int |  EquipmentId must be numeric.
attributetypeIds | int | AttributeTypeId must be numeric.
equipmentattributes | string | Equipment Attribute is one of the filter option and the parameter is for the Equipment Attribute Type 
lastModifiedStartDate | string | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | string | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"


### 15. Equipment Status Table

All data from the Equipment Status table will be returned from the endpoint below. You can optionally fetch specific data by including the equipment status ID and equipment status value. The Equipment Status endpoint supports pagination.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/equipmentstatus' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/equipmentstatus");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
		{
            "equipmentStatusId": "number",
            "equipmentStatus": "string",
            "colorId": "number",
            "sortOrder": "number",
            "lastModifiedDate": "2022-11-22T07:46:46",
            "externalIdentifier": "string",
            "comments": "string"
        }
	]
}
```

**API Endpoints**

`GET` /actsapi/v1/equipmentstatus

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
equipmentStatusIds | int | Equipment Status ID is one of the unique identifier for this equipment status record
equipmentStatus | string | Equipment Status is one of the identifier for the status of the equipment



### 16. Equipment Type Table

All data from the Equipment Type table will be returned from the endpoint below. You can optionally fetch specific data by including the equipment type ID and equipment types value. The Equipment type endpoint supports pagination.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/equipmenttype' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/equipmenttype");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
		        {
            "equipmentTypeId": "number",
            "equipmentType": "string",
            "visibleInd": "string",
            "equipmentAttributesInd": "string",
            "emissionCalculationsInd": "string",
            "containmentInd": "string",
            "geometryInd": "string",
            "emissionFactorsInd": "string",
            "sampleLocationsInd": "string",
            "equipmentAssociationsInd": "string",
            "facilityAssociationsInd": "string",
            "locationInformationInd": "string",
            "fuelUseInd": "string",
            "peopleAssociationsInd": "string",
            "serviceScheduleInd": "string",
            "serviceHistoryInd": "string",
            "operationalDataCollectnInd": "string",
            "pteOperationalDataInd": "string",
            "scheduleInd": "string",
            "correspondenceInd": "string",
            "requirementsInd": "string",
            "fileAttachmentsInd": "string",
            "viewName": "string",
            "sortOrder": "number",
            "lastModifiedDate": "2022-04-14T09:15:47",
            "externalIdentifier": "string",
            "comments": "string",
            "refId": "string"
        }
	]
}
```

**API Endpoints**

`GET` /actsapi/v1/equipmenttype

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
equipmentTypeIds | int | Equipment Type ID is one of the unique identifier for this equipment type record
equipmentTypes | string | Equipment Types is one of the filter option and the parameter is for the type of the equipment


### 17. Facility Table

All data from the Facility table will be returned from the endpoint below. You can optionally fetch specific data by including the facility Ids, facility names, emission type Ids, facility type Ids, facility status Ids, county Ids, last modified start date and last modified end date. The facility endpoint supports pagination.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/facility' };
request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/facility");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
       {
            "facilityId": "number",
            "facilityName": "string",
            "areaId": "number",
            "facilityTypeId": "number",
            "facilityStatusId": "number",
            "sortOrder": "number",
            "facilityOwnershipId": "number",
            "facilityOwnerId": "number",
            "landOwnershipId": "number",
            "landOwnerId": "number",
            "operatorId": "number",
            "countryId": "number",
            "countyId": "number",
            "offshoreBlockId": "number",
            "meteorologicalId": "number",
            "businessEntityId": "number",
            "businessUnitId": "number",
            "alternateName": "string",
            "purchaseDate": "2023-06-25T04:00:00Z",
            "previousOwnerId": "number",
            "soldDate": "2023-06-25T04:00:00Z",
            "soldToId": "number",
            "activeDate": "2023-06-25T04:00:00Z",
            "inactiveDate": "2023-06-25T04:00:00Z",
            "dataLockTypeId": "number",
            "lastModifiedDate": "2023-06-25T04:00:00Z",
            "externalIdentifier": "string",
            "comments": "string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/facility

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
facilityIds | int | Facility ID is one of the unique identifier for this Facility record
facilityTypeIds | int | Facility Type ID is one of the unique identifier for this Facility record
facilityStatusIds | int | Facility Status ID is one of the unique identifier for this Facility record
countyIds | int | County ID is one of the unique identifier for this Facility record
facilityNames | string | Facility Name is the unique identifier of the associated facility type
alternateNames | string | Alternate Name is the unique identifier of the associated facility 
externalidentifier | string | External Identifier a unique identifier for this record to an external data system
areaIds | int | Area ID is one of the unique identifier for this Facility record to determine the region 
lastModifiedStartDate | string | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | string | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"


### 18. Facility Analysis Table

This section outlines the process of retrieving data from the Facility Analysis table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Facility Analysis table or enables the selection of specific information by including Facility Analysis Ids, Facility Ids, Analysis Ids, Analysis Association Type Ids, and date ranges. Additionally, the Facility Analysis endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/facilityanalysis' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/facilityanalysis");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "facilityAnalysisId": "number",
            "facilityId": "number",
            "analysisId": "number",
            "analysisAssociationTypeId": "number",
            "dataLockTypeId": "number",
            "activeDate": "2024-01-15T00:00:00",
            "inactiveDate": "2024-01-15T00:00:00",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/facilityanalysis

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
facilityAnalysisIds | int | Facility Analysis ID is one of the unique identifiers for this facility analysis record
facilityIds | int | Facility ID is the unique identifier of the associated facility
analysisIds | int | Analysis ID is the unique identifier of the associated analysis
analysisAssociationTypeIds | int | Analysis Association Type ID is the unique identifier of the associated analysis association type
activeStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system


### 19. Facility Attribute Table

All data from the Facility Attribute table will be returned from the endpoint below. You can optionally fetch specific data by including the facility attribute Ids, facility names, emission type Ids, facility type Ids, facility attribute and last modified end date. The facility attribute endpoint supports pagination.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/facilityattribute' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/facilityattribute");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
          "facilityAttributeId": "number",
          "facilityId": "number",
          "attributeTypeId": "number",
          "facilityAttribute":"string",
          "dataLockTypeId": "number",
          "lastModifiedDate": "2023-03-30T07:27:06.295Z",
          "externalIdentifier": "string",
          "comments":"string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/facilityattribute

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
facilityAttributeIds | int | Facility ID is one of the unique identifier for this Facility record
facilityIds | int | Facility Name is the unique identifier of the associated facility type
attributetypeIds | int | Attribute Type ID is the unique identifier of the associated attribute type
facilityattributes | string | Facility Attribute is one of the filter option and the parameter is for the Facility Attribute Type 
datalocktypeIds | int | Data Lock Type ID the unique identifier of the associated data lock type
lastModifiedStartDate | string | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | string | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalidentifier | string | External Identifier a unique identifier for this record to an external data system
comments | string | Comments any comments associated with this record


### 20. Facility Location Table

This section outlines the process of retrieving data from the Facility Location table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Facility Location table or enables the selection of specific information by including Facility Ids, Location Ids, and External Identifiers. Additionally, the Facility Location endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/facilitylocation' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/facilitylocation");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "facilityLocationId": "number",
            "facilityId": "number",
            "locationId": "number",
            "externalIdentifier": "string",
            "lastModifiedDate": "2024-01-15T00:00:00"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/facilitylocation

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
facilityIds | int | Facility ID is the unique identifier of the associated facility
locationIds | int | Location ID is the unique identifier of the associated location
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system

### 21. Facility Regulation Table

This section outlines the process of retrieving data from the Facility Regulation table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Facility Regulation table or enables the selection of specific information by including Facility Regulation Ids, Facility Ids, Regulation Ids, and date ranges. Additionally, the Facility Regulation endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/facilityregulation' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/facilityregulation");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "facilityRegulationId": "number",
            "facilityId": "number",
            "regulationId": "number",
            "activeDate": "2024-01-15T00:00:00",
            "inactiveDate": "2024-01-15T00:00:00",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/facilityregulation

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
facilityRegulationIds | int | Facility Regulation ID is one of the unique identifiers for this facility regulation record
facilityIds | int | Facility ID is the unique identifier of the associated facility
regulationIds | int | Regulation ID is the unique identifier of the associated regulation
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system

### 22. Location Table

This section outlines the process of retrieving data from the Location table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Location table or enables the selection of specific information by including Location Ids, Location Type Ids, and External Identifiers. Additionally, the Location endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/location' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/location");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "locationId": "number",
            "locationTypeId": "number",
            "latitude": "number",
            "longitude": "number",
            "altitude": "number",
            "unitId": "number",
            "mapDatumId": "number",
            "quarter": "string",
            "section": "string",
            "township": "string",
            "rnge": "string",
            "activeDate": "2024-01-15T00:00:00",
            "inactiveDate": "2024-01-15T00:00:00",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/location

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
locationIds | int | Location ID is the unique identifier for this location record
locationTypeIds | int | Location Type ID is the unique identifier of the associated location type
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system

### 23. Operation Table

All data from the Operation table will be returned from the endpoint below. You can optionally fetch specific data by including the operation Ids, operation type Ids, emission type Ids, emission category Ids, unit Ids, equipment Ids, last modified start date and last modified end date. The Operation endpoint supports pagination.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/operation' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/operation");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
	  "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "operationId": "number",
            "equipmentId": "number",
            "emissionTypeId": "number",
            "emissionCategoryId": "number",
            "operationTypeId": "number",
            "activeDate": "2023-06-25T04:00:00Z",
            "unitId": "number",
            "controlledInd": "string 1 Byte Y or N",
            "estimatedInd": "string 1 Byte Y or N",
            "invalidInd": "string 1 Byte Y or N",
            "calculateEmissionsInd": "string 1 Byte Y or N",
            "collectionDate": "2023-06-25T04:00:00Z",
            "fieldEventId": "number",
            "inactiveDate": "2023-06-25T04:00:00Z",
            "dataLockTypeId": "number",
            "lastModifiedDate": "2023-06-25T04:00:00Z",
            "externalIdentifier": "string",
            "comments": "string",
            "badDataFlag": "number(0,1)",
            "operationAmount": "number"
        }
	]
}
```

**API Endpoints**

`GET` /actsapi/v1/operation

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
operationIds | int | Operation Ids are unique identifier for this operation type record
operationTypeIds | string | Operation Type Ids is one of the filter option and the parameter is for the type of the Operation Type
emissionTypeIds | int | The unique identifier of the associated emission type
emissionCategoryIds | int | The unique identifier of the associated emission category
unitIds | int | The unique identifier of the associated unit 
equipmentIds | int | The unique identifier of the associated equipment
lastModifiedStartDate | string | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | string | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"


### 24. Operation Type Table

All data from the Operation Type table will be returned from the endpoint below. You can optionally fetch specific data by including the operation type ids, operation types . The Operation Type endpoint supports pagination.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/operationtype' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/operationtype");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "operationTypeId": "number",
            "operationType": "string",
            "parentOperationTypeId": "number",
            "compoundId": "number",
            "applicabilityFormula": "string",
            "sortOrder": "number",
            "lastModifiedDate": "2020-09-01T15:55:25",
            "externalIdentifier": "number",
            "comments": "number",
            "refId": "number"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/operationtype

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
operationTypeIDs | int | The unique identifier for this operation type record
operationTypes | int | The type of operational data

### 25. Person Table

This section outlines the process of retrieving data from the Person table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Person table or enables the selection of specific information by including Person Ids, Person Type Ids, Person Status Ids, and name filters. Additionally, the Person endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/person' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/person");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "personId": "number",
            "lastName": "string",
            "firstName": "string",
            "middleName": "string",
            "alternateName": "string",
            "title": "string",
            "personTypeId": "number",
            "personStatusId": "number",
            "managerId": "number",
            "location": "string",
            "department": "string",
            "sortOrder": "number",
            "databaseUsername": "string",
            "passwordExpirationDate": "2024-01-15T00:00:00",
            "passwordFailedAttempts": "number",
            "connectCount": "number",
            "connectSeconds": "number",
            "lastConnectDate": "2024-01-15T00:00:00",
            "lastConnectApplication": "string",
            "lastConnectTerminal": "string",
            "lastActivityDate": "2024-01-15T00:00:00",
            "intelexId": "string",
            "actsAccessInd": "boolean",
            "activeDate": "2024-01-15T00:00:00",
            "inactiveDate": "2024-01-15T00:00:00",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/person

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
personIds | int | Person ID is one of the unique identifiers for this person record
personTypeIds | int | Person Type ID is the unique identifier of the associated person type
personStatusIds | int | Person Status ID is the unique identifier of the associated person status
lastNames | string | Last Names is one of the filter options for the last name of the person
firstNames | string | First Names is one of the filter options for the first name of the person
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system

### 26. Query Results

The QueryResults API end point will allow the user to run the views saved in Query view tables and returns the dynamic results based on the specific query view id value. The QueryResults endpoint supports pagination.
Request must contain exactly one single queryViewId as a query parameter.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/queryresults',
  headers: { 'content-type': 'application/json' },
  body:
   { 
    "queryViewId": "number"
      },
  json: true };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/queryresults");
var request = new RestRequest(Method.GET);
request.AddHeader("content-type", "application/json");
request.AddParameter("application/json", "{\r\n    \"queryViewId\": \"number\"\r\n}", ParameterType.RequestBody);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 51,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 25052,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "equipment_id": "number",
            "area_id": "number",
            "facility_id": "number",
            "equipment_type_id": "number",
            "source_name": "string",
            "equipment_status_id": "number",
            "model_id": "number",
            "ownership_id": "number",
            "owner_id": "number",
            "serial_number": "string",
            "manufacture_date": "2023-03-30T07:27:06",
            "internal_name": "string",
            "alternate_name": "string",
            "design": "string",
            "original_survey_date": "2023-03-30T07:27:06",
            "active_date": "2018-10-16T06:19:21",
            "inactive_date": "2023-03-30T07:27:06",
            "data_lock_type_id": "number",
            "last_modified_date": "2023-03-30T04:07:57",
            "external_identifier": "string",
            "comments": "string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/queryresults

**Query parameters**

Attribute | Type | Required | Description
--------- | ---- | -------- | -----------
PageNumber | int | No | Page number of the results to fetch.
PageSize | int | No | The number of results per page
queryViewId | int | Yes | The unique identifier for this query view record

### 27. Regulation Table
This section elaborates on how to obtain data from the Regulation table using the designated API endpoint. The endpoint allows you to retrieve all data from the Regulation table or selectively acquire information by providing the Regulation ID. Moreover, the Regulation endpoint features pagination to facilitate efficient management of substantial datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET'
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/regulation' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/regulation");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
  "currentPage": 1,
  "totalPages": 3,
  "currentPageSize": 500,
  "maxAPIPageSize": 500,
  "totalCount": 1346,
  "hasPrevious": false,
  "hasNext": true,
  "data": [
    {
      "activeDate": "2025-10-21T09:49:43.867Z",
      "inactiveDate": "2025-10-21T09:49:43.867Z",
      "lastModifiedDate": "2025-10-21T09:49:43.867Z",
      "externalIdentifier": "string",
      "comments": "string",
      "regulationId": "number",
      "agencyId": "number",
      "regulationTypeId": "number",
      "mediaId": "number",
      "regulationName": "string",
      "regulationStatusId": "number",
      "applicationDate": "2025-10-21T09:49:43.867Z",
      "completeDate": "2025-10-21T09:49:43.867Z",
      "publicNoticeDate": "2025-10-21T09:49:43.867Z",
      "issueDate": "2025-10-21T09:49:43.867Z",
      "renewalDate": "2025-10-21T09:49:43.867Z",
      "expirationDate": "2025-10-21T09:49:43.867Z",
      "description": "string",
      "applicabilityCriteria": "string",
      "sortOrder": "number"
    }
  ]
}
```

**API Endpoints**

`GET` /actsapi/v1/regulation

**Query parameters**

Attribute | Type | Description |
--------- |------|-------------|
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
regulationIds | int | Regulation ID is one of the unique identifier for this regulation record
regulationNames| string | Regulation Names are one of the filter option and the parameter is for the name of the regulations
regulationTypeIds | int | The unique identifier of the associated regulation type
regulationStatusIds | int | The unique identifier of the associated regulation status
agencyIds | int | The unique identifier of the associated agency
mediaIds | int | The unique identifier of the associated media
applicationStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
applicationEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
completeStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
completeEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
publicNoticeStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
publicNoticeEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
issueStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
issueEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
renewalStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
renewalEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
expirationStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
expirationEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier| string | External Identifier is a unique identifier for this record to an external data system 
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"


### 28. Regulation Attribute Table

This section outlines the process of retrieving data from the Regulation Attribute table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Regulation Attribute table or enables the selection of specific information by including Regulation Attribute Ids, Regulation Ids, Attribute Type Ids, and date ranges. Additionally, the Regulation Attribute endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/regulationattribute' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/regulationattribute");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "regulationAttributeId": "number",
            "regulationId": "number",
            "attributeTypeId": "number",
            "regulationAttribute": "string",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/regulationattribute

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
regulationAttributeIds | int | Regulation Attribute ID is one of the unique identifiers for this regulation attribute record
regulationIds | int | Regulation ID is the unique identifier of the associated regulation
attributeTypeIds | int | Attribute Type ID is the unique identifier of the associated attribute type
regulationAttributes | string | Regulation Attributes is one of the filter options for the value of the regulation attribute
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system

### 29. Regulation Type Table
This section elaborates on how to obtain data from the Regulation Type table using the designated API endpoint. The endpoint allows you to retrieve all data from the Regulation Type table or selectively acquire information by providing the Regulation Type ID. Moreover, the Regulation Type endpoint features pagination to facilitate efficient management of substantial datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET'
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/regulationType' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/regulationType");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
  "currentPage": 1,
  "totalPages": 3,
  "currentPageSize": 500,
  "maxAPIPageSize": 500,
  "totalCount": 1346,
  "hasPrevious": false,
  "hasNext": true,
  "data": [
     {
      "regulationTypeId": "number",
      "regulationType": "string",
      "regulationAttributesInd": "string",
      "regulationTermInd": "string",
      "requirementsInd": "string",
      "requirementLimitsInd": "string",
      "areaAssociationsInd": "string",
      "facilityAssociationsInd": "string",
      "facilityRequirementsInd": "string",
      "equipmentAssociationsInd": "string",
      "projectAssociationsInd": "string",
      "regulationTaskAssigneesInd": "string",
      "requirementTaskAssigneesInd": "string",
      "areaTaskAssigneesInd": "string",
      "facilityTaskAssigneesInd": "string",
      "requirementEquipTaskAsnInd": "string",
      "ownershipInterestInd": "string",
      "correspondenceInd": "string",
      "fileAttachmentsInd": "string",
      "sortOrder": "number",
      "lastModifiedDate": "2025-10-21T10:39:13.942Z",
      "externalIdentifier": "string",
      "comments": "string"
    }
  ]
}
```

**API Endpoints**

`GET` /actsapi/v1/regulationType

**Query parameters**

Attribute | Type | Description |
--------- |------|-------------|
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
regulationTypeIds | int | Regulation Type ID is one of the unique identifier for this regulation type record
regulationTypes | string | Regulation Types is one of the filter option and the parameter is for the type of the regulation
externalIdentifier| string | External Identifier is a unique identifier for this record to an external data system 
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"

### 30. Requirement Table
This section elaborates on how to obtain data from the Requirement table using the designated API endpoint. The endpoint allows you to retrieve all data from the Requirement table or selectively acquire information by providing the Requirement ID. Moreover, the Requirement endpoint features pagination to facilitate efficient management of substantial datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET'
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/requirement' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/requirement");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
  "currentPage": 1,
  "totalPages": 3,
  "currentPageSize": 500,
  "maxAPIPageSize": 500,
  "totalCount": 1346,
  "hasPrevious": false,
  "hasNext": true,
  "data": [
    {
      "requirementId": "number",
      "regulationId": "number",
      "requirementTypeId": "number",
      "requirementName": "string",
      "requirementFrequencyId": "number",
      "requirementCategoryId": "number",
      "regulationActivityId": "number",
      "description": "string",
      "associatedRequirements": "string",
      "applicabilityCriteria": "string",
      "sortOrder": "number",
      "generateTaskInd": "string",
      "taskText": "string",
      "firstDueDate": "2025-10-21T10:58:41.085Z",
      "generateFacilityTasksInd": "string",
      "combineTasksInd": "string",
      "attributeTypeId": "number",
      "triggerOffset": "number",
      "triggerOffsetType": "string",
      "creationOffset": "number",
      "dependentRequirementId": "number",
      "conditionalFormula": "string",
      "activeDate": "2025-10-21T10:58:41.085Z",
      "inactiveDate": "2025-10-21T10:58:41.085Z",
      "lastModifiedDate": "2025-10-21T10:58:41.085Z",
      "externalIdentifier": "string",
      "comments": "string"
    }
  ]
}
```

**API Endpoints**

`GET` /actsapi/v1/requirement

**Query parameters**

Attribute | Type | Description |
--------- |------|-------------|
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
requirementIds | int | Requirement ID is one of the unique identifier for this requirement record
regulationIds | int | The unique identifier of the associated regulation
requirementTypeIds | int | The unique identifier of the associated requirement type
requirementNames | string | Requirement Names is one of the filter option and the parameter is for the name of the requirement
requirementCategoryIds | int | The unique identifier of the associated requirement category
regulationActivityIds | int | The unique identifier of the associated regulation activity
externalIdentifier| string | External Identifier is a unique identifier for this record to an external data system 
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"

### 31. Requirement Limit Table
This section elaborates on how to obtain data from the Requirement Limit table using the designated API endpoint. The endpoint allows you to retrieve all data from the Requirement Limit table or selectively acquire information by providing the Requirement Limit ID. Moreover, the Requirement Limit endpoint features pagination to facilitate efficient management of substantial datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET'
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/requirementLimit' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/requirementLimit");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
  "currentPage": 1,
  "totalPages": 3,
  "currentPageSize": 500,
  "maxAPIPageSize": 500,
  "totalCount": 1346,
  "hasPrevious": false,
  "hasNext": true,
  "data": [
    {
      "activeDate": "2025-10-21T11:09:26.877Z",
      "inactiveDate": "2025-10-21T11:09:26.877Z",
      "lastModifiedDate": "2025-10-21T11:09:26.877Z",
      "externalIdentifier": "string",
      "comments": "string",
      "requirementLimitId": "number",
      "requirementId": "number",
      "requirementLimitTypeId": "number",
      "compoundId": "number",
      "compoundGroupTypeId": "number",
      "unitId": "number",
      "operator": "string",
      "limitThreshold": "number",
      "compareLimitInd": "string",
      "compareDecimalPlaces": "number",
      "compareOffset": "number",
      "compareDays": "number",
      "limitViolationText": "string",
      "emissionTypeId": "number",
      "emissionCategoryId": "number",
      "operationTypeId": "number",
      "analysisTypeId": "number",
      "analysisValueName": "string",
      "customLimitThreshold": "string",
      "sortOrder": "number"
    }
  ]
}
```

**API Endpoints**

`GET` /actsapi/v1/requirementLimit

**Query parameters**

Attribute | Type | Description |
--------- |------|-------------|
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
requirementLimitIds | int | Requirement Limit ID is one of the unique identifier for this requirement limit record
requirementIds | int | The unique identifier of the associated requirement
requirementLimitTypeIds | int | The unique identifier of the associated requirement limit type
compoundIds | int | The unique identifier of the associated compound
compoundGroupTypeIds | int | The unique identifier of the associated compound group type
unitIds | int | The unique identifier of the associated unit
emissionTypeIds | int | The unique identifier of the associated emission type
emissionCategoryIds | int | The unique identifier of the associated emission category
operationTypeIds | int | The unique identifier of the associated operation type
analysisTypeIds | int | The unique identifier of the associated operation type
externalIdentifier| string | External Identifier is a unique identifier for this record to an external data system 
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"

### 32. Requirement Person Table

This section outlines the process of retrieving data from the Requirement Person table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Requirement Person table or enables the selection of specific information by including Requirement Person Ids, Requirement Ids, Person Ids, Task Person Type Ids, and date ranges. Additionally, the Requirement Person endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/requirementperson' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/requirementperson");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "requirementPersonId": "number",
            "requirementId": "number",
            "personId": "number",
            "personAssociationTypeId": "number",
            "taskPersonTypeId": "number",
            "activeDate": "2024-01-15T00:00:00",
            "inactiveDate": "2024-01-15T00:00:00",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/requirementperson

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
requirementPersonIds | int | Requirement Person ID is one of the unique identifiers for this requirement person record
requirementIds | int | Requirement ID is the unique identifier of the associated requirement
personIds | int | Person ID is the unique identifier of the associated person
personAssociationTypeIds | int | Person Association Type ID is the unique identifier of the associated person association type
taskPersonTypeIds | int | Task Person Type ID is the unique identifier of the associated task person type
lastModifiedStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
activeEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
inactiveEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system

### 33. Unit Table

This section outlines how to retrieve data from the Unit table using the provided endpoint. You have the flexibility to fetch specific data by including unit Ids, unit type Ids, and units. The Unit type endpoint also supports pagination for managing large datasets effectively.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/unit' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/unit");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "unitId": "number",
            "unit": "string",
            "unitTypeId": 0,
            "description": "string",
            "alternateNames": "string",
            "sortOrder": "number",
            "lastModifiedDate": "2017-02-13T22:15:30.203Z",
            "externalIdentifier": "string",
            "comments": "string",
            "refId": "string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/unit

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
unitIds | int | Unit ID is one of the unique identifier for this Unit record
unitTypeIds | int | Unit Type Ids is the unique identifier of the associated unit type
units | string | Units is one of the filter option and the parameter is for the Name of the Unit

### 34. Workflow Table

This section outlines how to retrieve data from the Workflow table using the provided endpoint. You have the flexibility to fetch specific data by including workflow Ids, workflow type Ids, workflow date for both start date and end date along with the last modified date. The workflow endpoint also supports pagination for managing large datasets effectively.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/workflow' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/workflow");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "workflowId": "number",
            "workflowTypeId": "number",
            "workflowDate": "2017-02-13T22:15:30.203Z",
            "dataLockTypeId": "1",
            "lastModifiedDate": "2017-02-13T22:15:30.203Z",
            "externalIdentifier": "string",
            "comments": "string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/workflow

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
workflowIds | int | Workflow IDs are the unique identifier for workflows.
workflowTypeIds | int | Workflow Type IDs are the unique identifier for a workflow type.
workflowStartDate | dateTime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
workflowEndDate | dateTime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedStartDate | dateTime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | dateTime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier a unique identifier for this record to an external data system


### 35. Workflow Answer Table

This section outlines how to retrieve data from the Workflow Answer table using the provided endpoint. You have the flexibility to fetch specific data by including workflow Answer Ids, workflow Ids, workflow question Ids, category Answer Index, category Revision Index, question Answer Index, question Revision Index, workflow Answer, lastModifiedStartDate and lastModifiedEndDate. The Workflow Answer endpoint also supports pagination for managing large datasets effectively.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/workflowanswer' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/workflowanswer");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "workflowAnswerId": "number",
            "workflowId": "number",
            "workflowQuestionId": "number",
            "categoryAnswerIndex": "number",
            "categoryRevisionIndex": "number",
            "questionAnswerIndex": "number",
            "questionRevisionIndex": "number",
            "workflowAnswer": "2016-03-23",
            "dataLockTypeId": "number",
            "personId": "number",
            "lastModifiedDate": "2017-02-13T22:15:30.203Z",
            "externalIdentifier": "string",
            "comments": "string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/workflowanswer

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
workflowAnswerIds | int | Workflow Answer IDs are the unique identifiers for the answers in the workflow. Answer IDs are associated with a unique Question ID.
workflowIds | int | Workflow IDs are the unique identifier for workflows (the named form or workflow type+date completed).
workflowQuestionIds | int | Workflow Question IDs are the unique identifiers for questions in the workflow. Question IDs are associated with a unique Workflow ID.
categoryAnswerIndex | int | Category Answer Index is the index for answers in the category.
categoryRevisionIndex | int | Category Revision Index is the list of category revisions. If the workflow itself is updated a new category revision ID is assigned.
questionAnswerIndex | int | Question Answer Index is the index for answers to a question. Answer IDs are associated with a unique Question ID.
questionRevisionIndex | int | Question Revision Index is the index for questions with revisions. If the question itself is updated a question revision ID is assigned.
workflowAnswer | string | Wokflow Answer is the answer to the question..
lastModifiedStartDate | dateTime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
lastModifiedEndDate | dateTime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"

### 36. Workflow Equipment Table

This section outlines how to retrieve data from the Workflow Equipment table using the provided endpoint. Equipment workflows are typically labeled Inspection. You have the flexibility to fetch specific data by including workflow Equipment Ids, workflow Ids, and Equipment Ids. The Workflow Equipment endpoint also supports pagination for managing large datasets effectively.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/workflowEquipment' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/workflowEquipment");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "workflowEquipmentId": "number",
            "workflowId": "number",
            "equipmentId": "number",
            "workflowQuestionId": "number",
            "lastModifiedDate": "2017-02-13T22:15:30.203Z",
            "externalIdentifier": "string",
            "comments": "string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/workflowEquipment

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
workflowEquipmentIds | int | Workflow Equipment ID is the unique identifier for the associated equipment within the workflow.
workflowIds | int | Workflow Ids is the unique identifier of the associated workflow.
equipmentIds | string | Equipment IDs are the unique identifier of the associated equipment.

### 37. Workflow Facility Table

This section outlines how to retrieve data from the Workflow Facility table using the provided endpoint. Facility workflows are typically labeled Inspection. You have the flexibility to fetch specific data by including workflow Facility Ids, workflow Ids and facility Ids. The Workflow Facility endpoint also supports pagination for managing large datasets effectively.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/workflowfacility' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/workflowfacility");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "workflowFacilityId": "number",
            "workflowId": "number",
            "facilityId": "number",
            "workflowQuestionId": "number",
            "lastModifiedDate": "2017-02-13T22:15:30.203Z",
            "externalIdentifier": "string",
            "comments": "string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/workflowfacility

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
workflowFacilityIds | int | Workflow Facility IDs are the unique identifier for the associated facility within the workflow.
workflowIds | int | Workflow IDs are the unique identifier for workflows (the named form or workflow type+date completed).
facilityIds | int | Facility IDs are the unique identifier for the associated facility.



### 38. Workflow Person Table

This section outlines how to retrieve data from the Workflow Person table using the provided endpoint. You have the flexibility to fetch specific data by including workflow person Ids, workflow Ids and person Ids. The Unit type endpoint also supports pagination for managing large datasets effectively.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/workflowperson' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/workflowperson");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "workflowPersonId": "number",
            "workflowId": "number",
            "personId": "number",
            "workflowQuestionId": "number",
            "lastModifiedDate": "2017-02-13T22:15:30.203Z",
            "externalIdentifier": "string",
            "comments": "string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/workflowperson

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
workflowPersonIds | int | Workflow Person ID is the unique identifier for the associated person within the workflow.
workflowIds | int | Workflow IDs are the unique identifier for workflows (the named form or workflow type+date completed).
personIds | int | Person IDs are the assigned values for associated person(s) and can be used as a filter.

### 39. Workflow Question Table

This section outlines how to retrieve data from the Workflow Question table using the provided endpoint. You have the flexibility to fetch specific data by including workflow Question Ids, workflow question categoy Ids, data type Ids, required Inds and questions. The Workflow Question endpoint also supports pagination for managing large datasets effectively.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/workflowquestion' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/workflowquestion");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "workflowQuestionId": "number",
            "workflowQuestionCategoryId": "number",
            "question": "string",
            "dataTypeId": "number",
            "dataTypeSize": "number",
            "dataTypePrecision": "number",
            "dataTypeFilter": "string",
            "workflowAnswerListId": "number",
            "workflowAnswerList": "string",
            "defaultValue": "string",
            "alwaysEvaluateDefaultInd": "string",
            "displayInd": "string",
            "displayCondition": "string",
            "disabledInd": "string",
            "disabledCondition": "string",
            "requiredInd": "string",
            "validationCondition": "string",
            "validationErrorText": "string",
            "repeatInd": "string",
            "repeatDeleteInd": "string",
            "repeatDeleteConfirmInd": "string",
            "reviseInd": "string",
            "associateEntityInd": "string",
            "allowCopyInd": "string",
            "workflowTypeId": "number",
            "viewColumnName": "string",
            "sensitiveDataInd": "string",
            "xmlDescription": "string",
            "sortOrder": "number",
            "lastModifiedDate": "2017-02-13T22:15:30.203Z",
            "externalIdentifier": "string",
            "comments": "string",
            "refId": "string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/workflowquestion

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
workflowQuestionIds | int | Workflow Question ID are the unique identifiers for the workflow question record.
workflowQuestionCategoryIds | int | Workflow Question Category Ids are the unique identifiers for the associated workflow question category.
dataTypeIds | int | Data Type IDs are the unique identifiers for the associated data type.
requiredInds | string | Required Inds is the value if an answer is required before saving the form.
questions | string | Questions are the question content values included on the form.

### 40. Workflow Question Category Table

This section outlines how to retrieve data from the Workflow Question Category table using the provided endpoint. You have the flexibility to fetch specific data by including workflow question category Ids, workflow type Ids and workflow question category. The Workflow Question Category endpoint also supports pagination for managing large datasets effectively.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/workflowquestioncategory' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/workflowquestioncategory");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "workflowQuestionCategoryId": "number",
            "workflowTypeId": "number",
            "parentQuestionCategoryId": "number",
            "workflowQuestionCategory": "string",
            "autoExpandInd": "string",
            "displayInd": "string",
            "displayCondition": "string",
            "disabledInd": "string",
            "disabledCondition": "string",
            "repeatInd": "string",
            "repeatDeleteInd": "string",
            "repeatDeleteConfirmInd": "string",
            "reviseInd": "string",
            "xmlDescription": "string",
            "sortOrder": "number",
            "lastModifiedDate": "2017-02-13T22:15:30.203Z",
            "externalIdentifier": "string",
            "comments": "string",
            "refId": "string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/workflowquestioncategory

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
workflowQuestionCategoryIds | int | Workflow Question Category Ids are the unique identifiers for the associated workflow question category.
workflowTypeIds | int | Workflow Type IDs are the unique identifiers for the associated workflow type.
workflow question category | string | Workflow Question Category is the category of the form type.


### 41. Workflow Type Table

This section outlines how to retrieve data from the Workflow Type table using the provided endpoint. You have the flexibility to fetch specific data by including workflow Ids, workflow type Ids, and workflows. The Unit type endpoint also supports pagination for managing large datasets effectively.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/workflowtype' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/workflowtype");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 1,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 337,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
           "workflowTypeId": "number",
            "workflowType": "string",
            "workflowCategoryId": "number",
            "remoteInd": "string",
            "addCondition": "string",
            "openCondition": "string",
            "workflowAssociationsInd": "string",
            "fileAttachmentsInd": "string",
            "allowCopyInd": "string",
            "viewName": "string",
            "xmlDescription": "string",
            "sortOrder": "number",
            "lastModifiedDate": "2017-02-13T22:15:30.203Z",
            "externalIdentifier": "string",
            "comments": "string",
            "refId": "string"
        }
	]
}

```

**API Endpoints**

`GET` /actsapi/v1/workflowtype

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
workflowTypeIds | int | Workflow Type IDs are the unique identifier for a workflow type.
workflowCategoryIds | int | Workflow Category IDs are the unique identifier for the associated workflow category.
workflowTypes | string | Workflow Types are the assigned values for the type of workflow and can be used as a filter.




### 42. Workorder Table

This section outlines the process of retrieving data from the Workorder table using the dedicated API endpoint. The endpoint facilitates the retrieval of all data from the Workorder table or enables the selection of specific information by including Workorder Ids, Workorder Type Ids, Workorder Status Ids, Person Ids, and date ranges. Additionally, the Workorder endpoint supports pagination to effectively manage larger datasets.

> Example Request

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'https://[tenant].actsapi.intelex.com/actsapi/v1/workorder' };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

```csharp
var client = new RestClient("https://[tenant].actsapi.intelex.com/actsapi/v1/workorder");
var request = new RestRequest(Method.GET);
IRestResponse response = client.Execute(request);
```

> Response Schema

```json
{
    "currentPage": 1,
    "totalPages": 3,
    "currentPageSize": 500,
    "maxAPIPageSize": 500,
    "totalCount": 1346,
    "hasPrevious": false,
    "hasNext": true,
    "data": [
        {
            "workorderId": "number",
            "personId": "number",
            "workorderTypeId": "number",
            "workorderStatusId": "number",
            "workorderName": "string",
            "createDate": "2024-01-15T00:00:00",
            "dueDate": "2024-01-15T00:00:00",
            "description": "string",
            "generateTaskInd": "string",
            "taskCloseWorkorderStatusId": "number",
            "trackingNumber": "string",
            "vendorId": "number",
            "lastModifiedDate": "2024-01-15T00:00:00",
            "externalIdentifier": "string",
            "comments": "string"
        }
    ]
}
```

**API Endpoints**

`GET` /actsapi/v1/workorder

**Query parameters**

Attribute | Type | Description
--------- | ---- | -----------
PageNumber | int | Page number of the results to fetch.
PageSize | int | The number of results per page
workorderIds | int | Workorder ID is the unique identifier for this workorder record
workorderTypeIds | int | Workorder Type ID is the unique identifier of the associated workorder type
workorderStatusIds | int | Workorder Status ID is the unique identifier of the associated workorder status
personIds | int | Person ID is the unique identifier of the associated person
trackingNumbers | string | Tracking Number is the tracking number assigned to the workorder
createStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
createEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
dueStartDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
dueEndDate | datetime | Date time format "yyyy/mm/dd T hours:min:secZ - Ex : 2017-02-13T22:15:30Z"
externalIdentifier | string | External Identifier is a unique identifier for this record to an external data system
