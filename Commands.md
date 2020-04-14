# Admin
---
- @**accountcreate** Creates a new account.
```
username password (accesslevel)
accesslevel can be a number or enum name
0 = Player | 1 = Advocate | 2 = Sentinel | 3 = Envoy | 4 = Developer | 5 = Admin
```
- @**adminhouse** 
- @**bornagain** 
- @**cancel-shutdown** Stops an active server shutdown.
- @**deletecharacter** Deletes a character and removes it from players restore list
```
[character name]
Given the name of a character, this command deletes that character, booting it if in game, and removes it from character's restore list.  (You can find the name for a character using the @finger command.)

```
- @**fetchbool** Fetches a server property that is a bool
```
fetchbool (string)
```
- @**fetchdouble** Fetches a server property that is a double
```
fetchdouble (string)
```
- @**fetchlong** Fetches a server property that is a long
```
fetchlong (string)
```
- @**fetchstring** Fetches a server property that is a string
```
fetchstring (string)
```
- @**getenchantments** Shows the enchantments for the last appraised item
- @**lbinterval** 
- @**lbthresh** 
- @**modifyattr** Adjusts an attribute for the last appraised mob/NPC/player
```
<attribute> <delta>
```
- @**modifybool** Modifies a server property that is a bool
```
modifybool (string) (bool)
```
- @**modifydouble** Modifies a server property that is a double
```
modifyfloat (string) (double)
```
- @**modifylong** Modifies a server property that is a long
```
modifylong (string) (long)
```
- @**modifypropertydesc** Modifies a server property's description
```
modifypropertydesc <STRING|BOOL|DOUBLE|LONG> (string) (string)
```
- @**modifyskill** Adjusts the skill for the last appraised mob/player
```
<skillName> <delta>
```
- @**modifystring** Modifies a server property that is a string
```
modifystring (string) (string)
```
- @**modifyvital** Adjusts the maximum vital attribute for the last appraised mob/player and restores full vitals
```
<Health|Stamina|Mana> <delta>
```
- @**movetome** Moves the last appraised object to the current player location.
- @**resyncproperties** Resync the properties database
- @**set-accountaccess** Change the access level of an account.
```
accountname (accesslevel)
accesslevel can be a number or enum name
0 = Player | 1 = Advocate | 2 = Sentinel | 3 = Envoy | 4 = Developer | 5 = Admin
```
- @**set-accountpassword** Set the account password.
```
accountname newpassword

```
- @**set-characteraccess** Sets the access level for the character
```
charactername (accesslevel)
accesslevel can be a number or enum name
0 = Player | 1 = Advocate | 2 = Sentinel | 3 = Envoy | 4 = Developer | 5 = Admin
```
- @**set-shutdown-interval** Changes the delay, in seconds, before the server will shutdown.
```
< 0-99999 > in seconds
```
- @**show-allegiances** Shows all of the allegiance chains on the server.
- @**showprops** Displays the name of all properties configurable via the modify commands
- @**shutdown** Begins the server shutdown process. Optionally displays a shutdown message, if a string is passed.
```
< Optional Shutdown Message >
  Use @cancel-shutdown too abort an active shutdown!
  Set the shutdown delay in seconds with @set-shutdown-interval < 0-99999 >
```
- @**stop-now** Shuts the server down, immediately!
```

This command will attempt to safely logoff all players, before shutting down the server.
```
- @**stormnumstormed** 
- @**stormthresh** 
- @**userlimit** 
- @**watchmen** Displays a list of accounts with the specified level of admin access.
```
(accesslevel)
```
- @**world** Open or Close world to player access.
```
[open | close] <boot>
If closing world, using @world close boot will force players to logoff immediately
```
# Developer
---
- @**addallspells** Adds all known spells to your own spellbook.
- @**addalltitles** Add all titles to yourself
- @**addenc** Spawns a new wcid or classname in the current outdoor cell as an encounter
```
<wcid or classname>
```
- @**additemspell** Adds a spell to the last appraised item's spellbook.
```
<spell id>
```
- @**addspell** Adds the specified spell to your own spellbook.
```
<spellid>
```
- @**addtitle** Add title to yourself
```
[titleid]
```
- @**adminui** 
- @**animation** Sends a MovementEvent to you.
```
uint

```
- @**auditobjectmaint** Iterates over physics objects to find leaks
- @**barbershop** Displays the barber ui
- @**barrier-test** Shows debug information for house barriers
- @**bumpvelocity** Bumps the velocity of the last appraised object.
- @**chatdump** Spews 1000 lines of text to you.
- @**ci** Creates an object in your inventory.
```
wclassid (string or number), stacksize
```
- @**ciloot** Generates randomized loot in player's inventory
```
<tier> optional: <# items>
```
- @**cirand** Creates random objects in your inventory.
```
type (string or number) <num to create> defaults to 10 if omitted max 50
```
- @**cisalvage** Create a salvage bag in your inventory
```
<material_type>, optional: <structure> <workmanship> <num_items>
```
- @**clearcache** Clears the various database caches. This enables live editing of the database information
- @**clearphysicscaches** Clears Physics Object Caches
- @**cm** Create a salvage bag in your inventory
```
<material_type>, optional: <structure> <workmanship> <num_items>
```
- @**comps** Creates spell component items in your inventory for testing.
- @**contract** Query, stamp, and erase contracts on the targeted player
```
[list | bestow | erase]
contract list - List the contracts for the targeted player
contract bestow - Stamps the specific contract on the targeted player. If this fails, it's probably because the contract is invalid.
contract erase - Erase the specific contract from the targeted player. If no quest flag is given, it erases the entire contract table for the targeted player.

```
- @**copychar** 
- @**create** Creates an object or objects in the world.
```
wclassid (string or number), Amount to Spawn (optional [default:1]), Palette (optional), Shade (optional)
This will attempt to spawn the weenie you specify. If you include an amount to spawn parameter it will attempt to spawn that many of the weenie.
Stackable items will spawn in stacks of their max stack size. All spawns will be limited by the physics engine placement algorithim which may prevent the number you specify from actually spawning.Be careful with large numbers, especially with ethereal weenies...
```
- @**createinst** Spawns a new wcid or classname as a landblock instance
```
<wcid or classname>
```
- @**createnamed** Creates a named object in the world.
```
<wclassid(string or number)> <count> <name ... >
```
- @**currency** Creates some currency items in your inventory for testing.
- @**damagehistory** 
- @**databaseperftest** Test server/database performance.
```
biotasPerTest
optional parameter biotasPerTest if omitted 1000
```
- @**databasequeueinfo** Show database queue information.
- @**database-shard-cache-npbrt** Shard Database, Non-Player Biota Cache - Retention Time (in minutes)
- @**database-shard-cache-pbrt** Shard Database, Player Biota Cache - Retention Time (in minutes)
- @**de_n** Sends text to named player, formatted exactly as entered.
```
<name> <text>
```
- @**de_s** Sends text to selected player, formatted exactly as entered, with no prefix of any kind.
```
<text>
```
- @**deathxp** Displays how much experience the last appraised creature is worth when killed.
- @**debugboard** Shows the current chess board state
- @**debugchess** Shows the chess move history for a player
- @**debugdamage** Toggles the display for player damage info
```
/debugdamage <attack|defense|all|on|off>
```
- @**debugemote** Enables emote debugging for the last appraised object
```
/debugemote
```
- @**debugmove** Toggles movement debugging for the last appraised monster
```
debugmove <on/off>
```
- @**debugspell** Toggles spell projectile debugging info
- @**destructionqueue** Shows the list of previously visible objects queued for destruction for this player
```
/destructionqueue
```
- @**direct_emote_name** Sends text to named player, formatted exactly as entered.
```
<name> <text>
```
- @**direct_emote_select** Sends text to selected player, formatted exactly as entered, with no prefix of any kind.
```
<text>
```
- @**dispel** Removes all enchantments from the player
```
/dispel
```
- @**dist** Returns the distance to the last appraised object
- @**draw** 
- @**dumpattackers** 
- @**dungeonname** Shows the dungeon name for the current landblock
- @**echo** Send text back to yourself.
```
"text to send back to yourself" [ChatMessageType]
ChatMessageType can be a uint or enum name
```
- @**echoflags** Echo flags back to you
```
[type to test] [int]

```
- @**effect** Plays an effect.
```
effect (float)
Effect can be uint or enum namefloat is scale level
```
- @**enable-aetheria** Enables the aetheria slots for the player
- @**equiptest** Simulates equipping a new item to your character, replacing all other items.
- @**event** Maniuplates the state of an event
```
[ start | stop | disable | enable | clear | status ] (name)
@event clear < name > - clears event with name <name> or all events if you put in 'all' (All clears registered generators, <name> does not)
@event status <eventSubstring> - get the status of all registered events or get all of the registered events that have <eventSubstring> in the name.
```
- @**export-json** Exports content from database to JSON file
```
<wcid>
```
- @**export-sql** Exports content from database to SQL file
```
<wcid>
```
- @**fast** 
- @**fellow-dist** Shows distance to each fellowship member
- @**fellow-info** Shows debug info for fellowships.
- @**food** Creates some food items in your inventory for testing.
- @**forcegc** Forces .NET Garbage Collection
- @**forcelogoff** Force log off of last appraised character
- @**forcepos** Toggles server monster position
```
forcepos <on/off>
```
- @**fumble** 
- @**gamecastemote** Sends text to all players, formatted exactly as entered.
```
<message>
See Also: @gamecast, @gamecastemote, @gamecastlocal, @gamecastlocalemote.
```
- @**gamecastlocal** Sends a server-wide broadcast.
```
<message>
This command sends the specified text to every player on the current server.
See Also: @gamecast, @gamecastemote, @gamecastlocal, @gamecastlocalemote.
```
- @**gamecastlocalemote** Sends text to all players within chat range, formatted exactly as entered.
```
<message>
Sends text to all players within chat range, formatted exactly as entered, with no prefix of any kind.
See Also: @gamecast, @gamecastemote, @gamecastlocal, @gamecastlocalemote.
```
- @**generatordump** Lists all properties for the last generator you examined.
- @**getinfo** Shows basic info for the last appraised object.
- @**getproperty** Gets a property for the last appraised object
```
/getproperty <property>
```
- @**givemana** Gives mana to the last appraised object
```
<amount>
```
- @**gps** Display location.
- @**grantitemxp** Give item XP to the last appraised item.
- @**grantluminance** Give luminance to yourself (or the specified character).
```
ulong
@grantluminance [name] 1500000 is max luminance
```
- @**grantxp** Give XP to yourself (or the specified character).
```
ulong
@grantxp [name] 191226310247 is max level 275
```
- @**harmself** Sets all player vitals to 1
- @**housekeep** 
- @**idlist** Shows the next ID that will be allocated from GuidManager.
- @**import-json** Imports json data from the Content folder
```
<wcid>
```
- @**import-sql** Imports sql data from the Content folder
```
<wcid>
```
- @**inv** Creates sample items, foci and containers in your inventory.
- @**knownobjs** 
- @**knownobjs** Shows the list of objects currently known to an object
```
/knownobjs
```
- @**knownplayers** Shows the list of players known to an object
```
/knownplayers
```
- @**listplayers** Displays all of the active players connected too the server.
- @**listpositions** Displays all available saved character positions from the database.
```
@listpositions
```
- @**loadalllandblocks** Loads all Landblocks. This is VERY crude. Do NOT use it on a live server!!! It will likely crash the server.  Landblock resources will be loaded async and will continue to do work even after all landblocks have been loaded.
- @**location** 
- @**lootgen** Generate a piece of loot from the LootGenerationFactory.
```
<wcid> <tier>
```
- @**lostest** Tests for direct visibilty with latest appraised object
- @**magic god** 
- @**makeiou** Make an IOU and put it in your inventory
```
<wcid>
```
- @**morph** Morphs your bodily form into that of the specified creature. Be careful with this one!
```
<wcid or weenie class name> [character name]
```
- @**movement** Movement testing command, to be removed soon
- @**MoveTo** Used to test the MoveToObject message.   It will spawn a training wand in front of you and then move to that object.
```
moveto
optional parameter distance if omitted 10f
```
- @**myloc** Shows the current player location, from the server perspective
```
/myloc
```
- @**netstats** View network statistics
- @**nudge** Correct player position cell ID after teleporting into black space.
- @**pk** sets your own PK state.
```
< npk / pk / pkl / free >
This command sets your current player killer state
This command also expects to be used '@cloak player' to properly reflect to other players
< npk > You can only attack monsters.
< pk > You can attack player killers and monsters.
< pkl > You can attack player killer lites and monsters
< free > You can attack players, player killers, player killer lites, monsters, and npcs
```
- @**pktimer** Sets your PK timer to the current time
- @**playsound** Plays a sound.
```
sound (volume) (guid)
Sound can be uint or enum name
Volume and source guid are optional
```
- @**propertydump** Lists all properties for the last world object you examined.
- @**pscript** 
- @**purchase-house** Instantly purchase the house for the last appraised covenant crystal.
- @**qst** Query, stamp, and erase quests on the targeted player
```
[list | bestow | erase]
qst list - List the quest flags for the targeted player
qst bestow - Stamps the specific quest flag on the targeted player. If this fails, it's probably because you spelled the quest flag wrong.
qst stamp - Stamps the specific quest flag on the targeted player the specified number of times. If this fails, it's probably because you spelled the quest flag wrong.
qst erase - Erase the specific quest flag from the targeted player. If no quest flag is given, it erases the entire quest table for the targeted player.

```
- @**radar** 
- @**raise** 
- @**rares dump** 
- @**recordcast** Records spell casting keypresses to server for debugging
- @**reload-landblock** Reloads the current landblock.
- @**reloadsysmsg** 
- @**removeinst** Removes the last appraised object from the current landblock instances
- @**removeitemspell** Removes a spell to the last appraised item's spellbook.
```
<spell id>
```
- @**removespell** Removes the specified spell to your own spellbook.
```
<spellid>
```
- @**remove-vitae** Removes vitae from last appraised player
- @**requirecomps** Sets whether spell components are required to cast spells.
```
[ on | off ]
This command sets whether spell components are required to cast spells..
 When turned on, spell components are required.
 When turned off, spell components are ignored.
```
- @**resist-info** Shows the resistance info for the last appraised creature.
- @**rip** 
- @**safecomps** Enables / disables spell component burning
```
/safecomps <on/off>
```
- @**save-now** Saves your session.
- @**setadvclass** 
- @**setcoin** Set Coin display debug only usage
- @**setglobalenviron** Sets or clears server's global environment option
```
(name or id of EnvironChangeType)
leave blank to reset to default.
list to get a complete list of options.
```
- @**sethealth** sets your current health to a specific value.
```
ushort
```
- @**setlbenviron** Sets or clears your current landblock's environment option
```
(name or id of EnvironChangeType)
leave blank to reset to default.
list to get a complete list of options.
```
- @**setposition** Saves the supplied character position type to the database.
```
uint 1-27
@setposition 1
```
- @**setproperty** Sets a property for the last appraised object
```
/setproperty <property> <value>
```
- @**setpurchasetime** Sets the house purchase time for this player
```
/setpurchasetime
```
- @**setvital** Sets the specified vital to a specified value
```
Usage: @setvital <vital> <value>
<vital> is one of the following strings:
    health, hp
    stamina, stam, sp
    mana, mp
<value> is an integral value [0-9]+, or a relative value [-+][0-9]+
```
- @**showsession** Show IP and ID for network session of last appraised character
- @**showstats** Shows a list of player's current attribute/skill levels in console window
```
showstats
```
- @**showvelocity** Shows the velocity of the last appraised object.
- @**slow** 
- @**spendallxp** Spend all available XP on Attributes, Vitals and Skills.
- @**spendxp** 
- @**splits** Creates some stackable items in your inventory for testing.
- @**sticky** Sets whether you lose items should you die.
```
<off/on>
```
- @**targetloc** Shows the location of the last appraised object
- @**teleallto** Teleports all players to a player. If no target is specified, all players will be teleported to you.
```
[Player's Name]

```
- @**teledist** Teleports a some distance ahead of the last object spawned
```
/teletest <distance>
```
- @**teledungeon** Teleport to a dungeon
```
<dungeon name or landblock>
```
- @**teleloc** Teleport yourself to the specified location.
```
cell [x y z] (qw qx qy qz)
@teleloc follows the same number order as displayed from @loc output
Example: @teleloc 0x7F0401AD [12.319900 -28.482000 0.005000] -0.338946 0.000000 0.000000 -0.940806
Example: @teleloc 0x7F0401AD 12.319900 -28.482000 0.005000 -0.338946 0.000000 0.000000 -0.940806
Example: @teleloc 7F0401AD 12.319900 - 28.482000 0.005000
```
- @**telepoi** Teleport yourself to a named Point of Interest
```
[POI|list]
@telepoi Arwic
Get the list of POIs
@telepoi list
```
- @**teletype** Teleport to a saved character position.
```
uint 0-22
@teletype 1
```
- @**telexyz** Teleport to a location.
```
cell x y z qx qy qz qw
all parameters must be specified and cell must be in decimal form
```
- @**testaim** Tests the aim high/low motions, and projectile spawn position
- @**testdeathitems** Test death item selection
- @**trainskill** 
- @**turnto** Turns the last appraised object to the player
```
turnto
```
- @**visibleobjs** Shows the list of objects currently visible to an object
```
/visibleobjs
```
- @**visibleplayers** Shows the list of players visible to this player
```
/visibleplayers
```
- @**visibletargets** Shows the list of targets currently visible to a monster
```
/knownplayers
```
- @**we** Sends text to all players, formatted exactly as entered.
```
<message>
See Also: @gamecast, @gamecastemote, @gamecastlocal, @gamecastlocalemote.
```
- @**weapons** Creates testing items in your inventory.
- @**whoami** Shows you your GUIDs.
# Envoy
---
- @**crack** Cracks the most recently appraised locked target.
```
[. open it too]
```
- @**delete** Deletes the selected object.
```
Players may not be deleted this way.
```
- @**gamecast** Sends a world-wide broadcast.
```
<message>
This command sends a world-wide broadcast to everyone in the game. Text is prefixed with 'Broadcast from (admin-name)> '.
See Also: @gamecast, @gamecastemote, @gamecastlocal, @gamecastlocalemote.
```
- @**heal** Heals yourself (or the selected creature)
```

This command fully restores your(or the selected creature's) health, mana, and stamina
```
- @**myiid** Displays your Instance ID (IID)
- @**myserver** 
- @**queryplugin** 
- @**querypluginlist** 
- @**regen** Sends the selected generator a regeneration message.
- @**rename** Rename a character. (Do NOT include +'s for admin names)
```
< Current Name >, < New Name >
```
- @**reportbug** 
- @**serverlist** 
- @**smite** Kills the selected target or all monsters in radar range if "all" is specified.
```
[all, Player's Name]
```
- @**snoop** 
- @**time** Displays the server's current game time.
- @**trophies** Shows a list of the trophies dropped by the target creature, and the percentage chance of dropping.
- @**unlock** 
# Sentinel
---
- @**adminvision** Allows the admin to see admin-only visible items.
```
{ on | off | toggle | check }
Controls whether or not the admin can see admin-only visible items. Note that if you turn this feature off, you will need to log out and back in before the visible items become invisible.
```
- @**ban** Bans the specified player account.
```
[accountname] [days] [hours] [minutes] (reason)
This command bans the specified player account for the specified time. This player will not be able to enter the game with any character until the time expires.
Example: @ban AccountName 0 0 5
Example: @ban AccountName 1 0 0 banned 1 day because reasons

```
- @**banlist** Lists all banned accounts on this world.
- @**boot** Boots the character out of the game.
```
[account | char | iid] who (, reason) 
This command boots the specified character out of the game. You can specify who to boot by account, character name, or player instance id. 'who' is the account / character / instance id to actually boot. You can optionally include a reason for the boot.
Example: @boot char Character Name
         @boot account AccountName
         @boot iid 0x51234567
         @boot char Character Name, Reason for being booted

```
- @**buff** Buffs you (or a player) with all beneficial spells.
```
[name] [maxLevel]
This command buffs yourself (or the specified character).
```
- @**cloak** Sets your cloaking state.
```
< on / off / player / creature >
This command sets your current cloaking state
< on > You will be completely invisible to players.
< off > You will show up as a normal.
< player > You will appear as a player. (No + and a white radar dot.)
< creature > You will appear as a creature. (No + and an orange radar dot.)
```
- @**deaf** 
- @**deaf** 
- @**fellowbuff** Buffs your fellowship (or a player's fellowship) with all beneficial spells.
```
[name]
This command buffs your fellowship (or the fellowship of the specified character).
```
- @**finger** Show the given character's account name or vice-versa.
```
[ [-a] character] [-m account]
Given a character name, this command displays the name of the owning account.
If the -m option is specified, the argument is considered an account name and the characters owned by that account are displayed.
If the -a option is specified, then the character name is fingered but their account is implicitly fingered as well.
```
- @**freeze** 
- @**gag** Prevents a character from talking.
```
< char name >
The character will not be able to @tell or use chat normally.
```
- @**god** Turns current character into a god!
```
Sets attributes and skills to higher than max levels.
To return to a mortal state, use the /ungod command.
Use the /god command with caution. While unlikely, there is a possibility that the character that runs the command will not be able to return to normal or will end up in a state that is unrecoverable.
```
- @**home** Teleports you to your sanctuary position.
```
< recall number > - Recalls to a saved position, valid values are 1 - 9.
NOTE: Calling @home without a number recalls your sanctuary position; calling it with a number will teleport you to the corresponding saved position.
```
- @**limbo** 
- @**mrt** Toggles the ability to bypass housing boundaries
- @**neversaydie** Turn immortality on or off.
```
[ on | off ]
Defaults to on.
```
- @**portal_bypass** Toggles the ability to bypass portal restrictions.
- @**repeat** 
- @**run** Temporarily boosts your run skill.
```
( on | off | toggle | check )
Boosts the run skill of the PSR so they can pursue the "bad folks". The enchantment will wear off after a while. This command defaults to toggle.
```
- @**save** Sets your sanctuary position or a named recall point.
```
< recall number > - Saves your position into the numbered recall, valid values are 1 - 9.
NOTE: Calling @save without a number saves your sanctuary (Lifestone Recall) position.
```
- @**telereturn** Return a player to their previous location.
```
PlayerName
```
- @**teleto** Teleport yourself to a player
```
[Player's Name]

```
- @**teletome** Teleports a player to your current location.
```
PlayerName
```
- @**unban** Unbans the specified player account.
```
[accountname]
This command removes the ban from the specified account. The player will then be able to log into the game.
```
- @**unfreeze** 
- @**ungag** Allows a gagged character to talk again.
```
< char name >
The character will again be able to @tell and use chat normally.
```
- @**ungod** Returns character to a mortal state.
```
Sets attributes and skills back to the values they were when you became a god.
If the command fails to revert your state it will default to godmode.
In the event of failure, contact a server administrator to sort it out.
```
# Advocate
---
- @**allstats** Displays a summary of all server statistics and usage
- @**attackable** Sets whether monsters will attack you or not.
```
[ on | off ]
This command sets whether monsters will attack you unprovoked.
 When turned on, monsters will attack you as if you are a normal player.
 When turned off, monsters will ignore you.
```
- @**bestow** Sets a character's Advocate Level.
```
<name> <level>
Advocates can bestow any level less than their own.
```
- @**landblockperformance** Displays a summary of landblock performance statistics
- @**remove** Removes the specified character from the Advocate ranks.
```
<character name>
Advocates can remove Advocate status for any Advocate of lower level than their own.
```
- @**serverperformance** Displays a summary of server performance statistics
- @**serverstatus** Displays a summary of server statistics and usage
- @**tele** Teleports you(or a player) to some location.
```
[name] <longitude> <latitude>
Example: /tele 0n0w
Example: /tele plats4days 37s,67w
This command teleports yourself (or the specified character) to the given longitude and latitude.
```




---
---
---

*script*:
```
void Main()
{			
	Assembly assembly = typeof(ACE.Server.Command.CommandHandlerAttribute).Assembly;
	var commands = assembly
				.GetTypes()
				.SelectMany(t => t.GetMethods())
				.SelectMany(m =>m.GetCustomAttributes(typeof(CommandHandlerAttribute)))
				.ToList()
				.Cast<CommandHandlerAttribute>();
	
	var output = new StringBuilder();
	commands = commands.OrderBy(c => c.Command).ToList();	
	
	for(var i=5;i>=1;i--){
		var level = (AccessLevel)i;
		var filteredCommands = commands.Where(c =>c.Access == level && !c.Flags.HasFlag(CommandHandlerFlag.ConsoleInvoke));
		if(!filteredCommands.Any()) continue;
		
		output.Append("# ");
		output.AppendLine(level.ToString());
		output.AppendLine("---");
		
		foreach(var command in filteredCommands){
			output.AppendLine($"- @**{command.Command}** {command.Description}");
			if(!string.IsNullOrEmpty(command.Usage)){
				output.AppendLine("```");
				output.AppendLine(command.Usage);
				output.AppendLine("```");
			}
		}
	}
	
	output.ToString().Dump();	
}
```