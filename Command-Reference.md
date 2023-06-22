# Subcommand command

<!-- OF- Scraper documentation master file, created by
sphinx-quickstart on Thu Jun 22 09:22:03 2023.
You can adapt this file completely to your liking, but it should at least
contain the root `toctree` directive. -->
## Welcome to OF- Scraper’s documentation!

```default
usage: OF-Scraper [-v] [-l {OFF,STATS,LOW,NORMAL,DEBUG}] [-dc {OFF,STATS,LOW,NORMAL,DEBUG}]
                  [-p {PROMPT,STATS,LOW,NORMAL,DEBUG}] [-cg CONFIG] [-au AUTH] [-h] [-u USERNAME]
                  [-eu EXCLUDED_USERNAME] [-d DAEMON] [-g] [-e] [-o POSTS] [-c] [-a {like,unlike}] [-sk] [-ft FILTER]
                  [-sp] [-nc] [-at {paid,free}] [-rw {active,disabled}] [-ss {active,expired}] [-be BEFORE] [-af AFTER]
                  [-st {Name,Subscribed,Expiring,Price}] [-ds] [-uf]
                  {post_check,msg_check,paid_check,story_check,manual} ...
```

### Positional Arguments

### General

General Args

### Logging

Arguments for output controls

### scraper

General Arguments for scraper

### Post

What type of post to scrape

### filters

Filters out usernames based on selected parameters

### sort

Options on how to sort list

### Advanced

Advanced Args

### Sub-commands

#### post_check

Check if data from a post
Cache lasts for 24 hours

```default
OF-Scraper post_check [-h] [-v] [-l {OFF,STATS,LOW,NORMAL,DEBUG}] [-dc {OFF,STATS,LOW,NORMAL,DEBUG}]
                      [-p {PROMPT,STATS,LOW,NORMAL,DEBUG}] [-cg CONFIG] [-au AUTH] [-u URL] [-f FILE] [-fo]
```

##### Named Arguments

##### General

General Args

##### Logging

Arguments for output controls

#### msg_check

Parse a user’s messages and view status of missing media
Cache lasts for 24 hours

```default
OF-Scraper msg_check [-h] [-v] [-l {OFF,STATS,LOW,NORMAL,DEBUG}] [-dc {OFF,STATS,LOW,NORMAL,DEBUG}]
                     [-p {PROMPT,STATS,LOW,NORMAL,DEBUG}] [-cg CONFIG] [-au AUTH] [-fo] [-f FILE] [-u URL]
                     [-un USERNAME]
```

##### Named Arguments

##### General

General Args

##### Logging

Arguments for output controls

#### paid_check

Parse Purchases sent from a user
Cache last for 24 hours

```default
OF-Scraper paid_check [-h] [-v] [-l {OFF,STATS,LOW,NORMAL,DEBUG}] [-dc {OFF,STATS,LOW,NORMAL,DEBUG}]
                      [-p {PROMPT,STATS,LOW,NORMAL,DEBUG}] [-cg CONFIG] [-au AUTH] [-fo] [-f FILE] [-us USERNAME]
```

##### Named Arguments

##### General

General Args

##### Logging

Arguments for output controls

#### story_check

Parse Stories/Highlights sent from a user
Cache last for 24 hours

```default
OF-Scraper story_check [-h] [-v] [-l {OFF,STATS,LOW,NORMAL,DEBUG}] [-dc {OFF,STATS,LOW,NORMAL,DEBUG}]
                       [-p {PROMPT,STATS,LOW,NORMAL,DEBUG}] [-cg CONFIG] [-au AUTH] [-fo] [-f FILE] [-us USERNAME]
```

##### Named Arguments

##### General

General Args

##### Logging

Arguments for output controls

#### manual

Manually download content via url or ID

```default
OF-Scraper manual [-h] [-v] [-l {OFF,STATS,LOW,NORMAL,DEBUG}] [-dc {OFF,STATS,LOW,NORMAL,DEBUG}]
                  [-p {PROMPT,STATS,LOW,NORMAL,DEBUG}] [-cg CONFIG] [-au AUTH] [-f FILE] [-us URL]
```

##### Named Arguments

##### General

General Args

##### Logging

Arguments for output controls
