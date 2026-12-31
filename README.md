# Cinely for Claude and ChatGPT

Make short AI films and series from a conversation. Describe a story, and
[Cinely](https://www.cinelyai.com) writes the script, prepares the
characters, shows you a preview, and renders the film when you approve it.

Cinely is open to everyone with a Cinely account, in Claude and in ChatGPT.

The plugin has two parts:

- the **Cinely connector**, a remote MCP server at
  `https://mcp.cinelyai.com/mcp` that you sign in to with your Cinely
  account;
- **skills** that teach the assistant how to run a film from idea to finished
  video, and a song to its music video: `short-film`, `film-by-pieces`,
  `series-episode` and `music-video`.

## Install

**ChatGPT:** open
[Cinely in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6af70b2762648191aa1a74900f1c41ee),
install it, and sign in with your Cinely account. Then type `@Cinely` in a
chat and describe the film you want.

**Claude (chat) and Cowork** — plugins need a paid Claude plan:

1. Go to **Customize → Plugins → Add → Add marketplace** and enter
   `MINU-AI/cinely-plugin`.
2. Install **Cinely**.
3. Open the plugin's **Connectors** tab, connect **Cinely**, and sign in.

**Claude Code:**

```
/plugin marketplace add MINU-AI/cinely-plugin
/plugin install cinely@cinely
/mcp
```

`/mcp` opens the sign-in for the Cinely connector.

**Free Claude plan, or any other MCP client:** add
`https://mcp.cinelyai.com/mcp` as a custom connector. You get the same
tools without the skills. In Claude,
[this link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cinely&connectorUrl=https%3A%2F%2Fmcp.cinelyai.com%2Fmcp)
opens **Add custom connector** with the name and the address filled in:
press **Continue**, then sign in with your Cinely account.

## Use it

Ask for a film in your own words:

- "Make a short film about a lighthouse keeper who finds a message in a
  bottle. Anime style, four scenes."
- "Here is my script. Film it as written, in landscape."
- "Add a second episode to my dragon series: they reach the storm."
- "Draw my two characters first, then film them in three clips. I want to
  see each one."

A film is made piece by piece, the way Cinely's own agent makes one: the
assistant has each character and place drawn, writes every clip for you to
read, tells you the price in credits, and makes the clips only after you
say yes. They are put together into one film in a few minutes, and you can
change a single clip afterwards without making the others again. Ask that
Cinely write the script itself and you get the whole film as one preview
to approve instead. The finished film stays in your Cinely library, in the
app and on the web.

## What it can do

| Tool | What it does |
| --- | --- |
| `list_styles` | Styles, genres, prices per scene, and your balance and limits |
| `get_account` | Your plan and credit balance |
| `list_saved_characters` | Characters from your earlier films, and pictures you added |
| `upload_character_picture` | Opens a card where you choose a picture from your device for a character |
| `list_films`, `get_film` | Your films and the state of each one |
| `create_film_preview` | Writes the script and prepares the cast, free |
| `update_preview_scene`, `update_preview_character` | Edit a preview, free |
| `approve_film` | Charges the credits and renders the film |
| `discard_preview` | Deletes a preview you do not want |
| `create_share_link` | Makes a public page for a finished film |
| `create_images` | Draws the characters and places of a film made piece by piece, with the free pictures of the day |
| `create_videos` | Writes and prices its clips, free |
| `approve_pieces` | Charges the credits and makes what you approved |
| `join_film` | Puts the clips together again: another order, a clip left out, a song over it. Free |
| `get_project` | Every picture and clip of it, with its state and price |
| `create_song`, `list_songs` | Writes and records a song (two takes, free); your songs. |
| `create_music_video_preview` | Plans a music video for one of your songs and writes its scenes, free. |

## Credits

Films are paid for with the credits of your Cinely account, the same ones the
app and the website use. A preview is free. Credits are charged once, when you
approve a preview, and the amount is the one you were shown. In a film made
piece by piece you approve the clips the same way, a changed clip is the only
one charged again, and a clip that cannot be made costs nothing.

## Privacy Policy

Full policy: <https://www.cinelyai.com/privacy>

**What is collected.** To make a film, the connector sends Cinely the story
text, the character names, descriptions and picture links you give in the
conversation, and the choices you make (style, length, quality). It reads
from your Cinely account your plan, credit balance, films and saved
characters, to show them to you in the chat.

**How it is used and stored.** That data is used to write, preview and
render your films and is stored in your Cinely account like any film made
in the app. Character pictures given as links are copied to Cinely's
storage so the film can be rendered. The connector does not read the rest
of your conversation, your assistant's memory or your files.

**Third parties.** Story text and character pictures are processed by the
AI providers Cinely uses to write and render films, as described in the
full policy.

**Retention.** Films and previews stay in your Cinely account until you
delete them; the full policy covers account deletion.

**Your controls.** You connect by signing in to Cinely and approving the
access; you can disconnect at any time from your Cinely settings or from
Claude or ChatGPT, which ends the access immediately.

**Contact.** <support@cinelyai.com>

## Support

Questions about a film, credits or your account: <support@cinelyai.com>.
Problems with this plugin: open an issue in this repository.

## License

MIT — see [LICENSE](LICENSE). The license covers the files in this
repository; Cinely's service is governed by its
[terms](https://www.cinelyai.com/terms).
