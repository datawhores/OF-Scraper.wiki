These modes display a image based on the API, and information from the internal databases

![](https://github.com/datawhores/OF-Scraper/blob/0c072a6254d97d0e216e266e37250bd95793bfad/media/dp.png)

# Post Check Mode

This is for checking posts on the main timeline
For this mode you must add the --url or --file argument

``
ofscraper post_check --url url,url,url
``
or 

``
ofscraper post_check --url url --url url
``

``
ofscraper post_check --file file
``

# Getting latest content

For each of these modes information for each model is cached for 24 hours.
add the --force argument to any of the modes to retrive the latest content

```
ofscraper msg_check --url url --force
```
