The GOKb Integration controller supports a number of rest endpoints for submitting data.

Please note that The GOKb integration API is protected using HTTP-BASIC authentication over HTTPS. In order to use this API you will need to register an account and request the API role by emailing info@gokb.org with details of your use case. Developers are advised to develop and test against local installs.

# Organisations

## JSON-LD
May be pushed to /gokb/integration/assertJsonLdOrg. This endpoint accepts a HTTP Post containing a JSON-LD encoded organisation record of the form

      {
            "@id": "http://www.lib.ncsu.edu/ld/onld/00000326" ,
            "skos:prefLabel": "101 Communications" ,
            "skos:altLabel": [
                "101 Communications, Inc" ,
                "101 Communications, LLC" ,
                "101communications"
            ] ,
            "owl:sameAs": [
                "http://viaf.org/viaf/158163150"
            ] ,
            "@type": [
                "http://dbpedia.org/ontology/Organisation" ,
                "http://xmlns.com/foaf/0.1/Agent" ,
                "http://xmlns.com/foaf/0.1/Organization" ,
                "http://www.w3.org/2002/07/owl#Thing" ,
                "http://schema.org/Organization"
            ]
        }

Then integration API will attempt identifier and normalised name matching. If matched, any identifiers will be added to the identified record, otherwise a new Org record will be created. The directory https://github.com/openlibraryenvironment/gokb/tree/master/linkedData/orgsHarvest/ncsuONLD contains details of one way the NCSU Linked data may be synchronized with GOKb by parsing the export file and pushing records into GOKb via this interface.

## Cross-Referencing

Another endpoint for trusted sources to send much more detailed information is `gokb/integration/assertOrg`. This endpoint processes JSON objects which are mapped closely to the GOKb database structure.

    {
        "name": "The Belgian Mathematical Society",
        "variantNames": [
          "Société mathématique de Belgique",
          "Belgisch Wiskundig Genootschap",
          "Belgische Mathematische Gesellschaft"
        ],
        "homepage": "http://bms.ulb.ac.be/cgi/welcome.php",
        "identifiers": [
            {
               "type": "global",
               "value": "http://d-nb.info/gnd/75133-9"
            },
            {
               "type": "global",
               "value": "http://viaf.org/viaf/124223359"
            },
            {
               "type": "global",
               "value": "http://id.loc.gov/authorities/names/no94017076.html"
            }
        ],
        roles : ["Publisher", "Content Provider"]
    }

# Platforms

## JSON-LD
Can be created by posting JSON to `gokb/integration/assertJsonldPlatform`

The JSON is substantially simpler for platform names, as there is currently no shared way to identify platforms used. Normalised name matching is used. Post JSON formed as

    {
        "skos:prefLabel":"Your Platform Name"
    }

## Cross-Referencing

Another endpoint for trusted sources to send much more detailed information is `gokb/integration/crossReferencePlatform`. At minimum, a platform record consists of its primary name and its primary URL

    {
       "platformName" : "My Platform",
       "platformUrl" : "http://my-plt.url"
    }

If the record matches an existing platform, its GOKb "core fields" can be updated via this method (such as new variant names or identifiers), otherwise a new platform will be created. A more detailed example would be:

    {
       "platformName" : "Platform1",
       "platformUrl" : "http://my-plt.url",
       "variantNames" : ["New Variant1", "New Variant2"],
       "provider" : "Existing Provider",
       "curatoryGroups" : ["CG1", "CG2"],
       "authentication" : "IP"
    }

# Title Cross-Referencing (And CoReferencing)

One challenge in GOKb is to record institutional variant identifiers (For example, UK JUSP Title IDs for counter statistics). GOKb provides an API for maintainers of proprietary identifiers to post records (Which must contain at least one shared common identifier) containing their own local IDs. These IDs will be absorbed into the GOKb record and added to the list of identifiers (Publisher data and a number of other properties may also be enriched using this mechanism). 

