## Table of Contents

* [cohortDefinition](#cohortdefinition)
* [cohort](#cohort)

## cohortDefinition

Represents saved user-defined cohort definitions.

#### `GET .../cohortDefinition`

Lists all saved cohort definitions

#### `GET .../cohortDefinition?q=:text`

Searches for cohort definitions that contain `:text` in their name or description

#### `GET .../cohortDefinition/:uuid`

Gets the cohort definitions with the given `:uuid`

#### `POST .../cohortDefinition/:uuid`

Updates the cohort definition with the given `:uuid`.
Only supports modifying name and description. (The actual query instructions can't be modified via REST.)

#### `DELETE .../cohortDefinition/:uuid`

Marks the cohort definition with the given `:uuid` as deleted.

#### `DELETE .../cohortDefinition/:uuid?purge=true`

Deletes the cohort definition with the given `:uuid` forever.

#### Example full representation

    {
      "class": "org.openmrs.module.reporting.cohort.definition.AgeCohortDefinition",
      "uuid": "637ba7e2-8501-43cf-a2ba-d59c68f326b3",
      "name": "Adults",
      "description": "Patients at least 18 years old",
      "parameters": [],
      "links": [
        {
          "rel": "self",
          "uri": "http://127.0.0.1:8080/openmrs/ws/reporting/v1/reportingrest/cohortDefinition/637ba7e2-8501-43cf-a2ba-d59c68f326b3"
        }
      ],
      "resourceVersion": "1.8"
    }

## cohort

Lets you evaluate cohort definitions, either built-in, saved, or specified on the fly.

#### `GET .../cohort/:uuid`
#### `GET .../cohort/:definitionLibraryKey`

Evaluates a built-in or saved cohort definition. You may specify either the UUID of a saved user-defined cohort definition or the key of a cohort definition in a definition library.

You may pass parameters to the evaluation context either as query parameters, or as fields in a JSON body.

The response will include a "members" array that gives you the UUIDs of patients matching the query. The results returned are not sufficient to display to an end-user; you will need to do a followup query to fetch details of the resulting patients to display. (In practice the resulting list may be large, and you probably only want to fetch display details for a few of the patients at a time.)

Example queries:

* `GET .../cohort/22c14ac5-9254-46b9-bff8-860a4eac2a38`
* `GET .../cohort/reporting.library.cohortDefinition.builtIn.atLeastAgeOnDate?minAge=15&effectiveDate=2017-01-01`

#### `POST .../cohort`

Evaluates a cohort definition specified on the fly in the POST body. The body should be JSON, and may specify the query in a few different ways.

##### Serialized XML

This API is very unintuitive and awkward and should be used as a last resort. (It is very powerful, and lets you evaluate any arbitrarily-complex query the reporting module supports.)

You may specify _serialized XML_ as would be serialized by the ReportingSerializer class in the Reporting module. (The easiest way to produce this XML is to actually build the query in Java and use the reporting serializer to convert it to XML.)

Example body:

    {
        "serializedXml": "<org.openmrs.module.reporting.cohort.definition.AgeCohortDefinition><maxAge>15</maxAge><maxAgeUnit>YEARS</maxAgeUnit><unknownAgeIncluded>false</unknownAgeIncluded></org.openmrs.module.reporting.cohort.definition.AgeCohortDefinition>"
    }

#### Sample evaluated cohort response:

    {
      "uuid": "reporting.library.cohortDefinition.builtIn.atLeastAgeOnDate",
      "definition": { /* ... */ },
      "members": [
        {
          "uuid": "5e1eac23-fd0a-4568-ac30-861692b14b56",
          "display": "",
          "links": [
            {
              "rel": "self",
              "uri": "http://qa-refapp.openmrs.org/openmrs/ws/rest/v1/patient/5e1eac23-fd0a-4568-ac30-861692b14b56"
            }
          ]
        }
      ]
    }
