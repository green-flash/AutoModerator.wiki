Just a place for me to keep notes about things I'm intending to implement.

### Simple

* Add a column to conditions to explicitly define whether the user conditions are "less than" or "greater than", instead of implying it from the action type
* Change AutoReapprovals table to something like ReportHistory and keep track even on things that were approved but not due to auto-reapproval. This is for situations like a subreddit having the bot clear all reports, but still wants an alert when the total number of reports has reached a threshold.
* Support "report" action in addition to approve/remove.
* Support "ban" action.
* Allow setting conditions with a defined expiry time - would allow for things like temporary shadowbans.
* Auto-responses to mod-mail matching conditions.
* Ability to check if the submitter has already been submitted to /r/reportthespammers and has some minimum number of upvotes?
* Compare username to domain? - often a spammer indication
* Edit subreddit CSS to show some indicator of auto-reapproval mode + number of cleared reports?
* Allow per-subreddit customization of more messages (the "disclaimer", before/after the reason list for `check_all_conditions`, the alert message, etc.).
* Support SQLite properly without a code edit being necessary

### Complex

* Web interface.
* Full image-recognition to detect memes on imgur/etc.