# Opensearch API

## Target for specific search: `https://gokb.org/gokb/api/find?`

### General search fields

| Parameter    | Value Range/Pattern                                                                                         | DB Equivalent       |
|---------------|-------------------------------------------------------------------------------------------------------------|---------------------|
| q          | -                                                                                                           | name+altname+suggest+ids (see 'qfields')     |
| qfields         | Specify fields to be searched via parameter `q`, e.g. `primaryUrl` for Platforms. Repeat parameter to provide a list of values                                                                                                             |               |
| name          | -                                                                                                           | name                |
| altname       | -                                                                                                           | variantNames        |
| label         | -                                                                                                           | name+variantNames   |
| suggest       | -   | name (ngram search)
| componentType | Package, Title, Journal, Book, Database, Platform, Org, TIPP  | niceName    |
| uuid          | -                                                                                                           | uuid                |
| status        | Current, Retired, Expected, Deleted (Repeatable)                                                                        | status.value        |
| identifier    | {identifier value} or {namespace},{identifier value}                                                        | ids                 |
| id            | {OID*}                                                                                                      | logEntityId         |
| sort      | -                                                                                                           | name (not analyzed) |
| changedSince | `yyyy-MM-dd HH:mm:ss`  or `yyyy-MM-dd`| lastUpdated
| changedBefore | `yyyy-MM-dd HH:mm:ss`  or `yyyy-MM-dd`| lastUpdated

* OID: The Object ID consist of the class name of the object and its database ID, i.e.: org.gokb.cred.Org:12345

### Component-specific fields

| Parameter    | Value Range/Pattern                                                                                             | Component Type(s)                             | DB Equivalent         |
|---------------|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------|-----------------------|
| provider      | {OID*}/{uuid}/{name}                                                                                                               | Package                                       | provider        |
| publisher     | {OID*}/{uuid}/{name}                                                                                                         | TitleInstance JournalInstance BookInstance DatabaseInstance | currentPublisher      |
| listStatus    | Checked, In Progress                                                                                            | Package                                       | listStatus            |
| contentType   | Journal, Book, Database, Mixed | Package | contentType 
| primaryUrl   | - | Platform | primaryUrl 
| linkedPackage/pkg       | {OID*}/{uuid}/{name}                                                                                                         | TIPP                                          | pkg                   |
| linkedTitle/title        | {OID*}/{uuid}/{name}                                                                                                        | TIPP                                          | title                 |
| importId | - | TIPP | importId
| role          | Licensor, Broker, Vendor, Content Provider, Platform Provider, Issuing Body, Imprint, Licensee, Publisher, Host | Org                                           | roles (name)          |
| curatoryGroup | -                                                                                                               | Package Platform                              | curatoryGroups (name) |
| platform | {OID*}/{uuid}/{name} | TIPP Package | hostPlatform/nominalPlatform

* OID: The Object ID consist of the class name of the object and its database ID, i.e.: org.gokb.cred.Org:12345

### Result manipulation


***


## Target for data dumps: `https://gokb.org/gokb/api/scroll?`

### Search parameters

| Parameter    | Value Range/Pattern                                                                                         | DB Equivalent       |
|---------------|-------------------------------------------------------------------------------------------------------------|---------------------|
| componentType | Package, Title, Journal, Book, Database, Platform, Org, TIPP  | niceName    |
| status        | Current, Retired, Expected, Deleted (Repeatable)                                                                        | status.value        |
| changedSince | `yyyy-MM-dd HH:mm:ss`  or `yyyy-MM-dd`| lastUpdated
| changedBefore | `yyyy-MM-dd HH:mm:ss`  or `yyyy-MM-dd`| lastUpdated
