You can edit the save path of files by editing the config file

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

# Editing Save path
Final path will be savepath/ dir_path/file_format

```  
{
    "config": {
        "main_profile": "main_profile",
        "save_location": "/root/ofscraper/Data",
        "file_size_limit": "",
        "dir_format": "{model_username}/{responsetype}/{mediatype}",
        "file_format": "{filename}.{ext}",
        "textlength": "0",
        "date": "{configpath}/{profile}/.data/{username}_{model_id}",
        "metadata": "{configpath}/{profile}/.data/{username}_{model_id}"
    }
}
```
Each file will be saved to 
```/root/Data/ofscraper/{model_username}/{responsetype}/{mediatype}/{filename}.{ext}```

where the {} values will be replaced with the placeholders described below



## save_path
This is the root of all saved files

## dir_path
relative path within save_path to save files
```
{date}=The post's creation date, see date section for formatting
open issue if you need help

{responsetype}=Posts,Messages,Paid,etc

{mediatype}=Images,Audios,Videos

{value}=Value of the content. Paid or Free.

{model_id}= unique id number for model

{first_letter}= first letter of model's username

{sitename} = Onlyfans

{model_username} = The model's username
```

## Filename
The filename part of saved file

```
{site_name} = Onlyfans

{first_letter} = first letter of model's username

{post_id} = The posts' ID.

{media_id} = The media's ID.

{model_username} = The model's username.

{responsetype} = Posts,Messages,Paid,etc

{media_type} = Images,Audios,Videos,etc

{filename} = The media's filename.

{value} = Value of the content. Paid or Free.

{text} = The media's text. This can be a dangerous option, we will try to limit the length of any filename to general OS limits.
However this may not work in which cause files will fail to save. It might be a good idea to set the textlength field


{date} = The post's creation date.
{model_id}= unique id number for model


{ext} = The media's file extension.
```


## date (optional)
formatting is based on arrow formatting

see https://arrow.readthedocs.io/en/latest/guide.html#supported-tokens

brackets are typically not used

open issue in repo if you need help

## textlength
Max length for text field

0 is full string



