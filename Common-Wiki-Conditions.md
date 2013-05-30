# Common Wiki Conditions

This page contains examples of common AutoModerator conditions that can be copy-pasted into your wiki page and modified to suit your subreddit's needs. Make sure to also check out the [[Standard Conditions]] page for useful checks that can be easily included in your setup.

For full details of AutoModerator's capabilities and configuration syntax, see the [[Wiki Configuration]] page.

## Very important stuff - READ FIRST!

* **If you change the wiki page, you must send a message to AutoModerator to tell it to update**, or the changes will not be applied. The message should have your subreddit's name as the subject, and the body should just be the word "update". It is best to leave a link to send this message at the top of the wiki page (see the "Basic Example" below).
* **Conditions that remove things are checked first and override all other types**. So if you have a condition for "approve all submissions from YouTube" and one for "remove anything with 'please subscribe' in the title", a submission from YouTube with "please subscribe" in the title would be removed, not approved.
* **Conditions must be separated by a single line made up of only 3 hyphens** (`---`). See "Basic Example" below for what a page with multiple conditions should look like.

## Basic Example + Most Common Conditions

This is a basic example of a full wiki page with some of the most common conditions. The structure of your wiki page should be similar to this, even if you are using different conditions. Lines starting with `#` are comments, and do not have any effect on AutoModerator's behavior. If you copy this example, make sure to change `yoursubreddit` in the link at the top to your subreddit's name.

    ###### If you edit this page, you must [click this link, then click "send"](http://www.reddit.com/message/compose/?to=AutoModerator&subject=yoursubreddit&message=update) to have AutoModerator re-load the rules from here
    ---
        # Approve all submissions that get caught in the spam-filter
        type: submission
        action: approve
    ---
        # Send an alert to modmail if anything gets 2+ reports
        reports: 2
        modmail: The above item has received 2+ reports, please investigate.
    ---
        # Automatically remove anything that gets 5+ reports and send modmail
        reports: 5
        action: remove
        modmail: The above item was automatically removed due to receiving 5+ reports. Please verify that this action was correct.

## Common Conditions

### Domain bans (blacklist)

Automatically spams any of the specified domains.

        # Domain blacklist
        domain: [banneddomain.com, anotherbannedsite.net, alsobanned.org]
        action: spam

### Domain auto-approvals (whitelist)

Automatically approves any submissions from the specified domains that end up initially spam-filtered.

        # Domain whitelist
        domain: [gooddomain.com, alwaysapprove.net, dont-spam-filter-this-domain.org]
        action: approve

### Auto-approve self-posts

Automatically approves all self-posts that end up spam-filtered (make sure to replace `yoursubreddit` with your subreddit's name).

        # Auto-approve self-posts
        domain: "self.yoursubreddit"
        action: approve

### User "shadowbans"

Automatically remove everything posted by the specified users (commonly referred to as a "shadowban", "ghost ban", "hell ban", etc.)

        # User shadowbans
        user: [shadowbanneduser, anotherbannedusername, remove_everything_from_this_guy]
        action: remove

### Word/phrase auto-reports or auto-removals

Automatically report or remove submissions or comments if they contain particular words or phrases. (Replace `report` with `remove` below to remove instead of reporting)

        # Auto-reported words/phrases
        title+body: [jabberwock, jubjub bird, frumious bandersnatch]
        action: report

### Required title tags

Automatically remove any submissions where the title does *not* include one of a required set of tags. For example, in a subreddit that requires one of the tags "[One]", "[Two]", or "[Three]" in the title:

        # Required tags
        title: ["[One]", "[Two]", "[Three]"]
        modifiers: [inverse, includes]
        action: remove
        comment: Your submission has been automatically removed because the title does not include one of the required tags. Please check the sidebar for information about tagging your submission properly.

### Locking threads

Automatically removes any future comments posted in the specified threads. To define this, you need to know the threads' `link_id`, which is the part of the url that comes after `/comments/`. For example, to lock the following three threads:

* http://www.reddit.com/r/Games/comments/1c5glu/rockstar_has_made_official_spotify_and_itunes/
* http://www.reddit.com/r/Games/comments/136gv6/one_of_the_best_screenshot_comparisons_ive_ever/
* http://www.reddit.com/r/Games/comments/1a9t0e/simcity_modder_removes_always_online_forced/

The condition would be:

        # Locked threads
        link_id: [1c5glu, 136gv6, 1a9t0e]
        action: remove

### Remove top-level comments shorter than X chars

Removes any top-level comments (replies to the *submission*, not to other comments) shorter than a certain number of characters. The below example removes any comments shorter than 50 characters and *does not* count any spacing/punctuation on either side of the comment's text. If you want to include spacing/punctuation at the start/end, replace `full-text` with `full-exact`.

        # Remove top-level comments shorter than 50 characters
        type: comment
        body: ".{0,49}"
        modifiers: [full-text, regex]
        is_reply: false
        action: remove