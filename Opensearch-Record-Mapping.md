# Package

| Field | JSON data type  | Example value | Index type | Add. Info |
|-------|------------|---------------|------------|-------------|
| id    | Long       | `55560055`      | keyword | |
| uuid  | String     | `"ad7ada12-b97c-44fc-b5a3-505d5cf1557a"` | keyword | |
| name  | String     | `"Springer Physics and Astronomy eBooks 2024 English/International"` | text | For naming convention see https://gokb.org/en/guidelines-for-package-names/ |
| altname | Array | `["Springer P&A 2024"]` | text | List of alternative names for the package |
| sortname | String | -> `name` | keyword | |
| shortcode | String | `"Springer_Physics_and_Astronomy_eBooks_2024_English/International"` | text | |
| description | String | ... | text | |
| descriptionURL | String | `"https://provider.com/package-id"` | keyword | External link to further package information |
| status | String | `"Current"` | keyword | Package availability information, one of `Current`, `Expected`, `Retired` and `Deleted`. `Deleted` items should not be referenced and are filtered out by default. |
| editStatus | String | `"In Progress"` | keyword | Package metadata status, one of `In Progress`, `Approved` and `Rejected` |
| dateCreated | Date | `"2025-01-01T05:00:00Z"` | date | Component creation date in UTC |
| lastUpdatedDisplay | Date | `"2025-01-10T23:01:10Z"` | date | Date of last metadata update (used for filter `changedSince`) in UTC |
| identifiers | Array | `[{ "value": "ZDB-2-PHA", "namespace": "isil", "namespaceName": "ISIL", "type": "", "baseUrl": "https://sigel.staatsbibliothek-berlin.de/suche?isil=" }]` | nested | List of external identifiers for this package, used for filtering via format `<namespace>:<value>` |
| identifiers.value | String | `"ZDB-2-PHA"` | keyword | Value of external identifier |
| identifiers.namespace | String | `"isil"` | keyword | Internal namespace differentiator |
| identifiers.type | String | | keyword | Not used for package records |
| identifiers.namespaceName | String | `"ISIL"` | keyword | Optional namespace display name |
| identifiers.baseUrl | String | `"https://sigel.staatsbibliothek-berlin.de/suche?isil="` | keyword | Optional external URL base for value lookup |
| subjects | Array | `[{ "scheme": "ddc", "heading": "100", "name": "" }]` | nested | List of linked subjects |
| subjects.scheme | String | `"ddc"` | keyword | Internal subject scheme differentiator, currently only `ddc` |
| subjects.heading | String | `"100"` | keyword | Value of subject differentiator |
| subjects.name | String | | text | Optional descriptor of subject heading |
| contentType | String | `"Book"` | keyword | Controlled value describing publication type(s) of contained titles, one of `Journal`, `Book`, `Database`, `Mixed` |
| listStatus | String | `"Checked"` | keyword | Controlled value for signalling metadata status of contained titles, one of `In Progress` and `Checked`. Status `In Progress` may point to partially imported data or unsolved metadata conflicts and should exclude linked TIPPs from external referencing. |
| listVerifiedDate | Date | `"2025-01-21T09:53:40Z"` | date | Timestamp of last manual switch of `listStatus` to `Checked` |
| global | String | `"Consortium"` | keyword | Controlled value signifying licensing availability, one of `Global`, `Consortium`, `Regional`, `Local`. |
| globalNote | String | `"Europe"` | text | Additional qualifier for types other than `Global` |
| source | Object | `{ "id": 55560054, "name": "Springer Physics and Astronomy eBooks 2024 English/International", "lastRun": "2025-01-02T08:10:05Z", "automaticUpdates": true, "url": "https://kbart.url.com/path/file-name.txt", "frequency": "Monthly" }` | nested | Information for retrieving updated KBART files for package |
| scope | String | `"Front File"` | keyword | Additional licensing categorisation, one of `Front File`, `Back File`, `Aggregator`, `Master File` |
| titleCount | Long |  `399` | keyword | Number of `Current` TIPPs contained in this package |
| cpname | String | `"Springer Nature"` | keyword | Preferred name  of Org linked as provider |
| provider | String | `"org.gokb.cred.Org:90691"` | keyword | GOKB object-id (OID) of Org linked as provider |
| providerName | String | `"Springer Nature"` | keyword | Current preferred name of Org linked as provider |
| providerUuid | String | `"b8760baa-cc1b-4f39-b07d-d19b5bd86ea5"` | keyword | UUID of Org linked as provider |
| nominalPlatform | String | `"org.gokb.cred.Platform:106399"` | keyword | GOKB object-id (OID) of the Platform providing access to contained titles |
| nominalPlatformName | String | `"SpringerLink"` | keyword | Current preferred name for the nominal package Platform |
| nominalPlatformUrl | String | `"https://link.springer.com"` | keyword | Base URL for the nominal package Platform |
| nominalPlatformUuid | String | `"6b61a81f-ef36-4114-a705-7b802b41e317"` | keyword | UUID of the nominal package platform |
| curatoryGroups | Array | `["TU Hamburg"]` | keyword | Name of user group responsible for metadata curation |
| updater | String | `"pkg"` | keyword | Fuctional selector field |
| componentType | String | `"Package"` | keyword | Functional selector field |
| uri | String | `"https://gokb.org/package/ad7ada12-b97c-44fc-b5a3-505d5cf1557a"` | keyword | URL supporting content negotiation (HTML/JSON/XML)

# Package Title / Title Instance Package Platform (TIPP)

