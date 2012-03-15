# Requirements
* [mellort / bboe's reddit api wrapper](http://pypi.python.org/pypi/reddit)
* [Flask (for future web interface)](http://pypi.python.org/pypi/Flask)
* [Flask-SQLAlchemy](http://pypi.python.org/pypi/Flask-SQLAlchemy)
* [BeautifulSoup](http://pypi.python.org/pypi/BeautifulSoup)

# Setup

1. Copy modbot.cfg.example to modbot.cfg and edit values to match your desired database type, database login info, and reddit login info. You can have SQLAlchemy create the tables for you by importing models.py into a Python interpreter session and calling `db.create_all()`.
2. Add the bot's account as a moderator to any subreddits you want it to check, then add those subreddits to the `subreddits` table and the desired conditions to `conditions`.
3. Set up some way to run `modbot.py` periodically, such as a cronjob, or a program that runs it in an infinite loop, sleeping between runs.