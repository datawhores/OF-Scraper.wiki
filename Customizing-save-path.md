You can edit the save path of files by editing the config file

# Config File Location

## Windows

Not a daily windows user, but it should be
'C:/Users/username/.config/ofscraper/config.json'

## Linux
'/home/username/.config/ofscraper/config.json'
or 
'/root/.config/ofscaper/config.json'

where username is your login name

# Editing Save path
Final path will be savepath/ dir_path/file_format

```  
"config": {
        "main_profile": "main_profile",
        "save_location": "/root/Data/ofscraper",
        "file_size_limit": "",
        "dir_format": "{model_name}/{responsetype}/{mediatype}/",
        "file_format": "{filename}.{ext}",
        "textLength": 0
    }
}
```
Each file will be saved to 
```/root/Data/ofscraper/{model_name}/{responsetype}/{mediatype}/{filename}.{ext}```

where the {} values will be replaced with the placeholders described below



## save_path
This is the root of all saved files

## dir_path
relative path within save_path to save files
```
{date}=date string
open issue if you need help
{responsetype}=Posts,Messages,Paid,etc
{mediatype}=Images,Audios,Videos
{value}=free,paid
{model_id}= unique id number for model
```

## date (optional)
formatting is based on arrow formatting

see https://arrow.readthedocs.io/en/latest/guide.html#supported-tokens

brackets are typically not used

open issue in repo if you need help



