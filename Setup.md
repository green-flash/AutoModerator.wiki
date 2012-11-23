# Requirements
* [mellort / bboe's Python Reddit API Wrapper (PRAW)](http://pypi.python.org/pypi/praw)
* [SQLAlchemy](http://pypi.python.org/pypi/SQLAlchemy) and a Python database driver:
  * [Psycopg for PostgreSQL](http://wiki.postgresql.org/wiki/Psycopg)
  * [MySQL-python for MySQL](http://pypi.python.org/pypi/MySQL-python/1.2.3)
* [BeautifulSoup](http://pypi.python.org/pypi/beautifulsoup4)

# Setup

1. Copy modbot.cfg.example to modbot.cfg and edit values to match your desired database type, database login info, and reddit login info. You can have SQLAlchemy create the tables for you by opening a Python interpreter session and running `from models import *` followed by `Base.metadata.create_all(engine)`.
2. Add the bot's account as a moderator to any subreddits you want it to check, then add those subreddits to the `subreddits` table and the desired conditions to `conditions`.
3. Set up [some way to run `modbot.py` periodically](Run), such as a cronjob, or a program that runs it in an infinite loop, sleeping between runs.