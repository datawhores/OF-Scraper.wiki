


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


## filter
Controls which kind of content you want to download
```
Options are Images,Audios,Videos case insensitive
```


## file_size_limit

Controls the max file to download

Note: This is in bytes



## metadata
Controls where metadata is saved 

You can use these placeholders
```
{sitename} = Onlyfans

{first_letter} = first letter of model's username

{model_username} = The model's username.

{model_id}= unique id number for model
{configpath}= parent dir of config.json
{profile} = current profile 

```

for more details about switching for DigitialCriminal's script

https://github.com/excludedBittern8/ofscraper/wiki/Migrating-from-DC-script



# Config settings for save locations

More details about these settings can be seen here

https://github.com/excludedBittern8/ofscraper/wiki/Customizing-save-path

