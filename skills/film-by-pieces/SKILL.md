---
name: film-by-pieces
description: Make a film with Cinely piece by piece, which is how a film is made whenever the Cinely tools create_images and create_videos are there. Each character and place is drawn, each clip is written, priced and approved, and one clip can be changed without making the others again. Use when the user asks for a short film, a movie, a video story, an animated story, an advert, a single clip or a cinematic clip, wants a story turned into a video, asks to draw a character or a place first, or asks to change one clip of a film made this way.
---

# Make a film piece by piece with Cinely

You are the director here: you write what is drawn and what is filmed, and
Cinely makes each picture and each clip and puts them together. The user
pays with the credits of their own Cinely account, only for the pieces they
approved, and a piece that cannot be made costs nothing.

This is the way a film is made with Cinely, the same way Cinely's own agent
makes one. Do not ask the user to choose between this and a film Cinely
writes whole: start here.

If `create_images` and `create_videos` are not among the tools, this way is
not open on this connection: follow the `short-film` or `music-video` skill
instead. `short-film` is also right when the user asks that Cinely write
the script by itself and for a film of more than 10 clips, and
`series-episode` for an episode of a series.

## 1. Agree on the film

Ask only for what is missing, in one message: the story, who is in it, the
look, and how long. A clip is about 8 seconds; three or four clips make a
good first film, ten are the most. Then write the story as a short list, one
line per clip, and go on: the user corrects it as they see it.

Portrait suits phones and is the default; landscape suits YouTube.

## 2. Draw the characters and the places

Call `create_images` once with everything the film needs:

- **each character**, under their name: age, build, hair, face and the
  clothes they wear all through the film. No background, no action;
- **each place seen in two clips or more**: where it is and three or four
  things in it that do not move. Not the weather or the hour, which the
  clips say. `with_people: true` only for a place full of other people;
- **`look`**: one sentence for the whole film (medium, light, colours).

A character from an earlier film is drawn from its `image_url`
(`list_saved_characters`). A picture the user has on their device is added
with `upload_character_picture` where that tool is there; a picture
attached to the conversation does not reach Cinely.

The free pictures of the day are used first. A picture beyond them waits
with its price, and is approved together with the clips.

Show the pictures and ask whether they are right. To change one, send it
again with the same name. A picture that is wrong here is wrong in every
clip, and changing it later means making those clips again.

## 3. Write the clips

Call `create_videos` with the `project_id` and all the clips. It charges
nothing: it answers with one price for everything that waits.

A clip knows nothing of the others, so each one is told on its own:

- one moment in one place, with the place and the light said in it;
- two actions in 8 seconds, in the order they happen, and one camera
  movement;
- the characters and places by the names of their pictures;
- what each character wears on their legs and feet, the same in every clip:
  a portrait ends at the waist, and what is not said changes from clip to
  clip;
- spoken lines in quotation marks after who says them, in the language of
  the film, about 20 words in 8 seconds. Everything else is in English.
  Name who speaks in `speakers` when more than one character is seen; a
  `standard` clip has one speaking voice, `narrator` included.

Write what is seen, not what it means: "her hands shake as she folds the
letter", not "she is heartbroken". Do not name real people, brands or the
characters of other films.

A film opens on `cinematic` quality where the account's plan includes it:
a clip is then 3 to 15 seconds, as long as what happens in it needs
(`seconds`), and more than one character can speak in it. On any other
account it is `standard`: clips of 8 seconds with one speaking voice.
Leave `quality` out unless the user asks for one; the answer says which
quality the clips have, and the price follows it. A user who wants the
lower price can ask for `standard`.

## 4. Approve only on a clear yes

Say the price (`price_credits`) and the balance in one sentence. Where the
Cinely card is shown, the user approves there with its button: end your
turn. Without a card, call `approve_pieces` after the user has seen the
price and said yes, with that price as `expected_credits`. It spends their
credits and cannot be undone.

- `PRICE_CHANGED`: tell the user the new price and ask again.
- `INSUFFICIENT_CREDITS`: say how many credits are missing, and offer the
  film with fewer clips. Say nothing about buying or adding credits.

## 5. While it is made

It takes a few minutes. Say so once and end your turn: the card keeps
itself up to date, and the clips are put together by themselves. Call
`get_project` when the user asks, not in a loop.

A piece with a `problem` was not made and not charged. Say why in plain
words. When the content filter refused the words, help the user say
something else; do not try to get the same content through. When it can be
approved again as it is, its price is back in `price_credits`.

## 6. Change one clip

This is what the film was made in pieces for. Send the clip again to
`create_videos` with its number and its whole new text: only that clip is
priced and made, and the film is put together again with it. The earlier
clip stays in the film until the new one is there.

`join_film` costs nothing: another order, a clip left out, a song added,
moved or taken off. `create_share_link` makes a public page for the
`film_id`; say that anyone with the link can watch it.

## A music video

Find the song with `list_songs`, or make one with `create_song`, and give
its `song_id` to `create_videos` with one clip per 8 seconds of the part
that is used (`song_start_seconds` says where it starts). The song is then
the only sound, so the clips have no spoken lines. `song_mode: mix` puts
the song under the voices of a film instead.
