GOKb Coreferencing is accessed via the URL

    http://gokb.org/gokb/coreference/index?nspart={namespace}&idpart={identifier}&format={format}

A real life example would be

    http://gokb.org/gokb/coreference/index?nspart=eissn&idpart=1600-0390&format=json

Which returns records like

    {
        requestedNS: "eissn",
        requestedID: "1600-0390",
        gokbIdentifier: "org.gokb.cred.Identifier:14301",
        count: 1,
        records: [
            {
                type: "org.gokb.cred.TitleInstance",
                id: 14302,
                name: "Acta Archaeologica",
                gokbIdentifier: "org.gokb.cred.TitleInstance:14302",
                sameAs: [
                    {
                        namespace: "gokb",
                        identifier: "org.gokb.cred.Identifier:14301"
                    },
                    {
                        namespace: "issn",
                        identifier: "0065-101X"
                    },
                    {
                        namespace: "eissn",
                        identifier: "1600-0390"
                    }
                ]
            }
        ]
    }

Here the response message echos back the identifier request parameters before returning the details held for that identifier. These details include the internal canonical identifier, followed by all the different identifiers [differentiated by namespace] this title is known as to the system. 

The service currently accepts xml or json as formats.

Contributors may use the Integration service to tell GOKb about their local identifiers. This is documented here: [Integration: Telling GOKb about new or corresponding resources and local identifiers](https://github.com/openlibraryenvironment/gokb/wiki/Integration-APIs:-Telling-GOKb-about-new-or-corresponding-resources-and-local-identifiers).
