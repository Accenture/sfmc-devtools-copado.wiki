## Required Permission Sets

### Users

**Default Copado PS:**

- Copado User
- Copado Functions
- Copado Job Engine
- Quality Gates (Read Only)
- Execute Automations

**MCDO PS:**

- Copado Marketing Cloud (_custom_)

### Admins

Please make sure to assign the System Administrator profile and additionally assign the permission sets listed for users.

## Recommended MCDEV config

Please ensure you limit retrievable types to only supported ones to reduce loading times and avoid errors during deployments:

```json
    "metaDataTypes": {
        "documentOnRetrieve": ["accountUser", "automation", "dataExtension", "role"],
        "retrieve": [
            "asset",
            "automation",
            "dataExtract",
            "fileTransfer",
            "importFile",
            "script",
            "query",
            "dataExtension",
            "role"
        ]
    },
```

## Required MCDEV version

We currently expect mcdev@4.1.12. Please ensure you use this version or higher if you plan to interact with your repo manually (outside of Copado).