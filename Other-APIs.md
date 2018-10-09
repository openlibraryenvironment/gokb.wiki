# Database search
GOKb search supports content type negotiation. So for example, the following

`https://gokb.org/gokb/search/index?qbe=g%3Atitles&format=json`

can be used to get a list of titles via JSON. Each search template defines particular access points (See the HTML source at this stage - an explain page for each template could be developed if time/demand allows). Pagination is via the same parameters controlling the HTML page - basically add format=json to the end of the URL.

# List Namepaces
Target: `https://gokb.org/gokb/api/namespaces?`

Returns a JSON response containing a list of all identifier namespaces currently specified in GOKb in the form:
```
{
  "code":"success",
  "result":[
    {"value":"issn","category":"isxn"},
    {"value":"eissn","category":"isxn"},
    {"value":"zdb","category":""},
    ...
  ],
  "message":""
}
```

# Elasticsearch APIs
There are two endpoints for searching the Elasticsearch index of GOKb. One is used for retrieving components by a wide range of filter methods, the other is geared towards providing results for typeahead. Both endpoint support positional parameters (`max`, `offset`/`from`).

## Component retrieval ('find')

Target: `https://gokb.org/gokb/api/find?`

### General search fields

| Field Name    | Value Range/Pattern                                                                                         | DB Equivalent       |   |   |
|---------------|-------------------------------------------------------------------------------------------------------------|---------------------|---|---|
| name          | -                                                                                                           | name                |   |   |
| altname       | -                                                                                                           | variantNames        |   |   |
| label         | -                                                                                                           | name+variantNames   |   |   |
| componentType | Package, JournalInstance, BookInstance, DatabaseInstance, Platform, Org, TitleInstancePackagePlatform/TIPP  | class.simpleName    |   |   |
| uuid          | -                                                                                                           | uuid                |   |   |
| status        | Current, Retired, Expected, Deleted                                                                         | status.value        |   |   |
| identifier    | {identifier value} or {namespace},{identifier value}                                                        | ids                 |   |   |
| id            | {OID*}                                                                                                      | logEntityId         |   |   |
| sortname      | -                                                                                                           | name (not analyzed) |   |   |

* OID: The Object ID consist of the class name of the object and its database ID, i.e.: org.gokb.cred.Org:12345

### Component-specific fields

| Field Name    | Value Range/Pattern                                                                                             | Component Type(s)                             | DB Equivalent         |
|---------------|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------|-----------------------|
| provider      | -                                                                                                               | Package                                       | provider.name         |
| publisher     | {OID*}                                                                                                          | JournalInstance BookInstance DatabaseInstance | currentPublisher      |
| listStatus    | Checked, In Progress                                                                                            | Package                                       | listStatus            |
| package       | {OID*}                                                                                                          | TIPP                                          | pkg                   |
| title         | {OID*}                                                                                                          | TIPP                                          | title                 |
| hostPlatform  | {OID*}                                                                                                          | TIPP                                          | hostPlatform          |
| role          | Licensor, Broker, Vendor, Content Provider, Platform Provider, Issuing Body, Imprint, Licensee, Publisher, Host | Org                                           | roles (name)          |
| curatoryGroup | -                                                                                                               | Package Platform                              | curatoryGroups (name) |

* OID: The Object ID consist of the class name of the object and its database ID, i.e.: org.gokb.cred.Org:12345

## Typeahead ('suggest')

Target: `https://gokb.org/gokb/api/suggest?`

The suggest endpoint accepts two parameters `q` and `componentType` (aside from positionals). It searches in the n-grams of the `name` field of indexed components.
