Just a place for me to keep notes about things I'm intending to implement.

### Simple

* A check for whether the user is an approved submitter or moderator of the subreddit.
* A "both" type for condition subjects, mostly useful for things like auto-removing all shadowbanned submissions+comments, so you don't need two rules.
* A second report threshold that will trigger an auto-removal instead of just an alert
* Alerting report/time threshold for posts already in auto-reapprove mode
* Option to send a PM about why a post was removed instead of posting a comment.
* Support "alert" actions on conditions.
* Support "report" action in addition to approve/remove.
* Allow setting conditions with a defined expiry time - would allow for things like temporary shadowbans.
* Edit subreddit CSS to show some indicator of auto-reapproval mode + number of cleared reports?
* Allow per-subreddit customization of more messages (the "disclaimer", before/after the reason list for `check_all_conditions`, the alert message, etc.).
* Support SQLite properly without a code edit being necessary

### Complex

* Web interface.
* Full image-recognition to detect memes on imgur/etc.