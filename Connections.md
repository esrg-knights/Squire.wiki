# Connections
Squire connects to several external systems. There is an ongoing effort to link up and manage most association resources from within Squire.

## NextCloud
NextCloud is cloud storage software. Specific files can be downloaded through Squire, which it fetches directly from NextCloud. File access can be limited to members as well.

_This section is incomplete. You can help by expanding it._

## Mailcow
Source: https://github.com/mailcow/mailcow-dockerized
API Docs (Incomplete): https://mailcow.docs.apiary.io

Mailcow is an open-source Dockerized mail server. It allows creation of mailboxes and email aliases. The latter allows setting up basic (public) mailing lists, which are already used to allow emails to be received by various committees. Squire automatically manages these committee aliases, and notably synchronises the receiving addresses between Squire and the Mailcow alias. Squire itself stores no information of the data in Mailcow.

### Admin Overrides
It is not unreasonable to utilize Mailcow's functionality parallel to Squire. Moreover, it is unwanted to have Squire override already existing information in a Mailcow environment that has already had some data, like aliases, set up. Hence, Squire is very "picky" in what it will edit, add, or remove.

When Squire adds any item to Mailcow, whether that be an alias or an Rspamd rule, it will always leave behind some sort of identifier in that item's field. This identifier is always of the form `[MANAGED BY SQUIRE] <description>`, where `<description>` depends on the reason the item was added.

Squire places the identifier in the following fields:
- Alias: Public Comment
- Rspamd Rule: Title

This identifier is not only useful for Mailcow admins to see what items are added by Squire, but is in turn also used by Squire itself. When Squire attempts to modify or delete an already existing item, it will first check for the presence of that identifier. If it is not there, Squire will not modify or delete it, as it must have been added by a Mailcow admin. Notably, this also allows admins to "override" an item created by Squire, simply by editing the item and removing Squire's identifier.

#### Aliases
Squire will also not create an alias if a mailbox with the same address already exists in Mailcow.

#### Overlap
Members can add any email address to their account. This could cause problems if they, for example, set a member alias address as their email in Squire. Squire protects against this by only allowing each email address to fall in one of the following categories. Higher categories take precedence over lower categories.

1. Member alias address
1. Global committee alias address
1. Committee alias address
1. Member address

#### Squire-Mailcow Sync
Whenever anything in Squire changes that affects the various aliases, this will automatically be synchronised to Mailcow. This includes, but is not limited to, a member changing its email address, a committee with an email address being added, the active year(s) changing, or manually deregistering a member.

This behaviour can be disabled in the global preferences.

<img src="images/connections/mailcow/mailcow-global-preference.png" width="500px" alt="Member Alias in Mailcow">

