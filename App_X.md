# Data

## Battle

### Battle Positions
**Example: bp_r00_mdbt01_a.mbe**

This file lists the placement of all units, and defines the playable area.

**PlaceID**

* PlaceID: The byte referencing this entry, bound to a tile or tiles on the map.
* DefaultUnitID: If the entry does not use the lottery system, this value states the unit to use. Otherwise, it's -1.
* _Value3_ (int): Unknown. Appears to always be -1.
* LotteryID (int): The ID referencing zero to many entries in the lottery. Set to -1 if DefaultUnitID is set. Otherwise, it should equal the PlaceID.
* TurnBeginMove (int): The turn this unit starts to move. Set to -1 if the unit is a friendly.
* TurnsReinforce (int): The number of turns reinforcements of this unit's type will spawn, including the initial spawn of the unit. Set to -1 if the unit is a friendly.
* DefendID (int): A special flag that states that this unit must be protected at all costs. When it is not -1, the value is unique.

**LotteryGroupID**

* Index (int): The index of the record. They are listed in ascending order.
* PlaceID (int): The LotteryID referenced by an entry in the PlaceID table. 
* UnitID (int): The Unit assigned by the lottery if this entry is selected.
* _Value4_ (int): Unknown. Appears to always be 1.
* _Value5_ (int): Unknown. Appears to always be -1.

### Battle ID
**Example: battle_id**

This file lists the battles in the game, and attaches them to their lua script and details file.

* ID (int): The battle ID.
* MapID (int): The ID of the battlefield map.
* PlayerMovesFirst (boolean): If set to 1, the player acts first. Otherwise, the enemy does.
* SkipID (int): The SkipID of the battle. Any battle completed with a SkipID makes any battle with that SkipID skippable. Battles with SkipID -1 cannot be skipped.
* MbeFile (string): An mbe file giving battle details
* LuaFile (string): A lua file supplying logic for the battle.
* _Value5_ (int): Unknown
* Win1ID (int): The ID of the 1st victory condition text to show. The conditions are listed in battle_win_lose_conditions.mbe.
* Lose1ID (int): The ID of the 1st defeat condition text to show. The conditions are listed in battle_win_lose_conditions.mbe.
* Win2ID (int): The ID of the 2nd victory condition text to show. The conditions are listed in battle_win_lose_conditions.mbe.
* Lose2ID (int): The ID of the 2nd defeat condition text to show. The conditions are listed in battle_win_lose_conditions.mbe.
* Win3ID (int): The ID of the 3rd victory condition text to show. The conditions are listed in battle_win_lose_conditions.mbe.
* Lose3ID (int): The ID of the 3rd defeat condition text to show. The conditions are listed in battle_win_lose_conditions.mbe.
* Win4ID (int): The ID of the 4th victory condition text to show. The conditions are listed in battle_win_lose_conditions.mbe.
* Lose4ID (int): The ID of the 4th defeat condition text to show. The conditions are listed in battle_win_lose_conditions.mbe.
* DontShowResults (int): If 0, show the results screen at the end. If 1, don't. Values of 2 and 3 have been spotted - their use is not known.
* _Value15_ (boolean): Unknown, but definitely a boolean.
* Value16-19: Unknown
* BPGain (int): The amount of BP gained from completing this battle.
* ExplFlag (int): Unknown purpose, but it's set to 0 for Exploration battles, and 5 otherwise.
* _Value22_ (int): Unknown
* AP: AP provided to the player each turn.
* _Value24_ (int): Unknown. It appears to always be 100.
* _Value25-27_ (int): Unknown. They appear as 7,3,1 or 3,1,0.

## Event

### Event Info
**Example: event_info_s00_0_00.mbe**

This file lists the lua files that the route is responsible for, and links them to certain critical information.

* LuaFile (string): The lua file that describes a scene.
* _Value1_ (int): Unknown. It appears always to be 1.
* MapID (int): The ID of the map the scene should begin on.
* BGOverlay (string): The background overlay the scene should use. Null if N/A.
* DayConditionKey (int): A foreign key referring to a Field Day Condition entry. Refer to the wiki entry on Field Day Condition for more information.
* _Value4_ (int): Unknown. This value can be various values.
* ProgSetFile (string): The event progress set file that adds additional information to this entry.
* ProgInfoFile (string): The event progress info file that adds additional information to this entry.
* Day (int): The Day of the record.
* TimeOfDay (int): The Time of Day of the record.
* StoryProgress (int): The StoryProgress of the record.

## Field

### Day Condition
**Example: field_day_condition.mbe**

This file governs the status of the 19 LDA characters for each time of day in each viewable day.

* Key (int): The composite key of the record. It is computed by concatenating the following:
* * The integer representation of the Route as defined in event_route_define.lua
* * The Day, with zeroes padded to the left to achieve a 3-character string.
* * The Time of Day. It can be 00 (Morning), 10 (Afternoon), or 20 (Night).
* Day (int): The Day of the record.
* TimeOfDay (int): The Time of Day of the record. This can be 0 (Morning), 1 (Afternoon), or 2 (Night).
* Route (string): The shorthand name of the route. Typically, it's written like, in regex: "[s|r]\d{2}_[0-9a-zA-Z]{1}_[0-0a-zA-Z]+"
* _Value4_ (int): Unknown. It always comes up as 0, in my experience.
* Status[CharacterName] (int): The status of the character in question.
* * 0 means the character wasn't encountered, or the character hasn't received an offer to join the team.
* * 1 means the character is in the team, and willing to fight.
* * 2 means the character is in the team, but unwilling to fight.
* * 3 means the character has gone missing.
* * 4 means the character is dead.