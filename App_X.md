# Data

## Field

### Day Condition
**Example: field_day_condition.json**

This file governs the status of the 19 LDA characters for each time of day in each viewable day.

* Key: The composite key of the record. It is computed by concatenating the following:
* * The integer representation of the Route as defined in event_route_define.lua
* * The Day, with zeroes padded to the left to achieve a 3-character string.
* * The Time of Day. It can be 00 (Morning), 10 (Afternoon), or 20 (Night).
* Day: The Day of the record.
* TimeOfDay: The Time of Day of the record. This can be 0 (Morning), 1 (Afternoon), or 2 (Night).
* Route: The shorthand name of the route. Typically, it's written like, in regex: "[s|r]\d{2}_[0-9a-zA-Z]{1}_[0-0a-zA-Z]+"
* Value4: Unknown. It always comes up as 0, in my experience.
* Status[CharacterName]: The status of the character in question.
* * 0 means the character wasn't encountered, or the character hasn't received an offer to join the team.
* * 1 means the character is in the team, and willing to fight.
* * 2 means the character is in the team, but unwilling to fight.
* * 3 means the character has gone missing.
* * 4 means the character is dead.