| Field | JSON data type  | Example value | Index type | KBART column | Add. Info |
|-------|-----------------|---------------|------------|--------------|------|
| id    | Long       | `55379736`      | keyword | | |
| uuid  | String     | `"37b4ce0d-c04d-41d2-80cf-a519fece0762"` | keyword | | |
| name  | String     | `"Aerosol Science and Technology"` | text | publication_title | |
| importId | String | `"uast20"` | keyword | title_id | |
| url | String | `"https://www.tandfonline.com/openurl?genre=journal&stitle=uast20"` | keyword | title_url | |
| altname | Array | `["SAQFT"]` | text | | List of manually added alternative names |
| sortname | String | -> `name` | keyword | | |
| shortcode | String | `"Aerosol_Science_and_Technology_3"` | text | | Current name converted for use in URLs |
| status | String | `"Current"` | keyword | | Title availability information for this package, one of `Current`, `Expected`, `Retired` and `Deleted`. `Deleted` items should not be referenced and are filtered out by default. |
| dateCreated | Date | `"2025-01-01T05:00:00Z"` | date | | Component creation date in UTC |
| lastUpdatedDisplay | Date | `"2025-01-10T23:01:10Z"` | date | | Date of last metadata update (used for filter `changedSince`) in UTC |
| identifiers | Array | `[{"baseUrl":"https://portal.issn.org/resource/ISSN/","namespace":"eissn","type":"isxn","value":"1521-7388","namespaceName":"e-ISSN"},{"baseUrl":"https://portal.issn.org/resource/ISSN/","namespace":"issn","type":"isxn","value":"0278-6826","namespaceName":"p-ISSN"},{"baseUrl":"","namespace":"taylorandfrancis","type":"ttl_prv","value":"uast20","namespaceName":"Taylor & Francis"}]` | nested | print_identifier, online_identifier, (title_id), (doi_identifier), (zdb_id) | Depending on publication_type, print_identifier is added as either `issn` or `pisbn` and online_identifier as `eissn` or `isbn`. Optional column `doi_identifier` is added as `doi`. If a known namespace is selected for the import, values in column `title_id` are also added as ids. |
| identifiers.value | String | `"1521-7388"` | keyword | see above | Value of external identifier |
| identifiers.namespace | String | `"eissn"` | keyword | | Internal namespace differentiator |
| identifiers.type | String | `"isxn"` | keyword | | Further namespace categorisation |
| identifiers.namespaceName | String | `"e-ISSN"` | keyword | | Optional namespace display name |
| identifiers.baseUrl | String | `"https://portal.issn.org/resource/ISSN/"` | keyword | | Optional external URL base for value lookup |
| subjects | Array | `[{ "scheme": "ddc", "heading": "100", "name": "" }]` | nested | | List of linked subjects |
| subjects.scheme | String | `"ddc"` | keyword | | Internal subject scheme differentiator, currently only `ddc` |
| subjects.heading | String | `"100"` | keyword | | Value of subject differentiator |
| subjects.name | String | | text | | Optional descriptor of subject heading |
| hostPlatform | String | `"org.gokb.cred.Platform:106295"` | keyword | GOKB object-id (OID) of platform hosting this title |
| hostPlatformName | String | `"Taylor & Francis Online"` | keyword | Current preferred name for the nominal package title Platform |
| hostPlatformUrl | String | `"https://tandfonline.com"` | keyword | Base URL for the nominal package title Platform |
| hostPlatformUuid | String | `"869a4e6b-5838-4cea-baf7-5250bf58a51a"` | keyword | UUID of the nominal package title platform |
| tippTitle | String | `"org.gokb.cred.JournalInstance:18128375"` | keyword | | GOKB object-id (OID) of linked reference title |
| tippTitleName | String | `"Aerosol Science and Technology"` | keyword | | Current preferred name for the linked reference title |
| tippTitleUuid | String | `"67a9ae59-f293-45d0-ad3c-8403f75eed44"` | keyword | | UUID of the linked reference title |
| tippTitleMedium | String `"Journal"` | keyword | | Publication Type differentiator of linked reference title |
| titleIdentifiers | Array | `[{"baseUrl":"https://portal.issn.org/resource/ISSN/","namespace":"eissn","type":"isxn","value":"1521-7388","namespaceName":"e-ISSN"},{"baseUrl":"https://portal.issn.org/resource/ISSN/","namespace":"issn","type":"isxn","value":"0278-6826","namespaceName":"p-ISSN"},{"baseUrl":"","namespace":"taylorandfrancis","type":"ttl_prv","value":"uast20","namespaceName":"Taylor & Francis"},{"baseUrl":"https://ld.zdb-services.de/resource/","namespace":"zdb","type":"","value":"2023330-9","namespaceName":"ZDB-ID"},{"baseUrl":"https://ezb.uni-regensburg.de/detail.phtml?jour_id=","namespace":"ezb","type":"","value":"5422","namespaceName":"EZB-ID"}]` | nested | print_identifier, online_identifier, (title_id), (doi_identifier), (zdb_id) | print_identifiers for  ISXN columns defined by KBART. Optional column `doi_identifier` is added as `doi`. If a known namespace is selected for the import, values in column `title_id` are also added as ids. |
| titleIdentifiers.value | String | `"1521-7388"` | keyword | see above | Value of external identifier |
| titleIdentifiers.namespace | String | `"eissn"` | keyword | | Internal namespace differentiator |
| titleIdentifiers.type | String | `"isxn"` | keyword | | Further namespace categorisation |
| titleIdentifiers.namespaceName | String | `"e-ISSN"` | keyword | | Optional namespace display name |
| titleIdentifiers.baseUrl | String | `"https://portal.issn.org/resource/ISSN/"` | keyword | | Optional external URL base for value lookup |
| updater | String | `"tipp"` | keyword | | Fuctional selector field |
| componentType | String | `"TitleInstancePackagePlatform"` | keyword | | Functional selector field |