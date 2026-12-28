# Genning Standards

Image prompts to copy with one click, and a randomizer for new ones.

**Open the page: https://ritzhard.github.io/c9-prompts/**

| Section | What's in it | Prompts |
|---|---|---|
| **C9** | Player cards, NPC portraits, World Anvil headers, event cards, event group pictures | 841 |
| **TCG** | Signed trading cards (SPR): 58 players with three or four each, two featured NPCs and the twelve hidden forms | 200 |
| **Glenn** | Magazine covers with Beatrice, Delphine and Poppy Glenn | 54 |
| **Randomizer** | 1,700 characters from 17 games, Wulin and fantasy originals, with 197 other outfits | 1,897 |

## Using the page

- Press **Copy**, then paste into the other site. You get the whole prompt.
- The buttons under the search box show only one kind, for example one event, one mood or only female characters.
- Press a name or title to read the prompt first.
- **Copy next** copies the next prompt you haven't used yet, so you can work through a list without searching.
- Copied prompts get a tick. Ticks are saved in your browser on that device only.

## The randomizer

- **Random** picks one of the characters on show. **True random** makes somebody new, with the face, clothes, pose and so on from different characters. Both copy right away.
- Choose a game, or Female or Male, and both keep to it.
- **Change** swaps one part of the prompt. **Back** returns to the one before.
- The search also finds looks. `white hair, glasses` shows everybody with both.
- **Danbooru tags only** switches between strict tags and the creative wording.
- **Add quality tags** puts the quality tags in front of every prompt. **Edit** changes them and the negative prompt.
- Minors have no revealing outfits, and True random never uses them.

## Changing the prompts

The page reads the files in [`prompts`](prompts) each time it opens, so there is nothing to rebuild. A change takes a minute or two to show up.

- **Fix one prompt:** open its file in `prompts`, press the pencil, make the change and commit.
- **Replace a file:** upload the new file to `prompts` under the same name.
- **Add a file:** upload it to `prompts`, then add a line for it to [`prompts/list.txt`](prompts/list.txt). The top of that file explains how.

The page finds each prompt by its heading, so keep the layout of the file you change. There are three.

Most files have a heading between two lines. A trading card has its rarity behind the number, as in `C9-001 SPR   Artie   /   Encore of Evil`.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
01   Artie   /   The Cape of Doom
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FORMAT
...
```

A magazine cover has one line above its heading.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
B24    /    Beatrice Glenn    /    TAKE    /    SECOND TURN    /    Suggestive

FORMAT
...
```

A character of the randomizer has a line with `#` and then its parts, first in Danbooru tags, then in the creative wording. An outfit line is a prompt of its own.

```
# GI 07 | Keqing | Liyue | female
tag: (keqing \(genshin impact\), genshin impact:1.1),
face: ...
clothes: ...
pose: ...
scene: ...
creative face: ...
outfit: Opulent Splendor | clothes | pose
creative outfit: clothes | pose
```