Aliases (and the Rspamd rules) can also be forced to update on [the admin status page](https://127.0.0.1:8000/status/mailcow/).

### Committee Aliases
Each committee (committee, order, or workgroup) in Squire gets their own alias. The alias address is the contact email of the committee, and the goto addresses are the email addresses of all Squire members in that committee. Note this alias **includes members that are not active**. If a committee does not have a contact email, it will not have an alias created. These aliases are **public**.

The example below shows the Mailcow admin, where Squire has created a committee alias for a committee with `boardgames@example.com` as their contact email. This committee has two members.

<img src="images/connections/mailcow/alias-committee.png" width="750px" alt="Committee Alias in Mailcow">

### Global Committee Aliases
In order to allow all committees in Squire to be emailed at the same time, Squire creates global committee aliases. These aliases are **internal**; only email addresses within the same domain can send emails to these aliases.

The example below shows the Mailcow admin, where Squire has created a global committee alias. In this case three committees exist within Squire.

<img src="images/connections/mailcow/alias-global-committee.png" width="750px" alt="Global Committee Alias in Mailcow">

### Member Alias
In order to email specific sets of members at the same time, Squire introduces member aliases. Member aliases can be either **public or internal**, depending on their configuration in `mailcowconfig.json`. **Only active members** can be present in a member alias. That is, they fulfil _all_ of the following conditions:
- They are not explicitly deregistered.
- They are not "marked for deletion".
- They have an ongoing membership in one of the current active years, or they are an honorary member. If there are no current active years, this condition is skipped. An example active year is shown below.

    <img src="images/connections/mailcow/squire-active-year.png" width="750px" alt="An active year in Squire">

The example below shows a member alias.

<img src="images/connections/mailcow/alias-member.png" width="750px" alt="Member Alias in Mailcow">

#### Opt-in/Opt-out
Members can opt-in or opt-out of each member alias, depending on its configuration in `mailcowconfig.json`. Furthermore, opt-outs can be disabled in this same configuration file. This can be desired when wanting to create an alias for all (active) members in Squire, while still showing them they are subscribed. User preferences are utilised under the hood to store subscription-statuses to member aliases.

Members can opt-in/opt-out on the ["email" tab](https://127.0.0.1:8000/account/email/) of their settings page in Squire. This tab will be disabled if no connection to Mailcow is set up.

<img src="images/connections/mailcow/member-email-preferences.png" width="400px" alt="Squire member email preferences">

### Rspamd Setting
In order to ensure that an alias (member aliases and global committee aliases) is internal, we use a collection of RSpamd settings. RSpamd is the spam filter that Mailcow utilises. These two rules can be viewed in [Mailcow](https://beta.kotkt.nl/admin/system) (Options > Rspamd settings map) or in [Squire](https://127.0.0.1:8000/status/mailcow/).

> :information_source: Since [2025-09](https://github.com/mailcow/mailcow-dockerized/releases/tag/2025-09), Mailcow supports [internal aliases](https://github.com/mailcow/mailcow-dockerized/pull/6713). Squire can be refactored to use those instead of manually syncing RSpamd rules. Under the hood the implementation in Mailcow follows the same approach.

Only the first listed Rspamd rule affects the message. If the message sender is authenticated in Mailcow, then it is a valid sender. Otherwise it is not.

**Allow Rule**
```
# MANAGED BY SQUIRE - DO NOT MODIFY
# Last updated on 2023-09-05 18:44:26.161739
# This rule matches any internal address
    # If this rule matches, NO FURTHER RULES ARE CHECKED
priority = 11;
rcpt = "/^(leden@example\.com|activities@example\.com|commissies@example\.com)$/";
authenticated = yes;
apply "default" {
    INTERNAL_MAILBOX_TO_ALIAS = -9999.0;
}
symbols [
    "INTERNAL_MAILBOX_TO_ALIAS"
]
```

**Reject Rule**
```
# MANAGED BY SQUIRE - DO NOT MODIFY
# Last updated on 2023-09-05 18:44:26.250495
# This rule blocks all emails sent to this address.
#   Note how this rule has a lower priority than the allow-rule
priority = 10;
rcpt = "/^(leden@example\.com|activities@example\.com|commissies@example\.com)$/";

apply "default" {
    EXTERNAL_MAILBOX_TO_ALIAS = 9999.0;
}
symbols [
    "EXTERNAL_MAILBOX_TO_ALIAS"
]
```


### Setup (Production & Development)
Squire knows where to connect through `squire/mailcowconfig.json` (or `squire/config/mailcowconfig.json` in later versions of Squire). An example config is located in [`squire/example_configs/mailcowconfig.json`](https://github.com/esrg-knights/Squire/blob/master/squire/example_configs/mailcowconfig.json). A brief explanation of all the config is detailed below. Note that production and development utilise the same Mailcow server. In Development (`DEBUG = True`), all configuration Squire does in Mailcow is prefixed with `[DEV]`.

> :information_source: To connect to the Mailcow server, you'll need to explicitly load the relevant settings: `python manage.py runserver --settings squire.settings_mailcow`

The URL of the Mailcow host.
```json
{
    "host": "https://example.com/mailcow",
```

The API key, which can be retrieved from the [Mailcow admin UI](https://beta.kotkt.nl/admin/system). Note that you will also need to whitelist Squire's server's IP address, or your own local IP.
```json
    "api_key": "AAAAAA-AAAAAA-AAAAAA-AAAAAA-AAAAAA",
```
<img src="images/connections/mailcow/mailcow-api-key.png" width="750px" alt="Mailcow API key">

If you're unsure what your IP-address is, Squire will tell you on the the [server status page](http://127.0.0.1:8000/status/mailcow/).

<img src="images/connections/mailcow/mailcow-ip.png" width="400px" alt="Mailcow IP">

Settings for committee aliases. `archive_addresses` are receiver addresses that are added to every committee aliases that is created. `global_addresses` lists addresses that can be used to email all committees at the same time. `global_archive_addresses` lists additional receiver addresses when all committees are emailed at the same time. You can consider this to be a "cc".
```json
    "committee_aliases": {
        "archive_addresses": ["archief@example.com"],
        "global_addresses": ["commissies@example.com"],
        "global_archive_addresses": ["bestuur@example.com"]
    },
```

Member aliases. The `title` and `description` determine what is shown in Squire. `internal` determines whether the alias can be emailed only by users in the Mailcow domain(s), or by anyone. Opt-outs can be disabled through `allow_opt_out`, and the default subscription status for each member is listed in `default_opt`. `archive_addresses` lists additional receivers included in the alias.
```json
    "member_aliases": {
        "leden@example.com": {
            "title": "Leden",
            "description": "General emails.",
            "internal": true,
            "allow_opt_out": false,
            "default_opt": true,
            "archive_addresses": ["bestuur@example.com"]
        },
        ...
    }
}
```


