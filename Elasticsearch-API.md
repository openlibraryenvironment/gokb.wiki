# Elasticsearch API

Target: `https://gokb.org/gokb/api/find?`

## General search fields

| Parameter    | Value Range/Pattern                                                                                         | DB Equivalent       |
|---------------|-------------------------------------------------------------------------------------------------------------|---------------------|
| name          | -                                                                                                           | name                |
| altname       | -                                                                                                           | variantNames        |
| label         | -                                                                                                           | name+variantNames   |
| suggest       | -   | name (ngram search)
| componentType | Package, Title, Journal, Book, Database, Platform, Org, TIPP  | niceName    |
| uuid          | -                                                                                                           | uuid                |
| status        | Current, Retired, Expected, Deleted (Repeatable)                                                                        | status.value        |
| identifier    | {identifier value} or {namespace},{identifier value}                                                        | ids                 |
| id            | {OID*}                                                                                                      | logEntityId         |
| sortname      | -                                                                                                           | name (not analyzed) |

* OID: The Object ID consist of the class name of the object and its database ID, i.e.: org.gokb.cred.Org:12345

## Component-specific fields

| Parameter    | Value Range/Pattern                                                                                             | Component Type(s)                             | DB Equivalent         |
|---------------|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------|-----------------------|
| provider      | -                                                                                                               | Package                                       | provider.name         |
| publisher     | {OID*} or {uuid}                                                                                                         | TitleInstance JournalInstance BookInstance DatabaseInstance | currentPublisher      |
| listStatus    | Checked, In Progress                                                                                            | Package                                       | listStatus            |
| linkedPackage       | {OID*} or {uuid}                                                                                                         | TIPP                                          | pkg                   |
| linkedTitle         | {OID*} or {uuid}                                                                                                        | TIPP                                          | title                 |
| role          | Licensor, Broker, Vendor, Content Provider, Platform Provider, Issuing Body, Imprint, Licensee, Publisher, Host | Org                                           | roles (name)          |
| curatoryGroup | -                                                                                                               | Package Platform                              | curatoryGroups (name) |
| platform | {OID*} or {uuid} | TIPP Package | hostPlatform/nominalPlatform

* OID: The Object ID consist of the class name of the object and its database ID, i.e.: org.gokb.cred.Org:12345