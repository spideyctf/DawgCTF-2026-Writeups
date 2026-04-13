# CipherCraft

## Description
I got sent a weird world file from some open-source clone of Minecraft, along with a readme and a world file, and the obvious question was what secrets were buried inside it. Once I opened the world, it was immediately clear this was not a single-lock challenge. It was a full scavenger hunt spread across a huge map, with each chest giving the next clue.

I turned on creative mode pretty early so I could explore without dying and just focus on the puzzle chain. That ended up being the right call, because the whole challenge was really about navigating the world, recognizing the cipher in each stage, and using each answer to reach the next location.

## Solution
The first chest contained `Cipher#1`, which looked like this:

`LEVARTAE DRAWHTROFAE DRAWOTIS SETANIDROOCIT DETSILORUM NIEREHAE RUOYUS EX IS ENOIT DNASUOHTORUM EERHTUS DERDNUHARUM EVLEWTUM RUOYIT YHWORUM IS YTRUOFIT THGIEIS RUOYARUM EEZUS IS YTENINUM OWTORUM EREHTIS UOYAE LLIWUM DNIFUS TXENARUM EULCUS UOYUS KEESARUM`

It looked like some kind of Latin gibberish at first, but the trick was just to treat it as a phonetic obfuscation and run it through dcode.fr. Once decoded, it turned into a normal instruction telling me to travel toward the listed coordinates:

- `X: 1312`
- `Y: 48`
- `Z: 92`

Getting there took a while. After a lot of walking and boating, I found a massive tower. At the top was the next chest, `Cipher#2`, and this one was a wall of `A` and `B` groups:

`BBAAA ABBBA BABAA BAAAB ABBAB AABAA BABBB BAABB AAABA ABABB BABAA AABAA ABAAA BAABA ABAAA ABBAB BAABB AABBB AABAA ABBAB AABAA BAABB AABBB AABAA BAAAB BAABB AABBB AABAA AAABA ABBBA ABBBA BAAAB AAABB ABAAA ABBAB AAAAA BAABB AABAA BAABA AAAAA BAAAB AABAA ABBAB AABAA AABBA AAAAA BAABB ABAAA BABAB AABAA AABAB ABBBA BABAA BAAAB AABBB BABAA ABBAB AAABB BAAAB AABAA AAABB BAABB AABBB ABAAA BAAAB BAABB BBAAA BAABB BABBA ABBBA BABBB ABBAB AABAA AABBA AAAAA BAABB ABAAA BABAB AABAA BAABB BABBA AABAA ABBAB BAABB BBAAA AABAA ABAAA AABBA AABBB BAABB BAABB AABBB ABBBA BABAA BAABA AAAAA ABBAB AAABB ABBAB ABAAA ABBAB AABAA AABBB BABAA ABBAB AAABB BAAAB AABAA AAABB ABBAB ABAAA ABBAB AABAA BAABB BBAAA ABBAB ABAAA ABBAB AABAA BBAAA BAABA ABAAA BABBB BAABB BBAAA AABAA ABAAA AABBA AABBB BAABB BBAAB`

There was also obsidian and flint and steel sitting nearby, which was a pretty strong hint that the next answer had something to do with the Nether. The `A`/`B` blocks were Baconian cipher text, and decoding it gave the next location:

- `X: -432`
- `Y: -28999`
- `Z: 68`

That led straight into the Nether. The target was a Nether fortress, and inside it was a weird-looking panel setup: 16 panels, each made of six colored blocks. That stage was a symbol substitution puzzle, and after mapping the block arrangements to the right letters with dcode.fr and the hexacode cipher, the next coordinates dropped out:

- `X: 9520`
- `Y: 97`
- `Z: 11265`

There was an elytra and fireworks nearby, so getting around from there was a lot less painful. At the next location, I found a platform floating in the sky with `Cipher#4`. The chest told me the fourth cipher was in the blocks surrounding me, and there was a key made from colored blocks lined up with the X, Y, and Z markers.

The key basically said that each axis had nine blocks in front of it, and the colors were meant to map to digits 1 through 9. Using that key on the wall marked `Coordinates Positive` revealed the next destination:

- `X: 11277`
- `Y: 11`
- `Z: 3214`

The final location was probably the most memorable part of the run. There was a chest with carts and a zombie in a minecart, plus a railroad stretching off toward a giant machine made out of note blocks. Instead of using the carts, I just followed the track with my elytra and found the final platform.

The last chest made it clear this was the final cipher and that whatever came out of it needed to go into `DawgCTF{}`. The platform had a few extra hints too: `no k`, `notice the pitches`, and `group them`. Hitting the button played a tune, and the notes were clearly meant to be extracted and decoded rather than guessed.

I turned on the debug profiler and checked the note-block pitch values one by one. The note groups collapsed into this sequence:

`4315153243543445421532243324332211521154112212433`

I first thought about Tap Code because of the way the pitches were grouped, but Polybius made more sense once I had the actual values. Using a `5 x 5` grid with `K` omitted gave:

`SEEMSYOUREMININGAWAYAGBS3`

That was clearly the intended phrase, just slightly corrupted. Cleaning it up turned it into the familiar message:

`SEEMSYOUREMININGAWAYAGAIN`

and that was the last step needed for the flag.

## Flag
`DawgCTF{SEEMSYOUREMININGAWAYAGAIN}`
