# Hazmat

## Description
> "I saw this CRAZY looking truck driving home. Can you figure out what it's carrying?"

An image of a highway with a hazmat truck was provided.

## Solution
This challenge was solved by inspecting the truck in the image rather than treating it like a file-forensics problem. The vehicle was an Airgas tube trailer seen near UMBC/Catonsville, Maryland.

On the rear panel of the truck, the key details were:

- A red DOT hazmat placard with a flame symbol
- UN number `1049`
- The text `HYDROGEN COMPRESSED`

The placard indicates a flammable gas, and UN 1049 corresponds to compressed hydrogen in the DOT hazardous materials table.

## Flag
`DawgCTF{COMPRESSED_HYDROGEN}`
