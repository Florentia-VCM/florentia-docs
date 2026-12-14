# Welcome to Florentia

Florentia is a Discord bot that plans the evenings of your **3DXChat** club with **DJs and bands**.
The room owner sets up the room once. After that, Florentia plans the evenings by itself, and
the weekly work is simple: choose the venue and the artists.

Everything works with **buttons** in panels. Nobody needs to type commands, except the server
owner once, for the setup.

<div class="grid cards" markdown>

-   :material-rocket-launch: **Getting started**

    Add Florentia to your server and run `/setup`.

    [:octicons-arrow-right-24: Install Florentia](getting-started/install.md)

-   :material-crown: **Room owners**

    Set up your room once, cancel an evening when needed.

    [:octicons-arrow-right-24: Owner Panel](guides/room-owners.md)

-   :material-tune-vertical: **Weekly work**

    Venue and artists for this week's evening.

    [:octicons-arrow-right-24: Manager Panel](guides/manager-panel.md)

-   :material-headphones: **DJs and bands**

    Give your availability and see your schedule.

    [:octicons-arrow-right-24: Artist Panel](guides/artists.md)

</div>

## Words used in this guide

| Word | Meaning |
| --- | --- |
| **Room** | Your club in 3DXChat, as Florentia knows it: a name, a day and start time, a rhythm (every week or every other week) and a number of slots. |
| **Event** (evening) | One evening in your room, for example Thursday 10 December, 19:00–00:00. |
| **Venue** | The room or theme of one evening, for example *Under the Bridge*. Optional. |
| **Artist** | A DJ or a band. |
| **Slot** | One hour of an event, played by one artist. An event has 2 to 6 slots. |
| **DJ role** | The Discord role that makes someone a DJ in Florentia. |
| **Band role** | Optional. The Discord role for the contact person of a band. |
| **Owner Panel** | The panel for room owners: set up once, rarely used. |
| **Manager Panel** | The panel for the weekly work: venue, artists, notifications. |
| **Artist Panel** | The panel for DJs and bands. |
| **Manager** | Optional. A trusted helper who does the weekly work for the room owner. |

## Times and time zones

Every room has a time zone. The room owner plans in that time zone. Everyone else sees all times
in **their own local time**: Discord shows the times for each reader, so a DJ in New York and a DJ
in Amsterdam both see the right time for themselves.

## Planned events

Florentia always keeps two events planned for your room: the current one and the next one.
When an event is over, Florentia adds the next date by itself, on your room's day and time.
You never need to create events every week.
