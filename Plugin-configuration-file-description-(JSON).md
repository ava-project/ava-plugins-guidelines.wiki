


    {
        // nom du plugin, unique
        "name": {
            "type": String,
            "unique": True,
            "required": True,
            "format": "a->z,-,_,0-9",
        },

        // description
        "description": {
            "type": String,
            "required": True,
        },

        // version du plugin, versioning unique par plugin
        "version": {
            "type": String,
            "unique": True, (one version per plugin),
            "format": "Majeur.Mineur.Build",
            "required": True,
        },

        // username de l'user
        "author": {
            "type": String,
            "required": True,
        }
     }


