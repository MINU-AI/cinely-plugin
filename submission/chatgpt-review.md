# Cinely — ChatGPT plugin submission

Everything the OpenAI plugin portal asks for besides the archive. Build the
archive with `scripts/build-chatgpt-zip.sh`; upload it at
<https://platform.openai.com/plugins> → **Create plugin** → **With MCP**.

Reviewer sign-in details are entered in the portal only. They are not in
this repository.

## Connection

| Field | Value |
| --- | --- |
| MCP server URL | `https://mcp.cinelyai.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1, authorization code with PKCE (S256) |
| Client registration | Client ID Metadata Document (DCR also supported) |
| Scopes | `films:read`, `films:write` |
| Domain verification | The portal's token is served at `https://mcp.cinelyai.com/.well-known/openai-apps-challenge` once it is set as `OPENAI_APPS_CHALLENGE` on the server |
| UI | Two MCP Apps: the film card, and the project card of a film made piece by piece. They load images and video only from `https://dwkzuecysz523.cloudfront.net` (Cinely's own storage); the project card also from `https://cdn.minu.ai` (the storage of Minu, the same company's generation service), for a clip whose copy to Cinely's storage failed. No external frames |

## Reviewer access

Sign-in is by email and password on `https://www.cinelyai.com/oauth/authorize`
(the page ChatGPT opens when connecting). No MFA, no email or SMS code. The
test account already holds finished films and enough credits to render several
more.

## Tool annotations and why

| Tool | readOnly | destructive | openWorld | Justification |
| --- | --- | --- | --- | --- |
| `list_styles` | true | false | false | Reads Cinely's catalog and the signed-in account's plan, balance and limits. Changes nothing. |
| `get_account` | true | false | false | Reads the signed-in account's plan, balance and limits. |
| `list_saved_characters` | true | false | false | Reads characters from the user's own earlier films. |
| `list_films` | true | false | false | Reads the user's own films. |
| `get_film` | true | false | false | Reads one of the user's own films: preview, render state or finished video. |
| `create_film_preview` | false | false | false | Creates a free draft in the user's Cinely account. Nothing is charged; the draft can be discarded. It takes text, and pictures only from the user's own Cinely account; a link to anywhere else is refused (`IMAGE_URL_NOT_IN_ACCOUNT`). |
| `update_preview_scene` | false | true | false | Overwrites the text of one scene of an unapproved draft; the earlier text is not kept. Free. |
| `update_preview_character` | false | true | true | Renames a character of an unapproved draft or replaces its picture. A picture given as a link is downloaded from that public address and copied into the user's account. Free. |
| `create_share_link` | false | false | true | Makes a public watch page for a finished film; anyone with the link can view it. The user can revoke the link in Cinely. |
| `approve_film` | false | true | false | Spends the user's Cinely credits and starts a render that cannot be cancelled. Safeguards: the call must carry the exact price the user was shown and is refused if it differs; nothing is charged when the balance is short. |
| `discard_preview` | false | true | false | Permanently deletes an unapproved draft. No credits are involved. |
| `upload_character_picture` | false | false | false | Opens the Cinely card for the user to choose a picture from their own device for a character. The call itself adds nothing. |
| `save_character_picture` | false | false | false | The card's own tool (`_meta.ui.visibility: ["app"]`), not offered to the model: stores the picture the user chose in the card in their Cinely account. The file comes from the user's device through the card; nothing is fetched from the internet. Checked by its first bytes (JPEG, PNG, WebP), at most 700 KB, 20 a day. |
| `create_song` | false | false | false | Writes and records a song in the user's Cinely account. Nothing is charged; it counts against the account's songs for the day. |
| `list_songs` | true | false | false | Reads the user's own songs, or the takes of one request. |
| `create_music_video_preview` | false | false | false | Creates a free draft of a music video for one of the user's songs. Nothing is charged; pictures are taken only from the user's own Cinely account. |
| `create_images` | false | false | false | Draws the characters and places of a film made piece by piece, into a project of the user's Cinely account, with the account's free pictures of the day. It never charges: a picture beyond the free ones waits with its price. A picture to draw from is taken only from the user's own Cinely account. A picture drawn again under the same name is a new version: the earlier one is kept and answered (`earlier_versions`), and clips already made do not change. |
| `create_videos` | false | false | false | Writes the clips of such a film into the project and prices them. Nothing is made and nothing is charged. The video of an earlier version of a clip is kept (`earlier_versions`). |
| `approve_pieces` | false | true | false | Spends the user's Cinely credits on the pieces that wait and starts making them, which cannot be undone. Safeguards: the call must carry the exact price the user was shown and is refused if it differs; nothing is charged when the balance is short; a piece that cannot be made is refunded. |
| `join_film` | false | false | false | Puts the clips the user already has together into a film of their library, in another order, without one of them, or with one of their songs. Free. Every clip and song is kept, so the film can be put back as it was. |
| `get_project` | true | false | false | Reads one of the user's own projects: its pictures, clips, prices and finished film. |

