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
{date}=date string, see date section for formatting
open issue if you need help
{responsetype}=Posts,Messages,Paid,etc
{mediatype}=Images,Audios,Videos
{value}=free,paid
{model_id}= unique id number for model
{first_letter}= first letter of model name
{site_name} = Onlyfans
```

## Filename
The filename part of saved file

```
{site_name} = Onlyfans

{first_letter} = First letter of the model you're scraping.

{post_id} = The posts' ID.

{media_id} = The media's ID.

{profile_username} = Your account's username.

{model_username} = The model's username.

{api_type} = Posts, Messages, etc.

{media_type} = Images, Videos, etc.

{filename} = The media's filename.

{value} = Value of the content. Paid or Free.

{text} = The media's text.

{date} = The post's creation date.

{ext} = The media's file extension.
```


## date (optional)
formatting is based on arrow formatting

see https://arrow.readthedocs.io/en/latest/guide.html#supported-tokens

brackets are typically not used

open issue in repo if you need help

## length
Max length for text field

0 is full string



