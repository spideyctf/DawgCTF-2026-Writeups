# crazy? i was crazy once! they locked me in a

## Description
The challenge gives a long block of repeated text based on the classic phrase:

> crazy? i was crazy once! they locked me in a room...

Each copy is increasingly obfuscated with leetspeak and symbol substitutions, which makes the text look much more complicated than it really is. The intended solve was to normalize the text back into readable English instead of trying to attack it with regex.

## Solution
The important step was translating the obfuscated characters back to their normal form. Common substitutions included:

- `4` -> `a`
- `3` -> `e`
- `1` -> `i`
- `0` -> `o`
- `5` -> `s`
- `7` -> `t`

Once the text was normalized, the repeated paragraphs were almost identical. The only meaningful information was a short suffix at the end of each block.

After extracting those suffixes in order and concatenating them, reversing the result revealed the hidden message. The final flag format just needed the correct prefix and closing brace.

## Flag
`DawgCTF{i_have_lost_all_control_of_my_life_please_send_help}`
