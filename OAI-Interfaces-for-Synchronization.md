# OAI

The basic service can be found at the URL /oai of the installed system. For example if the live GOKb system is hosted at [https://gokb.org/gokb/](https://gokb.org/gokb/) then the OAI endpoint will be [https://gokb.org/gokb/oai](https://gokb.org/gokb/oai). Rendered as HTML this page will give brief links to actual OAI verbs (And should be regarded as the canonical source of information for those consuming the API). Five high level configurations are currently available

* https://gokb.org/gokb/oai/packages - For packages
* https://gokb.org/gokb/oai/tipps - For TIPPs
* https://gokb.org/gokb/oai/titles - For titles
* https://gokb.org/gokb/oai/orgs - For orgs
* https://gokb.org/gokb/oai/platforms - For platforms

The system currently supports two metadata prefixes - oai_dc and gokb. example listRecord calls are:

* [List packages](https://gokb.org/gokb/oai/packages?verb=listRecords&metadataPrefix=gokb) – [Field Documentation](https://gokb.org/oai-metadata/GOKb-Metadata-Schema_v1.pdf) (this endpoint also supports [ListSets](https://gokb.org/gokb/oai/packages?verb=ListSets))
* [List TIPPs](https://gokb.org/gokb/oai/tipps?verb=listRecords&metadataPrefix=gokb)
* [List Titles](https://gokb.org/gokb/oai/titles?verb=listRecords&metadataPrefix=gokb)
* [List Orgs](https://gokb.org/gokb/oai/orgs?verb=listRecords&metadataPrefix=gokb)
* [List Platforms](https://gokb.org/gokb/oai/platforms?verb=listRecords&metadataPrefix=gokb)

getRecord and other OAI verbs are supported, and extensive use is made of resumption tokens. Each configuration returns a different number of records (As packages are large objects, each OAI page returns only three).

The gokb metadataPrefix is the application specific schema which contains sufficient information for consuming systems like KB+ and OLE to recreate and update local package data.
