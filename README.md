# Verse Sales Bot

E-mail notifications for sales of the **STUPIDS** collection on [Verse](https://verse.works).

The bot watches the collection's Ethereum contract (`0x00c2…7f1b`) and sends you an e-mail for:

- every **new mint**, which is a primary sale on Verse
- every **transfer**, which is a secondary sale or a withdrawal to another wallet

Each e-mail lists the token number, buyer / sender / receiver addresses, the time, and links to Verse, OpenSea and Etherscan. When the contract supports it, the e-mail also shows the total minted so far (e.g. `42/200`). Several sales in the same block are grouped into one e-mail.

## 1. Get a Gmail app password

1. Turn on 2-Step Verification for your Google account.
2. Go to https://myaccount.google.com/apppasswords, give it a name (e.g. "STUPIDS bot") and click **Create**.
3. Copy the 16-character password (without spaces).

## 2. Deploy on Railway

1. Fork or upload this repository to your GitHub account.
2. In Railway: **New Project → Deploy from GitHub** → choose this repository.
3. In the **Variables** tab, add the values from `.env.example`. At least `MAIL_TO`, `GMAIL_USER` and `GMAIL_APP_PASSWORD` are required.
4. If `TEST_MAIL=true`, the bot sends you a test e-mail on start. Once it arrives, set `TEST_MAIL` to `false`.

## Run locally

```bash
cp .env.example .env   # fill in your values
npm install
npm start
```

Requires Node.js 18 or newer.

## Settings

| Variable | Default | Description |
|---|---|---|
| `MAIL_TO` | — | **Required.** Address that receives the notifications. |
| `GMAIL_USER` | — | **Required.** Gmail address used to send the e-mails. |
| `GMAIL_APP_PASSWORD` | — | **Required.** The Gmail app password from step 1. |
| `CONTRACT` | STUPIDS contract | Contract address to watch. |
| `COLLECTION_NAME` | `STUPIDS` | Name used in e-mail subjects and headers. |
| `TOTAL_SUPPLY` | `200` | Total supply, shown as `minted/total`. |
| `RPC_URL` | `https://ethereum-rpc.publicnode.com` | Ethereum RPC endpoint. |
| `POLL_SECONDS` | `60` | How often to check for new blocks. |
| `NOTIFY_TRANSFERS` | `true` | Set to `false` to get e-mails for new mints only. |
| `START_BLOCK` | current block | Start from an earlier block to catch past sales. |
| `TEST_MAIL` | `false` | Send a test e-mail on start. |
| `TIME_ZONE` | `Europe/Istanbul` | Time zone for the times in e-mails. |
| `STATE_FILE` | `./state.json` | Where the bot remembers the last checked block. |

## Notes

- By default, the bot only reports sales that happen after it starts. Set `START_BLOCK` to include past sales.
- The bot waits 2 confirmations before reading a block, so chain re-organisations don't cause wrong alerts.
- If sending an e-mail fails, the bot does not move past that block. It retries on the next round, so no sale is skipped.
