# Reef

A Discord bot for community moderation, giveaways, games and member levels. Built with Node.js and Discord.js, with MongoDB support for persistent data.

## Follow a command through the code

1. Start in [bot.js](structures/bot.js) to see how the client starts.
2. Open the [command handler](structures/handlers/commandHandler.js) and [event handler](structures/handlers/eventHandler.js) to see how modules are registered.
3. Compare [message commands](commands/) with [slash commands](slashCommands/). For a concrete example, follow the [giveaway commands](commands/giveaway/) from start through reroll.

## Explore by feature

| Area | Source |
| --- | --- |
| Community management | [Moderation](commands/moderation/) · [Events](events/) |
| Member activity | [Levels and XP](commands/leveling/) · [Games](commands/games/) |
| Data storage | [MongoDB handler](structures/handlers/mongoDBHandler.js) · [Models](structures/models/) |

This is an earlier project. Review [the dependency versions](package.json) and current Discord requirements before running it. Use a separate test server and keep credentials out of commits.
