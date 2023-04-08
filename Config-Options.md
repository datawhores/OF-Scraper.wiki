


# Example Config

```
{
    "config": {
        "main_profile": "main_profile",
        "save_location": "/root/Data/ofscraper",
        "dir_format": "{model_username}/{responsetype}/{mediatype}/",
        "file_format": "{text}.{ext}",
        "textlength": 20,
        "date": "MM-DD-YYYY",
       "file_size_limit": "",
        "metadata": "{configpath}/{profile}/.data/{username}_{model_id}",
        "filter": ""
    }
}

```

## main_profile

In most cases their is no need to changes this
All your profile settings are store in a folder next to the config file

This controls which folder is used

## save_location
Controls the root location for all downloads

https://github.com/excludedBittern8/ofscraper/wiki/Customizing-save-path


## dir_format
Allows for dynamically generating sub folders inside the save_location based on options

https://github.com/excludedBittern8/ofscraper/wiki/Customizing-save-path


## filename
Allows for dynamically generating a filename 

https://github.com/excludedBittern8/ofscraper/wiki/Customizing-save-path
