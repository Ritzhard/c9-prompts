# Citadel Nine prompts

A page for copying Citadel Nine image prompts into an image generator with one click. It holds 828 prompts and 475 event outfits.

**Open the page: https://ritzhard.github.io/c9-prompts/**

## Using the page

- Press **Copy** on a card, then paste into the other site. You get the whole prompt, from FORMAT to the last line.
- **Copy next** copies the next prompt you haven't used yet, so you can work through a list without searching.
- Press a name to read the prompt first. Each section there has its own copy button.
- Copied prompts get a tick. Ticks are saved in your browser on that device only.

## Changing the prompts

The page reads the files in [`prompts`](prompts) each time it opens, so there is nothing to rebuild. A change takes a minute or two to show up.

- **Fix one prompt:** open its file in `prompts`, press the pencil, make the change and commit.
- **Replace a file:** upload the new file to `prompts` under the same name.
- **Add a file:** upload it to `prompts`, then add a line for it to [`prompts/list.txt`](prompts/list.txt).

Keep this layout in every file, because the page uses the two lines to find each prompt:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
01   Artie   /   The Cape of Doom
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FORMAT
...
```
