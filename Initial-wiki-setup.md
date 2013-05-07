# Initial wiki setup

This page describes how to activate AutoModerator in your subreddit and set up the wiki to be able to configure its behavior. Once you've completed these steps, check the [[Common Wiki Conditions]] page for the most common configurations to copy-paste into your wiki and modify to suit your needs.

## Invite AutoModerator as a mod

The first step is to invite AutoModerator to moderate your subreddit, from the "edit moderators" link in your sidebar. It is not necessary to give it full permissions (and recommended that you don't), but **ensure that AutoModerator has at least the "posts" and "wiki" permissions**, though "flair" is also necessary if you want it to be able to set flair, and "access" if you plan to have any conditions that check whether the user is an approved submitter.

![Invite AutoModerator](http://i.imgur.com/9VGSdD5.png)

AutoModerator will automatically accept shortly after the invite is sent.

## Create the wiki page

Manually visit the address `http://www.reddit.com/r/<yoursubreddit>/wiki/create/automoderator` (replacing `<yoursubreddit>` with your subreddit name). You will be taken to the wiki editing page with the message "page automoderator does not exist in this subreddit". Copy and paste the following line into the main text box:

    ###### If you edit this page, you must [click this link, then click "send"](http://www.reddit.com/message/compose/?to=AutoModerator&subject=<yoursubreddit>&message=update) to have AutoModerator re-load the rules from here

Once again, edit the `<yoursubreddit>` to your subreddit's name, and click "save page" to create the page.

![Create wiki page](http://i.imgur.com/ljUSQwY.png)

## Set the page to mod-only

From the newly-created page, click on "settings" in the wiki page menu to go to the settings page (`http://www.reddit.com/r/<yoursubreddit>/wiki/settings/automoderator`).

![Go to settings](http://i.imgur.com/hAc8J5x.png)

On that page, select "only mods may edit and view", and then click "save settings".

![Restrict access to moderators](http://i.imgur.com/GcYuR8P.png)

## Add conditions to the page

That's it for initial setup, now you need to enter conditions to tell AutoModerator what you want it to do. See the [[Common Wiki Conditions]] page for basic instructions and many examples of commonly-used conditions for you to copy-paste and modify. Or for full documentation of the condition capabilities and syntax (recommended for advanced users only), see [[Wiki Configuration]].