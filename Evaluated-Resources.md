There are several resources that _evaluate_ reporting definitions and give you back a result.

See:

* `cohort`
* `dataSet`
* `reportdata`

### Synchronous, and Expensive

Unless otherwise specified, this evaluation is **synchronous** and will not return until the evaluation is complete.

Depending on the specific definitions, this evaluation may be **expensive** for the server, so you should work with your 
system administrator and devops to understand what level of resources are safe for you to consume. (The Reporting REST 
module will not throttle these evaluations, beyond verifying that you are authorized to run them.)

### Parameters

You may pass parameters to the reporting evaluation context either as query parameters, or as fields in a JSON POST body. 

Only parameters defined by the definition you're trying to evaluate will be read.

##### Query Parameters

`GET .../cohort/:uuid?minAge=15` will set a `minAge` parameter with value `15` in the evaluation 
context.

To set a collection-valued parameter, specify the query parameter multiple times, for example
`?encounterTypes=one&encounterTypes=two`
   
##### Body Parameters

    POST .../cohort/:uuid
    {
    	"effectiveDate": "2017-01-01",
    	"maxAge": "20"
    }
    
### POST Serialized XML

This is a very powerful API that lets you evaluate any arbitrarily-complex query the reporting module supports. It is also
 very awkward and unintuitive, and we only recommend it as a last resort.

You may POST XML to be deserialized by the ReportingSerializer class in the Reporting module.

The easiest way to generate this XML for use is to actually build the query in Java and use the reporting serializer to 
serialize it into XML. For example you could add a println statement to [this junit test](https://github.com/openmrs/openmrs-module-reporting/blob/0.11.0/api-tests/src/test/java/org/openmrs/module/reporting/serializer/ReportingSerializerTest.java#L44).

Example POST body (for the `cohort` resource):

    {
        "serializedXml": "<org.openmrs.module.reporting.cohort.definition.AgeCohortDefinition><maxAge>15</maxAge><maxAgeUnit>YEARS</maxAgeUnit><unknownAgeIncluded>false</unknownAgeIncluded></org.openmrs.module.reporting.cohort.definition.AgeCohortDefinition>"
    }

To pass parameters to the evaluation, you may specify additional fields on the JSON POST body. For example:

	{
        "serializedXml": "...",
        "startDate", "1975-01-01",
        "endDate", "1976-12-31"
	}
