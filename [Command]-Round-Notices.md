
## /round-notices end-timer
REQUIRED ARGUMENTS: _timerid [string]_


## /round-notices extend-timer
REQUIRED ARGUMENTS: _timerid [string], addtime [int]_


## /round-notices restart-timer
REQUIRED ARGUMENTS: _timerid [string]_
     

## /round-notices start-extended
REQUIRED ARGUMENTS: _hours [int], role [role], channel [channel]_     
OPTIONAL ARGUMENTS: _silph [string]_     
     
EXAMPLE COMMAND:      
`/round-notices start-extended hours:48 role:@tournament-extended-rounds channel:#silph-tournament-dec9th silph:8ggg`     
     
### hours [int]
The user will enter the number of hours the round will last.
Example Time: `48`
### role [role]
The user will select the role that the bot will tag during the notices sent during the round.     
Example Role: `@tournament-extended-rounds`
### channel [channel]
The user will select the channel that the bot will be posting the notices in during the round.     
Example Channel: `#silph-tournament-dec9th`
### silph [string]
The user will enter the Silph 4 character code that identifies the tournament. You can find this on the tournament url.     
Example Link: https://silph.gg/t/**8ggg**/results. The `8ggg` is the code you will be entering.


## /round-notices start-live
REQUIRED ARGUMENTS: _minutes [int], role [role], channel [channel]_     
OPTIONAL ARGUMENTS: _silph [string]_

EXAMPLE COMMAND:      
`/round-notices start-live minutes:45 role:@tournament-live-rounds channel:#silph-tournament-dec9th silph:8ggg`     
     
### minutes [int]
The user will enter the number of minutes the round will last.
Example Time: `45`
### role [role]
The user will select the role that the bot will tag during the notices sent during the round.     
Example Role: `@tournament-live-rounds`
### channel [channel]
The user will select the channel that the bot will be posting the notices in during the round.     
Example Channel: `#silph-tournament-dec9th`
### silph [string]
The user will enter the Silph 4 character code that identifies the tournament. You can find this on the tournament url.     
Example Link: https://silph.gg/t/**8ggg**/results. The `8ggg` is the code you will be entering.