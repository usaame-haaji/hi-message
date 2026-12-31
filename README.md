# HiMessage

A Discord bot that lets server members send messages without showing their name.

A host opens a session, members press a button and write, and the host chooses what the channel sees. The bot speaks Somali.

**[Try it on its page](https://usaamehaaji.pages.dev/hi-message/)**

![The page of HiMessage, with a member, the host and the channel](docs/screenshot.png)

## How a session works

1. The host types `?himassage` in a channel. The bot posts a panel with a button.
2. Members press the button and write. Each message goes to the host in a private message.
3. The host types `?next` to show the next message in the channel, without a name.
4. The host types `?jooji` to end the session.

## Commands

| Command | Who | What it does |
| --- | --- | --- |
| `?himassage` | Anyone | Starts a session in this channel |
| `?next` | Host | Shows the next message in the channel |
| `?queue` | Host | Previews the waiting messages in private |
| `?skip` | Host | Drops the next message without showing it |
| `?reset` | Host | Empties the queue |
| `?tiro` | Anyone | Counts waiting and shown messages |
| `?jooji` | Host or moderator | Ends the session |
| `?vc`, `?vc off` | Anyone | Plays radio in your voice channel, or leaves |
| `?clear <n>` | Moderator | Deletes up to 100 recent messages |
| `?ping` | Anyone | Shows the bot's speed and uptime |
| `?tilmaan` | Anyone | Lists the commands |
| `?caawin` | Bot owner | Lists the servers the bot is in |

## Set it up

You need Node.js 18 or newer and a bot from the [Discord Developer Portal](https://discord.com/developers/applications), with **Message Content Intent** turned on.

```bash
git clone https://github.com/usaame-haaji/hi-message.git
cd hi-message
npm install
cp .env.example .env   # then add your token and your Discord ID
npm start
```

The bot needs these permissions: View Channels, Send Messages, Embed Links, Manage Messages, Connect and Speak.

## Privacy

Members and hosts never see who sent a message. The bot does save the sender's Discord ID next to each message in `data/messages.json`, so **whoever runs the bot can look it up**. Tell your members this. The `data` folder and `.env` are left out of Git.

## How it is organised

```
index.js             Starts the bot and routes commands
src/commands/        One file for each command
src/interactions/    The button and the message form
src/lib/db.js        Sessions, messages and waiting times, saved as JSON
src/lib/vcManager.js Voice and radio
```

## License

[MIT](LICENSE)
