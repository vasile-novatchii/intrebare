# Dating chooser

A playful one-page date invitation in Romanian. It works on phones, tablets and computers, and needs no installation or build step.

**Live page:** https://vasile-novatchii.github.io/dating-chooser/

## How it works

1. **Envelope.** The page opens on a snowy village with a sealed envelope. Tapping it starts the music.
2. **Question.** There are two buttons. "Nu" runs away from the cursor or finger and always stays below the yes button. Five seconds after the first try, a tooltip appears under it.
3. **Yes.** Fireworks and confetti go off, the village turns to night, and a Telegram message is sent to the page's owner.

Stickers with short phrases float around the first two screens and fade out after the yes.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page: text, styles, artwork, fonts, music and code |
| `README.md` | This file |

The Telegram messages go through a small Cloudflare Worker, which is kept outside this repository.

## Change the text

Open `index.html` and find `const CONFIG` near the top. Edit only the text between the quotes.

| Setting | What it changes |
|---|---|
| `herName` | Name in the greeting on the first screen. Empty means no name |
| `question` | The question |
| `optionA`, `optionB` | The yes and no buttons |
| `noTip` | Tooltip under the no button |
| `yesTitle`, `yesText` | Text on the last screen. `\n` starts a new line |
| `sign` | The snowman's sign on the last screen |
| `words` | Sticker phrases, each with a face: `happy`, `love`, `laugh`, `wow`, `wink` or `meh` |
| `wordsOpen`, `wordsAsk`, `wordsNo`, `wordsYes` | What the girl in the picture says at each moment |
| `sentText` | Note shown once the Telegram message has been sent |
| `notify` | Address of the Cloudflare Worker. Empty means no automatic message |
| `telegram` | Username for a backup button, shown if sending fails or `notify` is empty. Empty means no button |
| `reply` | Message already written in the chat when the backup button is used |

The browser tab title and the link preview text are in the `<title>` and `<meta>` lines above `CONFIG`.

## Publish

1. Upload `index.html` to the `main` branch. The name must be exactly `index.html`.
2. Go to **Settings → Pages** and choose **Deploy from a branch**, then **main** and **/ (root)**.
3. Wait a minute or two. Each new commit to `main` updates the page.

If the old version still shows, open the page in a private tab.

## Telegram messages

The page tells the Worker when the yes button is tapped, and the Worker sends the message through a Telegram bot. The Worker needs two secrets, added in Cloudflare under **Settings → Variables and Secrets**:

| Secret | Value |
|---|---|
| `BOT_TOKEN` | The bot's token from @BotFather |
| `CHAT_ID` | The chat that receives the messages |

To check the setup, open the Worker's address in a browser. It should say "Ready".

**Never put the bot token in this repository.** If it leaks, send `/revoke` to @BotFather to get a new one.

## Good to know

- **Sound:** browsers block sound until the first tap, so the music starts with the envelope.
- **Animations:** the page shows fewer animations if the device is set to reduce motion.
- **Search engines:** the page asks not to be listed, but anyone with the link can open it.
- **Every yes sends a message,** including your own when testing.

## Credits

- **Fonts:** Kaushan Script and Merienda, under the SIL Open Font License.
- **Artwork:** drawn in code for this page.
- **Music:** ["Romance Love Background Music"](https://pixabay.com/music/modern-jazz-romance-love-background-music-583284/) by alex-morgan, used under the [Pixabay Content License](https://pixabay.com/service/license-summary/).
