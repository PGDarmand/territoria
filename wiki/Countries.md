# Countries

A country has a name, a color, a flag, a description, members, land, a bank, a shared chest and a research level.

## The country menu

The tabs are grouped:

| Group | Tabs |
|---|---|
| People | **Overview**, **Members** |
| Growth | **Bank**, **Research** |
| World | **Diplomacy**, **Territory**, **Rentals** |
| Organisation | **Roles**, **Settings** |

The status bar at the bottom always shows the vital signs: claims, members, bank, level and power.

## Overview

Your country at a glance: flag, description, key numbers, the latest events and the **Home** teleport button.

## Board

The **Board** tab holds up to five pinned **announcements** (roles with *Change settings* post and remove them;
online members get them in the chat) and the **weekly goals**: claim new land, play together, fill the bank and
welcome a new member. Each goal reached before Monday pays `goal_reward` into the bank.

## Settings

Members with the *Edit settings* rule can change:

- the **color** (used for the land on maps, the name tag and the menu accent);
- the **flag** (see [Flags](Flags.md));
- the **description** and other texts;
- the land **flags**:

| Flag | Effect |
|---|---|
| PvP | Players can fight inside your land |
| Explosions | TNT and creepers can break blocks in your land |
| Fire spread | Fire can spread inside your land |
| Open to everyone | Anyone can join without an invitation |
| Recruiting | Shown as recruiting in lists |

## Name tags, chat and TAB

The country name shows before member names above heads, in the chat and in the TAB list. The tag in chat can be
turned off by the server (`chat_tags`) or by each player for themselves (personal settings → Country tags in
chat). Members can talk privately:

- `/cc <message>` sends one message to the country;
- the **Country chat** toggle (personal settings) or `/country chat` sends all your messages to the country.

A personal **sidebar** with the country info can be turned on in the settings (or `/country sidebar`).

## Several countries

The server decides how many countries a player can belong to at once (`max_countries`, 1 by default). Server
countries don't count, and admins have no limit. With room for more, or more than one country, click your flag at
the left of the tab bar:

- pick the country the menu, the commands, the country chat and your name tag act for (`/country switch <country>`
  does the same);
- **+ Found or join a country** shows the found / rentals / warps pages; **← back** returns to your country.

Your countries must all be **allied** with each other, so nobody is ever on both sides of a war:

- you can only join a country allied with every country you're already in (the same goes for invitations);
- a country you found while already in others starts allied with them;
- countries that share members can't end their alliance, become enemies or go to war.

Admins and server countries are exempt. You are a full member of each country: you pay each one's tax, and its
land rules apply to you in its land.

## Leaving and disbanding

- Any member can leave (Settings, or `/country leave`).
- The leader can **disband** the country. This deletes it and frees all its land; the country chest goes back to
  the leader.
- The leader can hand over leadership from **Members** (crown button).

## Ranking

The **Ranking** page sorts every country by **Worth**, **Claims**, **Members**, **Bank**, **Power**, **Level** or
**Age**. Hover a column title to see what it counts. *Worth* adds the bank, the money in the country chest, the
research bought and the value of the land.
