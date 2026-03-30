# telegram-telethon

Telegram CLI powered by [Telethon](https://codeberg.org/Lonami/Telethon) — pure Python 3 MTProto.

## Install

```bash
bash scripts/install.sh
```

This creates a virtual environment, installs Telethon, and sets up `tgctl-telethon` in `~/.local/bin/`.

## Usage

```bash
export TELEGRAM_API_ID=your_api_id
export TELEGRAM_API_HASH=your_api_hash

tgctl-telethon login                    # Login (phone + code + optional 2FA)
tgctl-telethon me                       # Show current user
tgctl-telethon send <chat> <message>    # Send message
tgctl-telethon chats [limit]            # List chats
tgctl-telethon history <chat> [limit]   # Chat history
tgctl-telethon search <query>           # Search chats/users
tgctl-telethon listen [--chat id]       # Listen for messages
```

## All Commands

### Messaging
`send` `sendfile` `forward` `edit` `delete` `pin` `unpin` `read` `typing` `callback` `download`

### Search & Browse
`chats` `history` `search` `search-msg` `contacts` `members` `chatinfo` `resolve` `resolvephone`

### Group & Channel
`creategroup` `createchannel` `join` `leave` `kick` `invite` `editadmin` `startbot`

### User & Account
`login` `logout` `me` `updateprofile` `setstatus` `block` `unblock` `listen`

## Multi-Account

```bash
tgctl-telethon --profile work login
tgctl-telethon --profile work me
```

## Security

- Credentials via environment variables only
- Sessions stored locally in `~/.tgctl-telethon/`
- Login requires interactive user input
- Communicates only with official Telegram servers

## License

MIT
