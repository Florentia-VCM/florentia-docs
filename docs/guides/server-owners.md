# For Discord server owners

## Running the setup

Type `/setup` in your server. You need the Discord permission **Manage Server**.
The full steps with screenshots are in [Install Florentia](../getting-started/install.md).

- **Easy Setup** creates the category **🌸 FLORENTIA** with the panel channels and sets their permissions.
- **Custom Setup** lets you choose existing channels. Florentia does not change anything in your server.

The first person who runs `/setup` becomes the **primary owner**. After that, only the primary owner or
the Discord server owner can change the setup.

!!! warning "Keep Manage Roles and Manage Channels on"
    Florentia needs them when you run `/setup` again and for later features. Florentia never changes
    its own permissions.

## The DJ role and the Band role

Give the **DJ role** to everyone who plays as a DJ. Give the **Band role** to the contact person of each
band: one person per band, who answers for the whole band. Only members with one of these roles can use
the Artist Panel, give their availability or be chosen for a slot.

Florentia never gives or removes these roles itself.

### Adding a Band role later

Already set up without a Band role? Run `/setup` again (Easy or Custom Setup), press
**Band role (optional)** and choose or create the Band role, then **Save and finish** (Easy Setup) or
**Finish setup** (Custom Setup). Your channels stay as they are. Florentia then lets the Band role see the
Artist Panel channel by itself.

## Support access

If you need help, you can let the bot Admin into your Owner Panel for a short time:
Owner Panel → **Support access**.

- Only the current Discord server owner can switch it on or off.
- It ends by itself after **2 hours**, and you can end it earlier.
- While it is on, the Owner Panel clearly shows it.

## Your data

Florentia keeps only the data it needs to plan your events. When Florentia is removed from your server,
the data is kept for **30 days**, so nothing is lost if you add the bot back. After 30 days it is deleted
automatically. Details: [Privacy](../privacy.md).
