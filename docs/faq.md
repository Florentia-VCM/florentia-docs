# Frequently asked questions

## `/setup` says "The bot needs the Manage Roles permission"

Florentia is missing a permission it needs, often because it was switched off after an earlier setup.
The easiest fix:

1. Remove Florentia from your server (right-click Florentia in the member list → **Kick**).
2. Add Florentia again with the [invite link](https://discord.com/oauth2/authorize?client_id=1576953616533561408&permissions=268553232&scope=bot+applications.commands). Leave all permissions on and press **Authorize**.
3. Run `/setup` again.

Nothing is lost: your data is kept for 30 days after Florentia is removed, so everything is back when
you add it again.

## Does Florentia give roles to people?

No. You give the DJ role and the Band role yourself, in Discord.

## Do I have to plan every week?

No. Florentia plans the current and the next evening by itself. Every week you only choose the venue
and the artists in the [Manager Panel](guides/manager-panel.md).

## Does Florentia tell my visitors when I cancel?

No. The booked artists get a message, but you make your own announcement for visitors.

## I don't get direct messages from Florentia

Check **Direct messages** in the Artist Panel, and allow direct messages from server members in your
Discord **Privacy settings**. The owner can also have switched artist messages off for the whole server.
