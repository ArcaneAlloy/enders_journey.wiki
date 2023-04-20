# Share Endernomicon entries unlock with other players

The system of unlocking entries in the Endernomicon book, is done through player advancements.

By default, achievements are not shared between players, so unlocking Endernomicon tickets will be different for each player, depending on what achievements they have unlocked.

![imagen](https://user-images.githubusercontent.com/110386565/233434013-da4710b0-1cd9-49e4-9192-2026fe89583b.png)

To share the unlock of the Endernomicon entries with all the players in the server you need to use the [Cooperative Advancements](https://www.curseforge.com/minecraft/mc-mods/cooperative-advancements) mod that is already installed in the Ender's Journey Modpack.

## Turn on the share player advancements

Edit the file [Enders Journey Modpack Folder]\config\cooperativeadvancements-common.toml
Set the field **"enabled"** to **"true"**

```
#Common Configuration
[options]
	# Enables the entire mod (defaults to true).  Useful option for modpack makers.
	enabled = true
	# Set to true to only share advancements between members of the same team.
	per_team = false
```
## Use the Team share advancement system
The Cooperative Advancements mod allows us to share achievements to a certain group of users, called **Teams**.

Edit the file [Enders Journey Modpack Folder]\config\cooperativeadvancements-common.toml
Set the field **"enabled"** to **"true"**
Set the field **"per_team"** to **"true"**

```
#Common Configuration
[options]
	# Enables the entire mod (defaults to true).  Useful option for modpack makers.
	enabled = true
	# Set to true to only share advancements between members of the same team.
	per_team = false
```

Create Teams inside of the game
```
/team add Team1
/team add Team2
```

Add players to a Team
```
/team join Team1 User1
/team join Team1 User2
/team join Team2 User3
/team join Team2 User4
```
To obtain more information about how to create and add users to **Teams** follow this [link](https://minecraft.fandom.com/wiki/Commands/team).