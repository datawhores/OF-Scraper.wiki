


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
Instead of mapping the name of responsetype from the labels above. This remaps the value to one given by the user.
In other words, highlights will typically map to highlights by default. With responsetype you can change the mapping to stories, and put it in the same folder as 'stories'

# Migrating
for more details about switching for DigitialCriminal's script

https://github.com/excludedBittern8/ofscraper/wiki/Migrating-from-DC-script



# Config settings for save locations

More details about these settings can be seen here

https://github.com/excludedBittern8/ofscraper/wiki/Customizing-save-path

