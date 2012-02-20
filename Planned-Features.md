Just a place for me to keep notes about things I'm intending to implement. Items in ~~strikethrough~~ have already been implemented.

### Simple

* Option to send a PM about why a post was removed instead of posting a comment.
* Support "alert" actions on conditions
* Allow per-subreddit customization of the messages before/after the reason list, if they're using `check_all_conditions`.
* ~~Explicit check for "is user shadowbanned?"~~
* ~~Add checking the comments page as well - should probably have a per-subreddit setting to decide if you want to apply removal/approval conditions to **all** comments, or just **reported** ones. In higher-traffic subreddits watching the all-comments feed could be infeasible?~~
* ~~Respond to mod-mail if one was sent before post was approved.~~
* ~~Allow setting conditions on the body-text of self-posts.~~
* ~~Allow setting conditions on author_flair_css_class and author_flair_text (useful for subreddits that set "trusted" flair and similar).~~
* ~~Allow setting conditions on youtube author_name/description/title~~
* ~~Notifications (probably mod-mail) if a post hits a report threshold (customizable per-subreddit).~~
* ~~Support approving comments from spam queue as well~~
* ~~Support confirming removal from spam queue, to help with subreddits that try to keep modqueue empty~~
* ~~"Never override human mod decision" mode - need to check HTML or modify reddit API to be able to tell if a human mod has already acted on a submission - only happens in a rare edge-case, but potentially annoying~~
* ~~Post customizable per-condition distinguished comment when it approves/removes due to that condition~~
* ~~"Auto-reapprove" mode (toggleable per-subreddit) - automatically reapprove any reported submissions that have been previously approved by a human mod~~

### Complex

* Web interface
* Full image-recognition to detect memes on imgur/etc.
* Switch to using /r/mod/new, /r/mod/about/spam, etc. instead of loading each subreddit individually