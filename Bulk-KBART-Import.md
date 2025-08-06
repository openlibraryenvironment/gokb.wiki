For the purpose of managing the import of KBART files for multiple packages at once, the bulk import API defines a JSON format that saves the necessary information for creating the packages and fetching the corresponding KBART files via http.

# Format
The idea is to provide a config which is able to bundle multiple collections of packages defined by common characteristics, for example eBook and Journal packages. The properties on the collection level will be overridden by the same info in a specific package.

```
{
  "collections": [
    {
      "collection_name": "journal_collections",
      "scope": "",
      "content_type": "",
      "breakable": "",
      "consistent": "",
      "fixed": "",
      "package_id_namespace": "test_pkg_ns",
      "title_id_namespace": "",
      "package_source": "platformX",
      "package_provider": "",
      "package_nominal_plattform": "",
      "package_curatory_group": "Test CG",
      "global": "Consortium",
      "global_note": "Test CG",
      "package_list": [
      {
        "package_name": "Test Package Bulk One: 2023",
        "package_uuid": "d43949d8-10c7-4317-b6b2-d7c628aa44b6",
        "package_id_namespace": "test_pkg_ns",
        "package_id": "2481",
        "package_source": "platformX",
        "package_provider": <GOKb Provider UUID>,
        "package_nominal_plattform": <GOKb Provider UUID>,
        "package_curatory_group": "importing_group",
        "package_titlelist": "https://kbart-platform.test/kbart",
        "scope": "Front File",
        "content_type": "Journal",
        "breakable": false,
        "consistent": false,
        "fixed": false,
        "global": "",
        "global_note": "",
        "title_id_namespace": "",
        "package_created_date": "",
        "package_changed_date": ""
        }
      ]
    }
  ]
}
```