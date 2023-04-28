


# Example Config

```
{
    "config": {
        "main_profile": "main_profile",
        "save_location": "/root/Data/ofscraper",
        "file_size_limit": 0,
        "dir_format": "{model_username}/{responsetype}/{mediatype}/",
        "file_format": "{post_id}.{ext}",
        "textlength": 0,
        "date": "MM-DD-YYYY",
        "metadata": "{configpath}/{profile}/.data/{model_username}_{model_id}",
        "filter": [
            "Images",
            "Audios",
            "Videos"
        ],
        "responsetype": {
            "post": "posts",
            "message": "messages",
            "archived": "archived",
            "paid": "paid",
            "stories": "stories",
            "highlights": "highlights",
            "profile": "profile"
        }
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


## responsetype
```
hightlights
timeline
archived
stories
messages
purchased
pinned
```
This feature allows you to use the responsetype placeholder to group downloads, but to go further and group multiple types of downloads in the same folder. Or remap downloads into a different folder based on responsetype. 

For example you could group all stories and highlights, or put purchased and messages into a folder called 'Premium'

The first value is the type of response it mapping too, you should not change this value. The second value is what value responsetype should remap to 

# Migrating
for more details about switching for DigitialCriminal's script

https://github.com/excludedBittern8/ofscraper/wiki/Migrating-from-DC-script



# Config settings for save locations

More details about these settings can be seen here

https://github.com/excludedBittern8/ofscraper/wiki/Customizing-save-path

