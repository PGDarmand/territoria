# Admin tools

Players with `territoria.admin` see a **hammer** at the bottom of the menu rail, above Settings.

## Panel sections

| Section | What's inside |
|---|---|
| Economy | Pick the money source in plain words (items, Vault, command bridge) and its options |
| Costs | Creation cost, claim cost, upkeep, max tax |
| Countries | Member and claim limits, claim distance, connected claims, markers, warps, chest size, treasury blocks, plot rent length |
| Power | Claims per active member, active days |
| Research | Number of levels, cost and its growth, members and land needed, rewards (claims, warps, member slots) |
| Role rules | **Locked rules**: click a rule to hide it from every country's Roles page; it then works as in a new country |
| Wars | War length, raiding, **what raiders may do** (one chip per land rule), raid explosions, capture time |
| Teleport | Home warm-up and cooldown |
| Server | Discord webhook, BlueMap web map |
| Moderation | Your tools (bypass, unclaim your chunk, reload) and every country: set bank or level, teleport, give your chunk, end wars, delete, open its panel, make it a server country |
| Logs | The moderation history, newest first |

Every setting is checked on the server. **Save** writes `config/territoria-server.json`.

## Moderation log

Foundings, disbands, claims, wars, bank withdrawals and admin commands are logged, in the **Logs** section,
`/territoriaadmin logs` and `<world>/territoria/moderation.log`.

## Running a country's panel

**Open its panel** (or `/territoriaadmin manage <country>`) opens that country's menu with the leader's rights,
without joining it: you don't appear in its members and don't pay its tax. You can run several countries this way
and switch between them with the flag at the left of the tab bar, where **Give back the panel** ends it. Admins
also have no limit on the countries they found.

## Server countries

**Server country: on** (or `/territoriaadmin servercountry <country> true`) turns a country into land run by the
server, for the spawn or towns: it can't be at war (its wars end), pays no upkeep, has no claim limit, stays out of
the ranking and shows as *Server land* on the map. It is still run from its panel like any country.

## Importing FTB Chunks

Moving from FTB Chunks? `/territoriaadmin import ftbchunks` reads its save files in the world folder (FTB Chunks
doesn't need to be installed) and tells how many teams and chunks it found. `/territoriaadmin import ftbchunks
confirm` turns each team into a country led by its owner, with its members and claims; chunks already owned by a
country are skipped. Back up the world first.

## Bypass

**Bypass: ON** (or `/territoriaadmin bypass`) lets you build and open everything in every claim until you turn it
off or log out.
