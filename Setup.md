# Requirements
* Python 2.7
* [mellort / bboe's Python Reddit API Wrapper (PRAW)](http://pypi.python.org/pypi/praw)
* [SQLAlchemy](http://pypi.python.org/pypi/SQLAlchemy) and a Python database driver:
  * [Psycopg for PostgreSQL](http://wiki.postgresql.org/wiki/Psycopg)
  * [MySQL-python for MySQL](http://pypi.python.org/pypi/MySQL-python/1.2.3)
* [PyYAML](https://pypi.python.org/pypi/PyYAML)

## Regex library

There are two options for the regex library, which you should select between depending on your situation:

### If you trust everyone that will be writing conditions for your bot

If you are confident that everyone that will be editing your bot's configuration will not maliciously (or incompetently) write regex to perform a [regular expression denial of service (ReDoS) attack](http://en.wikipedia.org/wiki/ReDoS) on it (which will stop it from functioning), perform the following steps:

1. Change the `import re2 as re` line at the top of automoderator.py to `import re`
2. Delete the `re.set_fallback_notification(re.FALLBACK_EXCEPTION)` line in the `main()` function at the bottom of automoderator.py
3. Delete the section inside the `process_messages()` function that accepts subreddit invitations. Specifically, you must delete at least the line `r.accept_moderator_invite(subreddit)`, though deleting that full section is best if you know what you're doing. **If you do not do this but performed step #1, anyone could add your bot as a moderator and ReDoS it.**

### If your bot could be added to random subreddits

If random, untrusted people may be adding and configuring your bot (as is the case with the main instance of AutoModerator), you need to use [the RE2 library](http://code.google.com/p/re2/), which is not vulnerable to catastrophic backtracking (at the cost of [some minor functionality losses](http://code.google.com/p/re2/wiki/Syntax)).

To set up RE2: Follow [the installation instructions on pyre2's github](https://github.com/axiak/pyre2#installation). **Do not install pyre2 by using pip or from PyPI, the version there is broken and will not work. You must install from github.**

# Setup

1. Copy automoderator.cfg.example to automoderator.cfg and edit values to match your desired database type, database login info, and reddit login info, as well as customizing any other values (descriptions are available in the file).
2. Create the database (ensure it is using UTF-8 encoding) with the name specified in the cfg file, then have SQLAlchemy create your database tables for you by opening a Python interpreter session and running `from models import *` followed by `Base.metadata.create_all(engine)`.
3. Follow the instructions in [[Initial wiki setup]] to add your bot to any sureddits and set up wiki pages for its configuration (using wiki pages named whatever you configured in the cfg file instead of "automoderator" - the default is your bot's username). **If you are using the "trusted" regex setup described above, you will have to log in as your bot and accept the moderator invites, since it will no longer auto-accept them**.
3. Run automoderator.py - it runs in an infinite loop and will check the subreddits as often as it is able (based on the reddit API limits). It does not output much information by default, so if you want more output at first, edit automoderator.cfg and change the logging level from `INFO` to `DEBUG`. If you want to stop the bot, it is best to wait until it outputs the `Sleeping` line and Ctrl-C at that point.
4. Set up a cronjob to run maintenance.py periodically - this updates some data related to the subreddits and removes older entries from the log table. Running once a day or so should be sufficient.