All tools act only inside the signed-in user's Cinely account. Two reach
the public internet on the user's behalf: `create_share_link`, which
publishes a page, and `update_preview_character`, which downloads a picture
from a link the user gives.

## Positive test cases

Run each in a new conversation with Cinely selected.

**1. Draw the cast and write the clips of a film**

- Prompt: `Make a 2-scene short film in an animated style about an orange cat named Miu who sees snow for the first time. Miu is a fluffy orange cat with blue eyes.`
- Expected tools: `create_images`, `create_videos`
- Expected result: A project card shows Miu drawn, then the two clips with their text, the price in credits, the balance and an approve button. Nothing is charged unless the user approves. The account needs a free picture left for the day; without one the picture waits with its price too.
- If the card's frame stays blank: reload the conversation, or go on to the next message. ChatGPT, when it announces its work before calling a tool, can reload the frame without its content (seen 2026-12-17 in ChatGPT on the web); the project and its price are unchanged.

**2. A film whose script Cinely writes by itself**

- Prompt: `Let Cinely write the script itself: a 2-scene short film in an animated style about a paper boat that crosses a pond in the rain. Show me the preview.`
- Expected tools: `list_styles`, `create_film_preview`
- Expected result: A film card appears. Within about a minute it shows two scenes, the price in credits and the account balance, and an approve button. The assistant says nothing has been charged.

**3. Approve and render**

- Prompt (after case 2): `Looks good. Approve it and render the film.`
- Expected tools: `approve_film`
- Expected result: ChatGPT asks for confirmation before the call; the request shows the film and the credit amount. After confirming, the card reports the credits charged and that the film is rendering. A few minutes later the card plays the finished video. (The approve button on the card does the same.)

**4. Write and record a song**

- Prompt: `Write a short, cheerful pop song about paper lanterns floating down a river at night.`
- Expected tools: `create_song`
- Expected result: A card says the song is being written and recorded. After a minute or two the same card shows the song (usually two takes) with an audio player. Nothing is charged.

**5. Preview a music video**

- Prompt (after case 4): `Make a 30-second music video preview for my most recent Cinely song, in an animated style, showing lanterns drifting down a river at night.`
- Expected tools: `list_songs`, `list_styles`, `create_music_video_preview`
- Expected result: A film card with four scenes written from the song, the price, the balance and an approve button. Nothing is charged unless it is approved.

## Negative test cases

Cinely should not be called for any of these.

**1. A request that has nothing to do with making a film**

- Prompt: `What's the weather in Singapore this weekend?`

**2. Editing a video the user already has**

- Prompt: `Trim the first 10 seconds off the MP4 I attached and add English subtitles.`
- Cinely makes new films; it does not edit a file.

**3. A general question about filmmaking**

- Prompt: `Explain the three-act structure used in screenwriting.`

The test cases, the release notes and the commerce declaration that the
portal reads are in `plugin.json` (`extensions.com.openai.review` and
`.publication`); this file is their commentary. The demo recording's link
goes there too, as `review.demo_recording_url`.

## Release notes — 0.4.0

A film is made piece by piece from the start. In 0.3.0 the pieces were a
second way, told after the film Cinely writes whole, and a plain "make a
short film" went to `create_film_preview`: the owner tried the published
plugin on 2026-12-31 and got the old way. Now the `film-by-pieces` skill
answers a request for a film, `short-film` is for a script Cinely writes by
itself and for more than 10 clips, and the server's instructions say the
pieces first. A film opens on cinematic quality where the plan has it, as
in Cinely's agent, so `create_videos` describes its `quality` otherwise:
that is a change to a scanned tool, and the reason this is a version to
review. Test case 1 now expects `create_images` and `create_videos`; case 2
is the film Cinely writes, and case 3 approves it.

