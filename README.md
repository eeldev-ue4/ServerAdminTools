# ServerAdminCore Tools 1.0.0

Three small programs that run next to a dedicated server that uses the ServerAdminCore plugin (version with the ServerAdminCoreRemote module). They are free to use and are not part of the plugin itself.

| Program | What it does |
| --- | --- |
| `watchdog` | Starts and supervises the server, restarts it after crashes, runs scheduled restarts with an in-game countdown, and can update the server through SteamCMD. |
| `discordbot` | Posts the admin log and join/leave messages to Discord, bridges chat both ways, and gives admins slash commands such as /kick, /ban and /restart. |
| `panel` | A small web page with the player list, live feed, admin log, bans and a console. |

Windows programs are in `windows/`, Linux programs in `linux/`. Each program is a single file with no installer and no runtime to install.

## 1. Enable the remote features in the plugin

In `DefaultGame.ini` of your server project:

```
[/Script/ServerAdminCoreRemote.ServerAdminCoreRemoteSettings]
bRconEnabled=True
bApiEnabled=True
```

* RCON needs a password of at least 16 characters. It is never read from the ini file. Pass `-RconPassword=...` or set the environment variable `SERVERADMINCORE_RCON_PASSWORD`.
* The REST API (port 27021) and the WebSocket event stream (port 27022) use API tokens. Create one in the server console or over RCON:

```
token create panel Moderator 90d
```

The token is shown once. Use a group that only has the permissions the program needs. List and revoke tokens with `token list` and `token revoke <id>`.
* All three ports listen on 127.0.0.1 only by default. They have no TLS, so keep them on the same machine or behind a VPN or an HTTPS reverse proxy.

## 2. Watchdog

Copy `watchdog/config.example.json` to `config.json` next to `watchdog.exe`, set your server executable, arguments and working directory, then run:

```
set SERVERADMINCORE_RCON_PASSWORD=<at least 16 characters>
watchdog.exe
```

The watchdog passes the same password to the server it starts. Restarts requested from inside the game, over RCON or from the schedule are recognised and are not treated as crashes. Crash loops back off (5, 30, 120 seconds) and stop after `maxCrashesInRow` failures.

Schedule example, restart every day at 04:00 and update through SteamCMD on Sundays at 12:00:

```
"schedule": [
  { "time": "04:00" },
  { "time": "12:00", "days": ["sun"], "update": true }
]
```

Times use the local time of the machine. `restartWarningSeconds` is the in-game countdown before a scheduled restart. SteamCMD updates need the `steam` section (path to steamcmd, app id and install directory).

Press Ctrl+C to stop. The watchdog then shuts the server down cleanly.

## 3. Discord bot

1. Create an application at https://discord.com/developers/applications, add a bot, and turn on **Message Content Intent** under Bot.
2. Invite it with the scopes `bot` and `applications.commands` and the permissions View Channels, Send Messages, Embed Links and Read Message History.
3. Turn on Developer Mode in Discord and copy the server id and the channel ids.
4. Copy `discordbot/config.example.json` to `config.json` next to `discordbot.exe` and fill it in. The secrets can instead be set as the environment variables `DISCORD_BOT_TOKEN` and `SERVERADMINCORE_API_TOKEN`.
5. Run `discordbot.exe`.

Slash commands can be used by members with a role in `adminRoleIds`. If the list is empty, only members with the Administrator permission can use them. What a command may do also depends on the permissions of the API token's group. Set `"debug": true` to see what the bot receives.

## 4. Web panel

```
panel.exe
```

Open http://127.0.0.1:8080 and log in with an API token. Options: `-listen`, `-api` and `-ws` (or the environment variables `PANEL_LISTEN`, `PANEL_API_URL` and `PANEL_WS_URL`). The panel only forwards the routes the page needs and renders player names and chat as plain text. It has no TLS, so for access from other machines use a VPN or an HTTPS reverse proxy.

## Security notes

* Keep tokens and bot tokens secret. If one has been shared by mistake, revoke or reset it.
* The programs are not code signed, so Windows SmartScreen may warn the first time you run them. Compare the files with `SHA256SUMS.txt` to check them.
* Give each program its own token with only the permissions it needs.

See `LICENSE.txt` for the terms of use and `THIRD-PARTY-NOTICES.txt` for the open source components.
