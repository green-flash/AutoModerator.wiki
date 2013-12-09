Just a place for me to keep notes about things I'm intending to implement.

* Allow mods to send the bot an inquiry message to find out why it took an action on a particular item
* Add check for whether the comment author is also the OP of the submission
* Allow importing setup from other subreddits (would probably require the subreddit being imported from to specifically whitelist subreddits to be able to include their rules)
* Find some way to check for duplicate keys in YAML - PyYAML just ignores when this happens and overwrites, so the value ends up set to the last time a key is defined
* Add warning if a condition could potentially take an action on every single submission/comment?