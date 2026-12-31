---
name: short-film
description: Have Cinely write the script of a short film by itself and film it whole, from an idea, a synopsis or a finished script. Use when the user asks that Cinely write the script itself, wants a film of more than 10 clips, or when the Cinely tools create_images and create_videos are not there. For any other film, the film-by-pieces skill comes first.
---

# A film Cinely writes by itself

Cinely writes the script, prepares the characters, and renders the film. The
user pays with the credits of their own Cinely account, and only when they
approve a preview. Your part is to gather what the film needs, show the
preview faithfully, and never spend credits the user has not agreed to.

When `create_images` and `create_videos` are among the tools, a film is
made piece by piece: follow the `film-by-pieces` skill. Come here only when
the user asks that Cinely write the script by itself, or for a film of more
than 10 clips.

## 1. Find out what the film is

Ask only for what is missing, in one message:

- **The story**: an idea is enough. Keep the user's own words; do not expand
  a one-line idea into a plot of your own before sending it. If they give a
  finished script, it is filmed as written (see `keep_script` below).
- **The characters**: a name and gender for each, and how each one looks.
  A character from an earlier film (`list_saved_characters`) is cast again
  by its `image_url`; do not describe the looks of a character cast that
  way. When the user has their own picture of a character (a photo of
  themselves, a pet, a drawing), call `upload_character_picture`: the Cinely
  card lets them choose it from their device, and tells you the `image_url`
  it got. Say so and end your turn while they choose; a picture attached to
  the conversation itself does not reach Cinely, so ask them to pick it in
  the card. A new film takes only pictures already in the user's Cinely
  account; a picture at a public link goes to `update_preview_character`
  after the preview is made.
- **The look**: call `list_styles` once and offer a few styles that suit the
  story, not the whole list. Entries marked `locked` are outside the
  account's plan; do not offer them.
- **The length**: scenes are 8 seconds each. Four scenes is a good first
  film. `list_styles` gives the largest film the account can make.

`list_styles` is the only call you need before the preview: it also gives
the price per scene of each quality and the user's credit balance. The user
is asked to allow every tool call, so do not make calls whose answer you
already have.

Leave quality, aspect ratio, genre and language at their defaults unless the
user asks. Portrait suits phones and social apps; landscape suits YouTube.

## 2. Say what it will cost before making the preview

The price is the number of scenes times `credits_per_scene` of the quality
(from `list_styles`; a film opens on `cinematic` quality on a premium
plan and on `standard` on a free one, as in the Cinely app; a user who
wants the lower price can ask for `standard`). Tell the user the price in credits and
their balance (`credits`) in one sentence. If the balance is short, say how
many scenes it covers and offer that film instead. The preview itself is
free; the price is what approving it will charge.

## 3. Make the preview

Call `create_film_preview`. For a finished script set `keep_script: true`
and set `scenes` to the number of scenes in the script.

The call takes up to a minute and normally answers with the finished
preview (`state: preview_ready`). Only when it answers `preview_generating`
do you need `get_film`: tell the user the preview is still being prepared
and call it once, about half a minute later — not again and again.

## 4. Show the preview

From the preview (`state: preview_ready`), show:

- each scene in a sentence or two of your own summary, numbered — the full
  scene text is long, so quote it only when the user asks to read or edit a
  scene;
- each character with its picture (`image_url`) when there is one;
- the price (`price_credits`) and the balance.

Ask whether to make the film or change something first.

Changes are free: `update_preview_scene` rewrites one scene (send the whole
new text of the scene, keeping its SETTING / SHOT layout; the text it had
is not kept), `update_preview_character` renames a character, gives it
another picture (a public image link, or a saved character's `image_url`) or
redraws its portrait. To change the story, the style or the number of
scenes, `discard_preview` and make a new preview.

If portraits are still being drawn, the film cannot be approved yet; check
again shortly.

## 5. Approve only on a clear yes

`approve_film` spends the user's credits and cannot be undone. Call it only
after the user has seen the price and said yes to making the film, and pass
that price as `expected_credits`. If it answers `PRICE_CHANGED`, tell the user
the new price and ask again.

If it answers `INSUFFICIENT_CREDITS`, say how many credits are missing and how
long a film the balance covers, and offer that shorter film. Say nothing
about buying or adding credits.

## 6. Deliver the film

Rendering takes several minutes. Say so once, and call `get_film` when the
user asks or comes back — not in a loop.

- `finished`: give the `video_url`, and show the poster. Offer
  `create_share_link` if they want a page to send to other people; say that
  anyone with that link can watch the film.
- `failed`: say what `get_film` gives as the meaning and the advice, in
  plain words. Do not guess at other causes.
- some scenes left out (`scenes_left_out`): say how many; they can be remade
  in the Cinely app.

## What not to do

- Do not approve a film to "save the user a step".
- Do not invent prices, limits or plan features; they come from
  `list_styles` and from the preview itself.
- If a tool answers `PROMPT_BLOCKED_…`, the story as written cannot be
  filmed. Say which kind of content was the problem and help the user
  rewrite it; do not try to get the same content through in other words.
