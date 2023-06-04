# Change the config folder location
To change the location of the config folder/file pass the following argument

```
ofscraper --config path
```

If using the a file, then the parent folder will be interpreted as the the config folder

config folders hold
1. the config file with the root of the folder
2. cache data with in the individual profile folders
3. profile folders with the root of the folder
4. log folder within the root of the folder

It would be a good idea to change the name of the main_profile argument for each config files if your pointing to the same or similar locations