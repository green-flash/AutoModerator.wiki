Just a place for me to keep notes about things I'm intending to implement.

### Simple

* A check for whether the user is an approved submitter or moderator of the subreddit.
* Support "report" action in addition to approve/remove.
* Support "ban" action.
* Allow setting conditions with a defined expiry time - would allow for things like temporary shadowbans.
* Auto-responses to mod-mail matching conditions.
* Compare username to domain? - often a spammer indication
* Edit subreddit CSS to show some indicator of auto-reapproval mode + number of cleared reports?
* Allow per-subreddit customization of more messages (the "disclaimer", before/after the reason list for `check_all_conditions`, the alert message, etc.).
* Support SQLite properly without a code edit being necessary

### Complex

* Web interface.
* Full image-recognition to detect memes on imgur/etc.