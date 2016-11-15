Server administrators can add commands to HelpMe by creating Json files in HelpMe commands config folder

**Example**

    {
        "rawCommand": "kick",
        "command": "kick",
        "description": "Kicks a player off a server.",
        "permission": {
            "value": "minecraft.command.kick"
        },
        "usage": {
            "value": {
                "arguments": [
                    {
                        "key": "<player>",
                        "description": {}
                    },
                    {
                        "key": "[reason ...]",
                        "description": {}
                    }
               ]
           }
       },
       "examples": [
           "/kick MonroeTT stop being a jerk"
       ],
       "children": []
    }