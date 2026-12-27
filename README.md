# mod-autonomous-altbots

Fork of [mod-autonomous-altbots](https://github.com/Gutwormy/mod-autonomous-altbots) by Gutwormy, which lets the server play a player's offline characters as bots. This fork needs no core patches and adds parties, dungeons, and multibox help.

<!-- screenshot: Five autonomous characters questing together as a party (docs/mod-autonomous-altbots.png) -->

- Turn your own characters on or off with `.autoalt start` and `.autoalt stop`.
- Up to five autonomous characters quest as a party and queue for dungeons.
- A player's own bots copy their quest turn-ins, vendor trips, and guild bank use.
- Restock trips to a guild hub, and optional bots that hunt PvP-flagged players.

## Install

Clone into your AzerothCore source: `git clone https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-autonomous-altbots modules/mod-autonomous-altbots`, re-run CMake, and rebuild. Copy `conf/mod_autonomous_altbots.conf.dist` to `mod_autonomous_altbots.conf`.

Requires the [Tofu Worldview fork of mod-playerbots](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-playerbots). Dungeons need the [Tofu Worldview fork of mod-dungeon-clear](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-dungeon-clear).

License: GPL-2.0. Maintained for [Tofu Worldview](https://github.com/Tofu-Worldview-AzerothCore).
