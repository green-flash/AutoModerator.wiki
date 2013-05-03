## WARNING - THIS PAGE IS A WORK IN PROGRESS - YOU PROBABLY WEREN'T SUPPOSED TO FIND IT YET !!

*This page is meant for future instructions for configuring AutoModerator, but it's also currently a planning document for things I still need to implement. Some of the stuff on here may work, some may not. It's definitely best to check with Deimorz first.*

Note - remember to update install instructions that they *must* use the version of pyre2 from github: https://github.com/axiak/pyre2 - the one in pypi is broken.

## Wiki Configuration

This page fully describes the capabilities of AutoModerator and syntax necessary to configure it through a wiki page. To enable AutoModerator in your subreddit, please see Initial Wiki Setup. To see some common conditions that can probably be copy-pasted and modified for most needs, please see Common Wiki Conditions.

## Random notes for now

* Something like `{,100}` doesn't work for some reason, must be `{0,100}`

## General (important) information

* Conditions are defined using YAML. Please see [the official spec](http://www.yaml.org/spec/1.2/spec.html#Preview) for full syntax information.
* Multiple conditions must be separated by a line containing only three hyphens `---`.
* Conditions do not necessarily need to be indented, but if you indent with 4 spaces, the appearance will be much nicer when viewing the wiki page.
* AutoModerator is not case-sensitive. "TIL" will match both "TIL" and "til".
* Anything after # on a line is considered a comment and will not be read.
* Most definitions for what to match should be in the form of a list, which is enclosed by `[` and `]` and comma-separated.
* If you need to use any special characters (almost anything except a letter, number, space, `-`, `_`, or `.`) in a list item, please enclose it with quotes or double-quotes (if using regex, you should almost always quote each item).

## Match subjects

A maximum of **one** match subject may be supplied in each condition. The value of it will be checked against the specified subject to determine whether an item matches.

Allowed subjects:

* `title` - matches against a submission's title
* `domain` - matches against a submission's domain
* `url` - matches against a submission's url
* `user` - matches against the username that posted the submission or comment
* `body` - matches against either a self-post's text, or a comment's text
* `media_user` - matches against the user name on the embedded media site (YouTube user, etc.)
* `media_title` - matches against the title of the embedded media (YouTube video title, etc.)
* `media_description` - matches against the description of the embedded media (YouTube video description, etc.)
* `author_flair_text` - matches against the author's flair text
* `author_flair_css_class` - matches against the author's flair css class

To specify the values that the subject should be checked against, supply a string or list. For example, to specify several domains to check, you would do:

    domain: [domain1.com, domain2.net, domain3.org]

Or to look for phrases in a title:

    title: [cake day, upvote, doing it right]

## Match modifiers

These are modifiers that can be applied to each match target individually that change how the matching is performed. They are specified as list items in a sub-dictionary. Please see the examples below.

Allowed match modifiers:

* `inverse` - Makes it so the match will be true if the pattern does **not** match.
* `regex` - Interprets the match values as regular expressions instead of literal strings. For example, with `regex` modifier specified, "wut?" will match either "wut" or "wu". With `regex: false`, it would match only exactly "wut?". **If you are using regex, the match value(s) should almost certainly be quoted.**

## User conditions

User conditions are conditions that must be met by the poster (in addition to the match subject, if any) for the condition to be considered "matched". They are specified as a sub-dictionary, which must also include whether a particular condition is "less than" or "greater than" for most possibilities. Please see the examples below.

Allowed user conditions:

* `account_age` - The age of the user's account in days
* `link_karma` - The user's link karma
* `comment_karma` - The user's comment karma
* `combined_karma` - The user's combined karma (link karma + comment karma)
* `is_gold` - Whether the user has reddit gold
* `is_shadowbanned` - Whether the user is shadowbanned
* `rank` - One of `normal`, `contributor` (approved submitter) or `moderator`

In addition, when specifying multiple user conditions, you may specify `must_satisfy` with a value of either `any` or `all` (defaults to `all`). If `all`, the user must satisfy *all* of the user conditions for it to be a match. If `any`, the user must satisfy only *one* of the user conditions for it to be a match.

For non-boolean conditions (everything that doesn't start with `is_`), you must specify the value as a quoted string starting with either `<` or `>`, depending if you want to match users above or below that threshold.

#### Examples

To spam any YouTube submission from a user that is either less than a week old or has less than 10 comment karma:

    domain: [youtube.com, youtu.be]
    user_conditions:
        comment_karma: "< 10"
        account_age: "< 7"
        must_satisfy: any
    action: spam

To approve any submission made by a user that's both over a year old and has over 1000 combined karma:

    type: submission
    user_conditions:
        account_age: "> 365"
        combined_karma: "> 1000"
    action: approve

## Other variables and allowed values

### `type`

Used to set whether the rule applies to only submissions, only comments, or both. Defaults to `both` if not specified, or to `submission` if applying to comments doesn't make sense (for example, a condition that only checks against domain).

Allowed values: `both`, `submission`, or `comment`.

#### Example

To remove comments but not submissions posted by user Deimorz:

    type: comment
    user: Deimorz
    action: remove

### `reports`

Minimum number of reports for the condition to trigger.

Allowed values: any positive integer

#### Example

To remove anything that gets at least 5 reports:

    reports: 5
    action: remove

### `action`

What action to take on any matched item.

Allowed values: `approve`, `remove`, `spam`, `report`

### `link_flair_text`, `link_flair_class`, `user_flair_text`, `user_flair_class`

If the condition is matched, flair to set on the submission and/or the user that posted the submission/comment.

#### Example

Give user flair with "karmawhore" text and "kw" class to anyone that posts a submission with "my girlfriend" in the title:

    title: my girlfriend
    user_flair_text: karmawhore
    user_flair_class: kw