  Subcommand command — OF- Scraper 2.5 documentation       

Subcommand command[¶](#subcommand-command "Permalink to this heading")
======================================================================

Welcome to OF- Scraper’s documentation![¶](#welcome-to-of-scraper-s-documentation "Permalink to this heading")
--------------------------------------------------------------------------------------------------------------

usage: OF\-Scraper \[\-v\] \[\-l {OFF,STATS,LOW,NORMAL,DEBUG}\] \[\-dc {OFF,STATS,LOW,NORMAL,DEBUG}\]
                  \[\-p {PROMPT,STATS,LOW,NORMAL,DEBUG}\] \[\-cg CONFIG\] \[\-au AUTH\] \[\-h\] \[\-u USERNAME\]
                  \[\-eu EXCLUDED\_USERNAME\] \[\-d DAEMON\] \[\-g\] \[\-e\] \[\-o POSTS\] \[\-c\] \[\-a {like,unlike}\] \[\-sk\] \[\-ft FILTER\]
                  \[\-sp\] \[\-nc\] \[\-at {paid,free}\] \[\-rw {active,disabled}\] \[\-ss {active,expired}\] \[\-be BEFORE\] \[\-af AFTER\]
                  \[\-st {Name,Subscribed,Expiring,Price}\] \[\-ds\] \[\-uf\]
                  {post\_check,msg\_check,paid\_check,story\_check,manual} ...

### Positional Arguments[¶](#positional-arguments "Permalink to this heading")

command

Possible choices: post\_check, msg\_check, paid\_check, story\_check, manual

commands

### General[¶](#general "Permalink to this heading")

General Args

\-v, --version

show program’s version number and exit

Default: “2.4.5+main.8f998cd”

### Logging[¶](#logging "Permalink to this heading")

Arguments for output controls

\-l, --log

Possible choices: OFF, STATS, LOW, NORMAL, DEBUG

set log file level

Default: OFF

\-dc, --discord

Possible choices: OFF, STATS, LOW, NORMAL, DEBUG

set discord log level

Default: OFF

\-p, --output

Possible choices: PROMPT, STATS, LOW, NORMAL, DEBUG

set console output log level

Default: NORMAL

\-cg, --config

Change location of config folder/file

\-au, --auth

Change location of auth file

### scraper[¶](#scraper "Permalink to this heading")

General Arguments for scraper

\-u, --username

select which username to process (name,name2) Set to ALL for all users

\-eu, --excluded-username

select which usernames to exclude (name,name2) This has preference over –username

\-d, --daemon

run script in the background Set value to minimum minutes between script runs Overdue runs will run as soon as previous run finishes

\-g, --original

don’t trunicate long paths

Default: False

### Post[¶](#post "Permalink to this heading")

What type of post to scrape

\-e, --dupe

Bypass the dupe check and redownload all files

Default: False

\-o, --posts

Download content from a model

Default: \[\]

\-c, --letter-count

intrepret config ‘textlength’ as max length by letter

Default: False

\-a, --action

Possible choices: like, unlike

perform like or unlike action on each post

\-sk, --skip-timed

skip promotional or tempory post

\-ft, --filter

Filter post by provide regex Note if you include any uppercase characters the search will be case-sensitive

Default: “.\*”

\-sp, --scrape-paid

scrape the entire paid page for content. This can take a very long time

Default: False

\-nc, --no-cache

disable cache

Default: False

### filters[¶](#filters "Permalink to this heading")

Filters out usernames based on selected parameters

\-at, --account-type

Possible choices: paid, free

Filter Free or paid accounts paid and free correspond to your original price, and not the renewal price

\-rw, --renewal

Possible choices: active, disabled

Filter by whether renewal is on or off for account

\-ss, --sub-status

Possible choices: active, expired

Filter by whether or not your subscription has expired or not

\-be, --before

Process post at or before the given date general synax is Month/Day/Year Works for like,unlike, and downloading posts

\-af, --after

Process post at or after the given date Month/Day/Year nWorks for like,unlike, and downloading posts

### sort[¶](#sort "Permalink to this heading")

Options on how to sort list

\-st, --sort

Possible choices: Name, Subscribed, Expiring, Price

What to sort the model list by

Default: Name

\-ds, --desc

Sort the model list in descending order

Default: False

### Advanced[¶](#advanced "Permalink to this heading")

Advanced Args

\-uf, --users-first

Scrape all users first rather then one at a time. This only effects downloading posts

Default: False

### Sub-commands[¶](#Sub-commands "Permalink to this heading")

#### post\_check[¶](#post_check "Permalink to this heading")

Check if data from a post Cache lasts for 24 hours

OF\-Scraper post\_check \[\-h\] \[\-v\] \[\-l {OFF,STATS,LOW,NORMAL,DEBUG}\] \[\-dc {OFF,STATS,LOW,NORMAL,DEBUG}\]
                      \[\-p {PROMPT,STATS,LOW,NORMAL,DEBUG}\] \[\-cg CONFIG\] \[\-au AUTH\] \[\-u URL\] \[\-f FILE\] \[\-fo\]

##### Named Arguments[¶](#named-arguments "Permalink to this heading")

\-u, --url

Check if media is in library via url

\-f, --file

Check if media is in library via file

\-fo, --force

force retrival of new posts info from API

Default: False

##### General[¶](#general_repeat1 "Permalink to this heading")

General Args

\-v, --version

show program’s version number and exit

Default: “2.4.5+main.8f998cd”

##### Logging[¶](#logging_repeat1 "Permalink to this heading")

Arguments for output controls

\-l, --log

Possible choices: OFF, STATS, LOW, NORMAL, DEBUG

set log file level

Default: OFF

\-dc, --discord

Possible choices: OFF, STATS, LOW, NORMAL, DEBUG

set discord log level

Default: OFF

\-p, --output

Possible choices: PROMPT, STATS, LOW, NORMAL, DEBUG

set console output log level

Default: NORMAL

\-cg, --config

Change location of config folder/file

\-au, --auth

Change location of auth file

#### msg\_check[¶](#msg_check "Permalink to this heading")

Parse a user’s messages and view status of missing media Cache lasts for 24 hours

OF\-Scraper msg\_check \[\-h\] \[\-v\] \[\-l {OFF,STATS,LOW,NORMAL,DEBUG}\] \[\-dc {OFF,STATS,LOW,NORMAL,DEBUG}\]
                     \[\-p {PROMPT,STATS,LOW,NORMAL,DEBUG}\] \[\-cg CONFIG\] \[\-au AUTH\] \[\-fo\] \[\-f FILE\] \[\-u URL\]
                     \[\-un USERNAME\]

##### Named Arguments[¶](#named-arguments_repeat1 "Permalink to this heading")

\-fo, --force

force retrival of new posts info from API

Default: False

\-f, --file

Check if media is in library via file

\-u, --url

link to conversation

\-un, --username

link to conversation

##### General[¶](#general_repeat2 "Permalink to this heading")

General Args

\-v, --version

show program’s version number and exit

Default: “2.4.5+main.8f998cd”

##### Logging[¶](#logging_repeat2 "Permalink to this heading")

Arguments for output controls

\-l, --log

Possible choices: OFF, STATS, LOW, NORMAL, DEBUG

set log file level

Default: OFF

\-dc, --discord

Possible choices: OFF, STATS, LOW, NORMAL, DEBUG

set discord log level

Default: OFF

\-p, --output

Possible choices: PROMPT, STATS, LOW, NORMAL, DEBUG

set console output log level

Default: NORMAL

\-cg, --config

Change location of config folder/file

\-au, --auth

Change location of auth file

#### paid\_check[¶](#paid_check "Permalink to this heading")

Parse Purchases sent from a user Cache last for 24 hours

OF\-Scraper paid\_check \[\-h\] \[\-v\] \[\-l {OFF,STATS,LOW,NORMAL,DEBUG}\] \[\-dc {OFF,STATS,LOW,NORMAL,DEBUG}\]
                      \[\-p {PROMPT,STATS,LOW,NORMAL,DEBUG}\] \[\-cg CONFIG\] \[\-au AUTH\] \[\-fo\] \[\-f FILE\] \[\-us USERNAME\]

##### Named Arguments[¶](#named-arguments_repeat2 "Permalink to this heading")

\-fo, --force

force retrival of new posts info from API

Default: False

\-f, --file

Check if media is in library via file

\-us, --username

link to conversation

##### General[¶](#general_repeat3 "Permalink to this heading")

General Args

\-v, --version

show program’s version number and exit

Default: “2.4.5+main.8f998cd”

##### Logging[¶](#logging_repeat3 "Permalink to this heading")

Arguments for output controls

\-l, --log

Possible choices: OFF, STATS, LOW, NORMAL, DEBUG

set log file level

Default: OFF

\-dc, --discord

Possible choices: OFF, STATS, LOW, NORMAL, DEBUG

set discord log level

Default: OFF

\-p, --output

Possible choices: PROMPT, STATS, LOW, NORMAL, DEBUG

set console output log level

Default: NORMAL

\-cg, --config

Change location of config folder/file

\-au, --auth

Change location of auth file

#### story\_check[¶](#story_check "Permalink to this heading")

Parse Stories/Highlights sent from a user Cache last for 24 hours

OF\-Scraper story\_check \[\-h\] \[\-v\] \[\-l {OFF,STATS,LOW,NORMAL,DEBUG}\] \[\-dc {OFF,STATS,LOW,NORMAL,DEBUG}\]
                       \[\-p {PROMPT,STATS,LOW,NORMAL,DEBUG}\] \[\-cg CONFIG\] \[\-au AUTH\] \[\-fo\] \[\-f FILE\] \[\-us USERNAME\]

##### Named Arguments[¶](#named-arguments_repeat3 "Permalink to this heading")

\-fo, --force

force retrival of new posts info from API

Default: False

\-f, --file

Check if media is in library via file

\-us, --username

link to conversation

##### General[¶](#general_repeat4 "Permalink to this heading")

General Args

\-v, --version

show program’s version number and exit

Default: “2.4.5+main.8f998cd”

##### Logging[¶](#logging_repeat4 "Permalink to this heading")

Arguments for output controls

\-l, --log

Possible choices: OFF, STATS, LOW, NORMAL, DEBUG

set log file level

Default: OFF

\-dc, --discord

Possible choices: OFF, STATS, LOW, NORMAL, DEBUG

set discord log level

Default: OFF

\-p, --output

Possible choices: PROMPT, STATS, LOW, NORMAL, DEBUG

set console output log level

Default: NORMAL

\-cg, --config

Change location of config folder/file

\-au, --auth

Change location of auth file

#### manual[¶](#manual "Permalink to this heading")

Manually download content via url or ID

OF\-Scraper manual \[\-h\] \[\-v\] \[\-l {OFF,STATS,LOW,NORMAL,DEBUG}\] \[\-dc {OFF,STATS,LOW,NORMAL,DEBUG}\]
                  \[\-p {PROMPT,STATS,LOW,NORMAL,DEBUG}\] \[\-cg CONFIG\] \[\-au AUTH\] \[\-f FILE\] \[\-us URL\]

##### Named Arguments[¶](#named-arguments_repeat4 "Permalink to this heading")

\-f, --file

Pass links/IDs to download via file

\-us, --url

pass links to download via url

##### General[¶](#general_repeat5 "Permalink to this heading")

General Args

\-v, --version

show program’s version number and exit

Default: “2.4.5+main.8f998cd”

##### Logging[¶](#logging_repeat5 "Permalink to this heading")

Arguments for output controls

\-l, --log

Possible choices: OFF, STATS, LOW, NORMAL, DEBUG

set log file level

Default: OFF

\-dc, --discord

Possible choices: OFF, STATS, LOW, NORMAL, DEBUG

set discord log level

Default: OFF

\-p, --output

Possible choices: PROMPT, STATS, LOW, NORMAL, DEBUG

set console output log level

Default: NORMAL

\-cg, --config

Change location of config folder/file

\-au, --auth

Change location of auth file


 