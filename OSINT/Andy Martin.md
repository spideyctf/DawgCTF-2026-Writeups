# Andy Martin

## Description
We were given an OSINT target, Andy Martin, described as a Londoner who travels a lot, with mentions of Mauritius and Portugal. The question was:

Where did he go out to eat in his hometown on Thursday July 12, 2018?

## Solution
The key step was identifying the correct Andy Martin Google Maps contributor profile:

`https://www.google.com/maps/contrib/101832575045909613341`

That established the target as a London-area traveler, so the hometown clue could be interpreted broadly enough to include London venues.

From there, I reviewed Andy Martin's older Google Maps contributions around July 2018 and looked for food places near the target date. A few candidate venues showed up, including Nando's Whitechapel, Starbucks, Costa Coffee, Poppies Fish & Chips, and West Cornwall Food Company Canterbury.

West Cornwall Food Company Canterbury looked more like a travel stop than hometown dining. The coffee entries were too generic to be convincing. Poppies Fish & Chips was the cleanest named food venue in London and fit the clue best.

The accepted flag kept the venue name exactly as displayed, including spacing and capitalization.

## Flag
`DawgCTF{Poppies_Fish_&_Chips}`