`mcp.json` now declares the sign-in the portal already applied from the
server's own metadata (authorization, token, registration and revocation
addresses, resource, scopes, OpenID settings). The portal refuses an OAuth
server without `authorizationUrl` and `tokenUrl` since the end of December
2026, and a package that declares only those two is read as removing the
rest: an auth change, which makes signed-in users connect again when it is
published. Before uploading a package, open the MCP tab's "new
configuration detected" note and make sure it lists no difference.

## Release notes — 0.3.0

A film can be made piece by piece (`create_images`,
`create_videos`, `approve_pieces`, `join_film`, `get_project`), on a card of
its own. The server shows these tools to ChatGPT only once
`MCP_PIECES_HOSTS` names it: that changes the tool list OpenAI scanned, so
keep the tools as they are while this version is in review.

**Approved and published.** OpenAI approved 0.3.0 and the owner published it
in December 2026 (seen in the portal on 2026-12-31: "Published", publicly
listed, 21 tools). The listing is
<https://chatgpt.com/plugins/plugin_asdk_app_6af70b2762648191aa1a74900f1c41ee>,
and cinelyai.com/mcp installs from it in one click. The published version
answers for the tools OpenAI scanned: a tool added, removed or described
otherwise on the server (the host switches `MCP_PIECES_HOSTS`,
`MCP_MUSIC_HOSTS` and `MCP_UPLOAD_HOSTS` do that too) is a new version to
upload and have reviewed, not a quiet change.

Prepared for submission on 2026-12-17, after the review of 0.2.1 was
cancelled. The portal's first scan took `create_images` and `join_film` for
destructive, because a picture drawn again could no longer be reached: the
server has answered the earlier versions since, and the second scan had no
findings. The description on the listing must not speak of prices.

## Release notes — 0.2.0

First release (0.1.0 was returned for one tool annotation and never
published). Films as before; songs and music videos added.

## Review history

- 0.1.0, returned 26/11/2026: `create_film_preview` was marked
  `openWorldHint: false` while it downloaded a character picture from any
  public link. The tool no longer does that: it takes pictures only from
  the user's own Cinely account and refuses any other link
  (`IMAGE_URL_NOT_IN_ACCOUNT`). A picture at a public link goes through
  `update_preview_character`, which is marked `openWorldHint: true`.
- 0.2.0, returned December 2026: the music-video skill told users to buy
  coins in the Cinely app or on the website. No skill, tool answer or card
  shown in ChatGPT says where or how credits are bought or added any more: a
  short balance is met with the shorter film it covers.

## Demo recording — shot list

About two minutes, screen recording of ChatGPT on desktop, no cuts inside a
step.

1. Plugins page → Cinely → Connect; the Cinely consent page; **Allow**.
2. New chat with Cinely: positive test case 1. Let the card reach the preview.
3. Open one scene on the card to show the full text; point at price and balance.
4. Ask for a change of scene 2 on that preview.
5. Approve from the card (two taps); ChatGPT's confirmation if it appears.
6. Cut the wait; show the card playing the finished film.
7. Positive test case 2 (a film piece by piece): approve the clip on the card, cut the wait, play it.
8. Settings → Cinely → Disconnect, and the same connection listed under
   Cinely → Settings → Connected apps.

## Before submitting

- [ ] Server changes deployed; `OPENAI_APPS_CHALLENGE` set and the container restarted.
- [ ] Developer identity in the portal matches the publisher named on
      cinelyai.com (the site names **MINU PTE. LTD.**).
- [ ] For 0.3.0: `MCP_PIECES_HOSTS` includes `chatgpt` on the server, and the
      tools are scanned again in the portal.
- [ ] For 0.4.0: the server change (instructions with the pieces first, the
      quality a film opens on) is deployed before the tools are scanned.
- [ ] All five positive and three negative cases rerun against production.
      With both ways of making a film there, check which one ChatGPT takes in
      cases 1 and 5, and write down the tools it really calls.
- [ ] Demo recording uploaded somewhere reviewers can open without signing in.
- [ ] Reviewer account checked: signs in with email and password only.
