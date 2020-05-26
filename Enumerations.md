# Enumerations
GOKb exposes many different types as enumerations (enums) via its REST API. This page aims to provide an up-to-date reference for all relevant values.

## All Components
Endpoints: `/orgs`, `/platforms` `/titles`, `/packages`, `/tipps`

`editStatus`
- Approved
- In Progress
- Rejected

`status`
- Current
- Deleted
- Expected
- Retired

`variantNames.locale`
- de
- en
- en_GB
- en_US
- es
- fr
- it
- la
- pt
- ru

`variantNames.variantType`
- Acronym
- Authorized
- Minor Change
- Misspelling
- Nickname

## Organizations
Endpoints: `/orgs`, `/provider`, `/publisher`

`mission`
- Academic
- Commercial
- Community Agency
- Consortium

`role`
- Broker
- Content Provider
- Imprint
- Issuing Body
- Licensee
- Licensor
- Platform Provider
- Publisher
- Vendor

## Packages
Endpoints : `/packages`

`breakable`
- No
- Unknown
- Yes

`constistent`
- No
- Unknown
- Yes

`contentType`
- Book
- Database
- Journal
- Mixed

`fixed`
- No
- Unknown
- Yes

`global`
- Consortium
- Global
- Other
- Regional

`listStatus`
- Checked
- In Progress

`paymentType`
- Complimentary
- Limited Promotion
- Opt Out Promotion
- Paid
- Uncharged
- Unknown

`scope`
- Aggregator
- Back File
- Front File
- Master File

## Platform
Endpoints: `/platforms`

`authentication`
- IP
- Shibboleth
- Unknown
- User Password

`roles`
- Admin
- Host

## Review Request
Endpoints: `/reviews`

`status`
- Closed
- Deleted
- Open	

`stdDesc`
- RR Standard Desc 1

## Source
Endpoints: `/sources`

`dataFormat`
- KBART
- Proprietary

`dataSupplyMethod`
- eMail
- FTP
- HTTP Url
- Other

## Coverage Statements
Endpoints: `/tipps`

`coverageDepth`
- Abstracts
- Fulltext
- Selected Articles

## Title Instances
Endpoints: `/titles`

`continuingSeries`
- No
- Unknown
- Yes

`medium`
- A & I Database
- Audio
- Book
- Database
- Dataset
- Film
- Image
- Journal

`OAStatus`
- Full OA
- Hybrid OA
- No OA
- Unknown

## TIPPs
Endpoints: `/tipps`

`coverageDepth`
- Abstracts
- Fulltext	
- Selected Articles

`delayedOA`
- No
- Unknown
- Yes

`format`
- Digitised
- Electronic
- Print

`hybridOA`
- No
- Unknown
- Yes

`paymentType`
- Complimentary
- Limited Promotion
- OA
- Opt Out Promotion
- Paid
- Uncharged	
- Unknown

`primary`
- No
- Yes

`pureOA`
- No
- Unknown
- Yes