Systems can post a single JSON object or an JSON array containing these objects to `/gokb/integration/crossReferenceTitle`. For the array variant the default behavior is to wait for the whole list to be processed until a response is returned, but this can be overridden by the request parameter `async=true` (see [async](#asynchronous-processing) for response). Title records are structured as follows:

    {
      "identifiers" : [
         {
            "type" : "eissn",
            "value" : "1234-5678"
         },
         {
            "type" : "zdb",
            "value" : "12345678-7"
         }
      ],
      "imprint" : "",
      "medium" : "Journal",
      "type" : "Serial",
      "name" : "The Title",
      "variantNames": ["Variant Title", "Another Variant"]
      "publishedFrom" : "1982-01-01",
      "publishedTo" : "",
      "publisher_history" : [
         {
            "endDate" : "",
            "name" : "Some Publisher",
            "startDate" : "1982-01-01",
            "status" : "Active"
         }
      ],
      "status" : "Current",
      "historyEvents" : [
        {
            "date" : "1982-01-01",
            "from" : [{
              "identifiers" : [
                  {
                    "type" : "issn",
                    "value" : "3456-9876"
                  },
                  {
                    "type" : "eissn",
                    "value" : "1111-2222"
                  }
              ],
              "title" : "Previous Title"
            }],
            "to" : [
              {
                "identifiers" : [
                  {
                      "type" : "eissn",
                      "value" : "1234-5678"
                  },
                  {
                      "type" : "zdb",
                      "value" : "12345678-7"
                  }
                ],
                "title" : "The Title"
              }
            ]
        }
      ],
      "series" : "Some series",
      "subjecArea" : "Some area",
      "prices" : [
        {
            "type" : "list",
            "currency" : "EUR",
            "amount" : 12.93
        }
      ]
    }

GOKb will try to match the ingested titles or create them if they do not currently exist. For titles with the `type="Monograph"`, some additional fields are processed: `editionNumber`, `editionDifferentiator`, `editionStatement`, `volumeNumber`, `summaryOfContent`, `firstAuthor`, `firstEditor`, `dateFirstInPrint`, `dateFirstOnline`.

## Return
GOKb returns a JSON object or an array of such objects, corresponding to the format used to import the titles (unless [async](#asynchronous-processing) is active).

Success:

    {
       "result": "OK",
       "message": "Created/looked up title ${title.id}",
       "cls": "[title.class.name]",
       "titleId": [title.id],
       "uuid": [title.uuid]
    }

Failure states always consist at least of the following fields:

    {
       "result": "ERROR",
       "message": "[error message]",
       "baddata": [ingested JSON object]
    }

Possible error messages are:
* "Validation of title '${titleObj.name}' failed."
  * Domain class validation failed.
* "Title `${title.id}` was matched, but could not be updated due to existing errors"
  * Import data matched an existing title with errors!
* "Cross Reference of title `${titleObj.name}` failed"
  * Title was rejected for unknown reasons
* "There was an error trying to reference title '${titleObj.name}'"
  * General exception while processing the title!
* "There was an error while looking up title `${titleObj.name}`. Please check the database for title IDs."
  * Title could not be uniquely matched (probably due to existing duplicates)
* "The title was created, but there was an error processing the title history of '`${title.name}`'."

Depending on the type of error, the result object may also contain the following fields:

- **errors** (array) – An array containing objects of validation errors
- **titleId** (int) – The id of the resulting title that was matched/created
- **uuid** (string) – The uuid of the resulting title that was matched/created
- **cls** (string) - The class name of the resulting title that was matched/created

# Package Cross-Referencing

Packages can be referenced via the integration API as well. The required JSON structure is closely related to the internal package data model. If the supplied package already exists in the GOKb instance, it will apply an update to this package. If the matched package has Curatory Groups attached to it, the user sending the update must be part of at least one of those groups as well. Otherwise, the API will return status 403 and a message explaining the error. If TIPPs of the existing package are not present in the update, their status will be set to `Retired` by default. This behavior can be overridden by supplying the request parameter `addOnly=true`.

Systems can post a JSON document to `/gokb/integration/crossReferencePackage`. These object consist of a `packageHeader` object as well as an array ob TIPP objects. The packageHeader contains information relevant to the whole package, where only the package name itself is required information. The TIPP objects contain platform information (which will be the same as the package platform in most cases), title references shortened to only their title and identifiers, as well as an array with one or more coverage statements.

    {
      "packageHeader" : {
          "breakable" : "<Package.Breakable (Refdata)>",
          "consistent" : "<Package.Consistent (Refdata)>",
          "curatoryGroups" : [
            "CuratoryGroup1",
            "CuratoryGroup2"
          ],
          "fixed" : "<Package.Breakable (Refdata)>",
          "global" : "<Package.Global (Refdata)>",
          "listStatus" : "Package.ListStatus (Refdata)",
          "listVerifiedDate" : "<timestamp>",
          "userListVerifier" : "<username>",
          "name" : "Package Name",
          "nominalPlatform" : {
            "name" : "Package Platform",
            "primaryUrl" : "http://platform.url"
          },
          "nominalProvider" : "Package Provider name",
          "paymentType" : "<Package.PaymentType (Refdata)>",
          "scope" : "<Package.Scope (Refdata)>",
          "source" : {
            "name" : "Package Source Name",
            "url" : "http://source.url"
          },
          "variantNames" : [
            "Package Variant I"
          ],
          "identifiers" : [{
            "type" : "<namespace>",
            "value" : "<value>"
          }]
      },
      "tipps" : [
            {
            "accessEnd" : "",
            "accessStart" : "",
            "coverage" : [
                {
                  "coverageDepth" : "Fulltext",
                  "coverageNote" : "This is a Note",
                  "embargo" : "",
                  "startDate" : "2001-01-01",
                  "startVolume" : "10",
                  "startIssue" : "1",
                  "endDate" : "2012-12-31",
                  "endVolume" : "20",
                  "endIssue" : "15"
                }
            ],
            "medium" : "<TitleInstancePackagePlatform.Format (Refdata)>",
            "platform" : {
                "name" : "TIPP1 Platform",
                "primaryUrl" : "http://tipp-platform.url"
            },
            "status" : "Current",
            "title" : {
                "identifiers" : [
                  {
                      "type" : "eissn",
                      "value" : "1234-5678"
                  },
                  {
                      "type" : "zdb",
                      "value" : "12345678-7"
                  }
                ],
                "name" : "TIPP1 Title",
                "type" : "Serial"
            },
            "url" : "http://tipp1-platform.url/journal/xyz.html"
          },
          {
            "accessEnd" : "<timestamp>",
            "accessStart" : "<timestamp>",
            "coverage" : [
                {
                  "coverageDepth" : "Fulltext",
                  "coverageNote" : "",
                  "embargo" : "P1Y",
                  "endDate" : "",
                  "endIssue" : "",
                  "endVolume" : "",
                  "startDate" : "1982-01-01",
                  "startIssue" : "",
                  "startVolume" : "1"
                }
            ],
            "medium" : "Electronic",
            "platform" : {
                "name" : "TIPP2 Platform",
                "primaryUrl" : "http://tipp2-platform.url"
            },
            "status" : "Current",
            "title" : {
                "identifiers" : [
                  {
                      "type" : "eissn",
                      "value" : "2345-6789"
                  },
                  {
                      "type" : "issn",
                      "value" : "5555-2222"
                  }
                ],
                "name" : "TIPP2 Title",
                "type" : "Serial"
            },
            "url" : "http://tipp2-platform.url/journal/abc.html"
          }
    }

## Return
GOKb returns a JSON object containing a report for the package import (unless [async](#asynchronous-processing) is active).

**Success:**

    {
      "result": "OK",
      "message": "Created/Updated package ${json.packageHeader.name} with ${tippctr} TIPPs. (Previously: ${existing_tipps.size()}, Retired: ${num_deleted_tipps})",
      "pkgId": [package.id]
    }

**Validation error(s):**

    {
      "result": "ERROR",
      "message": "Package was created, but tipps have not been loaded because of validation errors!",
      "errors": [
         {
           "code": 400,
           "message": "[specific error message]",
         },
         ...
       ]
    }

Error messages differ depending on the type of component that failed.
TitleInstance:
* "Title information for ${tipp.title.name} is not valid: " + "${title_validation.errors}"
  * Pre-validation failed
  * Adds array of `errors` containing error message Strings
  * Adds `baddata` object containing the request JSON (`tipp.title`)
* "Title processing failed for title ${tipp.title.name}!"
  * No title could be identified (probably existing duplicates)
  * Adds object `data` object containing the request JSON (`tipp`)
* "Title validation failed for title ${tipp.title.name}!"
  * Domain class validation failed
  * Adds array of `errors`
  * Adds object `data` object containing the request JSON (`tipp`)

Platform:
* "Platform ${tipp.platform.name} is not valid!"
* "TIPP platform ${tipp.platform.name} could not be matched/created! Please check for duplicates in GOKb!"

Package:
* "Problem creating TIPP for title ${tipp.title.name}: Duplicate TIPP or failed Package creation"

TIPP:
* "TIPP Validation for title ${tipp.title.name} failed: " + "${validation_result.errors}"
  * Pre-validation failed
  * Adds array of `errors` containing error message Strings
  * Adds `baddata` object containing the request JSON (`tipp`)
* "TIPP Validation failed for title ${tipp.title.name}!"
  * Domain class validation failed
  * Adds array of `errors`
  * Adds object `data` object containing the request JSON (`tipp`)
* "TIPP creation failed for title ${tipp.title.name}!"
  * Non-Validation Exception
  * Adds object `data` object containing the request JSON (`tipp`)

**Upload denied:**

    {
      "result": "ERROR",
      "message": "Insufficient permissions to edit matched Package ${the_pkg}. You have to belong to a connected CuratoryGroup to edit Packages."
    }

Error creating the package itself:

    {
      "result": "ERROR",
      "errors": [
        {
          "code": 400,
          "message": "Package could not be matched/created!"
        }
      ]
    }

General Exception:

    {
      "result": "ERROR",
      "message": "Package referencing failed with exception!",
    }

# Asynchronous processing
For `crossReferenceTitles` (with a supplied array) and `crossReferencePackage` the API behavior can be changed by supplying the request parameter `async=true`. This detaches the API response from the processing work itself and instead instantly returns an json object with `{"job_id": <id>}`. When supplying this id to the endpoint as `/integration/getJobInfo/<id>`, the current status of the processing job will be returned as follows:

    {
      "description": "<human-readable description of the job>",
      "startTime": "<timestamp of the start of processing>",
      "finished": true|false
    }

based on the `finished` state, additionally fields are `progress` (containing an integer value of progress percentage), or `job_result` (containing the natural response of the endpoint) + `endTime` (timestamp of the conclusion of processing).
