# Plane Spotting Pt. 3

## Description
We were given a photo of an aircraft just after takeoff and needed the aircraft registration number.

## Solution
The image metadata gave an exact timestamp: `2023-07-18 06:54:49 -07:00`.

The photo itself showed recognizable Seattle landmarks, including Magnolia Peninsula, Discovery Park, the Lake Washington Ship Canal, and Elliott Bay Marina. That placed the aircraft over Seattle shortly after departure from Seattle-Tacoma International Airport.

The next step was converting the photo time to UTC. Since the timestamp was in PDT, the correct UTC time was `13:54:49`. With the location and time aligned, I checked historical ADS-B replay data around SEA for departures at that moment.

That search matched a Boeing 737 with the registration `N609AS`.

## Flag
`DawgCTF{N609AS}`
