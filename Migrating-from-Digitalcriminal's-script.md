# Setting metadata path

You can change the default metadata or where the script looks for database files in config.json

Using your old metadata files from DigitalCriminals script allows for them to be used for dupe check right away
additional new files will be appended to the files 

# Config File Location

## Windows

Not a daily windows user, but it should be

```
C:/Users/username/.config/ofscraper/config.json
```
## Linux
```
/home/username/.config/ofscraper/config.json
```
or 

```
/root/.config/ofscaper/config.json
```
where username is your login name

# Changing metadata location
Edit the metadata section in the config.json

You can use these placeholders
```
{sitename} = Onlyfans

{first_letter} = first letter of model's username

{model_username} = The model's username.

{model_id}= unique id number for model
{configpath}= parent dir of config.json
{profile} = current profile 
{save_location} = returns the parsed path from 'save_location' option

```

# Example 

Lets say you have this common setup for storing metadata /Onlyfans/Modelx/Metadata where ModelX can be replaced with any username

This is a config that could be used in this case
Pay attention to the save_location and metadata arguments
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
'''


  