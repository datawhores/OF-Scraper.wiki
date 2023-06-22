
<!DOCTYPE html>

<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" /><meta name="generator" content="Docutils 0.19: https://docutils.sourceforge.io/" />

    <title>Subcommand command &#8212; OF- Scraper 2.5 documentation</title>
    <link rel="stylesheet" type="text/css" href="_static/pygments.css" />
    <link rel="stylesheet" type="text/css" href="_static/alabaster.css" />
    <script data-url_root="./" id="documentation_options" src="_static/documentation_options.js"></script>
    <script src="_static/jquery.js"></script>
    <script src="_static/underscore.js"></script>
    <script src="_static/_sphinx_javascript_frameworks_compat.js"></script>
    <script src="_static/doctools.js"></script>
    <script src="_static/sphinx_highlight.js"></script>
    <link rel="index" title="Index" href="genindex.html" />
    <link rel="search" title="Search" href="search.html" />
    <link rel="prev" title="ainFancytool command" href="cmd_main.html" />
   
  <link rel="stylesheet" href="_static/custom.css" type="text/css" />
  
  
  <meta name="viewport" content="width=device-width, initial-scale=0.9, maximum-scale=0.9" />

  </head><body>
  

    <div class="document">
      <div class="documentwrapper">
        <div class="bodywrapper">
          

          <div class="body" role="main">
            
  <section id="subcommand-command">
