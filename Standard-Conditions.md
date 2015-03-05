# Standard conditions

This page lists all the available "standard conditions" that can be used as part of a condition by defining `standard`. Note that you should still define all other parts of the condition for what you actually want it to do (such as `action`, `comment`, etc.), the `standard:` line is basically just replaced with whatever is shown below for that standard condition.

To use the conditions on this page, **copy the line starting with `standard:` in the "header", do not copy the longer definition below**. The definition is shown in case you are interested in exactly what you're including, but you must use the `standard:` line to receive future changes automatically.

For example, to automatically remove all posts from video hosting sites, your condition should look like:

        standard: video hosting sites
        action: remove

To suggest new standard conditions or updates to existing ones, please [message Deimorz on reddit](http://www.reddit.com/message/compose?to=Deimorz&subject=AutoModerator+standard+conditions).

## `standard: image hosting sites`

Submissions from common image-host sites.

    domain: [500px.com, abload.de, deviantart.com, deviantart.net, fav.me, fbcdn.net, flickr.com, forgifs.com, gfycat.com, gifsoup.com, gyazo.com, imageshack.us, imgclean.com, imgur.com, instagr.am, instagram.com, mediacru.sh, media.tumblr.com, min.us, minus.com, myimghost.com, photobucket.com, picsarus.com, puu.sh, staticflickr.com, tinypic.com, twitpic.com]

## `standard: direct image links`

Submissions pointing directly to an image file.

    url: "\\.(jpe?g|png|gifv?)(\\?\\S*)?$"
    modifiers: regex

## `standard: streaming sites`

Submissions from common streaming domains.

    domain: [twitch.tv, livestream.com, azubu.tv, hitbox.tv, ustream.tv]
    domain+domain: content.azubu.tv
    modifiers:
        domain+domain: inverse

## `standard: video hosting sites`

Submissions from common video sites.

    domain: [youtube.com, youtu.be, vimeo.com, dailymotion.com, liveleak.com, mediacru.sh, worldstarhiphop.com, gfycat.com]

## `standard: meme generator sites`

Submissions from common meme and meme-generator sites.

    domain: [9gag.com, cheezburger.com, chzbgr.com, diylol.com, dropmeme.com, generatememes.com, imgflip.com, ismeme.com, livememe.com, makeameme.org, meme-generator.org, memecaptain.com, memecenter.com, memecloud.net, memecreator.org, memecrunch.com, memedad.com, memegen.com, memegenerator.co, memegenerator.net, mememaker.net, memesly.com, memesnap.com, minimemes.net, pressit.co, qkme.me, quickmeme.com, ratemymeme.com, troll.me, weknowmemes.com, winmeme.com, wuzu.se]

## `standard: facebook links`

Matches if a submission links to facebook, or a comment contains a facebook link (should generally be removed due to potential for revealing personal information). To block only submissions, add `type: submission` to the condition.

    url+body: ["facebook\\.com", "fbcdn\\.net", "fb\\.com", "fb\\.me", "fbcdn-s?photos-.*?\\.akamaihd\\.net"]
    modifiers: regex

## `standard: amazon affiliate links`

Matches submissions or comments linking to Amazon with an affiliate link. To block only submissions, add `type: submission` to the condition.

    url+body: "(amazon|amzn)\\.(com|co\\.uk|ca)\\S+?tag="
    modifiers:
        url+body: regex

## `standard: crowdfunding sites`

Submissions from common crowdfunding sites.

    domain: [kickstarter.com, kck.st, giveforward.com, indiegogo.com, igg.me, gofundme.com, totalgiving.co.uk, youcaring.com, youcaring.net, youcaring.org, petcaring.com, redditmade.com]

## `standard: gawker network links`

Matches both submissions and comments linking to Gawker network sites. To block only submissions, add `type: submission` to the condition.

    url+body: [gawker.com, jalopnik.com, kotaku.com, kotaku.com.au, gizmodo.com, lifehacker.com, deadspin.com, io9.com, jezebel.com, gaw.kr, gawkerassets.com]

## `standard: gaming referral sites`

Submissions or comments including a link to common gaming-related referral sites (often spammed). To block only submissions, add `type: submission` to the condition.

    url+body: ["\\b=LINKSHARE\\b", "\\bCJPID=", "bestbuy\\.com/\\S*[?&](CJPID|AID|PID)=", "beta\\.theshowdowneffect\\.com/\\S*[?&]ref=", "codes4free\\.com/\\S*[?&]mn=", "ebay\\..+?/\\S*[?&](afepn|campid|pid=)", "epicfreeprizes\\.com/\\S*[?&]ref=", "fallensword\\.com/\\S*[?&]ref=", "free-steam-games\\.com/\\S*[?&]id=", "freeleaguecodes\\.com/\\S*ref=", "freeleaguecodes\\.com/ref", "freeleaguecodes\\.net/ref[?&]id=", "gamefly\\.com/\\S*[?&]adtrackingid=", "gamersgate\\.com/\\S*[?&]caff=", "gamestop\\.com/\\S*[?&](utm_source=linkshare|utm_medium=affiliate|utm_campaign=deeplink|sourceID=|cid=afl_|affID=)", "getfreesteamgames.net/\\S*[?&]id=", "go\\.microsoft\\.com/\\S*[?&]rrid=", "gog\\.com/\\S*[?&]pp=", "greenmangaming\\.com/\\S*[?&]gmgr=", "lnc\\.hr/", "marapets\\.com/\\S*[?&]id=", "microsoftstore\\.com/\\S*[?&]ClickID=", "mspointscodes.com/\\S*[?&]i=", "newegg\\.com/\\S*[?&](AID|PID)=", "origin\\.com/\\S*[?&](lssiteid=|sourceid=origin_aff_|c=)", "play-asia\\.com/\\S*SOap", "playhawken\\.com/\\S*[?&]ref=", "points2shop.com/\\S*[?&]ref=", "razerzone.com/\\S*[?&]rid=", "robertsspaceindustries\\.com/star-citizen/\\S*[?&]rid=", "signup\\.leagueoflegends\\.com/\\S*[?&]ref=", "steam-games-free\\.com/\\S*[?&]i=", "steam-refferals\\.com/\\S*[?&]id=", "steamcredits\\.com/\\S*[?&]id=", "steelseries\\.com/backtoschool\\S*[?&]code=", "strt\\.cc/\\S*[?&]ref=", "superpoints\\.org/\\S*[?&]ref=", "thegreatest\\.raidcall\\.com/ref/", "tigerdirect\\.com/\\S*[?&]AffiliateID=", "walmart\\.com/\\S*[?&](wmlspartner|veh=affsourceid=)", "waroftherosesthegame\\.com/\\S*[?&]ref=", "woobox\\.com/"]
    modifiers: regex