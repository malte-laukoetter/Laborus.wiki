## Messages
|Message|supports Job parameters| supports Player parameters |supports Ability parameters|other parameters|notice|
|-------|:---------------------:|:--------------------------:|:-------------------------:|----------------|------|
|COMMAND_ADDXP_RECEIVE_OTHER|yes|yes|no|xp, source||
|COMMAND_ADDXP_SELF|yes|yes|no|xp, source|source and player.name are the same|
|COMMAND_ADDXP_SEND_OTHER|yes|yes|no|xp, source|player refers to the receiving player|
|COMMAND_CHANGE_ALREADY_JOINED|yes|no|no|||
|COMMAND_CHANGE_JOINED|yes|no|no|||
|COMMAND_CHANGE_LEAVED|yes|no|no|||
|COMMAND_CHANGE_MISSING_JOB_PERMISSION|yes|no|no|||
|COMMAND_CHANGE_NOT_SELECTED|yes|no|no|||
|COMMAND_CHANGE_TOO_MANY_SELECTED|yes|no|no|maxjobs||
|COMMAND_INFO_FOOTER|no|no|no|||
|COMMAND_INFO_HEADER|no|no|no|||
|COMMAND_INFO_LINE|yes|no|no|||
|COMMAND_INFO_SINGLE|yes|no|no|||
|COMMAND_TOGGLE_ACTIVATED|no|no|no|||
|COMMAND_RELOAD_ERROR|no|no|no|||
|COMMAND_RELOAD_START|no|no|no|||
|COMMAND_RELOAD_SUCCESS|no|no|no|||
|JOB_ABILITY_CANNOT_START_COOLDOWN|yes|no|yes|||
|JOB_ABILITY_START|yes|no|yes|||
|JOB_LEVEL_NOT_HIGH_ENOUGH|yes|no|no|item||
|JOB_LEVEL_UP|yes|no|no|||
|JOB_XP_ACTION_BAR|yes|no|no|||


## Parameters
### Job Parameters
|parameter|description|
|---------|-----------|
|job.xp|current amount of xp the player has|
|job.level|current level the player has in the job|
|job.name|name of the job|
|job.selected|true / false (if the job is selected)|
|job.description|description of the job|
|job.xp_till_next_level|xp the player is missing to reach the next level|
|job.xp_for_next_level|xp the player needs to get to the next level|

### Ability Parameters
|parameter|description|
|---------|-----------|
|ability.name|name of the ability|
|ability.remaining_cooldown|time remaining till the ability can be used again|

### Player Parameters
|parameter|description|
|---------|-----------|
|player.name|name of the player|
|player.display_name|name of the player in the right formating|

### Other Parameters
|parameter|description|
|---------|-----------|
|xp|amount of xp added|
|source|name of the source of the command|
|maxjobs|maximum amount of jobs a player can have|
|item|the name of the item used in the blocked action|
