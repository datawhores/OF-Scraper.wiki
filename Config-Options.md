


# Example Config

```
{
    "config": {
        "main_profile": "main_profile",
        "save_location": "/Onlyfans",
        "file_size_limit": 0,
        "dir_format": "{model_username}/{responsetype}/{mediatype}/",
        "file_format": "{filename}.{ext}",
        "textlength": 0,
        "date": "MM-DD-YYYY",
        "metadata": "{save_location}/Metadata",
        "filter": [
            "Images",
            "Audios",
            "Videos"
        ],
        "mp4decrypt": "/root/ofscraper/bin/mp4decrypt",
        "ffmpeg":"/root/ofscraper/bin/ffmpeg",
        "discord": "",
        "responsetype": {
            "timeline": "posts",
            "message": "messages",
            "archived": "archived",
            "paid": "messages",
            "stories": "stories",
            "highlights": "stories",
            "profile": "profile",
            "pinned": "posts"
        }
    }
}

```

## main_profile

In most cases their is no need to changes this

Profiles are separated by directories in the config location.
The value here is based on the name of the directory.

Each directory can correspond to a different auth file. 

Note: each profile will share the same config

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
### Migrating
for more details about switching from DigitialCriminal's script

https://github.com/excludedBittern8/ofscraper/wiki/Migrating-from-DC-script

You will basically need to change this setting to map to your old metadata locations

# mp4decrypt

decryption is required for certain content
use this to set the path mp4decrypt for you system

This is not installed with pip and must be retrieved desperately
https://github.com/datawhores/ofscraper/tree/main/bin
or 
https://www.bento4.com/downloads/

you only need mp4decrypt or mp4decrypt.exe other files can be deleted

# textlength

Restricts the length of text placeholder to the number of words `0` represents unlimited text

to restrict by letter count pass  `--letter-count` argument


## responsetype
This feature allows you to use the responsetype placeholder to group downloads, but to go further and group multiple types of downloads in the same folder. Or remap downloads into a different folder based on responsetype. 

For example you could group all stories and highlights, or put purchased and messages into a folder called 'Premium'.
Another option would be to put timeline post into a folder called posts.

The first value is the type of response it mapping too, you should not change this value. The second value is what value responsetype should remap to 

### Example
```
"timeline": "posts",
"message": "premium",
"archived": "archived",
"paid": "premium",
"stories": "stories",
"highlights": "stories",
 "profile": "profile"
```

```
dir_format": "{model_username}/{responsetype}/{mediatype}/"
```

```
timeline -> maps to posts -> files save to "{model_username}/Posts/{mediatype}/"
messages -> maps to premium -> files save to "{model_username}/Premium/{mediatype}/"
archived -> maps to archived -> files save to "{model_username}/Archived/{mediatype}/"
paid -> maps to premium -> files save to "{model_username}/Premium/{mediatype}/"
stories -> maps to stories -> files save to "{model_username}/Stories/{mediatype}/"
highlight -> maps to stories  -> files save to "{model_username}/Stories/{mediatype}/"
profile -> maps to archived  -> files save to "{model_username}/Profile/{mediatype}/"
```




# discord
```
Push updates to discord using webhooks
for setup see

https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks

You need to add the url, and pass the --discord argument when running the script
```

# Config settings for save locations

More details about these settings can be seen here

https://github.com/excludedBittern8/ofscraper/wiki/Customizing-save-path

