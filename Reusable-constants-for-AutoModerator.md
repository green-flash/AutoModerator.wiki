## Example scenarios for use of constants

***

### Similar rules with same text for resulting action

AutoModConstants page:

    soft_paywall_comment: This submission is behind a soft paywall...

AutoModRules page:

    domain: [ft.com, latimes.com, telegraph.co.uk, independent.co.uk]
    comment: ${soft_paywall_comment}
    ---
    domain: ["scmp.com"]
    ~title: ["Hong Kong", "Occupy Central"]
    comment: ${soft_paywall_comment}
    ---

Generated AutoModerator page:

    domain: [ft.com, latimes.com, telegraph.co.uk, independent.co.uk, bostonglobe.com]
    comment: This submission is behind a soft paywall. Please find an alternative source.
    ---
    domain: ["scmp.com"]
    ~title: ["Hong Kong", "Occupy Central"]
    comment: This submission is behind a soft paywall. Please find an alternative source.
    ---

Any change to the comment can be made in one place and does not need to be copypasted all over the place.

***

### Different actions for slightly different match conditions

AutoModConstants page:

    insults: ["coxcomb","wrinkle-witch","malt-worm"]

AutoModRules page:

    body: ${insults}
    user_conditions:
        account_age: "< 15"
    report_reason: "insult by new user: {{match-1}}"
    action: report
    ---
    body: ${insults}
    user_conditions:
        account_age: "< 5"
    modmail: "insult by brandnew user /u/{{user}}: {{match-1}}"
    action: remove

Generated AutoModerator page:

    body: ["coxcomb","wrinkle-witch","malt-worm"]
    user_conditions:
        account_age: "< 15"
    report_reason: "insult by new user: {{match-1}}"
    action: report
    ---
    body: ["coxcomb","wrinkle-witch","malt-worm"]
    user_conditions:
        account_age: "< 5"
    modmail: "insult by brandnew user /u/{{user}}: {{match-1}}"
    action: remove

Any change to the list of insults can be made in one place and does not need to be copypasted all over the place.

***

### Combining several constants in one match condition

AutoModConstants page:

    light_insults: [jabberwock, jubjub bird, frumious bandersnatch]
    heavy_insults: [coxcomb, wrinklewitch, maltworm]

AutoModRules page:

    body: ${heavy_insults}
    user_conditions:
        account_age: "> 9"
    action: remove
    ---
    body: ${light_insults,heavy_insults}
    user_conditions:
        account_age: "< 10"
    action: remove

Generated AutoModerator page:

    body: [coxcomb, wrinklewitch, maltworm]
    user_conditions:
        account_age: "> 9"
    action: remove
    ---
    body: [jabberwock, jubjub bird, frumious bandersnatch, coxcomb, wrinklewitch, maltworm]
    user_conditions:
        account_age: "< 10"
    action: remove

***

### Using same text fragment in many rules

(example to be added)

***

### Providing a separate wiki page for the most frequently edited parts. 

Such a page can be more welcoming/understandable to noob mods than a fully fledged AutoModerator page


***

## Known shortcomings in my solution:

- Defining multi-line comments as constants is not supported (yet).