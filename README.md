# Citadel Nine prompts

A page for copying Citadel Nine image prompts into an image generator with one click.

**Open the page: https://ritzhard.github.io/c9-prompts/**

| Section | Lists | Prompts |
|---|---|---|
| **C9** | Player cards, NPC portraits, World Anvil headers, event cards, event group pictures | 841 |
| **TCG** | Signed trading cards (SPR): 58 players with three or four each, two featured NPCs and the twelve hidden forms | 200 |

## Using the page

- Press **Copy**, then paste into the other site. You get the whole prompt.
- Each person has one card. If there are several versions, such as the five events or several signed cards, every version has its own Copy button.
- The buttons under the search box show only one version, for example all cards of one event.
- **Copy next** copies the next prompt you haven't used yet, so you can work through a list without searching.
- Press a name or title to read the prompt first.
- Copied prompts get a tick. Ticks are saved in your browser on that device only.

## Changing the prompts

The page reads the files in [`prompts`](prompts) each time it opens, so there is nothing to rebuild. A change takes a minute or two to show up.

- **Fix one prompt:** open its file in `prompts`, press the pencil, make the change and commit.
- **Replace a file:** upload the new file to `prompts` under the same name.
- **Add a file:** upload it to `prompts`, then add a line for it to [`prompts/list.txt`](prompts/list.txt). The top of that file explains how.

Keep this layout in every file, because the page uses the two lines to find each prompt. A trading card has its rarity behind the number, as in `C9-001 SPR   Artie   /   Encore of Evil`.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
01   Artie   /   The Cape of Doom
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FORMAT
...
```
