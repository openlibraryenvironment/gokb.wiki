# Config Upload
A new bulk importer config can be created/updated by system superusers via the endpoint `/bulkImport`. The [Bulk KBART config](https://github.com/openlibraryenvironment/gokb/wiki/Bulk-KBART-Import) can be either provided directly as part of the payload or linked to externally.

`POST /bulkImport/assertBulkConfig`
```
{
  "code": "<provider-code>",
  "url": "<link to config JSON>",
  "cfg": "<JSON object of KBART bulk config>",
  "frequency": "<Daily|Weekly|Monthly|Quarterly|Yearly>", // value for source field 'frequency' for all packages
  "automatedUpdate": <true|false>, // value for source field 'automaticUpdates' for all packages
  "curatorPolicy": "<Add|Skip|New|Old>",
  "prependProviderName": <true|false>,
  "updateOnly": <true|false>,
  "updateNames": <true|false>
}
```
If a bulk config for the specified `code` already exists, the current config will be overridden (if the user also created the previous config or has superuser status). If no config with the provided code exists, the current user will be set as `owner` of the new config.

# Import Run
The creation and initial KBART import of all contained packages has to be be manually triggered via

`/bulkImport/runBulkUpdate?code=<code>&async=true`

(all imports can be triggered as dry runs only by adding `&dryRun=true`). After the manual run, further automated updating is based on the config values for `frequency` and `active`. This means automated updates could be stopped at a later date for example by posting to `bulkImport/assertBulkConfig` with `"active": false` and then running `/bulkImport/runBulkUpdate?code=<code>&async=true&dryRun=true` to update the package source configs.