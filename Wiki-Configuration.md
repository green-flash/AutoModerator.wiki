# Wiki Configuration

This page fully describes the capabilities of AutoModerator and syntax necessary to configure it through a wiki page. To enable AutoModerator in your subreddit, please see [[Initial Wiki Setup]]. For common conditions that can be copy-pasted and modified for most needs, please see [[Common Wiki Conditions]].

**If you make any edits to your wiki page, you must send AutoModerator a message with the subreddit's name as the subject, and the word "update" as the body, so that it knows to read the page and update its rules.** After sending the message, you will receive a response indicating whether the update was successful or if there was an error. If you hit an error, you must send the message again after resolving it to trigger another update.

## Important information

### Essential general knowledge

* **CONDITIONS MUST BE SEPARATED BY A LINE CONTAINING ONLY 3 HYPHENS `---`.**
* **Removal conditions are checked first and override all other types**. For example, if you specify two rules for "remove images" and "approve everything", the end effect will be to remove images and approve everything else.
* Removal conditions and report conditions will never trigger on a post made by a moderator.
* Removal conditions will never remove something that has already been approved by another moderator.
* Approval conditions will never approve something posted by a shadowbanned user unless the condition specifically checks for their username (so you can approve posts from specific shadowbanned users)
* Approval conditions will never re-approve a reported item unless `reports: 1` (or any higher value) is specified.
* Approval conditions only apply to spam-filtered items (or only reports, if `reports:` was specified). Submissions that get through to /new on their own will not be approved.
* AutoModerator is not case-sensitive by default. By default, a rule looking for "TIL" will match both "TIL" and "til". If you do want case-sensitivity, use the `case-sensitive` [match modifier](#match-modifiers).

### Syntax

* Conditions are defined using YAML. Please see [the official spec](http://www.yaml.org/spec/1.2/spec.html#Preview) if you need more detail than is available here.
* Conditions do not necessarily need to be indented, but if you indent with 4 spaces, the appearance will be much nicer when viewing the wiki page.
* Anything after a `#` on a line (unless it's escaped or quoted) is considered a comment and will not be read. This allows you to use headings in the wiki page as comments on each rule.
* Most definitions for what to match should be in the form of a list, which is enclosed by `[` and `]` and comma-separated.
* If your string contains any special characters (almost anything except a letter, number, space, `-`, `_`, or `.`), please enclose the string with quotes or double-quotes. If in doubt, it is safest to quote everything. **If using regex, you should almost always quote each item**.
* If you need to escape anything (for regex checks or markdown in comments/modmail/messages), you need to use two backslashes instead of just one. For example, to escape an `*` you would do `\\*`.
* Take care not to define the same thing twice - the YAML validator does not currently recognize this, and it will result in the second definition overriding the first one with no warning.

## "Standard conditions"

You can inherit from a list of standard conditions (maintained by Deimorz) that cover common types of checks such as "image hosting sites", "meme generator sites", etc. by specifying `standard:`. See the [[Standard Conditions]] page for the specifics of what is available.

### Example

Remove all submissions from the meme-generator sites (quickmeme, livememe, etc.):

    standard: meme generator sites
    action: remove

## Match subjects

### Allowed match subjects:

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
* `link_id` - matches against the id of the submission that a comment was posted in. This allows setting conditions that apply only to particular submissions. The `link_id` is the part of the url that comes after `/comments/` - if the permalink to the post is `http://www.reddit.com/r/pics/comments/92dd8/test_post_please_ignore/`, the link_id is `92dd8`
* `parent_comment_id` - matches against the id of the comment that a comment is replying to.
* `link_title` - matches against the title of the submission that a comment was posted in.

You may specify any number of match subjects with their own patterns, but for the condition to match, **all** of the specified match subjects must satisfy their checks. That is, if you specify rules for both `domain:` and `user:`, the condition will only match if both of those are satisfied.

To specify the values that the subject should be checked against, supply a string or list. For example, to specify several domains to check:

    domain: [domain1.com, domain2.net, domain3.org]

Or to look for phrases in a title:

    title: [cake day, upvote, doing it right]

You can specify multiple subjects to check the same pattern against by joining them with `+` (much like a multireddit). For example, to remove any submissions where any of the title, body, or user contain the word "lottery", you can do:

    title+body+user: "lottery"
    action: remove

See below for more info about how exactly the match is performed for the different subjects.

## Match modifiers

Modifiers specified in `modifiers` are applied to match patterns (either individually or to all), and change how the matching is performed. To specify match modifiers for all subjects, this should be a list or string. To specify individually, use a sub-dictionary with the keys the same as the match targets you want to apply the modifiers to (this isn't as complex as it sounds, see the examples below).

Allowed match modifiers:

* `case-sensitive` - makes it so that the match is dependent on capitalization matching as well.
* `inverse` - makes it so the match will be true if the pattern does **not** match.
* `regex` - interprets the match values as regular expressions instead of literal strings using the re2 library, [see here for details of supported syntax](http://code.google.com/p/re2/wiki/Syntax). For example, with `regex` modifier specified, `wut?` will match either "wut" or "wu". With `regex: false`, it would match only exactly "wut?". **If you are using regex, the match value(s) should almost certainly be quoted.**
* Match types - You may only specify one of these at a time, they change how the pattern is matched against the text:
    * `full-exact` - only match if the *entire* string being checked matches the pattern exactly.
    * `full-text` - only match if the *text* of the entire string matches the pattern exactly (allows extra spacing/punctuation on either side). For example, using `full-text`, the pattern `"lol"` will match "lol!", "lol...", etc. (but not "lol that's hilarious").
    * `includes-word` - match if the text includes any of the *full words* specified in the pattern. For example, a pattern of `base` will match against "all your base", but not "I like baseball".
    * `includes` - match if the text includes the pattern at all (not only full words).
    * `starts-with` - match if the text starts with the pattern (not only full words).
    * `ends-with` - match if the text ends with the pattern (not only full words).

If a match type is not specified, the match subjects default to:

* `author_flair_css_class` - `full-exact`
* `author_flair_text` - `full-exact`
* `domain` - a variant of `full-exact` that also matches subdomains. For example, if `table.com` is part of the check, this would also match a submission from `mobile.table.com`, but *not* one from `notable.com`.
* `link_id` - `full-exact`
* `parent_comment_id` - `full-exact`
* `media_user` - `full-exact`
* `url` - `includes`
* `user` - `full-exact`
* All others - `includes-word`.

**Note that if you join multiple subjects together using `+`, the match type will *always* default to `includes-word`.**

### Examples

Remove comments by any user with a username containing "troll":

    user: "troll"
    modifiers: includes
    action: remove

Approve YouTube submissions if the title does *not* include "please subscribe":

    domain: [youtube.com, youtu.be]
    title: "please subscribe"
    modifiers:
        title: inverse
    action: approve


Approve YouTube submissions if the title includes either "genuine" or "real":

    domain: [youtube.com, youtu.be]
    title: ["genuine", "real"]
    action: approve

## User conditions

User conditions are conditions that must also be met by the poster (in addition to the match subject, if any) for the condition to be considered "matched". They are specified as a sub-dictionary, which must also include whether a particular condition is "less than" or "greater than" for most possibilities. Please see the examples below.

Note that shadowbanned users will never satisfy any user condition check except `rank`.

Allowed user conditions:

* `account_age` - the age of the user's account in days
* `link_karma` - the user's link karma
* `comment_karma` - the user's comment karma
* `combined_karma` - the user's combined karma (link karma + comment karma)
* `is_gold` - whether the user has reddit gold
* `rank` - one of `user`, `contributor` (approved submitter) or `moderator`

In addition, when specifying multiple user conditions, you may optionally define `must_satisfy` with a value of either `any` or `all` (defaults to `all` if not specified). If `all`, the user must satisfy *all* of the user conditions for it to be a match. If `any`, the user must satisfy only *one* of the user conditions for it to be a match.

For non-boolean conditions (everything that doesn't start with `is_`), you must specify the value as a quoted string starting with either `<` or `>`, depending if you want to match users above or below that threshold.

#### Examples

To spam any YouTube submission from a user that is either less than a week old or has less than 10 comment karma:

    domain: [youtube.com, youtu.be]
    user_conditions:
        must_satisfy: any
        comment_karma: "< 10"
        account_age: "< 7"
    action: spam

To approve any submission made by a user that's both over a year old and has over 1000 combined karma:

    type: submission
    user_conditions:
        account_age: "> 365"
        combined_karma: "> 1000"
    action: approve

## Comments, messages and modmail

AutoModerator can leave a distinguished comment, send a modmail, or a private message to the poster when a condition is matched (or any combination of those). This is done by specifying values for any of `comment`, `modmail`, and/or `message`. To set subject lines for messages or modmail, specify `modmail_subject` or `message_subject`. If not specified, the subject will be "AutoModerator notification".

The text to post/send can be a simple string if it's only one line, or if the text spans multiple lines the value should just be `|` followed by the multi-line comment, which must be indented further than the initial line with the `|` by at least one space.

For example, to remove and post a comment on every submission from tinypic asking the user to rehost it on imgur:

    domain: tinypic.com
    comment: |
        Your submission has been removed because tinypic is not considered a reliable image-host.

        Please re-upload the image to [imgur](http://imgur.com) and resubmit.
    action: remove

### Variables

There are a number of variables that can be used in comments/modmail/messages and will be replaced when it is sent. The valid options are:

* `{{body}}` - the full text of a comment or self-post that was matched.
* `{{domain}}` - the domain of a submission that was matched.
* `{{kind}}` - replaced with either "comment" or "submission" depending on the type of item that was matched.
* `{{media_user}}` - the user name on the embedded media site (YouTube user, etc.)
* `{{media_title}}` -  the title on the embedded media site (YouTube video title, etc.)
* `{{media_description}}` - the description on the embedded media site (YouTube video description, etc.)
* `{{permalink}}` - permalink to the comment or submission that was matched. **Note:** if you do not manually include `{{permalink}}` anywhere in a modmail or message, it will automatically be put at the top of the message.
* `{{subreddit}}` - the name of the subreddit.
* `{{title}}` - the title of a submission that was matched.
* `{{url}}` - the url of a submission that was matched.
* `{{user}}` - the poster's username.
* `{{link_id}}` - the link id for the matched item (id of the parent submission, if it was a comment).

There is one other special type of variable, of the form `{{match-##}}` where `##` is a number. For regex matches, this will be replaced by the captured match group. If you don't know what that means, just know that in general, using `{{match-1}}` will be replaced with the word or phrase that matched.

### Example

To receive a modmail telling you which word out of multiple possibilities a user posted:

    type: comment
    body: [red, blue, green]
    modmail: "The above comment by /u/{{user}} contains the word {{match-1}}"

## Setting flair

To set flair on a submission/comment that was matched or its author, specify any of `link_flair_text`, `link_flair_class`, `user_flair_text`, `user_flair_class`. **Note: flair classes will be converted to lowercase and if a flair is already set then it will not be overwritten**. The same variables listed above may be used in flair.

### Example:

To give a submission the link flair "[Video]" with css class "video" if it is from YouTube:

    domain: [youtube.com, youtu.be]
    link_flair_text: "[Video]"
    link_flair_class: "video"

Flair link-posts that don't have "xxx" in the title as 'yyy'

    domain: self.MYSUB
    title: "xxx"
    modifiers: inverse
    link_flair_text: "flaired as yyy"
    link_flair_class: "yyy"


To give every submission link flair text with the submitter's name:

    link_flair_text: "{{user}}"

to give every text post a "meta" flair:
   
    domain: self.MYSUB
    link_flair_text: "meta post"
    link_flair_class: "meta"

## Other variables and allowed values

### `action`

What action to take on any item that matches.

Allowed values:

* `approve` - approve a post that was filtered by the spam filter, or a reported post if `reports` is also set to at least 1.
* `remove` - remove a post (without training the spam-filter, also referred to as "remove as ham" or "remove not spam")
* `spam` - remove a post and also biases the spam-filter against the user/domain
* `report` - report the post, so it will show up in the reports and modqueue pages for human mod review

### `set_options`

Can be used to set options on matching submissions. Valid options are `nsfw`, `contest`, and `sticky`. Can be either a list (to set multiple options) or a single option.

#### Examples

To set NSFW on any submission with "spoiler" or "spoilers" in the title:

    title: ["spoiler", "spoilers"]
    set_options: nsfw

To sticky and set contest mode on any submission made by HypotheticalContestBot:

    type: submission
    user: HypotheticalContestBot
    set_options: [sticky, contest]

### `type`

Used to set whether the rule applies to only submissions, only comments, or both. Defaults to `both` if not specified, or to `submission` if applying to comments doesn't make sense (for example, a condition that only checks against domain).

Allowed values: `both`, `submission`, or `comment`.

#### Example

To remove comments but not submissions posted by user Deimorz:

    type: comment
    user: Deimorz
    action: remove

### `priority`

Determines the order that conditions are checked in. Conditions are first divided into two groups:

1. Ones that might result in a removal (so with `action` of either `remove` or `spam`)
2. All other conditions

Group #1 is always checked first, but inside each group, conditions are first ordered by descending `priority` (higher `priority` first), and then by ascending number of requests involved in checking/performing that condition (fewer requests first).

If not defined, conditions receive a default `priority` of zero, so `priority` of 1 will be performed before any undefined ones, 2 before 1, etc. Negative values are allowed as well, if you'd like to have conditions specifically performed *after* the undefined ones.

### `reports`

Minimum number of reports for the condition to trigger.

Allowed values: any positive integer

#### Example

To remove anything that gets at least 5 reports:

    reports: 5
    action: remove

### `is_reply`

Whether the comment is a top-level comment or not. If `false`, will match only top-level comments. If `true`, will match everything *except* top-level comments.

### `body_min_length` / `body_max_length`

Used to set minimums and maximums lengths (number of characters) in the body of a submission or comment that will match the rule. Note that non-word characters (punctuation, spacing) on either end of the body will not be included in the count.

When using these checks, make sure that you are thinking about them correctly. If you are writing a rule to remove comments shorter than a certain length (possibly in addition to other checks), you should be using `body_max_length` to define the **maximum length of a comment that should be removed**. It may seem like you should be using `body_min_length` since you are effectively trying to set a minimum length, but keep in mind that you're defining things that should be removed, not things that should get through.

For example, if you want to remove all top-level comments shorter than 100 characters, the rule should be:

    type: comment
    is_reply: false
    body_max_length: 99
    action: remove

Allowed values: any positive integer.

### `ignore_blockquotes`

If set to `true`, any text inside blockquotes (lines starting with "> ") will not be considered when checking for a match in `body`, and will not be included in the character-length for `body_min_length` and `body_max_length`.

### `author_is_submitter`

Whether the author of a comment is also the submitter of the thread they are commenting in (has the "[S]" tag on the site). If set to `true`, will only match if the author is the submitter, and if set to `false`, will only match if the author is *not* the submitter.