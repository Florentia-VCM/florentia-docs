# Install Florentia

You need to be the Discord **server owner**, or have the **Manage Server** permission.
The setup takes about two minutes.

## Step 1 – Add Florentia and start the setup

1. Open the invite link and choose your server:

    [:material-discord: Add Florentia to your server](https://discord.com/oauth2/authorize?client_id=1576953616533561408&permissions=268553232&scope=bot+applications.commands){ .md-button .md-button--primary }

2. Leave **all permissions switched on** and press **Authorize**.
3. In your Discord server, type the command `/setup`.

![Type /setup in your server](../assets/images/step1-setup-command.png){ .screenshot }

!!! tip "Keep the permissions on"
    Florentia needs **Manage Channels** and **Manage Roles**, also after the setup. Florentia never
    changes its own permissions. See the [FAQ](../faq.md) if `/setup` asks for a permission.

## Step 2 – Choose your setup type

Choose one of the two options:

- **Easy Setup**: Florentia creates the panel channels for you and sets their permissions. Recommended.
- **Custom Setup**: you choose your own existing channels. Florentia does not change anything in your server.

![Choose Easy Setup or Custom Setup](../assets/images/step2-setup-type.jpg){ .screenshot }

## Step 3 – Configure Easy Setup

Before Florentia creates the channels, choose:

- **DJ role**: the Discord role of your DJs. You can choose an existing role, or press **Create new DJ role**.
- **Band role (optional)**: a role for the contact persons of bands (see step 4).
- **Time zone**: the time zone of your first room. All planning of that room uses it.

Then press **Create channels and finish**.

Florentia creates the category **🌸 FLORENTIA** with `#owner-panel` (only you and server admins can
see it) and `#artist-panel` (also visible to the DJ role and the Band role). Nobody can type in these
channels; the panels work with buttons.

![Easy Setup screen](../assets/images/step3-easy-setup.jpg){ .screenshot }

!!! note
    Florentia never gives the DJ or Band role to anyone. You do that yourself, in Discord.

## Step 4 – Band role (optional)

If your rooms have bands, choose a Band role for their contact persons. Members with this role use the
**Artist Panel** like DJs, and can set a **band name** that is shown instead of their own name.

- **Select the Band role**: choose an existing Discord role.
- **Create new Band role**: Florentia creates a new role.
- **No Band role**: skip this if your rooms do not have bands.

Press **Back** to return to the previous screen.

![Band role screen](../assets/images/step4-band-role.jpg){ .screenshot }

## Step 5 – Setup complete

Florentia posts the **Owner Panel** in `#owner-panel`, the **Artist Panel** in `#artist-panel` and the
**Manager Panel** in `#manager-panel`.

The **Permission report** shows which permissions Florentia needs and which ones you can safely
switch off. You decide yourself in **Server Settings → Roles → Florentia → Permissions**.

![Setup complete with the permission report](../assets/images/step5-setup-complete.jpg){ .screenshot }

The first person who runs `/setup` becomes the **primary owner**. After that, only the primary owner
or the Discord server owner can change the setup.

**Next:** press **Set up my room** → [Set up your room](your-room.md).
