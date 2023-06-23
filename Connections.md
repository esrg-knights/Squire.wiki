# Connections
Squire connects to several external systems. There is an ongoing effort to link up and manage most association resources from within Squire.

## Nextcloud
Nextcloud is cloud storage software. Specific files can be downloaded through Squire, which it fetches directly from Nextcloud. File access can be limited to members as well.

_This section is incomplete. You can help by expanding it._

## Mailcow
Source: https://github.com/mailcow/mailcow-dockerized
API Docs (Incomplete): https://mailcow.docs.apiary.io

Mailcow is an open-source Dockerized mail server. It allows creation of mailboxes and email aliases. The latter allows setting up basic (public) mailing lists, which are already used to allow emails to be received by various committees. Squire automatically manages these committee aliases, and notably synchronises the receiving addresses between Squire and the Mailcow alias. Squire itself stores no information of the data in Mailcow.

# Admin Overrides
It is not unreasonable to utilize Mailcow's functionality paralel to Squire. Moreover, it is unwanted to have Squire override already existing information in a Mailcow environment that has already had some data, like aliases, set up. Hence, Squire is very "picky" in what it will edit, add, or remove.

When Squire adds any item to Mailcow, whether that be an alias or an Rspamd rule, it will always leave behind some sort of identifier in that item's field. This identifier is always of the form `[MANAGED BY SQUIRE] <description>`, where `<description>` depends on the reason the item was added.

Squire places the identifier in the following fields:
- Alias: Public Comment
- Rspamd Rule: Title

This identifier is not only useful for Mailcow admins to see what items are added by Squire, but is in turn also used by Squire itself. When Squire attempts to modify or delete an already existing item, it will first check for the presence of that identifier. If it is not there, Squire will not modify or delete it, as it must have been added by a Mailcow admin. Notably, this also allows admins to "override" an item created by Squire, simply by editing the item and removing Squire's identifier.

## Aliases
Squire will also not create an alias if a mailbox with the same address already exists in Mailcow.

# Committee Aliases
Each committee (committee, order, or workgroup) in Squire gets their own alias. The alias address is the contact email of the committee, and the goto addresses are the email addresses of all Squire members in that committee. Note this alias **includes members that are not active**. If a committee does not have a contact email, it will not have an alias created. These aliases are **public**.

The example below shows the Mailcow admin, where Squire has created a committee alias for a committee with `boardgames@example.com` as their contact email. This committee has two members.

<img src="alias-committee.png" width="750px" alt="Committee Alias in Mailcow">

# Global Committee Aliases
In order to allow all committees in Squire to be emailed at the same time, Squire creates global committee aliases. These aliases are **internal**; only email addresses within the same domain can send emails to these aliases.

The example below shows the Mailcow admin, where Squire has created a global committee alias. In this case three committees exist within Squire.

<img src="alias-global-committee.png" width="750px" alt="Global Committee Alias in Mailcow">

# Member Alias
In order to email specific sets of members at the same time, Squire introduces member aliases. Member aliases can be either **public or internal**, depending on their configuration in `mailcowconfig.json`. **Only active members** can be present in a member alias. That is, they fulfill _all_ of the following conditions:
- They are not explicitly deregistered.
- They are not "marked for deletion".
- They have an ongoing membership in one of the current active years, or they are an honorary member. If there are no current active years, this condition is skipped. An example active year is shown below.

    <img src="squire-active-year.png" width="750px" alt="An active year in Squire">

The example below shows a member alias.

<img src="alias-member.png" width="750px" alt="Member Alias in Mailcow">

## Opt-in/Opt-out
Members can opt-in or opt-out of each member alias, depending on its configuration in `mailcowconfig.json`. Furthermore, opt-outs can be disabled in this same configuration file. This can be desired when wanting to create an alias for all (active) members in Squire, while still showing them they are subscribed.

Members can opt-in/opt-out on the "email" tab of their settings page in Squire. This tab will be disabled if no connection to Mailcow is set up.

Screenshot

# Rspamd Setting
making things private

# Global setting for signals
signals auto-update

can be disabled with setting

admin status page also allows forced updating


# Setup
mailcowconfig.json
squire/settings_mailcow.py

archive addresses


who can send emails to internal addresses?

ip-whitelist

## Overlap
Members can add any email address to their account. This could cause problems if they, for example, set a member alias address as their email in Squire. Squire protects against this by only allowing each email address to fall in one of the following categories. Higher categories take precedence over lower categories.

1. Member alias address
1. Global committee alias address
1. Committee alias address
1. Member address