<h1>Subcommand command<a class="headerlink" href="#subcommand-command" title="Permalink to this heading">¶</a></h1>
<section id="welcome-to-of-scraper-s-documentation">
<h2>Welcome to OF- Scraper’s documentation!<a class="headerlink" href="#welcome-to-of-scraper-s-documentation" title="Permalink to this heading">¶</a></h2>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">usage</span><span class="p">:</span> <span class="n">OF</span><span class="o">-</span><span class="n">Scraper</span> <span class="p">[</span><span class="o">-</span><span class="n">v</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">l</span> <span class="p">{</span><span class="n">OFF</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">dc</span> <span class="p">{</span><span class="n">OFF</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span>
                  <span class="p">[</span><span class="o">-</span><span class="n">p</span> <span class="p">{</span><span class="n">PROMPT</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">cg</span> <span class="n">CONFIG</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">au</span> <span class="n">AUTH</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">h</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">u</span> <span class="n">USERNAME</span><span class="p">]</span>
                  <span class="p">[</span><span class="o">-</span><span class="n">eu</span> <span class="n">EXCLUDED_USERNAME</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">d</span> <span class="n">DAEMON</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">g</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">e</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">o</span> <span class="n">POSTS</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">c</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">a</span> <span class="p">{</span><span class="n">like</span><span class="p">,</span><span class="n">unlike</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">sk</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">ft</span> <span class="n">FILTER</span><span class="p">]</span>
                  <span class="p">[</span><span class="o">-</span><span class="n">sp</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">nc</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">at</span> <span class="p">{</span><span class="n">paid</span><span class="p">,</span><span class="n">free</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">rw</span> <span class="p">{</span><span class="n">active</span><span class="p">,</span><span class="n">disabled</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">ss</span> <span class="p">{</span><span class="n">active</span><span class="p">,</span><span class="n">expired</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">be</span> <span class="n">BEFORE</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">af</span> <span class="n">AFTER</span><span class="p">]</span>
                  <span class="p">[</span><span class="o">-</span><span class="n">st</span> <span class="p">{</span><span class="n">Name</span><span class="p">,</span><span class="n">Subscribed</span><span class="p">,</span><span class="n">Expiring</span><span class="p">,</span><span class="n">Price</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">ds</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">uf</span><span class="p">]</span>
                  <span class="p">{</span><span class="n">post_check</span><span class="p">,</span><span class="n">msg_check</span><span class="p">,</span><span class="n">paid_check</span><span class="p">,</span><span class="n">story_check</span><span class="p">,</span><span class="n">manual</span><span class="p">}</span> <span class="o">...</span>
</pre></div>
</div>
<section id="positional-arguments">
<h3>Positional Arguments<a class="headerlink" href="#positional-arguments" title="Permalink to this heading">¶</a></h3>
<dl class="option-list">
<dt><kbd>command</kbd></dt>
<dd><p>Possible choices: post_check, msg_check, paid_check, story_check, manual</p>
<p>commands</p>
</dd>
</dl>
</section>
<section id="general">
<h3>General<a class="headerlink" href="#general" title="Permalink to this heading">¶</a></h3>
<p>General Args</p>
<dl class="option-list">
<dt><kbd>-v, --version</kbd></dt>
<dd><p>show program’s version number and exit</p>
<p>Default: “2.4.5+main.8f998cd”</p>
</dd>
</dl>
</section>
<section id="logging">
<h3>Logging<a class="headerlink" href="#logging" title="Permalink to this heading">¶</a></h3>
<p>Arguments for output controls</p>
<dl class="option-list">
<dt><kbd>-l, --log</kbd></dt>
<dd><p>Possible choices: OFF, STATS, LOW, NORMAL, DEBUG</p>
<p>set log file level</p>
<p>Default: OFF</p>
</dd>
<dt><kbd>-dc, --discord</kbd></dt>
<dd><p>Possible choices: OFF, STATS, LOW, NORMAL, DEBUG</p>
<p>set discord log level</p>
<p>Default: OFF</p>
</dd>
<dt><kbd>-p, --output</kbd></dt>
<dd><p>Possible choices: PROMPT, STATS, LOW, NORMAL, DEBUG</p>
<p>set console output log level</p>
<p>Default: NORMAL</p>
</dd>
<dt><kbd>-cg, --config</kbd></dt>
<dd><p>Change location of config folder/file</p>
</dd>
<dt><kbd>-au, --auth</kbd></dt>
<dd><p>Change location of auth file</p>
</dd>
</dl>
</section>
<section id="scraper">
<h3>scraper<a class="headerlink" href="#scraper" title="Permalink to this heading">¶</a></h3>
<p>General Arguments for scraper</p>
<dl class="option-list">
<dt><kbd>-u, --username</kbd></dt>
<dd><p>select which username to process (name,name2)
Set to ALL for all users</p>
</dd>
<dt><kbd>-eu, --excluded-username</kbd></dt>
<dd><p>select which usernames to exclude  (name,name2)
This has preference over –username</p>
</dd>
<dt><kbd>-d, --daemon</kbd></dt>
<dd><p>run script in the background
Set value to minimum minutes between script runs
Overdue runs will run as soon as previous run finishes</p>
</dd>
<dt><kbd>-g, --original</kbd></dt>
<dd><p>don’t trunicate long paths</p>
<p>Default: False</p>
</dd>
</dl>
</section>
<section id="post">
<h3>Post<a class="headerlink" href="#post" title="Permalink to this heading">¶</a></h3>
<p>What type of post to scrape</p>
<dl class="option-list">
<dt><kbd>-e, --dupe</kbd></dt>
<dd><p>Bypass the dupe check and redownload all files</p>
<p>Default: False</p>
</dd>
<dt><kbd>-o, --posts</kbd></dt>
<dd><p>Download content from a model</p>
<p>Default: []</p>
</dd>
<dt><kbd>-c, --letter-count</kbd></dt>
<dd><p>intrepret config ‘textlength’ as max length by letter</p>
<p>Default: False</p>
</dd>
<dt><kbd>-a, --action</kbd></dt>
<dd><p>Possible choices: like, unlike</p>
<p>perform like or unlike action on each post</p>
</dd>
<dt><kbd>-sk, --skip-timed</kbd></dt>
<dd><p>skip promotional or tempory post</p>
</dd>
<dt><kbd>-ft, --filter</kbd></dt>
<dd><p>Filter post by provide regex
Note if you include any uppercase characters the search will be case-sensitive</p>
<p>Default: “.*”</p>
</dd>
<dt><kbd>-sp, --scrape-paid</kbd></dt>
<dd><p>scrape the entire paid page for content. This can take a very long time</p>
<p>Default: False</p>
</dd>
<dt><kbd>-nc, --no-cache</kbd></dt>
<dd><p>disable cache</p>
<p>Default: False</p>
</dd>
</dl>
</section>
<section id="filters">
<h3>filters<a class="headerlink" href="#filters" title="Permalink to this heading">¶</a></h3>
<p>Filters out usernames based on selected parameters</p>
<dl class="option-list">
<dt><kbd>-at, --account-type</kbd></dt>
<dd><p>Possible choices: paid, free</p>
<p>Filter Free or paid accounts
paid and free correspond to your original price, and not the renewal price</p>
</dd>
<dt><kbd>-rw, --renewal</kbd></dt>
<dd><p>Possible choices: active, disabled</p>
<p>Filter by whether renewal is on or off for account</p>
</dd>
<dt><kbd>-ss, --sub-status</kbd></dt>
<dd><p>Possible choices: active, expired</p>
<p>Filter by whether or not your subscription has expired or not</p>
</dd>
<dt><kbd>-be, --before</kbd></dt>
<dd><p>Process post at or before the given date general synax is Month/Day/Year
Works for like,unlike, and downloading posts</p>
</dd>
<dt><kbd>-af, --after</kbd></dt>
<dd><p>Process post at or after the given date Month/Day/Year
nWorks for like,unlike, and downloading posts</p>
</dd>
</dl>
</section>
<section id="sort">
<h3>sort<a class="headerlink" href="#sort" title="Permalink to this heading">¶</a></h3>
<p>Options on how to sort list</p>
<dl class="option-list">
<dt><kbd>-st, --sort</kbd></dt>
<dd><p>Possible choices: Name, Subscribed, Expiring, Price</p>
<p>What to sort the model list by</p>
<p>Default: Name</p>
</dd>
<dt><kbd>-ds, --desc</kbd></dt>
<dd><p>Sort the model list in descending order</p>
<p>Default: False</p>
</dd>
</dl>
</section>
<section id="advanced">
<h3>Advanced<a class="headerlink" href="#advanced" title="Permalink to this heading">¶</a></h3>
<p>Advanced Args</p>
<dl class="option-list">
<dt><kbd>-uf, --users-first</kbd></dt>
<dd><p>Scrape all users first rather then one at a time. This only effects downloading posts</p>
<p>Default: False</p>
</dd>
</dl>
</section>
<section id="Sub-commands">
<h3>Sub-commands<a class="headerlink" href="#Sub-commands" title="Permalink to this heading">¶</a></h3>
<section id="post_check">
<h4>post_check<a class="headerlink" href="#post_check" title="Permalink to this heading">¶</a></h4>
<p>Check if data from a post
Cache lasts for 24 hours</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">OF</span><span class="o">-</span><span class="n">Scraper</span> <span class="n">post_check</span> <span class="p">[</span><span class="o">-</span><span class="n">h</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">v</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">l</span> <span class="p">{</span><span class="n">OFF</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">dc</span> <span class="p">{</span><span class="n">OFF</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span>
                      <span class="p">[</span><span class="o">-</span><span class="n">p</span> <span class="p">{</span><span class="n">PROMPT</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">cg</span> <span class="n">CONFIG</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">au</span> <span class="n">AUTH</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">u</span> <span class="n">URL</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">f</span> <span class="n">FILE</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">fo</span><span class="p">]</span>
</pre></div>
</div>
<section id="named-arguments">
<h5>Named Arguments<a class="headerlink" href="#named-arguments" title="Permalink to this heading">¶</a></h5>
<dl class="option-list">
<dt><kbd>-u, --url</kbd></dt>
<dd><p>Check if media is in library via url</p>
</dd>
<dt><kbd>-f, --file</kbd></dt>
<dd><p>Check if media is in library via file</p>
</dd>
<dt><kbd>-fo, --force</kbd></dt>
<dd><p>force retrival of new posts info from API</p>
<p>Default: False</p>
</dd>
</dl>
</section>
<section id="general_repeat1">
<h5>General<a class="headerlink" href="#general_repeat1" title="Permalink to this heading">¶</a></h5>
<p>General Args</p>
<dl class="option-list">
<dt><kbd>-v, --version</kbd></dt>
<dd><p>show program’s version number and exit</p>
<p>Default: “2.4.5+main.8f998cd”</p>
</dd>
</dl>
</section>
<section id="logging_repeat1">
<h5>Logging<a class="headerlink" href="#logging_repeat1" title="Permalink to this heading">¶</a></h5>
<p>Arguments for output controls</p>
<dl class="option-list">
<dt><kbd>-l, --log</kbd></dt>
<dd><p>Possible choices: OFF, STATS, LOW, NORMAL, DEBUG</p>
<p>set log file level</p>
<p>Default: OFF</p>
</dd>
<dt><kbd>-dc, --discord</kbd></dt>
<dd><p>Possible choices: OFF, STATS, LOW, NORMAL, DEBUG</p>
<p>set discord log level</p>
<p>Default: OFF</p>
</dd>
<dt><kbd>-p, --output</kbd></dt>
<dd><p>Possible choices: PROMPT, STATS, LOW, NORMAL, DEBUG</p>
<p>set console output log level</p>
<p>Default: NORMAL</p>
</dd>
<dt><kbd>-cg, --config</kbd></dt>
<dd><p>Change location of config folder/file</p>
</dd>
<dt><kbd>-au, --auth</kbd></dt>
<dd><p>Change location of auth file</p>
</dd>
</dl>
</section>
</section>
<section id="msg_check">
<h4>msg_check<a class="headerlink" href="#msg_check" title="Permalink to this heading">¶</a></h4>
<p>Parse a user’s messages and view status of missing media
Cache lasts for 24 hours</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">OF</span><span class="o">-</span><span class="n">Scraper</span> <span class="n">msg_check</span> <span class="p">[</span><span class="o">-</span><span class="n">h</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">v</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">l</span> <span class="p">{</span><span class="n">OFF</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">dc</span> <span class="p">{</span><span class="n">OFF</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span>
                     <span class="p">[</span><span class="o">-</span><span class="n">p</span> <span class="p">{</span><span class="n">PROMPT</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">cg</span> <span class="n">CONFIG</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">au</span> <span class="n">AUTH</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">fo</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">f</span> <span class="n">FILE</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">u</span> <span class="n">URL</span><span class="p">]</span>
                     <span class="p">[</span><span class="o">-</span><span class="n">un</span> <span class="n">USERNAME</span><span class="p">]</span>
</pre></div>
</div>
<section id="named-arguments_repeat1">
<h5>Named Arguments<a class="headerlink" href="#named-arguments_repeat1" title="Permalink to this heading">¶</a></h5>
<dl class="option-list">
<dt><kbd>-fo, --force</kbd></dt>
<dd><p>force retrival of new posts info from API</p>
<p>Default: False</p>
</dd>
<dt><kbd>-f, --file</kbd></dt>
<dd><p>Check if media is in library via file</p>
</dd>
<dt><kbd>-u, --url</kbd></dt>
<dd><p>link to conversation</p>
</dd>
<dt><kbd>-un, --username</kbd></dt>
<dd><p>link to conversation</p>
</dd>
</dl>
</section>
<section id="general_repeat2">
<h5>General<a class="headerlink" href="#general_repeat2" title="Permalink to this heading">¶</a></h5>
<p>General Args</p>
<dl class="option-list">
<dt><kbd>-v, --version</kbd></dt>
<dd><p>show program’s version number and exit</p>
<p>Default: “2.4.5+main.8f998cd”</p>
</dd>
</dl>
</section>
<section id="logging_repeat2">
<h5>Logging<a class="headerlink" href="#logging_repeat2" title="Permalink to this heading">¶</a></h5>
<p>Arguments for output controls</p>
<dl class="option-list">
<dt><kbd>-l, --log</kbd></dt>
<dd><p>Possible choices: OFF, STATS, LOW, NORMAL, DEBUG</p>
<p>set log file level</p>
<p>Default: OFF</p>
</dd>
<dt><kbd>-dc, --discord</kbd></dt>
<dd><p>Possible choices: OFF, STATS, LOW, NORMAL, DEBUG</p>
<p>set discord log level</p>
<p>Default: OFF</p>
</dd>
<dt><kbd>-p, --output</kbd></dt>
<dd><p>Possible choices: PROMPT, STATS, LOW, NORMAL, DEBUG</p>
<p>set console output log level</p>
<p>Default: NORMAL</p>
</dd>
<dt><kbd>-cg, --config</kbd></dt>
<dd><p>Change location of config folder/file</p>
</dd>
<dt><kbd>-au, --auth</kbd></dt>
<dd><p>Change location of auth file</p>
</dd>
</dl>
</section>
</section>
<section id="paid_check">
<h4>paid_check<a class="headerlink" href="#paid_check" title="Permalink to this heading">¶</a></h4>
<p>Parse Purchases sent from a user
Cache last for 24 hours</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">OF</span><span class="o">-</span><span class="n">Scraper</span> <span class="n">paid_check</span> <span class="p">[</span><span class="o">-</span><span class="n">h</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">v</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">l</span> <span class="p">{</span><span class="n">OFF</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">dc</span> <span class="p">{</span><span class="n">OFF</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span>
                      <span class="p">[</span><span class="o">-</span><span class="n">p</span> <span class="p">{</span><span class="n">PROMPT</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">cg</span> <span class="n">CONFIG</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">au</span> <span class="n">AUTH</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">fo</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">f</span> <span class="n">FILE</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">us</span> <span class="n">USERNAME</span><span class="p">]</span>
</pre></div>
</div>
<section id="named-arguments_repeat2">
<h5>Named Arguments<a class="headerlink" href="#named-arguments_repeat2" title="Permalink to this heading">¶</a></h5>
<dl class="option-list">
<dt><kbd>-fo, --force</kbd></dt>
<dd><p>force retrival of new posts info from API</p>
<p>Default: False</p>
</dd>
<dt><kbd>-f, --file</kbd></dt>
<dd><p>Check if media is in library via file</p>
</dd>
<dt><kbd>-us, --username</kbd></dt>
<dd><p>link to conversation</p>
</dd>
</dl>
</section>
<section id="general_repeat3">
<h5>General<a class="headerlink" href="#general_repeat3" title="Permalink to this heading">¶</a></h5>
<p>General Args</p>
<dl class="option-list">
<dt><kbd>-v, --version</kbd></dt>
<dd><p>show program’s version number and exit</p>
<p>Default: “2.4.5+main.8f998cd”</p>
</dd>
</dl>
</section>
<section id="logging_repeat3">
<h5>Logging<a class="headerlink" href="#logging_repeat3" title="Permalink to this heading">¶</a></h5>
<p>Arguments for output controls</p>
<dl class="option-list">
<dt><kbd>-l, --log</kbd></dt>
<dd><p>Possible choices: OFF, STATS, LOW, NORMAL, DEBUG</p>
<p>set log file level</p>
<p>Default: OFF</p>
</dd>
<dt><kbd>-dc, --discord</kbd></dt>
<dd><p>Possible choices: OFF, STATS, LOW, NORMAL, DEBUG</p>
<p>set discord log level</p>
<p>Default: OFF</p>
</dd>
<dt><kbd>-p, --output</kbd></dt>
<dd><p>Possible choices: PROMPT, STATS, LOW, NORMAL, DEBUG</p>
<p>set console output log level</p>
<p>Default: NORMAL</p>
</dd>
<dt><kbd>-cg, --config</kbd></dt>
<dd><p>Change location of config folder/file</p>
</dd>
<dt><kbd>-au, --auth</kbd></dt>
<dd><p>Change location of auth file</p>
</dd>
</dl>
</section>
</section>
<section id="story_check">
<h4>story_check<a class="headerlink" href="#story_check" title="Permalink to this heading">¶</a></h4>
<p>Parse Stories/Highlights sent from a user
Cache last for 24 hours</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">OF</span><span class="o">-</span><span class="n">Scraper</span> <span class="n">story_check</span> <span class="p">[</span><span class="o">-</span><span class="n">h</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">v</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">l</span> <span class="p">{</span><span class="n">OFF</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">dc</span> <span class="p">{</span><span class="n">OFF</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span>
                       <span class="p">[</span><span class="o">-</span><span class="n">p</span> <span class="p">{</span><span class="n">PROMPT</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">cg</span> <span class="n">CONFIG</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">au</span> <span class="n">AUTH</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">fo</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">f</span> <span class="n">FILE</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">us</span> <span class="n">USERNAME</span><span class="p">]</span>
</pre></div>
</div>
<section id="named-arguments_repeat3">
<h5>Named Arguments<a class="headerlink" href="#named-arguments_repeat3" title="Permalink to this heading">¶</a></h5>
<dl class="option-list">
<dt><kbd>-fo, --force</kbd></dt>
<dd><p>force retrival of new posts info from API</p>
<p>Default: False</p>
</dd>
<dt><kbd>-f, --file</kbd></dt>
<dd><p>Check if media is in library via file</p>
</dd>
<dt><kbd>-us, --username</kbd></dt>
<dd><p>link to conversation</p>
</dd>
</dl>
</section>
<section id="general_repeat4">
<h5>General<a class="headerlink" href="#general_repeat4" title="Permalink to this heading">¶</a></h5>
<p>General Args</p>
<dl class="option-list">
<dt><kbd>-v, --version</kbd></dt>
<dd><p>show program’s version number and exit</p>
<p>Default: “2.4.5+main.8f998cd”</p>
</dd>
</dl>
</section>
<section id="logging_repeat4">
<h5>Logging<a class="headerlink" href="#logging_repeat4" title="Permalink to this heading">¶</a></h5>
<p>Arguments for output controls</p>
<dl class="option-list">
<dt><kbd>-l, --log</kbd></dt>
<dd><p>Possible choices: OFF, STATS, LOW, NORMAL, DEBUG</p>
<p>set log file level</p>
<p>Default: OFF</p>
</dd>
<dt><kbd>-dc, --discord</kbd></dt>
<dd><p>Possible choices: OFF, STATS, LOW, NORMAL, DEBUG</p>
<p>set discord log level</p>
<p>Default: OFF</p>
</dd>
<dt><kbd>-p, --output</kbd></dt>
<dd><p>Possible choices: PROMPT, STATS, LOW, NORMAL, DEBUG</p>
<p>set console output log level</p>
<p>Default: NORMAL</p>
</dd>
<dt><kbd>-cg, --config</kbd></dt>
<dd><p>Change location of config folder/file</p>
</dd>
<dt><kbd>-au, --auth</kbd></dt>
<dd><p>Change location of auth file</p>
</dd>
</dl>
</section>
</section>
<section id="manual">
<h4>manual<a class="headerlink" href="#manual" title="Permalink to this heading">¶</a></h4>
<p>Manually download content via url or ID</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">OF</span><span class="o">-</span><span class="n">Scraper</span> <span class="n">manual</span> <span class="p">[</span><span class="o">-</span><span class="n">h</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">v</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">l</span> <span class="p">{</span><span class="n">OFF</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">dc</span> <span class="p">{</span><span class="n">OFF</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span>
                  <span class="p">[</span><span class="o">-</span><span class="n">p</span> <span class="p">{</span><span class="n">PROMPT</span><span class="p">,</span><span class="n">STATS</span><span class="p">,</span><span class="n">LOW</span><span class="p">,</span><span class="n">NORMAL</span><span class="p">,</span><span class="n">DEBUG</span><span class="p">}]</span> <span class="p">[</span><span class="o">-</span><span class="n">cg</span> <span class="n">CONFIG</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">au</span> <span class="n">AUTH</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">f</span> <span class="n">FILE</span><span class="p">]</span> <span class="p">[</span><span class="o">-</span><span class="n">us</span> <span class="n">URL</span><span class="p">]</span>
</pre></div>
</div>
<section id="named-arguments_repeat4">
<h5>Named Arguments<a class="headerlink" href="#named-arguments_repeat4" title="Permalink to this heading">¶</a></h5>
<dl class="option-list">
<dt><kbd>-f, --file</kbd></dt>
<dd><p>Pass links/IDs to download via file</p>
</dd>
<dt><kbd>-us, --url</kbd></dt>
<dd><p>pass links to download via url</p>
</dd>
</dl>
</section>
<section id="general_repeat5">
<h5>General<a class="headerlink" href="#general_repeat5" title="Permalink to this heading">¶</a></h5>
<p>General Args</p>
<dl class="option-list">
<dt><kbd>-v, --version</kbd></dt>
<dd><p>show program’s version number and exit</p>
<p>Default: “2.4.5+main.8f998cd”</p>
</dd>
</dl>
</section>
<section id="logging_repeat5">
<h5>Logging<a class="headerlink" href="#logging_repeat5" title="Permalink to this heading">¶</a></h5>
<p>Arguments for output controls</p>
<dl class="option-list">
<dt><kbd>-l, --log</kbd></dt>
<dd><p>Possible choices: OFF, STATS, LOW, NORMAL, DEBUG</p>
<p>set log file level</p>
<p>Default: OFF</p>
</dd>
<dt><kbd>-dc, --discord</kbd></dt>
<dd><p>Possible choices: OFF, STATS, LOW, NORMAL, DEBUG</p>
<p>set discord log level</p>
<p>Default: OFF</p>
</dd>
<dt><kbd>-p, --output</kbd></dt>
<dd><p>Possible choices: PROMPT, STATS, LOW, NORMAL, DEBUG</p>
<p>set console output log level</p>
<p>Default: NORMAL</p>
</dd>
<dt><kbd>-cg, --config</kbd></dt>
<dd><p>Change location of config folder/file</p>
</dd>
<dt><kbd>-au, --auth</kbd></dt>
<dd><p>Change location of auth file</p>
</dd>
</dl>
</section>
</section>
</section>
</section>
</section>


          </div>
          
        </div>
      </div>
      <div class="sphinxsidebar" role="navigation" aria-label="main navigation">
        <div class="sphinxsidebarwrapper">
<h1 class="logo"><a href="index.html">OF- Scraper</a></h1>








<h3>Navigation</h3>
<ul class="current">
<li class="toctree-l1 current"><a class="reference internal" href="cmd.html">Command line utilities</a><ul class="current">
<li class="toctree-l2"><a class="reference internal" href="cmd_main.html">ainFancytool command</a></li>
<li class="toctree-l2 current"><a class="current reference internal" href="#">Subcommand command</a></li>
</ul>
</li>
</ul>

<div class="relations">
<h3>Related Topics</h3>
<ul>
  <li><a href="index.html">Documentation overview</a><ul>
  <li><a href="cmd.html">Command line utilities</a><ul>
      <li>Previous: <a href="cmd_main.html" title="previous chapter">ainFancytool command</a></li>
  </ul></li>
  </ul></li>
</ul>
</div>
<div id="searchbox" style="display: none" role="search">
  <h3 id="searchlabel">Quick search</h3>
    <div class="searchformwrapper">
    <form class="search" action="search.html" method="get">
      <input type="text" name="q" aria-labelledby="searchlabel" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false"/>
      <input type="submit" value="Go" />
    </form>
    </div>
</div>
<script>document.getElementById('searchbox').style.display = "block"</script>








        </div>
      </div>
      <div class="clearer"></div>
    </div>
    <div class="footer">
      &copy;2023, datawhores.
      
      |
      Powered by <a href="http://sphinx-doc.org/">Sphinx 5.3.0</a>
      &amp; <a href="https://github.com/bitprophet/alabaster">Alabaster 0.7.13</a>
      
      |
      <a href="_sources/cmd_subcommand.rst.txt"
          rel="nofollow">Page source</a>
    </div>

    

    
  </body>
</html>