ABOUT
This meta is designed to run many of the custom quests on the DragonMoon server. It will run quests in series based on the character's level and enlightenment status.


INSTALLATION
To use the meta, simply move the Questtastic.met file to your vtank folder. 

GENERAL USE
When you start the meta, various UI windows will appear. There is a seperate UI window for each "set" of quests, with each set being based on the character's level and number of enlightenments. 

To start a quest simply click on the "Start" button for that quest. For example, to start the Hebian Sewers quest, click on "Start Hebian Sewers." The meta will take care of running to the NPC to flag and completing the kill tasks. When the kill tasks for that area are done, it will move on to the next quest in the series.

QUEST SERIES
After a quest/kill task is completed, it will turn in to the NPC(s) and move on to the next one. If you start a quest, and the timer(s) aren't up for that quest, it will move on to the next one, unless you have enabled quest lock for that quest (details on that below). 

QUEST CONSOLIDATION AND SKIPPING QUESTS
Some quests have multiple kill tasks associated with them. By default, Questtastic will consider a quest "incomplete" if any number of kill tasks in that Quest are not finished. For instance, the Dragon's Blood Plateau have 4 Kill Tasks (Creepwoods, Timber Wasps, Fire Dragon, and Frost Dragons). If 3 of the 4 quests are completed, Questtastic will consider this quest incomplete and it will do that quest to complete the final kill task. This can be somewhat inefficient, because you may not want to spend the time hunting a specific area just to complete a single kill task. Questtastic includes support for "Quest Consolidation" whereby it will only start a quest in the series if ALL of the timers are up for ALL of the quests. For instance, if you have enabled Quest Consolidation for Dragon Plateau, and only 3 of the 4 timers are up, it will not start that quest until the 4th timer is up. 

Clicking a "Start Quest" button will start that quest regardless of whether or not all of the timers are up, even if Consolidation is enabled for that quest (as long as at least one of the kill tasks is not yet completed).

Quest Consolidation is enabled on a per-quest basis and is enabled with the command ```/ub mexec setpvar[ConsolidateQUESTNAMEHERE, 1]``` where QUESTNAMEHERE is the name of the quest. Reference the quest details below for the specific commands. 

Quests can be skipped entirely. At the moment, skipping quests must be done through the use of a chat command. To skip a quest, use the chat command ```/ub mexec setpvar[SkipQUESTNAMEHERE, 1]``` where QUESTNAMEHERE is the 'name' of the quest. Reference the QUEST SPECIFICS section below. Skipping quests using a persistent variable, so it will NOT reset after you relog. You must set it on every character on which you want to skip that quest. It will continue to skip that quest until you use the command ```/ub mexec clearpvar[SkipQUESTNAMEHERE]```.


QUEST ORDER AND SKIPPING
You can modify the order the order that the quests are completed in. To do so, go to the Meta tab in Vtank and scroll down until you see the SelectingQuest state. Use the red/green arrows to move the quests up and down until you have achieved the order that you desire. If you don't yet meet the level/enlightenment status for a specific quest/set of quests, you can ignore them. The meta will check your level/enlightenment status, and if you don't meet the requirements, it will skip them automatically. Note: If you change the order of the quests as described above, those changes will be overwritten when you download/install a new version.



QUEST SPECIFICS

URSUINS
Skip command: ```/ubmexec setpvar[SkipUrsuins, 1]```
Clear skip command: ```/ub mexec clearpvar[SkipUrsuins]```
Consolidate command: N/A

